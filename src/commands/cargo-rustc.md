# cargo-rustc(1)
## 名前 {#name}

cargo-rustc --- 現在のパッケージをコンパイルし、コンパイラに追加のオプションを渡す

## 書式 {#synopsis}

`cargo rustc` [_options_] [`--` _args_]

## 説明 {#description}

現在のパッケージ（または`-p`が指定されている場合はそのパッケージ）の指定された
ターゲットが、そのすべての依存関係とともにコンパイルされます。指定された
*args*は、依存関係のコンパイラ呼び出しには渡されず、最後のコンパイラ呼び出しにのみ
すべて渡されます。コンパイラは引き続き`-L`、`--extern`、`--crate-type`などの
引数を無条件に受け取り、指定された*args*は単にコンパイラ呼び出しに追加される
だけであることに注意してください。

rustcのフラグに関するドキュメントについては、<https://doc.rust-lang.org/rustc/index.html>を
参照してください。

追加の引数が指定されている場合、このコマンドでは、コンパイルされるターゲットが
1つだけである必要があります。現在のパッケージで複数のターゲットが利用可能な
場合は、`--lib`、`--bin`などのフィルタを使用して、コンパイルするターゲットを
選択する必要があります。

Cargoが起動するすべてのコンパイラプロセスにフラグを渡すには、`RUSTFLAGS`
[環境変数](../reference/environment-variables.html)または
`build.rustflags`[設定値](../reference/config.html)を使用してください。

## オプション {#options}

### パッケージの選択 {#package-selection}

デフォルトでは、現在の作業ディレクトリにあるパッケージが選択されます。`-p`
フラグを使用すると、ワークスペース内の別のパッケージを選択できます。

<dl>

<dt class="option-term" id="option-cargo-rustc--p"><a class="option-anchor" href="#option-cargo-rustc--p"><code>-p</code> <em>spec</em></a></dt>
<dt class="option-term" id="option-cargo-rustc---package"><a class="option-anchor" href="#option-cargo-rustc---package"><code>--package</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>ビルドするパッケージ。SPECの形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。</p>
</dd>


</dl>

### ターゲットの選択 {#target-selection}

ターゲット選択オプションが指定されていない場合、`cargo rustc`は、選択された
パッケージのすべてのバイナリターゲットとライブラリターゲットをビルドします。

