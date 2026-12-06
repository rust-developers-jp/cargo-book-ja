# cargo-report(1)

## 名前 {#name}

cargo-report --- さまざまな種類のレポートを生成して表示する

## 書式 {#synopsis}

`cargo report` _type_ [_options_]

## 説明 {#description}

指定された*type*のレポートを表示します --- 現在は`future-incompat`のみがサポートされています

## オプション {#options}

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-report--v"><a class="option-anchor" href="#option-cargo-report--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-report---verbose"><a class="option-anchor" href="#option-cargo-report---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-report--q"><a class="option-anchor" href="#option-cargo-report--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-report---quiet"><a class="option-anchor" href="#option-cargo-report---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-report---color"><a class="option-anchor" href="#option-cargo-report---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: ターミナルでカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>

</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo-report---locked"><a class="option-anchor" href="#option-cargo-report---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使用されることを保証します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係の解決により、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定論的なビルドが望まれる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-report---offline"><a class="option-anchor" href="#option-cargo-report---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Cargoがいかなる理由でもネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要でネットワークが利用できないときはエラーで停止します。このフラグがある場合、Cargoは可能であればネットワークなしで処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決になる可能性があることに注意してください。Cargoは、インデックスのローカルコピーにより新しいバージョンがあると示されている場合でも、ローカルにダウンロード済みのクレートに限定して処理します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-report---frozen"><a class="option-anchor" href="#option-cargo-report---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同じです。</p>
</dd>

</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-report-+toolchain"><a class="option-anchor" href="#option-cargo-report-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みの詳細については、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-report---config"><a class="option-anchor" href="#option-cargo-report---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値を上書きします。引数は<code>KEY=VALUE</code>形式のTOML構文か、追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。詳細は<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-report--C"><a class="option-anchor" href="#option-cargo-report--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションは、<code>cargo -C path/to/my-project build</code>のように、コマンド名より前に指定する必要があります。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-report--h"><a class="option-anchor" href="#option-cargo-report--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-report---help"><a class="option-anchor" href="#option-cargo-report---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-report--Z"><a class="option-anchor" href="#option-cargo-report--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳細は<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、
[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoは完了できませんでした。

## 例 {#examples}

1. 利用可能なレポートの種類を表示する:

       cargo report --help

## 関連項目 {#see-also}

[cargo(1)](cargo.html), [cargo-report-future-incompatibilities(1)](cargo-report-future-incompatibilities.html)
