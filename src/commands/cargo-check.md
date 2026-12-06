# cargo-check(1)
## 名前 {#name}

cargo-check --- 現在のパッケージをチェックする

## 書式 {#synopsis}

`cargo check` [_options_]

## 説明 {#description}

ローカルパッケージとそのすべての依存関係にエラーがないかチェックします。これは
基本的に、最後のコード生成のステップを実行せずにパッケージをコンパイルするもので、
`cargo build`を実行するよりも高速です。コンパイラはメタデータファイルをディスクに
保存するため、ソースが変更されていなければ以降の実行でそれらが再利用されます。
一部の診断やエラーはコード生成中にのみ出力されるため、
本質的に`cargo check`では報告されません。

## オプション {#options}

### パッケージの選択 {#package-selection}

パッケージ選択オプションが指定されていない場合、デフォルトでは、選択されるパッケージは
選択されたマニフェストファイルによって決まります（`--manifest-path`が指定されていない場合は
カレントワーキングディレクトリに基づきます）。マニフェストがワークスペースのルートである場合は
ワークスペースのデフォルトメンバーが選択され、そうでない場合はマニフェストで定義された
パッケージのみが選択されます。

ワークスペースのデフォルトメンバーは、ルートマニフェストの
`workspace.default-members`キーで明示的に設定できます。これが設定されていない場合、
仮想ワークスペースではすべてのワークスペースメンバーが含まれ（`--workspace`を指定するのと同等）、
非仮想ワークスペースではルートクレート自体のみが含まれます。

<dl>

<dt class="option-term" id="option-cargo-check--p"><a class="option-anchor" href="#option-cargo-check--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-check---package"><a class="option-anchor" href="#option-cargo-check---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージのみをチェックします。SPEC形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を
参照してください。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの
一般的なUnixのglobパターンをサポートしています。ただし、Cargoが処理する前にシェルが誤って
globパターンを展開しないように、各パターンをシングルクォートまたは
ダブルクォートで囲む必要があります。</p>
</dd>


<dt class="option-term" id="option-cargo-check---workspace"><a class="option-anchor" href="#option-cargo-check---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>ワークスペースのすべてのメンバーをチェックします。</p>
</dd>


<dt class="option-term" id="option-cargo-check---all"><a class="option-anchor" href="#option-cargo-check---all"><code>--all</code></a></dt>
<dd class="option-desc"><p><code>--workspace</code>の非推奨のエイリアスです。</p>
</dd>


<dt class="option-term" id="option-cargo-check---exclude"><a class="option-anchor" href="#option-cargo-check---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージを除外します。<code>--workspace</code>フラグと組み合わせて
使用する必要があります。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの
一般的なUnixのglobパターンをサポートしています。ただし、Cargoが処理する前にシェルが誤って
globパターンを展開しないように、各パターンをシングルクォートまたは
ダブルクォートで囲む必要があります。</p>
</dd>


</dl>

### ターゲットの選択 {#target-selection}

ターゲット選択オプションが指定されていない場合、`cargo check`は選択されたパッケージの
すべてのバイナリターゲットとライブラリターゲットをチェックします。`required-features`が
満たされていないバイナリはスキップされます。

ターゲット選択フラグを指定すると、指定したターゲットのみが
チェックされます。

`--bin`、`--example`、`--test`、`--bench`フラグも
`*`、`?`、`[]`などの一般的なUnixのglobパターンをサポートしていることに注意してください。ただし、
Cargoが処理する前にシェルが誤ってglobパターンを展開しないように、
各globパターンをシングルクォートまたはダブルクォートで囲む必要があります。

<dl>

<dt class="option-term" id="option-cargo-check---lib"><a class="option-anchor" href="#option-cargo-check---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>パッケージのライブラリをチェックします。</p>
</dd>


<dt class="option-term" id="option-cargo-check---bin"><a class="option-anchor" href="#option-cargo-check---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したバイナリをチェックします。このフラグは複数回指定でき、
一般的なUnixのglobパターンをサポートしています。</p>
</dd>


<dt class="option-term" id="option-cargo-check---bins"><a class="option-anchor" href="#option-cargo-check---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>すべてのバイナリターゲットをチェックします。</p>
</dd>


<dt class="option-term" id="option-cargo-check---example"><a class="option-anchor" href="#option-cargo-check---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したサンプルをチェックします。このフラグは複数回指定でき、
一般的なUnixのglobパターンをサポートしています。</p>
</dd>


<dt class="option-term" id="option-cargo-check---examples"><a class="option-anchor" href="#option-cargo-check---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>すべてのサンプルターゲットをチェックします。</p>
</dd>


<dt class="option-term" id="option-cargo-check---test"><a class="option-anchor" href="#option-cargo-check---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定した統合テストをチェックします。このフラグは複数回指定でき、
一般的なUnixのglobパターンをサポートしています。</p>
</dd>


