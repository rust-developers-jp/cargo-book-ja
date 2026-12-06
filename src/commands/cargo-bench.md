# cargo-bench(1)
## 名前 {#name}

cargo-bench --- パッケージのベンチマークを実行する

## 書式 {#synopsis}

`cargo bench` [_options_] [_benchname_] [`--` _bench-options_]

## 説明 {#description}

ベンチマークをコンパイルして実行します。

ベンチマークのフィルタリング引数*benchname*と、2つのダッシュ（`--`）以降の
すべての引数は、ベンチマークのバイナリに渡され、したがって
*libtest*（rustcに組み込まれたユニットテストおよびマイクロベンチマークのフレームワーク）に渡されます。
Cargoとバイナリの両方に引数を渡す場合、`--`より後の引数は
バイナリに、前の引数はCargoに渡されます。libtestの
引数について詳しくは、`cargo bench -- --help`の出力を確認し、
テストの仕組みに関するrustc bookの章
<https://doc.rust-lang.org/rustc/tests/index.html>を参照してください。

例として、次のコマンドは`foo`という名前のベンチマークのみを実行します（`foobar`のような
似た名前の他のベンチマークはスキップされます）:

    cargo bench -- foo --exact

ベンチマークは`rustc`の`--test`オプションを使用してビルドされます。これにより、
コードとlibtestをリンクした特別な実行ファイルが作成されます。この実行ファイルは、
`#[bench]`属性が付けられたすべての関数を自動的に実行します。
Cargoはテストハーネスに`--bench`フラグを渡し、ハーネスがlibtestであるか
カスタムハーネスであるかにかかわらず、ベンチマークのみを実行するよう指示します。

ターゲットのマニフェスト設定で`harness = false`を設定すると、libtestハーネスを
無効にできます。その場合、ベンチマークを実行するための独自の`main`
関数をコードで提供する必要があります。

