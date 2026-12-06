# cargo-fix(1)
## 名前 {#name}

cargo-fix --- rustcが報告するlint警告を自動的に修正する

## 概要 {#synopsis}

`cargo fix` [_options_]

## 説明 {#description}

このCargoサブコマンドは、警告などの診断に含まれるrustcの提案を自動的に取り込み、ソースコードに適用します。これは、rustc自身がすでに修正方法を知っている作業を自動化するためのものです！

`cargo fix`を実行すると、内部で[cargo-check(1)](cargo-check.html)が実行されます。クレートに該当する警告は（可能であれば）自動的に修正され、チェック処理が終了すると残りの警告がすべて表示されます。たとえば、現在のパッケージにすべての修正を適用したい場合は、次のように実行します:

    cargo fix

これは`cargo check --all-targets`と同じように動作します。

`cargo fix`は、通常`cargo check`でコンパイルされるコードしか修正できません。コードがオプションのフィーチャーによって条件付きで有効になっている場合、そのコードを解析するには、それらのフィーチャーを有効にする必要があります:

    cargo fix --features foo

同様に、プラットフォーム固有のコードのようなその他の`cfg`式については、指定したターゲット向けのコードを修正するために`--target`を渡す必要があります。

    cargo fix --target x86_64-pc-windows-gnu

`cargo fix`で何か問題が発生した場合や、その他の質問や機能のリクエストがある場合は、遠慮なく<https://github.com/rust-lang/cargo>にissueを登録してください。

### エディションの移行 {#edition-migration}

`cargo fix`サブコマンドは、パッケージをある[エディション][edition]から次のエディションへ移行するためにも使用できます。一般的な手順は次のとおりです:

1. `cargo fix --edition`を実行します。プロジェクトに複数のフィーチャーがある場合は、`--all-features`フラグの使用も検討してください。また、プロジェクトに`cfg`属性で制御されるプラットフォーム固有のコードがある場合は、異なる`--target`フラグを指定して`cargo fix --edition`を複数回実行するとよいでしょう。
2. `Cargo.toml`を変更して、[editionフィールド][edition field]を新しいエディションに設定します。
3. プロジェクトのテストを実行して、すべてが引き続き動作することを確認します。新しい警告が出た場合は、コンパイラーが提示する提案を適用するために、もう一度`cargo fix`を（`--edition`フラグなしで）実行することを検討するとよいでしょう。

うまくいけば、これで完了です！ただし、前述の注意点、つまり`cargo fix`は無効なフィーチャーや`cfg`式のコードを更新できないことに留意してください。また、まれにコンパイラーがすべてのコードを新しいエディションに自動的に移行できない場合があり、新しいエディションでビルドした後に手動での変更が必要になることがあります。

[edition]: https://doc.rust-lang.org/edition-guide/editions/transitioning-an-existing-project-to-a-new-edition.html
[edition field]: ../reference/manifest.html#the-edition-field

## オプション {#options}

### 修正オプション {#fix-options}

<dl>

<dt class="option-term" id="option-cargo-fix---broken-code"><a class="option-anchor" href="#option-cargo-fix---broken-code"><code>--broken-code</code></a></dt>
<dd class="option-desc"><p>コードにすでにコンパイラーエラーがある場合でもコードを修正します。これは<code>cargo fix</code>が変更の適用に失敗する場合に便利です。変更を適用し、壊れたコードを作業ディレクトリに残すので、確認して手動で修正できます。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---edition"><a class="option-anchor" href="#option-cargo-fix---edition"><code>--edition</code></a></dt>
<dd class="option-desc"><p>コードを次のエディションに更新する変更を適用します。これは<code>Cargo.toml</code>マニフェストのエディションを更新しないため、<code>cargo fix --edition</code>の完了後に手動で更新する必要があります。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---edition-idioms"><a class="option-anchor" href="#option-cargo-fix---edition-idioms"><code>--edition-idioms</code></a></dt>
<dd class="option-desc"><p>コードを現在のエディションで推奨されるスタイルに更新する提案を適用します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---allow-no-vcs"><a class="option-anchor" href="#option-cargo-fix---allow-no-vcs"><code>--allow-no-vcs</code></a></dt>
<dd class="option-desc"><p>VCSが検出されなかった場合でもコードを修正します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---allow-dirty"><a class="option-anchor" href="#option-cargo-fix---allow-dirty"><code>--allow-dirty</code></a></dt>
<dd class="option-desc"><p>作業ディレクトリに変更（ステージされた変更を含む）がある場合でもコードを修正します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---allow-staged"><a class="option-anchor" href="#option-cargo-fix---allow-staged"><code>--allow-staged</code></a></dt>
<dd class="option-desc"><p>作業ディレクトリにステージされた変更がある場合でもコードを修正します。</p>
</dd>


