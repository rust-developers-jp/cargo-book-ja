# cargo-tree(1)
## 名前 {#name}

cargo-tree --- 依存関係グラフをツリー形式で視覚的に表示する

## 書式 {#synopsis}

`cargo tree` [_options_]

## 説明 {#description}

このコマンドは、依存関係のツリーを端末に表示します。以下は「rand」パッケージに依存する簡単なプロジェクトの例です。

```
myproject v0.1.0 (/myproject)
└── rand v0.7.3
    ├── getrandom v0.1.14
    │   ├── cfg-if v0.1.10
    │   └── libc v0.2.68
    ├── libc v0.2.68 (*)
    ├── rand_chacha v0.2.2
    │   ├── ppv-lite86 v0.2.6
    │   └── rand_core v0.5.1
    │       └── getrandom v0.1.14 (*)
    └── rand_core v0.5.1 (*)
[build-dependencies]
└── cc v1.0.50
```

`(*)`が付いたパッケージは「重複排除」されています。そのパッケージの依存関係はグラフ内の別の場所ですでに表示されているため、繰り返し表示されません。重複を繰り返し表示するには`--no-dedupe`オプションを使用してください。

`-e`フラグを使用して、表示する依存関係の種類を選択できます。「features」の種類を指定すると、各依存関係によって有効にされたフィーチャーを表示するように出力が変わります。例えば、`cargo tree -e features`の場合：

```
myproject v0.1.0 (/myproject)
└── log feature "serde"
    └── log v0.4.8
        ├── serde v1.0.106
        └── cfg-if feature "default"
            └── cfg-if v0.1.10
```

このツリーでは、`myproject`は`serde`フィーチャー付きで`log`に依存しています。さらに`log`は「default」フィーチャー付きで`cfg-if`に依存しています。`-e features`を使用する際は、`-i`フラグを使用するとフィーチャーがどのようにパッケージに流れ込むかを表示でき、便利です。詳しくは以下の例を参照してください。

### フィーチャーの統合 {#feature-unification}

このコマンドは、`Cargo.toml`に記述した内容よりも、Cargoが実際にビルドするフィーチャー統合後のグラフにずっと近いグラフを表示します。例えば、同じ依存関係を`[dependencies]`と`[dev-dependencies]`の両方に、異なるフィーチャーを有効にして指定した場合です。このコマンドはすべてのフィーチャーをマージし、重複を示すために依存関係の一方に`(*)`を表示することがあります。

結果として、`cargo build`が行う処理とほぼ同等の概要を得るには`cargo tree -e normal,build`がかなり近く、`cargo test`が行う処理とほぼ同等の概要を得るには`cargo tree`がかなり近くなります。ただし、コンパイルは複雑で多くの異なる要因に依存するため、Cargoが実際にビルドするものと完全に同等であることは保証されません。

