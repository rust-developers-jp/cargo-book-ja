# マニフェストの形式 {#the-manifest-format}

各パッケージの`Cargo.toml`ファイルは、その*マニフェスト*と呼ばれます。
これは[TOML]形式で書かれます。
パッケージのコンパイルに必要なメタデータが含まれています。
cargoがマニフェストファイルをどのように見つけるかについての詳細は、`cargo locate-project`のセクションを確認してください。

すべてのマニフェストファイルは、次のセクションで構成されます。

* [`cargo-features`](unstable.md) --- 不安定な、nightly専用の機能。
* [`[package]`](#the-package-section) --- パッケージを定義します。
  * [`name`](#the-name-field) --- パッケージの名前。
  * [`version`](#the-version-field) --- パッケージのバージョン。
  * [`authors`](#the-authors-field) --- パッケージの作者（非推奨）。
  * [`edition`](#the-edition-field) --- Rustのエディション。
  * [`rust-version`](rust-version.md) --- 最小のサポート対象Rustバージョン。
  * [`description`](#the-description-field) --- パッケージの説明。
  * [`documentation`](#the-documentation-field) --- パッケージのドキュメントのURL。
  * [`readme`](#the-readme-field) --- パッケージのREADMEファイルへのパス。
  * [`homepage`](#the-homepage-field) --- パッケージのホームページのURL。
  * [`repository`](#the-repository-field) --- パッケージのソースリポジトリのURL。
  * [`license`](#the-license-and-license-file-fields) --- パッケージのライセンス。
  * [`license-file`](#the-license-and-license-file-fields) --- ライセンスの本文へのパス。
  * [`keywords`](#the-keywords-field) --- パッケージのキーワード。
  * [`categories`](#the-categories-field) --- パッケージのカテゴリー。
  * [`workspace`](#the-workspace-field) --- パッケージのワークスペースへのパス。
  * [`build`](#the-build-field) --- パッケージのビルドスクリプトへのパス。
  * [`links`](#the-links-field) --- パッケージがリンクするネイティブライブラリの名前。
  * [`exclude`](#the-exclude-and-include-fields) --- 公開時に除外するファイル。
  * [`include`](#the-exclude-and-include-fields) --- 公開時に含めるファイル。
  * [`publish`](#the-publish-field) --- パッケージの公開を防ぐために使えます。
  * [`metadata`](#the-metadata-table) --- 外部ツール用の追加設定。
  * [`default-run`](#the-default-run-field) --- [`cargo run`]で実行するデフォルトのバイナリ。
  * [`autolib`](cargo-targets.md#target-auto-discovery) --- ライブラリの自動検出を無効にします。
  * [`autobins`](cargo-targets.md#target-auto-discovery) --- バイナリの自動検出を無効にします。
  * [`autoexamples`](cargo-targets.md#target-auto-discovery) --- 例の自動検出を無効にします。
  * [`autotests`](cargo-targets.md#target-auto-discovery) --- テストの自動検出を無効にします。
  * [`autobenches`](cargo-targets.md#target-auto-discovery) --- ベンチマークの自動検出を無効にします。
  * [`resolver`](resolver.md#resolver-versions) --- 使用する依存関係リゾルバーを設定します。
* ターゲットテーブル:（設定については[構成](cargo-targets.md#configuring-a-target)を参照）
  * [`[lib]`](cargo-targets.md#library) --- ライブラリターゲットの設定。
  * [`[[bin]]`](cargo-targets.md#binaries) --- バイナリターゲットの設定。
  * [`[[example]]`](cargo-targets.md#examples) --- 例のターゲットの設定。
  * [`[[test]]`](cargo-targets.md#tests) --- テストターゲットの設定。
  * [`[[bench]]`](cargo-targets.md#benchmarks) --- ベンチマークターゲットの設定。
* 依存関係テーブル:
  * [`[dependencies]`](specifying-dependencies.md) --- パッケージのライブラリの依存関係。
  * [`[dev-dependencies]`](specifying-dependencies.md#development-dependencies) --- 例、テスト、ベンチマーク用の依存関係。
  * [`[build-dependencies]`](specifying-dependencies.md#build-dependencies) --- ビルドスクリプト用の依存関係。
  * [`[target]`](specifying-dependencies.md#platform-specific-dependencies) --- プラットフォーム固有の依存関係。
* [`[badges]`](#the-badges-section) --- レジストリに表示するバッジ。
* [`[features]`](features.md) --- 条件付きコンパイルのフィーチャー。
* [`[lints]`](#the-lints-section) --- このパッケージのリンターを設定します。
* [`[hints]`](#the-hints-section) --- このパッケージのコンパイルに関するヒントを提供します。
* [`[patch]`](overriding-dependencies.md#the-patch-section) --- 依存関係をオーバーライドします。
* [`[replace]`](overriding-dependencies.md#the-replace-section) --- 依存関係をオーバーライドします（非推奨）。
* [`[profile]`](profiles.md) --- コンパイラーの設定と最適化。
* [`[workspace]`](workspaces.md) --- ワークスペースの定義。

## `[package]`セクション {#the-package-section}

`Cargo.toml`の最初のセクションは`[package]`です。

```toml
[package]
name = "hello_world" # パッケージの名前
version = "0.1.0"    # 現在のバージョン。semverに従う
```

Cargoが必須とする唯一のフィールドは[`name`](#the-name-field)です。
レジストリに公開する場合、レジストリが追加のフィールドを要求することがあります。
[crates.io]に公開するための要件については、以下の注記と[公開の章][publishing]を参照してください。

### `name`フィールド {#the-name-field}

パッケージ名は、パッケージを参照するために使われる識別子です。
他のパッケージの依存関係として記載する際や、推測されるlibターゲットとbinターゲットのデフォルト名として使われます。

名前には[英数字][alphanumeric]、`-`、`_`の文字のみを使わなければならず、空にすることはできません。

[`cargo new`]と[`cargo init`]は、有効なRustの識別子であり、キーワードではないことを強制するなど、
パッケージ名に追加の制限を課すことに注意してください。
[crates.io]はさらに多くの制限を課しており、例えば次のようなものがあります。

- ASCII文字のみが許可されます。
- 予約された名前を使わないでください。
- 「nul」のようなWindowsの特殊な名前を使わないでください。
- 長さは最大64文字にしてください。

[alphanumeric]: ../../std/primitive.char.html#method.is_alphanumeric

### `version`フィールド {#the-version-field}

`version`フィールドは、[SemVer]仕様に従った形式で記述します。

バージョンは、メジャーバージョン、マイナーバージョン、パッチバージョンの3つの数値部分を持たなければなりません。

`1.0.0-alpha`のように、ダッシュの後にプレリリース部分を追加できます。
プレリリース部分は、ピリオドで区切って別々の要素を区別できます。
数値の要素は数値として比較され、それ以外はすべて辞書順で比較されます。
例えば、`1.0.0-alpha.11`は`1.0.0-alpha.4`より大きいです。

`1.0.0+21AF26D3`のように、プラスの後にメタデータ部分を追加できます。
これは情報提供のみを目的としたもので、一般にCargoでは無視されます。

Cargoには[セマンティックバージョニング](https://semver.org/)の概念が組み込まれているため、
バージョンは、ゼロでない最も左のメジャー/マイナー/パッチの要素が同じであれば、[互換性がある](semver.md)とみなされます。
Cargoがバージョンを使って依存関係をどのように解決するかについての詳細は、[リゾルバー][Resolver]の章を参照してください。

このフィールドは省略可能で、デフォルトは`0.0.0`です。
パッケージを公開するにはこのフィールドが必要です。

> **MSRV:** 1.75より前は、このフィールドは必須でした

[SemVer]: https://semver.org
[Resolver]: resolver.md
[SemVer compatibility]: semver.md

### `authors`フィールド {#the-authors-field}

> [!IMPORTANT]
> このフィールドは非推奨です。

省略可能な`authors`フィールドは、パッケージの「作者」とみなされる人や組織を配列で列挙します。
各作者のエントリーの末尾には、山括弧で囲んだメールアドレスを含めることもできます。

```toml
[package]
# ...
authors = ["Graydon Hoare", "Fnu Lnu <no-reply@rust-lang.org>"]
```

このフィールドは、後方互換性のために、パッケージのメタデータや、`build.rs`内の`CARGO_PKG_AUTHORS`環境変数で公開されます。

### `edition`フィールド {#the-edition-field}

`edition`キーは、パッケージがどの[Rustエディション][Rust Edition]でコンパイルされるかに影響する、省略可能なキーです。
`[package]`で`edition`キーを設定すると、テストスイート、ベンチマーク、バイナリ、例など、
パッケージ内のすべてのターゲット/クレートに影響します。

```toml
[package]
# ...
edition = "2024"
```

ほとんどのマニフェストでは、[`cargo new`]によって`edition`フィールドに最新の安定版エディションが自動的に記入されます。
現在、`cargo new`はデフォルトで2024エディションのマニフェストを作成します。

`Cargo.toml`に`edition`フィールドがない場合は、後方互換性のために2015エディションとみなされます。
[`cargo new`]で作成されたマニフェストはすべて、`edition`に新しい値が明示的に指定されているため、
この歴史的なフォールバックは使われないことに注意してください。

### `rust-version`フィールド {#the-rust-version-field}

`rust-version`フィールドは、パッケージがサポートするRustツールチェーンのバージョンをcargoに伝えます。
詳細については[Rustバージョンの章](rust-version.md)を参照してください。

### `description`フィールド {#the-description-field}

descriptionは、パッケージについての短い紹介文です。
[crates.io]は、これをパッケージとともに表示します。
これはプレーンテキスト（Markdownではない）にすべきです。

```toml
[package]
# ...
description = "A short description of my package"
```

> [!NOTE]
> [crates.io]では、`description`の設定が必須です。

### `documentation`フィールド {#the-documentation-field}

`documentation`フィールドは、クレートのドキュメントをホストしているウェブサイトのURLを指定します。
マニフェストファイルでURLが指定されていない場合、ドキュメントがビルドされて利用可能になっていれば
（[docs.rsのキュー][docs.rs queue]を参照）、[crates.io]は自動的にクレートを対応する[docs.rs]のページにリンクします。

```toml
[package]
# ...
documentation = "https://docs.rs/bitflags"
```

[docs.rs queue]: https://docs.rs/releases/queue

### `readme`フィールド {#the-readme-field}

`readme`フィールドは、パッケージのルートにある、パッケージに関する一般的な情報を含むファイルへのパス
（この`Cargo.toml`からの相対パス）にすべきです。
このファイルは、公開時にレジストリに転送されます。
[crates.io]はこれをMarkdownとして解釈し、クレートのページに表示します。

```toml
[package]
# ...
readme = "README.md"
```

このフィールドに値が指定されておらず、パッケージのルートに`README.md`、`README.txt`、`README`という名前のファイルが存在する場合は、
そのファイルの名前が使われます。
このフィールドを`false`に設定すると、この挙動を抑制できます。
このフィールドが`true`に設定されている場合は、デフォルト値として`README.md`が想定されます。

### `homepage`フィールド {#the-homepage-field}

`homepage`フィールドは、パッケージのホームページであるサイトへのURLにすべきです。

```toml
[package]
# ...
homepage = "https://serde.rs"
```

`homepage`には、ソースリポジトリやAPIドキュメント以外に、クレート専用のウェブサイトがある場合にのみ値を設定すべきです。
`homepage`を、`documentation`や`repository`の値と重複させないでください。

### `repository`フィールド {#the-repository-field}

`repository`フィールドは、パッケージのソースリポジトリへのURLにすべきです。

```toml
[package]
# ...
repository = "https://github.com/rust-lang/cargo"
```

### `license`と`license-file`フィールド {#the-license-and-license-file-fields}

`license`フィールドには、パッケージがリリースされているソフトウェアライセンスの名前を記述します。
`license-file`フィールドには、ライセンスの本文を含むファイルへのパス（この`Cargo.toml`からの相対パス）を記述します。

[crates.io]は、`license`フィールドを[SPDX 2.3ライセンス式][spdx-2.3-license-expressions]として解釈します。
名前は、[SPDXライセンスリスト3.20][spdx-license-list-3.20]にある既知のライセンスでなければなりません。
詳細については[SPDXのサイト][SPDX site]を参照してください。

SPDXライセンス式は、複数のライセンスを組み合わせるためのANDとOR演算子をサポートしています。[^slash]

```toml
[package]
# ...
license = "MIT OR Apache-2.0"
```

`OR`を使うと、ユーザーがどちらかのライセンスを選べることを示します。
`AND`を使うと、ユーザーが両方のライセンスに同時に従わなければならないことを示します。
`WITH`演算子は、特別な例外を伴うライセンスを示します。
いくつかの例:

* `MIT OR Apache-2.0`
* `LGPL-2.1-only AND MIT AND BSD-2-Clause`
* `GPL-2.0-or-later WITH Bison-exception-2.2`

パッケージが非標準のライセンスを使っている場合は、`license`フィールドの代わりに`license-file`フィールドを指定できます。

```toml
[package]
# ...
license-file = "LICENSE.txt"
```

> [!NOTE]
> [crates.io]では、`license`か`license-file`のどちらかの設定が必須です。

[^slash]: 以前は複数のライセンスを`/`で区切ることができましたが、その使い方は非推奨です。

### `keywords`フィールド {#the-keywords-field}

`keywords`フィールドは、このパッケージを説明する文字列の配列です。
これはレジストリでパッケージを検索する際に役立ち、このクレートを誰かが見つけるのに役立つ任意の単語を選べます。

```toml
[package]
# ...
keywords = ["gamedev", "graphics"]
```

> [!NOTE]
> [crates.io]では、キーワードは最大5個までです。
> 各キーワードはASCIIテキストで、最大20文字であり、英数字で始まり、
> 文字、数字、`_`、`-`、`+`のみを含まなければなりません。

### `categories`フィールド {#the-categories-field}

`categories`フィールドは、このパッケージが属するカテゴリーの文字列の配列です。

```toml
categories = ["command-line-utilities", "development-tools::cargo-plugins"]
```

> [!NOTE]
> [crates.io]では、カテゴリーは最大5個までです。
> 各カテゴリーは<https://crates.io/category_slugs>で利用可能な文字列のいずれかと一致すべきであり、
> 完全に一致しなければなりません。

### `workspace`フィールド {#the-workspace-field}

`workspace`フィールドを使うと、このパッケージがメンバーとなるワークスペースを設定できます。
指定されていない場合は、ファイルシステムを上方向にたどって最初に見つかった`[workspace]`を持つCargo.tomlと推測されます。
これを設定するのは、メンバーがワークスペースルートのサブディレクトリ内にない場合に便利です。

```toml
[package]
# ...
workspace = "path/to/workspace/root"
```

マニフェストですでに`[workspace]`テーブルが定義されている場合、このフィールドは指定できません。
つまり、クレートは、ワークスペースのルートクレート（`[workspace]`を含む）であると同時に、
別のワークスペースのメンバークレート（`package.workspace`を含む）であることはできません。

詳細については、[ワークスペースの章](workspaces.md)を参照してください。

### `build`フィールド {#the-build-field}

`build`フィールドは、ネイティブコードをビルドするための[ビルドスクリプト][build script]である、パッケージのルートにあるファイルを指定します。
詳細は[ビルドスクリプトのガイド][build script]にあります。

[build script]: build-scripts.md

```toml
[package]
# ...
build = "build.rs"
```

デフォルトは`"build.rs"`で、パッケージのルートにある`build.rs`という名前のファイルからスクリプトを読み込みます。
別のファイルへのパスを指定するには`build = "custom_build_name.rs"`を、
ビルドスクリプトの自動検出を無効にするには`build = false`を使います。

### `links`フィールド {#the-links-field}

`links`フィールドは、リンクされるネイティブライブラリの名前を指定します。
詳細は、ビルドスクリプトのガイドの[`links`][links]セクションにあります。

[links]: build-scripts.md#the-links-manifest-key

例えば、「git2」というネイティブライブラリ（例: Linuxでは`libgit2.a`）をリンクするクレートは、次のように指定します。

```toml
[package]
# ...
links = "git2"
```

### `exclude`と`include`フィールド {#the-exclude-and-include-fields}

`exclude`と`include`フィールドを使うと、プロジェクトを[公開][publishing]用にパッケージングする際に含めるファイルや、
特定の種類の変更追跡（後述）の対象となるファイルを明示的に指定できます。
`exclude`フィールドで指定したパターンは含めないファイルの集合を識別し、
`include`のパターンは明示的に含めるファイルを指定します。

```toml
[package]
# ...
exclude = ["/ci", "images/", ".*"]
```

```toml
[package]
# ...
include = ["/src", "COPYRIGHT", "/examples", "!/examples/big_example"]
```

> [!NOTE]
> どのファイルが含まれるかを確認するには、[`cargo package --list`][`cargo package`]を実行してください。

どちらのフィールドも指定されていない場合のデフォルトでは、以下に挙げる除外対象を除き、
パッケージのルートにあるすべてのファイルが含まれます。

`include`が指定されていない場合、次のファイルが除外されます。

* パッケージがgitリポジトリ内にない場合、ドットで始まるすべての「隠し」ファイルはスキップされます。
* パッケージがgitリポジトリ内にある場合、リポジトリの[gitignore]ルールとグローバルなgitの設定で無視されているファイルはスキップされます。

`include`が指定されている場合、
リポジトリのgitignoreルールとグローバルなgitの設定は適用されません。

`exclude`と`include`のどちらが指定されているかに関係なく、次のファイルは常に除外されます。

* サブパッケージ（`Cargo.toml`ファイルを含むサブディレクトリ）はすべてスキップされます。
* パッケージのルートにある`target`という名前のディレクトリはスキップされます。

次のファイルは常に含まれます。

* パッケージ自体の`Cargo.toml`ファイルは常に含まれ、`include`に記載する必要はありません。
* 最小化された`Cargo.lock`が自動的に含まれます。
  詳細については[`cargo package`]を参照してください。
* [`license-file`](#the-license-and-license-file-fields)が指定されている場合、それは常に含まれます。

これらのオプションは互いに排他的であり、`include`を設定すると`exclude`がオーバーライドされます。
`include`のファイルの集合から除外する必要がある場合は、後述の`!`演算子を使ってください。

パターンは[gitignore]形式のパターンにすべきです。簡単に説明すると次のとおりです。

- `foo`は、パッケージ内のどこにある`foo`という名前のファイルやディレクトリにもマッチします。
  これは`**/foo`というパターンと同等です。
- `/foo`は、パッケージのルートにある`foo`という名前のファイルやディレクトリにのみマッチします。
- `foo/`は、パッケージ内のどこにある`foo`という名前の*ディレクトリ*にもマッチします。
- `*`、`?`、`[]`のような一般的なグロブパターンがサポートされています。
  - `*`は、`/`以外の0個以上の文字にマッチします。
    例えば、`*.html`は、パッケージ内のどこにある`.html`拡張子のファイルやディレクトリにもマッチします。
  - `?`は、`/`以外の任意の1文字にマッチします。
    例えば、`foo?`は`food`にマッチしますが、`foo`にはマッチしません。
  - `[]`は、文字の範囲へのマッチを可能にします。
    例えば、`[ab]`は`a`または`b`のどちらかにマッチします。
    `[a-z]`はaからzまでの文字にマッチします。
- `**/`という接頭辞は、任意のディレクトリにマッチします。
  例えば、`**/foo/bar`は、ディレクトリ`foo`の直下にある、任意の場所のファイルやディレクトリ`bar`にマッチします。
- `/**`という接尾辞は、内部のすべてにマッチします。
  例えば、`foo/**`は、ディレクトリ`foo`内のすべてのファイル（`foo`より下のサブディレクトリ内のすべてのファイルを含む）にマッチします。
- `/**/`は、0個以上のディレクトリにマッチします。
  例えば、`a/**/b`は、`a/b`、`a/x/b`、`a/x/y/b`などにマッチします。
- `!`という接頭辞は、パターンを否定します。
  例えば、`src/*.rs`と`!foo.rs`というパターンは、`src`ディレクトリ内の`.rs`拡張子を持つすべてのファイルのうち、
  `foo.rs`という名前のファイルを除くものにマッチします。

include/excludeのリストは、状況によっては変更追跡にも使われます。
`rustdoc`でビルドされるターゲットでは、ターゲットを再ビルドすべきかどうかを判断するために追跡するファイルの一覧を決めるのに使われます。
パッケージが`rerun-if-*`ディレクティブを一切出力しない[ビルドスクリプト][build script]を持つ場合、
それらのファイルのいずれかが変更されたときにビルドスクリプトを再実行すべきかどうかの追跡に、include/excludeのリストが使われます。

[gitignore]: https://git-scm.com/docs/gitignore

### `publish`フィールド {#the-publish-field}

`publish`フィールドを使うと、パッケージを公開できるレジストリの名前を制御できます。
```toml
[package]
# ...
publish = ["some-registry-name"]
```

例えば社内でパッケージを非公開にしておくためなど、
パッケージが（crates.ioのような）レジストリに誤って公開されるのを防ぐには、
[`version`](#the-version-field)フィールドを省略できます。
より明示的にしたい場合は、公開を無効にできます。
```toml
[package]
# ...
publish = false
```

publishの配列に単一のレジストリが含まれている場合、`--registry`フラグが指定されていなければ、
`cargo publish`コマンドはそのレジストリを使います。

### `metadata`テーブル {#the-metadata-table}

Cargoはデフォルトで、タイプミスなどの検出を助けるために、`Cargo.toml`内の未使用のキーについて警告します。
ただし、`package.metadata`テーブルはCargoによって完全に無視され、警告も出されません。
このセクションは、パッケージの設定を`Cargo.toml`に保存したいツールのために使えます。
例えば次のようになります。

```toml
[package]
name = "..."
# ...

# 例えば、Android APKを生成する際に使われるメタデータ。
[package.metadata.android]
package-name = "my-awesome-android-app"
assets = "path/to/static"
```

このフィールドの使い方については、使用するツールのドキュメントを確認する必要があります。
`package.metadata`テーブルを使うRustプロジェクトについては、次を参照してください。
- [docs.rs](https://docs.rs/about/metadata)

ワークスペースレベルにも、[`workspace.metadata`][workspace-metadata]という同様のテーブルがあります。
cargoはこれらのテーブルの内容の形式を規定していませんが、
外部ツールが一貫した方法でこれらを使うことが推奨されます。
例えば、ツールにとって理にかなう場合には、`package.metadata`にデータがなければ`workspace.metadata`のデータを参照する、といった方法です。

[workspace-metadata]: workspaces.md#the-metadata-table

### `default-run`フィールド {#the-default-run-field}

マニフェストの`[package]`セクションにある`default-run`フィールドを使うと、
[`cargo run`]で選ばれるデフォルトのバイナリを指定できます。
例えば、`src/bin/a.rs`と`src/bin/b.rs`の両方がある場合は次のようにします。

```toml
[package]
default-run = "a"
```

## `[lints]`セクション {#the-lints-section}

さまざまなツールのリントのデフォルトレベルを、テーブル内で新しいレベルを割り当てることでオーバーライドします。
例えば次のようになります。
```toml
[lints.rust]
unsafe_code = "forbid"
```

これは次の短縮形です。
```toml
[lints.rust]
unsafe_code = { level = "forbid", priority = 0 }
```

`level`は、`rustc`の[リントレベル](https://doc.rust-lang.org/rustc/lints/levels.html)に対応します。
- `forbid`
- `deny`
- `warn`
- `allow`

`priority`は、どのリントやリントグループが他のリントグループをオーバーライドするかを制御する、符号付き整数です。
- 小さい（特に負の）数値ほど優先度が低く、大きい数値によってオーバーライドされます。
  また、`rustc`のようなツールに対するコマンドライン上で最初に現れます

特定のリントが`[lints]`の下のどのテーブルに属するかは、リント名の`::`より前の部分で分かります。
`::`がない場合、ツールは`rust`です。
例えば、`unsafe_code`に関する警告は`lints.rust.unsafe_code`になりますが、
`clippy::enum_glob_use`に関するリントは`lints.clippy.enum_glob_use`になります。

例えば次のようになります。
```toml
[lints.rust]
unsafe_code = "forbid"

[lints.clippy]
enum_glob_use = "deny"

[lints.cargo]
unused_dependencies = "deny"
```

一般に、これらは現在のパッケージのローカルでの開発にのみ影響します。
Cargoはこれらを現在のパッケージにのみ適用し、依存関係には適用しません。
依存するパッケージについては、Cargoは[`--cap-lints`](../../rustc/lints/levels.html#capping-lints)のような機能を使って、
path以外の依存関係からのリントを抑制します。

Cargo自体が出す利用可能なリントについては、[リントの章](lints.md)も参照してください。

> **MSRV:** 1.74以降で尊重されます

## `[hints]`セクション {#the-hints-section}

`[hints]`セクションでは、このパッケージをコンパイルするためのヒントを指定できます。
Cargoはこのパッケージをコンパイルする際、デフォルトでこれらのヒントを尊重しますが、
ビルドされているトップレベルのパッケージは、`[profile]`の仕組みを通じてこれらの値をオーバーライドできます。
ヒントは、設計上、Cargoが無視しても常に安全なものです。
Cargoは、理解できないヒントや、理解できるが値を理解できないヒントに遭遇した場合、
警告は出しますがエラーにはしません。
その結果、クレートでヒントを指定しても、クレートのMSRVには影響しません。

個々のヒントには、そのヒントが指定する設定を適用するために渡す必要がある、関連する不安定な機能ゲートがある場合がありますが、
その不安定な機能ゲートを指定しなくても、やはり警告が出るだけで、エラーにはなりません。

現時点では、安定したヒントはありません。
不安定な[`mostly-unused`](unstable.md#profile-hint-mostly-unused-option)と
[`min-opt-level`](unstable.md#package-min-opt-level-hint)のヒントのドキュメントを参照してください。

> **MSRV:** 1.90以降で尊重されます。

## `[badges]`セクション {#the-badges-section}

`[badges]`セクションは、パッケージが公開されたときにレジストリのウェブサイトに表示できるステータスバッジを指定するためのものです。

> [!NOTE]
> [crates.io]は以前、ウェブサイト上でクレートの横にバッジを表示していましたが、
> その機能は削除されました。
> パッケージは、[crates.io]に表示されるREADMEファイルにバッジを置くべきです
> （[`readme`フィールド](#the-readme-field)を参照）。

```toml
[badges]
# `maintenance`テーブルは、クレートのメンテナンスの状態を示します。
# これはレジストリで使われる場合がありますが、現在crates.ioでは
# 使われていません。詳細については
# https://github.com/rust-lang/crates.io/issues/2437 と
# https://github.com/rust-lang/crates.io/issues/2438 を参照してください。
#
# `status`フィールドは必須です。利用可能なオプションは次のとおりです。
# - `actively-developed`: 新機能が追加され、バグが修正されています。
# - `passively-maintained`: 新機能の予定はありませんが、メンテナーは
#   提出されたissueに対応するつもりです。
# - `as-is`: クレートは機能的に完成しており、メンテナーは今後の作業や
#   サポートの提供を行うつもりはありませんが、設計された目的では機能します。
# - `experimental`: 作者はコミュニティと共有したいと考えていますが、
#   誰かの特定のユースケースを満たすつもりはありません。
# - `looking-for-maintainer`: 現在のメンテナーは、クレートを他の誰かに
#   譲りたいと考えています。
# - `deprecated`: メンテナーはこのクレートの使用を推奨しません（その理由は
#   クレートのdescriptionで説明できます。より良い解決策があるかもしれませんし、
#   作者が修正したくない問題がクレートにあるのかもしれません）。
# - `none`: crates.ioにバッジを表示しません。メンテナーが意図を指定することを
#   選んでいないため、クレートの利用者は自分で調べる必要があります。
maintenance = { status = "..." }
```

## 依存関係のセクション {#dependency-sections}

`[dependencies]`、`[dev-dependencies]`、`[build-dependencies]`、
およびターゲット固有の`[target.*.dependencies]`セクションについては、
[依存関係の指定のページ](specifying-dependencies.md)を参照してください。

## `[profile.*]`セクション {#the-profile-sections}

`[profile]`テーブルは、最適化やデバッグの設定など、コンパイラーの設定をカスタマイズする手段を提供します。
詳細については[プロファイルの章](profiles.md)を参照してください。



[`cargo init`]: ../commands/cargo-init.md
[`cargo new`]: ../commands/cargo-new.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo run`]: ../commands/cargo-run.md
[crates.io]: https://crates.io/
[docs.rs]: https://docs.rs/
[publishing]: publishing.md
[Rust Edition]: ../../edition-guide/index.html
[spdx-2.3-license-expressions]: https://spdx.github.io/spdx-spec/v2.3/SPDX-license-expressions/
[spdx-license-list-3.20]: https://github.com/spdx/license-list-data/tree/v3.20
[SPDX site]: https://spdx.org
[TOML]: https://toml.io/
