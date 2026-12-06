# レジストリ {#registries}

Cargoは、「レジストリ」からクレートをインストールし、依存関係を取得します。
デフォルトのレジストリは[crates.io]です。
レジストリには、利用可能なクレートの検索可能な一覧を含む「インデックス」があります。
レジストリは、Cargoから直接新しいクレートを公開できるようにするためのウェブAPIを提供することもできます。

> [!NOTE]
> 既存のレジストリのミラーリングやベンダリングに興味がある場合は、
> [ソースの置換][Source Replacement]を参照してください。

レジストリサーバーを実装する場合は、Cargoとレジストリの間のプロトコルの詳細について[レジストリの運用][Running a Registry]を参照してください。

認証を必要とするレジストリを使っている場合は、[レジストリ認証][Registry Authentication]を参照してください。
認証情報プロバイダーを実装する場合は、詳細について[認証情報プロバイダープロトコル][Credential Provider Protocol]を参照してください。

## 代替レジストリの使用 {#using-an-alternate-registry}

[crates.io]以外のレジストリを使うには、そのレジストリの名前とインデックスのURLを[`.cargo/config.toml`ファイル][config]に追加する必要があります。
`registries`テーブルには、レジストリごとにキーがあります。例えば次のようになります。

```toml
[registries]
my-registry = { index = "https://my-intranet:8080/git/index" }
```

`index`キーは、レジストリのインデックスを含むgitリポジトリのURLか、
`sparse+`接頭辞の付いたCargoのスパースレジストリのURLでなければなりません。

すると、クレートは、`Cargo.toml`内のその依存関係のエントリーで`registry`キーにレジストリの名前を値として指定することで、
別のレジストリのクレートに依存できます。

```toml
# Cargo.tomlのサンプル
[package]
name = "my-project"
version = "0.1.0"
edition = "2024"

[dependencies]
other-crate = { version = "1.0", registry = "my-registry" }
```

ほとんどの設定値と同様に、インデックスは設定ファイルの代わりに環境変数で指定することもできます。
例えば、次の環境変数を設定すると、設定ファイルを定義するのと同じことになります。

```ignore
CARGO_REGISTRIES_MY_REGISTRY_INDEX=https://my-intranet:8080/git/index
```

> [!NOTE]
> [crates.io]は、他のレジストリのクレートに依存するパッケージを受け付けません。

## 代替レジストリへの公開 {#publishing-to-an-alternate-registry}

レジストリがウェブAPIによるアクセスをサポートしている場合は、Cargoから直接パッケージをレジストリに公開できます。
[`cargo publish`]など、Cargoのいくつかのコマンドは、使用するレジストリを示すための`--registry`コマンドラインフラグを受け付けます。
例えば、カレントディレクトリにあるパッケージを公開するには次のようにします。

1. `cargo login --registry=my-registry`

    これは一度だけ行う必要があります。
    レジストリのウェブサイトから取得した秘密のAPIトークンを入力しなければなりません。
    あるいは、`--token`コマンドラインフラグや、`CARGO_REGISTRIES_MY_REGISTRY_TOKEN`のようなレジストリの名前を含む環境変数を使って、
    トークンを`publish`コマンドに直接渡すこともできます。

2. `cargo publish --registry=my-registry`

`--registry`コマンドラインオプションを毎回渡す代わりに、
[`.cargo/config.toml`][config]の`registry.default`キーでデフォルトのレジストリを設定できます。
例えば次のようになります。

```toml
[registry]
default = "my-registry"
```

`Cargo.toml`マニフェストで`package.publish`キーを設定すると、パッケージを公開できるレジストリが制限されます。
これは、クローズドソースのパッケージを誤って[crates.io]に公開するのを防ぐのに便利です。
値にはレジストリ名のリストを指定できます。例えば次のようになります。

```toml
[package]
# ...
publish = ["my-registry"]
```

`publish`の値を`false`にしてすべての公開を制限することもでき、これは空のリストと同じです。

[`cargo login`]によって保存される認証情報は、Cargoのホームディレクトリ（デフォルトは`$HOME/.cargo`）にある`credentials.toml`ファイルに保存されます。
このファイルには、レジストリごとに個別のテーブルがあります。例えば次のようになります。

```toml
[registries.my-registry]
token = "854DvwSlUwEHtIo3kWy6x7UCPKHfzCmy"
```

## レジストリプロトコル {#registry-protocols}
Cargoは、`git`と`sparse`という2つのリモートレジストリプロトコルをサポートしています。
レジストリのインデックスURLが`sparse+`で始まる場合、Cargoはスパースプロトコルを使います。
それ以外の場合、Cargoは`git`プロトコルを使います。

`git`プロトコルは、インデックスのメタデータをgitリポジトリに保存し、Cargoがリポジトリ全体をクローンする必要があります。

`sparse`プロトコルは、通常のHTTPリクエストを使って個々のメタデータファイルを取得します。
Cargoは関連するクレートのメタデータだけをダウンロードするため、`sparse`プロトコルは時間と帯域幅を大幅に節約できます。

[crates.io]レジストリは、両方のプロトコルをサポートしています。
crates.ioのプロトコルは、[`registries.crates-io.protocol`]設定キーで制御します。

[Source Replacement]: source-replacement.md
[Running a Registry]: running-a-registry.md
[Credential Provider Protocol]: credential-provider-protocol.md
[Registry Authentication]: registry-authentication.md
[`cargo publish`]: ../commands/cargo-publish.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo login`]: ../commands/cargo-login.md
[config]: config.md
[crates.io]: https://crates.io/
[`registries.crates-io.protocol`]: config.md#registriescrates-ioprotocol
