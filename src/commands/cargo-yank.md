# cargo-yank(1)

## 名前 {#name}

cargo-yank --- プッシュされたクレートをインデックスから削除する

<!-- 翻訳者コメント：「yank」は本来「ぐいと引き抜く」という意味の英語で、Cargoでは公開済みバージョンをインデックス上で使用不可にする操作を指します。本文では「ヤンク」と表記しています。 -->

## 書式 {#synopsis}

`cargo yank` [_options_] _crate_@_version_\
`cargo yank` [_options_] `--version` _version_ [_crate_]

## 説明 {#description}

yankコマンドは、以前に公開されたクレートのバージョンをサーバーのインデックスから削除します。このコマンドはデータを削除するものではなく、クレートは引き続きレジストリのダウンロードリンクからダウンロードできます。

Cargoは、既存のロックファイルがない新規のプロジェクトやチェックアウトではヤンクされたバージョンを使用せず、互換性のあるバージョンがなくなった場合にはエラーを生成します。

このコマンドを使用するには、`--token`オプションまたは[cargo-login(1)](cargo-login.html)を使用して認証されている必要があります。

クレート名が指定されていない場合は、現在のディレクトリのパッケージ名を使用します。

### yankの仕組み {#how-yank-works}

例えば、`foo`クレートがバージョン`1.5.0`を公開し、別のクレート`bar`がバージョン`foo = "1.5"`への依存関係を宣言したとします。その後、`foo`がsemver互換ではない新しいバージョン`2.0.0`をリリースし、`1.5.0`に重大な問題を発見しました。`1.5.0`がヤンクされると、既存のロックファイルがない新規のプロジェクトやチェックアウトでは、`1.5`に依存しているクレート`bar`を使用できなくなります。

この場合、`foo`のメンテナーは、`1.5.0`をヤンクする前に、まず`1.5.1`のようなsemver互換のバージョンを公開すべきです。そうすれば、`bar`および`bar`に依存するすべてのプロジェクトは引き続き動作します。

別の例として、公開済みバージョン`1.5.0`、`1.5.1`、`1.5.2`、`2.0.0`、`3.0.0`を持つクレート`bar`を考えます。次の表は、あるリリースがヤンクされた後、ロックファイルがない状態で、さまざまなSemVer要件に対してCargoが使用できるバージョンを示しています。

| ヤンクされたバージョン / SemVer要件 | `bar = "1.5.0"`                         | `bar = "=1.5.0"` | `bar = "2.0.0"`  |
|-------------------------------------|-----------------------------------------|------------------|------------------|
| `1.5.0`                             | `1.5.1`または`1.5.2`のいずれかを使用 | **エラーを返す** | `2.0.0`を使用 |
| `1.5.1`                             | `1.5.0`または`1.5.2`のいずれかを使用 | `1.5.0`を使用 | `2.0.0`を使用 |
| `2.0.0`                             | `1.5.0`、`1.5.1`、`1.5.2`のいずれかを使用 | `1.5.0`を使用 | **エラーを返す** |

### yankすべき場合 {#when-to-yank}

クレートをヤンクするのは、例えば誤った公開、意図しないSemVerの破壊的変更、著しく壊れていて使用できないクレートなど、例外的な状況に限るべきです。セキュリティ脆弱性の場合は、通常[RustSec]のほうが、ユーザーに通知してアップグレードを促すための混乱の少ない手段であり、脆弱性の影響を受けるかどうかにかかわらず下流に重大な混乱が生じる可能性を回避できます。

一般的なワークフローは、semver互換のバージョンをすでに公開した上でクレートをヤンクし、依存するクレートがコンパイルできなくなる可能性を減らすことです。

公開されたクレートの著作権、ライセンス、または個人データの問題に対処する場合、単にヤンクするだけでは不十分な場合があります。そのような場合は、使用したレジストリのメンテナーに連絡してください。crates.ioの場合は、その[ポリシー][policies]を参照し、<help@crates.io>に連絡してください。

認証情報が漏洩した場合、推奨される対応は直ちにそれを無効化することです。クレートが公開されてしまうと、漏洩した認証情報がコピーされたかどうかを判断することは不可能です。ヤンクは、依存関係の解決時にCargoがデフォルトでこのバージョンを選択するのを防ぐだけです。既存のロックファイルや直接のダウンロードには影響しないため、ヤンクしても漏洩した認証情報がさらに拡散するのを止めることはできません。

