# 用語集 {#glossary}

## アーティファクト {#artifact}
<!-- 翻訳者コメント: 原語は「artifact」。「成果物」とも訳せますが、本書ではカタカナ表記としています。 -->

*アーティファクト*とは、コンパイルプロセスの結果として作成されるファイルまたはファイル群のことです。これには、リンク可能なライブラリ、実行可能バイナリ、生成されたドキュメントが含まれます。

## Cargo

*Cargo*は、Rustの[*パッケージマネージャー*](#package-manager)であり、本書の主要なトピックです。

## Cargo.lock

[*ロックファイル*](#lock-file)を参照してください。

## Cargo.toml

[*マニフェスト*](#manifest)を参照してください。

## クレート {#crate}

Rustの*クレート*は、ライブラリまたは実行可能プログラムのいずれかであり、それぞれ*ライブラリクレート*、*バイナリクレート*と呼ばれます。

Cargoの[パッケージ](#package)に定義されたすべての[ターゲット](#target)は*クレート*です。

大まかには、*クレート*という用語は、ターゲットのソースコードと、ターゲットが生成するコンパイル済みのアーティファクトのどちらを指すこともあります。また、[レジストリ](#registry)から取得される圧縮されたパッケージを指すこともあります。

特定のクレートのソースコードは、[*モジュール*](#module)に細分化されることがあります。

## エディション {#edition}

*Rustエディション*は、Rust言語の発展における節目です。[パッケージのエディション][edition-field]は`Cargo.toml`[マニフェスト](#manifest)で指定され、個々のターゲットは使用するエディションを指定できます。詳細については[エディションガイド][Edition Guide]を参照してください。

## フィーチャー {#feature}
<!-- 翻訳者コメント: 原語は「feature」。一般には「機能」と訳されますが、ここでは用語として区別するためカタカナ表記としています。 -->

*フィーチャー*の意味は文脈によって異なります。

- [*フィーチャー*][feature]は、条件付きコンパイルを可能にする名前付きのフラグです。フィーチャーは、オプショナルな依存関係、または`Cargo.toml`[マニフェスト](#manifest)で定義され、ソースコード内でチェックできる任意の名前を指すことがあります。

- Cargoには、Cargo自体の実験的な動作を有効にするために使用できる[*不安定なフィーチャーフラグ*][cargo-unstable]があります。

- Rustコンパイラとrustdocには、それぞれ独自の不安定なフィーチャーフラグがあります（[The Unstable Book][unstable-book]および[The Rustdoc Book][rustdoc-unstable]を参照）。

- CPUターゲットには、CPUの能力を指定する[*ターゲットフィーチャー*][target-feature]があります。

## インデックス {#index}

*インデックス*は、[*レジストリ*](#registry)内の[*クレート*](#crate)の検索可能なリストです。

## ロックファイル {#lock-file}

`Cargo.lock`*ロックファイル*は、[*ワークスペース*](#workspace)または[*パッケージ*](#package)で使用されるすべての依存関係の正確なバージョンを記録するファイルです。Cargoによって自動的に生成されます。[Cargo.tomlとCargo.lockの比較][Cargo.toml vs Cargo.lock]を参照してください。

## マニフェスト {#manifest}

[*マニフェスト*][manifest]は、`Cargo.toml`という名前のファイルに記述された、[パッケージ](#package)または[ワークスペース](#workspace)の説明です。

[*仮想マニフェスト*][virtual]は、ワークスペースのみを記述し、パッケージを含まない`Cargo.toml`ファイルです。

## メンバー {#member}

*メンバー*は、[*ワークスペース*](#workspace)に属する[*パッケージ*](#package)です。

## モジュール {#module}

Rustのモジュールシステムは、コードを*モジュール*と呼ばれる論理的な単位に整理するために使用されます。モジュールは、コード内で分離された名前空間を提供します。

特定の[クレート](#crate)のソースコードは、1つ以上の個別のモジュールに細分化できます。これは通常、関連する機能の領域ごとにコードを整理したり、ソース内のシンボル（構造体、関数など）の可視スコープ（public/private）を制御したりするために行われます。

[`Cargo.toml`](#manifest)ファイルが主に扱うのは、そのファイルが定義する[パッケージ](#package)、そのクレート、およびそれらのクレートが依存するクレートのパッケージです。とはいえ、Rustを扱う際には「モジュール」という用語を頻繁に目にするため、それが特定のクレートとどのような関係にあるのかを理解しておく必要があります。

## パッケージ {#package}

*パッケージ*は、ソースファイルと、そのパッケージを記述する`Cargo.toml`[*マニフェスト*](#manifest)ファイルの集合です。パッケージには名前とバージョンがあり、これらはパッケージ間の依存関係を指定するために使用されます。

パッケージには複数の[*ターゲット*](#target)が含まれ、それぞれが[*クレート*](#crate)です。`Cargo.toml`ファイルには、本書全体で説明されているとおり、パッケージ内のクレートの種類（バイナリまたはライブラリ）と、それぞれに関するいくつかのメタデータ --- 各クレートをどのようにビルドするか、直接の依存関係は何か、など --- が記述されます。

*パッケージルート*は、パッケージの`Cargo.toml`マニフェストが置かれているディレクトリです。（[*ワークスペースルート*](#workspace)と比較してください。）

[*パッケージIDの仕様*][pkgid-spec]、つまり*SPEC*は、特定のソースから特定のバージョンのパッケージを一意に参照するために使用される文字列です。

小規模から中規模のRustプロジェクトでは単一のパッケージだけで済みますが、複数のクレートを持つことは一般的です。

より大規模なプロジェクトでは複数のパッケージが含まれることがあり、その場合はCargoの[*ワークスペース*](#workspace)を使用して、パッケージ間で共通の依存関係やその他の関連メタデータを管理できます。

## パッケージマネージャー {#package-manager}

大まかに言えば、*パッケージマネージャー*とは、ソフトウェアエコシステムにおいて、アーティファクトの取得、インストール、アップグレードのプロセスを自動化するプログラム（または関連するプログラムの集合）です。プログラミング言語のエコシステムにおいては、パッケージマネージャーは開発者向けのツールであり、その主な機能は、ライブラリのアーティファクトとその依存関係を何らかの中央リポジトリからダウンロードすることです。この機能は、（言語固有のコンパイラを呼び出すことによって）ソフトウェアのビルドを行う機能と組み合わされていることがよくあります。

[*Cargo*](#cargo)は、Rustエコシステムにおけるパッケージマネージャーです。Cargoは、Rustの[パッケージ](#package)の依存関係（[*クレート*](#crate)として知られる[*アーティファクト*](#artifact)）をダウンロードし、パッケージをコンパイルし、配布可能なパッケージを作成し、（任意で）それらをRustコミュニティの[*パッケージレジストリ*](#registry)である[crates.io][]にアップロードします。

## パッケージレジストリ {#package-registry}

[*レジストリ*](#registry)を参照してください。

## プロジェクト {#project}

[パッケージ](#package)の別名です。

## レジストリ {#registry}

*レジストリ*は、インストールしたり[*パッケージ*](#package)の依存関係として使用したりできる、ダウンロード可能な[*クレート*](#crate)のコレクションを含むサービスです。Rustエコシステムにおけるデフォルトのレジストリは[crates.io](https://crates.io)です。レジストリには[*インデックス*](#index)があり、インデックスにはすべてのクレートのリストが含まれ、必要なクレートのダウンロード方法をCargoに伝えます。

## ソース {#source}

*ソース*は、[*パッケージ*](#package)の依存関係として含めることができる[*クレート*](#crate)を含むプロバイダーです。ソースにはいくつかの種類があります。

- **レジストリソース** --- [レジストリ](#registry)を参照してください。
- **ローカルレジストリソース** --- ファイルシステム上に圧縮ファイルとして保存されたクレートの集合です。[ローカルレジストリソース][Local Registry Sources]を参照してください。
- **ディレクトリソース** --- ファイルシステム上に非圧縮ファイルとして保存されたクレートの集合です。[ディレクトリソース][Directory Sources]を参照してください。
- **パスソース** --- ファイルシステム上に置かれた個々のパッケージ（[パス依存関係][path dependency]など）、または複数のパッケージの集合（[パスオーバーライド][path overrides]など）です。
- **Gitソース** --- gitリポジトリに置かれたパッケージ（[git依存関係][git dependency]や[gitソース][git source]など）です。

詳細については[ソースの置換][Source Replacement]を参照してください。

## Spec

[パッケージIDの仕様](#package)を参照してください。

## ターゲット {#target}

*ターゲット*という用語の意味は文脈によって異なります。

- **Cargoターゲット** --- Cargoの[*パッケージ*](#package)は、生成される[*アーティファクト*](#artifact)に対応する*ターゲット*で構成されます。パッケージには、ライブラリ、バイナリ、example、テスト、ベンチマークのターゲットを含めることができます。[ターゲットのリスト][targets]は`Cargo.toml`[*マニフェスト*](#manifest)で設定され、多くの場合、ソースファイルの[ディレクトリ構成][directory layout]から自動的に推測されます。
- **ターゲットディレクトリ** --- Cargoはビルドしたアーティファクトを*ターゲット*ディレクトリに配置します。デフォルトでは、これは[*ワークスペース*](#workspace)ルート、またはワークスペースを使用していない場合はパッケージルートにある`target`という名前のディレクトリです。このディレクトリは、`--target-dir`コマンドラインオプション、`CARGO_TARGET_DIR`[環境変数][environment variable]、または`build.target-dir`[設定オプション][config option]で変更できます。詳細については[ビルドキャッシュ][build cache]のドキュメントを参照してください。
- **ターゲットアーキテクチャ** --- ビルドされたアーティファクトのOSとマシンアーキテクチャは、一般に*ターゲット*と呼ばれます。
- **ターゲットタプル** --- タプルは、ターゲットアーキテクチャを指定するための特定の形式です。タプルは、生成されるアーティファクトのアーキテクチャである*ターゲットタプル*、およびコンパイラが実行されているアーキテクチャである*ホストタプル*と呼ばれることがあります。ターゲットタプルは、`--target`コマンドラインオプションまたは`build.target`[設定オプション][config option]で指定できます。タプルの一般的な形式は`<arch><sub>-<vendor>-<sys>-<abi>`で、各要素は次のとおりです。

  - `arch` = ベースとなるCPUアーキテクチャ。例えば`x86_64`、`i686`、`arm`、`thumb`、`mips`など。
  - `sub` = CPUのサブアーキテクチャ。例えば`arm`には`v7`、`v7s`、`v5te`などがあります。
  - `vendor` = ベンダー。例えば`unknown`、`apple`、`pc`、`nvidia`など。
  - `sys` = システム名。例えば`linux`、`windows`、`darwin`など。OSのないベアメタルには通常`none`が使用されます。
  - `abi` = ABI。例えば`gnu`、`android`、`eabi`など。

  一部のパラメータは省略できます。サポートされているターゲットの一覧は`rustc --print target-list`を実行すると確認できます。

## テストターゲット {#test-targets}

Cargoの*テストターゲット*は、コードが正しく動作することを検証するためのバイナリを生成します。テストアーティファクトには2種類あります。

* **ユニットテスト** --- *ユニットテスト*は、ライブラリまたはバイナリターゲットから直接コンパイルされた実行可能バイナリです。ライブラリまたはバイナリのコードの内容全体を含み、`#[test]`アノテーションが付いた関数を実行します。個々のコード単位を検証することを目的としています。
* **統合テストターゲット** --- [*統合テストターゲット*][integration-tests]は、*テストターゲット*からコンパイルされた実行可能バイナリです。このテストターゲットは独立した[*クレート*](#crate)であり、そのソースは`tests`ディレクトリに置かれるか、`Cargo.toml`[*マニフェスト*](#manifest)の[`[[test]]`テーブル][targets]で指定されます。ライブラリの公開APIのみをテストするか、バイナリを実行してその動作を検証することを目的としています。

## ワークスペース {#workspace}

[*ワークスペース*][workspace]は、共通の依存関係の解決（共有の`Cargo.lock`[*ロックファイル*](#lock-file)による）、出力ディレクトリ、およびプロファイルなどのさまざまな設定を共有する、1つ以上の[*パッケージ*](#package)の集合です。

[*仮想ワークスペース*][virtual]は、ルートの`Cargo.toml`[*マニフェスト*](#manifest)がパッケージを定義せず、ワークスペースの[*メンバー*](#member)のみを列挙するワークスペースです。

*ワークスペースルート*は、ワークスペースの`Cargo.toml`マニフェストが置かれているディレクトリです。（[*パッケージルート*](#package)と比較してください。）


[Cargo.toml vs Cargo.lock]: ../guide/cargo-toml-vs-cargo-lock.md
[Directory Sources]: ../reference/source-replacement.md#directory-sources
[Local Registry Sources]: ../reference/source-replacement.md#local-registry-sources
[Source Replacement]: ../reference/source-replacement.md
[build cache]: ../reference/build-cache.html
[cargo-unstable]: ../reference/unstable.md
[config option]: ../reference/config.md
[crates.io]: https://crates.io/
[directory layout]: ../guide/project-layout.md
[edition guide]: ../../edition-guide/index.html
[edition-field]: ../reference/manifest.md#the-edition-field
[environment variable]: ../reference/environment-variables.md
[feature]: ../reference/features.md
[git dependency]: ../reference/specifying-dependencies.md#specifying-dependencies-from-git-repositories
[git source]: ../reference/source-replacement.md
[integration-tests]: ../reference/cargo-targets.md#integration-tests
[manifest]: ../reference/manifest.md
[path dependency]: ../reference/specifying-dependencies.md#specifying-path-dependencies
[path overrides]: ../reference/overriding-dependencies.md#paths-overrides
[pkgid-spec]: ../reference/pkgid-spec.md
[rustdoc-unstable]: https://doc.rust-lang.org/nightly/rustdoc/unstable-features.html
[target-feature]: ../../reference/attributes/codegen.html#the-target_feature-attribute
[targets]: ../reference/cargo-targets.md#configuring-a-target
[unstable-book]: https://doc.rust-lang.org/nightly/unstable-book/index.html
[virtual]: ../reference/workspaces.md
[workspace]: ../reference/workspaces.md
