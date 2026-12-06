# Cargoターゲット {#cargo-targets}

Cargoパッケージは、クレートにコンパイルできるソースファイルに対応する*ターゲット*で
構成されます。パッケージは[ライブラリ](#library)、[バイナリ](#binaries)、
[example](#examples)、[テスト](#tests)、[ベンチマーク](#benchmarks)の
ターゲットを持つことができます。ターゲットの一覧は`Cargo.toml`マニフェストで設定でき、
多くの場合、ソースファイルの[ディレクトリレイアウト][package layout]から
[自動的に推論されます](#target-auto-discovery)。

ターゲットの設定の詳細については、後述の[ターゲットの設定](#configuring-a-target)を
参照してください。

## ライブラリ {#library}

ライブラリターゲットは、他のライブラリや実行ファイルから使用・リンクできる「ライブラリ」を
定義します。ファイル名のデフォルトは`src/lib.rs`で、ライブラリの名前のデフォルトは
パッケージ名のダッシュをアンダースコアに置き換えたものです。1つのパッケージが持てる
ライブラリは1つだけです。ライブラリの設定は`Cargo.toml`の`[lib]`テーブルで
[カスタマイズ][customized]できます。

```toml
# Cargo.tomlでライブラリをカスタマイズする例。
[lib]
crate-type = ["cdylib"]
bench = false
```

## バイナリ {#binaries}

バイナリターゲットは、コンパイル後に実行できる実行可能プログラムです。
バイナリのソースは`src/main.rs`、および／または[`src/bin/`
ディレクトリ][package layout]に置くことができます。`src/main.rs`の場合、デフォルトの
バイナリ名はパッケージ名です。各バイナリの設定は`Cargo.toml`の`[[bin]]`テーブルで
[カスタマイズ][customized]できます。

バイナリはパッケージのライブラリの公開APIを使用できます。また、`Cargo.toml`で定義された
[`[dependencies]`][dependencies]ともリンクされます。

個々のバイナリは、[`cargo run`]コマンドに`--bin
<bin-name>`オプションを付けて実行できます。[`cargo install`]を使うと、
実行ファイルを共通の場所にコピーできます。

```toml
# Cargo.tomlでバイナリをカスタマイズする例。
[[bin]]
name = "cool-tool"
test = false
bench = false

[[bin]]
name = "frobnicator"
required-features = ["frobnicate"]
```

## example {#examples}

[`examples`ディレクトリ][package layout]の下にあるファイルは、ライブラリが提供する
機能の使用例です。コンパイルされると、[`target/debug/examples`ディレクトリ][build cache]に
置かれます。

exampleはパッケージのライブラリの公開APIを使用できます。また、`Cargo.toml`で定義された
[`[dependencies]`][dependencies]および[`[dev-dependencies]`][dev-dependencies]とも
リンクされます。

デフォルトでは、exampleは（`main()`関数を持つ）実行可能なバイナリです。
[`crate-type`フィールド](#the-crate-type-field)を指定すると、exampleを
ライブラリとしてコンパイルできます。

```toml
[[example]]
name = "foo"
crate-type = ["staticlib"]
```

個々の実行可能なexampleは、[`cargo run`]コマンドに`--example <example-name>`
オプションを付けて実行できます。ライブラリのexampleは、[`cargo build`]に
`--example <example-name>`オプションを付けてビルドできます。[`cargo install`]に
`--example <example-name>`オプションを付けると、実行可能なバイナリを
共通の場所にコピーできます。exampleは、ビットロット（放置による劣化）から守るために
デフォルトで[`cargo test`]によってコンパイルされます。exampleに[`cargo test`]で
実行したい`#[test]`関数がある場合は、[`test`フィールド](#the-test-field)を
`true`に設定してください。

## テスト {#tests}

Cargoプロジェクトには、2つのスタイルのテストがあります。

* *ユニットテスト*：ライブラリやバイナリ（または[`test`フィールド](#the-test-field)で
  有効化された任意のターゲット）内にある、[`#[test]`
  属性][test-attribute]が付けられた関数です。これらのテストは、定義されているターゲット内の
  非公開APIにアクセスできます。
* *結合テスト*：同じく`#[test]`関数を含む別個の実行可能バイナリで、
  プロジェクトのライブラリとリンクされ、その*公開*APIにアクセスできます。

テストは[`cargo test`]コマンドで実行されます。デフォルトでは、Cargoと`rustc`は
[libtestハーネス][libtest harness]を使用します。これは、[`#[test]`属性][test-attribute]が
付けられた関数を収集して並列に実行し、各テストの成功と失敗を報告する役割を担います。
別のハーネスやテスト戦略を使いたい場合は、[`harness`
フィールド](#the-harness-field)を参照してください。

> [!NOTE]
> Cargoには、もう1つの特別なスタイルのテストがあります：
> [ドキュメンテーションテスト][documentation examples]です。
> これらは`rustdoc`によって処理され、実行モデルが少し異なります。
> 詳細については[`cargo test`][cargo-test-documentation-tests]を参照してください。

[libtest harness]: ../../rustc/tests/index.html
[cargo-test-documentation-tests]: ../commands/cargo-test.md#documentation-tests

### 結合テスト {#integration-tests}

[`tests`ディレクトリ][package layout]の下にあるファイルは結合テストです。
[`cargo test`]を実行すると、Cargoはこれらの各ファイルを別個のクレートとして
コンパイルし、実行します。

結合テストはパッケージのライブラリの公開APIを使用できます。また、`Cargo.toml`で定義された
[`[dependencies]`][dependencies]および[`[dev-dependencies]`][dev-dependencies]とも
リンクされます。

複数の結合テストの間でコードを共有したい場合は、`tests/common/mod.rs`のような
別のモジュールに置き、各テストで`mod common;`と書いてインポートできます。

各結合テストは別個の実行可能バイナリになり、[`cargo
test`]はそれらを逐次的に実行します。場合によってはこれが非効率になることがあります。
コンパイルに時間がかかったり、テストの実行時に複数のCPUを十分に活用できなかったり
するためです。結合テストが多数ある場合は、結合テストを1つにまとめ、テストを
複数のモジュールに分割することを検討するとよいでしょう。libtestハーネスは
`#[test]`が付けられたすべての関数を自動的に見つけ、並列に実行します。
[`cargo test`]にモジュール名を渡すと、そのモジュール内のテストだけを実行できます。

結合テストがある場合、バイナリターゲットは自動的にビルドされます。これにより、
結合テストがバイナリを実行してその動作を検証できます。結合テストのビルド時と
実行時には`CARGO_BIN_EXE_<name>`[環境変数][environment variable]が設定されるため、
[`env`マクロ][`env` macro]や[`var`関数][`var` function]を使って実行ファイルの場所を
特定できます。

[environment variable]: environment-variables.md#environment-variables-cargo-sets-for-crates
[`env` macro]: ../../std/macro.env.html
[`var` function]: ../../std/env/fn.var.html

## ベンチマーク {#benchmarks}

ベンチマークは、[`cargo bench`]コマンドを使ってコードのパフォーマンスを
テストする手段を提供します。ベンチマークは[テスト](#tests)と同じ構造に従い、
各ベンチマーク関数には`#[bench]`属性が付けられます。
テストと同様に、次のようになります。

* ベンチマークは[`benches`ディレクトリ][package layout]に置かれます。
* ライブラリやバイナリ内で定義されたベンチマーク関数は、定義されているターゲット内の
  *非公開*APIにアクセスできます。`benches`ディレクトリ内のベンチマークは
  *公開*APIを使用できます。
* [`bench`フィールド](#the-bench-field)を使うと、デフォルトでベンチマークを
  行うターゲットを定義できます。
* [`harness`フィールド](#the-harness-field)を使うと、組み込みのハーネスを
  無効にできます。

> [!NOTE]
> [`#[bench]`
> 属性](../../unstable-book/library-features/test.html)は現在
> 不安定であり、[nightlyチャンネル][nightly channel]でのみ利用できます。
> stableチャンネルでベンチマークを実行するのに役立つパッケージが
> [crates.io](https://crates.io/keywords/benchmark)にいくつかあります。
> 例えば[Criterion](https://crates.io/crates/criterion)などです。

## ターゲットの設定 {#configuring-a-target}

`Cargo.toml`の`[lib]`、`[[bin]]`、`[[example]]`、`[[test]]`、`[[bench]]`の
各セクションはすべて、ターゲットのビルド方法を指定するための同様の設定を
サポートしています。`[[bin]]`のような二重の角括弧のセクションは
[TOMLのテーブルの配列](https://toml.io/en/v1.0.0-rc.3#array-of-tables)であり、
つまり`[[bin]]`セクションを複数書いてクレート内に複数の実行ファイルを作ることができます。
ライブラリは1つしか指定できないため、`[lib]`は通常のTOMLテーブルです。

以下は各ターゲットのTOML設定の概要で、各フィールドについては後で詳しく
説明します。

```toml
[lib]
name = "foo"           # ターゲットの名前。
path = "src/lib.rs"    # ターゲットのソースファイル。
test = true            # デフォルトでテストされる。
doctest = true         # ドキュメントの例がデフォルトでテストされる。
bench = true           # デフォルトでベンチマークされる。
doc = true             # デフォルトでドキュメント化される。
proc-macro = false     # 手続きマクロライブラリの場合は`true`に設定する。
harness = true         # libtestハーネスを使用する。
crate-type = ["lib"]   # 生成するクレートタイプ。
required-features = [] # このターゲットのビルドに必要なフィーチャー（libには適用されない）。
```

### `name`フィールド {#the-name-field}

`name`フィールドはターゲットの名前を指定し、これは生成される成果物の
ファイル名に対応します。ライブラリの場合、これは依存する側がそれを参照するために
使うクレート名です。

ライブラリターゲットの場合、デフォルトはパッケージ名のダッシュをアンダースコアに
置き換えたものです。デフォルトのバイナリ（`src/main.rs`）の場合も、デフォルトは
パッケージ名ですが、ダッシュは置き換えられません。
[自動検出された](#target-auto-discovery)ターゲットの場合、デフォルトは
ディレクトリ名またはファイル名です。

これは`[lib]`以外のすべてのターゲットで必須です。

### `path`フィールド {#the-path-field}

`path`フィールドは、クレートのソースがある場所を`Cargo.toml`ファイルからの
相対パスで指定します。

指定されていない場合は、ターゲット名に基づいて[推論されたパス](#target-auto-discovery)が
使われます。

### `test`フィールド {#the-test-field}

`test`フィールドは、ターゲットが[`cargo test`]によってデフォルトでテストされるかどうかを
示します。lib、bin、testのデフォルトは`true`です。

> [!NOTE]
> exampleは、コンパイルできる状態を保つために[`cargo test`]によってデフォルトでビルドされますが、
> デフォルトでは*テスト*されません。exampleに`test =
> true`を設定すると、テストとしてもビルドされ、example内で定義された
> [`#[test]`][test-attribute]関数が実行されます。

### `doctest`フィールド {#the-doctest-field}

`doctest`フィールドは、[ドキュメントの例][documentation examples]が[`cargo test`]によって
デフォルトでテストされるかどうかを示します。これはライブラリにのみ関係し、
他のセクションには効果がありません。ライブラリのデフォルトは`true`です。

### `bench`フィールド {#the-bench-field}

`bench`フィールドは、ターゲットが[`cargo bench`]によってデフォルトでベンチマークされるか
どうかを示します。lib、bin、ベンチマークのデフォルトは`true`です。

### `doc`フィールド {#the-doc-field}

`doc`フィールドは、ターゲットが[`cargo doc`]によって生成されるドキュメントに
デフォルトで含まれるかどうかを示します。ライブラリとバイナリのデフォルトは`true`です。

> [!NOTE]
> バイナリの名前がlibターゲットと同じ場合、そのバイナリはスキップされます。

### `plugin`フィールド {#the-plugin-field}

このオプションは非推奨であり、使用されていません。

### `proc-macro`フィールド {#the-proc-macro-field}

`proc-macro`フィールドは、ライブラリが[手続きマクロ][procedural macro]
（[リファレンス][proc-macro-reference]）であることを示します。これは`[lib]`
ターゲットに対してのみ有効です。

### `harness`フィールド {#the-harness-field}

`harness`フィールドは、[`--test`フラグ][`--test` flag]が`rustc`に渡されることを示します。
これにより、[`#[test]`
属性][test-attribute]が付けられたテストや`#[bench]`属性が付けられたベンチマークを
収集して実行するドライバーであるlibtestライブラリが自動的に含まれます。
デフォルトはすべてのターゲットで`true`です。

`false`に設定した場合、テストとベンチマークを実行する`main()`関数を
自分で定義する必要があります。

ハーネスが有効かどうかにかかわらず、テストでは[`cfg(test)`条件式][cfg-test]が
有効になります。

### `crate-type`フィールド {#the-crate-type-field}

`crate-type`フィールドは、ターゲットによって生成される[クレートタイプ][crate types]を
定義します。これは文字列の配列であり、1つのターゲットに対して複数のクレートタイプを
指定できます。これはライブラリとexampleに対してのみ指定できます。
バイナリ、テスト、ベンチマークは常に「bin」クレートタイプです。
デフォルトは次のとおりです。

ターゲット | クレートタイプ
-------|-----------
通常のライブラリ | `"lib"`
手続きマクロライブラリ | `"proc-macro"`
example | `"bin"`

利用可能なオプションは`bin`、`lib`、`rlib`、`dylib`、`cdylib`、
`staticlib`、`proc-macro`です。さまざまなクレートタイプの詳細については、
[Rustリファレンスマニュアル][crate types]を参照してください。

### `required-features`フィールド {#the-required-features-field}

`required-features`フィールドは、ターゲットのビルドに必要な[フィーチャー][features]を
指定します。必須フィーチャーのいずれかが有効になっていない場合、そのターゲットは
スキップされます。これは`[[bin]]`、`[[bench]]`、`[[test]]`、`[[example]]`の
各セクションにのみ関係し、`[lib]`には効果がありません。

```toml
[features]
# ...
postgres = []
sqlite = []
tools = []

[[bin]]
name = "my-pg-tool"
required-features = ["postgres", "tools"]
```

### `edition`フィールド {#the-edition-field}

`edition`フィールドは、ターゲットが使用する[Rustエディション][Rust edition]を定義します。
指定されていない場合、デフォルトは`[package]`の[`edition`フィールド][package-edition]です。

> [!IMPORTANT]
> このフィールドは非推奨であり、将来のエディションで削除されます

## ターゲットの自動検出 {#target-auto-discovery}

デフォルトでは、Cargoはファイルシステム上の[ファイルのレイアウト][package layout]に
基づいて、ビルドするターゲットを自動的に決定します。`[lib]`、`[[bin]]`、`[[test]]`、
`[[bench]]`、`[[example]]`などのターゲット設定テーブルを使うと、標準のディレクトリ
レイアウトに従わない追加のターゲットを加えることができます。

自動的なターゲット検出を無効にして、手動で設定したターゲットだけを
ビルドするようにできます。`[package]`セクションで`autolib`、`autobins`、`autoexamples`、
`autotests`、`autobenches`のキーを`false`に設定すると、対応する種類のターゲットの
自動検出が無効になります。

```toml
[package]
# ...
autolib = false
autobins = false
autoexamples = false
autotests = false
autobenches = false
```

自動検出の無効化が必要になるのは、特殊な状況に限られるはずです。例えば、
`bin`という名前の*モジュール*を持たせたいライブラリがある場合、Cargoは通常
`bin`ディレクトリ内のものを実行ファイルとしてコンパイルしようとするため、
問題になります。このシナリオのレイアウト例を以下に示します。

```text
├── Cargo.toml
└── src
    ├── lib.rs
    └── bin
        └── mod.rs
```

Cargoが`src/bin/mod.rs`を実行ファイルとして推論しないようにするには、
`Cargo.toml`で`autobins = false`を設定して自動検出を無効にします。

```toml
[package]
# …
autobins = false
```

> [!NOTE]
> 2015エディションのパッケージでは、`Cargo.toml`で少なくとも1つのターゲットが
> 手動で定義されている場合、自動検出のデフォルトは`false`です。
> 2018エディション以降では、デフォルトは常に`true`です。

> **MSRV:** `autobins`、`autoexamples`、`autotests`、`autobenches`は1.27以降で考慮されます

> **MSRV:** `autolib`は1.83以降で考慮されます

[Build cache]: build-cache.md
[Rust Edition]: ../../edition-guide/index.html
[`--test` flag]: ../../rustc/command-line-arguments.html#option-test
[`cargo bench`]: ../commands/cargo-bench.md
[`cargo build`]: ../commands/cargo-build.md
[`cargo doc`]: ../commands/cargo-doc.md
[`cargo install`]: ../commands/cargo-install.md
[`cargo run`]: ../commands/cargo-run.md
[`cargo test`]: ../commands/cargo-test.md
[cfg-test]: ../../reference/conditional-compilation.html#test
[crate types]: ../../reference/linkage.html
[crates.io]: https://crates.io/
[customized]: #configuring-a-target
[dependencies]: specifying-dependencies.md
[dev-dependencies]: specifying-dependencies.md#development-dependencies
[documentation examples]: ../../rustdoc/documentation-tests.html
[features]: features.md
[nightly channel]: ../../book/appendix-07-nightly-rust.html
[package layout]: ../guide/project-layout.md
[package-edition]: manifest.md#the-edition-field
[proc-macro-reference]: ../../reference/procedural-macros.html
[procedural macro]: ../../book/ch19-06-macros.html
[test-attribute]: ../../reference/attributes/testing.html#the-test-attribute
