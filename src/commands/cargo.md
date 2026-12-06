# cargo(1)

## 名前 {#name}

cargo --- Rustのパッケージマネージャー

## 書式 {#synopsis}

`cargo` [_options_] _command_ [_args_]\
`cargo` [_options_] `--version`\
`cargo` [_options_] `--list`\
`cargo` [_options_] `--help`\
`cargo` [_options_] `--explain` _code_

## 説明 {#description}

このプログラムはRust言語のパッケージマネージャー兼ビルドツールであり、
<https://rust-lang.org>で入手できます。

*command*には次のいずれかを指定できます:
- 組み込みコマンド（下記参照）
- [エイリアス][aliases]
- [外部ツール][external tools]

[aliases]: ../reference/config.html#alias
[external tools]: ../reference/external-tools.html#custom-subcommands

## コマンド {#commands}

### ビルドコマンド {#build-commands}

[cargo-bench(1)](cargo-bench.html)\
&nbsp;&nbsp;&nbsp;&nbsp;パッケージのベンチマークを実行します。

[cargo-build(1)](cargo-build.html)\
&nbsp;&nbsp;&nbsp;&nbsp;パッケージをコンパイルします。

[cargo-check(1)](cargo-check.html)\
&nbsp;&nbsp;&nbsp;&nbsp;ローカルパッケージとそのすべての依存関係にエラーがないかチェックします。

