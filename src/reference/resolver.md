# 依存関係の解決 {#dependency-resolution}

Cargoの主要なタスクの1つは、各パッケージで指定されたバージョン要件に基づいて、
使用する依存関係のバージョンを決定することです。
このプロセスは「依存関係の解決」と呼ばれ、「リゾルバー」によって行われます。
解決の結果は[`Cargo.lock`ファイル][`Cargo.lock` file]に保存され、
依存関係を特定のバージョンに「ロック」し、時間が経っても固定されたままにします。
[`cargo tree`]コマンドを使うと、リゾルバーの結果を視覚化できます。

[`Cargo.lock` file]: ../guide/cargo-toml-vs-cargo-lock.md
[dependency specifications]: specifying-dependencies.md
[dependency specification]: specifying-dependencies.md
[`cargo tree`]: ../commands/cargo-tree.md

## 制約とヒューリスティクス {#constraints-and-heuristics}

多くの場合、単一の「最善の」依存関係の解決というものはありません。
リゾルバーは、一般的に適用可能な解決を見つけるために、さまざまな制約とヒューリスティクスの下で動作します。
これらがどのように相互作用するかを理解するには、依存関係の解決がどのように機能するかを大まかに理解しておくと役立ちます。

次の擬似コードは、Cargoのリゾルバーが行うことを近似したものです。
```rust
pub fn resolve(workspace: &[Package], policy: Policy) -> Option<ResolveGraph> {
    let dep_queue = Queue::new(workspace);
    let resolved = ResolveGraph::new();
    resolve_next(dep_queue, resolved, policy)
}

fn resolve_next(dep_queue: Queue, resolved: ResolveGraph, policy: Policy) -> Option<ResolveGraph> {
    let Some(dep_spec) = policy.pick_next_dep(&mut dep_queue) else {
        // 完了
        return Some(resolved);
    };

    if let Some(resolved) = policy.try_unify_version(dep_spec, resolved.clone()) {
        return Some(resolved);
    }

    let dep_versions = dep_spec.lookup_versions()?;
    let mut dep_versions = policy.filter_versions(dep_spec, dep_versions);
    while let Some(dep_version) = policy.pick_next_version(&mut dep_versions) {
        if policy.needs_version_unification(&dep_version, &resolved) {
            continue;
        }

        let mut dep_queue = dep_queue.clone();
        dep_queue.enqueue(&dep_version.dependencies);
        let mut resolved = resolved.clone();
        resolved.register(dep_version);
        if let Some(resolved) = resolve_next(dep_queue, resolved, policy) {
            return Some(resolved);
        }
    }

    // 有効な解が見つからないので、バックトラックして`pick_next_version`する
    None
}
```

主なステップ:
- 依存関係をたどる（`pick_next_dep`）:
  依存関係をたどる順序は、
  同じ依存関係に対する関連するバージョン要件がどのように解決されるか（バージョンの統一を参照）や、
  リゾルバーがどれだけバックトラックするか（リゾルバーのパフォーマンスに影響する）に影響することがあります。
- バージョンの統一（`try_unify_version`、`needs_version_unification`）:
  Cargoは、ビルド時間を短縮し、共通の依存関係の型をAPI間で受け渡せるようにするために、可能な限りバージョンを再利用します。
  [依存関係の指定][dependency specifications]に競合がなければ統一されていたはずの複数のバージョンがある場合、
  Cargoは複数のバージョンを選ぶのではなくバックトラックし、解が見つからなければエラーになります。
  [依存関係の指定][dependency specification]やCargoが、あるバージョンを望ましくないと判断し、
  それを使うよりもバックトラックやエラーを選ぶ場合があります。
- バージョンの優先（`pick_next_version`）:
  Cargoは特定のバージョンを優先すべきだと判断することがあり、
  バックトラックする際には次のバージョンにフォールバックします。

### バージョン番号 {#version-numbers}

一般に、Cargoは現在利用可能な最も高いバージョンを優先します。

例えば、解決グラフ内に次のようなパッケージがあるとします。
```toml
[dependencies]
bitflags = "*"
```
`Cargo.lock`ファイルが生成された時点で、`bitflags`の最も大きいバージョンが`1.2.1`である場合、
パッケージは`1.2.1`を使います。

