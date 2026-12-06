# cargo-new(1)

## 名前 {#name}

cargo-new --- 新しいCargoパッケージを作成する

## 書式 {#synopsis}

`cargo new` [_options_] _path_

## 説明 {#description}

このコマンドは、指定されたディレクトリに新しいCargoパッケージを作成します。これには、
`Cargo.toml`マニフェスト、サンプルのソースファイル、VCSの無視ファイルを含む
シンプルなテンプレートが含まれます。ディレクトリがまだVCSリポジトリ内にない場合は、
新しいリポジトリが作成されます（下記の`--vcs`を参照）。

既存のディレクトリに新しいマニフェストを作成する類似のコマンドについては、
[cargo-init(1)](cargo-init.html)を参照してください。

## オプション {#options}

### 新規作成オプション {#new-options}

<dl>

<dt class="option-term" id="option-cargo-new---bin"><a class="option-anchor" href="#option-cargo-new---bin"><code>--bin</code></a></dt>
<dd class="option-desc"><p>バイナリターゲット（<code>src/main.rs</code>）を持つパッケージを作成します。これがデフォルトの動作です。</p>
</dd>


<dt class="option-term" id="option-cargo-new---lib"><a class="option-anchor" href="#option-cargo-new---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>ライブラリターゲット（<code>src/lib.rs</code>）を持つパッケージを作成します。</p>
</dd>


<dt class="option-term" id="option-cargo-new---edition"><a class="option-anchor" href="#option-cargo-new---edition"><code>--edition</code> <em>edition</em></a></dt>
<dd class="option-desc"><p>使用するRustエディションを指定します。デフォルトは2024です。指定可能な値: 2015, 2018, 2021, 2024</p>
</dd>


<dt class="option-term" id="option-cargo-new---name"><a class="option-anchor" href="#option-cargo-new---name"><code>--name</code> <em>name</em></a></dt>
<dd class="option-desc"><p>パッケージ名を設定します。デフォルトはディレクトリ名です。</p>
</dd>


<dt class="option-term" id="option-cargo-new---vcs"><a class="option-anchor" href="#option-cargo-new---vcs"><code>--vcs</code> <em>vcs</em></a></dt>
<dd class="option-desc"><p>指定されたバージョン管理システム（git、hg、pijul、fossil）用に新しいVCSリポジトリを初期化するか、バージョン管理をまったく初期化しません（none）。指定されていない場合、デフォルトは<code>git</code>または設定値<code>cargo-new.vcs</code>で、すでにVCSリポジトリ内にある場合は<code>none</code>です。</p>
</dd>


<dt class="option-term" id="option-cargo-new---registry"><a class="option-anchor" href="#option-cargo-new---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>の<code>publish</code>フィールドを指定されたレジストリ名に設定し、そのレジストリにのみ公開できるように制限します。</p>
<p>レジストリ名は<a href="../reference/config.html">Cargoの設定ファイル</a>で定義されます。指定されていない場合、<code>registry.default</code>設定キーで定義されたデフォルトのレジストリが使用されます。デフォルトのレジストリが設定されておらず、<code>--registry</code>も使用されていない場合、<code>publish</code>フィールドは設定されず、公開は制限されません。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-new--v"><a class="option-anchor" href="#option-cargo-new--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-new---verbose"><a class="option-anchor" href="#option-cargo-new---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-new--q"><a class="option-anchor" href="#option-cargo-new--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-new---quiet"><a class="option-anchor" href="#option-cargo-new---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-new---color"><a class="option-anchor" href="#option-cargo-new---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: ターミナルでカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>

</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-new-+toolchain"><a class="option-anchor" href="#option-cargo-new-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みの詳細については、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-new---config"><a class="option-anchor" href="#option-cargo-new---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値を上書きします。引数は<code>KEY=VALUE</code>形式のTOML構文か、追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。詳細は<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-new--C"><a class="option-anchor" href="#option-cargo-new--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションは、<code>cargo -C path/to/my-project build</code>のように、コマンド名より前に指定する必要があります。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-new--h"><a class="option-anchor" href="#option-cargo-new--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-new---help"><a class="option-anchor" href="#option-cargo-new---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-new--Z"><a class="option-anchor" href="#option-cargo-new--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. 指定されたディレクトリにバイナリのCargoパッケージを作成する:

       cargo new foo

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-init(1)](cargo-init.html)
