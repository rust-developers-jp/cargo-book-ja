# cargo-clean(1)
## 名前 {#name}

cargo-clean --- 生成された成果物を削除する

## 書式 {#synopsis}

`cargo clean` [_options_]

## 説明 {#description}

Cargoが過去に生成した成果物をターゲットディレクトリから
削除します。

オプションを指定しない場合、`cargo clean`はターゲットディレクトリ全体を削除します。

## オプション {#options}

### パッケージの選択 {#package-selection}

パッケージが選択されていない場合、ワークスペース内のすべてのパッケージとすべての依存関係が
クリーンされます。

<dl>

<dt class="option-term" id="option-cargo-clean--p"><a class="option-anchor" href="#option-cargo-clean--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-clean---package"><a class="option-anchor" href="#option-cargo-clean---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージのみをクリーンします。このフラグは
複数回指定できます。SPEC形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---workspace"><a class="option-anchor" href="#option-cargo-clean---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>ワークスペースメンバーの成果物をクリーンします。</p>
</dd>


</dl>

### クリーンオプション {#clean-options}

<dl>

<dt class="option-term" id="option-cargo-clean---dry-run"><a class="option-anchor" href="#option-cargo-clean---dry-run"><code>--dry-run</code></a></dt>
<dd class="option-desc"><p>何も削除せずに、削除される内容の概要を表示します。
実際に削除されるファイルを表示するには、<code>--verbose</code>と併用してください。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---doc"><a class="option-anchor" href="#option-cargo-clean---doc"><code>--doc</code></a></dt>
<dd class="option-desc"><p>このオプションを指定すると、<code>cargo clean</code>はターゲットディレクトリ内の
<code>doc</code>ディレクトリのみを削除します。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---release"><a class="option-anchor" href="#option-cargo-clean---release"><code>--release</code></a></dt>
<dd class="option-desc"><p><code>release</code>ディレクトリ内の成果物のみを削除します。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---profile"><a class="option-anchor" href="#option-cargo-clean---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>指定したプロファイル名のディレクトリ内の成果物のみを削除します。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---target-dir"><a class="option-anchor" href="#option-cargo-clean---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのためのディレクトリです。
<code>CARGO_TARGET_DIR</code>環境変数、または
<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>でも指定できます。
デフォルトはワークスペースのルートにある<code>target</code>です。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---target"><a class="option-anchor" href="#option-cargo-clean---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定したターゲットアーキテクチャ向けにクリーンします。フラグは複数回指定できます。デフォルトはホストアーキテクチャです。タプルの一般的な形式は
<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>です。</p>
<p>指定可能な値:</p>
<ul>
<li><code>rustc --print target-list</code>に含まれる、サポートされている任意のターゲット。</li>
<li><code>"host-tuple"</code>: 内部でホストのターゲットに置き換えられます。これは、一部のクレートをクロスコンパイルしていて、ホストマシンをターゲットとして指定したくない場合（たとえば、多くのホストで作業される可能性がある共有プロジェクト内の<code>xtask</code>）に特に便利です。</li>
<li>カスタムターゲット仕様へのパス。詳しくは<a href="../../rustc/targets/custom.html#custom-target-lookup-path">カスタムターゲットの検索パス</a>を参照してください。</li>
</ul>
<p><code>build.target</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
<p>このフラグを指定すると、Cargoはターゲットの成果物が別のディレクトリに配置される
異なるモードで実行されることに注意してください。詳しくは
<a href="../reference/build-cache.html">ビルドキャッシュ</a>のドキュメントを参照してください。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-clean--v"><a class="option-anchor" href="#option-cargo-clean--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-clean---verbose"><a class="option-anchor" href="#option-cargo-clean---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると「非常に詳細な」出力になり、
依存関係の警告やビルドスクリプトの出力などの追加の出力が含まれます。
<code>term.verbose</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-clean--q"><a class="option-anchor" href="#option-cargo-clean--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-clean---quiet"><a class="option-anchor" href="#option-cargo-clean---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。
<code>term.quiet</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---color"><a class="option-anchor" href="#option-cargo-clean---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: ターミナルでカラーがサポートされているかを
自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>

</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo-clean---manifest-path"><a class="option-anchor" href="#option-cargo-clean---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパスです。デフォルトでは、Cargoはカレントディレクトリ
またはその親ディレクトリから<code>Cargo.toml</code>ファイルを検索します。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---locked"><a class="option-anchor" href="#option-cargo-clean---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係と
バージョンが使用されることを保証します。次のいずれかの状況が発生した場合、
Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>依存関係の解決結果が異なるために、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定的なビルドが求められる環境で
使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---offline"><a class="option-anchor" href="#option-cargo-clean---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Cargoがいかなる理由でもネットワークにアクセスしないようにします。このフラグがない場合、
Cargoはネットワークへのアクセスが必要なのにネットワークが利用できないとき、
エラーで停止します。このフラグを指定すると、Cargoは可能であればネットワークなしで
処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決結果になる可能性があることに注意してください。
Cargoは、インデックスのローカルコピーにより新しいバージョンが示されている場合でも、
ローカルにダウンロード済みのクレートのみを使用します。
オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを
参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---frozen"><a class="option-anchor" href="#option-cargo-clean---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>


</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-clean-+toolchain"><a class="option-anchor" href="#option-cargo-clean-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされており、<code>cargo</code>の最初の引数が
<code>+</code>で始まる場合、rustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として
解釈されます。
ツールチェーンのオーバーライドの仕組みについて詳しくは、
<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を
参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-clean---config"><a class="option-anchor" href="#option-cargo-clean---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文、
または追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。
詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-clean--C"><a class="option-anchor" href="#option-cargo-clean--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、
Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、
<code>.cargo/config.toml</code>を検出するために検索されるディレクトリなどに影響します。このオプションは
コマンド名の前に指定する必要があります。例: <code>cargo -C path/to/my-project build</code>。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightly
チャンネル</a>でのみ利用でき、
有効にするには<code>-Z unstable-options</code>フラグが必要です
（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-clean--h"><a class="option-anchor" href="#option-cargo-clean--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-clean---help"><a class="option-anchor" href="#option-cargo-clean---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-clean--Z"><a class="option-anchor" href="#option-cargo-clean--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly限定の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、
[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoが完了できませんでした。

## 例 {#examples}

1. ターゲットディレクトリ全体を削除する:

       cargo clean

2. リリースの成果物のみを削除する:

       cargo clean --release

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-build(1)](cargo-build.html)
