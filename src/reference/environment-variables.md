# 環境変数 {#environment-variables}

Cargoは、コードで検出したり上書きしたりできるさまざまな環境変数を設定・読み取ります。
以下は、Cargoが設定する変数の一覧を、Cargoがそれらとやり取りするタイミングごとに
整理したものです。

## Cargoが読み取る環境変数 {#environment-variables-cargo-reads}

これらの環境変数を上書きすることで、システム上でのCargoの動作を
変更できます。

* `CARGO_LOG` --- Cargoは[`tracing`]クレートを使ってデバッグログメッセージを表示します。
  `CARGO_LOG`環境変数を`trace`、`debug`、`warn`などの値に設定すると、
  デバッグログを有効にできます。
  通常はデバッグ時にのみ使われます。詳細については
  [デバッグログ][Debug logging]を参照してください。
* `CARGO_HOME` --- Cargoは、レジストリインデックスとクレートのgitチェックアウトの
  ローカルキャッシュを保持しています。デフォルトではこれらは`$HOME/.cargo`
  （Windowsでは`%USERPROFILE%\.cargo`）の下に保存されますが、この変数で
  このディレクトリの場所を上書きできます。一度キャッシュされたクレートは、
  cleanコマンドでは削除されません。
  詳細については[ガイド](../guide/cargo-home.md)を参照してください。
* `CARGO_TARGET_DIR` --- 生成されたすべての成果物を置く場所で、
  現在の作業ディレクトリからの相対パスです。設定で指定するには[`build.target-dir`]を
  参照してください。
* `CARGO` --- 設定されている場合、Cargoはクレートをビルドする際、およびビルドスクリプトや
  外部サブコマンドを実行する際に、自動検出した自身のパスを設定する代わりに、
  この値を転送します。この値はCargoによって直接実行されることはなく、
  常に`cargo`とまったく同じように動作するコマンドを指すべきです。
  この変数の利用者はそれを期待しているからです。
* `RUSTC` --- `rustc`を実行する代わりに、Cargoはここで指定された
  コンパイラーを実行します。設定で指定するには[`build.rustc`]を参照してください。
* `RUSTC_WRAPPER` --- 単に`rustc`を実行する代わりに、Cargoはここで指定された
  ラッパーを実行し、コマンドライン引数としてrustcの呼び出しを渡します。
  最初の引数は実際のrustcへのパスです。`sccache`などのビルドキャッシュツールを
  セットアップするのに便利です。設定で指定するには
  [`build.rustc-wrapper`]を参照してください。これを空文字列に設定すると、
  設定が上書きされ、Cargoはラッパーを使わない状態にリセットされます。
* `RUSTC_WORKSPACE_WRAPPER` --- ワークスペースのメンバーについて、単に`rustc`を実行する代わりに、
  Cargoはここで指定されたラッパーを実行し、コマンドライン引数としてrustcの呼び出しを渡します。
  最初の引数は実際のrustcへのパスです。ワークスペースを持たない単一パッケージの
  プロジェクトをビルドする場合、そのパッケージがワークスペースとみなされます。
  ファイル名のハッシュに影響するため、ラッパーによって生成された成果物は
  別々にキャッシュされます。設定で指定するには[`build.rustc-workspace-wrapper`]を
  参照してください。これを空文字列に設定すると、設定が上書きされ、ワークスペースの
  メンバーに対してラッパーを使わない状態にリセットされます。`RUSTC_WRAPPER`と
  `RUSTC_WORKSPACE_WRAPPER`の両方が設定されている場合、それらは入れ子になります：
  最終的な呼び出しは`$RUSTC_WRAPPER $RUSTC_WORKSPACE_WRAPPER $RUSTC`です。
* `RUSTDOC` --- `rustdoc`を実行する代わりに、Cargoはここで指定された
  `rustdoc`インスタンスを実行します。設定で指定するには[`build.rustdoc`]を参照してください。
* `RUSTDOCFLAGS` --- Cargoが実行するすべての`rustdoc`呼び出しに渡すカスタムフラグの
  スペース区切りのリストです。[`cargo rustdoc`]とは対照的に、これは*すべての*
  `rustdoc`インスタンスにフラグを渡すのに便利です。フラグを設定するその他の方法については
  [`build.rustdocflags`]を参照してください。この文字列は空白で分割されます。
  複数の引数をより確実にエンコードするには、`CARGO_ENCODED_RUSTDOCFLAGS`を
  参照してください。
* `CARGO_ENCODED_RUSTDOCFLAGS` --- Cargoが実行するすべての`rustdoc`呼び出しに渡す、
  `0x1f`（ASCIIのユニットセパレーター）で区切られたカスタムフラグのリストです。
* `RUSTFLAGS` --- Cargoが実行するすべてのコンパイラー呼び出しに渡すカスタムフラグの
  スペース区切りのリストです。[`cargo rustc`]とは対照的に、これは*すべての*
  コンパイラーインスタンスにフラグを渡すのに便利です。フラグを設定するその他の方法については
  [`build.rustflags`]を参照してください。この文字列は空白で分割されます。
  複数の引数をより確実にエンコードするには、`CARGO_ENCODED_RUSTFLAGS`を
  参照してください。
* `CARGO_ENCODED_RUSTFLAGS` --- Cargoが実行するすべてのコンパイラー呼び出しに渡す、
  `0x1f`（ASCIIのユニットセパレーター）で区切られたカスタムフラグのリストです。
