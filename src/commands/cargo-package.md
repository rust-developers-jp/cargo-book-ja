# cargo-package(1)
## 名前 {#name}

cargo-package --- ローカルパッケージを配布可能なtarballにまとめる

## 書式 {#synopsis}

`cargo package` [_options_]

## 説明 {#description}

このコマンドは、現在のディレクトリにあるパッケージのソースコードを含む、
配布可能な圧縮された`.crate`ファイルを作成します。生成されたファイルは
`target/package`ディレクトリに保存されます。これは次の手順を実行します:

1. 現在のワークスペースを読み込んでチェックし、いくつかの基本的なチェックを実行します。
    - パス依存関係は、versionキーがない限り許可されません。Cargoは、
      公開されるパッケージ内の依存関係のpathキーを無視します。
      `dev-dependencies`にはこの制限はありません。
2. 圧縮された`.crate`ファイルを作成します。
    - 元の`Cargo.toml`ファイルは書き換えられ、正規化されます。
    - `[patch]`、`[replace]`、`[workspace]`セクションはマニフェストから
      削除されます。
    - `Cargo.lock`は常に含まれます。存在しない場合は、`--exclude-lockfile`フラグが
      使用されていない限り、新しいロックファイルが生成されます。[cargo-install(1)](cargo-install.html)
      は、`--locked`フラグが使用された場合、パッケージに含まれるロックファイルを使用します。
    - 現在のVCSチェックアウトのハッシュ（利用可能な場合）と、ワークツリーがdirtyかどうかを
      示すフラグの情報を含む`.cargo_vcs_info.json`ファイルが含まれます。<!-- 訳注: 「dirty」は、ワークツリーにコミットされていない変更がある状態を指します。 -->
    - シンボリックリンクは、リンク先のファイルに平坦化されます。
    - ファイルとディレクトリは、[`[include]`および`[exclude]`フィールド](../reference/manifest.html#the-exclude-and-include-fields)で
      説明されているルールに基づいて、含められるか除外されます。

3. `.crate`ファイルを展開してビルドし、ビルドできることを検証します。
    - これにより、クリーンな状態からビルドできることを確認するため、パッケージが
      ゼロから再ビルドされます。`--no-verify`フラグを使用すると、
      この手順をスキップできます。
4. ビルドスクリプトがソースファイルを変更していないことを確認します。

含まれるファイルのリストは、マニフェストの`include`および`exclude`
フィールドで制御できます。

パッケージ化と公開の詳細については、[リファレンス](../reference/publishing.html)を
参照してください。

### .cargo_vcs_info.jsonの形式 {#cargo_vcs_infojson-format}

次の形式で`.cargo_vcs_info.json`を生成します

```javascript
{
 "git": {
   "sha1": "aac20b6e7e543e6dd4118b246c77225e3a3a1302",
   "dirty": true
 },
 "path_in_vcs": ""
}
```

`dirty`は、パッケージのビルド時にGitのワークツリーがdirtyであったことを
示します。

`path_in_vcs`は、バージョン管理リポジトリのサブディレクトリ内にあるパッケージの場合、
リポジトリからの相対パスに設定されます。

このファイルの互換性は、[cargo-metadata(1)](cargo-metadata.html)のJSON出力と
同じポリシーの下で維持されます。

このファイルはVCS情報のベストエフォートのスナップショットを提供することに注意してください。
ただし、パッケージの出所は検証されません。
tarball内のソースコードがVCS情報と一致するという保証はありません。

## オプション {#options}

### パッケージオプション {#package-options}

<dl>

<dt class="option-term" id="option-cargo-package--l"><a class="option-anchor" href="#option-cargo-package--l"><code>-l</code></a></dt>
<dt class="option-term" id="option-cargo-package---list"><a class="option-anchor" href="#option-cargo-package---list"><code>--list</code></a></dt>
<dd class="option-desc"><p>パッケージを作成せずに、パッケージに含まれるファイルを表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-package---no-verify"><a class="option-anchor" href="#option-cargo-package---no-verify"><code>--no-verify</code></a></dt>
<dd class="option-desc"><p>ビルドによる内容の検証を行いません。</p>
</dd>


<dt class="option-term" id="option-cargo-package---no-metadata"><a class="option-anchor" href="#option-cargo-package---no-metadata"><code>--no-metadata</code></a></dt>
<dd class="option-desc"><p>人間が利用するためのメタデータ（descriptionやlicenseなど）が不足していることに関する警告を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-package---allow-dirty"><a class="option-anchor" href="#option-cargo-package---allow-dirty"><code>--allow-dirty</code></a></dt>
<dd class="option-desc"><p>コミットされていないVCSの変更がある作業ディレクトリのパッケージ化を許可します。</p>
</dd>


<dt class="option-term" id="option-cargo-package---exclude-lockfile"><a class="option-anchor" href="#option-cargo-package---exclude-lockfile"><code>--exclude-lockfile</code></a></dt>
<dd class="option-desc"><p>パッケージ化の際にロックファイルを含めません。</p>
<p>このフラグは一般的な使用を意図したものではありません。一部のツールは、ロックファイルが存在することを前提としている場合があります（例: <code>cargo install --locked</code>）。これを使用する前に、他の選択肢を検討してください。</p>
</dd>


<dt class="option-term" id="option-cargo-package---index"><a class="option-anchor" href="#option-cargo-package---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>使用するレジストリインデックスのURL。</p>
</dd>


<dt class="option-term" id="option-cargo-package---registry"><a class="option-anchor" href="#option-cargo-package---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>パッケージ化の対象とするレジストリの名前。レジストリ名の設定の詳細については、<code>cargo publish --help</code>を参照してください。パッケージはこのレジストリに公開されませんが、相互に依存する複数のクレートをパッケージ化する場合、依存関係がこのレジストリに公開されるという前提でロックファイルが生成されます。</p>
</dd>


<dt class="option-term" id="option-cargo-package---message-format"><a class="option-anchor" href="#option-cargo-package---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>出力メッセージの形式を指定します。現在は<code>--list</code>でのみ機能し、ファイル一覧の形式に影響します。これは不安定であり、<code>-Zunstable-options</code>が必要です。有効な出力形式:</p>
<ul>
<li><code>human</code>（デフォルト）: 1行に1ファイルの形式で表示します。</li>
<li><code>json</code>: 各パッケージに関する機械可読なJSON情報を出力します。1行に1パッケージです（改行区切りのJSON）。
<pre><code class="language-javascript">{
  /* パッケージのパッケージID仕様。 */
  "id": "path+file:///home/foo#0.0.0",
  /* このパッケージのファイル */
  "files" {
    /* アーカイブファイル内の相対パス。 */
    "Cargo.toml.orig": {
      /* ファイルの出所。
         - パッケージ化中に生成されたファイルの場合は"generate"
         - 別の場所からコピーされたファイルの場合は"copy"。
      */
      "kind": "copy",
      /* "copy"の種類の場合、
         実際のファイル内容への絶対パスです。
         "generate"の種類の場合、
         生成されたファイルの元になった元のファイルです。
      */
      "path": "/home/foo/Cargo.toml"
    },
    "Cargo.toml": {
      "kind": "generate",
      "path": "/home/foo/Cargo.toml"
    },
    "src/main.rs": {
      "kind": "copy",
      "path": "/home/foo/src/main.rs"
    }
  }
}
</code></pre>
</li>
</ul>
</dd>


</dl>

### パッケージの選択 {#package-selection}

デフォルトでは、パッケージ選択オプションが指定されていない場合、選択される
パッケージは、選択されたマニフェストファイル（`--manifest-path`が指定されていない
場合は現在の作業ディレクトリに基づく）によって決まります。マニフェストが
ワークスペースのルートである場合はワークスペースのデフォルトメンバーが選択され、
そうでない場合はマニフェストで定義されたパッケージのみが選択されます。

ワークスペースのデフォルトメンバーは、ルートマニフェストの
`workspace.default-members`キーで明示的に設定できます。これが設定されていない場合、
仮想ワークスペースはすべてのワークスペースメンバーを含み（`--workspace`を渡すのと
同等）、非仮想ワークスペースはルートクレート自体のみを含みます。

<dl>

<dt class="option-term" id="option-cargo-package--p"><a class="option-anchor" href="#option-cargo-package--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-package---package"><a class="option-anchor" href="#option-cargo-package---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>指定されたパッケージのみをパッケージ化します。SPECの形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの一般的なUnixのglobパターンをサポートします。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開しないように、各パターンをシングルクォートまたはダブルクォートで囲む必要があります。</p>
</dd>


<dt class="option-term" id="option-cargo-package---workspace"><a class="option-anchor" href="#option-cargo-package---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>ワークスペースのすべてのメンバーをパッケージ化します。</p>
</dd>



<dt class="option-term" id="option-cargo-package---exclude"><a class="option-anchor" href="#option-cargo-package---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>指定されたパッケージを除外します。<code>--workspace</code>フラグと組み合わせて使用する必要があります。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの一般的なUnixのglobパターンをサポートします。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開しないように、各パターンをシングルクォートまたはダブルクォートで囲む必要があります。</p>
</dd>


</dl>

### コンパイルオプション {#compilation-options}

<dl>

<dt class="option-term" id="option-cargo-package---target"><a class="option-anchor" href="#option-cargo-package---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定されたターゲットアーキテクチャ向けにパッケージ化します。フラグは複数回指定できます。デフォルトはホストのアーキテクチャです。タプルの一般的な形式は<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>です。</p>
<p>指定可能な値:</p>
<ul>
<li><code>rustc --print target-list</code>にある、サポートされている任意のターゲット。</li>
<li><code>"host-tuple"</code>。内部的にホストのターゲットに置き換えられます。これは、一部のクレートをクロスコンパイルしていて、ホストのマシンをターゲットとして指定したくない場合（たとえば、多くのホストで作業される可能性のある共有プロジェクト内の<code>xtask</code>など）に特に便利です。</li>
<li>カスタムターゲット仕様へのパス。詳細は<a href="../../rustc/targets/custom.html#custom-target-lookup-path">カスタムターゲットの検索パス</a>を参照してください。</li>
</ul>
<p><code>build.target</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
<p>このフラグを指定すると、Cargoはターゲットの成果物が別のディレクトリに配置される異なるモードで実行されることに注意してください。詳細は<a href="../reference/build-cache.html">ビルドキャッシュ</a>のドキュメントを参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-package---target-dir"><a class="option-anchor" href="#option-cargo-package---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>生成されるすべての成果物と中間ファイルのディレクトリ。<code>CARGO_TARGET_DIR</code>環境変数、または<code>build.target-dir</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトはワークスペースのルートにある<code>target</code>です。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。
フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで
`default`フィーチャーが有効になります。

詳細については、[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)
を参照してください。

<dl>

<dt class="option-term" id="option-cargo-package--F"><a class="option-anchor" href="#option-cargo-package--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-package---features"><a class="option-anchor" href="#option-cargo-package---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーの、スペースまたはカンマ区切りのリスト。ワークスペースメンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。このフラグは複数回指定でき、指定されたすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-package---all-features"><a class="option-anchor" href="#option-cargo-package---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージの、利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-package---no-default-features"><a class="option-anchor" href="#option-cargo-package---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### マニフェストオプション {#manifest-options}

<dl>

<dt class="option-term" id="option-cargo-package---manifest-path"><a class="option-anchor" href="#option-cargo-package---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパス。デフォルトでは、Cargoは現在のディレクトリまたは任意の親ディレクトリから<code>Cargo.toml</code>ファイルを探します。</p>
</dd>


<dt class="option-term" id="option-cargo-package---locked"><a class="option-anchor" href="#option-cargo-package---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使用されることを保証します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係の解決により、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定論的なビルドが望まれる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-package---offline"><a class="option-anchor" href="#option-cargo-package---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Cargoがいかなる理由でもネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要でネットワークが利用できないときはエラーで停止します。このフラグがある場合、Cargoは可能であればネットワークなしで処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決になる可能性があることに注意してください。Cargoは、インデックスのローカルコピーにより新しいバージョンがあると示されている場合でも、ローカルにダウンロード済みのクレートに限定して処理します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-package---frozen"><a class="option-anchor" href="#option-cargo-package---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同じです。</p>
</dd>



</dl>

### その他のオプション {#miscellaneous-options}

<dl>
<dt class="option-term" id="option-cargo-package--j"><a class="option-anchor" href="#option-cargo-package--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-package---jobs"><a class="option-anchor" href="#option-cargo-package---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>実行する並列ジョブの数。<code>build.jobs</code>の<a href="../reference/config.html">設定値</a>でも指定できます。デフォルトは論理CPUの数です。負の値の場合、並列ジョブの最大数を、論理CPUの数に指定された値を加えたものに設定します。文字列<code>default</code>が指定された場合、値をデフォルトに戻します。0にすべきではありません。</p>
</dd>

<dt class="option-term" id="option-cargo-package---keep-going"><a class="option-anchor" href="#option-cargo-package---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>最初に失敗したクレートでビルドを中断するのではなく、依存関係グラフ内のできるだけ多くのクレートをビルドします。</p>
<p>たとえば、現在のパッケージが依存関係<code>fails</code>と<code>works</code>に依存していて、そのうち一方のビルドが失敗する場合、<code>cargo package -j1</code>は成功する方をビルドするかもしれないし、しないかもしれません（Cargoが2つのビルドのどちらを先に実行するかによります）。一方、<code>cargo package -j1 --keep-going</code>は、先に実行した方が失敗しても、確実に両方のビルドを実行します。</p>
</dd>

</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-package--v"><a class="option-anchor" href="#option-cargo-package--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-package---verbose"><a class="option-anchor" href="#option-cargo-package---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-package--q"><a class="option-anchor" href="#option-cargo-package--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-package---quiet"><a class="option-anchor" href="#option-cargo-package---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-package---color"><a class="option-anchor" href="#option-cargo-package---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-package-+toolchain"><a class="option-anchor" href="#option-cargo-package-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みの詳細については、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-package---config"><a class="option-anchor" href="#option-cargo-package---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値を上書きします。引数は<code>KEY=VALUE</code>形式のTOML構文か、追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。詳細は<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-package--C"><a class="option-anchor" href="#option-cargo-package--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションは、<code>cargo -C path/to/my-project build</code>のように、コマンド名より前に指定する必要があります。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-package--h"><a class="option-anchor" href="#option-cargo-package--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-package---help"><a class="option-anchor" href="#option-cargo-package---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-package--Z"><a class="option-anchor" href="#option-cargo-package--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. 現在のパッケージの圧縮された`.crate`ファイルを作成する:

       cargo package

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-publish(1)](cargo-publish.html)
