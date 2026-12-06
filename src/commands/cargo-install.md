# cargo-install(1)
## 名前 {#name}

cargo-install --- Rustのバイナリをビルドしてインストールする

## 概要 {#synopsis}

`cargo install` [_options_] _crate_[@_version_]...\
`cargo install` [_options_] `--path` _path_\
`cargo install` [_options_] `--git` _url_ [_crate_...]\
`cargo install` [_options_] `--list`

## 説明 {#description}

このコマンドは、Cargoのローカルにインストールされたバイナリクレートの集合を管理します。実行可能な`[[bin]]`または`[[example]]`ターゲットを持つパッケージのみがインストール可能で、すべての実行ファイルはインストールルートの`bin`フォルダーにインストールされます。デフォルトでは、examplesではなくバイナリのみがインストールされます。

インストールルートは、次の優先順位で決定されます:

- `--root`オプション
- `CARGO_INSTALL_ROOT`環境変数
- `install.root` Cargoの[設定値](../reference/config.html)
- `CARGO_HOME`環境変数
- `$HOME/.cargo`

クレートをインストールできるソースは複数あります。デフォルトのソースの場所はcrates.ioですが、`--git`、`--path`、`--registry`フラグでこのソースを変更できます。ソースに複数のパッケージが含まれる場合（crates.ioや複数のクレートを含むgitリポジトリなど）、どのクレートをインストールするかを示すために*crate*引数が必要です。

crates.ioのクレートは、必要に応じて`--version`フラグでインストールするバージョンを指定できます。同様に、gitリポジトリのパッケージは、必要に応じてインストールするブランチ、タグ、またはリビジョンを指定できます。クレートに複数のバイナリがある場合は、`--bin`引数でそのうちの1つだけを選択してインストールでき、examplesをインストールしたい場合は`--example`引数も使用できます。

パッケージがすでにインストールされている場合、インストール済みのバージョンが最新でないと思われるときは、Cargoはそれを再インストールします。次のいずれかの値が変更された場合、Cargoはパッケージを再インストールします:

- パッケージのバージョンとソース。
- インストールされるバイナリ名の集合。
- 選択されたフィーチャー。
- プロファイル（`--profile`）。
- ターゲット（`--target`）。

`--path`でのインストールは、別のパッケージのバイナリとの競合がない限り、常にビルドしてインストールします。`--force`フラグを使用すると、Cargoに常にパッケージを再インストールさせることができます。

ソースがcrates.ioまたは`--git`の場合、デフォルトではクレートは一時的なターゲットディレクトリでビルドされます。これを避けるには、`CARGO_TARGET_DIR`環境変数にパスを設定してターゲットディレクトリを指定できます。これは特に、継続的インテグレーションシステムでビルド成果物をキャッシュする場合に便利です。

### ロックファイルの扱い {#dealing-with-the-lockfile}

デフォルトでは、パッケージに含まれる`Cargo.lock`ファイルが利用可能であれば、Cargoはそれを使用します。これにより、インストールされる実行ファイルが、パッケージの公開時に選択された依存関係のバージョンを使用することが保証されます。Cargo 1.37より前のバージョンで公開されたパッケージを含め、ロックファイルが利用できない場合、Cargoは通常どおり依存関係を解決します。

`--locked`フラグは現在、`cargo install`の依存関係の解決を変更しません。`Cargo.lock`が利用できない場合、`--locked`を使用すると警告が出力されます。

### 設定の探索 {#configuration-discovery}

このコマンドはプロジェクトレベルではなく、システムまたはユーザーレベルで動作します。つまり、ローカルの[設定の探索][configuration discovery]は無視されます。代わりに、設定の探索は`$CARGO_HOME/config.toml`から開始されます。パッケージが`--path $PATH`でインストールされる場合は、ローカルの設定が使用され、探索は`$PATH/.cargo/config.toml`から開始されます。

[configuration discovery]: ../reference/config.html#hierarchical-structure

## オプション {#options}

### インストールオプション {#install-options}

<dl>