</dl>

### パッケージの選択 {#package-selection}

パッケージ選択オプションが指定されていない場合、選択されるパッケージは選択されたマニフェストファイル（`--manifest-path`が指定されていない場合はカレントワーキングディレクトリに基づく）によって決まります。マニフェストがワークスペースのルートである場合はワークスペースのデフォルトメンバーが選択され、そうでない場合はマニフェストで定義されたパッケージのみが選択されます。

ワークスペースのデフォルトメンバーは、ルートマニフェストの`workspace.default-members`キーで明示的に設定できます。これが設定されていない場合、仮想ワークスペースではすべてのワークスペースメンバーが含まれ（`--workspace`を渡すのと同等）、非仮想ワークスペースではルートクレート自体のみが含まれます。

<dl>

<dt class="option-term" id="option-cargo-fix--p"><a class="option-anchor" href="#option-cargo-fix--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-fix---package"><a class="option-anchor" href="#option-cargo-fix---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージのみを修正します。SPEC形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>のような一般的なUnixのglobパターンをサポートします。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開してしまうのを避けるため、各パターンをシングルクォートまたはダブルクォートで囲む必要があります。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---workspace"><a class="option-anchor" href="#option-cargo-fix---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>ワークスペースのすべてのメンバーを修正します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---all"><a class="option-anchor" href="#option-cargo-fix---all"><code>--all</code></a></dt>
<dd class="option-desc"><p><code>--workspace</code>の非推奨のエイリアスです。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---exclude"><a class="option-anchor" href="#option-cargo-fix---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージを除外します。<code>--workspace</code>フラグと組み合わせて使用する必要があります。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>のような一般的なUnixのglobパターンをサポートします。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開してしまうのを避けるため、各パターンをシングルクォートまたはダブルクォートで囲む必要があります。</p>
</dd>


</dl>

### ターゲットの選択 {#target-selection}

ターゲット選択オプションが指定されていない場合、`cargo fix`はすべてのターゲットを修正します（`--all-targets`が暗黙的に指定されます）。不足している`required-features`を持つバイナリはスキップされます。

ターゲット選択フラグを渡すと、指定したターゲットのみを修正します。

`--bin`、`--example`、`--test`、`--bench`フラグも`*`、`?`、`[]`のような一般的なUnixのglobパターンをサポートすることに注意してください。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開してしまうのを避けるため、各globパターンをシングルクォートまたはダブルクォートで囲む必要があります。

<dl>

<dt class="option-term" id="option-cargo-fix---lib"><a class="option-anchor" href="#option-cargo-fix---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>パッケージのライブラリを修正します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---bin"><a class="option-anchor" href="#option-cargo-fix---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したバイナリを修正します。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---bins"><a class="option-anchor" href="#option-cargo-fix---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>すべてのバイナリターゲットを修正します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---example"><a class="option-anchor" href="#option-cargo-fix---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したexampleを修正します。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---examples"><a class="option-anchor" href="#option-cargo-fix---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>すべてのexampleターゲットを修正します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---test"><a class="option-anchor" href="#option-cargo-fix---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定した統合テストを修正します。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---tests"><a class="option-anchor" href="#option-cargo-fix---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p><code>test = true</code>マニフェストフラグが設定されているすべてのターゲットを修正します。デフォルトでは、ユニットテストとしてビルドされるライブラリとバイナリ、および統合テストが含まれます。これにより必要な依存関係もビルドされるため、libターゲットが2回（1回はユニットテストとして、もう1回はバイナリや統合テストなどの依存関係として）ビルドされる可能性があることに注意してください。ターゲットは、ターゲットのマニフェスト設定で<code>test</code>フラグを設定することで有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---bench"><a class="option-anchor" href="#option-cargo-fix---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したベンチマークを修正します。このフラグは複数回指定でき、一般的なUnixのglobパターンをサポートします。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---benches"><a class="option-anchor" href="#option-cargo-fix---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p><code>bench = true</code>マニフェストフラグが設定されているすべてのターゲットを修正します。デフォルトでは、ベンチマークとしてビルドされるライブラリとバイナリ、およびbenchターゲットが含まれます。これにより必要な依存関係もビルドされるため、libターゲットが2回（1回はベンチマークとして、もう1回はバイナリやベンチマークなどの依存関係として）ビルドされる可能性があることに注意してください。ターゲットは、ターゲットのマニフェスト設定で<code>bench</code>フラグを設定することで有効または無効にできます。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---all-targets"><a class="option-anchor" href="#option-cargo-fix---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>すべてのターゲットを修正します。<code>--lib --bins --tests --benches --examples</code>を指定するのと同等です。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで`default`フィーチャーが有効になります。