結合テストまたはベンチマークがビルド対象として選択されている場合、バイナリ
ターゲットは自動的にビルドされます。これにより、結合テストでバイナリを実行して、
その動作をテストできます。
結合テストのビルド時と実行時には`CARGO_BIN_EXE_<name>`
[環境変数](../reference/environment-variables.html#environment-variables-cargo-sets-for-crates)
が設定されるため、結合テストは
[`env`マクロ](https://doc.rust-lang.org/std/macro.env.html)または
[`var`関数](https://doc.rust-lang.org/std/env/fn.var.html)を使用して
実行ファイルの場所を特定できます。

ターゲット選択フラグを渡すと、指定されたターゲットのみが
ビルドされます。

`--bin`、`--example`、`--test`、`--bench`フラグも、`*`、`?`、`[]`などの
一般的なUnixのglobパターンをサポートすることに注意してください。ただし、
Cargoが処理する前にシェルが誤ってglobパターンを展開しないように、各globパターンを
シングルクォートまたはダブルクォートで囲む必要があります。

<dl>

<dt class="option-term" id="option-cargo-rustc---lib"><a class="option-anchor" href="#option-cargo-rustc---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>パッケージのライブラリをビルドします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---bin"><a class="option-anchor" href="#option-cargo-rustc---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定されたバイナリをビルドします。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---bins"><a class="option-anchor" href="#option-cargo-rustc---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>すべてのバイナリターゲットをビルドします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---example"><a class="option-anchor" href="#option-cargo-rustc---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定されたexampleをビルドします。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---examples"><a class="option-anchor" href="#option-cargo-rustc---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>すべてのexampleターゲットをビルドします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---test"><a class="option-anchor" href="#option-cargo-rustc---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定された結合テストをビルドします。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---tests"><a class="option-anchor" href="#option-cargo-rustc---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p>マニフェストで<code>test = true</code>フラグが設定されているすべてのターゲットをビルドします。デフォルトでは、これにはユニットテストとしてビルドされるライブラリとバイナリ、および結合テストが含まれます。これは必要な依存関係もビルドするため、libターゲットが2回ビルドされる場合があることに注意してください（ユニットテストとして1回、バイナリや結合テストなどの依存関係として1回）。ターゲットは、マニフェストのターゲット設定で<code>test</code>フラグを設定することで、有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---bench"><a class="option-anchor" href="#option-cargo-rustc---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定されたベンチマークをビルドします。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---benches"><a class="option-anchor" href="#option-cargo-rustc---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p>マニフェストで<code>bench = true</code>フラグが設定されているすべてのターゲットをビルドします。デフォルトでは、これにはベンチマークとしてビルドされるライブラリとバイナリ、およびベンチマークターゲットが含まれます。これは必要な依存関係もビルドするため、libターゲットが2回ビルドされる場合があることに注意してください（ベンチマークとして1回、バイナリやベンチマークなどの依存関係として1回）。ターゲットは、マニフェストのターゲット設定で<code>bench</code>フラグを設定することで、有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---all-targets"><a class="option-anchor" href="#option-cargo-rustc---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>すべてのターゲットをビルドします。これは<code>--lib --bins --tests --benches --examples</code>を指定するのと同等です。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。
フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで
`default`フィーチャーが有効になります。

詳細については、[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)
を参照してください。

<dl>

<dt class="option-term" id="option-cargo-rustc--F"><a class="option-anchor" href="#option-cargo-rustc--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-rustc---features"><a class="option-anchor" href="#option-cargo-rustc---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーの、スペースまたはカンマ区切りのリスト。ワークスペースメンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。このフラグは複数回指定でき、指定されたすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---all-features"><a class="option-anchor" href="#option-cargo-rustc---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージの、利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---no-default-features"><a class="option-anchor" href="#option-cargo-rustc---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### コンパイルオプション {#compilation-options}

<dl>

<dt class="option-term" id="option-cargo-rustc---target"><a class="option-anchor" href="#option-cargo-rustc---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定されたターゲットアーキテクチャ向けにビルドします。フラグは複数回指定できます。デフォルトはホストのアーキテクチャです。タプルの一般的な形式は<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>です。</p>
<p>指定可能な値:</p>
<ul>
<li><code>rustc --print target-list</code>にある、サポートされている任意のターゲット。</li>
<li><code>"host-tuple"</code>。内部的にホストのターゲットに置き換えられます。これは、一部のクレートをクロスコンパイルしていて、ホストのマシンをターゲットとして指定したくない場合（たとえば、多くのホストで作業される可能性のある共有プロジェクト内の<code>xtask</code>など）に特に便利です。</li>
<li>カスタムターゲット仕様へのパス。詳細は<a href="../../rustc/targets/custom.html#custom-target-lookup-path">カスタムターゲットの検索パス</a>を参照してください。</li>
</ul>
<p><code>build.target</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
<p>このフラグを指定すると、Cargoはターゲットの成果物が別のディレクトリに配置される異なるモードで実行されることに注意してください。詳細は<a href="../reference/build-cache.html">ビルドキャッシュ</a>のドキュメントを参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--r"><a class="option-anchor" href="#option-cargo-rustc--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-rustc---release"><a class="option-anchor" href="#option-cargo-rustc---release"><code>--release</code></a></dt>
<dd class="option-desc"><p><code>release</code>プロファイルで最適化された成果物をビルドします。特定のプロファイルを名前で選択するには、<code>--profile</code>オプションも参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---profile"><a class="option-anchor" href="#option-cargo-rustc---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>指定されたプロファイルでビルドします。</p>
<p><code>rustc</code>サブコマンドは、次の名前付きプロファイルを特別な動作で扱います:</p>
<ul>
<li><code>check</code> — <code>dev</code>プロファイルを使用して、<a href="cargo-check.html">cargo-check(1)</a>コマンドと同じ方法でビルドします。</li>
<li><code>test</code> — <a href="cargo-test.html">cargo-test(1)</a>コマンドと同じ方法でビルドし、テストを有効にして<code>test</code> cfgオプションを有効にするテストモードでのビルドを有効にします。詳細は<a href="https://doc.rust-lang.org/rustc/tests/index.html">rustcのテスト</a>を参照してください。</li>
<li><code>bench</code> — <a href="cargo-bench.html">cargo-bench(1)</a>コマンドと同じ方法でビルドします。<code>test</code>プロファイルと同様です。</li>
</ul>
<p>プロファイルの詳細については<a href="../reference/profiles.html">リファレンス</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---timings"><a class="option-anchor" href="#option-cargo-rustc---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>各コンパイルにかかる時間の情報を出力し、時間の経過に伴う並行性の情報を追跡します。</p>
<p>ビルドの終了時に、<code>target/cargo-timings</code>ディレクトリに<code>cargo-timing.html</code>ファイルが書き込まれます。以前の実行結果を確認したい場合のために、ファイル名にタイムスタンプを含む追加のレポートも書き込まれます。これらのレポートは人間が読むためだけのものであり、機械可読なタイミングデータは提供しません。</p>
</dd>



<dt class="option-term" id="option-cargo-rustc---crate-type"><a class="option-anchor" href="#option-cargo-rustc---crate-type"><code>--crate-type</code> <em>crate-type</em></a></dt>
<dd class="option-desc"><p>指定されたクレートタイプでビルドします。このフラグは1つ以上のクレートタイプのカンマ区切りリストを受け付けます。許可される値は、Cargoターゲットを設定するためのマニフェストの<code>crate-type</code>フィールドと同じです。指定可能な値については<a href="../reference/cargo-targets.html#the-crate-type-field"><code>crate-type</code>フィールド</a>を参照してください。</p>
<p>マニフェストにリストが含まれていて、<code>--crate-type</code>が指定された場合、コマンドライン引数の値がマニフェストの内容を上書きします。</p>
<p>このフラグは、<code>lib</code>または<code>example</code>のライブラリターゲットをビルドする場合にのみ機能します。</p>
</dd>


</dl>

### 出力オプション {#output-options}

<dl>
<dt class="option-term" id="option-cargo-rustc---target-dir"><a class="option-anchor" href="#option-cargo-rustc---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのディレクトリ。<code>CARGO_TARGET_DIR</code>環境変数、または<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトはワークスペースのルートにある<code>target</code>です。</p>
</dd>

</dl>

### 表示オプション {#display-options}

<dl>

<dt class="option-term" id="option-cargo-rustc--v"><a class="option-anchor" href="#option-cargo-rustc--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-rustc---verbose"><a class="option-anchor" href="#option-cargo-rustc---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--q"><a class="option-anchor" href="#option-cargo-rustc--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-rustc---quiet"><a class="option-anchor" href="#option-cargo-rustc---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---color"><a class="option-anchor" href="#option-cargo-rustc---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: ターミナルでカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---message-format"><a class="option-anchor" href="#option-cargo-rustc---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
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

<dt class="option-term" id="option-cargo-rustc---manifest-path"><a class="option-anchor" href="#option-cargo-rustc---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパス。デフォルトでは、Cargoは現在のディレクトリまたは任意の親ディレクトリから<code>Cargo.toml</code>ファイルを探します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---ignore-rust-version"><a class="option-anchor" href="#option-cargo-rustc---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>パッケージの<code>rust-version</code>指定を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---locked"><a class="option-anchor" href="#option-cargo-rustc---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使用されることを保証します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係の解決により、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定論的なビルドが望まれる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---offline"><a class="option-anchor" href="#option-cargo-rustc---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Cargoがいかなる理由でもネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要でネットワークが利用できないときはエラーで停止します。このフラグがある場合、Cargoは可能であればネットワークなしで処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決になる可能性があることに注意してください。Cargoは、インデックスのローカルコピーにより新しいバージョンがあると示されている場合でも、ローカルにダウンロード済みのクレートに限定して処理します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---frozen"><a class="option-anchor" href="#option-cargo-rustc---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同じです。</p>
</dd>



</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-rustc-+toolchain"><a class="option-anchor" href="#option-cargo-rustc-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みの詳細については、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---config"><a class="option-anchor" href="#option-cargo-rustc---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値を上書きします。引数は<code>KEY=VALUE</code>形式のTOML構文か、追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。詳細は<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--C"><a class="option-anchor" href="#option-cargo-rustc--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションは、<code>cargo -C path/to/my-project build</code>のように、コマンド名より前に指定する必要があります。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--h"><a class="option-anchor" href="#option-cargo-rustc--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-rustc---help"><a class="option-anchor" href="#option-cargo-rustc---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--Z"><a class="option-anchor" href="#option-cargo-rustc--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳細は<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

### その他のオプション {#miscellaneous-options}

<dl>
<dt class="option-term" id="option-cargo-rustc--j"><a class="option-anchor" href="#option-cargo-rustc--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-rustc---jobs"><a class="option-anchor" href="#option-cargo-rustc---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>実行する並列ジョブの数。<code>build.jobs</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトは論理CPUの数です。負の値の場合、並列ジョブの最大数を、論理CPUの数に指定された値を加えたものに設定します。文字列<code>default</code>が指定された場合、値をデフォルトに戻します。0にすべきではありません。</p>
</dd>

<dt class="option-term" id="option-cargo-rustc---keep-going"><a class="option-anchor" href="#option-cargo-rustc---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>最初に失敗したクレートでビルドを中断するのではなく、依存関係グラフ内のできるだけ多くのクレートをビルドします。</p>
<p>たとえば、現在のパッケージが依存関係<code>fails</code>と<code>works</code>に依存していて、そのうち一方のビルドが失敗する場合、<code>cargo rustc -j1</code>は成功する方をビルドするかもしれないし、しないかもしれません（Cargoが2つのビルドのどちらを先に実行するかによります）。一方、<code>cargo rustc -j1 --keep-going</code>は、先に実行した方が失敗しても、確実に両方のビルドを実行します。</p>
</dd>

<dt class="option-term" id="option-cargo-rustc---future-incompat-report"><a class="option-anchor" href="#option-cargo-rustc---future-incompat-report"><code>--future-incompat-report</code></a></dt>
<dd class="option-desc"><p>このコマンドの実行中に生成された将来の非互換性に関する警告について、将来の非互換性レポートを表示します</p>
<p><a href="cargo-report.html">cargo-report(1)</a>を参照してください</p>
</dd>

</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、
[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoは完了できませんでした。

## 例 {#examples}

1. パッケージ（依存関係を除く）がunsafeコードを使用しているかを確認する:

       cargo rustc --lib -- -D unsafe-code

2. nightlyコンパイラで実験的なフラグを試す。たとえば、次のフラグは
   すべての型のサイズを表示します:

       cargo rustc --lib -- -Z print-type-sizes

3. Cargo.tomlの`crate-type`フィールドをコマンドラインオプションで上書きする:

       cargo rustc --lib --crate-type lib,cdylib

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-build(1)](cargo-build.html), [rustc(1)](https://doc.rust-lang.org/rustc/index.html)
