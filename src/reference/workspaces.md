# ワークスペース {#workspaces}

*ワークスペース*とは、*ワークスペースメンバー*と呼ばれる1つ以上のパッケージの集まりであり、
それらはまとめて管理されます。

ワークスペースの主なポイントは次のとおりです。

* `cargo check --workspace`のように、共通のコマンドをすべてのワークスペースメンバーに対して実行できます。
* すべてのパッケージは、*ワークスペースルート*にある共通の[`Cargo.lock`]ファイルを共有します。
* すべてのパッケージは共通の[出力ディレクトリ][output directory]を共有し、
  デフォルトでは*ワークスペースルート*にある`target`という名前のディレクトリです。
* [`workspace.package`](#the-package-table)などで、パッケージのメタデータを共有できます。
* `Cargo.toml`の[`[patch]`][patch]、[`[replace]`][replace]、[`[profile.*]`][profiles]セクションは、
  *ルート*マニフェストでのみ認識され、メンバークレートのマニフェストでは無視されます。

ワークスペースのルートの`Cargo.toml`は、次のセクションをサポートしています。

* [`[workspace]`](#the-workspace-section) --- ワークスペースを定義します。
  * [`resolver`](resolver.md#resolver-versions) --- 使用する依存関係リゾルバーを設定します。
  * [`members`](#the-members-and-exclude-fields) --- ワークスペースに含めるパッケージです。
  * [`exclude`](#the-members-and-exclude-fields) --- ワークスペースから除外するパッケージです。
  * [`default-members`](#the-default-members-field) --- 特定のパッケージが選択されていない場合に操作対象とするパッケージです。
  * [`package`](#the-package-table) --- パッケージで継承するためのキーです。
  * [`dependencies`](#the-dependencies-table) --- パッケージの依存関係で継承するためのキーです。
  * [`lints`](#the-lints-table) --- パッケージのリントで継承するためのキーです。
  * [`metadata`](#the-metadata-table) --- 外部ツール用の追加設定です。
* [`[patch]`](overriding-dependencies.md#the-patch-section) --- 依存関係をオーバーライドします。
* [`[replace]`](overriding-dependencies.md#the-replace-section) --- 依存関係をオーバーライドします（非推奨）。
* [`[profile]`](profiles.md) --- コンパイラーの設定と最適化です。

## `[workspace]`セクション {#the-workspace-section}

ワークスペースを作成するには、`Cargo.toml`に`[workspace]`テーブルを追加します。
```toml
[workspace]
# ...
```

ワークスペースには、ルートパッケージか仮想マニフェストのいずれかの形で、少なくとも1つのメンバーが必要です。

### ルートパッケージ {#root-package}

すでに`[package]`を定義している`Cargo.toml`に[`[workspace]`セクション](#the-workspace-section)を追加すると、
そのパッケージはワークスペースの*ルートパッケージ*になります。
*ワークスペースルート*とは、ワークスペースの`Cargo.toml`が置かれているディレクトリです。

```toml
[workspace]

[package]
name = "hello_world" # パッケージの名前
version = "0.1.0"    # 現在のバージョン。semverに従う
```

### 仮想ワークスペース {#virtual-workspace}

あるいは、[`[package]`セクション][package]を持たず、`[workspace]`セクションを持つ`Cargo.toml`ファイルを作成することもできます。
これを*仮想マニフェスト*と呼びます。
これは通常、「主要な」パッケージがない場合や、すべてのパッケージを別々のディレクトリに整理しておきたい場合に便利です。

```toml
# [PROJECT_DIR]/Cargo.toml
[workspace]
members = ["hello_world"]
resolver = "3"
```

```toml
# [PROJECT_DIR]/hello_world/Cargo.toml
[package]
name = "hello_world" # パッケージの名前
version = "0.1.0"    # 現在のバージョン。semverに従う
edition = "2024"     # エディション。ワークスペースで使われるリゾルバーには影響しない
```

ルートパッケージのないワークスペースでは、次のようになります。

- 仮想ワークスペースには[リゾルバーバージョン](resolver.md#resolver-versions)を推測するための
  [`package.edition`][package-edition]がないため、
  [`resolver`](resolver.md#resolver-versions)を明示的に設定しなければなりません。
- ワークスペースルートで実行したコマンドは、デフォルトですべてのワークスペースメンバーに対して実行されます。
  [`default-members`](#the-default-members-field)を参照してください。

## `members`と`exclude`フィールド {#the-members-and-exclude-fields}

`members`と`exclude`フィールドは、どのパッケージがワークスペースのメンバーであるかを定義します。

```toml
[workspace]
members = ["member1", "path/to/member2", "crates/*"]
exclude = ["crates/foo", "path/to/other"]
```

ワークスペースディレクトリ内にあるすべての[`path`依存関係][`path` dependencies]は、自動的にメンバーになります。
追加のメンバーは`members`キーで列挙でき、これは`Cargo.toml`ファイルを含むディレクトリの文字列の配列にする必要があります。

`members`のリストは、`*`や`?`のような一般的なファイル名のグロブパターンを使って、
複数のパスにマッチする[グロブ][globs]もサポートしています。

> [!TIP]
> すべてのメンバーパッケージを平坦なディレクトリ（一般的には`crates/`）に置き、
> `members`フィールドには`members = ["crates/*"]`のようなグロブパターンを使いましょう。
> これにより、`members`リストを保守する手間が最小限になります。

`exclude`キーを使うと、パスがワークスペースに含まれないようにできます。
これは、一部のパス依存関係をワークスペースにまったく含めたくない場合や、
グロブパターンを使っていて特定のディレクトリを除外したい場合に便利です。

ワークスペース内のサブディレクトリにいる場合、Cargoは使用するワークスペースを決定するために、
親ディレクトリを自動的に検索して`[workspace]`の定義を持つ`Cargo.toml`ファイルを探します。
メンバークレートで[`package.workspace`]マニフェストキーを使うと、ワークスペースのルートを指定して、
この自動検索をオーバーライドできます。
この手動設定は、メンバーがワークスペースルートのサブディレクトリ内にない場合に便利です。

### パッケージの選択 {#package-selection}

ワークスペース内では、[`cargo build`]のようなパッケージ関連のCargoコマンドで、
`-p` / `--package`または`--workspace`コマンドラインフラグを使って、操作対象のパッケージを決められます。
これらのフラグのどちらも指定されていない場合、Cargoはカレントディレクトリにあるパッケージを使います。
ただし、カレントディレクトリがワークスペースルートである場合は、[`default-members`](#the-default-members-field)が使われます。

## `default-members`フィールド {#the-default-members-field}

`default-members`フィールドは、ワークスペースルートにいて、パッケージ選択のフラグが使われていない場合に、
操作対象とする[メンバー](#the-members-and-exclude-fields)のパスを指定します。

```toml
[workspace]
members = ["path/to/member1", "path/to/member2", "path/to/member3/*"]
default-members = ["path/to/member2", "path/to/member3/foo"]
```

> [!NOTE]
> [ルートパッケージ](#root-package)が存在する場合、
> それを操作対象にできるのは`--package`と`--workspace`フラグを使った場合のみです。

指定されていない場合は、[ルートパッケージ](#root-package)が使われます。
[仮想ワークスペース](#virtual-workspace)の場合は、すべてのメンバーが使われます
（コマンドラインで`--workspace`が指定されたかのように動作します）。

## `package`テーブル {#the-package-table}

`workspace.package`テーブルは、ワークスペースのメンバーが継承できるキーを定義する場所です。
これらのキーは、メンバーパッケージで`{key}.workspace = true`と定義することで継承できます。

サポートされているキー:

|                         |                 |
|-------------------------|-----------------|
| `authors`（非推奨）     | `categories`    |
| `description`           | `documentation` |
| `edition`               | `exclude`       |
| `homepage`              | `include`       |
| `keywords`              | `license`       |
| `license-file`          | `publish`       |
| `readme`                | `repository`    |
| `rust-version`          | `version`       |

- `license-file`と`readme`は、ワークスペースルートからの相対パスです
- `include`と`exclude`は、パッケージルートからの相対パスです

例:
```toml
# [PROJECT_DIR]/Cargo.toml
[workspace]
members = ["bar"]

[workspace.package]
version = "1.2.3"
description = "A short description of my package"
documentation = "https://example.com/bar"
```

```toml
# [PROJECT_DIR]/bar/Cargo.toml
[package]
name = "bar"
version.workspace = true
description.workspace = true
documentation.workspace = true
```

> **MSRV:** 1.64以降が必要です

## `dependencies`テーブル {#the-dependencies-table}

`workspace.dependencies`テーブルは、ワークスペースのメンバーが継承する依存関係を定義する場所です。

ワークスペースの依存関係の指定は[パッケージの依存関係][specifying-dependencies]と似ていますが、次の点が異なります。
- このテーブルの依存関係は、`optional`として宣言できません
- このテーブルで宣言された[`features`][features]は、`[dependencies]`の`features`に追加されます
- パッケージの依存関係で宣言された`default-features`は、Edition 2024のパッケージでは
  ここで設定された値をオーバーライドします（Rust 1.99以降が必要です）。
  Rust 1.99より前、またはそれ以前のエディションでは、ワークスペースの依存関係でもデフォルトのフィーチャーを無効にしていない限り、
  パッケージレベルの`default-features = false`は無視されるか拒否される場合があります。

その後、[ワークスペースの依存関係をパッケージの依存関係として継承][inheriting-a-dependency-from-a-workspace]できます。

例:
```toml
# [PROJECT_DIR]/Cargo.toml
[workspace]
members = ["bar"]

[workspace.dependencies]
cc = "1.0.73"
rand = "0.8.5"
regex = { version = "1.6.0", default-features = false, features = ["std"] }
serde = { version = "1.0.190", default-features = true }
```

```toml
# [PROJECT_DIR]/bar/Cargo.toml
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
rand.workspace = true
```

> **MSRV:** 1.64以降が必要です

## `lints`テーブル {#the-lints-table}

`workspace.lints`テーブルは、ワークスペースのメンバーが継承するリントの設定を定義する場所です。

ワークスペースのリント設定の指定は、[パッケージのリント](manifest.md#the-lints-section)と似ています。

例:

```toml
# [PROJECT_DIR]/Cargo.toml
[workspace]
members = ["crates/*"]

[workspace.lints.rust]
unsafe_code = "forbid"
```

```toml
# [PROJECT_DIR]/crates/bar/Cargo.toml
[package]
name = "bar"
version = "0.1.0"

[lints]
workspace = true
```

> **MSRV:** 1.74以降で尊重されます

## `metadata`テーブル {#the-metadata-table}

`workspace.metadata`テーブルはCargoによって無視され、警告も出されません。
このセクションは、ワークスペースの設定を`Cargo.toml`に保存したいツールのために使えます。
例えば次のようになります。

```toml
[workspace]
members = ["member1", "member2"]

[workspace.metadata.webcontents]
root = "path/to/webproject"
tool = ["npm", "run", "build"]
# ...
```

パッケージレベルにも、[`package.metadata`][package-metadata]という同様のテーブルの集合があります。
cargoはこれらのテーブルの内容の形式を規定していませんが、
外部ツールが一貫した方法でこれらを使うことが推奨されます。
例えば、ツールにとって理にかなう場合には、`package.metadata`にデータがなければ`workspace.metadata`のデータを参照する、といった方法です。

[package]: manifest.md#the-package-section
[`Cargo.lock`]: ../guide/cargo-toml-vs-cargo-lock.md
[package-metadata]: manifest.md#the-metadata-table
[package-edition]: manifest.md#the-edition-field
[output directory]: build-cache.md
[patch]: overriding-dependencies.md#the-patch-section
[replace]: overriding-dependencies.md#the-replace-section
[profiles]: profiles.md
[`path` dependencies]: specifying-dependencies.md#specifying-path-dependencies
[`package.workspace`]: manifest.md#the-workspace-field
[globs]: https://docs.rs/glob/0.3.0/glob/struct.Pattern.html
[`cargo build`]: ../commands/cargo-build.md
[specifying-dependencies]: specifying-dependencies.md
[features]: features.md
[inheriting-a-dependency-from-a-workspace]: specifying-dependencies.md#inheriting-a-dependency-from-a-workspace