[cargo-clean(1)](cargo-clean.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Cargoが過去に生成した成果物を削除します。

[cargo-doc(1)](cargo-doc.html)\
&nbsp;&nbsp;&nbsp;&nbsp;パッケージのドキュメントをビルドします。

[cargo-fetch(1)](cargo-fetch.html)\
&nbsp;&nbsp;&nbsp;&nbsp;パッケージの依存関係をネットワークから取得します。

[cargo-fix(1)](cargo-fix.html)\
&nbsp;&nbsp;&nbsp;&nbsp;rustcが報告したリント警告を自動的に修正します。

[cargo-run(1)](cargo-run.html)\
&nbsp;&nbsp;&nbsp;&nbsp;ローカルパッケージのバイナリまたはサンプルを実行します。

[cargo-rustc(1)](cargo-rustc.html)\
&nbsp;&nbsp;&nbsp;&nbsp;パッケージをコンパイルし、コンパイラに追加のオプションを渡します。

[cargo-rustdoc(1)](cargo-rustdoc.html)\
&nbsp;&nbsp;&nbsp;&nbsp;指定したカスタムフラグを使用して、パッケージのドキュメントをビルドします。

[cargo-test(1)](cargo-test.html)\
&nbsp;&nbsp;&nbsp;&nbsp;パッケージのユニットテストと統合テストを実行します。

### マニフェストコマンド {#manifest-commands}

[cargo-add(1)](cargo-add.html)\
&nbsp;&nbsp;&nbsp;&nbsp;`Cargo.toml`マニフェストファイルに依存関係を追加します。

[cargo-generate-lockfile(1)](cargo-generate-lockfile.html)\
&nbsp;&nbsp;&nbsp;&nbsp;プロジェクトの`Cargo.lock`を生成します。

[cargo-info(1)](cargo-info.html)\
&nbsp;&nbsp;&nbsp;&nbsp;レジストリ内のパッケージに関する情報を表示します。デフォルトのレジストリはcrates.ioです。

[cargo-locate-project(1)](cargo-locate-project.html)\
&nbsp;&nbsp;&nbsp;&nbsp;`Cargo.toml`ファイルの場所をJSON形式で出力します。

[cargo-metadata(1)](cargo-metadata.html)\
&nbsp;&nbsp;&nbsp;&nbsp;パッケージの解決済みの依存関係を機械可読な形式で出力します。

[cargo-pkgid(1)](cargo-pkgid.html)\
&nbsp;&nbsp;&nbsp;&nbsp;完全修飾されたパッケージ仕様を出力します。

[cargo-remove(1)](cargo-remove.html)\
&nbsp;&nbsp;&nbsp;&nbsp;`Cargo.toml`マニフェストファイルから依存関係を削除します。

[cargo-tree(1)](cargo-tree.html)\
&nbsp;&nbsp;&nbsp;&nbsp;依存関係グラフをツリー形式で可視化して表示します。

[cargo-update(1)](cargo-update.html)\
&nbsp;&nbsp;&nbsp;&nbsp;ローカルのロックファイルに記録されている依存関係を更新します。

[cargo-vendor(1)](cargo-vendor.html)\
&nbsp;&nbsp;&nbsp;&nbsp;すべての依存関係をローカルにベンダリングします。
<!-- 翻訳者注: 原文は"Vendor all dependencies locally."です。"vendor"は、依存関係のソースコードをローカルにコピーして同梱することを指します。 -->

### パッケージコマンド {#package-commands}

[cargo-init(1)](cargo-init.html)\
&nbsp;&nbsp;&nbsp;&nbsp;既存のディレクトリに新しいCargoパッケージを作成します。

[cargo-install(1)](cargo-install.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Rustのバイナリをビルドしてインストールします。

[cargo-new(1)](cargo-new.html)\
&nbsp;&nbsp;&nbsp;&nbsp;新しいCargoパッケージを作成します。

[cargo-search(1)](cargo-search.html)\
&nbsp;&nbsp;&nbsp;&nbsp;crates.ioでパッケージを検索します。

[cargo-uninstall(1)](cargo-uninstall.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Rustのバイナリを削除します。

### 公開コマンド {#publishing-commands}

[cargo-login(1)](cargo-login.html)\
&nbsp;&nbsp;&nbsp;&nbsp;レジストリのAPIトークンをローカルに保存します。

[cargo-logout(1)](cargo-logout.html)\
&nbsp;&nbsp;&nbsp;&nbsp;レジストリのAPIトークンをローカルから削除します。

[cargo-owner(1)](cargo-owner.html)\
&nbsp;&nbsp;&nbsp;&nbsp;レジストリ上のクレートのオーナーを管理します。

[cargo-package(1)](cargo-package.html)\
&nbsp;&nbsp;&nbsp;&nbsp;ローカルパッケージを配布可能なtarballにまとめます。

[cargo-publish(1)](cargo-publish.html)\
&nbsp;&nbsp;&nbsp;&nbsp;パッケージをレジストリにアップロードします。

[cargo-yank(1)](cargo-yank.html)\
&nbsp;&nbsp;&nbsp;&nbsp;プッシュ済みのクレートをインデックスから削除します。

### レポートコマンド {#report-commands}

[cargo-report(1)](cargo-report.html)\
&nbsp;&nbsp;&nbsp;&nbsp;さまざまな種類のレポートを生成して表示します。

[cargo-report-future-incompatibilities(1)](cargo-report-future-incompatibilities.html)\
&nbsp;&nbsp;&nbsp;&nbsp;将来コンパイルできなくなるクレートを報告します。

### 一般コマンド {#general-commands}

[cargo-help(1)](cargo-help.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Cargoのヘルプ情報を表示します。

[cargo-version(1)](cargo-version.html)\
&nbsp;&nbsp;&nbsp;&nbsp;バージョン情報を表示します。

## オプション {#options}

### 特殊オプション {#special-options}

<dl>

<dt class="option-term" id="option-cargo--V"><a class="option-anchor" href="#option-cargo--V"><code>-V</code></a></dt>
<dt class="option-term" id="option-cargo---version"><a class="option-anchor" href="#option-cargo---version"><code>--version</code></a></dt>
<dd class="option-desc"><p>バージョン情報を表示して終了します。<code>--verbose</code>と併用すると、追加の
情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo---list"><a class="option-anchor" href="#option-cargo---list"><code>--list</code></a></dt>
<dd class="option-desc"><p>インストールされているすべてのCargoサブコマンドを一覧表示します。<code>--verbose</code>と併用すると、追加の
情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo---explain"><a class="option-anchor" href="#option-cargo---explain"><code>--explain</code> <em>code</em></a></dt>
<dd class="option-desc"><p><code>rustc --explain CODE</code>を実行し、エラーメッセージの詳細な説明を
表示します（例: <code>E0004</code>）。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>

<dt class="option-term" id="option-cargo--v"><a class="option-anchor" href="#option-cargo--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo---verbose"><a class="option-anchor" href="#option-cargo---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると「非常に詳細な」出力になり、
依存関係の警告やビルドスクリプトの出力などの追加の出力が含まれます。
<code>term.verbose</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo--q"><a class="option-anchor" href="#option-cargo--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo---quiet"><a class="option-anchor" href="#option-cargo---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。
<code>term.quiet</code>の
<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo---color"><a class="option-anchor" href="#option-cargo---color"><code>--color</code> <em>when</em></a></dt>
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


</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo---locked"><a class="option-anchor" href="#option-cargo---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo---offline"><a class="option-anchor" href="#option-cargo---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo---frozen"><a class="option-anchor" href="#option-cargo---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同等です。</p>
</dd>

</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-+toolchain"><a class="option-anchor" href="#option-cargo-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされており、<code>cargo</code>の最初の引数が
<code>+</code>で始まる場合、rustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として
解釈されます。
ツールチェーンのオーバーライドの仕組みについて詳しくは、
<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を
参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo---config"><a class="option-anchor" href="#option-cargo---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文、
または追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。
詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo--C"><a class="option-anchor" href="#option-cargo--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、カレントワーキングディレクトリを変更します。これは、
Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、
<code>.cargo/config.toml</code>を検出するために検索されるディレクトリなどに影響します。このオプションは
コマンド名の前に指定する必要があります。例: <code>cargo -C path/to/my-project build</code>。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightly
チャンネル</a>でのみ利用でき、
有効にするには<code>-Z unstable-options</code>フラグが必要です
（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo--h"><a class="option-anchor" href="#option-cargo--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo---help"><a class="option-anchor" href="#option-cargo---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo--Z"><a class="option-anchor" href="#option-cargo--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly限定の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、
[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`: Cargoが成功しました。
* `101`: Cargoが完了できませんでした。

## ファイル {#files}

`~/.cargo/`\
&nbsp;&nbsp;&nbsp;&nbsp;Cargoの「ホーム」ディレクトリのデフォルトの場所で、
さまざまなファイルが保存されます。この場所は`CARGO_HOME`
環境変数で変更できます。

`$CARGO_HOME/bin/`\
&nbsp;&nbsp;&nbsp;&nbsp;[cargo-install(1)](cargo-install.html)でインストールされたバイナリはここに配置されます。
[rustup]を使用している場合は、Rustとともに配布される実行ファイルもここに配置されます。

`$CARGO_HOME/config.toml`\
&nbsp;&nbsp;&nbsp;&nbsp;グローバル設定ファイルです。設定ファイルについて詳しくは
[リファレンス](../reference/config.html)を参照してください。

`.cargo/config.toml`\
&nbsp;&nbsp;&nbsp;&nbsp;Cargoは、カレントディレクトリとそのすべての親ディレクトリで
`.cargo/config.toml`という名前のファイルを自動的に検索します。
これらの設定ファイルはグローバル設定ファイルとマージされます。

`$CARGO_HOME/credentials.toml`\
&nbsp;&nbsp;&nbsp;&nbsp;レジストリにログインするための非公開の認証情報です。

`$CARGO_HOME/registry/`\
&nbsp;&nbsp;&nbsp;&nbsp;このディレクトリには、レジストリインデックスのキャッシュされたダウンロードと、
ダウンロードされた依存関係が格納されます。

`$CARGO_HOME/git/`\
&nbsp;&nbsp;&nbsp;&nbsp;このディレクトリには、git依存関係のキャッシュされたダウンロードが格納されます。

`$CARGO_HOME`ディレクトリの内部構造はまだ安定しておらず、
変更される可能性があることに注意してください。

[rustup]: https://rust-lang.github.io/rustup/

## 例 {#examples}

1. ローカルパッケージとそのすべての依存関係をビルドする:

       cargo build

2. 最適化を有効にしてパッケージをビルドする:

       cargo build --release

3. クロスコンパイルのターゲット向けにテストを実行する:

       cargo test --target i686-unknown-linux-gnu

4. 実行ファイルをビルドする新しいパッケージを作成する:

       cargo new foobar

5. カレントディレクトリにパッケージを作成する:

       mkdir foo && cd foo
       cargo init .

6. コマンドのオプションと使い方を確認する:

       cargo help clean

## バグ {#bugs}

問題については<https://github.com/rust-lang/cargo/issues>を参照してください。

## 関連項目 {#see-also}

[rustc(1)](https://doc.rust-lang.org/rustc/index.html), [rustdoc(1)](https://doc.rust-lang.org/rustdoc/index.html)