* `CARGO_INCREMENTAL` --- これが1に設定されている場合、Cargoは現在のコンパイルで
  [インクリメンタルコンパイル][incremental compilation]を強制的に有効にし、0に設定されている場合は
  強制的に無効にします。この環境変数が存在しない場合は、Cargoのデフォルトが
  使われます。[`build.incremental`]設定値も参照してください。
* `CARGO_CACHE_RUSTC_INFO` --- これが0に設定されている場合、Cargoはコンパイラーの
  バージョン情報をキャッシュしようとしません。
* `HTTPS_PROXY`または`https_proxy`または`http_proxy` --- 使用するHTTPプロキシです。
  詳細は[`http.proxy`]を参照してください。
* `HTTP_TIMEOUT` --- 秒単位のHTTPタイムアウトです。詳細は[`http.timeout`]を
  参照してください。
* `TERM` --- これが`dumb`に設定されている場合、プログレスバーが無効になります。
* `BROWSER` --- [`cargo
  doc`]の`--open`フラグでドキュメントを開くために実行するWebブラウザーです。
  詳細は[`doc.browser`]を参照してください。
* `RUSTFMT` --- `rustfmt`を実行する代わりに、
  [`cargo fmt`](https://github.com/rust-lang/rustfmt)はここで指定された
  `rustfmt`インスタンスを実行します。

### 設定の環境変数 {#configuration-environment-variables}

Cargoは、一部の設定値を環境変数から読み取ります。
詳細については[設定の章][config-env]を参照してください。
まとめると、サポートされている環境変数は次のとおりです。

* `CARGO_ALIAS_<name>` --- コマンドのエイリアス。[`alias`]を参照してください。
* `CARGO_BUILD_WARNINGS` --- ローカルパッケージのリント警告の実効レベル。[`build.warnings`]を参照してください。
* `CARGO_BUILD_JOBS` --- 並列ジョブの数。[`build.jobs`]を参照してください。
* `CARGO_BUILD_RUSTC` --- `rustc`の実行ファイル。[`build.rustc`]を参照してください。
* `CARGO_BUILD_RUSTC_WRAPPER` --- `rustc`のラッパー。[`build.rustc-wrapper`]を参照してください。
* `CARGO_BUILD_RUSTC_WORKSPACE_WRAPPER` --- ワークスペースのメンバー専用の`rustc`のラッパー。[`build.rustc-workspace-wrapper`]を参照してください。
* `CARGO_BUILD_RUSTDOC` --- `rustdoc`の実行ファイル。[`build.rustdoc`]を参照してください。
* `CARGO_BUILD_TARGET` --- デフォルトのターゲットプラットフォーム。[`build.target`]を参照してください。
* `CARGO_BUILD_TARGET_DIR` --- デフォルトの出力ディレクトリ。[`build.target-dir`]を参照してください。
* `CARGO_BUILD_BUILD_DIR` --- デフォルトのビルドディレクトリ。[`build.build-dir`]を参照してください。
* `CARGO_BUILD_PROFILE` --- デフォルトのプロファイル。[`build.profile`]を参照してください。
* `CARGO_BUILD_RUSTFLAGS` --- 追加の`rustc`フラグ。[`build.rustflags`]を参照してください。
* `CARGO_BUILD_RUSTDOCFLAGS` --- 追加の`rustdoc`フラグ。[`build.rustdocflags`]を参照してください。
* `CARGO_BUILD_INCREMENTAL` --- インクリメンタルコンパイル。[`build.incremental`]を参照してください。
* `CARGO_BUILD_DEP_INFO_BASEDIR` --- dep-infoの相対ディレクトリ。[`build.dep-info-basedir`]を参照してください。
* `CARGO_CACHE_AUTO_CLEAN_FREQUENCY` --- キャッシュの自動クリーニングを実行する頻度を設定します。[`cache.auto-clean-frequency`]を参照してください。
* `CARGO_CARGO_NEW_VCS` --- [`cargo new`]で使うデフォルトのソース管理システム。[`cargo-new.vcs`]を参照してください。
* `CARGO_CREDENTIAL_ALIAS_<name>` --- 認証情報プロバイダーのエイリアス。[`credential-alias`]を参照してください。
* `CARGO_FUTURE_INCOMPAT_REPORT_FREQUENCY` --- 将来の非互換性レポートの通知を生成する頻度。[`future-incompat-report.frequency`]を参照してください。
* `CARGO_HTTP_DEBUG` --- HTTPのデバッグを有効にします。[`http.debug`]を参照してください。
* `CARGO_HTTP_PROXY` --- HTTPプロキシを有効にします。[`http.proxy`]を参照してください。
* `CARGO_HTTP_TIMEOUT` --- HTTPタイムアウト。[`http.timeout`]を参照してください。
* `CARGO_HTTP_CAINFO` --- TLSの認証局ファイル。[`http.cainfo`]を参照してください。
* `CARGO_HTTP_PROXY_CAINFO` --- プロキシのTLSの認証局ファイル。[`http.proxy-cainfo`]を参照してください。
* `CARGO_HTTP_CHECK_REVOKE` --- TLS証明書の失効チェックを無効にします。[`http.check-revoke`]を参照してください。
* `CARGO_HTTP_SSL_VERSION` --- 使用するTLSのバージョン。[`http.ssl-version`]を参照してください。
* `CARGO_HTTP_LOW_SPEED_LIMIT` --- HTTPの低速制限。[`http.low-speed-limit`]を参照してください。
* `CARGO_HTTP_MULTIPLEXING` --- HTTP/2の多重化を使用するかどうか。[`http.multiplexing`]を参照してください。
* `CARGO_HTTP_USER_AGENT` --- HTTPのuser-agentヘッダー。[`http.user-agent`]を参照してください。
* `CARGO_INSTALL_ROOT` --- [`cargo install`]のデフォルトのディレクトリ。[`install.root`]を参照してください。
* `CARGO_INSTALL_PROFILE` --- デフォルトのプロファイル。[`install.profile`]を参照してください。
* `CARGO_NET_RETRY` --- ネットワークエラーを再試行する回数。[`net.retry`]を参照してください。
* `CARGO_NET_GIT_FETCH_WITH_CLI` --- 取得に`git`実行ファイルを使用できるようにします。[`net.git-fetch-with-cli`]を参照してください。
* `CARGO_NET_OFFLINE` --- オフラインモード。[`net.offline`]を参照してください。
* `CARGO_PROFILE_<name>_BUILD_OVERRIDE_<key>` --- ビルドスクリプトのプロファイルをオーバーライドします。[`profile.<name>.build-override`]を参照してください。
* `CARGO_PROFILE_<name>_CODEGEN_UNITS` --- コード生成ユニットを設定します。[`profile.<name>.codegen-units`]を参照してください。
* `CARGO_PROFILE_<name>_DEBUG` --- 含めるデバッグ情報の種類。[`profile.<name>.debug`]を参照してください。
* `CARGO_PROFILE_<name>_DEBUG_ASSERTIONS` --- デバッグアサーションを有効／無効にします。[`profile.<name>.debug-assertions`]を参照してください。
* `CARGO_PROFILE_<name>_INCREMENTAL` --- インクリメンタルコンパイルを有効／無効にします。[`profile.<name>.incremental`]を参照してください。
* `CARGO_PROFILE_<name>_LTO` --- リンク時最適化。[`profile.<name>.lto`]を参照してください。
* `CARGO_PROFILE_<name>_OVERFLOW_CHECKS` --- オーバーフローチェックを有効／無効にします。[`profile.<name>.overflow-checks`]を参照してください。
* `CARGO_PROFILE_<name>_OPT_LEVEL` --- 最適化レベルを設定します。[`profile.<name>.opt-level`]を参照してください。
* `CARGO_PROFILE_<name>_PANIC` --- 使用するパニック戦略。[`profile.<name>.panic`]を参照してください。
* `CARGO_PROFILE_<name>_RPATH` --- rpathのリンクオプション。[`profile.<name>.rpath`]を参照してください。
* `CARGO_PROFILE_<name>_SPLIT_DEBUGINFO` --- デバッグファイルの出力動作を制御します。[`profile.<name>.split-debuginfo`]を参照してください。
* `CARGO_PROFILE_<name>_STRIP` --- シンボルおよび／またはデバッグ情報の除去を制御します。[`profile.<name>.strip`]を参照してください。
* `CARGO_REGISTRIES_<name>_CREDENTIAL_PROVIDER` --- レジストリの認証情報プロバイダー。[`registries.<name>.credential-provider`]を参照してください。
* `CARGO_REGISTRIES_<name>_INDEX` --- レジストリインデックスのURL。[`registries.<name>.index`]を参照してください。
* `CARGO_REGISTRIES_<name>_MIN_PUBLISH_AGE` --- レジストリのパッケージの最小公開経過期間。[`registries.<name>.min-publish-age`]を参照してください。
* `CARGO_REGISTRIES_<name>_TOKEN` --- レジストリの認証トークン。[`registries.<name>.token`]を参照してください。
* `CARGO_REGISTRIES_CRATES_IO_PROTOCOL` --- [crates.io]へのアクセスに使うプロトコル。[`registries.crates-io.protocol`]を参照してください。
* `CARGO_REGISTRY_CREDENTIAL_PROVIDER` --- [crates.io]の認証情報プロバイダー。[`registry.credential-provider`]を参照してください。
* `CARGO_REGISTRY_DEFAULT` --- `--registry`フラグのデフォルトのレジストリ。[`registry.default`]を参照してください。
* `CARGO_REGISTRY_GLOBAL_CREDENTIAL_PROVIDERS` --- 個別のプロバイダーが定義されていないレジストリ用の認証情報プロバイダー。[`registry.global-credential-providers`]を参照してください。
* `CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE` --- レジストリのパッケージのデフォルトの最小公開経過期間。[`registry.global-min-publish-age`]を参照してください。
* `CARGO_REGISTRY_TOKEN` --- [crates.io]の認証トークン。[`registry.token`]を参照してください。
* `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE` --- 依存関係の解決時に最近公開されたバージョンをどのように扱うか。[`resolver.incompatible-publish-age`]を参照してください。
* `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS` --- 依存関係の解決時に互換性のないRustバージョンをどのように扱うか。[`resolver.incompatible-rust-versions`]を参照してください。
* `CARGO_RESOLVER_LOCKFILE_PATH` --- ロックファイルへのパス。[`resolver.lockfile-path`]を参照してください。
* `CARGO_TARGET_<tuple>_LINKER` --- 使用するリンカー。[`target.<tuple>.linker`]を参照してください。タプルは[大文字とアンダースコアに変換](config.md#environment-variables)しなければなりません。
* `CARGO_TARGET_<tuple>_RUNNER` --- 実行ファイルのランナー。[`target.<tuple>.runner`]を参照してください。
* `CARGO_TARGET_<tuple>_RUSTFLAGS` --- ターゲット向けの追加の`rustc`フラグ。[`target.<tuple>.rustflags`]を参照してください。
* `CARGO_TARGET_<tuple>_RUSTDOCFLAGS` --- ターゲット向けの追加の`rustdoc`フラグ。[`target.<tuple>.rustdocflags`]を参照してください。
* `CARGO_TERM_QUIET` --- 静粛モード。[`term.quiet`]を参照してください。
* `CARGO_TERM_VERBOSE` --- デフォルトのターミナルの詳細度。[`term.verbose`]を参照してください。
* `CARGO_TERM_COLOR` --- デフォルトのカラーモード。[`term.color`]を参照してください。
* `CARGO_TERM_HYPERLINKS` --- ターミナルでハイパーリンクを使用するかどうか。[`term.hyperlinks`]を参照してください。
* `CARGO_TERM_UNICODE` --- ターミナルの出力で非ASCIIのUnicode文字を使用できるかどうか。[`term.unicode`]を参照してください。
* `CARGO_TERM_PROGRESS_WHEN` --- デフォルトのプログレスバーの表示モード。[`term.progress.when`]を参照してください。
* `CARGO_TERM_PROGRESS_WIDTH` --- デフォルトのプログレスバーの幅。[`term.progress.width`]を参照してください。
* `CARGO_TERM_PROGRESS_TERM_INTEGRATION` --- 進捗をターミナルエミュレーターに報告するかどうか。[`term.progress.term-integration`]を参照してください。

[`cargo doc`]: ../commands/cargo-doc.md
[`cargo install`]: ../commands/cargo-install.md
[`cargo new`]: ../commands/cargo-new.md
[`cargo rustc`]: ../commands/cargo-rustc.md
[`cargo rustdoc`]: ../commands/cargo-rustdoc.md
[config-env]: config.md#environment-variables
[crates.io]: https://crates.io/
[incremental compilation]: profiles.md#incremental
[`alias`]: config.md#alias
[`build.warnings`]: config.md#buildwarnings
[`build.jobs`]: config.md#buildjobs
[`build.rustc`]: config.md#buildrustc
[`build.rustc-wrapper`]: config.md#buildrustc-wrapper
[`build.rustc-workspace-wrapper`]: config.md#buildrustc-workspace-wrapper
[`build.rustdoc`]: config.md#buildrustdoc
[`build.target`]: config.md#buildtarget
[`build.target-dir`]: config.md#buildtarget-dir
[`build.build-dir`]: config.md#buildbuild-dir
[`build.profile`]: config.md#buildprofile
[`build.rustflags`]: config.md#buildrustflags
[`build.rustdocflags`]: config.md#buildrustdocflags
[`build.incremental`]: config.md#buildincremental
[`build.dep-info-basedir`]: config.md#builddep-info-basedir
[`credential-alias`]: config.md#credential-alias
[`doc.browser`]: config.md#docbrowser
[`cache.auto-clean-frequency`]: config.md#cacheauto-clean-frequency
[`cargo-new.name`]: config.md#cargo-newname
[`cargo-new.email`]: config.md#cargo-newemail
[`cargo-new.vcs`]: config.md#cargo-newvcs
[`future-incompat-report.frequency`]: config.md#future-incompat-reportfrequency
[`http.debug`]: config.md#httpdebug
[`http.proxy`]: config.md#httpproxy
[`http.timeout`]: config.md#httptimeout
[`http.cainfo`]: config.md#httpcainfo
[`http.proxy-cainfo`]: config.md#httpproxy-cainfo
[`http.check-revoke`]: config.md#httpcheck-revoke
[`http.ssl-version`]: config.md#httpssl-version
[`http.low-speed-limit`]: config.md#httplow-speed-limit
[`http.multiplexing`]: config.md#httpmultiplexing
[`http.user-agent`]: config.md#httpuser-agent
[`install.root`]: config.md#installroot
[`install.profile`]: config.md#installprofile
[`net.retry`]: config.md#netretry
[`net.git-fetch-with-cli`]: config.md#netgit-fetch-with-cli
[`net.offline`]: config.md#netoffline
[`profile.<name>.build-override`]: config.md#profilenamebuild-override
[`profile.<name>.codegen-units`]: config.md#profilenamecodegen-units
[`profile.<name>.debug`]: config.md#profilenamedebug
[`profile.<name>.debug-assertions`]: config.md#profilenamedebug-assertions
[`profile.<name>.incremental`]: config.md#profilenameincremental
[`profile.<name>.lto`]: config.md#profilenamelto
[`profile.<name>.overflow-checks`]: config.md#profilenameoverflow-checks
[`profile.<name>.opt-level`]: config.md#profilenameopt-level
[`profile.<name>.panic`]: config.md#profilenamepanic
[`profile.<name>.rpath`]: config.md#profilenamerpath
[`profile.<name>.split-debuginfo`]: config.md#profilenamesplit-debuginfo
[`profile.<name>.strip`]: config.md#profilenamestrip
[`resolver.lockfile-path`]: config.md#resolverlockfile-path
[`resolver.incompatible-rust-versions`]: config.md#resolverincompatible-rust-versions
[`resolver.incompatible-publish-age`]: config.md#resolverincompatible-publish-age
[`registries.<name>.credential-provider`]: config.md#registriesnamecredential-provider
[`registries.<name>.index`]: config.md#registriesnameindex
[`registries.<name>.min-publish-age`]: config.md#registriesnamemin-publish-age
[`registries.<name>.token`]: config.md#registriesnametoken
[`registries.crates-io.protocol`]: config.md#registriescrates-ioprotocol
[`registry.credential-provider`]: config.md#registrycredential-provider
[`registry.default`]: config.md#registrydefault
[`registry.global-credential-providers`]: config.md#registryglobal-credential-providers
[`registry.global-min-publish-age`]: config.md#registryglobal-min-publish-age
[`registry.min-publish-age`]: config.md#registrymin-publish-age
[`registry.token`]: config.md#registrytoken
[`target.<tuple>.linker`]: config.md#targettuplelinker
[`target.<tuple>.runner`]: config.md#targettuplerunner
[`target.<tuple>.rustflags`]: config.md#targettuplerustflags
[`target.<tuple>.rustdocflags`]: config.md#targettuplerustdocflags
[`term.quiet`]: config.md#termquiet
[`term.verbose`]: config.md#termverbose
[`term.color`]: config.md#termcolor
[`term.hyperlinks`]: config.md#termhyperlinks
[`term.unicode`]: config.md#termunicode
[`term.progress.when`]: config.md#termprogresswhen
[`term.progress.width`]: config.md#termprogresswidth
[`term.progress.term-integration`]: config.md#termprogressterm-integration

## Cargoがクレート向けに設定する環境変数 {#environment-variables-cargo-sets-for-crates}

Cargoは、クレートのコンパイル時に以下の環境変数をクレートに公開します。
これは`cargo run`や`cargo test`でバイナリを実行する場合にも当てはまることに
注意してください。Rustプログラムでこれらの変数の値を取得するには、
次のようにします。

```rust,ignore
let version = env!("CARGO_PKG_VERSION");
```

これで`version`には`CARGO_PKG_VERSION`の値が入ります。

これらの値のいずれかがマニフェストで提供されていない場合、対応する環境変数は
空文字列`""`に設定されることに注意してください。

* `CARGO` --- ビルドを実行している`cargo`バイナリへのパス。
* `CARGO_MANIFEST_DIR` --- パッケージのマニフェストを含むディレクトリ。
* `CARGO_MANIFEST_PATH` --- パッケージのマニフェストへのパス。
* `CARGO_PKG_VERSION` --- パッケージの完全なバージョン。
* `CARGO_PKG_VERSION_MAJOR` --- パッケージのメジャーバージョン。
* `CARGO_PKG_VERSION_MINOR` --- パッケージのマイナーバージョン。
* `CARGO_PKG_VERSION_PATCH` --- パッケージのパッチバージョン。
* `CARGO_PKG_VERSION_PRE` --- パッケージのプレリリースバージョン。
* `CARGO_PKG_AUTHORS` --- パッケージのマニフェストにある作者のコロン区切りのリスト。
* `CARGO_PKG_NAME` --- パッケージの名前。
* `CARGO_PKG_DESCRIPTION` --- パッケージのマニフェストにある説明。
* `CARGO_PKG_HOMEPAGE` --- パッケージのマニフェストにあるホームページ。
* `CARGO_PKG_REPOSITORY` --- パッケージのマニフェストにあるリポジトリ。
* `CARGO_PKG_LICENSE` --- パッケージのマニフェストにあるライセンス。
* `CARGO_PKG_LICENSE_FILE` --- パッケージのマニフェストにあるライセンスファイル。
* `CARGO_PKG_RUST_VERSION` --- パッケージのマニフェストにあるRustバージョン。
  これは現在のRustバージョンではなく、パッケージがサポートする最小のRustバージョンで
  あることに注意してください。
* `CARGO_PKG_README` --- パッケージのREADMEファイルへのパス。
* `CARGO_CRATE_NAME` --- 現在コンパイルされているクレートの名前。これは[Cargoターゲット][Cargo target]の名前の`-`を`_`に変換したもので、ライブラリ、バイナリ、example、結合テスト、ベンチマークの名前などです。
* `CARGO_BIN_NAME` --- 現在コンパイルされているバイナリの名前。
  [バイナリ][binaries]またはバイナリの[example][examples]に対してのみ設定されます。この名前には
  `.exe`などのファイル拡張子は含まれません。
* `OUT_DIR` --- パッケージにビルドスクリプトがある場合、ビルドスクリプトが出力を置くべき
  フォルダーに設定されます。詳細は後述を参照してください。
  Cargoはこのディレクトリが空であることを保証せず、ビルド間で
  クリーンにされることもありません。
* `CARGO_BIN_EXE_<name>` --- バイナリターゲットの実行ファイルへの絶対パス。
  これは[結合テスト][integration test]またはベンチマークのビルド時にのみ設定されます。
  [`env`マクロ][`env` macro]と組み合わせて、テスト目的で実行する実行ファイルを
  見つけるために使用できます。`<name>`はバイナリターゲットの名前そのままです。
  例えば、`my-program`という名前のバイナリの場合は`CARGO_BIN_EXE_my-program`です。
  バイナリは、有効になっていない必須フィーチャーを持つ場合を除き、
  テストのビルド時に自動的にビルドされます。
* `CARGO_PRIMARY_PACKAGE` --- この環境変数は、ビルドされているパッケージが
  プライマリーである場合に設定されます。プライマリーパッケージとは、ユーザーがコマンドラインで
  選択したもので、`-p`フラグによるか、現在のディレクトリとデフォルトの
  ワークスペースメンバーに基づくデフォルトによって選ばれます。
  この変数は依存関係のビルド時には設定されません。
  ただし、依存関係がワークスペースメンバーでもあり、かつコマンドラインで選択された場合は除きます。
  これはパッケージのコンパイル時にのみ設定されます（バイナリやテストの実行時には設定されません）。
* `CARGO_TARGET_TMPDIR` --- [結合テスト][integration test]またはベンチマークのコードのビルド時にのみ設定されます。
  これはtargetディレクトリ内のディレクトリへのパスで、
  結合テストやベンチマークが必要なデータを自由に置くことができます。
  Cargoはこのディレクトリを最初に作成しますが、その内容は一切管理しません。
  それはテストコードの責任です。

[Cargo target]: cargo-targets.md
[binaries]: cargo-targets.md#binaries
[examples]: cargo-targets.md#examples
[integration test]: cargo-targets.md#integration-tests
[`env` macro]: ../../std/macro.env.html

### 動的ライブラリのパス {#dynamic-library-paths}

Cargoは、`cargo run`や`cargo test`などのコマンドでバイナリをコンパイル・実行する際に、
動的ライブラリのパスも設定します。これは、ビルドプロセスの一部である
共有ライブラリを見つけるのに役立ちます。変数名はプラットフォームによって
異なります。

* Windows: `PATH`
* macOS: `DYLD_FALLBACK_LIBRARY_PATH`
* Unix: `LD_LIBRARY_PATH`
* AIX: `LIBPATH`

値は、Cargoが起動したときの既存の値を拡張したものです。macOSには特別な考慮があり、
`DYLD_FALLBACK_LIBRARY_PATH`がまだ設定されていない場合、デフォルトの
`$HOME/lib:/usr/local/lib:/usr/lib`を追加します。

Cargoは次のパスを含めます。

* [`rustc-link-search`
  命令](build-scripts.md#rustc-link-search)によって任意のビルドスクリプトから
  含められた検索パス。`target`ディレクトリの外にあるパスは削除されます。
  システム上の追加のライブラリが検索パスに必要な場合、環境を適切に設定するのは
  Cargoを実行するユーザーの責任です。
* `target/debug`などのベース出力ディレクトリと、「deps」ディレクトリ。
  これは主に手続きマクロのサポートのためです。
* rustcのsysrootライブラリパス。これは通常、ほとんどのユーザーにとって
  重要ではありません。

## Cargoがビルドスクリプト向けに設定する環境変数 {#environment-variables-cargo-sets-for-build-scripts}

Cargoは、ビルドスクリプトの実行時にいくつかの環境変数を設定します。これらの変数は
ビルドスクリプトのコンパイル時にはまだ設定されていないため、上記の`env!`を使った例は
機能しません。代わりに、ビルドスクリプトの実行時に値を取得する必要があります。

```rust,ignore
use std::env;
let out_dir = env::var("OUT_DIR").unwrap();
```

これで`out_dir`には`OUT_DIR`の値が入ります。

* `CARGO` --- ビルドを実行している`cargo`バイナリへのパス。
* `CARGO_MANIFEST_DIR` --- ビルドされているパッケージ（ビルドスクリプトを含むパッケージ）の
  マニフェストを含むディレクトリ。また、これはビルドスクリプトの開始時の
  現在の作業ディレクトリの値でもあることに注意してください。
* `CARGO_MANIFEST_PATH` --- パッケージのマニフェストへのパス。
* `CARGO_MANIFEST_LINKS` --- マニフェストの`links`の値。
* `CARGO_MAKEFLAGS` --- Cargoの[ジョブサーバー][jobserver]実装がサブプロセスを並列化するために
  必要なパラメーターを含みます。build.rsからのrustcやcargoの呼び出しはすでに
  `CARGO_MAKEFLAGS`を読み取ることができますが、GNU Makeでは、フラグを引数として直接
  指定するか、`MAKEFLAGS`環境変数を通じて指定する必要があります。現在Cargoは
  `MAKEFLAGS`変数を設定しませんが、GNU Makeを呼び出すビルドスクリプトは
  自由にそれを`CARGO_MAKEFLAGS`の内容に設定できます。
* `CARGO_FEATURE_<name>` --- ビルドされているパッケージの有効化された各フィーチャーについて、
  この環境変数が存在します。`<name>`はフィーチャー名を大文字にし、
  `-`を`_`に変換したものです。
* `CARGO_CFG_<cfg>` --- ビルドされているパッケージの各[設定オプション][configuration]について、
  この環境変数には設定の値が入ります。`<cfg>`は設定の名前を大文字にし、
  `-`を`_`に変換したものです。真偽値の設定は、設定されている場合に存在し、
  そうでない場合は存在しません。複数の値を持つ設定は、値を`,`で区切った
  1つの変数に結合されます。これには、コンパイラーに組み込まれた値
  （`rustc --print=cfg`で確認できます）と、ビルドスクリプトや`rustc`に渡される
  追加のフラグ（`RUSTFLAGS`で定義されたものなど）によって設定された値が含まれます。
  これらの変数の例をいくつか示します。
    * `CARGO_CFG_FEATURE` --- ビルドされているパッケージの有効化された各フィーチャー。
    * `CARGO_CFG_UNIX` --- [Unix系プラットフォーム][unix-like platforms]で設定されます。
    * `CARGO_CFG_WINDOWS` --- [Windows系プラットフォーム][windows-like platforms]で設定されます。
    * `CARGO_CFG_TARGET_FAMILY=unix,wasm` --- [ターゲットファミリー][target family]。
    * `CARGO_CFG_TARGET_OS=macos` --- [ターゲットオペレーティングシステム][target operating system]。
    * `CARGO_CFG_TARGET_ARCH=x86_64` --- CPUの[ターゲットアーキテクチャー][target architecture]。
    * `CARGO_CFG_TARGET_VENDOR=apple` --- [ターゲットベンダー][target vendor]。
    * `CARGO_CFG_TARGET_ENV=gnu` --- [ターゲット環境][target environment]のABI。
    * `CARGO_CFG_TARGET_ABI=eabihf` --- [ターゲットABI][target ABI]。
    * `CARGO_CFG_TARGET_POINTER_WIDTH=64` --- CPUの[ポインター幅][pointer width]。
    * `CARGO_CFG_TARGET_ENDIAN=little` --- CPUの[ターゲットエンディアン][target endianness]。
    * `CARGO_CFG_TARGET_FEATURE=mmx,sse` --- 有効化されたCPUの[ターゲットフィーチャー][target features]のリスト。
  > [!NOTE]
  > [ターゲットタプル][Target Tuple]によって`cfg`値の集合は異なるため、
  > あるターゲットタプルに存在する変数が別のターゲットタプルでは利用できない場合があります。
  >
  > `test`などの一部のcfg値は利用できません。
  <!-- Keep alerts separate -->
  > [!TIP]
  > これらの値を読み取るための型付きのAPIとして、環境変数を手動でパースする代わりに
  > [`build-rs`]クレートの使用を検討してください。また、ビルドスクリプトでは
  > `cfg!`マクロや`#[cfg]`属性の代わりに`CARGO_CFG_*`変数を使うべきであることにも
  > 注意してください。それらは*ターゲット*ではなく*ホスト*プラットフォームをチェックします。
* `OUT_DIR` --- すべての出力と中間成果物を置くべきフォルダー。
  このフォルダーはビルドされているパッケージのビルドディレクトリ内にあり、
  そのパッケージに固有のものです。Cargoはビルド間でこのディレクトリを
  クリーンにしたりリセットしたりせず、その内容は再ビルドをまたいで残ることがあります。
  ビルドスクリプトは`OUT_DIR`が空であると想定すべきではなく、作成したファイルの
  管理やクリーンアップに責任を持ちます。これはビルドスクリプトの実行中および
  クレートのコンパイル中に設定されますが、実行時には**利用できません**。
* `TARGET` --- コンパイル対象のターゲットタプル。ネイティブコードはこのタプル向けに
  コンパイルすべきです。詳細については[ターゲットタプル][Target Tuple]の説明を参照してください。
* `HOST` --- Rustコンパイラーのホストタプル。
* `NUM_JOBS` --- 最上位の並列度として指定された並列度。これは、
  `make`のようなシステムに`-j`パラメーターを渡すのに便利です。この環境変数の
  解釈には注意が必要であることに留意してください。歴史的な目的のために
  まだ提供されていますが、例えば最近のバージョンのCargoでは`make -j`を
  実行する必要はなく、代わりに`MAKEFLAGS`環境変数を`CARGO_MAKEFLAGS`の内容に設定して、
  サブmakeの呼び出しでCargoのGNU Make互換の[ジョブサーバー][jobserver]を
  使うようにできます。
* `DEBUG` --- [`debug`]情報が生成される場合は`true`、そうでない場合は`false`。
* `OPT_LEVEL` --- 現在ビルドされているプロファイルの対応する[`opt-level`]変数の値。
* `PROFILE` --- リリースビルドの場合は`release`、それ以外のビルドの場合は`debug`。これは
  [プロファイル][profile]が[`dev`]プロファイルと[`release`]プロファイルのどちらを
  継承しているかに基づいて決定されます。この環境変数の使用は推奨されません。
  `OPT_LEVEL`のような他の環境変数を使う方が、実際に使われている設定を
  より正しく把握できます。
* `DEP_<links>_<key>` --- この一連の環境変数の詳細については、
  [`links`][links]に関するビルドスクリプトのドキュメントを参照してください。
* `RUSTC`、`RUSTDOC` --- Cargoが使用すると決定したコンパイラーとドキュメント生成ツール。
  ビルドスクリプトでも使えるように渡されます。
* `RUSTC_WRAPPER` --- Cargoが使用している`rustc`ラッパー（ある場合）。[`build.rustc-wrapper`]を参照してください。
* `RUSTC_WORKSPACE_WRAPPER` --- Cargoがワークスペースのメンバーに対して使用している
  `rustc`ラッパー（ある場合）。[`build.rustc-workspace-wrapper`]を参照してください。
* `RUSTC_LINKER` --- 指定されている場合、Cargoが現在のターゲットに対して使用すると
  決定したリンカーバイナリへのパス。リンカーは`.cargo/config.toml`を編集して
  変更できます。詳細については[cargoの設定][cargo-config]に関するドキュメントを
  参照してください。
* `CARGO_ENCODED_RUSTFLAGS` --- Cargoが`rustc`を呼び出す際の追加のフラグで、
  `0x1f`文字（ASCIIのユニットセパレーター）で区切られています。
  [`build.rustflags`]を参照してください。Rust 1.55以降、`RUSTFLAGS`は環境から
  削除されていることに注意してください。スクリプトは代わりに`CARGO_ENCODED_RUSTFLAGS`を使うべきです。
* `CARGO_PKG_<var>` --- パッケージ情報の変数で、[クレートのビルド時に提供される][variables set for crates]ものと同じ名前と値を持ちます。
* `CARGO_TRIM_PATHS_SCOPE` --- [`trim-paths`]プロファイルオプションの値。
  ビルドスクリプトが（例えばコンパイラーを呼び出すことによって）ビルドされた成果物に
  絶対パスを持ち込む場合、ユーザーはさまざまな種類の成果物でそれらをサニタイズするよう
  要求できます。
  サニタイズが必要な一般的なパスには、`OUT_DIR`、`CARGO_MANIFEST_DIR`、`CARGO_MANIFEST_PATH`、
  そしてインクルードディレクトリなど、ビルドスクリプトによって持ち込まれたその他のパスが含まれます。
  > [!NOTE]
  > 前方互換性のために、
  > ビルドスクリプトはカンマ区切りのスコープのリストを受け入れるべきです。
* `CARGO_TRIM_PATHS_REMAP` --- Cargoがコンパイラーに渡す`<from>=<to>`形式のパス再マップのペアで、
  プラットフォームのパス区切り文字で結合されています。
  `trim-paths`が`"none"`の場合は空です。
  ビルドスクリプトは、ビルドの他の部分と一貫した方法でパスをサニタイズするために、
  これらのマッピングをC/C++コンパイラーやその他のツールに転送できます。
  例えば`cc`の`-ffile-prefix-map`を通じて転送します。

[`tracing`]: https://docs.rs/tracing
[debug logging]: https://doc.crates.io/contrib/implementation/debugging.html#logging
[unix-like platforms]: ../../reference/conditional-compilation.html#unix-and-windows
[windows-like platforms]: ../../reference/conditional-compilation.html#unix-and-windows
[target family]: ../../reference/conditional-compilation.html#target_family
[target operating system]: ../../reference/conditional-compilation.html#target_os
[target architecture]: ../../reference/conditional-compilation.html#target_arch
[target vendor]: ../../reference/conditional-compilation.html#target_vendor
[target environment]: ../../reference/conditional-compilation.html#target_env
[target ABI]: ../../reference/conditional-compilation.html#target_abi
[pointer width]: ../../reference/conditional-compilation.html#target_pointer_width
[target endianness]: ../../reference/conditional-compilation.html#target_endian
[target features]: ../../reference/conditional-compilation.html#target_feature
[links]: build-scripts.md#the-links-manifest-key
[configuration]: ../../reference/conditional-compilation.html
[jobserver]: https://www.gnu.org/software/make/manual/html_node/Job-Slots.html
[cargo-config]: config.md
[Target Tuple]: ../appendix/glossary.md#target
[variables set for crates]: #environment-variables-cargo-sets-for-crates
[profile]: profiles.md
[`dev`]: profiles.md#dev
[`release`]: profiles.md#release
[`debug`]: profiles.md#debug
[`opt-level`]: profiles.md#opt-level
[`trim-paths`]: profiles.md#trim-paths
[`build-rs`]: https://crates.io/crates/build-rs

## Cargoが`cargo test`向けに設定する環境変数 {#environment-variables-cargo-sets-for-cargo-test}

Cargoは、テストの実行時にいくつかの環境変数を設定します。
テストの実行時に値を取得できます。

```rust,ignore
use std::env;
let out_dir = env::var("CARGO_BIN_EXE_foo").unwrap();
```

* `CARGO_BIN_EXE_<name>` --- バイナリターゲットの実行ファイルへの絶対パス。
  これは[結合テスト][integration test]またはベンチマークの実行時にのみ設定されます。
  `<name>`はバイナリターゲットの名前そのままです。例えば、
  `my-program`という名前のバイナリの場合は`CARGO_BIN_EXE_my-program`です。
  バイナリは、有効になっていない必須フィーチャーを持つ場合を除き、
  テストのビルド時に自動的にビルドされます。

## Cargoがサードパーティーのサブコマンド向けに設定する環境変数 {#environment-variables-cargo-sets-for-3rd-party-subcommands}

Cargoは、サードパーティーのサブコマンド（つまり、`$PATH`に置かれた`cargo-foobar`という
名前のプログラム）に次の環境変数を公開します。

* `CARGO` --- ビルドを実行している`cargo`バイナリへのパス。
* `CARGO_MAKEFLAGS` --- Cargoの[ジョブサーバー][jobserver]実装がサブプロセスを並列化するために
  必要なパラメーターを含みます。
  これは、Cargoがジョブサーバーの存在を検出した場合にのみ設定されます。

環境に関する詳しい情報については、`cargo metadata`を実行してください。