[RustSec]: https://rustsec.org/
[policies]: https://crates.io/policies

## オプション {#options}

### yankオプション {#yank-options}

<dl>

<dt class="option-term" id="option-cargo-yank---vers"><a class="option-anchor" href="#option-cargo-yank---vers"><code>--vers</code> <em>version</em></a></dt>
<dt class="option-term" id="option-cargo-yank---version"><a class="option-anchor" href="#option-cargo-yank---version"><code>--version</code> <em>version</em></a></dt>
<dd class="option-desc"><p>ヤンクする、またはヤンクを取り消すバージョン。</p>
</dd>


<dt class="option-term" id="option-cargo-yank---undo"><a class="option-anchor" href="#option-cargo-yank---undo"><code>--undo</code></a></dt>
<dd class="option-desc"><p>ヤンクを取り消し、バージョンをインデックスに戻します。</p>
</dd>


<dt class="option-term" id="option-cargo-yank---token"><a class="option-anchor" href="#option-cargo-yank---token"><code>--token</code> <em>token</em></a></dt>
<dd class="option-desc"><p>認証時に使用するAPIトークン。これは、認証情報ファイル（<a href="cargo-login.html">cargo-login(1)</a>によって作成される）に保存されたトークンをオーバーライドします。</p>
<p><a href="../reference/config.html">Cargoの設定</a>の環境変数を使用して、認証情報ファイルに保存されたトークンをオーバーライドできます。crates.ioのトークンは<code>CARGO_REGISTRY_TOKEN</code>環境変数で指定できます。その他のレジストリのトークンは、<code>CARGO_REGISTRIES_NAME_TOKEN</code>という形式の環境変数で指定できます。ここで<code>NAME</code>は、すべて大文字にしたレジストリの名前です。</p>
</dd>


<dt class="option-term" id="option-cargo-yank---index"><a class="option-anchor" href="#option-cargo-yank---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>使用するレジストリインデックスのURL。</p>
</dd>


<dt class="option-term" id="option-cargo-yank---registry"><a class="option-anchor" href="#option-cargo-yank---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>使用するレジストリの名前。レジストリ名は<a href="../reference/config.html">Cargoの設定ファイル</a>で定義されます。指定しない場合はデフォルトのレジストリが使用されます。これは<code>registry.default</code>設定キーで定義され、そのデフォルトは<code>crates-io</code>です。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>

<dt class="option-term" id="option-cargo-yank--v"><a class="option-anchor" href="#option-cargo-yank--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-yank---verbose"><a class="option-anchor" href="#option-cargo-yank---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加の出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-yank--q"><a class="option-anchor" href="#option-cargo-yank--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-yank---quiet"><a class="option-anchor" href="#option-cargo-yank---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを表示しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>で指定することもできます。</p>
</dd>


<dt class="option-term" id="option-cargo-yank---color"><a class="option-anchor" href="#option-cargo-yank---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-yank-+toolchain"><a class="option-anchor" href="#option-cargo-yank-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みについて詳しくは、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-yank---config"><a class="option-anchor" href="#option-cargo-yank---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値をオーバーライドします。引数は<code>KEY=VALUE</code>のTOML構文で指定するか、追加の設定ファイルへのパスとして指定します。このフラグは複数回指定できます。詳しくは<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-yank--C"><a class="option-anchor" href="#option-cargo-yank--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、例えば<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションはコマンド名より前に指定する必要があります。例：<code>cargo -C path/to/my-project build</code></p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-yank--h"><a class="option-anchor" href="#option-cargo-yank--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-yank---help"><a class="option-anchor" href="#option-cargo-yank---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-yank--Z"><a class="option-anchor" href="#option-cargo-yank--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Cargoの不安定な（nightly専用の）フラグです。詳しくは<code>cargo -Z help</code>を実行してください。</p>
</dd>


</dl>

## 環境 {#environment}

Cargoが読み取る環境変数の詳細については、[リファレンス](../reference/environment-variables.html)を参照してください。

## 終了ステータス {#exit-status}

* `0`：Cargoが成功しました。
* `101`：Cargoが完了できませんでした。

## 例 {#examples}

1. インデックスからクレートをヤンクする：

       cargo yank foo@1.0.7

## 関連項目 {#see-also}
[cargo(1)](cargo.html), [cargo-login(1)](cargo-login.html), [cargo-publish(1)](cargo-publish.html)
