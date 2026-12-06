# cargo-test(1)
## 名前 {#name}

cargo-test --- パッケージのユニットテストと統合テストを実行する

## 書式 {#synopsis}

`cargo test` [_options_] [_testname_] [`--` _test-options_]

## 説明 {#description}

ユニットテスト、統合テスト、ドキュメンテーションテストをコンパイルして実行します。

テストを絞り込む引数`TESTNAME`と、2つのダッシュ（`--`）以降のすべての引数は、テストバイナリに渡され、したがって*libtest*（rustcに組み込まれたユニットテストおよびマイクロベンチマークのフレームワーク）に渡されます。Cargoとバイナリの両方に引数を渡す場合、`--`より後の引数はバイナリに、それより前の引数はCargoに渡されます。libtestの引数の詳細については、`cargo test -- --help`の出力を確認し、rustcブックのテストの仕組みに関する章<https://doc.rust-lang.org/rustc/tests/index.html>を参照してください。

例えば、次のコマンドは名前に`foo`を含むテストに絞り込み、3つのスレッドで並列に実行します。

    cargo test foo -- --test-threads 3

テストは`rustc`の`--test`オプションを付けてビルドされ、コードをlibtestとリンクした特別な実行ファイルが作成されます。この実行ファイルは、`#[test]`属性が付けられたすべての関数を複数のスレッドで自動的に実行します。`#[bench]`が付けられた関数も、動作することを確認するために1回だけ実行されます。

パッケージに複数のテストターゲットが含まれている場合、各ターゲットは前述のとおり特別な実行ファイルにコンパイルされ、順番に実行されます。

ターゲットのマニフェスト設定で`harness = false`を設定すると、libtestハーネスを無効にできます。その場合、テストの実行を処理する独自の`main`関数をコード側で用意する必要があります。

デフォルトでは、`cargo test`は[`test`プロファイル][`test` profile]を使用します。このプロファイルは、素早くフィードバックを得るために、いくつかの最適化を有効にし、デバッグ情報を無効にします。テストをデバッグする必要がある場合は、`--profile=debug`コマンドラインオプションを使用してdebugプロファイルに切り替えることができます。その後、デバッグが有効になったテストをデバッガ内で実行できます。

[`test` profile]: ../reference/profiles.html#test

### ドキュメンテーションテスト {#documentation-tests}

ドキュメンテーションテストもデフォルトで実行され、これは`rustdoc`によって処理されます。rustdocは、ライブラリターゲットのドキュメンテーションコメントからコードサンプルを抽出し、それらを実行します。

通常のテストターゲットとは異なり、各コードブロックは`rustc`によってその場でdoctest実行ファイルにコンパイルされます。これらの実行ファイルは別々のプロセスで並列に実行されます。コードブロックのコンパイルは、実際にはlibtestによって制御されるテスト関数の一部であるため、`--jobs`などの一部のオプションが効果を持たない場合があります。このdoctestの実行モデルは保証されたものではなく、将来変更される可能性があることに注意してください。これに依存しないよう気をつけてください。