<dt class="option-term" id="option-cargo-check---tests"><a class="option-anchor" href="#option-cargo-check---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p>マニフェストで<code>test = true</code>フラグが設定されているすべてのターゲットを
チェックします。デフォルトでは、これにはユニットテストとしてビルドされるライブラリとバイナリ、
および統合テストが含まれます。これにより必要な依存関係もビルドされるため、
libターゲットが2回ビルドされる可能性があることに注意してください（ユニットテストとして1回、
バイナリや統合テストなどの依存関係として1回）。
ターゲットは、マニフェストのターゲット設定で<code>test</code>フラグを設定することで
有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-check---bench"><a class="option-anchor" href="#option-cargo-check---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したベンチマークをチェックします。このフラグは複数回指定でき、
一般的なUnixのglobパターンをサポートしています。</p>
</dd>


<dt class="option-term" id="option-cargo-check---benches"><a class="option-anchor" href="#option-cargo-check---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p>マニフェストで<code>bench = true</code>フラグが設定されているすべてのターゲットを
チェックします。デフォルトでは、これにはベンチマークとしてビルドされるライブラリとバイナリ、
およびbenchターゲットが含まれます。これにより必要な依存関係もビルドされるため、
libターゲットが2回ビルドされる可能性があることに注意してください（ベンチマークとして1回、
バイナリやベンチマークなどの依存関係として1回）。
ターゲットは、マニフェストのターゲット設定で<code>bench</code>フラグを設定することで
有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-check---all-targets"><a class="option-anchor" href="#option-cargo-check---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>すべてのターゲットをチェックします。これは<code>--lib --bins --tests --benches --examples</code>を指定するのと同等です。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。
フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで
`default`フィーチャーが有効になります。

詳しくは[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)
を参照してください。

<dl>

<dt class="option-term" id="option-cargo-check--F"><a class="option-anchor" href="#option-cargo-check--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-check---features"><a class="option-anchor" href="#option-cargo-check---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーのスペースまたはカンマ区切りのリストです。ワークスペース
メンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。
このフラグは複数回指定でき、指定したすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-check---all-features"><a class="option-anchor" href="#option-cargo-check---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージで利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-check---no-default-features"><a class="option-anchor" href="#option-cargo-check---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### コンパイルオプション {#compilation-options}

<dl>

<dt class="option-term" id="option-cargo-check---target"><a class="option-anchor" href="#option-cargo-check---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定したターゲットアーキテクチャ向けにチェックします。フラグは複数回指定できます。デフォルトはホストアーキテクチャです。タプルの一般的な形式は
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


<dt class="option-term" id="option-cargo-check--r"><a class="option-anchor" href="#option-cargo-check--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-check---release"><a class="option-anchor" href="#option-cargo-check---release"><code>--release</code></a></dt>
<dd class="option-desc"><p><code>release</code>プロファイルで最適化された成果物をチェックします。
特定のプロファイルを名前で選択するには、<code>--profile</code>オプションも参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-check---profile"><a class="option-anchor" href="#option-cargo-check---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>指定したプロファイルでチェックします。</p>
<p>特別なケースとして、<code>test</code>プロファイルを指定すると、テストモードでのチェックも
有効になり、テストのチェックと<code>test</code>のcfgオプションが有効になります。
詳しくは<a href="https://doc.rust-lang.org/rustc/tests/index.html">rustcのテスト</a>を
参照してください。</p>
<p>プロファイルについて詳しくは<a href="../reference/profiles.html">リファレンス</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-check---timings"><a class="option-anchor" href="#option-cargo-check---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>各コンパイルにかかった時間を出力し、時間経過に伴う並行処理の
情報を記録します。</p>
<p>ビルドの最後に、<code>cargo-timing.html</code>ファイルが<code>target/cargo-timings</code>
ディレクトリに書き込まれます。以前の実行結果を確認したい場合のために、
ファイル名にタイムスタンプを含む追加のレポートも書き込まれます。
これらのレポートは人間が読むためのものであり、機械可読な
タイミングデータは提供しません。</p>
</dd>



</dl>

### 出力オプション {#output-options}

<dl>
<dt class="option-term" id="option-cargo-check---target-dir"><a class="option-anchor" href="#option-cargo-check---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのためのディレクトリです。
<code>CARGO_TARGET_DIR</code>環境変数、または
<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>でも指定できます。
デフォルトはワークスペースのルートにある<code>target</code>です。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-check--v"><a class="option-anchor" href="#option-cargo-check--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-check---verbose"><a class="option-anchor" href="#option-cargo-check---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると「非常に詳細な」出力になり、
依存関係の警告やビルドスクリプトの出力などの追加の出力が含まれます。
<code>term.verbose</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-check--q"><a class="option-anchor" href="#option-cargo-check--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-check---quiet"><a class="option-anchor" href="#option-cargo-check---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。
<code>term.quiet</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-check---color"><a class="option-anchor" href="#option-cargo-check---color"><code>--color</code> <em>when</em></a></dt>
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


