# cargo-info(1)

## 名前 {#name}

cargo-info --- パッケージに関する情報を表示する。

## 概要 {#synopsis}

`cargo info` [_options_] _spec_

## 説明 {#description}

このコマンドはパッケージに関する情報を表示します。パッケージのCargo.tomlファイルからデータを取得し、人が読みやすい形式で表示します。

## オプション {#options}

### 情報オプション {#info-options}

<dl>

<dt class="option-term" id="option-cargo-info-spec"><a class="option-anchor" href="#option-cargo-info-spec"><em>spec</em></a></dt>
<dd class="option-desc"><p>指定したパッケージに関する情報を取得します。<em>spec</em>にはパッケージIDを指定できます。SPEC形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。指定したパッケージが現在のワークスペースの一部である場合は、ローカルのCargo.tomlファイルの情報が表示されます。<code>Cargo.lock</code>ファイルが存在しない場合は作成されます。バージョンが指定されていない場合は、最小サポートRustバージョン（MSRV）に基づいて適切なバージョンが選択されます。</p>
</dd>

<dt class="option-term" id="option-cargo-info---index"><a class="option-anchor" href="#option-cargo-info---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>使用するレジストリインデックスのURL。</p>
</dd>

<dt class="option-term" id="option-cargo-info---registry"><a class="option-anchor" href="#option-cargo-info---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>使用するレジストリの名前。レジストリ名は<a href="../reference/config.html">Cargoの設定ファイル</a>で定義されます。指定しない場合はデフォルトのレジストリが使用されます。これは<code>registry.default</code>設定キーで定義され、デフォルトは<code>crates-io</code>です。</p>
</dd>

</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-info--v"><a class="option-anchor" href="#option-cargo-info--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-info---verbose"><a class="option-anchor" href="#option-cargo-info---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-info--q"><a class="option-anchor" href="#option-cargo-info--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-info---quiet"><a class="option-anchor" href="#option-cargo-info---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-info---color"><a class="option-anchor" href="#option-cargo-info---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: 端末でカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>

</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo-info---locked"><a class="option-anchor" href="#option-cargo-info---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使用されることを表明します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係の解決によって、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定的なビルドが求められる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-info---offline"><a class="option-anchor" href="#option-cargo-info---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>いかなる理由でもCargoがネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要なときにネットワークが利用できないと、エラーで停止します。このフラグがある場合、Cargoは可能であればネットワークなしで処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決になる可能性があることに注意してください。ローカルのインデックスのコピーにより新しいバージョンがあることが示されている場合でも、Cargoはローカルにダウンロードされたクレートのみを使用するよう制限します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-info---frozen"><a class="option-anchor" href="#option-cargo-info---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>

</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-info-+toolchain"><a class="option-anchor" href="#option-cargo-info-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-info---config"><a class="option-anchor" href="#option-cargo-info---config"><code>--config</code> <em>KEY=VALUE</em> または <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-info--C"><a class="option-anchor" href="#option-cargo-info--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名の前に指定する必要があります（例: <code>cargo -C path/to/my-project build</code>）。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-info--h"><a class="option-anchor" href="#option-cargo-info--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-info---help"><a class="option-anchor" href="#option-cargo-info---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-info--Z"><a class="option-anchor" href="#option-cargo-info--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグ。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境変数 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoは完了できませんでした。

## 例 {#examples}

1. crates.ioの`serde`パッケージを調べる:

        cargo info serde
2. バージョン`1.0.0`の`serde`パッケージを調べる:

        cargo info serde@1.0.0
3. ローカルレジストリの`serde`パッケージを調べる:

        cargo info serde --registry my-registry

## 関連項目 {#see-also}

[cargo(1)](cargo.html), [cargo-search(1)](cargo-search.html)
