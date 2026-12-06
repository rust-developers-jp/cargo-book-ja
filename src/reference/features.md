# フィーチャー {#features}

Cargoの「フィーチャー」は、[条件付きコンパイル][conditional compilation]と
[オプショナルな依存関係](#optional-dependencies)を表現するための仕組みを提供します。
パッケージは`Cargo.toml`の`[features]`テーブルで名前付きのフィーチャーの集合を定義し、
各フィーチャーは有効または無効のいずれかにできます。ビルドされるパッケージの
フィーチャーは、`--features`などのフラグを使ってコマンドラインで有効にできます。
依存関係のフィーチャーは、`Cargo.toml`の依存関係の宣言で有効にできます。

> [!NOTE]
> crates.ioで新たに公開されるクレートやバージョンは、現在、
> 最大300個のフィーチャーに制限されています。例外はケースバイケースで認められます。
> 詳細はこの[ブログ記事][blog post]を参照してください。解決策の議論への参加は、
> crates.ioのZulipストリームで歓迎されています。

[blog post]: https://blog.rust-lang.org/2023/10/26/broken-badges-and-23k-keywords.html

フィーチャーの使い方の例については、[フィーチャーの例][Features Examples]の章も
参照してください。

[conditional compilation]: ../../reference/conditional-compilation.md
[Features Examples]: features-examples.md

## `[features]`セクション {#the-features-section}

フィーチャーは`Cargo.toml`の`[features]`テーブルで定義します。各フィーチャーは、
それが有効にする他のフィーチャーやオプショナルな依存関係の配列を指定します。
以下の例は、さまざまな画像フォーマットのサポートをオプションで含めることができる
2D画像処理ライブラリで、フィーチャーをどのように使えるかを示しています。

```toml
[features]
# 他のフィーチャーを何も有効にしない`webp`という名前のフィーチャーを定義する。
webp = []
```

このフィーチャーを定義すると、[`cfg`式][`cfg` expressions]を使って、
要求されたフィーチャーをサポートするコードをコンパイル時に条件付きで含めることができます。
例えば、パッケージの`lib.rs`の中に次のように書くことができます。

```rust
// これはWEBPのサポートを実装するモジュールを条件付きで含める。
#[cfg(feature = "webp")]
pub mod webp;
```

Cargoは`rustc`の[`--cfg`フラグ][`--cfg` flag]を使ってパッケージ内のフィーチャーを設定し、
コードは[`cfg`属性][`cfg` attribute]や[`cfg`マクロ][`cfg` macro]でその存在をテストできます。

フィーチャーは、有効にする他のフィーチャーを列挙できます。例えば、ICO画像フォーマットは
BMPとPNGの画像を含むことができるため、それが有効になったときには、
それらの他のフィーチャーも有効になるようにすべきです。

```toml
[features]
bmp = []
png = []
ico = ["bmp", "png"]
webp = []
```

フィーチャー名には[Unicode XID標準][Unicode XID standard]の文字（ほとんどの文字を含みます）を
使用でき、さらに`_`または数字`0`〜`9`で始めることもでき、最初の文字以降には
`-`、`+`、`.`を含めることもできます。

> [!NOTE]
> [crates.io]はフィーチャー名の構文にさらに制約を課しており、
> [ASCII英数字][ASCII alphanumeric]または`_`、`-`、`+`のみでなければなりません。

[crates.io]: https://crates.io/
[Unicode XID standard]: https://unicode.org/reports/tr31/
[ASCII alphanumeric]: ../../std/primitive.char.html#method.is_ascii_alphanumeric
[`--cfg` flag]: ../../rustc/command-line-arguments.md#option-cfg
[`cfg` expressions]: ../../reference/conditional-compilation.md
[`cfg` attribute]: ../../reference/conditional-compilation.md#the-cfg-attribute
[`cfg` macro]: ../../std/macro.cfg.html

## `default`フィーチャー {#the-default-feature}

デフォルトでは、明示的に有効にしない限り、すべてのフィーチャーは無効です。これは
`default`フィーチャーを指定することで変更できます。

```toml
[features]
default = ["ico", "webp"]
bmp = []
png = []
ico = ["bmp", "png"]
webp = []
```

パッケージがビルドされると`default`フィーチャーが有効になり、それによって
列挙されたフィーチャーが有効になります。この動作は次の方法で変更できます。

* `--no-default-features`[コマンドライン
  フラグ](#command-line-feature-options)は、パッケージのデフォルトフィーチャーを無効にします。
* `default-features = false`オプションを[依存関係の
  宣言](#dependency-features)で指定できます。

> [!IMPORTANT]
> デフォルトのフィーチャーセットを選ぶ際には注意してください。デフォルトの
> フィーチャーは、一般的な用途のためにどのフィーチャーを有効にするかを
> ユーザーに慎重に選ばせることなくパッケージを使いやすくするための便利な機能ですが、
> いくつかの欠点があります。`default-features = false`が指定されていない限り、
> 依存関係はデフォルトフィーチャーを自動的に有効にします。そのため、特に依存関係グラフに
> 複数回現れる依存関係の場合、デフォルトフィーチャーが有効にならないことを
> 保証するのが難しくなることがあります。それらを有効にしないようにするには、
> すべてのパッケージが`default-features = false`を指定するようにしなければなりません。
>
> もう1つの問題は、デフォルトのセットからフィーチャーを削除することが[SemVer非互換の
> 変更](#semver-compatibility)になりうることです。そのため、それらのフィーチャーを
> 維持し続けることに確信を持つべきです。

## オプショナルな依存関係 {#optional-dependencies}

依存関係を「オプショナル」としてマークできます。これは、デフォルトではコンパイルされない
ことを意味します。例えば、2D画像処理ライブラリがGIF画像を扱うために外部パッケージを
使うとしましょう。これは次のように表現できます。

```toml
[dependencies]
gif = { version = "0.11.1", optional = true }
```

デフォルトでは、このオプショナルな依存関係は、暗黙的に次のようなフィーチャーを
定義します。

```toml
[features]
gif = ["dep:gif"]
```

これは、`gif`フィーチャーが有効になっている場合にのみ、この依存関係が含まれることを
意味します。
コードでは同じ`cfg(feature = "gif")`構文を使うことができ、
依存関係は`--features gif`のように他のフィーチャーと同様に有効にできます
（後述の[コマンドラインのフィーチャーオプション](#command-line-feature-options)を参照）。

場合によっては、オプショナルな依存関係と同じ名前のフィーチャーを公開したくない
こともあるでしょう。
例えば、オプショナルな依存関係が内部の実装詳細である場合や、複数のオプショナルな
依存関係をまとめたい場合、あるいは単により良い名前を使いたい場合などです。
`[features]`テーブル内のどこかで`dep:`接頭辞を付けてオプショナルな依存関係を
指定すると、暗黙のフィーチャーが無効になります。

> [!NOTE]
> `dep:`構文はRust 1.60以降でのみ利用可能です。
> それより前のバージョンでは、暗黙のフィーチャー名しか使用できません。

例えば、AVIF画像フォーマットをサポートするために、ライブラリが他の2つの依存関係を
有効にする必要があるとしましょう。

```toml
[dependencies]
ravif = { version = "0.6.3", optional = true }
rgb = { version = "0.8.25", optional = true }

[features]
avif = ["dep:ravif", "dep:rgb"]
```

この例では、`avif`フィーチャーが列挙された2つの依存関係を有効にします。
これにより、暗黙の`ravif`フィーチャーと`rgb`フィーチャーが作られることも避けられます。
それらはクレートの内部の実装詳細であるため、ユーザーに個別に有効にさせたくないからです。

> [!NOTE]
> 依存関係をオプションで含めるもう1つの方法は、
> [プラットフォーム固有の依存関係][platform-specific dependencies]を使うことです。フィーチャーを使う代わりに、
> これらはターゲットプラットフォームに基づいて条件付けされます。

[platform-specific dependencies]: specifying-dependencies.md#platform-specific-dependencies

## 依存関係のフィーチャー {#dependency-features}

依存関係のフィーチャーは、依存関係の宣言の中で有効にできます。
`features`キーは、有効にするフィーチャーを示します。

```toml
[dependencies]
# serdeの`derive`フィーチャーを有効にする。
serde = { version = "1.0.118", features = ["derive"] }
```

[`default`フィーチャー](#the-default-feature)は、
`default-features = false`を使って無効にできます。

```toml
[dependencies]
flate2 = { version = "1.0.3", default-features = false, features = ["zlib-rs"] }
```

> [!NOTE]
> これによってデフォルトフィーチャーが無効になることが保証されるとは限りません。
> 別の依存関係が`default-features = false`を指定せずに`flate2`を含めている場合、
> デフォルトフィーチャーは有効になります。詳細については後述の[フィーチャーの
> 統合](#feature-unification)を参照してください。

依存関係のフィーチャーは、`[features]`テーブルでも有効にできます。
構文は`"package-name/feature-name"`です。例を示します。

```toml
[dependencies]
jpeg-decoder = { version = "0.1.20", default-features = false }

[features]
# jpeg-decoderの"rayon"フィーチャーを有効にすることで、並列処理のサポートを有効にする。
parallel = ["jpeg-decoder/rayon"]
```

`"package-name/feature-name"`構文は、`package-name`がオプショナルな依存関係である場合、
それも有効にします。多くの場合、これは望ましい動作ではありません。
`"package-name?/feature-name"`のように`?`を付けると、他の何かがオプショナルな依存関係を
有効にした場合にのみ、指定したフィーチャーが有効になります。

> [!NOTE]
> `?`構文はRust 1.60以降でのみ利用可能です。

例えば、ライブラリにシリアライズのサポートを追加し、それにはいくつかの
オプショナルな依存関係で対応するフィーチャーを有効にする必要があるとしましょう。
これは次のように行えます。

```toml
[dependencies]
serde = { version = "1.0.133", optional = true }
rgb = { version = "0.8.25", optional = true }

[features]
serde = ["dep:serde", "rgb?/serde"]
```

この例では、`serde`フィーチャーを有効にするとserde依存関係が
有効になります。
また、`rgb`依存関係の`serde`フィーチャーも有効になりますが、それは
他の何かが`rgb`依存関係を有効にした場合に限られます。

## コマンドラインのフィーチャーオプション {#command-line-feature-options}

次のコマンドラインフラグを使って、どのフィーチャーを有効にするかを制御できます。

* `--features` _FEATURES_：列挙されたフィーチャーを有効にします。複数のフィーチャーは
  カンマまたはスペースで区切ることができます。スペースを使う場合、シェルから
  Cargoを実行するときは、すべてのフィーチャーを引用符で囲むようにしてください
  （`--features
  "foo bar"`のように）。[ワークスペース][workspace]内の複数のパッケージをビルドする場合、
  `package-name/feature-name`構文を使って特定のワークスペースメンバーのフィーチャーを
  指定できます。
* `--all-features`：コマンドラインで選択されたすべてのパッケージのすべてのフィーチャーを有効にします。
* `--no-default-features`：選択されたパッケージの[`default`
  フィーチャー](#the-default-feature)を有効にしません。

> [!NOTE]
> 詳細については各サブコマンドのドキュメントを確認してください。すべてのフラグがすべてのサブコマンドで利用できるわけではありません。

[workspace]: workspaces.md

## フィーチャーの統合 {#feature-unification}

フィーチャーは、それを定義するパッケージに固有のものです。あるパッケージで
フィーチャーを有効にしても、他のパッケージの同じ名前のフィーチャーが有効になるわけでは
ありません。

ある依存関係が複数のパッケージによって使われている場合、Cargoはその依存関係を
ビルドする際に、その依存関係で有効にされたすべてのフィーチャーの和集合を使います。
これにより、依存関係のコピーが1つだけ使われることが保証されやすくなります。
詳細についてはリゾルバーのドキュメントの[フィーチャーのセクション][features section]を
参照してください。

例えば、[多数の][winapi-features]フィーチャーを使用する[`winapi`]パッケージを
見てみましょう。パッケージが`winapi`の「fileapi」と「handleapi」フィーチャーを
有効にするパッケージ`foo`に依存し、さらに`winapi`の「std」と「winnt」フィーチャーを
有効にする別の依存関係`bar`に依存している場合、`winapi`はこれら4つのフィーチャーが
すべて有効になった状態でビルドされます。

![winapiのフィーチャーの例](../images/winapi-features.svg)

[`winapi`]: https://crates.io/crates/winapi
[winapi-features]: https://github.com/retep998/winapi-rs/blob/0.3.9/Cargo.toml#L25-L431

この結果として、フィーチャーは*加算的*であるべきです。つまり、フィーチャーを
有効にすることで機能が無効になってはならず、フィーチャーをどのように組み合わせて
有効にしても通常は安全であるべきです。フィーチャーは
[SemVer非互換の変更](#semver-compatibility)を持ち込むべきではありません。

例えば、[`no_std`]環境をオプションでサポートしたい場合、`no_std`フィーチャーを
**使わないでください**。代わりに、`std`を*有効にする*`std`フィーチャーを使ってください。
例を示します。

```rust
#![no_std]

#[cfg(feature = "std")]
extern crate std;

#[cfg(feature = "std")]
pub fn function_that_requires_std() {
    // ...
}
```

[`no_std`]: ../../reference/names/preludes.html#the-no_std-attribute
[features section]: resolver.md#features

### 相互に排他的なフィーチャー {#mutually-exclusive-features}

まれに、フィーチャー同士が相互に両立しない場合があります。依存関係グラフ内の
パッケージのすべての使用箇所が協調して、それらを同時に有効にしないように
調整する必要があるため、これは可能な限り避けるべきです。どうしても避けられない場合は、
この状況を検出するためにコンパイルエラーを追加することを検討してください。例を示します。

```rust,ignore
#[cfg(all(feature = "foo", feature = "bar"))]
compile_error!("feature \"foo\" and feature \"bar\" cannot be enabled at the same time");
```

相互に排他的なフィーチャーを使う代わりに、他の選択肢を検討してください。

* 機能を別々のパッケージに分割する。
* 競合がある場合に、[あるフィーチャーを別のフィーチャーより
  優先する][feature-precedence]。[`cfg-if`]パッケージは、より複雑な`cfg`式を
  書くのに役立ちます。
* フィーチャーを同時に有効にできるようにコードを設計し、どちらを使うかは
  実行時のオプションで制御する。例えば、設定ファイル、コマンドライン引数、
  環境変数を使って、どの動作を有効にするかを選択します。

[`cfg-if`]: https://crates.io/crates/cfg-if
[feature-precedence]: features-examples.md#feature-precedence

### 解決されたフィーチャーの調査 {#inspecting-resolved-features}

複雑な依存関係グラフでは、さまざまなパッケージでさまざまなフィーチャーが
どのように有効になっているのかを理解するのが難しい場合があります。[`cargo tree`]コマンドには、
どのフィーチャーが有効になっているかを調査・可視化するのに役立つオプションが
いくつかあります。試してみるとよいオプションをいくつか挙げます。

* `cargo tree -e features`：依存関係グラフ内のフィーチャーを表示します。
  各フィーチャーは、それを有効にしたパッケージとともに表示されます。
* `cargo tree -f "{p} {f}"`：各パッケージで有効になっているフィーチャーを
  カンマ区切りのリストで表示する、よりコンパクトな表示です。
* `cargo tree -e features -i foo`：ツリーを反転させ、指定したパッケージ「foo」に
  フィーチャーがどのように流れ込んでいるかを表示します。グラフ全体を表示すると
  非常に大きくて圧倒されることがあるため、これは便利です。特定のパッケージで
  どのフィーチャーがなぜ有効になっているのかを突き止めようとしているときに
  使ってください。読み方については[`cargo tree`]のページの最後にある例を
  参照してください。

[`cargo tree`]: ../commands/cargo-tree.md

## フィーチャーリゾルバーバージョン2 {#feature-resolver-version-2}

`Cargo.toml`の`resolver`フィールドで、別のフィーチャーリゾルバーを
指定できます。次のようにします。

```toml
[package]
name = "my-package"
version = "1.0.0"
resolver = "2"
```

リゾルバーバージョンの指定の詳細については、[リゾルバーバージョン][resolver versions]の
セクションを参照してください。

バージョン`"2"`のリゾルバーは、統合が望ましくない場合があるいくつかの状況で、
フィーチャーの統合を回避します。正確な状況は[リゾルバーの章][resolver-v2]で
説明されていますが、要するに次の状況で統合を回避します。

* 現在ビルドしていない[ターゲットアーキテクチャー][target]向けの
  [プラットフォーム固有の依存関係][platform-specific dependencies]で有効にされたフィーチャーは無視されます。
* [ビルド依存関係][Build-dependencies]と手続きマクロは、通常の依存関係とフィーチャーを
  共有しません。
* [開発依存関係][Dev-dependencies]は、それを必要とする[Cargoターゲット][target]
  （テストやexampleなど）をビルドする場合を除き、フィーチャーを有効にしません。

一部の状況では、統合を回避することが必要です。例えば、ビルド依存関係が
`std`フィーチャーを有効にし、同じ依存関係が`no_std`環境向けの通常の依存関係としても
使われている場合、`std`を有効にするとビルドが壊れてしまいます。

ただし、欠点の1つは、依存関係が（それぞれ異なるフィーチャーで）複数回ビルドされるため、
ビルド時間が増加する可能性があることです。バージョン`"2"`のリゾルバーを使用する場合は、
全体のビルド時間を短縮するために、複数回ビルドされている依存関係がないか
チェックすることが推奨されます。重複したパッケージを別々のフィーチャーでビルドすることが
*必須*でない場合は、重複したものが同じフィーチャーを持つようになるよう
（そしてCargoが一度だけビルドするよう）、[依存関係の
宣言](#dependency-features)の`features`リストにフィーチャーを追加することを
検討してください。これらの重複した依存関係は、[`cargo tree --duplicates`][`cargo tree`]
コマンドで検出できます。このコマンドは、どのパッケージが複数回ビルドされているかを
表示します。同じバージョンで列挙されているエントリーを探してください。解決された
フィーチャーに関する情報の取得については、[解決されたフィーチャーの
調査](#inspecting-resolved-features)を参照してください。ビルド依存関係については、
`--target`フラグを使ってクロスコンパイルしている場合はこれは必要ありません。
そのシナリオでは、ビルド依存関係は常に通常の依存関係とは別にビルドされるためです。

[target]: ../appendix/glossary.md#target

### リゾルバーバージョン2のコマンドラインフラグ {#resolver-version-2-command-line-flags}

`resolver = "2"`の設定は、`--features`と`--no-default-features`の
[コマンドラインオプション](#command-line-feature-options)の動作も変更します。

バージョン`"1"`では、現在の作業ディレクトリにあるパッケージのフィーチャーしか
有効にできません。例えば、パッケージ`foo`と`bar`を持つワークスペースで、
パッケージ`foo`のディレクトリにいて`cargo build -p bar --features bar-feat`という
コマンドを実行すると、`--features`フラグは`foo`のフィーチャーしか有効にできないため、
失敗します。

`resolver = "2"`では、フィーチャーフラグによって、`-p`および`--workspace`フラグで
コマンドラインで選択された任意のパッケージのフィーチャーを有効にできます。
例を示します。

```sh
# このコマンドは、どのディレクトリにいるかにかかわらず、resolver = "2"で
# 許可される。
cargo build -p foo -p bar --features foo-feat,bar-feat

# この明示的な同等のコマンドは、どのリゾルバーバージョンでも機能する：
cargo build -p foo -p bar --features foo/foo-feat,bar/bar-feat
```

さらに、`resolver = "1"`では、`--no-default-features`フラグは現在のディレクトリにある
パッケージのデフォルトフィーチャーのみを無効にします。バージョン「2」では、
すべてのワークスペースメンバーのデフォルトフィーチャーを無効にします。

[resolver versions]: resolver.md#resolver-versions
[build-dependencies]: specifying-dependencies.md#build-dependencies
[dev-dependencies]: specifying-dependencies.md#development-dependencies
[resolver-v2]: resolver.md#feature-resolver-version-2

## ビルドスクリプト {#build-scripts}

[ビルドスクリプト][Build scripts]は、`CARGO_FEATURE_<name>`環境変数を調べることで、
パッケージでどのフィーチャーが有効になっているかを検出できます。`<name>`は
フィーチャー名を大文字に変換し、`-`を`_`に変換したものです。

[build scripts]: build-scripts.md

## 必須フィーチャー {#required-features}

[`required-features`フィールド][`required-features` field]を使うと、フィーチャーが
有効になっていない場合に特定の[Cargoターゲット][Cargo targets]を無効にできます。
詳細はリンク先のドキュメントを参照してください。

[`required-features` field]: cargo-targets.md#the-required-features-field
[Cargo targets]: cargo-targets.md

## SemVer互換性 {#semver-compatibility}

フィーチャーを有効にすることで、SemVer非互換の変更を持ち込むべきではありません。
例えば、フィーチャーは既存のAPIを、既存の使い方を壊すような形で変更すべきでは
ありません。どのような変更が互換性を持つかについての詳細は
[SemVer互換性の章](semver.md)にあります。

フィーチャーの定義やオプショナルな依存関係を追加・削除する際は注意が必要です。
これらは後方互換性のない変更になる場合があるためです。詳細はSemVer互換性の章の
[Cargoのセクション](semver.md#cargo)にあります。要するに、次のルールに
従ってください。

* 次のことは通常、マイナーリリースで行っても安全です。
  * [新しいフィーチャー][cargo-feature-add]や[オプショナルな依存関係][cargo-dep-add]を追加する。
  * [依存関係で使われるフィーチャーを変更する][cargo-change-dep-feature]。
* 次のことは通常、マイナーリリースで行う**べきではありません**。
  * [フィーチャー][cargo-feature-remove]や[オプショナルな依存関係][cargo-remove-opt-dep]を削除する。
  * [既存の公開コードをフィーチャーの背後に移動する][item-remove]。
  * [フィーチャーリストからフィーチャーを削除する][cargo-feature-remove-another]。

注意点と例についてはリンク先を参照してください。

[cargo-change-dep-feature]: semver.md#cargo-change-dep-feature
[cargo-dep-add]: semver.md#cargo-dep-add
[cargo-feature-add]: semver.md#cargo-feature-add
[item-remove]: semver.md#item-remove
[cargo-feature-remove]: semver.md#cargo-feature-remove
[cargo-remove-opt-dep]: semver.md#cargo-remove-opt-dep
[cargo-feature-remove-another]: semver.md#cargo-feature-remove-another

## フィーチャーのドキュメントと発見 {#feature-documentation-and-discovery}

パッケージで利用可能なフィーチャーを文書化することが推奨されます。
これは、`lib.rs`の先頭に[ドキュメントコメント][doc comments]を追加することで行えます。
例として、[regexクレートのソース][regex crate source]を参照してください。これをレンダリングしたものは
[docs.rs][regex-docs-rs]で見ることができます。ユーザーガイドなどの他のドキュメントがある場合は、
そこにドキュメントを追加することを検討してください（例えば、[serde.rs]を参照）。
バイナリプロジェクトがある場合は、READMEやプロジェクトの他のドキュメントで
フィーチャーを文書化することを検討してください（例えば、[sccache]を参照）。

フィーチャーを明確に文書化することで、「不安定」とみなされるフィーチャーや、
使うべきでないフィーチャーについての期待を設定できます。例えば、オプショナルな依存関係が
あるものの、ユーザーにそのオプショナルな依存関係をフィーチャーとして明示的に
列挙してほしくない場合は、文書化された一覧から除外してください。

[docs.rs]で公開されるドキュメントは、`Cargo.toml`のメタデータを使って、
ドキュメントのビルド時にどのフィーチャーを有効にするかを制御できます。
詳細については[docs.rsのメタデータのドキュメント][docs.rs metadata documentation]を参照してください。

> [!NOTE]
> Rustdocには、特定のAPIを使うためにどのフィーチャーが必要かを示す注釈を
> ドキュメントに付けるための実験的なサポートがあります。詳細は
> `doc_cfg`のドキュメントを参照してください。その例が[`syn`の
> ドキュメント][`syn` documentation]で、それを使うためにどのフィーチャーが
> 必要かを示す色付きのボックスを見ることができます。

[docs.rs metadata documentation]: https://docs.rs/about/metadata
[docs.rs]: https://docs.rs/
[serde.rs]: https://serde.rs/feature-flags.html
[doc comments]: ../../rustdoc/how-to-write-documentation.html
[regex crate source]: https://github.com/rust-lang/regex/blob/1.4.2/src/lib.rs#L488-L583
[regex-docs-rs]: https://docs.rs/regex/1.4.2/regex/#crate-features
[sccache]: https://github.com/mozilla/sccache/blob/0.2.13/README.md#build-requirements
[`syn` documentation]: https://docs.rs/syn/1.0.54/syn/#modules

### フィーチャーの発見 {#discovering-features}

フィーチャーがライブラリのAPIで文書化されていると、ユーザーはどのフィーチャーが
利用可能で、それらが何をするのかを発見しやすくなります。パッケージのフィーチャーの
ドキュメントが簡単に手に入らない場合は、`Cargo.toml`ファイルを見ることもできますが、
それを探し出すのが難しいこともあります。[crates.io]のクレートのページには、
利用可能であればソースリポジトリへのリンクがあります。
[`cargo vendor`]や[cargo-clone-crate]などのツールを使って、ソースをダウンロードして
調べることもできます。

[`cargo vendor`]: ../commands/cargo-vendor.md
[cargo-clone-crate]: https://crates.io/crates/cargo-clone-crate

## フィーチャーの組み合わせ {#feature-combinations}

フィーチャーは条件付きコンパイルの一形態であるため、100%カバーするには指数関数的な数の設定とテストケースが必要になります。デフォルトでは、テスト、ドキュメント、そして[Clippy](https://github.com/rust-lang/rust-clippy)などのその他のツールは、デフォルトのフィーチャーセットでのみ実行されます。

さまざまなフィーチャーの組み合わせに関して、戦略とツールを検討することをおすすめします --- 時間やリソース、そして特定のシナリオをカバーすることの費用対効果と合わせて、プロジェクトごとに要件は異なります。一般的な設定としては、デフォルトフィーチャーあり／なし、特定のフィーチャーの組み合わせ、あるいはフィーチャーのすべての組み合わせなどがあります。