ドキュメンテーションテストの書き方について詳しくは、[rustdocブック](https://doc.rust-lang.org/rustdoc/)を参照してください。

### テストの作業ディレクトリ {#working-directory-of-tests}

各ユニットテストおよび統合テストを実行する際の作業ディレクトリは、そのテストが属するパッケージのルートディレクトリに設定されます。テストの作業ディレクトリをパッケージのルートディレクトリに設定することで、`cargo test`がどこから実行されたかにかかわらず、テストは相対パスを使ってパッケージのファイルに確実にアクセスできます。

ドキュメンテーションテストの場合、`rustdoc`を呼び出す際の作業ディレクトリはワークスペースのルートディレクトリに設定され、これは`rustdoc`が各ドキュメンテーションテストのコンパイルディレクトリとして使用するディレクトリでもあります。各ドキュメンテーションテストを実行する際の作業ディレクトリは、そのテストが属するパッケージのルートディレクトリに設定され、`rustdoc`の`--test-run-directory`オプションによって制御されます。

## オプション {#options}

### テストオプション {#test-options}

<dl>

<dt class="option-term" id="option-cargo-test---no-run"><a class="option-anchor" href="#option-cargo-test---no-run"><code>--no-run</code></a></dt>
<dd class="option-desc"><p>コンパイルしますが、テストは実行しません。</p>
</dd>


<dt class="option-term" id="option-cargo-test---no-fail-fast"><a class="option-anchor" href="#option-cargo-test---no-fail-fast"><code>--no-fail-fast</code></a></dt>
<dd class="option-desc"><p>失敗にかかわらずすべてのテストを実行します。このフラグがない場合、Cargoは最初の実行ファイルが失敗した後に終了します。Rustのテストハーネスは実行ファイル内のすべてのテストを最後まで実行するため、このフラグは実行ファイル全体に対してのみ適用されます。</p>
</dd>


</dl>

### パッケージの選択 {#package-selection}

デフォルトでは、パッケージ選択オプションが指定されていない場合、選択されるパッケージは選択されたマニフェストファイル（`--manifest-path`が指定されていない場合は現在の作業ディレクトリに基づく）によって決まります。マニフェストがワークスペースのルートである場合はワークスペースのデフォルトメンバーが選択され、そうでない場合はマニフェストで定義されたパッケージのみが選択されます。

ワークスペースのデフォルトメンバーは、ルートマニフェストの`workspace.default-members`キーで明示的に設定できます。これが設定されていない場合、仮想ワークスペースではすべてのワークスペースメンバーが含まれ（`--workspace`を渡すのと同等）、仮想でないワークスペースではルートクレート自体のみが含まれます。

<dl>

<dt class="option-term" id="option-cargo-test--p"><a class="option-anchor" href="#option-cargo-test--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-test---package"><a class="option-anchor" href="#option-cargo-test---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージのみをテストします。SPECの形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの一般的なUnixのglobパターンをサポートします。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開してしまうのを避けるため、各パターンをシングルクォートまたはダブルクォートで囲む必要があります。</p>
</dd>


<dt class="option-term" id="option-cargo-test---workspace"><a class="option-anchor" href="#option-cargo-test---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>ワークスペース内のすべてのメンバーをテストします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---all"><a class="option-anchor" href="#option-cargo-test---all"><code>--all</code></a></dt>
<dd class="option-desc"><p><code>--workspace</code>の非推奨のエイリアスです。</p>
</dd>


<dt class="option-term" id="option-cargo-test---exclude"><a class="option-anchor" href="#option-cargo-test---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージを除外します。<code>--workspace</code>フラグと組み合わせて使用する必要があります。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの一般的なUnixのglobパターンをサポートします。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開してしまうのを避けるため、各パターンをシングルクォートまたはダブルクォートで囲む必要があります。</p>
</dd>


</dl>

### ターゲットの選択 {#target-selection}

ターゲット選択オプションが指定されていない場合、`cargo test`は選択されたパッケージの以下のターゲットをビルドします。

- lib --- バイナリ、example、統合テスト、ドキュメンテーションテストとのリンクに使用
- bins（統合テストがビルドされ、必要なフィーチャーが利用可能な場合のみ）
- examples --- コンパイルできることを確認するため
- ユニットテストとしてのlib
- ユニットテストとしてのbins
- 統合テスト
- libターゲットのドキュメンテーションテスト

デフォルトの動作は、マニフェスト設定でターゲットの`test`フラグを設定することで変更できます。exampleに`test = true`を設定すると、exampleの`main`関数をlibtestハーネスに置き換えて、exampleをテストとしてビルドおよび実行します。`main`関数を置き換えたくない場合は、`harness = false`も指定してください。その場合、exampleはそのままビルドおよび実行されます。

ターゲットに`test = false`を設定すると、デフォルトではテストされなくなります。名前でターゲットを指定するターゲット選択オプション（`--example foo`など）は`test`フラグを無視し、常に指定されたターゲットをテストします。

ライブラリのドキュメンテーションテストは、マニフェストでライブラリに`doctest = false`を設定することで無効にできます。

ターゲットごとの設定について詳しくは、[ターゲットの設定](../reference/cargo-targets.html#configuring-a-target)を参照してください。

テスト対象として統合テストまたはベンチマークが選択されている場合、バイナリターゲットは自動的にビルドされます。これにより、統合テストはバイナリを実行してその動作を試し、テストできます。統合テストのビルド時および実行時には`CARGO_BIN_EXE_<name>`[環境変数](../reference/environment-variables.html#environment-variables-cargo-sets-for-crates)が設定されるため、[`env`マクロ](https://doc.rust-lang.org/std/macro.env.html)や[`var`関数](https://doc.rust-lang.org/std/env/fn.var.html)を使用して実行ファイルの場所を特定できます。

ターゲット選択フラグを渡すと、指定されたターゲットのみがテストされます。

`--bin`、`--example`、`--test`、`--bench`フラグも`*`、`?`、`[]`などの一般的なUnixのglobパターンをサポートすることに注意してください。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開してしまうのを避けるため、各globパターンをシングルクォートまたはダブルクォートで囲む必要があります。

<dl>

<dt class="option-term" id="option-cargo-test---lib"><a class="option-anchor" href="#option-cargo-test---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>パッケージのライブラリをテストします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---bin"><a class="option-anchor" href="#option-cargo-test---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したバイナリをテストします。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---bins"><a class="option-anchor" href="#option-cargo-test---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>すべてのバイナリターゲットをテストします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---example"><a class="option-anchor" href="#option-cargo-test---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したexampleをテストします。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---examples"><a class="option-anchor" href="#option-cargo-test---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>すべてのexampleターゲットをテストします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---test"><a class="option-anchor" href="#option-cargo-test---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定した統合テストをテストします。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---tests"><a class="option-anchor" href="#option-cargo-test---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p><code>test = true</code>マニフェストフラグが設定されているすべてのターゲットをテストします。デフォルトでは、ユニットテストとしてビルドされたライブラリとバイナリ、および統合テストが含まれます。これにより必要な依存関係もすべてビルドされるため、libターゲットが2回（1回はユニットテストとして、もう1回はバイナリや統合テストなどの依存関係として）ビルドされる場合があることに注意してください。ターゲットは、そのターゲットのマニフェスト設定で<code>test</code>フラグを設定することで有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-test---bench"><a class="option-anchor" href="#option-cargo-test---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したベンチマークをテストします。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---benches"><a class="option-anchor" href="#option-cargo-test---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p><code>bench = true</code>マニフェストフラグが設定されているすべてのターゲットをテストします。デフォルトでは、ベンチマークとしてビルドされたライブラリとバイナリ、およびbenchターゲットが含まれます。これにより必要な依存関係もすべてビルドされるため、libターゲットが2回（1回はベンチマークとして、もう1回はバイナリやベンチマークなどの依存関係として）ビルドされる場合があることに注意してください。ターゲットは、そのターゲットのマニフェスト設定で<code>bench</code>フラグを設定することで有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-test---all-targets"><a class="option-anchor" href="#option-cargo-test---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>すべてのターゲットをテストします。これは<code>--lib --bins --tests --benches --examples</code>を指定するのと同等です。</p>
</dd>


</dl>

<dl>

<dt class="option-term" id="option-cargo-test---doc"><a class="option-anchor" href="#option-cargo-test---doc"><code>--doc</code></a></dt>
<dd class="option-desc"><p>ライブラリのドキュメントのみをテストします。これは他のターゲットオプションと組み合わせることはできません。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで`default`フィーチャーが有効になります。

詳しくは[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)を参照してください。

<dl>

<dt class="option-term" id="option-cargo-test--F"><a class="option-anchor" href="#option-cargo-test--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-test---features"><a class="option-anchor" href="#option-cargo-test---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーの、スペースまたはカンマ区切りのリスト。ワークスペースメンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。このフラグは複数回指定でき、指定されたすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-test---all-features"><a class="option-anchor" href="#option-cargo-test---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージで利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-test---no-default-features"><a class="option-anchor" href="#option-cargo-test---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### コンパイルオプション {#compilation-options}

<dl>

<dt class="option-term" id="option-cargo-test---target"><a class="option-anchor" href="#option-cargo-test---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定したターゲットアーキテクチャ向けにテストします。このフラグは複数回指定できます。デフォルトはホストのアーキテクチャです。タプルの一般的な形式は<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>です。</p>
<p>指定可能な値：</p>
<ul>
<li><code>rustc --print target-list</code>にある任意のサポート対象ターゲット。</li>
<li><code>"host-tuple"</code>。内部的にホストのターゲットに置き換えられます。これは、一部のクレートをクロスコンパイルしていて、ホストマシンをターゲットとして指定したくない場合（例えば、多くのホストで作業される共有プロジェクト内の<code>xtask</code>など）に特に便利です。</li>
<li>カスタムターゲット仕様へのパス。詳しくは<a href="../../rustc/targets/custom.html#custom-target-lookup-path">カスタムターゲットの検索パス</a>を参照してください。</li>
</ul>
<p><code>build.target</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
<p>このフラグを指定すると、Cargoはターゲットの成果物を別のディレクトリに配置する異なるモードで実行されることに注意してください。詳しくは<a href="../reference/build-cache.html">ビルドキャッシュ</a>のドキュメントを参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-test--r"><a class="option-anchor" href="#option-cargo-test--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-test---release"><a class="option-anchor" href="#option-cargo-test---release"><code>--release</code></a></dt>
<dd class="option-desc"><p><code>release</code>プロファイルで最適化された成果物をテストします。特定のプロファイルを名前で選択するには、<code>--profile</code>オプションも参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-test---profile"><a class="option-anchor" href="#option-cargo-test---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>指定したプロファイルでテストします。プロファイルについて詳しくは<a href="../reference/profiles.html">リファレンス</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-test---timings"><a class="option-anchor" href="#option-cargo-test---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>各コンパイルにかかる時間に関する情報を出力し、時間経過に伴う並行処理の情報を追跡します。</p>
<p>ビルドの終了時に、<code>target/cargo-timings</code>ディレクトリに<code>cargo-timing.html</code>ファイルが書き込まれます。以前の実行結果を確認したい場合のために、ファイル名にタイムスタンプを含む追加のレポートも書き込まれます。これらのレポートは人間が読むためだけのものであり、機械可読なタイミングデータは提供しません。</p>
</dd>



</dl>

### 出力オプション {#output-options}

<dl>
<dt class="option-term" id="option-cargo-test---target-dir"><a class="option-anchor" href="#option-cargo-test---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのためのディレクトリ。<code>CARGO_TARGET_DIR</code>環境変数、または<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。デフォルトはワークスペースのルートにある<code>target</code>です。</p>
</dd>

</dl>

### 表示オプション {#display-options}

デフォルトでは、Rustのテストハーネスは結果を読みやすく保つためにテスト実行時の出力を隠します。テストバイナリに`--no-capture`を渡すことで、テストの出力を（例えばデバッグのために）表示できます。

    cargo test -- --no-capture

<dl>

<dt class="option-term" id="option-cargo-test--v"><a class="option-anchor" href="#option-cargo-test--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-test---verbose"><a class="option-anchor" href="#option-cargo-test---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加の出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-test--q"><a class="option-anchor" href="#option-cargo-test--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-test---quiet"><a class="option-anchor" href="#option-cargo-test---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-test---color"><a class="option-anchor" href="#option-cargo-test---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値は次のとおりです。</p>
<ul>
<li><code>auto</code>（デフォルト）：端末でカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>：常にカラーで表示します。</li>
<li><code>never</code>：カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-test---message-format"><a class="option-anchor" href="#option-cargo-test---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>診断メッセージの出力形式。複数回指定でき、カンマ区切りの値で構成されます。有効な値は次のとおりです。</p>
<ul>
<li><code>human</code>（デフォルト）：人間が読めるテキスト形式で表示します。<code>short</code>および<code>json</code>と競合します。</li>
<li><code>short</code>：より短い、人間が読めるテキストメッセージを出力します。<code>human</code>および<code>json</code>と競合します。</li>
<li><code>json</code>：JSONメッセージを標準出力に出力します。詳しくは<a href="../reference/external-tools.html#json-messages">リファレンス</a>を参照してください。<code>human</code>および<code>short</code>と競合します。</li>
<li><code>json-diagnostic-short</code>：JSONメッセージの<code>rendered</code>フィールドに、rustcの「short」レンダリングが含まれるようにします。<code>human</code>または<code>short</code>とは併用できません。</li>
<li><code>json-diagnostic-rendered-ansi</code>：JSONメッセージの<code>rendered</code>フィールドに、rustcのデフォルトの配色に従うための埋め込みANSIカラーコードが含まれるようにします。<code>human</code>または<code>short</code>とは併用できません。</li>
<li><code>json-render-diagnostics</code>：表示されるJSONメッセージにrustcの診断を含めず、代わりにrustcから来るJSON診断をCargo自身がレンダリングするよう指示します。Cargo自身のJSON診断と、rustcから来るその他のものは引き続き出力されます。<code>human</code>または<code>short</code>とは併用できません。</li>
</ul>
</dd>


</dl>

### マニフェストオプション {#manifest-options}

<dl>

<dt class="option-term" id="option-cargo-test---manifest-path"><a class="option-anchor" href="#option-cargo-test---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパス。デフォルトでは、Cargoは現在のディレクトリまたはいずれかの親ディレクトリで<code>Cargo.toml</code>ファイルを探します。</p>
</dd>


<dt class="option-term" id="option-cargo-test---ignore-rust-version"><a class="option-anchor" href="#option-cargo-test---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>パッケージの<code>rust-version</code>指定を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-test---locked"><a class="option-anchor" href="#option-cargo-test---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使われることを保証します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します。</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係解決により、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定論的なビルドが求められる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-test---offline"><a class="option-anchor" href="#option-cargo-test---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>いかなる理由でもCargoがネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要でネットワークが利用できないときにエラーで停止します。このフラグを指定すると、Cargoは可能であればネットワークなしで処理を進めようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係解決になる可能性があることに注意してください。ローカルのインデックスのコピーにより新しいバージョンがあることが示されている場合でも、Cargoはローカルにダウンロード済みのクレートのみを使用します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-test---frozen"><a class="option-anchor" href="#option-cargo-test---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>



</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-test-+toolchain"><a class="option-anchor" href="#option-cargo-test-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-test---config"><a class="option-anchor" href="#option-cargo-test---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-test--C"><a class="option-anchor" href="#option-cargo-test--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、例えば<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名より前に指定する必要があります。例：<code>cargo -C path/to/my-project build</code></p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-test--h"><a class="option-anchor" href="#option-cargo-test--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-test---help"><a class="option-anchor" href="#option-cargo-test---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-test--Z"><a class="option-anchor" href="#option-cargo-test--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

### その他のオプション {#miscellaneous-options}

`--jobs`引数はテスト実行ファイルのビルドに影響しますが、テスト実行時に使用されるスレッド数には影響しません。Rustのテストハーネスには、使用するスレッド数を制御するオプションがあります。

    cargo test -j 2 -- --test-threads=2

<dl>

<dt class="option-term" id="option-cargo-test--j"><a class="option-anchor" href="#option-cargo-test--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-test---jobs"><a class="option-anchor" href="#option-cargo-test---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>実行する並列ジョブの数。<code>build.jobs</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。デフォルトは論理CPUの数です。負の値の場合、並列ジョブの最大数を、論理CPUの数に指定された値を加えた数に設定します。文字列<code>default</code>を指定すると、値をデフォルトに戻します。0にすべきではありません。</p>
</dd>

<dt class="option-term" id="option-cargo-test---future-incompat-report"><a class="option-anchor" href="#option-cargo-test---future-incompat-report"><code>--future-incompat-report</code></a></dt>
<dd class="option-desc"><p>このコマンドの実行中に発生した、将来の非互換性に関する警告についてのレポートを表示します</p>
<p><a href="cargo-report.html">cargo-report(1)</a>を参照してください</p>
</dd>


</dl>

`cargo test`はコンパイルを伴いますが、`--keep-going`フラグは提供していません。最初の失敗で停止せずにできるだけ多くのテストを実行するには、`--no-fail-fast`を使用してください。できるだけ多くのテストを「コンパイル」するには、`--tests`を使用してテストバイナリを別途ビルドしてください。例：

    cargo build --tests --keep-going
    cargo test --tests --no-fail-fast

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`：Cargoが成功しました。
* `101`：Cargoが完了できませんでした。

## 例 {#examples}

1. 現在のパッケージのすべてのユニットテストと統合テストを実行する：

       cargo test

2. 名前がフィルタ文字列に一致するテストのみを実行する：

       cargo test name_filter

3. 特定の統合テスト内の特定のテストのみを実行する：

       cargo test --test int_test_name -- modname::test_name

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-bench(1)](cargo-bench.html), [テストの種類](../reference/cargo-targets.html#tests), [テストの書き方](https://doc.rust-lang.org/rustc/tests/index.html)
