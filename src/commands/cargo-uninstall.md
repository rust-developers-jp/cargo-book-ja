# cargo-uninstall(1)

## 名前 {#name}

cargo-uninstall --- Rustのバイナリを削除する

## 書式 {#synopsis}

`cargo uninstall` [_options_] [_spec_...]

## 説明 {#description}

このコマンドは、[cargo-install(1)](cargo-install.html)でインストールされたパッケージを削除します。*spec*引数は、削除するパッケージのパッケージID指定です（[cargo-pkgid(1)](cargo-pkgid.html)を参照）。

デフォルトではクレートのすべてのバイナリが削除されますが、`--bin`フラグと`--example`フラグを使用して特定のバイナリのみを削除できます。

インストールのルートは、以下の優先順位で決定されます。

- `--root`オプション
- `CARGO_INSTALL_ROOT`環境変数
- `install.root`のCargoの[設定値](../reference/config.html)
- `CARGO_HOME`環境変数
- `$HOME/.cargo`

## オプション {#options}

### アンインストールオプション {#uninstall-options}

<dl>

<dt class="option-term" id="option-cargo-uninstall--p"><a class="option-anchor" href="#option-cargo-uninstall--p"><code>-p</code></a></dt>
<dt class="option-term" id="option-cargo-uninstall---package"><a class="option-anchor" href="#option-cargo-uninstall---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>アンインストールするパッケージ。</p>
</dd>


<dt class="option-term" id="option-cargo-uninstall---bin"><a class="option-anchor" href="#option-cargo-uninstall---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>バイナリ<em>name</em>のみをアンインストールします。</p>
</dd>


<dt class="option-term" id="option-cargo-uninstall---root"><a class="option-anchor" href="#option-cargo-uninstall---root"><code>--root</code> <em>dir</em></a></dt>
<dd class="option-desc"><p>パッケージをアンインストールするディレクトリ。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>

<dt class="option-term" id="option-cargo-uninstall--v"><a class="option-anchor" href="#option-cargo-uninstall--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-uninstall---verbose"><a class="option-anchor" href="#option-cargo-uninstall---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加の出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-uninstall--q"><a class="option-anchor" href="#option-cargo-uninstall--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-uninstall---quiet"><a class="option-anchor" href="#option-cargo-uninstall---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-uninstall---color"><a class="option-anchor" href="#option-cargo-uninstall---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値は次のとおりです。</p>
<ul>
<li><code>auto</code>（デフォルト）：端末でカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>：常にカラーで表示します。</li>
<li><code>never</code>：カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-uninstall-+toolchain"><a class="option-anchor" href="#option-cargo-uninstall-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-uninstall---config"><a class="option-anchor" href="#option-cargo-uninstall---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-uninstall--C"><a class="option-anchor" href="#option-cargo-uninstall--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、例えば<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名より前に指定する必要があります。例：<code>cargo -C path/to/my-project build</code></p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-uninstall--h"><a class="option-anchor" href="#option-cargo-uninstall--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-uninstall---help"><a class="option-anchor" href="#option-cargo-uninstall---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-uninstall--Z"><a class="option-anchor" href="#option-cargo-uninstall--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`：Cargoが成功しました。
* `101`：Cargoが完了できませんでした。

## 例 {#examples}

1. 以前にインストールしたパッケージをアンインストールする。

       cargo uninstall ripgrep

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-install(1)](cargo-install.html)