<dt class="option-term" id="option-cargo-install---vers"><a class="option-anchor" href="#option-cargo-install---vers"><code>--vers</code> <em>version</em></a></dt>
<dt class="option-term" id="option-cargo-install---version"><a class="option-anchor" href="#option-cargo-install---version"><code>--version</code> <em>version</em></a></dt>
<dd class="option-desc"><p>インストールするバージョンを指定します。これは<code>~1.2</code>のような<a href="../reference/specifying-dependencies.html">バージョン要件</a>にすることもでき、その場合Cargoは指定された要件の中から最新のバージョンを選択します。バージョンに要件演算子（<code>^</code>や<code>~</code>など）がない場合は、<em>MAJOR.MINOR.PATCH</em>の形式である必要があり、厳密にそのバージョンがインストールされます。Cargoの依存関係のようにキャレット要件として扱われることは<em>ありません</em>。</p>
</dd>


<dt class="option-term" id="option-cargo-install---git"><a class="option-anchor" href="#option-cargo-install---git"><code>--git</code> <em>url</em></a></dt>
<dd class="option-desc"><p>指定したクレートのインストール元となるGitのURL。</p>
</dd>


<dt class="option-term" id="option-cargo-install---branch"><a class="option-anchor" href="#option-cargo-install---branch"><code>--branch</code> <em>branch</em></a></dt>
<dd class="option-desc"><p>gitからインストールする際に使用するブランチ。</p>
</dd>


<dt class="option-term" id="option-cargo-install---tag"><a class="option-anchor" href="#option-cargo-install---tag"><code>--tag</code> <em>tag</em></a></dt>
<dd class="option-desc"><p>gitからインストールする際に使用するタグ。</p>
</dd>


<dt class="option-term" id="option-cargo-install---rev"><a class="option-anchor" href="#option-cargo-install---rev"><code>--rev</code> <em>sha</em></a></dt>
<dd class="option-desc"><p>gitからインストールする際に使用する特定のコミット。</p>
</dd>


<dt class="option-term" id="option-cargo-install---path"><a class="option-anchor" href="#option-cargo-install---path"><code>--path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>インストール元のローカルクレートへのファイルシステムパス。</p>
</dd>


<dt class="option-term" id="option-cargo-install---list"><a class="option-anchor" href="#option-cargo-install---list"><code>--list</code></a></dt>
<dd class="option-desc"><p>インストールされているすべてのパッケージとそのバージョンを一覧表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-install--n"><a class="option-anchor" href="#option-cargo-install--n"><code>-n</code></a></dt>
<dt class="option-term" id="option-cargo-install---dry-run"><a class="option-anchor" href="#option-cargo-install---dry-run"><code>--dry-run</code></a></dt>
<dd class="option-desc"><p>（不安定）インストールせずにすべてのチェックを実行します。</p>
</dd>


<dt class="option-term" id="option-cargo-install--f"><a class="option-anchor" href="#option-cargo-install--f"><code>-f</code></a></dt>
<dt class="option-term" id="option-cargo-install---force"><a class="option-anchor" href="#option-cargo-install---force"><code>--force</code></a></dt>
<dd class="option-desc"><p>既存のクレートやバイナリの上書きを強制します。これは、あるパッケージが別のパッケージと同じ名前のバイナリをインストールしている場合に使用できます。また、新しいバージョンの<code>rustc</code>など、システム上の何かが変更されていて、それを使って再ビルドしたい場合にも便利です。</p>
</dd>


<dt class="option-term" id="option-cargo-install---no-track"><a class="option-anchor" href="#option-cargo-install---no-track"><code>--no-track</code></a></dt>
<dd class="option-desc"><p>デフォルトでは、Cargoはインストールルートディレクトリに保存されるメタデータファイルを使ってインストール済みのパッケージを追跡します。このフラグは、そのファイルを使用または作成しないようCargoに指示します。このフラグを使用すると、<code>--force</code>フラグが使用されない限り、Cargoは既存のファイルの上書きを拒否します。また、複数のCargoが同時にインストールを実行するのを防ぐCargoの機能も無効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-install---bin"><a class="option-anchor" href="#option-cargo-install---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したバイナリのみをインストールします。</p>
</dd>


