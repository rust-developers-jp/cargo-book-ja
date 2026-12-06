# cargo-init(1)

## 名前 {#name}

cargo-init --- 既存のディレクトリに新しいCargoパッケージを作成する

## 概要 {#synopsis}

`cargo init` [_options_] [_path_]

## 説明 {#description}

このコマンドはカレントディレクトリに新しいCargoマニフェストを作成します。引数としてパスを指定すると、指定したディレクトリに作成します。

ディレクトリ内に一般的な名前のRustソースファイルがすでにある場合は、それらが使用されます。ない場合は、サンプルの`src/main.rs`ファイル、または`--lib`が渡された場合は`src/lib.rs`が作成されます。

ディレクトリがまだVCSリポジトリ内にない場合は、新しいリポジトリが作成されます（後述の`--vcs`を参照）。

新しいディレクトリに新しいパッケージを作成する同様のコマンドについては、[cargo-new(1)](cargo-new.html)を参照してください。

## オプション {#options}

### 初期化オプション {#init-options}

<dl>

<dt class="option-term" id="option-cargo-init---bin"><a class="option-anchor" href="#option-cargo-init---bin"><code>--bin</code></a></dt>
<dd class="option-desc"><p>バイナリターゲット（<code>src/main.rs</code>）を持つパッケージを作成します。これがデフォルトの動作です。</p>
</dd>


<dt class="option-term" id="option-cargo-init---lib"><a class="option-anchor" href="#option-cargo-init---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>ライブラリターゲット（<code>src/lib.rs</code>）を持つパッケージを作成します。</p>
</dd>


<dt class="option-term" id="option-cargo-init---edition"><a class="option-anchor" href="#option-cargo-init---edition"><code>--edition</code> <em>edition</em></a></dt>
<dd class="option-desc"><p>使用するRustのエディションを指定します。デフォルトは2024です。指定可能な値: 2015, 2018, 2021, 2024</p>
</dd>


<dt class="option-term" id="option-cargo-init---name"><a class="option-anchor" href="#option-cargo-init---name"><code>--name</code> <em>name</em></a></dt>
<dd class="option-desc"><p>パッケージ名を設定します。デフォルトはディレクトリ名です。</p>
</dd>


<dt class="option-term" id="option-cargo-init---vcs"><a class="option-anchor" href="#option-cargo-init---vcs"><code>--vcs</code> <em>vcs</em></a></dt>
<dd class="option-desc"><p>指定したバージョン管理システム（git、hg、pijul、またはfossil）の新しいVCSリポジトリを初期化するか、バージョン管理をまったく初期化しません（none）。指定しない場合、デフォルトは<code>git</code>または設定値<code>cargo-new.vcs</code>、すでにVCSリポジトリ内にいる場合は<code>none</code>です。</p>
</dd>


<dt class="option-term" id="option-cargo-init---registry"><a class="option-anchor" href="#option-cargo-init---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>の<code>publish</code>フィールドを指定したレジストリ名に設定し、そのレジストリへの公開のみに制限します。</p>
<p>レジストリ名は<a href="../reference/config.html">Cargoの設定ファイル</a>で定義されます。指定しない場合は、<code>registry.default</code>設定キーで定義されたデフォルトのレジストリが使用されます。デフォルトのレジストリが設定されておらず、<code>--registry</code>も使用されていない場合、<code>publish</code>フィールドは設定されません。つまり、公開は制限されません。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-init--v"><a class="option-anchor" href="#option-cargo-init--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-init---verbose"><a class="option-anchor" href="#option-cargo-init---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-init--q"><a class="option-anchor" href="#option-cargo-init--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-init---quiet"><a class="option-anchor" href="#option-cargo-init---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-init---color"><a class="option-anchor" href="#option-cargo-init---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-init-+toolchain"><a class="option-anchor" href="#option-cargo-init-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-init---config"><a class="option-anchor" href="#option-cargo-init---config"><code>--config</code> <em>KEY=VALUE</em> または <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-init--C"><a class="option-anchor" href="#option-cargo-init--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名の前に指定する必要があります（例: <code>cargo -C path/to/my-project build</code>）。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-init--h"><a class="option-anchor" href="#option-cargo-init--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-init---help"><a class="option-anchor" href="#option-cargo-init---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-init--Z"><a class="option-anchor" href="#option-cargo-init--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグ。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境変数 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoは完了できませんでした。

## 例 {#examples}

1. カレントディレクトリにバイナリのCargoパッケージを作成する:

       cargo init

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-new(1)](cargo-new.html)
