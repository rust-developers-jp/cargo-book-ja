# cargo-update(1)

## 名前 {#name}

cargo-update --- ローカルのロックファイルに記録された依存関係を更新する

## 書式 {#synopsis}

`cargo update` [_options_] _spec_

## 説明 {#description}

このコマンドは、`Cargo.lock`ファイル内の依存関係を最新のバージョンに更新します。`Cargo.lock`ファイルが存在しない場合は、利用可能な最新のバージョンで作成されます。

## オプション {#options}

### 更新オプション {#update-options}

<dl>

<dt class="option-term" id="option-cargo-update-spec…"><a class="option-anchor" href="#option-cargo-update-spec…"><em>spec</em>…</a></dt>
<dd class="option-desc"><p>指定したパッケージのみを更新します。このフラグは複数回指定できます。SPECの形式については<a href="cargo-pkgid.html">cargo-pkgid(1)</a>を参照してください。</p>
<p><em>spec</em>でパッケージが指定された場合、ロックファイルの保守的な更新が行われます。これは、SPECで指定された依存関係のみが更新されることを意味します。その推移的依存関係は、依存関係を更新しなければSPECを更新できない場合にのみ更新されます。その他のすべての依存関係は、現在記録されているバージョンにロックされたままになります。</p>
<p><em>spec</em>が指定されていない場合は、すべての依存関係が更新されます。</p>
</dd>


<dt class="option-term" id="option-cargo-update---recursive"><a class="option-anchor" href="#option-cargo-update---recursive"><code>--recursive</code></a></dt>
<dd class="option-desc"><p><em>spec</em>と併用した場合、<em>spec</em>の依存関係も強制的に更新されます。<code>--precise</code>とは併用できません。</p>
</dd>


<dt class="option-term" id="option-cargo-update---precise"><a class="option-anchor" href="#option-cargo-update---precise"><code>--precise</code> <em>precise</em></a></dt>
<dd class="option-desc"><p><em>spec</em>と併用した場合、パッケージに設定する特定のバージョン番号を指定できます。パッケージがgitリポジトリから取得されている場合、これはgitのリビジョン（SHAハッシュやタグなど）にすることができます。</p>
<p>推奨されませんが、ヤンクされたバージョンのパッケージを指定することもできます。可能な場合は、ヤンクされていない他のSemVer互換のバージョンを試すか、パッケージのメンテナーに助けを求めてください。</p>
<p><code>Cargo.toml</code>のバージョン要件にプレリリース識別子が含まれていない場合でも、互換性のある<code>pre-release</code>バージョンを指定することもできます（nightlyのみ）。</p>
</dd>


<dt class="option-term" id="option-cargo-update--w"><a class="option-anchor" href="#option-cargo-update--w"><code>-w</code></a></dt>
<dt class="option-term" id="option-cargo-update---workspace"><a class="option-anchor" href="#option-cargo-update---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>ワークスペースで定義されたパッケージのみの更新を試みます。その他のパッケージは、ロックファイルにまだ存在しない場合にのみ更新されます。このオプションは、<code>Cargo.toml</code>のバージョン番号を変更した後に<code>Cargo.lock</code>を更新する際に便利です。</p>
</dd>


<dt class="option-term" id="option-cargo-update---dry-run"><a class="option-anchor" href="#option-cargo-update---dry-run"><code>--dry-run</code></a></dt>
<dd class="option-desc"><p>何が更新されるかを表示しますが、実際にはロックファイルを書き込みません。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-update--v"><a class="option-anchor" href="#option-cargo-update--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-update---verbose"><a class="option-anchor" href="#option-cargo-update---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加の出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-update--q"><a class="option-anchor" href="#option-cargo-update--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-update---quiet"><a class="option-anchor" href="#option-cargo-update---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-update---color"><a class="option-anchor" href="#option-cargo-update---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値は次のとおりです。</p>
<ul>
<li><code>auto</code>（デフォルト）：端末でカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>：常にカラーで表示します。</li>
<li><code>never</code>：カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>

</dl>

### マニフェストオプション {#manifest-options}

<dl>

<dt class="option-term" id="option-cargo-update---manifest-path"><a class="option-anchor" href="#option-cargo-update---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパス。デフォルトでは、Cargoは現在のディレクトリまたはいずれかの親ディレクトリで<code>Cargo.toml</code>ファイルを探します。</p>
</dd>


<dt class="option-term" id="option-cargo-update---ignore-rust-version"><a class="option-anchor" href="#option-cargo-update---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>パッケージの<code>rust-version</code>指定を無視します。</p>
</dd>


<dt class="option-term" id="option-cargo-update---locked"><a class="option-anchor" href="#option-cargo-update---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使われることを保証します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します。</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係解決により、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定論的なビルドが求められる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-update---offline"><a class="option-anchor" href="#option-cargo-update---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>いかなる理由でもCargoがネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要でネットワークが利用できないときにエラーで停止します。このフラグを指定すると、Cargoは可能であればネットワークなしで処理を進めようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係解決になる可能性があることに注意してください。ローカルのインデックスのコピーにより新しいバージョンがあることが示されている場合でも、Cargoはローカルにダウンロード済みのクレートのみを使用します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-update---frozen"><a class="option-anchor" href="#option-cargo-update---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>



</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-update-+toolchain"><a class="option-anchor" href="#option-cargo-update-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-update---config"><a class="option-anchor" href="#option-cargo-update---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-update--C"><a class="option-anchor" href="#option-cargo-update--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、例えば<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名より前に指定する必要があります。例：<code>cargo -C path/to/my-project build</code></p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-update--h"><a class="option-anchor" href="#option-cargo-update--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-update---help"><a class="option-anchor" href="#option-cargo-update---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-update--Z"><a class="option-anchor" href="#option-cargo-update--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`：Cargoが成功しました。
* `101`：Cargoが完了できませんでした。

## 例 {#examples}

1. ロックファイル内のすべての依存関係を更新する：

       cargo update

2. 特定の依存関係のみを更新する：

       cargo update foo bar

3. 特定の依存関係を特定のバージョンに設定する：

       cargo update foo --precise 1.2.3

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-generate-lockfile(1)](cargo-generate-lockfile.html)
