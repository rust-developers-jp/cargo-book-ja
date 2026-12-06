# 設定 {#configuration}

このドキュメントでは、Cargoの設定システムの仕組みと、利用可能な設定キーについて
説明します。マニフェストによるパッケージの設定については、[マニフェストの形式](manifest.md)を
参照してください。

## 階層構造 {#hierarchical-structure}

Cargoでは、特定のパッケージに対するローカルな設定と、グローバルな設定を
行うことができます。Cargoは、現在のディレクトリとすべての親ディレクトリで設定ファイルを
探します。例えば、Cargoが`/projects/foo/bar/baz`で実行された場合、次の設定ファイルが
この順序で探され、統合されます。

* `/projects/foo/bar/baz/.cargo/config.toml`
* `/projects/foo/bar/.cargo/config.toml`
* `/projects/foo/.cargo/config.toml`
* `/projects/.cargo/config.toml`
* `/.cargo/config.toml`
* `$CARGO_HOME/config.toml`（デフォルトは次のとおりです）
    * Windows: `%USERPROFILE%\.cargo\config.toml`
    * Unix: `$HOME/.cargo/config.toml`

この構造により、パッケージごとに設定を指定でき、さらにそれをバージョン管理に
チェックインすることもできます。また、ホームディレクトリの設定ファイルで
個人的なデフォルトを指定することもできます。

あるキーが複数の設定ファイルで指定されている場合、値はマージされます。
数値、文字列、真偽値では、より深い設定ディレクトリの値が祖先ディレクトリの値よりも
優先され、ホームディレクトリが最も低い優先度になります。配列は結合され、
優先度の高い項目がマージされた配列の後ろに配置されます。

現時点では、ワークスペースから実行された場合、Cargoはワークスペース内のクレートの
設定ファイルを読み取りません。つまり、ワークスペースに`/projects/foo/bar/baz/mylib`と
`/projects/foo/bar/baz/mybin`という2つのクレートがあり、
`/projects/foo/bar/baz/mylib/.cargo/config.toml`と`/projects/foo/bar/baz/mybin/.cargo/config.toml`に
Cargoの設定がある場合、ワークスペースのルート（`/projects/foo/bar/baz/`）から
実行されると、Cargoはそれらの設定ファイルを読み取りません。

> [!NOTE]
> Cargoは、`.cargo/config`のように`.toml`拡張子のない設定ファイルも
> 読み取ります。`.toml`拡張子のサポートはバージョン1.39で追加され、
> こちらが推奨される形式です。両方のファイルが存在する場合、Cargoは拡張子のない
> ファイルを使用します。

## 設定の形式 {#configuration-format}

設定ファイルは（マニフェストと同様に）[TOML形式][toml]で書かれ、
セクション（テーブル）の中に単純なキーと値のペアを記述します。以下は
すべての設定の簡単な概要で、詳細な説明は後述します。

```toml
paths = ["/path/to/override"] # パス依存関係のオーバーライド

[alias]     # コマンドのエイリアス
b = "build"
c = "check"
t = "test"
r = "run"
rr = "run --release"
recursive_example = "rr --example recursions"
space_example = ["run", "--release", "--", "\"command list\""]

[build]
warnings = "warn"             # 警告の実効リントレベルを調整する
jobs = 1                      # 並列ジョブの数。デフォルトはCPUの数
rustc = "rustc"               # Rustコンパイラーツール
rustc-wrapper = "…"           # `rustc`の代わりにこのラッパーを実行する
rustc-workspace-wrapper = "…" # ワークスペースメンバーに対して`rustc`の代わりにこのラッパーを実行する
rustdoc = "rustdoc"           # ドキュメント生成ツール
target = "tuple"              # ターゲットタプル向けにビルドする（`cargo install`では無視される）
profile = "dev"               # 指定したプロファイルを使ってビルドする（`cargo install`では無視される）
target-dir = "target"         # 生成された成果物を置く場所のパス
build-dir = "target"          # 中間ビルド成果物を置く場所のパス
rustflags = ["…", "…"]        # すべてのコンパイラー呼び出しに渡すカスタムフラグ
rustdocflags = ["…", "…"]     # rustdocに渡すカスタムフラグ
incremental = true            # インクリメンタルコンパイルを有効にするかどうか
dep-info-basedir = "…"        # depfile内のターゲットのベースディレクトリのパス

[credential-alias]
# 認証情報プロバイダーのエイリアスを定義する方法を提供する。
my-alias = ["/usr/bin/cargo-credential-example", "--argument", "value", "--flag"]

[doc]
browser = "chromium"          # `cargo doc --open`で使うブラウザー。
                              # `BROWSER`環境変数を上書きする

[env]
# Cargoが実行するすべてのプロセスに対してENV_VAR_NAME=valueを設定する
ENV_VAR_NAME = "value"
# 環境にすでに存在していても設定する
ENV_VAR_NAME_2 = { value = "value", force = true }
# `value`は`.cargo/config.toml`の親からの相対パスであり、環境変数は完全な絶対パスになる
ENV_VAR_NAME_3 = { value = "relative/path", relative = true }

[future-incompat-report]
frequency = 'always' # 将来の非互換性レポートに関する通知をいつ表示するか

[cache]
auto-clean-frequency = "1 day"   # キャッシュの自動クリーニングを実行する頻度

[cargo-new]
vcs = "none"              # 使用するVCS（'git'、'hg'、'pijul'、'fossil'、'none'）

[http]
debug = false               # HTTPのデバッグ
proxy = "host:port"         # libcurl形式のHTTPプロキシ
ssl-version = "tlsv1.3"     # 使用するTLSのバージョン
ssl-version.max = "tlsv1.3" # TLSの最大バージョン
ssl-version.min = "tlsv1.1" # TLSの最小バージョン
timeout = 30                # 各HTTPリクエストのタイムアウト（秒）
low-speed-limit = 10        # ネットワークタイムアウトのしきい値（バイト/秒）
cainfo = "cert.pem"         # 認証局（CA）バンドルへのパス
proxy-cainfo = "cert.pem"   # プロキシの認証局（CA）バンドルへのパス
check-revoke = true         # SSL証明書の失効をチェックする
multiplexing = true         # HTTP/2の多重化
user-agent = "…"            # user-agentヘッダー

[install]
root = "/some/path"         # `cargo install`のインストール先ディレクトリ
profile = "release"         # 指定したプロファイルを使ってビルドする

[net]
retry = 3                   # ネットワークの再試行回数
git-fetch-with-cli = true   # git操作に`git`実行ファイルを使用する
offline = true              # ネットワークにアクセスしない

[net.ssh]
known-hosts = ["..."]       # 既知のSSHホストキー

[patch.<registry>]
# Cargo.tomlの[patch]と同じキー

[profile.<name>]         # 設定によってプロファイルの設定を変更する。
inherits = "dev"         # [profile.dev]から設定を継承する。
opt-level = 0            # 最適化レベル。
debug = true             # デバッグ情報を含める。
split-debuginfo = '...'  # デバッグ情報の分割動作。
strip = "none"           # シンボルやデバッグ情報を除去する。
debug-assertions = true  # デバッグアサーションを有効にする。
overflow-checks = true   # 実行時の整数オーバーフローチェックを有効にする。
lto = false              # リンク時最適化を設定する。
panic = 'unwind'         # パニック戦略。
incremental = true       # インクリメンタルコンパイル。
codegen-units = 16       # コード生成ユニットの数。
rpath = false            # rpathのリンクオプションを設定する。
trim-paths = "none"      # ビルド出力内のパスをサニタイズする。
[profile.<name>.build-override]  # ビルドスクリプトの設定をオーバーライドする。
# 通常のプロファイルと同じキー。
[profile.<name>.package.<name>]  # パッケージのプロファイルをオーバーライドする。
# 通常のプロファイルと同じキー（`panic`、`lto`、`rpath`を除く）。

[resolver]
lockfile-path = "…"  # 使用されるパスを上書きする
incompatible-rust-versions = "allow"  # これらに対するリゾルバーの反応方法を指定する
incompatible-publish-age = "deny"  # リゾルバーが最近公開されたバージョンをどのように扱うかを指定する

[registries.<name>]  # crates.io以外のレジストリ
index = "…"          # レジストリインデックスのURL
token = "…"          # レジストリの認証トークン
credential-provider = "cargo:token" # このレジストリの認証情報プロバイダー。
min-publish-age = "7 days" # このレジストリについて`registry.global-min-publish-age`を上書きする

[registries.crates-io]
protocol = "sparse"  # crates.ioへのアクセスに使うプロトコル。

[registry]
default = "…"        # デフォルトのレジストリの名前
token = "…"          # crates.ioの認証トークン
credential-provider = "cargo:token"           # crates.ioの認証情報プロバイダー。
global-credential-providers = ["cargo:token"] # デフォルトで使う認証情報プロバイダー。
global-min-publish-age = "7 days" # デフォルトで使用できるレジストリパッケージの期間。

[source.<name>]      # ソースの定義と置き換え
replace-with = "…"   # このソースを指定した名前付きソースで置き換える
directory = "…"      # ディレクトリソースへのパス
registry = "…"       # レジストリソースのURL
local-registry = "…" # ローカルレジストリソースへのパス
git = "…"            # gitリポジトリソースのURL
branch = "…"         # gitリポジトリのブランチ名
tag = "…"            # gitリポジトリのタグ名
rev = "…"            # gitリポジトリのリビジョン

[target.<tuple>]
linker = "…"              # 使用するリンカー
runner = "…"              # 実行ファイルを実行するラッパー
rustflags = ["…", "…"]    # `rustc`用のカスタムフラグ
rustdocflags = ["…", "…"] # `rustdoc`用のカスタムフラグ

[target.<cfg>]
linker = "…"            # 使用するリンカー
runner = "…"            # 実行ファイルを実行するラッパー
rustflags = ["…", "…"]  # `rustc`用のカスタムフラグ

[target.<tuple>.<links>] # `links`ビルドスクリプトのオーバーライド
rustc-link-lib = ["foo"]
rustc-link-search = ["/path/to/foo"]
rustc-flags = "-L /some/path"
rustc-cfg = ['key="value"']
rustc-env = {key = "value"}
rustc-cdylib-link-arg = ["…"]
metadata_key1 = "value"
metadata_key2 = "value"

[term]
quiet = false                    # cargoの出力を静粛にするかどうか
verbose = false                  # cargoが詳細な出力を提供するかどうか
color = 'auto'                   # cargoが出力に色を付けるかどうか
hyperlinks = true                # cargoが出力にリンクを挿入するかどうか
unicode = true                   # cargoが非ASCIIのUnicode文字を使って出力を表示できるかどうか
progress.when = 'auto'           # cargoがプログレスバーを表示するかどうか
progress.width = 80              # プログレスバーの幅
progress.term-integration = true # cargoが進捗をターミナルエミュレーターに報告するかどうか
```
<!-- 翻訳者注: `lockfile-path`のコメントは原文で「Overrides the path used for」と途中で終わっているため、そのまま訳しています。 -->

