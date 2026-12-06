# レジストリ認証 {#registry-authentication}
Cargoは、認証情報プロバイダーを使ってレジストリに対して認証を行います。
これらの認証情報プロバイダーは、Cargoが認証情報の保存と取得に使う外部の実行ファイルまたは組み込みのプロバイダーです。

認証を伴う代替レジストリを使うには、暗号化されていない認証情報を知らないうちにディスクに保存してしまうことを避けるため、
認証情報プロバイダーを設定することが*必須*です。
歴史的な理由により、公開（認証なし）のレジストリでは認証情報プロバイダーの設定は必須ではなく、
プロバイダーが1つも設定されていない場合は`cargo:token`プロバイダーが使われます。

Cargoには、オペレーティングシステムを使ってトークンを安全に保存する、プラットフォーム固有のプロバイダーも含まれています。
また、認証情報を暗号化されていないプレーンテキストで[credentials](config.md#credentials)ファイルに保存する`cargo:token`プロバイダーも含まれています。

## 推奨される設定 {#recommended-configuration}
グローバルな認証情報プロバイダーのリストを`$CARGO_HOME/config.toml`で設定することをお勧めします。
このファイルのデフォルトの場所は次のとおりです。
* Windows: `%USERPROFILE%\.cargo\config.toml`
* Unix: `~/.cargo/config.toml`

この推奨設定は、オペレーティングシステムのプロバイダーを使い、
Cargoの[credentials](config.md#credentials)ファイルや環境変数を参照する`cargo:token`をフォールバックとしています。
```toml
# ~/.cargo/config.toml
[registry]
global-credential-providers = ["cargo:token", "cargo:libsecret", "cargo:macos-keychain", "cargo:wincred"]
```
*後のエントリーほど優先度が高いことに注意してください。
詳細については[`registry.global-credential-providers`](config.md#registryglobal-credential-providers)を参照してください。*

一部のプライベートレジストリでは、レジストリ固有の認証情報プロバイダーが推奨されている場合もあります。
そうであるかどうかは、レジストリのドキュメントを確認してください。

## 組み込みのプロバイダー {#built-in-providers}
Cargoには、いくつかの組み込みの認証情報プロバイダーが含まれています。
利用可能な組み込みのプロバイダーは、将来のCargoのリリースで変更される可能性があります
（ただし、現時点でそのような予定はありません）。

### `cargo:token`
Cargoの[credentials](config.md#credentials)ファイルを使い、トークンを暗号化せずにプレーンテキストで保存します。
トークンを取得する際には、`CARGO_REGISTRIES_<NAME>_TOKEN`環境変数を確認します。
この認証情報プロバイダーがリストにない場合、`*_TOKEN`環境変数は機能しません。

### `cargo:wincred`
Windowsの資格情報マネージャーを使ってトークンを保存します。

認証情報は、資格情報マネージャーの「Windows資格情報」の下に`cargo-registry:<index-url>`として保存されます。

### `cargo:macos-keychain`
macOSのキーチェーンを使ってトークンを保存します。

保存されたトークンは、キーチェーンアクセスアプリで確認できます。

### `cargo:libsecret`
[libsecret](https://wiki.gnome.org/Projects/Libsecret)を使ってトークンを保存します。

保存されたトークンは、libsecretをサポートする任意のパスワードマネージャーで確認できます。
以下はその例の一部です（網羅的ではありません）。

- [GNOME Keyring](https://wiki.gnome.org/Projects/GnomeKeyring)
- [KDE Wallet Manager](https://apps.kde.org/kwalletmanager5/)（KDE Frameworks 5.97.0以降）
- [KeePassXC](https://keepassxc.org/)（2.5.0以降）

### `cargo:token-from-stdout <command> <args>`
標準出力にトークンを返すサブプロセスを起動します。改行は取り除かれます。
* プロセスは、ユーザーの標準入力と標準エラー出力を継承します。
* 成功時には0で終了し、エラー時には0以外で終了する必要があります。
* [`cargo login`]と[`cargo logout`]はサポートされておらず、使用するとエラーを返します。

実行されるコマンドには、次の環境変数が提供されます。

* `CARGO` --- コマンドを実行している`cargo`バイナリへのパス。
* `CARGO_REGISTRY_INDEX_URL` --- レジストリのインデックスのURL。
* `CARGO_REGISTRY_NAME_OPT` --- レジストリの名前（省略可能）。検索キーとして使うべきではありません。

引数はサブコマンドに渡されます。

[`cargo login`]: ../commands/cargo-login.md
[`cargo logout`]: ../commands/cargo-logout.md

## 認証情報プラグイン {#credential-plugins}
Cargoの[認証情報プロバイダープロトコル](credential-provider-protocol.md)に従う認証情報プロバイダープラグインの場合、
設定値は実行ファイルへのパス（`PATH`上にある場合は実行ファイル名）を表す文字列にする必要があります。

例えば、crates.ioから[cargo-credential-1password](https://crates.io/crates/cargo-credential-1password)をインストールするには、次のようにします。

`cargo install cargo-credential-1password`でプロバイダーをインストールします。

設定で、`registry.global-credential-providers`に追加します（または新規作成します）。
```toml
[registry]
global-credential-providers = ["cargo:token", "cargo-credential-1password --account my.1password.com"]
```

`global-credential-providers`の値は、空白で区切られてパスとコマンドライン引数に分割されます。
パスや引数に空白を含むグローバルな認証情報プロバイダーを定義するには、
[`[credential-alias]`テーブル](config.md#credential-alias)を使ってください。