フィーチャーの統合について詳しくは、こちらの[専用のセクション](../reference/features.html#feature-unification)を参照してください。

## オプション {#options}

### ツリーオプション {#tree-options}

<dl>

<dt class="option-term" id="option-cargo-tree--i"><a class="option-anchor" href="#option-cargo-tree--i"><code>-i</code> <em>spec</em></a></dt>
<dt class="option-term" id="option-cargo-tree---invert"><a class="option-anchor" href="#option-cargo-tree---invert"><code>--invert</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>指定したパッケージの逆依存関係を表示します。このフラグはツリーを反転させ、指定したパッケージに依存しているパッケージを表示します。</p>
<p>ワークスペース内では、デフォルトでは、現在のディレクトリにあるワークスペースメンバーのツリー内におけるパッケージの逆依存関係のみが表示されることに注意してください。<code>--workspace</code>フラグを使用すると、ワークスペース全体にわたるパッケージの逆依存関係を表示するよう拡張できます。<code>-p</code>フラグを使用すると、<code>-p</code>に指定したパッケージのサブツリー内でのみパッケージの逆依存関係を表示できます。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---prune"><a class="option-anchor" href="#option-cargo-tree---prune"><code>--prune</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>指定したパッケージを依存関係ツリーの表示から除外します。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---depth"><a class="option-anchor" href="#option-cargo-tree---depth"><code>--depth</code> <em>depth</em></a></dt>
<dd class="option-desc"><p>依存関係ツリーの最大表示深度。例えば、深度1では直接の依存関係が表示されます。</p>
<p>指定された値が<code>workspace</code>の場合は、代わりに現在のワークスペースのメンバーである依存関係のみを表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---no-dedupe"><a class="option-anchor" href="#option-cargo-tree---no-dedupe"><code>--no-dedupe</code></a></dt>
<dd class="option-desc"><p>繰り返し出現する依存関係の重複排除を行いません。通常、あるパッケージの依存関係がすでに表示されている場合、それ以降の出現ではその依存関係は再表示されず、すでに表示されたことを示す<code>(*)</code>が付きます。このフラグを指定すると、それらの重複が繰り返し表示されます。</p>
</dd>


<dt class="option-term" id="option-cargo-tree--d"><a class="option-anchor" href="#option-cargo-tree--d"><code>-d</code></a></dt>
<dt class="option-term" id="option-cargo-tree---duplicates"><a class="option-anchor" href="#option-cargo-tree---duplicates"><code>--duplicates</code></a></dt>
<dd class="option-desc"><p>複数のバージョンで存在する依存関係のみを表示します（<code>--invert</code>を暗黙的に指定します）。<code>-p</code>フラグと併用した場合、指定したパッケージのサブツリー内の重複のみを表示します。</p>
<p>同じパッケージを複数回ビルドするのを避けることは、ビルド時間や実行ファイルのサイズの面で有益です。このフラグは問題のあるパッケージを特定するのに役立ちます。その後、古いバージョンの重複に依存しているパッケージを新しいバージョンに更新できるかを調査し、1つのインスタンスだけがビルドされるようにできます。</p>
</dd>


<dt class="option-term" id="option-cargo-tree--e"><a class="option-anchor" href="#option-cargo-tree--e"><code>-e</code> <em>kinds</em></a></dt>
<dt class="option-term" id="option-cargo-tree---edges"><a class="option-anchor" href="#option-cargo-tree---edges"><code>--edges</code> <em>kinds</em></a></dt>
<dd class="option-desc"><p>表示する依存関係の種類。カンマ区切りの値のリストを受け取ります。</p>
<ul>
<li><code>all</code> — すべての種類のエッジを表示します。</li>
<li><code>normal</code> — 通常の依存関係を表示します。</li>
<li><code>build</code> — ビルド依存関係を表示します。</li>
<li><code>dev</code> — 開発用依存関係を表示します。</li>
<li><code>features</code> — 各依存関係によって有効にされたフィーチャーを表示します。指定された種類がこれだけの場合は、他の依存関係の種類も自動的に含めます。</li>
<li><code>no-normal</code> — 通常の依存関係を含めません。</li>
<li><code>no-build</code> — ビルド依存関係を含めません。</li>
<li><code>no-dev</code> — 開発用依存関係を含めません。</li>
<li><code>no-proc-macro</code> — 手続き型マクロの依存関係を含めません。</li>
</ul>
<p><code>normal</code>、<code>build</code>、<code>dev</code>、<code>all</code>の依存関係の種類は、<code>no-normal</code>、<code>no-build</code>、<code>no-dev</code>の依存関係の種類と混在させることはできません。</p>
<p>デフォルトは<code>normal,build,dev</code>です。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---target"><a class="option-anchor" href="#option-cargo-tree---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>指定した<a href="../appendix/glossary.html#target">ターゲットタプル</a>に一致する依存関係で絞り込みます。デフォルトはホストプラットフォームです。<em>すべての</em>ターゲットを含めるには値<code>all</code>を使用します。</p>
</dd>


</dl>

### ツリーの書式オプション {#tree-formatting-options}

<dl>

<dt class="option-term" id="option-cargo-tree---charset"><a class="option-anchor" href="#option-cargo-tree---charset"><code>--charset</code> <em>charset</em></a></dt>
<dd class="option-desc"><p>ツリーに使用する文字セットを選択します。有効な値は「utf8」または「ascii」です。指定しない場合、Cargoが自動的に値を選択します。</p>
</dd>


<dt class="option-term" id="option-cargo-tree--f"><a class="option-anchor" href="#option-cargo-tree--f"><code>-f</code> <em>format</em></a></dt>
<dt class="option-term" id="option-cargo-tree---format"><a class="option-anchor" href="#option-cargo-tree---format"><code>--format</code> <em>format</em></a></dt>
<dd class="option-desc"><p>各パッケージの書式文字列を設定します。デフォルトは「{p}」です。</p>
<p>これは各パッケージの表示に使用される任意の文字列です。以下の文字列は対応する値に置き換えられます。</p>
<ul>
<li><code>{p}</code>, <code>{package}</code> — パッケージ名。</li>
<li><code>{l}</code>, <code>{license}</code> — パッケージのライセンス。</li>
<li><code>{r}</code>, <code>{repository}</code> — パッケージのリポジトリURL。</li>
<li><code>{f}</code>, <code>{features}</code> — 有効になっているパッケージのフィーチャーのカンマ区切りリスト。</li>
<li><code>{lib}</code> — <code>use</code>文で使用される、パッケージのライブラリの名前。</li>
</ul>
</dd>


<dt class="option-term" id="option-cargo-tree---prefix"><a class="option-anchor" href="#option-cargo-tree---prefix"><code>--prefix</code> <em>prefix</em></a></dt>
<dd class="option-desc"><p>各行の表示方法を設定します。<em>prefix</em>の値は次のいずれかです。</p>
<ul>
<li><code>indent</code>（デフォルト） — 各行をツリーとしてインデントして表示します。</li>
<li><code>depth</code> — 各エントリの前に数値の深さを表示したリストとして表示します。</li>
<li><code>none</code> — フラットなリストとして表示します。</li>
</ul>
</dd>


</dl>

### パッケージの選択 {#package-selection}

デフォルトでは、パッケージ選択オプションが指定されていない場合、選択されるパッケージは選択されたマニフェストファイル（`--manifest-path`が指定されていない場合は現在の作業ディレクトリに基づく）によって決まります。マニフェストがワークスペースのルートである場合はワークスペースのデフォルトメンバーが選択され、そうでない場合はマニフェストで定義されたパッケージのみが選択されます。

ワークスペースのデフォルトメンバーは、ルートマニフェストの`workspace.default-members`キーで明示的に設定できます。これが設定されていない場合、仮想ワークスペースではすべてのワークスペースメンバーが含まれ（`--workspace`を渡すのと同等）、仮想でないワークスペースではルートクレート自体のみが含まれます。

<dl>

<dt class="option-term" id="option-cargo-tree--p"><a class="option-anchor" href="#option-cargo-tree--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-tree---package"><a class="option-anchor" href="#option-cargo-tree---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージのみを表示します。SPECの形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの一般的なUnixのglobパターンをサポートします。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開してしまうのを避けるため、各パターンをシングルクォートまたはダブルクォートで囲む必要があります。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---workspace"><a class="option-anchor" href="#option-cargo-tree---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>ワークスペース内のすべてのメンバーを表示します。</p>
</dd>



<dt class="option-term" id="option-cargo-tree---exclude"><a class="option-anchor" href="#option-cargo-tree---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージを除外します。<code>--workspace</code>フラグと組み合わせて使用する必要があります。このフラグは複数回指定でき、<code>*</code>、<code>?</code>、<code>[]</code>などの一般的なUnixのglobパターンをサポートします。ただし、Cargoが処理する前にシェルが誤ってglobパターンを展開してしまうのを避けるため、各パターンをシングルクォートまたはダブルクォートで囲む必要があります。</p>
</dd>


</dl>

### マニフェストオプション {#manifest-options}

<dl>

<dt class="option-term" id="option-cargo-tree---manifest-path"><a class="option-anchor" href="#option-cargo-tree---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパス。デフォルトでは、Cargoは現在のディレクトリまたはいずれかの親ディレクトリで<code>Cargo.toml</code>ファイルを探します。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---locked"><a class="option-anchor" href="#option-cargo-tree---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使われることを保証します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します。</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係解決により、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定論的なビルドが求められる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---offline"><a class="option-anchor" href="#option-cargo-tree---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>いかなる理由でもCargoがネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要でネットワークが利用できないときにエラーで停止します。このフラグを指定すると、Cargoは可能であればネットワークなしで処理を進めようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係解決になる可能性があることに注意してください。ローカルのインデックスのコピーにより新しいバージョンがあることが示されている場合でも、Cargoはローカルにダウンロード済みのクレートのみを使用します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---frozen"><a class="option-anchor" href="#option-cargo-tree---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで`default`フィーチャーが有効になります。

詳しくは[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)を参照してください。

<dl>

<dt class="option-term" id="option-cargo-tree--F"><a class="option-anchor" href="#option-cargo-tree--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-tree---features"><a class="option-anchor" href="#option-cargo-tree---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーの、スペースまたはカンマ区切りのリスト。ワークスペースメンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。このフラグは複数回指定でき、指定されたすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---all-features"><a class="option-anchor" href="#option-cargo-tree---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージで利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---no-default-features"><a class="option-anchor" href="#option-cargo-tree---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>

<dt class="option-term" id="option-cargo-tree--v"><a class="option-anchor" href="#option-cargo-tree--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-tree---verbose"><a class="option-anchor" href="#option-cargo-tree---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加の出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-tree--q"><a class="option-anchor" href="#option-cargo-tree--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-tree---quiet"><a class="option-anchor" href="#option-cargo-tree---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---color"><a class="option-anchor" href="#option-cargo-tree---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値は次のとおりです。</p>
<ul>
<li><code>auto</code>（デフォルト）：端末でカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>：常にカラーで表示します。</li>
<li><code>never</code>：カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-tree-+toolchain"><a class="option-anchor" href="#option-cargo-tree-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-tree---config"><a class="option-anchor" href="#option-cargo-tree---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-tree--C"><a class="option-anchor" href="#option-cargo-tree--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、例えば<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名より前に指定する必要があります。例：<code>cargo -C path/to/my-project build</code></p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-tree--h"><a class="option-anchor" href="#option-cargo-tree--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-tree---help"><a class="option-anchor" href="#option-cargo-tree---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-tree--Z"><a class="option-anchor" href="#option-cargo-tree--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`：Cargoが成功しました。
* `101`：Cargoが完了できませんでした。

## 例 {#examples}

1. 現在のディレクトリにあるパッケージのツリーを表示する：

       cargo tree

2. `syn`パッケージに依存しているすべてのパッケージを表示する：

       cargo tree -i syn

3. 各パッケージで有効になっているフィーチャーを表示する：

       cargo tree --format "{p} {f}"

4. 複数回ビルドされるすべてのパッケージを表示する。これは、semver非互換の複数のバージョン（1.0.0と2.0.0など）がツリーに現れる場合に起こり得ます。

       cargo tree -d

5. `syn`パッケージでフィーチャーが有効になっている理由を説明する：

       cargo tree -e features -i syn

   `-e features`フラグはフィーチャーを表示するために使用されます。`-i`フラグはグラフを反転させ、`syn`に依存しているパッケージを表示するために使用されます。これにより表示される内容の例：

   ```
   syn v1.0.17
   ├── syn feature "clone-impls"
   │   └── syn feature "default"
   │       └── rustversion v1.0.2
   │           └── rustversion feature "default"
   │               └── myproject v0.1.0 (/myproject)
   │                   └── myproject feature "default" (command-line)
   ├── syn feature "default" (*)
   ├── syn feature "derive"
   │   └── syn feature "default" (*)
   ├── syn feature "full"
   │   └── rustversion v1.0.2 (*)
   ├── syn feature "parsing"
   │   └── syn feature "default" (*)
   ├── syn feature "printing"
   │   └── syn feature "default" (*)
   ├── syn feature "proc-macro"
   │   └── syn feature "default" (*)
   └── syn feature "quote"
       ├── syn feature "printing" (*)
       └── syn feature "proc-macro" (*)
   ```

   このグラフを読むには、各フィーチャーについてルートからの連鎖をたどると、それが含まれている理由がわかります。例えば、「full」フィーチャーは`rustversion`クレートによって追加されており、このクレートは（デフォルトのフィーチャー付きで）`myproject`から含まれていて、`myproject`はコマンドラインで選択されたパッケージです。その他の`syn`のフィーチャーはすべて「default」フィーチャーによって追加されています（「quote」は「printing」と「proc-macro」によって追加されており、これらはどちらもデフォルトのフィーチャーです）。

   重複排除された`(*)`のエントリを相互参照するのが難しい場合は、`--no-dedupe`フラグを付けて完全な出力を得てみてください。

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-metadata(1)](cargo-metadata.html)
