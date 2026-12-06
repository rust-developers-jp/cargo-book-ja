# cargo-rustdoc(1)
## 名前 {#name}

cargo-rustdoc --- 指定したカスタムフラグを使用してパッケージのドキュメントをビルドする

## 書式 {#synopsis}

`cargo rustdoc` [_options_] [`--` _args_]

## 説明 {#description}

現在のパッケージ（または`-p`が指定されている場合はそのパッケージ）の指定された
ターゲットが、指定された*args*を最後のrustdoc呼び出しに渡してドキュメント化
されます。このコマンドでは、依存関係はドキュメント化されません。rustdocは
引き続き`-L`、`--extern`、`--crate-type`などの引数を無条件に受け取り、
指定された*args*は単にrustdoc呼び出しに追加されるだけであることに注意してください。

rustdocのフラグに関するドキュメントについては、<https://doc.rust-lang.org/rustdoc/index.html>を
参照してください。

追加の引数が指定されている場合、このコマンドでは、コンパイルされるターゲットが
1つだけである必要があります。現在のパッケージで複数のターゲットが利用可能な
場合は、`--lib`、`--bin`などのフィルタを使用して、コンパイルするターゲットを
選択する必要があります。

Cargoが起動するすべてのrustdocプロセスにフラグを渡すには、
`RUSTDOCFLAGS`[環境変数](../reference/environment-variables.html)
または`build.rustdocflags`[設定値](../reference/config.html)を使用してください。

## オプション {#options}

### ドキュメントオプション {#documentation-options}

<dl>

<dt class="option-term" id="option-cargo-rustdoc---open"><a class="option-anchor" href="#option-cargo-rustdoc---open"><code>--open</code></a></dt>
<dd class="option-desc"><p>ビルド後にブラウザでドキュメントを開きます。<code>BROWSER</code>環境変数で別のブラウザを定義するか、<a href="../reference/config.html#docbrowser"><code>doc.browser</code></a>設定オプションを使用しない限り、デフォルトのブラウザが使用されます。</p>
</dd>


</dl>

### パッケージの選択 {#package-selection}

デフォルトでは、現在の作業ディレクトリにあるパッケージが選択されます。`-p`
フラグを使用すると、ワークスペース内の別のパッケージを選択できます。

<dl>

<dt class="option-term" id="option-cargo-rustdoc--p"><a class="option-anchor" href="#option-cargo-rustdoc--p"><code>-p</code> <em>spec</em></a></dt>
<dt class="option-term" id="option-cargo-rustdoc---package"><a class="option-anchor" href="#option-cargo-rustdoc---package"><code>--package</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>ドキュメント化するパッケージ。SPECの形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。</p>
</dd>


</dl>

### ターゲットの選択 {#target-selection}

ターゲット選択オプションが指定されていない場合、`cargo rustdoc`は、選択された
パッケージのすべてのバイナリターゲットとライブラリターゲットをドキュメント化します。
バイナリの名前がlibターゲットと同じ場合、そのバイナリはスキップされます。
不足している`required-features`を持つバイナリはスキップされます。

ターゲット選択フラグを渡すと、指定されたターゲットのみが
ドキュメント化されます。

`--bin`、`--example`、`--test`、`--bench`フラグも、`*`、`?`、`[]`などの
一般的なUnixのglobパターンをサポートすることに注意してください。ただし、
Cargoが処理する前にシェルが誤ってglobパターンを展開しないように、各globパターンを
シングルクォートまたはダブルクォートで囲む必要があります。

<dl>

<dt class="option-term" id="option-cargo-rustdoc---lib"><a class="option-anchor" href="#option-cargo-rustdoc---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>パッケージのライブラリをドキュメント化します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---bin"><a class="option-anchor" href="#option-cargo-rustdoc---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定されたバイナリをドキュメント化します。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---bins"><a class="option-anchor" href="#option-cargo-rustdoc---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>すべてのバイナリターゲットをドキュメント化します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---example"><a class="option-anchor" href="#option-cargo-rustdoc---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定されたexampleをドキュメント化します。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---examples"><a class="option-anchor" href="#option-cargo-rustdoc---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>すべてのexampleターゲットをドキュメント化します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---test"><a class="option-anchor" href="#option-cargo-rustdoc---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定された結合テストをドキュメント化します。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---tests"><a class="option-anchor" href="#option-cargo-rustdoc---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p>マニフェストで<code>test = true</code>フラグが設定されているすべてのターゲットをドキュメント化します。デフォルトでは、これにはユニットテストとしてビルドされるライブラリとバイナリ、および結合テストが含まれます。これは必要な依存関係もビルドするため、libターゲットが2回ビルドされる場合があることに注意してください（ユニットテストとして1回、バイナリや結合テストなどの依存関係として1回）。ターゲットは、マニフェストのターゲット設定で<code>test</code>フラグを設定することで、有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---bench"><a class="option-anchor" href="#option-cargo-rustdoc---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定されたベンチマークをドキュメント化します。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---benches"><a class="option-anchor" href="#option-cargo-rustdoc---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p>マニフェストで<code>bench = true</code>フラグが設定されているすべてのターゲットをドキュメント化します。デフォルトでは、これにはベンチマークとしてビルドされるライブラリとバイナリ、およびベンチマークターゲットが含まれます。これは必要な依存関係もビルドするため、libターゲットが2回ビルドされる場合があることに注意してください（ベンチマークとして1回、バイナリやベンチマークなどの依存関係として1回）。ターゲットは、マニフェストのターゲット設定で<code>bench</code>フラグを設定することで、有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---all-targets"><a class="option-anchor" href="#option-cargo-rustdoc---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>すべてのターゲットをドキュメント化します。これは<code>--lib --bins --tests --benches --examples</code>を指定するのと同等です。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。
フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで
`default`フィーチャーが有効になります。