<dt class="option-term" id="option-cargo-install---bins"><a class="option-anchor" href="#option-cargo-install---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>すべてのバイナリをインストールします。これがデフォルトの動作です。</p>
</dd>


<dt class="option-term" id="option-cargo-install---example"><a class="option-anchor" href="#option-cargo-install---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>指定したexampleのみをインストールします。</p>
</dd>


<dt class="option-term" id="option-cargo-install---examples"><a class="option-anchor" href="#option-cargo-install---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>すべてのexampleをインストールします。</p>
</dd>


<dt class="option-term" id="option-cargo-install---root"><a class="option-anchor" href="#option-cargo-install---root"><code>--root</code> <em>dir</em></a></dt>
<dd class="option-desc"><p>パッケージをインストールするディレクトリ。</p>
</dd>


<dt class="option-term" id="option-cargo-install---registry"><a class="option-anchor" href="#option-cargo-install---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>使用するレジストリの名前。レジストリ名は<a href="../reference/config.html">Cargoの設定ファイル</a>で定義されます。指定しない場合はデフォルトのレジストリが使用されます。これは<code>registry.default</code>設定キーで定義され、デフォルトは<code>crates-io</code>です。</p>
</dd>


<dt class="option-term" id="option-cargo-install---index"><a class="option-anchor" href="#option-cargo-install---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>使用するレジストリインデックスのURL。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで`default`フィーチャーが有効になります。

詳しくは[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)を参照してください。

<dl>

<dt class="option-term" id="option-cargo-install--F"><a class="option-anchor" href="#option-cargo-install--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-install---features"><a class="option-anchor" href="#option-cargo-install---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーのスペース区切りまたはカンマ区切りのリスト。ワークスペースメンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。このフラグは複数回指定でき、その場合は指定したすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-install---all-features"><a class="option-anchor" href="#option-cargo-install---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージの、利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-install---no-default-features"><a class="option-anchor" href="#option-cargo-install---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### コンパイルオプション {#compilation-options}

<dl>

<dt class="option-term" id="option-cargo-install---target"><a class="option-anchor" href="#option-cargo-install---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定したターゲットアーキテクチャ向けにインストールします。デフォルトはホストアーキテクチャです。タプルの一般的な形式は<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>です。</p>
<p>指定可能な値:</p>
<ul>
<li><code>rustc --print target-list</code>にある、サポートされている任意のターゲット。</li>
<li><code>"host-tuple"</code>。内部的にホストのターゲットに置き換えられます。一部のクレートをクロスコンパイルしていて、ホストマシンをターゲットとして指定したくない場合（たとえば、多くのホストで作業される可能性のある共有プロジェクト内の<code>xtask</code>など）に特に便利です。</li>
<li>カスタムターゲット仕様へのパス。詳しくは<a href="../../rustc/targets/custom.html#custom-target-lookup-path">カスタムターゲットの検索パス</a>を参照してください。</li>
</ul>
<p><code>build.target</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
<p>このフラグを指定すると、Cargoは異なるモードで実行され、ターゲットの成果物は別のディレクトリに配置されることに注意してください。詳しくは<a href="../reference/build-cache.html">ビルドキャッシュ</a>のドキュメントを参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-install---target-dir"><a class="option-anchor" href="#option-cargo-install---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのためのディレクトリ。<code>CARGO_TARGET_DIR</code>環境変数、または<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトは、プラットフォームの一時ディレクトリ内に作成される新しい一時フォルダーです。</p>
<p><code>--path</code>を使用する場合、<code>--target-dir</code>が指定されていなければ、デフォルトでローカルクレートのワークスペース内の<code>target</code>ディレクトリを使用します。</p>
</dd>


<dt class="option-term" id="option-cargo-install---debug"><a class="option-anchor" href="#option-cargo-install---debug"><code>--debug</code></a></dt>
<dd class="option-desc"><p><code>release</code>プロファイルではなく<code>debug</code>プロファイルでビルドします。名前で特定のプロファイルを選択するには、<code>--profile</code>オプションも参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-install---profile"><a class="option-anchor" href="#option-cargo-install---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>指定したプロファイルでインストールします。プロファイルについて詳しくは<a href="../reference/profiles.html">リファレンス</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-install---timings"><a class="option-anchor" href="#option-cargo-install---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>各コンパイルにかかる時間の情報を出力し、並行性の情報を時系列で追跡します。</p>
<p>ビルドの終了時に、<code>target/cargo-timings</code>ディレクトリに<code>cargo-timing.html</code>ファイルが書き込まれます。以前の実行結果を確認したい場合のために、ファイル名にタイムスタンプを含む追加のレポートも書き込まれます。これらのレポートは人が読むためだけのものであり、機械可読なタイミングデータは提供しません。</p>
</dd>