> **注意**:
> [`#[bench]`属性](https://doc.rust-lang.org/nightly/unstable-book/library-features/test.html)
> は現在不安定であり、
> [nightlyチャンネル](https://doc.rust-lang.org/book/appendix-07-nightly-rust.html)でのみ利用できます。
> stableチャンネルでベンチマークを実行するのに役立つパッケージが
> [crates.io](https://crates.io/keywords/benchmark)にいくつかあります。たとえば
> [Criterion](https://crates.io/crates/criterion)などです。

デフォルトでは、`cargo bench`は[`bench`プロファイル][`bench` profile]を使用します。このプロファイルは
最適化を有効にし、デバッグ情報を無効にします。ベンチマークをデバッグする必要がある場合は、
`--profile=debug`コマンドラインオプションを使用して
デバッグプロファイルに切り替えることができます。その後、デバッグが有効なベンチマークを
デバッガ内で実行できます。

[`bench` profile]: ../reference/profiles.html#bench

### ベンチマークの作業ディレクトリ {#working-directory-of-benchmarks}

すべてのベンチマークの作業ディレクトリは、そのベンチマークが属するパッケージの
ルートディレクトリに設定されます。
ベンチマークの作業ディレクトリをパッケージのルートディレクトリに設定することで、
`cargo bench`がどこから実行されたかにかかわらず、ベンチマークは
相対パスを使用してパッケージのファイルに確実にアクセスできます。

## オプション {#options}

### ベンチマークオプション {#benchmark-options}

<dl>

<dt class="option-term" id="option-cargo-bench---no-run"><a class="option-anchor" href="#option-cargo-bench---no-run"><code>--no-run</code></a></dt>
<dd class="option-desc"><p>コンパイルしますが、ベンチマークは実行しません。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---no-fail-fast"><a class="option-anchor" href="#option-cargo-bench---no-fail-fast"><code>--no-fail-fast</code></a></dt>
<dd class="option-desc"><p>失敗にかかわらず、すべてのベンチマークを実行します。このフラグがない場合、Cargoは
最初の実行ファイルが失敗した後に終了します。Rustのテストハーネスは、実行ファイル内の
すべてのベンチマークを最後まで実行します。このフラグは実行ファイル
全体に対してのみ適用されます。</p>
</dd>


</dl>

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

<dt class="option-term" id="option-cargo-bench--p"><a class="option-anchor" href="#option-cargo-bench--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-bench---package"><a class="option-anchor" href="#option-cargo-bench---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージのみをベンチマークします。SPEC形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を
参照してください。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの
一般的なUnixのglobパターンをサポートしています。ただし、Cargoが処理する前にシェルが誤って
globパターンを展開しないように、各パターンをシングルクォートまたは
ダブルクォートで囲む必要があります。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---workspace"><a class="option-anchor" href="#option-cargo-bench---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>ワークスペースのすべてのメンバーをベンチマークします。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---all"><a class="option-anchor" href="#option-cargo-bench---all"><code>--all</code></a></dt>
<dd class="option-desc"><p><code>--workspace</code>の非推奨のエイリアスです。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---exclude"><a class="option-anchor" href="#option-cargo-bench---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージを除外します。<code>--workspace</code>フラグと組み合わせて
使用する必要があります。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの
一般的なUnixのglobパターンをサポートしています。ただし、Cargoが処理する前にシェルが誤って
globパターンを展開しないように、各パターンをシングルクォートまたは
ダブルクォートで囲む必要があります。</p>
</dd>


</dl>

### ターゲットの選択 {#target-selection}

ターゲット選択オプションが指定されていない場合、`cargo bench`は選択されたパッケージの
次のターゲットをビルドします:

- lib --- バイナリおよびベンチマークとリンクするために使用されます
- bins（ベンチマークターゲットがビルドされ、必要なフィーチャーが
  利用可能な場合のみ）
- ベンチマークとしてのlib
- ベンチマークとしてのbins
- ベンチマークターゲット

デフォルトの動作は、マニフェストの設定でターゲットに`bench`フラグを設定することで
変更できます。サンプルに`bench = true`を設定すると、そのサンプルが
ベンチマークとしてビルド・実行され、サンプルの`main`関数は
libtestハーネスに置き換えられます。

ターゲットに`bench = false`を設定すると、デフォルトではベンチマークされなくなります。
名前でターゲットを指定するターゲット選択オプション（`--example foo`など）は
`bench`フラグを無視し、常に指定したターゲットを
ベンチマークします。

ターゲットごとの設定について詳しくは、
[ターゲットの設定](../reference/cargo-targets.html#configuring-a-target)を参照してください。

統合テストまたはベンチマークがベンチマーク対象として選択されている場合、バイナリターゲットは
自動的にビルドされます。これにより、統合テストでバイナリを実行して、
その動作を確認・テストできます。
統合テストのビルド時と実行時には`CARGO_BIN_EXE_<name>`
[環境変数](../reference/environment-variables.html#environment-variables-cargo-sets-for-crates)
が設定されるため、統合テストは
[`env`マクロ](https://doc.rust-lang.org/std/macro.env.html)または
[`var`関数](https://doc.rust-lang.org/std/env/fn.var.html)を使用して
実行ファイルの場所を特定できます。

ターゲット選択フラグを指定すると、指定したターゲットのみが
ベンチマークされます。

`--bin`、`--example`、`--test`、`--bench`フラグも
`*`、`?`、`[]`などの一般的なUnixのglobパターンをサポートしていることに注意してください。ただし、
Cargoが処理する前にシェルが誤ってglobパターンを展開しないように、
各globパターンをシングルクォートまたはダブルクォートで囲む必要があります。

<dl>

<dt class="option-term" id="option-cargo-bench---lib"><a class="option-anchor" href="#option-cargo-bench---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>パッケージのライブラリをベンチマークします。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---bin"><a class="option-anchor" href="#option-cargo-bench---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したバイナリをベンチマークします。このフラグは複数回指定でき、
一般的なUnixのglobパターンをサポートしています。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---bins"><a class="option-anchor" href="#option-cargo-bench---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>すべてのバイナリターゲットをベンチマークします。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---example"><a class="option-anchor" href="#option-cargo-bench---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したサンプルをベンチマークします。このフラグは複数回指定でき、
一般的なUnixのglobパターンをサポートしています。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---examples"><a class="option-anchor" href="#option-cargo-bench---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>すべてのサンプルターゲットをベンチマークします。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---test"><a class="option-anchor" href="#option-cargo-bench---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定した統合テストをベンチマークします。このフラグは複数回指定でき、
一般的なUnixのglobパターンをサポートしています。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---tests"><a class="option-anchor" href="#option-cargo-bench---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p>マニフェストで<code>test = true</code>フラグが設定されているすべてのターゲットを
ベンチマークします。デフォルトでは、これにはユニットテストとしてビルドされるライブラリとバイナリ、
および統合テストが含まれます。これにより必要な依存関係もビルドされるため、
libターゲットが2回ビルドされる可能性があることに注意してください（ユニットテストとして1回、
バイナリや統合テストなどの依存関係として1回）。
ターゲットは、マニフェストのターゲット設定で<code>test</code>フラグを設定することで
有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---bench"><a class="option-anchor" href="#option-cargo-bench---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したベンチマークをベンチマークします。このフラグは複数回指定でき、
一般的なUnixのglobパターンをサポートしています。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---benches"><a class="option-anchor" href="#option-cargo-bench---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p>マニフェストで<code>bench = true</code>フラグが設定されているすべてのターゲットを
ベンチマークします。デフォルトでは、これにはベンチマークとしてビルドされるライブラリとバイナリ、
およびbenchターゲットが含まれます。これにより必要な依存関係もビルドされるため、
libターゲットが2回ビルドされる可能性があることに注意してください（ベンチマークとして1回、
バイナリやベンチマークなどの依存関係として1回）。
ターゲットは、マニフェストのターゲット設定で<code>bench</code>フラグを設定することで
有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---all-targets"><a class="option-anchor" href="#option-cargo-bench---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>すべてのターゲットをベンチマークします。これは<code>--lib --bins --tests --benches --examples</code>を指定するのと同等です。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。
フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで
`default`フィーチャーが有効になります。

詳しくは[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)
を参照してください。

<dl>

<dt class="option-term" id="option-cargo-bench--F"><a class="option-anchor" href="#option-cargo-bench--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-bench---features"><a class="option-anchor" href="#option-cargo-bench---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーのスペースまたはカンマ区切りのリストです。ワークスペース
メンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。
このフラグは複数回指定でき、指定したすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---all-features"><a class="option-anchor" href="#option-cargo-bench---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージで利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---no-default-features"><a class="option-anchor" href="#option-cargo-bench---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### コンパイルオプション {#compilation-options}

<dl>

<dt class="option-term" id="option-cargo-bench---target"><a class="option-anchor" href="#option-cargo-bench---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定したターゲットアーキテクチャ向けにベンチマークします。フラグは複数回指定できます。デフォルトはホストアーキテクチャです。タプルの一般的な形式は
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


<dt class="option-term" id="option-cargo-bench---profile"><a class="option-anchor" href="#option-cargo-bench---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>指定したプロファイルでベンチマークします。
プロファイルについて詳しくは<a href="../reference/profiles.html">リファレンス</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---timings"><a class="option-anchor" href="#option-cargo-bench---timings"><code>--timings</code></a></dt>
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
<dt class="option-term" id="option-cargo-bench---target-dir"><a class="option-anchor" href="#option-cargo-bench---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのためのディレクトリです。
<code>CARGO_TARGET_DIR</code>環境変数、または
<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>でも指定できます。
デフォルトはワークスペースのルートにある<code>target</code>です。</p>
</dd>

</dl>

### 表示オプション {#display-options}

デフォルトでは、Rustのテストハーネスは結果を読みやすく保つため、ベンチマーク実行時の
出力を非表示にします。ベンチマークの出力は、ベンチマークのバイナリに`--no-capture`を
渡すことで（デバッグなどのために）表示できます:

    cargo bench -- --no-capture

<dl>

<dt class="option-term" id="option-cargo-bench--v"><a class="option-anchor" href="#option-cargo-bench--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-bench---verbose"><a class="option-anchor" href="#option-cargo-bench---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると「非常に詳細な」出力になり、
依存関係の警告やビルドスクリプトの出力などの追加の出力が含まれます。
<code>term.verbose</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-bench--q"><a class="option-anchor" href="#option-cargo-bench--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-bench---quiet"><a class="option-anchor" href="#option-cargo-bench---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。
<code>term.quiet</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---color"><a class="option-anchor" href="#option-cargo-bench---color"><code>--color</code> <em>when</em></a></dt>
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


<dt class="option-term" id="option-cargo-bench---message-format"><a class="option-anchor" href="#option-cargo-bench---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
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
<dt class="option-term" id="option-cargo-bench---manifest-path"><a class="option-anchor" href="#option-cargo-bench---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパスです。デフォルトでは、Cargoはカレントディレクトリ
またはその親ディレクトリから<code>Cargo.toml</code>ファイルを検索します。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---ignore-rust-version"><a class="option-anchor" href="#option-cargo-bench---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>パッケージの<code>rust-version</code>指定を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---locked"><a class="option-anchor" href="#option-cargo-bench---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-bench---offline"><a class="option-anchor" href="#option-cargo-bench---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-bench---frozen"><a class="option-anchor" href="#option-cargo-bench---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>


</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-bench-+toolchain"><a class="option-anchor" href="#option-cargo-bench-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされており、<code>cargo</code>の最初の引数が
<code>+</code>で始まる場合、rustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として
解釈されます。
ツールチェーンのオーバーライドの仕組みについて詳しくは、
<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を
参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-bench---config"><a class="option-anchor" href="#option-cargo-bench---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文、
または追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。
詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-bench--C"><a class="option-anchor" href="#option-cargo-bench--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、
Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、
<code>.cargo/config.toml</code>を検出するために検索されるディレクトリなどに影響します。このオプションは
コマンド名の前に指定する必要があります。例: <code>cargo -C path/to/my-project build</code>。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightly
チャンネル</a>でのみ利用でき、
有効にするには<code>-Z unstable-options</code>フラグが必要です
（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-bench--h"><a class="option-anchor" href="#option-cargo-bench--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-bench---help"><a class="option-anchor" href="#option-cargo-bench---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-bench--Z"><a class="option-anchor" href="#option-cargo-bench--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly限定の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

### その他のオプション {#miscellaneous-options}

`--jobs`引数はベンチマーク実行ファイルのビルドに影響しますが、
ベンチマークの実行時に使用されるスレッド数には影響しません。
Rustのテストハーネスは、ベンチマークを単一のスレッドで順番に実行します。

<dl>
<dt class="option-term" id="option-cargo-bench--j"><a class="option-anchor" href="#option-cargo-bench--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-bench---jobs"><a class="option-anchor" href="#option-cargo-bench---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>並列に実行するジョブの数です。
<code>build.jobs</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトは
論理CPUの数です。負の値を指定した場合、並列ジョブの最大数は
論理CPUの数に指定した値を加えたものになります。
文字列<code>default</code>を指定すると、値がデフォルトに戻ります。
0にしないでください。</p>
</dd>

</dl>

`cargo bench`はコンパイルを伴いますが、`--keep-going`フラグは
提供していません。最初の失敗で停止せずにできるだけ多くのベンチマークを実行するには、
`--no-fail-fast`を使用してください。できるだけ多くのベンチマークを「コンパイル」するには、
`--benches`を使用してベンチマークのバイナリを個別にビルドします。例:

    cargo build --benches --release --keep-going
    cargo bench --no-fail-fast

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、
[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoが完了できませんでした。

## 例 {#examples}

1. 現在のパッケージのすべてのベンチマークをビルドして実行する:

       cargo bench

2. 特定のベンチマークターゲット内の特定のベンチマークのみを実行する:

       cargo bench --bench bench_name -- modname::some_benchmark

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-test(1)](cargo-test.html)