詳細については、[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)
を参照してください。

<dl>

<dt class="option-term" id="option-cargo-rustdoc--F"><a class="option-anchor" href="#option-cargo-rustdoc--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-rustdoc---features"><a class="option-anchor" href="#option-cargo-rustdoc---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーの、スペースまたはカンマ区切りのリスト。ワークスペースメンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。このフラグは複数回指定でき、指定されたすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---all-features"><a class="option-anchor" href="#option-cargo-rustdoc---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージの、利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---no-default-features"><a class="option-anchor" href="#option-cargo-rustdoc---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### コンパイルオプション {#compilation-options}

<dl>

<dt class="option-term" id="option-cargo-rustdoc---target"><a class="option-anchor" href="#option-cargo-rustdoc---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定されたターゲットアーキテクチャ向けにドキュメント化します。フラグは複数回指定できます。デフォルトはホストのアーキテクチャです。タプルの一般的な形式は<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>です。</p>
<p>指定可能な値:</p>
<ul>
<li><code>rustc --print target-list</code>にある、サポートされている任意のターゲット。</li>
<li><code>"host-tuple"</code>。内部的にホストのターゲットに置き換えられます。これは、一部のクレートをクロスコンパイルしていて、ホストのマシンをターゲットとして指定したくない場合（たとえば、多くのホストで作業される可能性のある共有プロジェクト内の<code>xtask</code>など）に特に便利です。</li>
<li>カスタムターゲット仕様へのパス。詳細は<a href="../../rustc/targets/custom.html#custom-target-lookup-path">カスタムターゲットの検索パス</a>を参照してください。</li>
</ul>
<p><code>build.target</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
<p>このフラグを指定すると、Cargoはターゲットの成果物が別のディレクトリに配置される異なるモードで実行されることに注意してください。詳細は<a href="../reference/build-cache.html">ビルドキャッシュ</a>のドキュメントを参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc--r"><a class="option-anchor" href="#option-cargo-rustdoc--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-rustdoc---release"><a class="option-anchor" href="#option-cargo-rustdoc---release"><code>--release</code></a></dt>
<dd class="option-desc"><p><code>release</code>プロファイルで最適化された成果物をドキュメント化します。特定のプロファイルを名前で選択するには、<code>--profile</code>オプションも参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---profile"><a class="option-anchor" href="#option-cargo-rustdoc---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>指定されたプロファイルでドキュメント化します。プロファイルの詳細については<a href="../reference/profiles.html">リファレンス</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---timings"><a class="option-anchor" href="#option-cargo-rustdoc---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>各コンパイルにかかる時間の情報を出力し、時間の経過に伴う並行性の情報を追跡します。</p>
<p>ビルドの終了時に、<code>target/cargo-timings</code>ディレクトリに<code>cargo-timing.html</code>ファイルが書き込まれます。以前の実行結果を確認したい場合のために、ファイル名にタイムスタンプを含む追加のレポートも書き込まれます。これらのレポートは人間が読むためだけのものであり、機械可読なタイミングデータは提供しません。</p>
</dd>



</dl>

### 出力オプション {#output-options}

<dl>
<dt class="option-term" id="option-cargo-rustdoc---target-dir"><a class="option-anchor" href="#option-cargo-rustdoc---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのディレクトリ。<code>CARGO_TARGET_DIR</code>環境変数、または<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトはワークスペースのルートにある<code>target</code>です。</p>
</dd>

</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-rustdoc--v"><a class="option-anchor" href="#option-cargo-rustdoc--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-rustdoc---verbose"><a class="option-anchor" href="#option-cargo-rustdoc---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc--q"><a class="option-anchor" href="#option-cargo-rustdoc--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-rustdoc---quiet"><a class="option-anchor" href="#option-cargo-rustdoc---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---color"><a class="option-anchor" href="#option-cargo-rustdoc---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: ターミナルでカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---message-format"><a class="option-anchor" href="#option-cargo-rustdoc---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>診断メッセージの出力形式。複数回指定でき、カンマ区切りの値で構成されます。有効な値:</p>
<ul>
<li><code>human</code>（デフォルト）: 人間が読めるテキスト形式で表示します。<code>short</code>および<code>json</code>と競合します。</li>
<li><code>short</code>: より短い、人間が読めるテキストメッセージを出力します。<code>human</code>および<code>json</code>と競合します。</li>
<li><code>json</code>: JSONメッセージを標準出力に出力します。詳細は<a href="../reference/external-tools.html#json-messages">リファレンス</a>を参照してください。<code>human</code>および<code>short</code>と競合します。</li>
<li><code>json-diagnostic-short</code>: JSONメッセージの<code>rendered</code>フィールドに、rustcによる「short」形式のレンダリングが含まれるようにします。<code>human</code>または<code>short</code>と併用できません。</li>
<li><code>json-diagnostic-rendered-ansi</code>: JSONメッセージの<code>rendered</code>フィールドに、rustcのデフォルトの配色を反映するための埋め込みANSIカラーコードが含まれるようにします。<code>human</code>または<code>short</code>と併用できません。</li>
<li><code>json-render-diagnostics</code>: 出力されるJSONメッセージにrustcの診断を含めず、代わりにrustcから来るJSON診断をCargo自身がレンダリングするよう指示します。Cargo自身のJSON診断およびrustcから来るその他のものは引き続き出力されます。<code>human</code>または<code>short</code>と併用できません。</li>
</ul>
</dd>

