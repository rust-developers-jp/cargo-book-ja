# 依存関係の指定 {#specifying-dependencies}

クレートは、[crates.io]やその他のレジストリ、`git`リポジトリ、またはローカルファイルシステム上のサブディレクトリにある他のライブラリに依存できます。
また、依存関係の場所を一時的にオーバーライドすることもできます。
例えば、ローカルで作業している依存関係のバグ修正を試せるようにするためです。
プラットフォームごとに異なる依存関係を持つことも、開発時にのみ使われる依存関係を持つこともできます。
それぞれのやり方を見ていきましょう。

## crates.ioからの依存関係の指定 {#specifying-dependencies-from-cratesio}

Cargoは、デフォルトで[crates.io]から依存関係を探すように設定されています。
この場合に必要なのは、名前とバージョン文字列だけです。
[Cargoガイド](../guide/index.md)では、`time`クレートへの依存関係を指定しました。

```toml
[dependencies]
time = "0.1.12"
```

`"0.1.12"`というバージョン文字列は、[バージョン要件](#version-requirement-syntax)と呼ばれます。
これは、[依存関係を解決する](resolver.md)際に選択できるバージョンの範囲を指定します。
この場合、`"0.1.12"`は`>=0.1.12, <0.2.0`というバージョンの範囲を表します。
その範囲内であれば更新が許可されます。
この場合、`cargo update time`を実行すると、cargoは`0.1.13`が最新の`0.1.z`リリースであればそれに更新しますが、
`0.2.0`には更新しません。

## バージョン要件の構文 {#version-requirement-syntax}

### デフォルトの要件 {#default-requirements}

**デフォルトの要件**は、最小バージョンを指定し、[SemVer]互換のバージョンへの更新を可能にします。
バージョンは、ゼロでない最も左のメジャー/マイナー/パッチの要素が同じであれば、互換性があるとみなされます。
これは、1.0.0より前のパッケージをすべて非互換とみなす[SemVer]とは異なります。

`1.2.3`はデフォルトの要件の例です。

```notrust
1.2.3  :=  >=1.2.3, <2.0.0
1.2    :=  >=1.2.0, <2.0.0
1      :=  >=1.0.0, <2.0.0
0.2.3  :=  >=0.2.3, <0.3.0
0.2    :=  >=0.2.0, <0.3.0
0.0.3  :=  >=0.0.3, <0.0.4
0.0    :=  >=0.0.0, <0.1.0
0      :=  >=0.0.0, <1.0.0
```

### キャレット要件 {#caret-requirements}

**キャレット要件**は、デフォルトのバージョン要件の戦略です。
このバージョン戦略では、[SemVer]互換の更新が可能です。
これは、先頭にキャレット（`^`）を付けたバージョン要件として指定します。

`^1.2.3`はキャレット要件の例です。

キャレットを省略するのは、キャレット要件を使うのと同等の簡略化された構文です。
キャレット要件がデフォルトですが、可能な場合は簡略化された構文を使うことをお勧めします。

`log = "^1.2.3"`は`log = "1.2.3"`とまったく同等です。

### チルダ要件 {#tilde-requirements}

**チルダ要件**は、最小バージョンを指定し、ある程度の更新を可能にします。
メジャー、マイナー、パッチのバージョンを指定した場合、またはメジャーとマイナーのバージョンだけを指定した場合は、
パッチレベルの変更のみが許可されます。
メジャーバージョンだけを指定した場合は、マイナーレベルとパッチレベルの変更が許可されます。

`~1.2.3`はチルダ要件の例です。

```notrust
~1.2.3  := >=1.2.3, <1.3.0
~1.2    := >=1.2.0, <1.3.0
~1      := >=1.0.0, <2.0.0
```

### ワイルドカード要件 {#wildcard-requirements}

**ワイルドカード要件**は、ワイルドカードが置かれた位置で任意のバージョンを許可します。

`*`、`1.*`、`1.2.*`はワイルドカード要件の例です。

```notrust
*     := >=0.0.0
1.*   := >=1.0.0, <2.0.0
1.2.* := >=1.2.0, <1.3.0
```

> [!NOTE]
> [crates.io]では、単独の`*`のバージョンは許可されていません。

### 比較要件 {#comparison-requirements}

**比較要件**では、バージョンの範囲や、依存する正確なバージョンを手動で指定できます。

比較要件の例をいくつか示します。

```notrust
>= 1.2.0
> 1
< 2
= 1.2.3
```

<span id="multiple-requirements"></span>
### 複数のバージョン要件 {#multiple-version-requirements}

上の例で示したように、複数のバージョン要件は、`>= 1.2, < 1.5`のようにカンマで区切ることができます。
すべての要件が満たされなければならないため、
`<1.2, ^1.2.2`のような重ならない要件では、一致するバージョンがなくなります。

### プレリリース {#pre-releases}

バージョン要件は、明示的に要求されない限り、`1.0.0-alpha`のような[プレリリースバージョン](manifest.md#the-version-field)を除外します。
例えば、パッケージ`foo`の`1.0.0-alpha`が公開されている場合、
`foo = "1.0"`という要件は一致*せず*、エラーを返します。
`foo = "1.0.0-alpha"`のように、プレリリースを指定する必要があります。
同様に、[`cargo install`]も、明示的に要求されない限りプレリリースのインストールを避けます。

Cargoでは、「より新しい」プレリリースを自動的に使うことができます。
例えば、`1.0.0-beta`が公開されている場合、`foo = "1.0.0-alpha"`という要件では、
`beta`バージョンへの更新が許可されます。
これは同じリリースバージョンでのみ機能することに注意してください。
`foo = "1.0.0-alpha"`では、`foo = "1.0.1-alpha"`や`foo = "1.0.1-beta"`への更新は許可されません。

Cargoはまた、プレリリースから、semver互換のリリース済みバージョンへも自動的にアップグレードします。
`foo = "1.0.0-alpha"`という要件では、`foo = "1.0.0"`や`foo = "1.2.0"`への更新が許可されます。

プレリリースバージョンは不安定な場合があるため、使用には注意が必要です。
プレリリースバージョン間で破壊的変更を公開することを選ぶプロジェクトもあります。
ライブラリ自体がプレリリースでない場合は、ライブラリでプレリリースの依存関係を使わないことをお勧めします。
また、`Cargo.lock`を更新する際にも注意し、プレリリースの更新が問題を引き起こした場合に備えておくべきです。

[`cargo install`]: ../commands/cargo-install.md

### バージョンメタデータ {#version-metadata}

`1.0.0+21AF26D3`のような[バージョンメタデータ](manifest.md#the-version-field)は無視されるため、
バージョン要件で使うべきではありません。

> [!CAUTION]
> 迷った場合は、デフォルトのバージョン要件の演算子を使ってください。
>
> まれな状況として、複数のsemver非互換のバージョンと互換性がある「公開依存関係」
> （その依存関係を再エクスポートするか、パブリックAPIでそれと相互運用するもの）を持つパッケージ
> （例えば、`Id`のようにリリース間で変わっていない単純な型だけを使う場合）が、
> 「公開依存関係」のどのバージョンを使うかをユーザーが選べるようにサポートすることがあります。
> この場合、`">=0.4, <2"`のようなバージョン要件が役立つかもしれません。
> *ただし*、そのパッケージのユーザーが「公開依存関係」にも依存している場合、
> [依存関係のバージョンを解決する](resolver.md)際にCargoが「公開依存関係」の異なるバージョンを選ぶ可能性があるため、
> ユーザーはおそらくエラーに遭遇し、`cargo update`で「公開依存関係」のバージョンを手動で選ぶ必要が生じます
> （[#10599]を参照）。
>
> バージョンの上限を、次のsemver非互換のバージョンより小さいものに制約することは避けてください
> （例えば、`">=2.0, <2.4"`、`"2.0.*"`、`~2.0`は避けてください）。
> 依存関係ツリー内の他のパッケージがより新しいバージョンを必要とし、
> 解決不能なエラーにつながる可能性があるためです（[#9029]を参照）。
> [`Cargo.lock`]でバージョンを制御する方が適切かどうかを検討してください。
>
> 場合によっては、これが問題にならないか、利点がコストを上回ることがあります。例えば次のような場合です。
> - 誰もあなたのパッケージに依存しない場合。例えば、`[[bin]]`しか持たない場合
> - プレリリースのパッケージに依存していて、破壊的変更を避けたい場合。
>   この場合は、完全に指定された`"=1.2.3-alpha.3"`が妥当かもしれません（[#2222]を参照）
> - ライブラリが手続き型マクロを再エクスポートしているが、その手続き型マクロが再エクスポートしているライブラリを呼び出すコードを生成する場合。
>   この場合、手続き型マクロが再エクスポートしているライブラリより新しくなって、
>   現在のバージョンに存在しないAPIの部分を使うコードを生成することがないように、
>   完全に指定された`=1.2.3`が妥当かもしれません

[`Cargo.lock`]: ../guide/cargo-toml-vs-cargo-lock.md
[#2222]: https://github.com/rust-lang/cargo/issues/2222
[#9029]: https://github.com/rust-lang/cargo/issues/9029
[#10599]: https://github.com/rust-lang/cargo/issues/10599

## 他のレジストリからの依存関係の指定 {#specifying-dependencies-from-other-registries}

[crates.io]以外のレジストリからの依存関係を指定するには、`registry`キーに使用するレジストリの名前を設定します。

```toml
[dependencies]
some-crate = { version = "1.0", registry = "my-registry" }
```

ここで`my-registry`は、`.cargo/config.toml`ファイルで設定されたレジストリの名前です。
詳細については[レジストリのドキュメント][registries documentation]を参照してください。

> [!NOTE]
> [crates.io]では、[crates.io]の外で公開されたコードへの依存関係を持つパッケージを公開することはできません。

[registries documentation]: registries.md

## `git`リポジトリからの依存関係の指定 {#specifying-dependencies-from-git-repositories}

`git`リポジトリにあるライブラリに依存するには、最低限、`git`キーでリポジトリの場所を指定する必要があります。

```toml
[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

Cargoはその場所の`git`リポジトリを取得し、ファイルツリーをたどって、
`git`リポジトリ内のどこかにある、要求されたクレートの`Cargo.toml`ファイルを見つけます。
例えば、`regex-lite`と`regex-syntax`は`rust-lang/regex`リポジトリのメンバーであり、
ファイルツリー内のどこにあるかに関係なく、リポジトリのルートURL（`https://github.com/rust-lang/regex.git`）で参照できます。

```toml
regex-lite   = { git = "https://github.com/rust-lang/regex.git" }
regex-syntax = { git = "https://github.com/rust-lang/regex.git" }
```

上記のルールは、[`path`依存関係](#specifying-path-dependencies)には適用されません。

### コミットの選択 {#choice-of-commit}

上の例のようにリポジトリのURLだけを指定した場合、Cargoは、パッケージのビルドに
デフォルトブランチの最新のコミットを使うつもりであるとみなします。

`git`キーを`rev`、`tag`、`branch`キーと組み合わせると、どのコミットを使うかをより具体的に指定できます。
以下は、`next`という名前のブランチの最新のコミットを使う例です。

```toml
[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git", branch = "next" }
```

ブランチやタグでないものはすべて`rev`キーに該当します。
これは、`rev = "4c59b707"`のようなコミットハッシュや、
`rev = "refs/pull/493/head"`のようなリモートリポジトリが公開している名前付き参照にできます。

`rev`キーで利用できる参照は、リポジトリがどこでホストされているかによって異なります。
GitHubは、上の例のように、すべてのプルリクエストの最新のコミットへの参照を公開しています。
他のgitホストも、異なる命名規則で同等のものを提供している場合があります。

**その他の`git`依存関係の例:**

```toml
# ホストがそのようなURLを受け付ける場合は.gitサフィックスを省略できる。どちらの例も同じように動作する
regex = { git = "https://github.com/rust-lang/regex" }
regex = { git = "https://github.com/rust-lang/regex.git" }

# 特定のタグが付いたコミット
regex = { git = "https://github.com/rust-lang/regex.git", tag = "1.10.3" }

# SHA1ハッシュで指定したコミット
regex = { git = "https://github.com/rust-lang/regex.git", rev = "0c0990399270277832fbb5b91a1fa118e6f63dba" }

# PR 493のHEADコミット
regex = { git = "https://github.com/rust-lang/regex.git", rev = "refs/pull/493/head" }

# 無効な例

# #の後にコミットを指定すると、コミットIDは無視され、警告が生成される
regex = { git = "https://github.com/rust-lang/regex.git#4c59b70" }

# gitとpathは同時に使えない
regex = { git = "https://github.com/rust-lang/regex.git#4c59b70", path = "../regex" }
```

Cargoは、`git`依存関係のコミットを追加時点で`Cargo.lock`ファイルにロックし、
`cargo update`コマンドを実行したときにのみ更新を確認します。

### `version`キーの役割 {#the-role-of-the-version-key}

`version`キーは、`git`キーや`path`キーの有無に関係なく、常にパッケージがレジストリで利用可能であることを意味します。

`version`キーは、Cargoが`git`依存関係を取得する際にどのコミットを使うかには影響*しません*が、
Cargoは依存関係の`Cargo.toml`ファイルにあるバージョン情報を`version`キーと照合し、
チェックに失敗した場合はエラーを発生させます。

この例では、Cargoは`next`というブランチのHEADコミットをGitから取得し、
クレートのバージョンが`version = "1.10.3"`と互換性があるかどうかをチェックします。

```toml
[dependencies]
regex = { version = "1.10.3", git = "https://github.com/rust-lang/regex.git", branch = "next" }
```

`version`、`git`、`path`キーは、依存関係を解決するための別々の場所とみなされます。
詳しい説明については、後述の[複数の場所](#multiple-locations)のセクションを参照してください。

> [!NOTE]
> [crates.io]では、[crates.io]自体の外で公開されたコードへの依存関係を持つパッケージを公開することはできません
> （[dev-dependencies]は無視されます）。
> `git`依存関係と`path`依存関係のフォールバックの代替手段については、
> [複数の場所](#multiple-locations)のセクションを参照してください。

### gitサブモジュール {#git-submodules}

`git`依存関係をクローンする際、
Cargoはビルドに必要なすべてのコードが利用できるように、そのサブモジュールを自動的に再帰的に取得します。

ビルドに関係のないサブモジュールの取得をスキップするには、
依存関係のリポジトリの`.gitmodules`で[`submodule.<name>.update = none`][submodule-update]を設定できます。
これにはリポジトリへの書き込み権限が必要であり、より一般的にサブモジュールの更新が無効になります。

[submodule-update]: https://git-scm.com/docs/gitmodules#Documentation/gitmodules.txt-submodulenameupdate

### プライベートなGitリポジトリへのアクセス {#accessing-private-git-repositories}

プライベートリポジトリに対するGitの認証については、[Git認証](../appendix/git-authentication.md)を参照してください。

## path依存関係の指定 {#specifying-path-dependencies}

時間が経つにつれて、[ガイド](../guide/index.md)の`hello_world`パッケージはかなり大きくなりました！
他の人が使えるように、別のクレートを切り出したくなるほどになっています。
これを行うために、Cargoは**path依存関係**をサポートしています。
これは通常、1つのリポジトリ内にあるサブクレートです。
まず、`hello_world`パッケージの中に新しいクレートを作りましょう。

```console
# hello_world/の中で
$ cargo new hello_utils
```

これにより、新しい`hello_utils`フォルダーが作成され、その中に`Cargo.toml`と`src`フォルダーが設定可能な状態で用意されます。
これをCargoに伝えるには、`hello_world/Cargo.toml`を開き、依存関係に`hello_utils`を追加します。

```toml
[dependencies]
hello_utils = { path = "hello_utils" }
```

これは、`hello_utils`というクレートに依存しており、
それが記述されている`Cargo.toml`ファイルからの相対パスで`hello_utils`フォルダーにあることをCargoに伝えます。

次の`cargo build`では、`hello_utils`とそのすべての依存関係が自動的にビルドされます。

### ローカルパスの探索は行われない {#no-local-path-traversal}

ローカルパスは、依存関係の`Cargo.toml`があるフォルダーを正確に指していなければなりません。
`git`依存関係とは異なり、Cargoはローカルパスを探索しません。
例えば、`regex-lite`と`regex-syntax`が、ローカルにクローンした`rust-lang/regex`リポジトリのメンバーである場合、
それらは完全なパスで参照しなければなりません。

```toml
# gitキーはリポジトリのルートURLを受け付け、Cargoはツリーをたどってクレートを見つける
[dependencies]
regex-lite   = { git = "https://github.com/rust-lang/regex.git" }
regex-syntax = { git = "https://github.com/rust-lang/regex.git" }

# pathキーでは、ローカルパスにメンバー名を含める必要がある
[dependencies]
regex-lite   = { path = "../regex/regex-lite" }
regex-syntax = { path = "../regex/regex-syntax" }
```

### 公開されるクレートでのローカルパス {#local-paths-in-published-crates}

パスのみで指定された依存関係を使うクレートは、[crates.io]では許可されていません。

`hello_world`クレートを公開したい場合は、
`hello_utils`のバージョンを別のクレートとして[crates.io]に公開し、
`hello_world`の依存関係の行でそのバージョンを指定する必要があります。

```toml
[dependencies]
hello_utils = { path = "hello_utils", version = "0.1.0" }
```

`path`キーと`version`キーを一緒に使う方法については、[複数の場所](#multiple-locations)のセクションで説明しています。

> [!NOTE]
> [crates.io]では、[dev-dependencies]を除き、[crates.io]の外にあるコードへの依存関係を持つパッケージを公開することはできません。
> `git`依存関係と`path`依存関係のフォールバックの代替手段については、
> [複数の場所](#multiple-locations)のセクションを参照してください。

## 複数の場所 {#multiple-locations}

レジストリのバージョンと、`git`または`path`の場所の両方を指定することができます。
ローカルでは`git`または`path`の依存関係が使われ（その場合、`version`はローカルのコピーと照合されます）、
[crates.io]のようなレジストリに公開されると、レジストリのバージョンが使われます。
その他の組み合わせは許可されていません。
例:

```toml
[dependencies]
# ローカルで使う場合は`my-bitflags`を使い、
# 公開時にはcrates.ioのバージョン1.0を使う。
bitflags = { path = "my-bitflags", version = "1.0" }

# ローカルで使う場合は指定したgitリポジトリを使い、
# 公開時にはcrates.ioのバージョン1.0を使う。
smallvec = { git = "https://github.com/servo/rust-smallvec.git", version = "1.0" }

# 注: バージョンが一致しない場合、Cargoはコンパイルに失敗する！
```

これが役立つ例の1つは、ライブラリを同じワークスペース内の複数のパッケージに分割した場合です。
その場合、開発中は`path`依存関係を使ってワークスペース内のローカルパッケージを指してローカル版を使い、
公開後は[crates.io]のバージョンを使えます。
これは[オーバーライド](overriding-dependencies.md)を指定するのと似ていますが、
この1つの依存関係の宣言にのみ適用されます。

## プラットフォーム固有の依存関係 {#platform-specific-dependencies}

プラットフォーム固有の依存関係も同じ形式で記述しますが、`target`セクションの下に記載します。
通常は、Rustのような[`#[cfg]`構文](../../reference/conditional-compilation.html)を使ってこれらのセクションを定義します。

```toml
[target.'cfg(windows)'.dependencies]
winhttp = "0.4.0"

[target.'cfg(unix)'.dependencies]
openssl = "1.0.1"

[target.'cfg(target_arch = "x86")'.dependencies]
native-i686 = { path = "native/i686" }

[target.'cfg(target_arch = "x86_64")'.dependencies]
native-x86_64 = { path = "native/x86_64" }
```

Rustと同様に、この構文は、さまざまなcfgの名前と値のペアを組み合わせるための`not`、`any`、`all`演算子をサポートしています。

自分のプラットフォームでどのcfgターゲットが利用可能かを知りたい場合は、
コマンドラインから`rustc --print=cfg`を実行してください。
64ビットWindowsなど、別のプラットフォームでどの`cfg`ターゲットが利用可能かを知りたい場合は、
`rustc --print=cfg --target=x86_64-pc-windows-msvc`を実行してください。

Rustのソースコードとは異なり、オプショナルなフィーチャーに基づいて依存関係を追加するために
`[target.'cfg(feature = "fancy-feature")'.dependencies]`を使うことはできません。
代わりに[`[features]`セクション](features.md)を使ってください。

```toml
[dependencies]
foo = { version = "1.0", optional = true }
bar = { version = "1.0", optional = true }

[features]
fancy-feature = ["foo", "bar"]
```

同じことが`cfg(debug_assertions)`、`cfg(test)`、`cfg(proc_macro)`にも当てはまります。
これらの値は期待どおりには機能せず、常に`rustc --print=cfg`が返すデフォルト値になります。
現在、これらの設定値に基づいて依存関係を追加する方法はありません。

`#[cfg]`構文に加えて、Cargoは、依存関係が適用される完全なターゲットを列挙することもサポートしています。

```toml
[target.x86_64-pc-windows-gnu.dependencies]
winhttp = "0.4.0"

[target.i686-unknown-linux-gnu.dependencies]
openssl = "1.0.1"
```

### カスタムターゲットの指定 {#custom-target-specifications}

カスタムターゲットの指定（`--target foo/bar.json`など）を使っている場合は、
`.json`拡張子を除いたベースのファイル名を使ってください。

```toml
[target.bar.dependencies]
winhttp = "0.4.0"

[target.my-special-i686-platform.dependencies]
openssl = "1.0.1"
native = { path = "native/i686" }
```

> [!NOTE]
> カスタムターゲットの指定は、stableチャンネルでは使えません。

## 開発用の依存関係 {#development-dependencies}

`Cargo.toml`に`[dev-dependencies]`セクションを追加できます。その形式は`[dependencies]`と同等です。

```toml
[dev-dependencies]
tempfile = "3"
```

dev-dependenciesは、ビルドのためにパッケージをコンパイルする際には使われませんが、
テスト、例、ベンチマークのコンパイルには使われます。

これらの依存関係は、このパッケージに依存する他のパッケージには伝播*しません*。

セクションのヘッダーで`dependencies`の代わりに`dev-dependencies`を使うことで、
ターゲット固有の開発用の依存関係を持つこともできます。
例えば次のようになります。

```toml
[target.'cfg(unix)'.dev-dependencies]
mio = "0.0.1"
```

> [!NOTE]
> パッケージが公開されるとき、`version`を指定したdev-dependenciesだけが公開されるクレートに含まれます。
> ほとんどのユースケースでは、公開時にdev-dependenciesは不要ですが、
> 一部のユーザー（OSのパッケージャーなど）はクレート内でテストを実行したい場合があるため、
> 可能であれば`version`を提供しておくことは依然として有益です。

## ビルド依存関係 {#build-dependencies}

ビルドスクリプトで使うために、他のCargoベースのクレートに依存できます。
依存関係は、マニフェストの`build-dependencies`セクションで宣言します。

```toml
[build-dependencies]
cc = "1.0.3"
```


セクションのヘッダーで`dependencies`の代わりに`build-dependencies`を使うことで、
ターゲット固有のビルド依存関係を持つこともできます。
例えば次のようになります。

```toml
[target.'cfg(unix)'.build-dependencies]
cc = "1.0.3"
```

この場合、依存関係は、ホストプラットフォームが指定されたターゲットに一致する場合にのみビルドされます。

ビルドスクリプトは、`dependencies`や`dev-dependencies`セクションに記載された依存関係にアクセス**できません**。
同様に、ビルド依存関係も、`dependencies`セクションにも記載されていない限り、パッケージ自体からは利用できません。
パッケージ自体とそのビルドスクリプトは別々にビルドされるため、それらの依存関係が一致している必要はありません。
独立した目的には独立した依存関係を使うことで、Cargoはよりシンプルで整然とした状態に保たれています。

## フィーチャーの選択 {#choosing-features}

依存しているパッケージが条件付きのフィーチャーを提供している場合は、使用するものを指定できます。

```toml
[dependencies.awesome]
version = "1.3.5"
default-features = false # デフォルトのフィーチャーを含めず、必要に応じて
                         # 個々のフィーチャーを選び出す
features = ["secure-password", "civet"]
```

フィーチャーについての詳細は、[フィーチャーの章](features.md#dependency-features)にあります。

## `Cargo.toml`での依存関係の名前の変更 {#renaming-dependencies-in-cargotoml}

`Cargo.toml`の`[dependencies]`セクションを書く際、依存関係に書くキーは通常、
コード内でインポートするクレートの名前と一致します。
しかし、プロジェクトによっては、crates.ioでどのように公開されているかに関係なく、
コード内で別の名前でクレートを参照したい場合があります。
例えば、次のようなことをしたい場合です。

* Rustのソースで`use foo as bar`と書く必要をなくす。
* クレートの複数のバージョンに依存する。
* 異なるレジストリにある同じ名前のクレートに依存する。

これをサポートするために、Cargoは`[dependencies]`セクションで、どのパッケージに依存すべきかを示す`package`キーをサポートしています。

```toml
[package]
name = "mypackage"
version = "0.0.1"

[dependencies]
foo = "0.1"
bar = { git = "https://github.com/example/project.git", package = "foo" }
baz = { version = "0.1", registry = "custom", package = "foo" }
```

この例では、Rustのコードで次の3つのクレートが利用できるようになります。

```rust,ignore
extern crate foo; // crates.io
extern crate bar; // gitリポジトリ
extern crate baz; // レジストリ`custom`
```

これら3つのクレートはすべて、それぞれの`Cargo.toml`でパッケージ名が`foo`となっているため、
ローカルでは別の名前で呼んでいるものの`foo`パッケージが欲しいということを、
`package`キーを使ってCargoに明示的に伝えています。
`package`キーが指定されていない場合、デフォルトは要求されている依存関係の名前になります。

次のようなオプショナルな依存関係がある場合に注意してください。

```toml
[dependencies]
bar = { version = "0.1", package = 'foo', optional = true }
```

この場合、crates.ioの`foo`クレートに依存していますが、クレートには`foo`フィーチャーではなく`bar`フィーチャーがあります。
つまり、名前を変更した場合、フィーチャーの名前はパッケージ名ではなく依存関係の名前に従います。

推移的な依存関係の有効化も同様に機能します。例えば、上のマニフェストに次のものを追加できます。

```toml
[features]
log-debug = ['bar/log-debug'] # 'foo/log-debug'を使うとエラーになる！
```

## ワークスペースからの依存関係の継承 {#inheriting-a-dependency-from-a-workspace}

依存関係は、ワークスペースの[`[workspace.dependencies]`][workspace.dependencies]テーブルで依存関係を指定することで、
ワークスペースから継承できます。
その後、それを`workspace = true`付きで`[dependencies]`テーブルに追加します。

`workspace`キーに加えて、依存関係には次のキーも含めることができます。
- [`optional`][optional]: `[workspace.dependencies]`テーブルでは`optional`を指定できないことに注意してください。
- [`features`][features]: これらは、`[workspace.dependencies]`で宣言されたフィーチャーに追加されます
- [`default-features`][default-features]（Edition 2024のパッケージ、Rust 1.99以降が必要）:
  `[workspace.dependencies]`で設定された値をオーバーライドします。
  パッケージとワークスペースのどちらも`default-features`を指定していない場合、デフォルトは`true`です。
  Rust 1.99より前、またはそれ以前のエディションでは、ワークスペースの依存関係でもデフォルトのフィーチャーを無効にしていない限り、
  パッケージレベルの`default-features = false`は無視されるか拒否される場合があります。

`optional`、`features`、`default-features`以外では、継承された依存関係は他の依存関係のキー（`version`など）を使えません。

`[dependencies]`、`[dev-dependencies]`、`[build-dependencies]`、`[target."...".dependencies]`セクションの依存関係は、
`[workspace.dependencies]`での依存関係の定義を参照する機能をサポートしています。

```toml
[package]
name = "bar"
version = "0.2.0"
edition = "2024"

[dependencies]
regex = { workspace = true, features = ["unicode"] }
serde = { workspace = true, default-features = false }

[build-dependencies]
cc.workspace = true

[dev-dependencies]
rand = { workspace = true, optional = true }
```


[SemVer]: https://semver.org
[crates.io]: https://crates.io/
[dev-dependencies]: #development-dependencies
[workspace.dependencies]: workspaces.md#the-dependencies-table
[optional]: features.md#optional-dependencies
[features]: features.md
[default-features]: features.md#dependency-features
