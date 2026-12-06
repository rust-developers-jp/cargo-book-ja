# cargo-search(1)

## 名前 {#name}

cargo-search --- レジストリ内のパッケージを検索する。デフォルトのレジストリはcrates.io

## 書式 {#synopsis}

`cargo search` [_options_] [_query_...]

## 説明 {#description}

<https://crates.io>上のクレートをテキスト検索します。一致したクレートは、その説明とともに、`Cargo.toml`マニフェストにコピーするのに適したTOML形式で表示されます。

## オプション {#options}

### 検索オプション {#search-options}

<dl>

<dt class="option-term" id="option-cargo-search---limit"><a class="option-anchor" href="#option-cargo-search---limit"><code>--limit</code> <em>limit</em></a></dt>
<dd class="option-desc"><p>結果の数を制限します（デフォルト：10、最大：100）。</p>
</dd>


<dt class="option-term" id="option-cargo-search---index"><a class="option-anchor" href="#option-cargo-search---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>使用するレジストリインデックスのURL。</p>
</dd>


<dt class="option-term" id="option-cargo-search---registry"><a class="option-anchor" href="#option-cargo-search---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>使用するレジストリの名前。レジストリ名は<a href="../reference/config.html">Cargoの設定ファイル</a>で定義されます。指定しない場合はデフォルトのレジストリが使用されます。これは<code>registry.default</code>設定キーで定義され、そのデフォルトは<code>crates-io</code>です。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-search--v"><a class="option-anchor" href="#option-cargo-search--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-search---verbose"><a class="option-anchor" href="#option-cargo-search---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加の出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-search--q"><a class="option-anchor" href="#option-cargo-search--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-search---quiet"><a class="option-anchor" href="#option-cargo-search---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-search---color"><a class="option-anchor" href="#option-cargo-search---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-search-+toolchain"><a class="option-anchor" href="#option-cargo-search-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-search---config"><a class="option-anchor" href="#option-cargo-search---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-search--C"><a class="option-anchor" href="#option-cargo-search--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、例えば<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名より前に指定する必要があります。例：<code>cargo -C path/to/my-project build</code></p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-search--h"><a class="option-anchor" href="#option-cargo-search--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-search---help"><a class="option-anchor" href="#option-cargo-search---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-search--Z"><a class="option-anchor" href="#option-cargo-search--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`：Cargoが成功しました。
* `101`：Cargoが完了できませんでした。

## 例 {#examples}

1. crates.ioからパッケージを検索する：

       cargo search serde

## 関連項目 {#see-also}

[cargo(1)](cargo.html), [cargo-install(1)](cargo-install.html), [cargo-publish(1)](cargo-publish.html)