例外となり得る例については、[Rustバージョン](#rust-version)を参照してください。

### バージョン要件 {#version-requirements}

パッケージは、[バージョン要件][version requirements]によって、どのバージョンをサポートするかを指定し、それ以外のすべてを拒否します。

例えば、解決グラフ内に次のようなパッケージがあるとします。
```toml
[dependencies]
bitflags = "1.0"  # `>=1.0.0,<2.0.0`を意味する
```
`Cargo.lock`ファイルが生成された時点で、`bitflags`の最も大きいバージョンが`1.2.1`である場合、
それが互換性のある範囲内で最も大きいため、パッケージは`1.2.1`を使います。
`2.0.0`が公開されても、`2.0.0`は互換性がないとみなされるため、引き続き`1.2.1`が使われます。

[version requirements]: specifying-dependencies.md#version-requirement-syntax

### SemVer互換性 {#semver-compatibility}

Cargoは、パッケージが[SemVer]に従っていると想定し、
依存関係のバージョンが[キャレットバージョン要件][Caret version requirements]に従って[SemVer]互換である場合に、それらを統一します。
互換性のある2つのバージョンが、競合するバージョン要件のために統一できない場合、
Cargoはエラーになります。

何が「互換性のある」変更とみなされるかについてのガイダンスは、[SemVer互換性][SemVer Compatibility]の章を参照してください。

例:

次の2つのパッケージでは、どのバージョンが選ばれても互いに互換性があるため、`bitflags`への依存関係が統一されます。
```toml
# パッケージA
[dependencies]
bitflags = "1.0"  # `>=1.0.0,<2.0.0`を意味する

# パッケージB
[dependencies]
bitflags = "1.1"  # `>=1.1.0,<2.0.0`を意味する
```

次のパッケージでは、バージョン要件が競合し、互換性のある2つの異なるバージョンが選ばれることになるため、エラーになります。
```toml
# パッケージA
[dependencies]
log = "=0.4.11"

# パッケージB
[dependencies]
log = "=0.4.8"
```

次の2つのパッケージでは、それぞれに互換性のないバージョンしか利用できないため、`rand`への依存関係は統一されません。
代わりに、2つの異なるバージョン（例えば0.6.5と0.7.3）が解決され、ビルドされます。
これは潜在的な問題につながる可能性があります。詳細については[バージョンの非互換性による危険][Version-incompatibility hazards]のセクションを参照してください。
```toml
# パッケージA
[dependencies]
rand = "0.7"  # `>=0.7.0,<0.8.0`を意味する

# パッケージB
[dependencies]
rand = "0.6"  # `>=0.6.0,<0.7.0`を意味する
```

一般に、次の2つのパッケージでは、バージョン要件を満たす互換性のないバージョンが利用できるため、依存関係は統一されません。
代わりに、2つの異なるバージョン（例えば0.6.5と0.7.3）が解決され、ビルドされます。
他の制約やヒューリスティクスが適用されることで、これらが統一され、
1つのバージョン（例えば0.6.5）が選ばれる場合があります。
```toml
# パッケージA
[dependencies]
rand = ">=0.6,<0.8.0"

# パッケージB
[dependencies]
rand = "0.6"  # `>=0.6.0,<0.7.0`を意味する
```

[SemVer]: https://semver.org/
[SemVer Compatibility]: semver.md
[Caret version requirements]: specifying-dependencies.md#default-requirements
[Version-incompatibility hazards]: #version-incompatibility-hazards

#### バージョンの非互換性による危険 {#version-incompatibility-hazards}

解決グラフに同じクレートの複数のバージョンが現れると、
それらのクレートの型が、それを使うクレートによって公開されている場合に問題が生じることがあります。
これは、型やアイテムは、名前が同じであってもRustコンパイラーからは異なるものとみなされるためです。
ライブラリは、SemVer非互換のバージョン（例えば、`1.0.0`が使われてきた後に`2.0.0`を公開する）を公開する際、
特に広く使われているライブラリの場合には注意すべきです。

「[semver trick]」は、古いバージョンとの互換性を保ちながら破壊的変更を公開するという、この問題に対する回避策です。
リンク先のページでは、問題が何であり、どのように対処するかを詳しく説明しています。
要するに、ライブラリがSemVerを破壊するリリースを公開したい場合、新しいリリースを公開し、
さらに新しいバージョンの型を再エクスポートする、以前のバージョンのポイントリリースも公開する、という方法です。

これらの非互換性は通常コンパイル時のエラーとして現れますが、
実行時の誤動作としてのみ現れることもあります。
例えば、`foo`という共通のライブラリが、解決グラフにバージョン`1.0.0`と`2.0.0`の両方で現れるとします。
バージョン`1.0.0`を使うライブラリが作成したオブジェクトに対して[`downcast_ref`]が使われ、
`downcast_ref`を呼び出すコードがバージョン`2.0.0`の型にダウンキャストしようとしている場合、
ダウンキャストは実行時に失敗します。

ライブラリの複数のバージョンがある場合、特に異なるバージョンの型が一緒に使われる可能性がある場合には、
それらを正しく使っていることを確認することが重要です。
[`cargo tree -d`][`cargo tree`]コマンドを使うと、重複したバージョンとその由来を特定できます。
同様に、人気のあるライブラリのSemVer非互換のバージョンを公開する場合は、
エコシステムへの影響を考慮することが重要です。

[semver trick]: https://github.com/dtolnay/semver-trick
[`downcast_ref`]: ../../std/any/trait.Any.html#method.downcast_ref

### ロックファイル {#lock-file}

Cargoは、[`Cargo.lock`ファイル][`Cargo.lock` file]が使われている場合、そこに含まれるバージョンに最も高い優先度を与えます。
これは、再現可能なビルドと、マニフェストの変更への適応とのバランスを取ることを意図しています。

例えば、解決グラフ内に次のようなパッケージがあるとします。
```toml
[dependencies]
bitflags = "*"
```
`Cargo.lock`ファイルが生成された時点で、`bitflags`の最も大きいバージョンが`1.2.1`である場合、
パッケージは`1.2.1`を使い、それが`Cargo.lock`ファイルに記録されます。

次にCargoを実行する時点では、`bitflags` `1.3.5`が出ているとします。
依存関係を解決する際、`1.2.1`は`Cargo.lock`ファイルに存在するため、引き続き使われます。

その後、パッケージが次のように編集されたとします。
```toml
[dependencies]
bitflags = "1.3.0"
```
`bitflags` `1.2.1`はこのバージョン要件に一致しないため、`Cargo.lock`ファイル内のそのエントリーは無視され、
今度はバージョン`1.3.5`が使われて`Cargo.lock`ファイルに記録されます。

### Rustバージョン {#rust-version}

最小のサポート対象[Rustバージョン][Rust version]を持つソフトウェアの開発をサポートするために、
リゾルバーは、依存関係のバージョンがあなたのRustバージョンと互換性があるかどうかを考慮できます。
これは、設定フィールド[`resolver.incompatible-rust-versions`]で制御されます。

`fallback`設定では、リゾルバーは、あなた自身のRustバージョン以下のRustバージョンを持つパッケージを優先します。
例えば、Rust 1.85を使って次のパッケージを開発しているとします。
```toml
[package]
name = "my-cli"
rust-version = "1.62"

[dependencies]
clap = "4.0"  # 4.0.32に解決される
```
リゾルバーは、Rustバージョンが1.60.0であるバージョン4.0.32を選びます。
- 4.0.0は、Rustバージョンが同じく1.60.0であるにもかかわらず、[より低いバージョン番号](#version-numbers)であるため選ばれません。
- 4.5.20は、はるかに[高いバージョン](#version-numbers)であり、そのRustバージョン1.74.0はあなたの1.85ツールチェーンと互換性があるにもかかわらず、`my-cli`のRustバージョン1.62と互換性がないため選ばれません。

バージョン要件に、Rustバージョンと互換性のある依存関係のバージョンが含まれていない場合、
リゾルバーはエラーにはせず、たとえ最適でない可能性があってもバージョンを選びます。
例えば、`clap`への依存関係を変更したとします。
```toml
[package]
name = "my-cli"
rust-version = "1.62"

[dependencies]
clap = "4.2"  # 4.5.20に解決される
```
Rustバージョン1.62と互換性があり、かつその[バージョン要件](#version-requirements)に一致する`clap`のバージョンはありません。
その場合、リゾルバーは、Rustバージョンが1.74であるにもかかわらず、4.5.20のような互換性のないバージョンを選びます。

リゾルバーがあるパッケージの依存関係のバージョンを選ぶとき、
最終的にそのバージョンに推移的に依存することになるすべてのワークスペースメンバーを知っているわけではないため、
その依存関係に関係するRustバージョンだけを考慮することはできません。
リゾルバーには、ワークスペースメンバーが異なるRustバージョンを持つ場合に「十分に良い」解を見つけるためのヒューリスティクスがあります。
これは、Rustバージョンを持たないワークスペース内のパッケージに対しても適用されます。

ワークスペースに異なるRustバージョンを持つメンバーがある場合、
リゾルバーは必要以上に低い依存関係のバージョンを選ぶことがあります。
例えば、次のワークスペースメンバーがあるとします。
```toml
[package]
name = "a"
rust-version = "1.62"

[package]
name = "b"

[dependencies]
clap = "4.2"  # 4.5.20に解決される
```
パッケージ`b`はRustバージョンを持たず、4.5.20のようなより高いバージョンを使えるにもかかわらず、
パッケージ`a`のRustバージョン1.62のために4.0.32が選ばれます。

あるいは、リゾルバーが高すぎるバージョンを選ぶこともあります。
例えば、次のワークスペースメンバーがあるとします。
```toml
[package]
name = "a"
rust-version = "1.62"

[dependencies]
clap = "4.2"  # 4.5.20に解決される

[package]
name = "b"

[dependencies]
clap = "4.5"  # 4.5.20に解決される
```
各パッケージは、それぞれ自身のRustバージョンを満たす`clap`のバージョン要件を持っていますが、
[バージョンの統一](#version-numbers)のため、
リゾルバーは両方のケースで機能する1つのバージョンを選ぶ必要があり、それは4.5.20のようなバージョンになります。

[Rust version]: rust-version.md
[`resolver.incompatible-rust-versions`]: config.md#resolverincompatible-rust-versions

### 公開からの経過時間 {#publish-age}

設定された[`min-publish-age`][`registry.global-min-publish-age`]よりも新しい公開時刻を持つバージョンは、
公開時刻の観点で非互換（pubtime-incompatible）とみなされます。
[`resolver.incompatible-publish-age`]が`deny`に設定されている場合、
リゾルバーは、それらがすでに`Cargo.lock`ファイルに存在しない限り、
それらのバージョンを無視します。
この設定を`allow`にするとこのチェックが無効になり、
`cargo update --precise`と組み合わせると、
cargoは特定のバージョンとその推移的依存関係を取り込みます。

[`registry.global-min-publish-age`]: config.md#registryglobal-min-publish-age
[`resolver.incompatible-publish-age`]: config.md#resolverincompatible-publish-age

### フィーチャー {#features}

`Cargo.lock`を生成する目的では、リゾルバーは、すべての[ワークスペース][workspace]メンバーのすべての[フィーチャー][features]が有効になっているかのように依存関係グラフを構築します。
これにより、[`--features`コマンドラインフラグ](features.md#command-line-feature-options)でフィーチャーが追加・削除されたときに、
オプショナルな依存関係がすべて利用可能であり、グラフの残りの部分と適切に解決されることが保証されます。
リゾルバーは、コマンドラインで選択されたフィーチャーに基づいて、
クレートを*コンパイル*する際に実際に使われるフィーチャーを決定するために、もう一度実行されます。

依存関係は、それに対して有効にされたすべてのフィーチャーの和集合で解決されます。
例えば、あるパッケージが[`serde`依存関係][`serde` dependency]を有効にして[`im`]パッケージに依存し、
別のパッケージが[`rayon`依存関係][`rayon` dependency]を有効にしてそれに依存している場合、
`im`は両方のフィーチャーを有効にしてビルドされ、`serde`と`rayon`のクレートが解決グラフに含まれます。
それらのフィーチャーを有効にして`im`に依存するパッケージがなければ、
それらのオプショナルな依存関係は無視され、解決に影響しません。

ワークスペース内の複数のパッケージをビルドする場合（`--workspace`や複数の`-p`フラグを使う場合など）、
それらのすべてのパッケージの依存関係のフィーチャーが統一されます。
異なるワークスペースメンバーについてその統一を避けたい状況がある場合は、
別々の`cargo`の呼び出しでそれらをビルドする必要があります。

リゾルバーは、必要なフィーチャーを持たないパッケージのバージョンをスキップします。
例えば、あるパッケージが[`perf`フィーチャー][`perf` feature]付きで[`regex`]のバージョン`^1`に依存している場合、
それより前のバージョンには`perf`フィーチャーが含まれていなかったため、選択できる最も古いバージョンは`1.3.0`です。
同様に、新しいリリースでフィーチャーが削除された場合、そのフィーチャーを必要とするパッケージは、
そのフィーチャーを含む古いリリースにとどまることになります。
SemVer互換のリリースでフィーチャーを削除することは推奨されません。
オプショナルな依存関係も暗黙のフィーチャーを定義するため、
オプショナルな依存関係を削除したり、オプショナルでなくしたりすると問題が生じる可能性があることに注意してください。
[オプショナルな依存関係の削除][removing an optional dependency]を参照してください。

[`im`]: https://crates.io/crates/im
[`perf` feature]: https://github.com/rust-lang/regex/blob/1.3.0/Cargo.toml#L56
[`rayon` dependency]: https://github.com/bodil/im-rs/blob/v15.0.0/Cargo.toml#L47
[`regex`]: https://crates.io/crates/regex
[`serde` dependency]: https://github.com/bodil/im-rs/blob/v15.0.0/Cargo.toml#L46
[features]: features.md
[removing an optional dependency]: semver.md#cargo-remove-opt-dep
[workspace]: workspaces.md

#### フィーチャーリゾルバーバージョン2 {#feature-resolver-version-2}

`Cargo.toml`で`resolver = "2"`が指定されている場合（後述の[リゾルバーバージョン](#resolver-versions)を参照）、
フィーチャーを統一するために異なるアルゴリズムを使う、別のフィーチャーリゾルバーが使われます。
バージョン`"1"`のリゾルバーは、どこで指定されたかに関係なく、パッケージのフィーチャーを統一します。
バージョン`"2"`のリゾルバーは、次の状況ではフィーチャーの統一を避けます。

* ターゲット固有の依存関係のフィーチャーは、そのターゲットが現在ビルドされていない場合は有効になりません。
  例えば次のようになります。

  ```toml
  [dependencies.common]
  version = "1.0"
  features = ["f1"]

  [target.'cfg(windows)'.dependencies.common]
  version = "1.0"
  features = ["f2"]
  ```

  この例をWindows以外のプラットフォーム向けにビルドする場合、`f2`フィーチャーは有効に*なりません*。

* [build-dependencies]や手続き型マクロで有効にされたフィーチャーは、
  同じ依存関係が通常の依存関係として使われる場合に統一されません。
  例えば次のようになります。

  ```toml
  [dependencies]
  log = "0.4"

  [build-dependencies]
  log = {version = "0.4", features=['std']}
  ```

  ビルドスクリプトをビルドする際には、`log`クレートは`std`フィーチャー付きでビルドされます。
  パッケージのライブラリをビルドする際には、そのフィーチャーは有効になりません。

* [dev-dependencies]で有効にされたフィーチャーは、同じ依存関係が通常の依存関係として使われる場合、
  それらのdev-dependenciesが現在ビルドされていない限り統一されません。
  例えば次のようになります。

  ```toml
  [dependencies]
  serde = {version = "1.0", default-features = false}

  [dev-dependencies]
  serde = {version = "1.0", features = ["std"]}
  ```

  この例では、ライブラリは通常、`std`フィーチャーなしの`serde`とリンクします。
  しかし、テストや例としてビルドされる場合は、`std`フィーチャーが含まれます。
  例えば、`cargo test`や`cargo build --all-targets`では、これらのフィーチャーが統一されます。
  依存関係の中のdev-dependenciesは常に無視されることに注意してください。
  これはトップレベルのパッケージやワークスペースメンバーにのみ関係します。

[build-dependencies]: specifying-dependencies.md#build-dependencies
[dev-dependencies]: specifying-dependencies.md#development-dependencies
[resolver-field]: features.md#resolver-versions

### `links`

[`links`フィールド][`links` field]は、ネイティブライブラリのコピーが1つだけバイナリにリンクされるようにするために使われます。
リゾルバーは、各`links`名のインスタンスが1つだけになるグラフを見つけようとします。
その制約を満たすグラフが見つからない場合は、エラーを返します。

例えば、あるパッケージが[`libgit2-sys`]バージョン`0.11`に依存し、別のパッケージが`0.12`に依存している場合、
Cargoはそれらを統一できない一方で、どちらも`git2`ネイティブライブラリにリンクするため、エラーになります。
この要件のため、ライブラリが広く使われている場合は、
`links`フィールドを持つSemVer非互換のリリースを行う際に細心の注意を払うことが推奨されます。

[`links` field]: manifest.md#the-links-field
[`libgit2-sys`]: https://crates.io/crates/libgit2-sys

### ヤンクされたバージョン {#yanked-versions}

[ヤンクされたリリース][yank]とは、使うべきでないとマークされたリリースのことです。
リゾルバーはグラフを構築する際、`Cargo.lock`ファイルにすでに存在するか、
`cargo update`の[`--precise`]フラグで明示的に要求された場合を除き、
ヤンクされたリリースをすべて無視します。

[yank]: publishing.md#cargo-yank
[`--precise`]: ../commands/cargo-update.md#option-cargo-update---precise

## 依存関係の更新 {#dependency-updates}

依存関係の解決は、依存関係グラフについて知る必要があるすべてのCargoコマンドで自動的に行われます。
例えば、[`cargo build`]は、ビルドするすべての依存関係を見つけるためにリゾルバーを実行します。
初回の実行後、結果は`Cargo.lock`ファイルに保存されます。
以降のコマンドもリゾルバーを実行しますが、*可能であれば*依存関係を`Cargo.lock`内のバージョンにロックしたままにします。

`Cargo.toml`の依存関係のリストが変更された場合、例えば依存関係のバージョンを`1.0`から`2.0`に変更した場合、
リゾルバーはその依存関係について、新しい要件に一致する新しいバージョンを選びます。
その新しい依存関係が新しい要件を持ち込む場合、それらの新しい要件によってさらなる更新が引き起こされることもあります。
`Cargo.lock`ファイルは新しい結果で更新されます。
`--locked`または`--frozen`フラグを使うと、この挙動を変更して、
要件が変わったときに自動的に更新されるのを防ぎ、代わりにエラーを返すようにできます。

新しいバージョンが公開されたときに`Cargo.lock`のエントリーを更新するには、[`cargo update`]を使えます。
オプションを付けない場合、ロックファイル内のすべてのパッケージを更新しようとします。
`-p`フラグを使うと特定のパッケージを更新の対象にでき、
`--recursive`や`--precise`などの他のフラグを使うと、バージョンの選び方を制御できます。

[`cargo build`]: ../commands/cargo-build.md
[`cargo update`]: ../commands/cargo-update.md

## オーバーライド {#overrides}

Cargoには、グラフ内の依存関係をオーバーライドするためのいくつかの仕組みがあります。
[依存関係のオーバーライド][Overriding Dependencies]の章で、オーバーライドの使い方を詳しく説明しています。
オーバーライドはレジストリへのオーバーレイとして現れ、パッチされたバージョンを新しいエントリーで置き換えます。
それ以外の点では、解決は通常どおり行われます。

[Overriding Dependencies]: overriding-dependencies.md

## 依存関係の種類 {#dependency-kinds}

パッケージの依存関係には、通常の依存関係、[ビルド][build]依存関係、[開発][dev-dependencies]依存関係の3種類があります。
ほとんどの場合、これらはすべてリゾルバーの観点から同じように扱われます。
1つの違いは、ワークスペースメンバーでないパッケージのdev-dependenciesは常に無視され、解決に影響しないことです。

`[target]`テーブルを使った[プラットフォーム固有の依存関係][Platform-specific dependencies]は、
すべてのプラットフォームが有効であるかのように解決されます。
言い換えると、リゾルバーはプラットフォームや`cfg`式を無視します。

[build]: specifying-dependencies.md#build-dependencies
[dev-dependencies]: specifying-dependencies.md#development-dependencies
[Platform-specific dependencies]: specifying-dependencies.md#platform-specific-dependencies

### dev-dependencyの循環 {#dev-dependency-cycles}

通常、リゾルバーはグラフ内の循環を許可しませんが、[dev-dependencies]については許可します。
例えば、プロジェクト「foo」が「bar」にdev-dependencyを持ち、
「bar」が「foo」に（通常は「path」依存関係として）通常の依存関係を持つ場合です。
これが許可されるのは、ビルド成果物の観点からは実際には循環がないためです。
この例では、まず「foo」ライブラリがビルドされ（「bar」はテストでしか使われないため、「bar」は不要です）、
次に「foo」に依存する「bar」がビルドされ、その後「bar」にリンクする「foo」のテストがビルドされます。

これが分かりにくいエラーにつながる場合があることに注意してください。
ライブラリの単体テストをビルドする場合、最終的なテストバイナリには、
実際にはライブラリの2つのコピーがリンクされます。
「bar」とリンクされたものと、単体テストを含む形でビルドされたものです。
[バージョンの非互換性による危険][Version-incompatibility hazards]のセクションで強調した問題と同様に、
両者の間で型には互換性がありません。
この状況では、「foo」の単体テストはそれらをローカルの型と同じようには扱わないため、
「bar」から「foo」の型を公開する際には注意してください。

可能であれば、パッケージを複数のパッケージに分割し、厳密に非循環になるように再構成してみてください。

## リゾルバーバージョン {#resolver-versions}

`Cargo.toml`で次のようにリゾルバーバージョンを指定することで、異なるリゾルバーの挙動を指定できます。

```toml
[package]
name = "my-package"
version = "1.0.0"
resolver = "3"
```
- `"1"`（デフォルト）
- `"2"`（[`edition = "2021"`](manifest.md#the-edition-field)のデフォルト）: [フィーチャーの統一](#features)に変更を導入します。
詳細については[フィーチャーの章][features-2]を参照してください。
- `"3"`（[`edition = "2024"`](manifest.md#the-edition-field)のデフォルト、Rust 1.84以降が必要）: [`resolver.incompatible-rust-versions`]のデフォルトを`allow`から`fallback`に変更します

リゾルバーは、ワークスペース全体に影響するグローバルなオプションです。
依存関係の`resolver`バージョンは無視され、トップレベルのパッケージの値のみが使われます。
[仮想ワークスペース][virtual workspace]を使う場合は、バージョンを`[workspace]`テーブルで指定する必要があります。
例えば次のようになります。

```toml
[workspace]
members = ["member1", "member2"]
resolver = "3"
```

> **MSRV:**
> - `"2"`には1.51以降が必要です
> - `"3"`には1.84以降が必要です

[virtual workspace]: workspaces.md#virtual-workspace
[features-2]: features.md#feature-resolver-version-2

## 推奨事項 {#recommendations}

以下は、パッケージ内でのバージョンの設定や、依存関係の要件の指定に関するいくつかの推奨事項です。
これらは一般的な状況に適用される一般的なガイドラインですが、
もちろん状況によっては通常とは異なる要件の指定が必要になる場合もあります。

* バージョン番号をどのように更新するか、またSemVer非互換のバージョン変更が必要かどうかを決める際は、
  [SemVerのガイドライン][SemVer guidelines]に従ってください。
* ほとんどの状況では、依存関係に`"1.2.3"`のようなキャレット要件を使ってください。
  これにより、ビルドの互換性を保ちながら、リゾルバーがバージョンを最大限柔軟に選べるようになります。
  * 現在使っているバージョンを、3つの要素すべてで指定してください。
    これは、使われる最小バージョンを設定するのに役立ち、
    他のユーザーが、あなたのパッケージが必要とするものを欠いている可能性のある、
    より古いバージョンの依存関係を使うことにならないようにします。
  * `*`要件は避けてください。
    これは[crates.io]で許可されておらず、通常の`cargo update`の際にSemVerを破壊する変更を取り込む可能性があります。
  * 過度に広いバージョン要件は避けてください。
    例えば、`>=2.0.0`はバージョン`5.0.0`のような任意のSemVer非互換のバージョンを取り込む可能性があり、
    将来ビルドが壊れることにつながる場合があります。
  * 可能であれば、過度に狭いバージョン要件は避けてください。
    例えば、`bar="~1.3"`のようなチルダ要件を指定し、別のパッケージが`bar="1.4"`という要件を指定した場合、
    マイナーリリースは互換性があるはずなのに、解決に失敗します。
* 依存関係のバージョンを、ライブラリが実際に必要とする最小バージョンに合わせて最新の状態に保つようにしてください。
  例えば、`bar="1.0.12"`という要件があり、将来のリリースで「bar」の`1.1.0`リリースで追加された新機能を使い始めた場合は、
  依存関係の要件を`bar="1.1.0"`に更新してください。

  これを怠っても、すぐには明らかにならない場合があります。
  包括的な`cargo update`を実行すると、Cargoが機会に応じて最新のバージョンを選ぶことがあるためです。
  しかし、別のユーザーがあなたのライブラリに依存していて、`cargo update your-library`を実行した場合、
  その`Cargo.lock`で「bar」がロックされていれば、「bar」は自動的には更新*されません*。
  その状況で「bar」が更新されるのは、依存関係の宣言も更新されている場合だけです。
  これを怠ると、`cargo update your-library`を使うユーザーに分かりにくいビルドエラーを引き起こす可能性があります。
* 2つのパッケージが密接に結びついている場合は、`=`による依存関係の要件が、それらの同期を保つのに役立つことがあります。
  例えば、手続き型マクロのライブラリを伴うライブラリは、2つのライブラリの間で、
  同期していないとうまく機能しない前提を置いていることがあります
  （また、2つのライブラリが独立して使われることは決して想定されていません）。
  親ライブラリは、手続き型マクロに対して`=`要件を使い、マクロを再エクスポートして簡単にアクセスできるようにできます。
* `0.0.x`バージョンは、恒久的に不安定なパッケージに使えます。

一般に、依存関係の要件を厳しくするほど、リゾルバーが失敗する可能性は高くなります。
逆に、要件を緩くしすぎると、ビルドを壊す新しいバージョンが公開される可能性があります。

[SemVer guidelines]: semver.md
[crates.io]: https://crates.io/

## トラブルシューティング {#troubleshooting}

以下では、遭遇する可能性のあるいくつかの問題と、考えられる解決策を示します。

### なぜ依存関係が含まれたのか？ {#why-was-a-dependency-included}

`cargo check`の出力に依存関係`rand`が表示されたが、それが必要だとは思えず、なぜ取り込まれているのかを理解したいとします。

次のように実行できます。
```console
$ cargo tree --workspace --target all --all-features --invert rand
rand v0.8.5
└── ...

rand v0.8.5
└── ...
```

### なぜこの依存関係のそのフィーチャーが有効になったのか？ {#why-was-that-feature-on-this-dependency-enabled}

`rand`が表示される原因は、有効化されたフィーチャーであることが分かったとします。
**どのパッケージがそのフィーチャーを有効にしたのかを調べるには、`--edges features`を追加できます**
```console
$ cargo tree --workspace --target all --all-features --edges features --invert rand
rand v0.8.5
└── ...

rand v0.8.5
└── ...
```

### 予期しない依存関係の重複 {#unexpected-dependency-duplication}

次を実行すると、`rand`の複数のインスタンスが表示されたとします。
```console
$ cargo tree --workspace --target all --all-features --duplicates
rand v0.7.3
└── ...

rand v0.8.5
└── ...
```

リゾルバーのアルゴリズムが、1つで十分なはずの依存関係の2つのコピーを含む解に収束しています。
例えば次のような場合です。

```toml
# パッケージA
[dependencies]
rand = "0.7"

# パッケージB
[dependencies]
rand = ">=0.6"  # 注: このようなオープンな要件は推奨されない
```

この例では、バージョン`0.7.3`の1つのコピーですべての要件を満たせるにもかかわらず、
Cargoは`rand`クレートの2つのコピーをビルドすることがあります。
これは、リゾルバーのアルゴリズムが、パッケージBのために利用可能な最新バージョンの`rand`
（この記事の執筆時点では`0.8.5`）をビルドすることを優先し、
それがパッケージAの指定と互換性がないためです。
リゾルバーのアルゴリズムは現在、このような状況で「重複排除」を試みません。

Cargoでは、`>=0.6`のようなオープンエンドのバージョン要件の使用は推奨されていません。
しかし、この状況に陥った場合は、[`cargo update`]コマンドに`--precise`フラグを付けて使うことで、
このような重複を手動で取り除くことができます。

[`cargo update`]: ../commands/cargo-update.md

### なぜ新しいバージョンが選ばれなかったのか？ {#why-wasnt-a-newer-version-selected}

次を実行したときに、依存関係の最新バージョンが選ばれなかったことに気づいたとします。
```console
$ cargo update
```
追加のログを有効にすると、なぜそうなったのかを確認できます。
```console
$ env CARGO_LOG=cargo::resolver=trace cargo update
```

> [!NOTE]
> Cargoのログのターゲットとレベルは、時間とともに変わる可能性があります。

### SemVerを破壊するパッチリリースでビルドが壊れる {#semver-breaking-patch-release-breaks-the-build}

プロジェクトが、SemVerを破壊する変更を含むポイントリリースを誤って公開してしまうことがあります。
ユーザーが`cargo update`で更新すると、この新しいリリースが取り込まれ、ビルドが壊れる場合があります。
この状況では、プロジェクトはそのリリースを[ヤンク][yank]し、
SemVerを破壊する変更を取り除くか、新しいSemVerのメジャーバージョンとして公開することが推奨されます。

その変更がサードパーティーのプロジェクトで起きた場合は、可能であれば、
問題を解決するためにそのプロジェクトと（丁寧に！）協力するようにしてください。

リリースがヤンクされるのを待つ間の回避策は、状況によって異なります。

* プロジェクトが最終製品（実行可能バイナリなど）である場合は、
  `Cargo.lock`内の問題のあるパッケージを更新しないようにするだけで済みます。
  これは、[`cargo update`]の`--precise`フラグで行えます。
* [crates.io]でバイナリを公開している場合は、一時的に`=`要件を追加して、
  依存関係を特定の正常なバージョンに強制できます。
  * バイナリプロジェクトでは、代わりに、既知の正常なバージョンを含む元の`Cargo.lock`を使うために、
    [`cargo install`]で`--locked`フラグを使うようユーザーに推奨することもできます。
* ライブラリでは、問題のある依存関係を避ける、より厳しい要件を持つ一時的な新しいリリースを公開することも検討できます。
  同じ依存関係を使う他のパッケージと衝突する可能性のある過度に厳しい要件を避けるために、
  （`=`の代わりに）範囲指定の要件を使うことを検討するとよいでしょう。
  問題が解決したら、依存関係をキャレット要件に戻す別のポイントリリースを公開できます。
* サードパーティーのプロジェクトがリリースをヤンクできない、またはヤンクする意思がないように見える場合は、
  1つの選択肢として、コードを変更に対応させ、依存関係の要件を更新して最小バージョンを新しいリリースに設定する方法があります。
  また、例えば依存関係の型を公開している場合など、それがあなた自身のライブラリにとってSemVerを破壊する変更になるかどうかも検討する必要があります。

[`cargo install`]: ../commands/cargo-install.md