</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo-rustdoc---manifest-path"><a class="option-anchor" href="#option-cargo-rustdoc---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパス。デフォルトでは、Cargoは現在のディレクトリまたは任意の親ディレクトリから<code>Cargo.toml</code>ファイルを探します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---ignore-rust-version"><a class="option-anchor" href="#option-cargo-rustdoc---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>パッケージの<code>rust-version</code>指定を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---locked"><a class="option-anchor" href="#option-cargo-rustdoc---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使用されることを保証します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係の解決により、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定論的なビルドが望まれる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---offline"><a class="option-anchor" href="#option-cargo-rustdoc---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Cargoがいかなる理由でもネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要でネットワークが利用できないときはエラーで停止します。このフラグがある場合、Cargoは可能であればネットワークなしで処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決になる可能性があることに注意してください。Cargoは、インデックスのローカルコピーにより新しいバージョンがあると示されている場合でも、ローカルにダウンロード済みのクレートに限定して処理します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---frozen"><a class="option-anchor" href="#option-cargo-rustdoc---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同じです。</p>
</dd>


</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-rustdoc-+toolchain"><a class="option-anchor" href="#option-cargo-rustdoc-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みの詳細については、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc---config"><a class="option-anchor" href="#option-cargo-rustdoc---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値を上書きします。引数は<code>KEY=VALUE</code>形式のTOML構文か、追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。詳細は<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc--C"><a class="option-anchor" href="#option-cargo-rustdoc--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションは、<code>cargo -C path/to/my-project build</code>のように、コマンド名より前に指定する必要があります。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc--h"><a class="option-anchor" href="#option-cargo-rustdoc--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-rustdoc---help"><a class="option-anchor" href="#option-cargo-rustdoc---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustdoc--Z"><a class="option-anchor" href="#option-cargo-rustdoc--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳細は<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

### その他のオプション {#miscellaneous-options}

<dl>
<dt class="option-term" id="option-cargo-rustdoc--j"><a class="option-anchor" href="#option-cargo-rustdoc--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-rustdoc---jobs"><a class="option-anchor" href="#option-cargo-rustdoc---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>実行する並列ジョブの数。<code>build.jobs</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトは論理CPUの数です。負の値の場合、並列ジョブの最大数を、論理CPUの数に指定された値を加えたものに設定します。文字列<code>default</code>が指定された場合、値をデフォルトに戻します。0にすべきではありません。</p>
</dd>

<dt class="option-term" id="option-cargo-rustdoc---keep-going"><a class="option-anchor" href="#option-cargo-rustdoc---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>最初に失敗したクレートでビルドを中断するのではなく、依存関係グラフ内のできるだけ多くのクレートをビルドします。</p>
<p>たとえば、現在のパッケージが依存関係<code>fails</code>と<code>works</code>に依存していて、そのうち一方のビルドが失敗する場合、<code>cargo rustdoc -j1</code>は成功する方をビルドするかもしれないし、しないかもしれません（Cargoが2つのビルドのどちらを先に実行するかによります）。一方、<code>cargo rustdoc -j1 --keep-going</code>は、先に実行した方が失敗しても、確実に両方のビルドを実行します。</p>
</dd>

<dt class="option-term" id="option-cargo-rustdoc---output-format"><a class="option-anchor" href="#option-cargo-rustdoc---output-format"><code>--output-format</code></a></dt>
<dd class="option-desc"><p>出力するドキュメントの形式。有効な値:</p>
<ul>
<li><code>html</code>（デフォルト）: HTML形式でドキュメントを出力します。</li>
<li><code>json</code>: <a href="https://doc.rust-lang.org/nightly/nightly-rustc/rustdoc_json_types">実験的なJSON形式</a>でドキュメントを出力します。</li>
</ul>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です。</p>
</dd>

</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、
[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoは完了できませんでした。

## 例 {#examples}

1. 指定したファイルのカスタムCSSを含めてドキュメントをビルドする:

       cargo rustdoc --lib -- --extend-css extra.css

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-doc(1)](cargo-doc.html), [rustdoc(1)](https://doc.rust-lang.org/rustdoc/index.html)