</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo-install---ignore-rust-version"><a class="option-anchor" href="#option-cargo-install---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>パッケージの<code>rust-version</code>指定を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-install---locked"><a class="option-anchor" href="#option-cargo-install---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使用されることを表明します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係の解決によって、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定的なビルドが求められる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-install---offline"><a class="option-anchor" href="#option-cargo-install---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>いかなる理由でもCargoがネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要なときにネットワークが利用できないと、エラーで停止します。このフラグがある場合、Cargoは可能であればネットワークなしで処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決になる可能性があることに注意してください。ローカルのインデックスのコピーにより新しいバージョンがあることが示されている場合でも、Cargoはローカルにダウンロードされたクレートのみを使用するよう制限します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-install---frozen"><a class="option-anchor" href="#option-cargo-install---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>

</dl>

### その他のオプション {#miscellaneous-options}

<dl>
<dt class="option-term" id="option-cargo-install--j"><a class="option-anchor" href="#option-cargo-install--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-install---jobs"><a class="option-anchor" href="#option-cargo-install---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>実行する並列ジョブの数。<code>build.jobs</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトは論理CPUの数です。負の値の場合、並列ジョブの最大数は論理CPUの数に指定した値を加えた数に設定されます。文字列<code>default</code>を指定すると、値をデフォルトに戻します。0にすべきではありません。</p>
</dd>

<dt class="option-term" id="option-cargo-install---keep-going"><a class="option-anchor" href="#option-cargo-install---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>最初に失敗したクレートでビルドを中断するのではなく、依存関係グラフ内のクレートを可能な限り多くビルドします。</p>
<p>たとえば、現在のパッケージが依存関係<code>fails</code>と<code>works</code>に依存していて、そのうちの1つがビルドに失敗する場合、<code>cargo install -j1</code>は成功する方をビルドするかもしれませんし、しないかもしれません（Cargoが2つのビルドのどちらを先に実行するかによります）。一方、<code>cargo install -j1 --keep-going</code>は、先に実行した方が失敗しても、確実に両方のビルドを実行します。</p>
</dd>

</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-install--v"><a class="option-anchor" href="#option-cargo-install--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-install---verbose"><a class="option-anchor" href="#option-cargo-install---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-install--q"><a class="option-anchor" href="#option-cargo-install--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-install---quiet"><a class="option-anchor" href="#option-cargo-install---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-install---color"><a class="option-anchor" href="#option-cargo-install---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: 端末でカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-install---message-format"><a class="option-anchor" href="#option-cargo-install---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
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

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-install-+toolchain"><a class="option-anchor" href="#option-cargo-install-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-install---config"><a class="option-anchor" href="#option-cargo-install---config"><code>--config</code> <em>KEY=VALUE</em> または <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-install--C"><a class="option-anchor" href="#option-cargo-install--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名の前に指定する必要があります（例: <code>cargo -C path/to/my-project build</code>）。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-install--h"><a class="option-anchor" href="#option-cargo-install--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-install---help"><a class="option-anchor" href="#option-cargo-install---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-install--Z"><a class="option-anchor" href="#option-cargo-install--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグ。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境変数 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoは完了できませんでした。

## 例 {#examples}

1. crates.ioからパッケージをインストールまたはアップグレードする:

       cargo install ripgrep

2. カレントディレクトリのパッケージをインストールまたは再インストールする:

       cargo install --path .

3. インストールされているパッケージの一覧を表示する:

       cargo install --list

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-uninstall(1)](cargo-uninstall.html), [cargo-search(1)](cargo-search.html), [cargo-publish(1)](cargo-publish.html)