<dt class="option-term" id="option-cargo-check---message-format"><a class="option-anchor" href="#option-cargo-check---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>診断メッセージの出力形式です。複数回指定でき、
カンマ区切りの値で構成されます。有効な値:</p>
<ul>
<li><code>human</code>（デフォルト）: 人間が読めるテキスト形式で表示します。
<code>short</code>および<code>json</code>とは競合します。</li>
<li><code>short</code>: より短い、人間が読めるテキストメッセージを出力します。<code>human</code>
および<code>json</code>とは競合します。</li>
<li><code>json</code>: JSONメッセージを標準出力に出力します。詳しくは
<a href="../reference/external-tools.html#json-messages">リファレンス</a>
を参照してください。<code>human</code>および<code>short</code>とは競合します。</li>
<li><code>json-diagnostic-short</code>: JSONメッセージの<code>rendered</code>フィールドに、
rustcによる「short」形式のレンダリングが含まれるようにします。<code>human</code>または<code>short</code>とは併用できません。</li>
<li><code>json-diagnostic-rendered-ansi</code>: JSONメッセージの<code>rendered</code>フィールドに、
rustcのデフォルトの配色を反映するためのANSIカラーコードが
埋め込まれるようにします。<code>human</code>または<code>short</code>とは併用できません。</li>
<li><code>json-render-diagnostics</code>: 出力されるJSONメッセージにrustcの診断を含めず、
代わりにrustcからのJSON診断をCargo自身がレンダリングするよう
指示します。Cargo自身のJSON診断と、rustcからのその他のメッセージは
引き続き出力されます。<code>human</code>または<code>short</code>とは併用できません。</li>
</ul>
</dd>


</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo-check---manifest-path"><a class="option-anchor" href="#option-cargo-check---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパスです。デフォルトでは、Cargoはカレントディレクトリ
またはその親ディレクトリから<code>Cargo.toml</code>ファイルを検索します。</p>
</dd>


<dt class="option-term" id="option-cargo-check---ignore-rust-version"><a class="option-anchor" href="#option-cargo-check---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>パッケージの<code>rust-version</code>指定を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-check---locked"><a class="option-anchor" href="#option-cargo-check---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-check---offline"><a class="option-anchor" href="#option-cargo-check---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-check---frozen"><a class="option-anchor" href="#option-cargo-check---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>


</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-check-+toolchain"><a class="option-anchor" href="#option-cargo-check-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされており、<code>cargo</code>の最初の引数が
<code>+</code>で始まる場合、rustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として
解釈されます。
ツールチェーンのオーバーライドの仕組みについて詳しくは、
<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を
参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-check---config"><a class="option-anchor" href="#option-cargo-check---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文、
または追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。
詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-check--C"><a class="option-anchor" href="#option-cargo-check--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、
Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、
<code>.cargo/config.toml</code>を検出するために検索されるディレクトリなどに影響します。このオプションは
コマンド名の前に指定する必要があります。例: <code>cargo -C path/to/my-project build</code>。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightly
チャンネル</a>でのみ利用でき、
有効にするには<code>-Z unstable-options</code>フラグが必要です
（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-check--h"><a class="option-anchor" href="#option-cargo-check--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-check---help"><a class="option-anchor" href="#option-cargo-check---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-check--Z"><a class="option-anchor" href="#option-cargo-check--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly限定の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

### その他のオプション {#miscellaneous-options}

<dl>
<dt class="option-term" id="option-cargo-check--j"><a class="option-anchor" href="#option-cargo-check--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-check---jobs"><a class="option-anchor" href="#option-cargo-check---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>並列に実行するジョブの数です。
<code>build.jobs</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトは
論理CPUの数です。負の値を指定した場合、並列ジョブの最大数は
論理CPUの数に指定した値を加えたものになります。
文字列<code>default</code>を指定すると、値がデフォルトに戻ります。
0にしないでください。</p>
</dd>

<dt class="option-term" id="option-cargo-check---keep-going"><a class="option-anchor" href="#option-cargo-check---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>最初に失敗したクレートでビルドを中止するのではなく、
依存関係グラフ内のできるだけ多くのクレートをビルドします。</p>
<p>たとえば、現在のパッケージが依存関係<code>fails</code>と<code>works</code>に依存していて、
そのうち一方のビルドが失敗する場合、<code>cargo check -j1</code>は成功する方を
ビルドするかどうかわかりません（Cargoが2つのビルドのどちらを先に実行するかに
よります）。一方、<code>cargo check -j1 --keep-going</code>は、先に実行した方が
失敗した場合でも、必ず両方のビルドを実行します。</p>
</dd>

<dt class="option-term" id="option-cargo-check---future-incompat-report"><a class="option-anchor" href="#option-cargo-check---future-incompat-report"><code>--future-incompat-report</code></a></dt>
<dd class="option-desc"><p>このコマンドの実行中に生成された将来非互換の警告について、
将来非互換レポートを表示します</p>
<p><a href="cargo-report.html">cargo-report(1)</a>を参照してください</p>
</dd>

</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、
[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoが完了できませんでした。

## 例 {#examples}

1. ローカルパッケージにエラーがないかチェックする:

       cargo check

2. ユニットテストを含むすべてのターゲットをチェックする:

       cargo check --all-targets --profile=test

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-build(1)](cargo-build.html)