詳しくは[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)を参照してください。

<dl>

<dt class="option-term" id="option-cargo-fix--F"><a class="option-anchor" href="#option-cargo-fix--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-fix---features"><a class="option-anchor" href="#option-cargo-fix---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーのスペース区切りまたはカンマ区切りのリスト。ワークスペースメンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。このフラグは複数回指定でき、その場合は指定したすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---all-features"><a class="option-anchor" href="#option-cargo-fix---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージの、利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---no-default-features"><a class="option-anchor" href="#option-cargo-fix---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### コンパイルオプション {#compilation-options}

<dl>

<dt class="option-term" id="option-cargo-fix---target"><a class="option-anchor" href="#option-cargo-fix---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定したターゲットアーキテクチャ向けに修正します。フラグは複数回指定できます。デフォルトはホストアーキテクチャです。タプルの一般的な形式は<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>です。</p>
<p>指定可能な値:</p>
<ul>
<li><code>rustc --print target-list</code>にある、サポートされている任意のターゲット。</li>
<li><code>"host-tuple"</code>。内部的にホストのターゲットに置き換えられます。一部のクレートをクロスコンパイルしていて、ホストマシンをターゲットとして指定したくない場合（たとえば、多くのホストで作業される可能性のある共有プロジェクト内の<code>xtask</code>など）に特に便利です。</li>
<li>カスタムターゲット仕様へのパス。詳しくは<a href="../../rustc/targets/custom.html#custom-target-lookup-path">カスタムターゲットの検索パス</a>を参照してください。</li>
</ul>
<p><code>build.target</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
<p>このフラグを指定すると、Cargoは異なるモードで実行され、ターゲットの成果物は別のディレクトリに配置されることに注意してください。詳しくは<a href="../reference/build-cache.html">ビルドキャッシュ</a>のドキュメントを参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-fix--r"><a class="option-anchor" href="#option-cargo-fix--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-fix---release"><a class="option-anchor" href="#option-cargo-fix---release"><code>--release</code></a></dt>
<dd class="option-desc"><p><code>release</code>プロファイルで最適化された成果物を修正します。名前で特定のプロファイルを選択するには、<code>--profile</code>オプションも参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---profile"><a class="option-anchor" href="#option-cargo-fix---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>指定したプロファイルで修正します。</p>
<p>特別なケースとして、<code>test</code>プロファイルを指定すると、テストモードでのチェックも有効になり、テストのチェックと<code>test</code> cfgオプションが有効になります。詳しくは<a href="https://doc.rust-lang.org/rustc/tests/index.html">rustcのテスト</a>を参照してください。</p>
<p>プロファイルについて詳しくは<a href="../reference/profiles.html">リファレンス</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---timings"><a class="option-anchor" href="#option-cargo-fix---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>各コンパイルにかかる時間の情報を出力し、並行性の情報を時系列で追跡します。</p>
<p>ビルドの終了時に、<code>target/cargo-timings</code>ディレクトリに<code>cargo-timing.html</code>ファイルが書き込まれます。以前の実行結果を確認したい場合のために、ファイル名にタイムスタンプを含む追加のレポートも書き込まれます。これらのレポートは人が読むためだけのものであり、機械可読なタイミングデータは提供しません。</p>
</dd>



</dl>

### 出力オプション {#output-options}

<dl>
<dt class="option-term" id="option-cargo-fix---target-dir"><a class="option-anchor" href="#option-cargo-fix---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのためのディレクトリ。<code>CARGO_TARGET_DIR</code>環境変数、または<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトはワークスペースのルートにある<code>target</code>です。</p>
</dd>

