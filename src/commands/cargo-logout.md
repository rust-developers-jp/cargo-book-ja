# cargo-logout(1)

## 名前 {#name}

cargo-logout --- レジストリのAPIトークンをローカルから削除する

## 概要 {#synopsis}

`cargo logout` [_options_]

## 説明 {#description}

このコマンドは認証情報プロバイダーを実行して、保存されたトークンを削除します。

デフォルトの`cargo:token`認証情報プロバイダーの場合、認証情報は`$CARGO_HOME/credentials.toml`に保存されます。`$CARGO_HOME`のデフォルトはホームディレクトリ内の`.cargo`です。

レジストリにcredential-providerが指定されている場合は、それが使用されます。そうでない場合は、設定値`registry.global-credential-providers`のプロバイダーが、リストの末尾から順に試行されます。

`--registry`が指定されていない場合は、デフォルトのレジストリ（[`registry.default`](../reference/config.html#registrydefault)で設定され、デフォルトは<https://crates.io/>）の認証情報が削除されます。

これはサーバー上のトークンを失効させるものではありません。トークンを失効させる必要がある場合は、レジストリのWebサイトにアクセスしてその指示に従ってください（<https://crates.io/>のトークンを失効させるには<https://crates.io/me>を参照してください）。

## オプション {#options}

### ログアウトオプション {#logout-options}

<dl>
<dt class="option-term" id="option-cargo-logout---registry"><a class="option-anchor" href="#option-cargo-logout---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>使用するレジストリの名前。レジストリ名は<a href="../reference/config.html">Cargoの設定ファイル</a>で定義されます。指定しない場合はデフォルトのレジストリが使用されます。これは<code>registry.default</code>設定キーで定義され、デフォルトは<code>crates-io</code>です。</p>
</dd>

</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-logout--v"><a class="option-anchor" href="#option-cargo-logout--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-logout---verbose"><a class="option-anchor" href="#option-cargo-logout---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-logout--q"><a class="option-anchor" href="#option-cargo-logout--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-logout---quiet"><a class="option-anchor" href="#option-cargo-logout---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-logout---color"><a class="option-anchor" href="#option-cargo-logout---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: 端末でカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>

</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-logout-+toolchain"><a class="option-anchor" href="#option-cargo-logout-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-logout---config"><a class="option-anchor" href="#option-cargo-logout---config"><code>--config</code> <em>KEY=VALUE</em> または <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-logout--C"><a class="option-anchor" href="#option-cargo-logout--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名の前に指定する必要があります（例: <code>cargo -C path/to/my-project build</code>）。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-logout--h"><a class="option-anchor" href="#option-cargo-logout--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-logout---help"><a class="option-anchor" href="#option-cargo-logout---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-logout--Z"><a class="option-anchor" href="#option-cargo-logout--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグ。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境変数 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoは完了できませんでした。

## 例 {#examples}

1. デフォルトのレジストリのトークンを削除する:

       cargo logout

2. 特定のレジストリのトークンを削除する:

       cargo logout --registry my-registry

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-login(1)](cargo-login.html)