## 環境変数 {#environment-variables}

Cargoは、TOML設定ファイルに加えて、環境変数によっても設定できます。
`foo.bar`という形式の各設定キーについて、環境変数`CARGO_FOO_BAR`を使って
値を定義することもできます。
キーは大文字に変換され、ドットとダッシュはアンダースコアに変換されます。
例えば、`target.x86_64-unknown-linux-gnu.runner`キーは、
`CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUNNER`環境変数によっても
定義できます。

環境変数はTOML設定ファイルよりも優先されます。
現在、環境変数で定義できるのは、整数、真偽値、文字列、および一部の配列の値のみです。
[以下の説明](#configuration-keys)には、どのキーが環境変数をサポートしているかが
示されており、それ以外のキーは[技術的な問題](https://github.com/rust-lang/cargo/issues/5416)により
サポートされていません。

上記の仕組みに加えて、Cargoはいくつかの特定の[環境変数][env]も
認識します。

## コマンドラインでのオーバーライド {#command-line-overrides}

Cargoは、`--config`コマンドラインオプションによる任意の設定のオーバーライドも
受け付けます。引数は、TOML構文の`KEY=VALUE`か、追加の設定ファイルへのパスとして
指定します。

```console
# TOML構文の`KEY=VALUE`の場合
cargo --config net.git-fetch-with-cli=true fetch

# 設定ファイルへのパスの場合
cargo --config ./path/to/my/extra-config.toml fetch
```

`--config`オプションは複数回指定でき、その場合、値は左から右の順に
マージされます。マージには、複数の設定ファイルが適用される場合と同じ
マージロジックが使われます。この方法で指定された設定値は環境変数よりも優先され、
環境変数は設定ファイルよりも優先されます。

`--config`オプションが追加の設定ファイルとして指定された場合、
この方法で読み込まれた設定ファイルは、`--config`で直接指定された他のオプションと
同じ優先順位のルールに従います。

Bourneシェルの構文を使った例をいくつか示します。

```console
# ほとんどのシェルではエスケープが必要になる。
cargo --config http.proxy=\"http://example.com\" …

# スペースを使うこともできる。
cargo --config "net.git-fetch-with-cli = true" …

# TOMLの配列の例。シングルクォートを使うと読み書きしやすくなる。
cargo --config 'build.rustdocflags = ["--html-in-header", "header.html"]' …

# 複雑なTOMLキーの例。
cargo --config "target.'cfg(all(target_arch = \"arm\", target_os = \"none\"))'.runner = 'my-runner'" …

# プロファイルの設定をオーバーライドする例。
cargo --config profile.dev.package.image.opt-level=3 …
```

## 追加の設定ファイルの読み込み {#including-extra-configuration-files}

設定では、トップレベルの`include`キーを使って他の設定ファイルを読み込むことができます。
これにより、複数のプロジェクト間で設定を共有したり、
複雑な設定を複数のファイルに分割したりできます。

### `include`

* 型: 文字列またはテーブルの配列
* デフォルト: なし
* 環境変数: サポートされていません

追加の設定ファイルを読み込みます。
パスは、それを読み込む設定ファイルからの相対パスです。
`.toml`で終わるパスのみが受け付けられます。

次の形式をサポートしています。

```toml
# パスの配列
include = [
    "frodo.toml",
    "samwise.toml",
]

# より細かく制御するためのインラインテーブル
include = [
    { path = "required.toml" },
    { path = "optional.toml", optional = true },
]
```

> [!NOTE]
> 読みやすさを向上させ、混乱を避けるために、次のことが推奨されます。
> - `include`を設定ファイルの先頭に置く
> - バージョン管理の差分をわかりやすくするために、1行に1つのincludeを書く
> - オプションのincludeが必要な場合はインラインテーブル構文を使う

テーブル構文を使う場合、次のフィールドがサポートされています。

* `path`（文字列、必須）：読み込む設定ファイルへのパス。
* `optional`（真偽値、デフォルト：false）：`true`の場合、存在しないファイルは
  エラーにならずに黙ってスキップされます。

`include`のマージ動作は、他の設定値とは異なります。

1. まず、`include`のパスから設定値が読み込まれます。
    * 読み込まれるファイルは左から右に読み込まれ、
      後のファイルの値が前のファイルの値よりも優先されます。
    * 読み込まれた設定ファイルにも`include`キーが含まれている場合、このステップは再帰的に行われます。
2. 次に、設定ファイル自身の値が、読み込まれた設定の上にマージされ、
   最も高い優先度を持ちます。

## 設定からの相対パス {#config-relative-paths}

設定ファイル内のパスは、絶対パス、相対パス、またはパス区切り文字を含まない名前のみにできます。
パス区切り文字を含まない実行ファイルのパスは、`PATH`環境変数を使って実行ファイルを検索します。
実行ファイル以外のパスは、設定値が定義された場所からの相対パスになります。

具体的なルールは次のとおりです。

* 環境変数の場合、パスは現在の作業ディレクトリからの相対パスです。
* [`--config KEY=VALUE`](#command-line-overrides)オプションから直接読み込まれた設定値の場合、
  パスは現在の作業ディレクトリからの相対パスです。
* 設定ファイルの場合、パスは、その設定ファイルが[階層的な探索](#hierarchical-structure)と
  [`--config <path>`](#command-line-overrides)オプションのどちらによるものであっても、
  設定ファイルが定義されたディレクトリの親ディレクトリからの相対パスです。

> [!IMPORTANT]
> 既存の`.cargo/config.toml`の探索動作との一貫性を保つため、
> `--config <path>`で渡された設定ファイル内のパスも、設定ファイル自体から
> 2階層上からの相対パスになるのは意図的な設計です。
>
> 予期しない結果を避けるための経験則は、追加の設定ファイルを
> プロジェクト内で検出される`.cargo/config.toml`と同じ階層に置くことです。
> 例えば、プロジェクト`/my/project`の場合、
> 設定ファイルを`/my/project/.cargo`の下か、
> `/my/project/.config`のような同じ階層の新しいディレクトリに置くことが推奨されます。

```toml
# 相対パスの例。

[target.x86_64-unknown-linux-gnu]
runner = "foo"  # `PATH`から`foo`を検索する。

[source.vendored-sources]
# ディレクトリは、`.cargo/config.toml`がある場所の親からの相対パス。
# 例えば、`/my/project/.cargo/config.toml`の場合は`/my/project/vendor`になる。
directory = "vendor"
```

## 引数付きの実行ファイルのパス {#executable-paths-with-arguments}

一部のCargoコマンドは外部プログラムを呼び出します。それらは、パスといくつかの引数として
設定できます。

値は、`['/path/to/program', 'somearg']`のような文字列の配列か、
`'/path/to/program somearg'`のようなスペース区切りの文字列にできます。
実行ファイルへのパスにスペースが含まれる場合は、リスト形式を使わなければなりません。

Cargoが、開くパスや実行するパスなどの他の引数をプログラムに渡す場合、
それらはこの形式のオプションの値で指定された最後の引数の後に渡されます。
指定されたプログラムにパス区切り文字が含まれていない場合、Cargoは`PATH`から
その実行ファイルを検索します。

## 認証情報 {#credentials}

機密情報を含む設定値は、`$CARGO_HOME/credentials.toml`ファイルに保存されます。
このファイルは、[`cargo:token`]認証情報プロバイダーを使用している場合に、
[`cargo login`]と[`cargo logout`]によって自動的に作成・更新されます。

トークンは、[`cargo publish`]などの一部のCargoコマンドで、リモートレジストリとの
認証に使われます。トークンを保護し、秘密にしておくよう注意してください。

このファイルはCargoの設定ファイルと同じ形式に従います。

```toml
[registry]
token = "…"   # crates.ioのアクセストークン

[registries.<name>]
token = "…"   # 名前付きレジストリのアクセストークン
```

他のほとんどの設定値と同様に、トークンは環境変数で指定することもできます。
[crates.io]のトークンは`CARGO_REGISTRY_TOKEN`環境変数で指定できます。
他のレジストリのトークンは、`CARGO_REGISTRIES_<name>_TOKEN`という形式の
環境変数で指定できます。ここで`<name>`はすべて大文字のレジストリ名です。

> [!NOTE]
> Cargoは、`.cargo/credentials`のように`.toml`拡張子のない認証情報ファイルも
> 読み書きします。`.toml`拡張子のサポートはバージョン1.39で追加されました。
> バージョン1.68では、Cargoはデフォルトで拡張子付きのファイルに書き込みます。
> ただし、後方互換性のため、両方のファイルが存在する場合、Cargoは拡張子のない
> ファイルを読み書きします。

## 設定キー {#configuration-keys}

このセクションでは、すべての設定キーについて説明します。可変部分を持つキーの説明には、
`target.<tuple>`のように山括弧で注記が付けられています。ここで`<tuple>`の部分は、
`target.x86_64-pc-windows-msvc`のように任意の[ターゲットタプル][target tuple]にできます。

### `paths`
* 型: 文字列（パス）の配列
* デフォルト: なし
* 環境変数: サポートされていません

依存関係のオーバーライドとして使われるローカルパッケージへのパスの配列です。
詳細については[依存関係のオーバーライドの
ガイド](overriding-dependencies.md#paths-overrides)を参照してください。

### `[alias]`
* 型: 文字列または文字列の配列
* デフォルト: 下記を参照
* 環境変数: `CARGO_ALIAS_<name>`

`[alias]`テーブルは、CLIのコマンドエイリアスを定義します。例えば、`cargo
b`の実行は`cargo build`の実行のエイリアスです。テーブル内の各キーは
サブコマンドで、値は実際に実行するコマンドです。値は文字列の配列にでき、
最初の要素がコマンドで、それ以降が引数です。また文字列にすることもでき、
その場合はスペースで分割されてサブコマンドと引数になります。次のエイリアスは
Cargoに組み込まれています。

```toml
[alias]
b = "build"
c = "check"
d = "doc"
t = "test"
r = "run"
rm = "remove"
```

エイリアスで既存の組み込みコマンドを再定義することはできません。

エイリアスは再帰的です。

```toml
[alias]
rr = "run --release"
recursive_example = "rr --example recursions"
```

### `[build]`

`[build]`テーブルは、ビルド時の操作とコンパイラーの設定を制御します。

#### `build.warnings`
* 型: 文字列
* デフォルト: `"warn"`
* 環境変数: `CARGO_BUILD_WARNINGS`

ローカルパッケージのリント警告の実効レベルを調整します。
許可されるレベルは次のとおりです。
* `"warn"`：リントを警告として出力し続けます（デフォルト）。
* `"allow"`：リントを非表示にします。
* `"deny"`：リント警告があるクレートに対してエラーを出力します。
  すべての依存するクレートのリント警告を見るには、`--keep-going`を使用してください。

影響を受けるのはリントである警告（つまりレベルを調整可能なもの）のみであり、
例えばリントでない警告や、`--verbose --verbose`で表示される依存関係からの警告はそのまま残ります。

> **MSRV:** 1.97以降で考慮されます。

#### `build.jobs`
* 型: 整数または文字列
* デフォルト: 論理CPUの数
* 環境変数: `CARGO_BUILD_JOBS`

並列に実行するコンパイラープロセスの最大数を設定します。負の値の場合、
コンパイラープロセスの最大数を論理CPUの数に指定した値を加えたものに設定します。
0にすべきではありません。文字列`default`が指定された場合、値をデフォルトに
戻します。

`--jobs`CLIオプションで上書きできます。

#### `build.rustc`
* 型: 文字列（プログラムのパス）
* デフォルト: `"rustc"`
* 環境変数: `CARGO_BUILD_RUSTC`または`RUSTC`

`rustc`として使う実行ファイルを設定します。

#### `build.rustc-wrapper`
* 型: 文字列（プログラムのパス）
* デフォルト: なし
* 環境変数: `CARGO_BUILD_RUSTC_WRAPPER`または`RUSTC_WRAPPER`

`rustc`の代わりに実行するラッパーを設定します。ラッパーに渡される最初の引数は、
使用する実際の実行ファイルへのパスです
（つまり、`build.rustc`が設定されていればそれ、そうでなければ`"rustc"`）。

#### `build.rustc-workspace-wrapper`
* 型: 文字列（プログラムのパス）
* デフォルト: なし
* 環境変数: `CARGO_BUILD_RUSTC_WORKSPACE_WRAPPER`または`RUSTC_WORKSPACE_WRAPPER`

ワークスペースのメンバーに対してのみ、`rustc`の代わりに実行するラッパーを設定します。
ワークスペースを持たない単一パッケージのプロジェクトをビルドする場合、そのパッケージが
ワークスペースとみなされます。ラッパーに渡される最初の引数は、使用する実際の実行ファイルへの
パスです（つまり、`build.rustc`が設定されていればそれ、そうでなければ`"rustc"`）。
ファイル名のハッシュに影響するため、ラッパーによって生成された成果物は
別々にキャッシュされます。

`rustc-wrapper`と`rustc-workspace-wrapper`の両方が設定されている場合、それらは入れ子になります：
最終的な呼び出しは`$RUSTC_WRAPPER $RUSTC_WORKSPACE_WRAPPER $RUSTC`です。

#### `build.rustdoc`
* 型: 文字列（プログラムのパス）
* デフォルト: `"rustdoc"`
* 環境変数: `CARGO_BUILD_RUSTDOC`または`RUSTDOC`

`rustdoc`として使う実行ファイルを設定します。

#### `build.target`
* 型: 文字列または文字列の配列
* デフォルト: ホストプラットフォーム
* 環境変数: `CARGO_BUILD_TARGET`

コンパイル対象のデフォルトの[ターゲットプラットフォームタプル][target tuple]です。

指定可能な値：
- `rustc --print target-list`でサポートされている任意のターゲット。
- `"host-tuple"`。内部的にホストのターゲットに置き換えられます。これは、一部のクレートを
  クロスコンパイルしていて、ホストのマシンをターゲットとして指定したくない場合に
  特に便利です（例えば、多くのホストで作業される可能性がある共有プロジェクト内の`xtask`など）。
- カスタムターゲット仕様へのパス。詳細は[カスタムターゲットの検索パス](../../rustc/targets/custom.html#custom-target-lookup-path)を参照してください。

`--target`CLIオプションで上書きできます。

```toml
[build]
target = ["x86_64-unknown-linux-gnu", "i686-unknown-linux-gnu"]
```

#### `build.profile`
* 型: 文字列
* デフォルト: `cargo test`の場合は`"test"`、それ以外は`"dev"`
* 環境変数: `CARGO_BUILD_PROFILE`

コンパイルに使うデフォルトの[プロファイル][profile]です。

`--release`または`--profile`CLIオプションで上書きできます。

```toml
[build]
profile = "debug"
```

> **MSRV:** 1.100以降で考慮されます。

#### `build.target-dir`
* 型: 文字列（パス）
* デフォルト: `"target"`
* 環境変数: `CARGO_BUILD_TARGET_DIR`または`CARGO_TARGET_DIR`

すべてのコンパイラー出力を置く場所のパスです。指定されていない場合のデフォルトは、
ワークスペースのルートにある`target`という名前のディレクトリです。

`--target-dir`CLIオプションで上書きできます。

詳細については[ビルドキャッシュのドキュメント](../reference/build-cache.md)を参照してください。

#### `build.build-dir`

* 型: 文字列（パス）
* デフォルト: `build.target-dir`の値がデフォルトになります
* 環境変数: `CARGO_BUILD_BUILD_DIR`

中間ビルド成果物が保存されるディレクトリです。
中間成果物は、ビルドプロセス中にRustc/Cargoによって生成されます。

このオプションはパスのテンプレートをサポートしています。

利用可能なテンプレート変数：
* `{workspace-root}`は現在のワークスペースのルートに解決されます
* `{cargo-cache-home}`は`CARGO_HOME`に解決されます
* `{workspace-path-hash}`はマニフェストのパスのハッシュに解決されます

詳細については[ビルドキャッシュのドキュメント](../reference/build-cache.md)を参照してください。

#### `build.rustflags`
* 型: 文字列または文字列の配列
* デフォルト: なし
* 環境変数: `CARGO_BUILD_RUSTFLAGS`または`CARGO_ENCODED_RUSTFLAGS`または`RUSTFLAGS`

`rustc`に渡す追加のコマンドラインフラグです。値は文字列の配列か、
スペース区切りの文字列にできます。

追加のフラグには相互に排他的な4つのソースがあります。それらは順番にチェックされ、
最初に見つかったものが使われます。

1. `CARGO_ENCODED_RUSTFLAGS`環境変数。
2. `RUSTFLAGS`環境変数。
3. マッチするすべての`target.<tuple>.rustflags`および`target.<cfg>.rustflags`
   設定エントリーを結合したもの。
4. `build.rustflags`設定値。

追加のフラグは[`cargo rustc`]コマンドで渡すこともできます。

`--target`フラグ（または[`build.target`](#buildtarget)）が使われている場合、
フラグはターゲット向けのコンパイラーにのみ渡されます。ビルドスクリプトや手続きマクロなど、
ホスト向けにビルドされるものは引数を受け取りません。
`--target`がない場合、依存関係が共有されるため、フラグはすべてのコンパイラー呼び出し
（ビルドスクリプトと手続きマクロを含む）に渡されます。ビルドスクリプトや手続きマクロに
渡したくない引数があり、ホスト向けにビルドしている場合は、[ホストタプル][target tuple]を
指定して`--target`を渡してください。

Cargo自身が通常管理するフラグを渡すことは推奨されません。例えば、
[プロファイル](profiles.md)によって駆動されるフラグは、適切なプロファイル設定を
設定することで扱うのが最善です。

> [!CAUTION]
> コンパイラーに直接フラグを渡すという低レベルな性質のため、
> 将来のバージョンのCargoが独自に同じまたは類似のフラグを発行し、
> 指定したフラグと干渉して競合を引き起こす可能性があります。
> これは、Cargoが常に後方互換性を保てるとは限らない領域です。

#### `build.rustdocflags`
* 型: 文字列または文字列の配列
* デフォルト: なし
* 環境変数: `CARGO_BUILD_RUSTDOCFLAGS`または`CARGO_ENCODED_RUSTDOCFLAGS`または`RUSTDOCFLAGS`

`rustdoc`に渡す追加のコマンドラインフラグです。値は文字列の配列か、
スペース区切りの文字列にできます。

追加のフラグには相互に排他的な4つのソースがあります。それらは順番にチェックされ、
最初に見つかったものが使われます。

1. `CARGO_ENCODED_RUSTDOCFLAGS`環境変数。
2. `RUSTDOCFLAGS`環境変数。
3. マッチするすべての`target.<tuple>.rustdocflags`および`target.<cfg>.rustdocflags`
  設定エントリーを結合したもの。
4. `build.rustdocflags`設定値。

追加のフラグは[`cargo rustdoc`]コマンドで渡すこともできます。

> [!CAUTION]
> コンパイラーに直接フラグを渡すという低レベルな性質のため、
> 将来のバージョンのCargoが独自に同じまたは類似のフラグを発行し、
> 指定したフラグと干渉して競合を引き起こす可能性があります。
> これは、Cargoが常に後方互換性を保てるとは限らない領域です。

#### `build.incremental`
* 型: 真偽値
* デフォルト: プロファイルから
* 環境変数: `CARGO_BUILD_INCREMENTAL`または`CARGO_INCREMENTAL`

[インクリメンタルコンパイル][incremental compilation]を行うかどうかです。

`CI`が設定されている環境では、設定されていない場合のデフォルトは`CARGO_BUILD_INCREMENTAL=false`です。
それ以外の場合、デフォルトは[プロファイル](profiles.md#incremental)の値を使います。

`CARGO_INCREMENTAL`環境変数を`1`に設定すると、すべてのプロファイルで
インクリメンタルコンパイルを強制的に有効にし、`0`に設定すると無効にします。
この環境変数は設定の値を上書きします。

#### `build.dep-info-basedir`
* 型: 文字列（パス）
* デフォルト: なし
* 環境変数: `CARGO_BUILD_DEP_INFO_BASEDIR`

[dep
info](../reference/build-cache.md#dep-info-files)ファイルのパスから、指定したパスの
接頭辞を取り除きます。この設定は、相対パスを必要とするツールのために、
絶対パスを相対パスに変換することを目的としています。

この設定自体は設定からの相対パスです。例えば、値が`"."`の場合、
`.cargo`ディレクトリの親ディレクトリで始まるすべてのパスから
その部分が取り除かれます。

#### `build.pipelining`

このオプションは非推奨であり、使用されていません。Cargoでは常にパイプライン化が有効です。

### `[credential-alias]`
* 型: 文字列または文字列の配列
* デフォルト: 空
* 環境変数: `CARGO_CREDENTIAL_ALIAS_<name>`

`[credential-alias]`テーブルは、認証情報プロバイダーのエイリアスを定義します。
これらのエイリアスは、`registry.global-credential-providers`配列の要素として、
または特定のレジストリの認証情報プロバイダーとして
`registries.<NAME>.credential-provider`の下で参照できます。

文字列として指定した場合、値はスペースで分割されてパスと引数になります。

例えば、`my-alias`という名前のエイリアスを定義するには次のようにします。

```toml
[credential-alias]
my-alias = ["/usr/bin/cargo-credential-example", "--argument", "value", "--flag"]
```
詳細については[レジストリ認証](registry-authentication.md)を参照してください。

### `[doc]`

`[doc]`テーブルは、[`cargo doc`]コマンドのオプションを定義します。

#### `doc.browser`

* 型: 文字列または文字列の配列（[引数付きのプログラムのパス][program path with args]）
* デフォルト: `BROWSER`環境変数、それがない場合は
  システム固有の方法でリンクを開く

このオプションは、`--open`オプションでドキュメントを開く際に[`cargo doc`]が
使うブラウザーを設定し、`BROWSER`環境変数を上書きします。

### `[cargo-new]`

`[cargo-new]`テーブルは、[`cargo new`]コマンドのデフォルトを定義します。

#### `cargo-new.name`

このオプションは非推奨であり、使用されていません。

#### `cargo-new.email`

このオプションは非推奨であり、使用されていません。

#### `cargo-new.vcs`
* 型: 文字列
* デフォルト: `"git"`または`"none"`
* 環境変数: `CARGO_CARGO_NEW_VCS`

新しいリポジトリを初期化する際に使うソース管理システムを指定します。
有効な値は`git`、`hg`（Mercurialの場合）、`pijul`、`fossil`、またはこの動作を
無効にする`none`です。デフォルトは`git`で、すでにVCSリポジトリ内にいる場合は
`none`です。`--vcs`CLIオプションで上書きできます。

### `[env]`

`[env]`セクションでは、ビルドスクリプト、rustcの呼び出し、`cargo run`、`cargo build`に
対して追加の環境変数を設定できます。

```toml
[env]
OPENSSL_DIR = "/opt/openssl"
```

デフォルトでは、指定された変数は環境にすでに存在する値を上書きしません。
この動作は`force`フラグを設定することで変更できます。

`relative`フラグを設定すると、値は、`config.toml`ファイルを含む`.cargo`ディレクトリの
親ディレクトリからの相対パスである、設定からの相対パスとして評価されます。
環境変数の値は完全な絶対パスになります。

```toml
[env]
TMPDIR = { value = "/home/tmp", force = true }
OPENSSL_DIR = { value = "vendor/openssl", relative = true }
```

### `[future-incompat-report]`

`[future-incompat-report]`テーブルは、[将来の非互換性レポート](future-incompat-report.md)の設定を制御します

#### `future-incompat-report.frequency`
* 型: 文字列
* デフォルト: `"always"`
* 環境変数: `CARGO_FUTURE_INCOMPAT_REPORT_FREQUENCY`

将来の非互換性レポートが利用可能な場合に、ターミナルに通知を表示する頻度を制御します。指定可能な値：

* `always`（デフォルト）：コマンド（例えば`cargo build`）が将来の非互換性レポートを生成した場合、常に通知を表示します
* `never`：通知を表示しません

### `[cache]`

`[cache]`テーブルは、Cargoのキャッシュの設定を定義します。

#### グローバルキャッシュ {#global-caches}

`cargo`コマンドを実行すると、Cargoはグローバルキャッシュ内のどのファイルを使用しているかを自動的に追跡します。
Cargoは定期的に、一定期間使われていないファイルを削除します。
ネットワークからダウンロードする必要があるファイルは、3か月間使われていない場合に削除されます。ネットワークアクセスなしで生成できるファイルは、1か月間使われていない場合に削除されます。

ファイルの自動削除は、すべてのビルドコマンド（`cargo build`、`cargo test`、`cargo check`など）や`cargo fetch`のように、すでにかなりの量の作業を行っているコマンドを実行した場合にのみ行われます。

長期間オフラインになる場合に必要になるかもしれない成果物を削除しないように、`--offline`や`--frozen`などでCargoがオフラインの場合、自動削除は無効になります。

> [!NOTE]
> この追跡は現在、Cargoのホームディレクトリにあるグローバルキャッシュに対してのみ実装されています。
> これには、レジストリインデックスと、レジストリやgit依存関係からダウンロードされたソースファイルが含まれます。
> ビルド成果物の追跡のサポートはまだ実装されておらず、[cargo#13136](https://github.com/rust-lang/cargo/issues/13136)で追跡されています。
>
> さらに、キャッシュのクリーニングを*手動で*実行したり、設定オプションをさらにカスタマイズしたりするための不安定な機能があります。
> 詳細は[不安定な機能の章](unstable.md#gc)を参照してください。

#### `cache.auto-clean-frequency`
* 型: 文字列
* デフォルト: `"1 day"`
* 環境変数: `CARGO_CACHE_AUTO_CLEAN_FREQUENCY`

このオプションは、Cargoがグローバルキャッシュ内の使われていないファイルを自動的に削除する頻度を定義します。
これはファイルがどれだけ古くなければならないかを定義するものでは*ありません*。そのしきい値は[上記](#global-caches)で説明しています。

次の設定をサポートしています。

* `"never"` --- 古いファイルを削除しません。
* `"always"` --- Cargoが実行されるたびに古いファイルの削除をチェックします。
* 整数の後に"seconds"、"minutes"、"hours"、"days"、"weeks"、"months"のいずれかを続けたもの --- 最大でも指定した期間に1回、古いファイルの削除をチェックします。

### `[http]`

`[http]`テーブルは、HTTPの動作の設定を定義します。これには、クレートの依存関係の
取得やリモートgitリポジトリへのアクセスが含まれます。

#### `http.debug`
* 型: 真偽値
* デフォルト: false
* 環境変数: `CARGO_HTTP_DEBUG`

`true`の場合、HTTPリクエストのデバッグを有効にします。デバッグ情報は、
`CARGO_LOG=network=debug`環境変数を設定することで確認できます
（さらに詳しい情報を得るには`network=trace`を使用してください）。

この出力のログを公開の場所に投稿する際は注意してください。出力には、
漏らしたくない認証トークンを含むヘッダーが含まれている可能性があります！
投稿する前に必ずログを確認してください。

#### `http.proxy`
* 型: 文字列
* デフォルト: なし
* 環境変数: `CARGO_HTTP_PROXY`または`HTTPS_PROXY`または`https_proxy`または`http_proxy`

使用するHTTPおよびHTTPSのプロキシを設定します。形式は[libcurl形式][libcurl format]で、
`[protocol://]host[:port]`のようになります。設定されていない場合、Cargoはグローバルなgit設定の
`http.proxy`設定もチェックします。それらがいずれも設定されていない場合、
`HTTPS_PROXY`または`https_proxy`環境変数がHTTPSリクエストのプロキシを設定し、
`http_proxy`がHTTPリクエストのプロキシを設定します。

#### `http.timeout`
* 型: 整数
* デフォルト: 30
* 環境変数: `CARGO_HTTP_TIMEOUT`または`HTTP_TIMEOUT`

各HTTPリクエストのタイムアウトを秒単位で設定します。

#### `http.cainfo`
* 型: 文字列（パス）
* デフォルト: なし
* 環境変数: `CARGO_HTTP_CAINFO`

TLS証明書の検証に使われる、認証局（CA）バンドルファイルへのパスです。
指定されていない場合、Cargoはシステムの証明書を使おうとします。

#### `http.proxy-cainfo`
* 型: 文字列（パス）
* デフォルト: 設定されていない場合は`http.cainfo`にフォールバックします
* 環境変数: `CARGO_HTTP_PROXY_CAINFO`

プロキシのTLS証明書の検証に使われる、認証局（CA）バンドルファイルへのパスです。

#### `http.check-revoke`
* 型: 真偽値
* デフォルト: true（Windows）、false（その他すべて）
* 環境変数: `CARGO_HTTP_CHECK_REVOKE`

TLS証明書の失効チェックを行うかどうかを決定します。
これはWindowsでのみ機能します。

#### `http.ssl-version`
* 型: 文字列または最小／最大のテーブル
* デフォルト: なし
* 環境変数: `CARGO_HTTP_SSL_VERSION`

使用するTLSの最小バージョンを設定します。文字列を取り、指定可能な値は
`"default"`、`"tlsv1"`、`"tlsv1.0"`、`"tlsv1.1"`、`"tlsv1.2"`、`"tlsv1.3"`の
いずれかです。

代わりに、`min`と`max`の2つのキーを持つテーブルを取ることもできます。それぞれ
同じ種類の文字列値を取り、使用するTLSバージョンの最小と最大の範囲を指定します。

デフォルトは、最小バージョンが`"tlsv1.0"`、最大がプラットフォームでサポートされている
最新のバージョン（通常は`"tlsv1.3"`）です。

#### `http.low-speed-limit`
* 型: 整数
* デフォルト: 10
* 環境変数: `CARGO_HTTP_LOW_SPEED_LIMIT`

この設定は、低速な接続に対するタイムアウトの動作を制御します。バイト/秒単位の平均転送速度が、
[`http.timeout`](#httptimeout)秒（デフォルトは30秒）の間、指定した値を下回った場合、
接続が遅すぎるとみなされ、Cargoは中断して再試行します。

#### `http.multiplexing`
* 型: 真偽値
* デフォルト: true
* 環境変数: `CARGO_HTTP_MULTIPLEXING`

`true`の場合、Cargoは多重化を伴うHTTP2プロトコルの使用を試みます。
これにより複数のリクエストが同じ接続を使えるようになり、通常は複数のファイルを
取得する際のパフォーマンスが向上します。`false`の場合、Cargoはパイプライン化なしの
HTTP 1.1を使います。

#### `http.user-agent`
* 型: 文字列
* デフォルト: Cargoのバージョン
* 環境変数: `CARGO_HTTP_USER_AGENT`

使用するカスタムのuser-agentヘッダーを指定します。指定されていない場合のデフォルトは、
Cargoのバージョンを含む文字列です。

### `[install]`

`[install]`テーブルは、[`cargo install`]コマンドのデフォルトを定義します。

#### `install.root`
* 型: 文字列（パス）
* デフォルト: Cargoのホームディレクトリ
* 環境変数: `CARGO_INSTALL_ROOT`

[`cargo
install`]で実行ファイルをインストールするルートディレクトリへのパスを設定します。実行ファイルは
ルートの下の`bin`ディレクトリに置かれます。

インストールされた実行ファイルの情報を追跡するために、`.crates.toml`や
`.crates2.json`などのいくつかの追加ファイルもこのルートの下に作成されます。

指定されていない場合のデフォルトは、Cargoのホームディレクトリ（デフォルトはホームディレクトリ内の
`.cargo`）です。

`--root`コマンドラインオプションで上書きできます。

#### `install.profile`
* 型: 文字列
* デフォルト: `"release"`
* 環境変数: `CARGO_INSTALL_PROFILE`

`cargo install`のコンパイルに使うデフォルトの[プロファイル][profile]です。

`--debug`または`--profile`CLIオプションで上書きできます。

```toml
[install]
profile = "tool"

[profile.tool]
inherits = "release"
lto = true
```

> **MSRV:** 1.100以降で考慮されます。

### `[net]`

`[net]`テーブルは、ネットワークの設定を制御します。

#### `net.retry`
* 型: 整数
* デフォルト: 3
* 環境変数: `CARGO_NET_RETRY`

一時的な可能性のあるネットワークエラーを再試行する回数です。

#### `net.git-fetch-with-cli`
* 型: 真偽値
* デフォルト: 自動検出
* 環境変数: `CARGO_NET_GIT_FETCH_WITH_CLI`

これが`true`の場合、Cargoはレジストリインデックスとgit依存関係の取得に`git`実行ファイルを
使います。`false`の場合、組み込みの`git`ライブラリを使います。

Cargoがサポートしていない特別な認証要件がある場合、これを`true`に設定すると
役立つことがあります。gitの認証のセットアップについての詳細は[Git
認証](../appendix/git-authentication.md)を参照してください。

#### `net.offline`
* 型: 真偽値
* デフォルト: false
* 環境変数: `CARGO_NET_OFFLINE`

これが`true`の場合、Cargoはネットワークへのアクセスを避け、ローカルにキャッシュされた
データで処理を進めようとします。`false`の場合、Cargoは必要に応じてネットワークにアクセスし、
ネットワークエラーが発生した場合はエラーを生成します。

`--offline`コマンドラインオプションで上書きできます。

#### `net.ssh`

`[net.ssh]`テーブルには、SSH接続の設定が含まれます。

#### `net.ssh.known-hosts`
* 型: 文字列の配列
* デフォルト: 説明を参照
* 環境変数: サポートされていません

`known-hosts`配列には、（SSHのgit依存関係などで）SSHサーバーに接続する際に
有効として受け入れるべきSSHホストキーのリストが含まれます。各エントリーは、
OpenSSHの`known_hosts`ファイルに似た形式の文字列であるべきです。各文字列は、
カンマで区切られた1つ以上のホスト名、スペース、キーの種類の名前、スペース、
そしてbase64エンコードされたキーで構成されます。例を示します。

```toml
[net.ssh]
known-hosts = [
    "example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFO4Q5T0UV0SQevair9PFwoxY9dl4pQl3u5phoqJH3cF"
]
```

Cargoは、OpenSSHでサポートされている一般的な場所から既知のホストキーを読み込もうとし、
それらをCargoの設定ファイルに列挙されたものと結合します。
マッチするエントリーのいずれかが正しいキーを持っていれば、接続が許可されます。

Cargoには[github.com][github-keys]のホストキーが組み込まれています。それらが
変更された場合は、新しいキーを設定またはknown_hostsファイルに追加できます。

詳細については[Git認証](../appendix/git-authentication.md#ssh-known-hosts)を
参照してください。

[github-keys]: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

### `[patch]`

[`Cargo.toml`の`[patch]`](overriding-dependencies.md#the-patch-section)を使って
依存関係をオーバーライドできるのと同様に、Cargoの設定ファイルでも依存関係を
オーバーライドして、影響を受けるすべてのビルドにそれらのパッチを適用できます。
形式は`Cargo.toml`で使われるものと同じです。

`.cargo/config.toml`ファイルは通常ソース管理にチェックインされないため、
他の開発者が自分の環境でクレートをコンパイルできるように、可能な限り
`Cargo.toml`を使ったパッチを優先すべきです。Cargoの設定ファイルによるパッチは、
一般に、patchセクションが外部のビルドツールによって自動生成される場合にのみ
適切です。

ある依存関係がCargoの設定ファイルと`Cargo.toml`ファイルの両方でパッチされている場合、
設定ファイルのパッチが使われます。複数の設定ファイルが同じ依存関係をパッチしている場合、
標準のCargoの設定のマージが使われ、現在のディレクトリに最も近い場所で定義された値が
優先され、`$HOME/.cargo/config.toml`が最も低い優先度になります。

そのような`[patch]`セクション内の相対`path`依存関係は、それが現れる設定ファイルからの
相対パスとして解決されます。

### `[profile]`

`[profile]`テーブルを使うと、プロファイルの設定をグローバルに変更したり、
`Cargo.toml`で指定された設定を上書きしたりできます。`Cargo.toml`で指定される
プロファイルと同じ構文とオプションを持ちます。オプションの詳細については
[プロファイルの章][Profiles chapter]を参照してください。

[Profiles chapter]: profiles.md

#### `[profile.<name>.build-override]`
* 環境変数: `CARGO_PROFILE_<name>_BUILD_OVERRIDE_<key>`

build-overrideテーブルは、ビルドスクリプト、手続きマクロ、およびそれらの依存関係の
設定をオーバーライドします。通常のプロファイルと同じキーを持ちます。詳細は
[オーバーライドのセクション](profiles.md#overrides)を参照してください。

#### `[profile.<name>.package.<name>]`
* 環境変数: サポートされていません

packageテーブルは、特定のパッケージの設定をオーバーライドします。通常のプロファイルと
同じキーを持ちますが、`panic`、`lto`、`rpath`の設定は除きます。詳細は
[オーバーライドのセクション](profiles.md#overrides)を参照してください。

#### `profile.<name>.codegen-units`
* 型: 整数
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_CODEGEN_UNITS`

[codegen-units](profiles.md#codegen-units)を参照してください。

#### `profile.<name>.debug`
* 型: 整数または真偽値
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_DEBUG`

[debug](profiles.md#debug)を参照してください。

#### `profile.<name>.split-debuginfo`
* 型: 文字列
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_SPLIT_DEBUGINFO`

[split-debuginfo](profiles.md#split-debuginfo)を参照してください。

#### `profile.<name>.debug-assertions`
* 型: 真偽値
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_DEBUG_ASSERTIONS`

[debug-assertions](profiles.md#debug-assertions)を参照してください。

#### `profile.<name>.incremental`
* 型: 真偽値
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_INCREMENTAL`

[incremental](profiles.md#incremental)を参照してください。

#### `profile.<name>.lto`
* 型: 文字列または真偽値
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_LTO`

[lto](profiles.md#lto)を参照してください。

#### `profile.<name>.overflow-checks`
* 型: 真偽値
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_OVERFLOW_CHECKS`

[overflow-checks](profiles.md#overflow-checks)を参照してください。

#### `profile.<name>.opt-level`
* 型: 整数または文字列
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_OPT_LEVEL`

[opt-level](profiles.md#opt-level)を参照してください。

#### `profile.<name>.panic`
* 型: 文字列
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_PANIC`

[panic](profiles.md#panic)を参照してください。

#### `profile.<name>.rpath`
* 型: 真偽値
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_RPATH`

[rpath](profiles.md#rpath)を参照してください。

#### `profile.<name>.strip`
* 型: 文字列または真偽値
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_STRIP`

[strip](profiles.md#strip)を参照してください。

#### `profile.<name>.trim-paths`
* 型: 文字列
* デフォルト: プロファイルのドキュメントを参照。
* 環境変数: `CARGO_PROFILE_<name>_TRIM_PATHS`

[trim-paths](profiles.md#trim-paths)を参照してください。

### `[resolver]`

`[resolver]`テーブルは、ローカルでの開発向けに[依存関係の解決の動作](resolver.md)を上書きします（例えば`cargo install`は除外されます）。

#### `resolver.lockfile-path`
* 型: 文字列（パス）
* デフォルト: `<workspace_root>/Cargo.lock`
* 環境変数: `CARGO_RESOLVER_LOCKFILE_PATH`

依存関係を解決する際に使うロックファイルへのパスを指定します。
このオプションは、読み取り専用のソースディレクトリで作業する場合に便利です。

パスは`Cargo.lock`で終わらなければなりません。

> **MSRV:** 1.97以上が必要です

#### `resolver.incompatible-rust-versions`
* 型: 文字列
* デフォルト: [`resolver`](resolver.md#resolver-versions)のドキュメントを参照
* 環境変数: `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS`

依存関係のどのバージョンを使うかを解決する際に、互換性のない`package.rust-version`を持つバージョンをどのように扱うかを選択します。
値には次のものがあります。
- `allow`：`rust-version`に互換性のないバージョンを他のバージョンと同様に扱います
- `fallback`：他にマッチするバージョンがない場合にのみ、`rust-version`に互換性のないバージョンを考慮します

次の方法で上書きできます。
- `--ignore-rust-version`CLIオプション
- 依存関係のバージョン要件を、互換性のある`rust-version`を持つどのバージョンよりも高く設定する
- `cargo update`に`--precise`でバージョンを指定する

詳細については[リゾルバー](resolver.md#rust-version)の章を参照してください。

> **MSRV:**
> - `allow`はどのバージョンでもサポートされています
> - `fallback`は1.84以降で考慮されます

#### `resolver.incompatible-publish-age`
* 型: 文字列
* デフォルト: `"deny"`
* 環境変数: `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE`

依存関係のバージョンを解決する際に、
設定された`min-publish-age`と互換性のない`pubtime`（存在する場合）を持つ
バージョンに対する動作を指定します。
値には次のものがあります。

- `allow`：pubtimeに互換性のないバージョンを他のバージョンと同様に扱います
- `deny`：ロックファイルにすでに存在しない限り、pubtimeに互換性のないバージョンを無視します

詳細については[リゾルバー](resolver.md#publish-age)の章を参照してください。

> **MSRV:** 1.100以降で考慮されます

### `[registries]`

`[registries]`テーブルは、追加の[レジストリ][registries]を指定するために使われます。
名前付きの各レジストリのサブテーブルで構成されます。

#### `registries.<name>.index`
* 型: 文字列（URL）
* デフォルト: なし
* 環境変数: `CARGO_REGISTRIES_<name>_INDEX`

レジストリのインデックスのURLを指定します。

#### `registries.<name>.token`
* 型: 文字列
* デフォルト: なし
* 環境変数: `CARGO_REGISTRIES_<name>_TOKEN`

指定したレジストリの認証トークンを指定します。この値は
[認証情報](#credentials)ファイルにのみ記述すべきです。これは、認証が必要な
[`cargo publish`]などのレジストリコマンドで使われます。

`--token`コマンドラインオプションで上書きできます。

#### `registries.<name>.credential-provider`
* 型: 文字列、またはパスと引数の配列
* デフォルト: なし
* 環境変数: `CARGO_REGISTRIES_<name>_CREDENTIAL_PROVIDER`

指定したレジストリの認証情報プロバイダーを指定します。設定されていない場合は、
[`registry.global-credential-providers`](#registryglobal-credential-providers)の
プロバイダーが使われます。

文字列として指定した場合、パスと引数はスペースで分割されます。
スペースを含むパスや引数には、配列を使用してください。

値が[`[credential-alias]`](#credential-alias)テーブルに存在する場合、そのエイリアスが使われます。

詳細については[レジストリ認証](registry-authentication.md)を参照してください。

#### `registries.<name>.min-publish-age`
* 型: 文字列
* デフォルト: [`registry.global-min-publish-age`](#registryglobal-min-publish-age)
* 環境変数: `CARGO_REGISTRIES_<name>_MIN_PUBLISH_AGE`

このレジストリのパッケージについて、[`resolver.incompatible-publish-age`]で
考慮されうる、バージョンの`pubtime`からの最小期間を指定します。
設定されていない場合は、[`registry.global-min-publish-age`](#registryglobal-min-publish-age)が使われます。

レジストリがこれをサポートしていない場合は無視されます。

次の値をサポートしています。

- 整数の後に"seconds"、"minutes"、"hours"、"days"、"weeks"、"months"のいずれかを続けたもの
- すべてのパッケージを許可する`"0"`

一般的には、`"0"`、`"N days"`、`"N weeks"`が使われます。

> **MSRV:** 1.100以降で考慮されます

#### `registries.crates-io.protocol`
* 型: 文字列
* デフォルト: `"sparse"`
* 環境変数: `CARGO_REGISTRIES_CRATES_IO_PROTOCOL`

crates.ioへのアクセスに使うプロトコルを指定します。許可される値は`git`または`sparse`です。

`git`を指定すると、Cargoは[crates.io]にこれまでに公開されたすべてのパッケージのインデックス全体を<https://github.com/rust-lang/crates.io-index/>からクローンします。
インデックスのサイズのため、これはパフォーマンスに影響を与える可能性があります。
`sparse`はより新しいプロトコルで、HTTPSを使って<https://index.crates.io/>から必要なものだけをダウンロードします。
ほとんどの状況で、新しい依存関係の解決のパフォーマンスが大幅に向上します。

レジストリのプロトコルの詳細については[レジストリの章](registries.md)を参照してください。

### `[registry]`

`[registry]`テーブルは、レジストリが指定されていない場合に使われるデフォルトの
レジストリを制御します。

#### `registry.index`

この値はもはや受け付けられないため、使用すべきではありません。

#### `registry.default`
* 型: 文字列
* デフォルト: `"crates-io"`
* 環境変数: `CARGO_REGISTRY_DEFAULT`

[`cargo publish`]などのレジストリコマンドでデフォルトで使う
（[`registries`テーブル](#registries)の）レジストリの名前です。

`--registry`コマンドラインオプションで上書きできます。

#### `registry.credential-provider`
* 型: 文字列、またはパスと引数の配列
* デフォルト: なし
* 環境変数: `CARGO_REGISTRY_CREDENTIAL_PROVIDER`

[crates.io]の認証情報プロバイダーを指定します。設定されていない場合は、
[`registry.global-credential-providers`](#registryglobal-credential-providers)の
プロバイダーが使われます。

文字列として指定した場合、パスと引数はスペースで分割されます。
スペースを含むパスや引数には、配列を使用してください。

値が`[credential-alias]`テーブルに存在する場合、そのエイリアスが使われます。

詳細については[レジストリ認証](registry-authentication.md)を参照してください。

#### `registry.token`
* 型: 文字列
* デフォルト: なし
* 環境変数: `CARGO_REGISTRY_TOKEN`

[crates.io]の認証トークンを指定します。この値は[認証情報](#credentials)ファイルにのみ
記述すべきです。これは、認証が必要な[`cargo publish`]などのレジストリコマンドで
使われます。

`--token`コマンドラインオプションで上書きできます。

#### `registry.global-credential-providers`
* 型: 配列
* デフォルト: `["cargo:token"]`
* 環境変数: `CARGO_REGISTRY_GLOBAL_CREDENTIAL_PROVIDERS`

グローバルな認証情報プロバイダーのリストを指定します。特定のレジストリに対して
`registries.<name>.credential-provider`で認証情報プロバイダーが設定されていない場合、
Cargoはこのリストにある認証情報プロバイダーを使います。リストの末尾にあるプロバイダーほど
優先されます。

パスと引数はスペースで分割されます。パスや引数にスペースが含まれる場合、認証情報
プロバイダーは[`[credential-alias]`](#credential-alias)テーブルで定義し、
ここではそのエイリアスで参照すべきです。

詳細については[レジストリ認証](registry-authentication.md)を参照してください。

#### `registry.global-min-publish-age`
* 型: 文字列
* デフォルト: `"0"`
* 環境変数: `CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE`

パッケージについて、[`resolver.incompatible-publish-age`]で考慮されうる、
バージョンの`pubtime`からのグローバルな最小期間を指定します。
特定のレジストリに対して`registries.<name>.min-publish-age`で`min-publish-age`が
設定されていない場合、Cargoはこの最小公開経過期間を使います。

次の値をサポートしています。

- 整数の後に"seconds"、"minutes"、"hours"、"days"、"weeks"、"months"のいずれかを続けたもの
- すべてのパッケージを許可する`"0"`

一般的には、`"0"`、`"N days"`、`"N weeks"`が使われます。

> **MSRV:** 1.100以降で考慮されます

### `[source]`

`[source]`テーブルは、利用可能なレジストリソースを定義します。詳細については
[ソースの置き換え][Source Replacement]を参照してください。名前付きの各ソースの
サブテーブルで構成されます。1つのソースは1つの種類（directory、registry、
local-registry、git）のみを定義すべきです。

#### `source.<name>.replace-with`
* 型: 文字列
* デフォルト: なし
* 環境変数: サポートされていません

設定されている場合、このソースを指定した名前付きソースまたは名前付きレジストリで置き換えます。

#### `source.<name>.directory`
* 型: 文字列（パス）
* デフォルト: なし
* 環境変数: サポートされていません

ディレクトリソースとして使うディレクトリへのパスを設定します。

#### `source.<name>.registry`
* 型: 文字列（URL）
* デフォルト: なし
* 環境変数: サポートされていません

レジストリソースに使うURLを設定します。

#### `source.<name>.local-registry`
* 型: 文字列（パス）
* デフォルト: なし
* 環境変数: サポートされていません

ローカルレジストリソースとして使うディレクトリへのパスを設定します。

#### `source.<name>.git`
* 型: 文字列（URL）
* デフォルト: なし
* 環境変数: サポートされていません

gitリポジトリソースに使うURLを設定します。

#### `source.<name>.branch`
* 型: 文字列
* デフォルト: なし
* 環境変数: サポートされていません

gitリポジトリに使うブランチ名を設定します。

`branch`、`tag`、`rev`のいずれも設定されていない場合、デフォルトは`master`ブランチです。

#### `source.<name>.tag`
* 型: 文字列
* デフォルト: なし
* 環境変数: サポートされていません

gitリポジトリに使うタグ名を設定します。

`branch`、`tag`、`rev`のいずれも設定されていない場合、デフォルトは`master`ブランチです。

#### `source.<name>.rev`
* 型: 文字列
* デフォルト: なし
* 環境変数: サポートされていません

gitリポジトリに使う[リビジョン][revision]を設定します。

`branch`、`tag`、`rev`のいずれも設定されていない場合、デフォルトは`master`ブランチです。


### `[target]`

`[target]`テーブルは、特定のプラットフォームターゲットの設定を指定するために
使われます。これは、[プラットフォームタプル][target tuple]または[`cfg()`式][`cfg()` expression]の
いずれかであるサブテーブルで構成されます。ターゲットプラットフォームが`<tuple>`の値または
`<cfg>`式のいずれかにマッチする場合、指定された値が使われます。

```toml
[target.thumbv7m-none-eabi]
linker = "arm-none-eabi-gcc"
runner = "my-emulator"
rustflags = ["…", "…"]

[target.'cfg(all(target_arch = "arm", target_os = "none"))']
runner = "my-arm-wrapper"
rustflags = ["…", "…"]
```

`cfg`値は、コンパイラーに組み込まれた値（確認するには`rustc --print=cfg`を実行してください）と、
`rustc`に渡される追加の`--cfg`フラグ（`RUSTFLAGS`で定義されたものなど）から
得られます。`debug_assertions`、`test`、`feature="foo"`のようなCargoのフィーチャー、
または[ビルドスクリプト][build scripts]によって設定された値にマッチさせようとしないでください。

ターゲット仕様のJSONファイルを使用する場合、[`<tuple>`]の値はファイル名の語幹です。
例えば、`--target foo/bar.json`は`[target.bar]`にマッチします。

#### `target.<tuple>.ar`

このオプションは非推奨であり、使用されていません。

#### `target.<tuple>.linker`
* 型: 文字列（プログラムのパス）
* デフォルト: なし
* 環境変数: `CARGO_TARGET_<tuple>_LINKER`

[`<tuple>`]向けにコンパイルする際に（[`-C linker`]を介して）`rustc`に渡されるリンカーを
指定します。デフォルトでは、リンカーは上書きされません。

#### `target.<cfg>.linker`
これは[ターゲットのリンカー](#targettuplelinker)と似ていますが、
[`cfg()`式][`cfg()` expression]を使います。[`<tuple>`]と`<cfg>`の両方のリンカーがマッチする場合、
`<tuple>`が優先されます。現在のターゲットに複数の`<cfg>`リンカーがマッチする場合は
エラーになります。

#### `target.<tuple>.runner`
* 型: 文字列または文字列の配列（[引数付きのプログラムのパス][program path with args]）
* デフォルト: なし
* 環境変数: `CARGO_TARGET_<tuple>_RUNNER`

ランナーが指定されている場合、ターゲット[`<tuple>`]の実行ファイルは、
実際の実行ファイルを引数として渡して、指定されたランナーを呼び出すことで実行されます。
これは[`cargo run`]、[`cargo test`]、[`cargo bench`]コマンドに適用されます。
デフォルトでは、コンパイルされた実行ファイルは直接実行されます。

#### `target.<cfg>.runner`

これは[ターゲットのランナー](#targettuplerunner)と似ていますが、
[`cfg()`式][`cfg()` expression]を使います。[`<tuple>`]と`<cfg>`の両方のランナーがマッチする場合、
`<tuple>`が優先されます。現在のターゲットに複数の`<cfg>`ランナーがマッチする場合は
エラーになります。

#### `target.<tuple>.rustflags`
* 型: 文字列または文字列の配列
* デフォルト: なし
* 環境変数: `CARGO_TARGET_<tuple>_RUSTFLAGS`

この[`<tuple>`]について、カスタムフラグの集合をコンパイラーに渡します。
値は文字列の配列か、スペース区切りの文字列にできます。

追加のフラグを指定するさまざまな方法の詳細については、[`build.rustflags`](#buildrustflags)を
参照してください。

#### `target.<cfg>.rustflags`

これは[ターゲットのrustflags](#targettuplerustflags)と似ていますが、
[`cfg()`式][`cfg()` expression]を使います。複数の`<cfg>`および[`<tuple>`]のエントリーが
現在のターゲットにマッチする場合、フラグは結合されます。

#### `target.<tuple>.rustdocflags`
* 型: 文字列または文字列の配列
* デフォルト: なし
* 環境変数: `CARGO_TARGET_<tuple>_RUSTDOCFLAGS`

この[`<tuple>`]について、カスタムフラグの集合をコンパイラーに渡します。
値は文字列の配列か、スペース区切りの文字列にできます。

追加のフラグを指定するさまざまな方法の詳細については、[`build.rustdocflags`](#buildrustdocflags)を
参照してください。

#### `target.<cfg>.rustdocflags`

これは[ターゲットのrustdocflags](#targettuplerustdocflags)と似ていますが、
[`cfg()`式][`cfg()` expression]を使います。複数の`<cfg>`および[`<tuple>`]のエントリーが
現在のターゲットにマッチする場合、フラグは結合されます。

#### `target.<tuple>.<links>`

linksサブテーブルは、[ビルドスクリプトをオーバーライドする][override a build script]方法を提供します。
指定された場合、指定した`links`ライブラリのビルドスクリプトは実行されず、
代わりに指定された値が使われます。

```toml
[target.x86_64-unknown-linux-gnu.foo]
rustc-link-lib = ["foo"]
rustc-link-search = ["/path/to/foo"]
rustc-flags = "-L /some/path"
rustc-cfg = ['key="value"']
rustc-env = {key = "value"}
rustc-cdylib-link-arg = ["…"]
metadata_key1 = "value"
metadata_key2 = "value"
```

### `[term]`

`[term]`テーブルは、ターミナルの出力とインタラクションを制御します。

#### `term.quiet`
* 型: 真偽値
* デフォルト: false
* 環境変数: `CARGO_TERM_QUIET`

Cargoがログメッセージを表示するかどうかを制御します。

`--quiet`フラグを指定すると、これを上書きして静粛な出力を強制します。
`--verbose`フラグを指定すると、これを上書きして静粛な出力を無効にします。

#### `term.verbose`
* 型: 真偽値
* デフォルト: false
* 環境変数: `CARGO_TERM_VERBOSE`

Cargoが追加の詳細なメッセージを表示するかどうかを制御します。

`--quiet`フラグを指定すると、これを上書きして詳細な出力を無効にします。
`--verbose`フラグを指定すると、これを上書きして詳細な出力を強制します。

#### `term.color`
* 型: 文字列
* デフォルト: `"auto"`
* 環境変数: `CARGO_TERM_COLOR`

ターミナルで色付きの出力を使うかどうかを制御します。指定可能な値：

* `auto`（デフォルト）：ターミナルで色のサポートが利用可能かどうかを自動的に
  検出します。
* `always`：常に色を表示します。
* `never`：色を表示しません。

`--color`コマンドラインオプションで上書きできます。

#### `term.hyperlinks`
* 型: 真偽値
* デフォルト: 自動検出
* 環境変数: `CARGO_TERM_HYPERLINKS`

ターミナルでハイパーリンクを使うかどうかを制御します。

#### `term.unicode`
* 型: 真偽値
* デフォルト: 自動検出
* 環境変数: `CARGO_TERM_UNICODE`

非ASCIIのUnicode文字を使って出力を表示できるかどうかを制御します。

#### `term.progress.when`
* 型: 文字列
* デフォルト: `"auto"`
* 環境変数: `CARGO_TERM_PROGRESS_WHEN`

ターミナルにプログレスバーを表示するかどうかを制御します。指定可能な値：

* `auto`（デフォルト）：プログレスバーを表示するかどうかをインテリジェントに推測します。
* `always`：常にプログレスバーを表示します。
* `never`：プログレスバーを表示しません。

#### `term.progress.width`
* 型: 整数
* デフォルト: なし
* 環境変数: `CARGO_TERM_PROGRESS_WIDTH`

プログレスバーの幅を設定します。

#### `term.progress.term-integration`
* 型: 真偽値
* デフォルト: 自動検出
* 環境変数: `CARGO_TERM_PROGRESS_TERM_INTEGRATION`

タスクバーなどの場所に表示するために、進捗をターミナルエミュレーターに報告します。

[`cargo bench`]: ../commands/cargo-bench.md
[`cargo login`]: ../commands/cargo-login.md
[`cargo logout`]: ../commands/cargo-logout.md
[`cargo doc`]: ../commands/cargo-doc.md
[`cargo new`]: ../commands/cargo-new.md
[`cargo publish`]: ../commands/cargo-publish.md
[`cargo run`]: ../commands/cargo-run.md
[`cargo rustc`]: ../commands/cargo-rustc.md
[`cargo test`]: ../commands/cargo-test.md
[`cargo rustdoc`]: ../commands/cargo-rustdoc.md
[`cargo install`]: ../commands/cargo-install.md
[env]: environment-variables.md
[`cfg()` expression]: ../../reference/conditional-compilation.html
[build scripts]: build-scripts.md
[`-C linker`]: ../../rustc/codegen-options/index.md#linker
[override a build script]: build-scripts.md#overriding-build-scripts
[toml]: https://toml.io/
[incremental compilation]: profiles.md#incremental
[program path with args]: #executable-paths-with-arguments
[libcurl format]: https://everything.curl.dev/transfers/conn/proxies#proxy-types
[source replacement]: source-replacement.md
[revision]: https://git-scm.com/docs/gitrevisions
[registries]: registries.md
[profile]: profiles.md
[`cargo:token`]: registry-authentication.md#cargotoken
[crates.io]: https://crates.io/
[target tuple]: ../appendix/glossary.md#target '「ターゲット」（用語集）'
[`<tuple>`]: ../appendix/glossary.md#target '「ターゲット」（用語集）'
[`resolver.incompatible-publish-age`]: config.md#resolverincompatible-publish-age