</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-fix--v"><a class="option-anchor" href="#option-cargo-fix--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-fix---verbose"><a class="option-anchor" href="#option-cargo-fix---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-fix--q"><a class="option-anchor" href="#option-cargo-fix--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-fix---quiet"><a class="option-anchor" href="#option-cargo-fix---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---color"><a class="option-anchor" href="#option-cargo-fix---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: 端末でカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---message-format"><a class="option-anchor" href="#option-cargo-fix---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>診断メッセージの出力形式。複数回指定でき、カンマ区切りの値で構成されます。有効な値:</p>
<ul>
<li><code>human</code>（デフォルト）: 人が読みやすいテキスト形式で表示します。<code>short</code>および<code>json</code>と競合します。</li>
<li><code>short</code>: より短い、人が読みやすいテキストメッセージを出力します。<code>human</code>および<code>json</code>と競合します。</li>
<li><code>json</code>: 標準出力にJSONメッセージを出力します。詳しくは<a href="../reference/external-tools.html#json-messages">リファレンス</a>を参照してください。<code>human</code>および<code>short</code>と競合します。</li>
<li><code>json-diagnostic-short</code>: JSONメッセージの<code>rendered</code>フィールドに、rustcによる“short”形式のレンダリングが含まれるようにします。<code>human</code>または<code>short</code>と一緒には使用できません。</li>
<li><code>json-diagnostic-rendered-ansi</code>: rustcのデフォルトの配色を反映するため、JSONメッセージの<code>rendered</code>フィールドに埋め込みのANSIカラーコードが含まれるようにします。<code>human</code>または<code>short</code>と一緒には使用できません。</li>
<li><code>json-render-diagnostics</code>: 出力されるJSONメッセージにrustcの診断を含めず、代わりにrustcからのJSON診断をCargo自身がレンダリングするよう指示します。Cargo自身のJSON診断やrustcからのその他のものは引き続き出力されます。<code>human</code>または<code>short</code>と一緒には使用できません。</li>
</ul>
</dd>

</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo-fix---manifest-path"><a class="option-anchor" href="#option-cargo-fix---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパス。デフォルトでは、Cargoはカレントディレクトリまたはいずれかの親ディレクトリから<code>Cargo.toml</code>ファイルを探します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---ignore-rust-version"><a class="option-anchor" href="#option-cargo-fix---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>パッケージの<code>rust-version</code>指定を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---locked"><a class="option-anchor" href="#option-cargo-fix---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使用されることを表明します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係の解決によって、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定的なビルドが求められる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---offline"><a class="option-anchor" href="#option-cargo-fix---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>いかなる理由でもCargoがネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要なときにネットワークが利用できないと、エラーで停止します。このフラグがある場合、Cargoは可能であればネットワークなしで処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決になる可能性があることに注意してください。ローカルのインデックスのコピーにより新しいバージョンがあることが示されている場合でも、Cargoはローカルにダウンロードされたクレートのみを使用するよう制限します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---frozen"><a class="option-anchor" href="#option-cargo-fix---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>


</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-fix-+toolchain"><a class="option-anchor" href="#option-cargo-fix-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-fix---config"><a class="option-anchor" href="#option-cargo-fix---config"><code>--config</code> <em>KEY=VALUE</em> または <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-fix--C"><a class="option-anchor" href="#option-cargo-fix--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名の前に指定する必要があります（例: <code>cargo -C path/to/my-project build</code>）。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-fix--h"><a class="option-anchor" href="#option-cargo-fix--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-fix---help"><a class="option-anchor" href="#option-cargo-fix---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-fix--Z"><a class="option-anchor" href="#option-cargo-fix--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグ。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

### その他のオプション {#miscellaneous-options}

<dl>
<dt class="option-term" id="option-cargo-fix--j"><a class="option-anchor" href="#option-cargo-fix--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-fix---jobs"><a class="option-anchor" href="#option-cargo-fix---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>実行する並列ジョブの数。<code>build.jobs</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトは論理CPUの数です。負の値の場合、並列ジョブの最大数は論理CPUの数に指定した値を加えた数に設定されます。文字列<code>default</code>を指定すると、値をデフォルトに戻します。0にすべきではありません。</p>
</dd>

<dt class="option-term" id="option-cargo-fix---keep-going"><a class="option-anchor" href="#option-cargo-fix---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>最初に失敗したクレートでビルドを中断するのではなく、依存関係グラフ内のクレートを可能な限り多くビルドします。</p>
<p>たとえば、現在のパッケージが依存関係<code>fails</code>と<code>works</code>に依存していて、そのうちの1つがビルドに失敗する場合、<code>cargo fix -j1</code>は成功する方をビルドするかもしれませんし、しないかもしれません（Cargoが2つのビルドのどちらを先に実行するかによります）。一方、<code>cargo fix -j1 --keep-going</code>は、先に実行した方が失敗しても、確実に両方のビルドを実行します。</p>
</dd>

</dl>

## 環境変数 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoは完了できませんでした。

## 例 {#examples}

1. ローカルパッケージにコンパイラーの提案を適用する:

       cargo fix

2. 次のエディションに備えてパッケージを更新する:

       cargo fix --edition

3. 現在のエディションで推奨されるイディオムを適用する:

       cargo fix --edition-idioms

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-check(1)](cargo-check.html)
