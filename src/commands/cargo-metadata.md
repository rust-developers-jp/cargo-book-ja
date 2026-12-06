# cargo-metadata(1)

## 名前 {#name}

cargo-metadata --- 現在のパッケージに関する機械可読なメタデータ

## 書式 {#synopsis}

`cargo metadata` [_options_]

## 説明 {#description}

ワークスペースのメンバーと、現在のパッケージの解決済みの依存関係に関する情報を
含むJSONを標準出力に出力します。

出力形式は、Cargoの将来のバージョンで変更される可能性があります。コードを
将来にわたって使えるようにし、出力が期待どおりの形式であることを保証するために、
`--format-version`フラグを含めることをお勧めします。期待される内容の詳細については、
[「互換性」](#compatibility)を参照してください。

メタデータを読み取るためのRust APIについては、[cargo_metadataクレート](https://crates.io/crates/cargo_metadata)
を参照してください。

## 出力形式 {#output-format}

### 互換性 {#compatibility}

同じ出力形式バージョン内では、いくつかの場合を除いて互換性が維持されます。
以下は、非互換とは見なされない変更の網羅的ではないリストです:

* **新しいフィールドの追加** — 必要に応じて新しいフィールドが追加されます。これを
  留保しておくことで、形式バージョンを頻繁に上げることなくCargoを進化させることができます。
* **列挙型のようなフィールドへの新しい値の追加** — 新しいフィールドの追加と同様です。
  メタデータが停滞することなく進化し続けられるようにします。
* **不透明な表現の変更** — 一部のフィールドの内部表現は実装の詳細です。
  たとえば、「Source ID」に関連するフィールドは、パッケージやソースを区別するための
  不透明な識別子として扱われます。特に明記されていない限り、利用者はそれらの表現に
  依存すべきではありません。

### JSONの形式 {#json-format}

JSON出力の形式は次のとおりです:

```javascript
{
    /* ワークスペース内のすべてのパッケージの配列。
       --no-depsが使用されていない限り、フィーチャーで有効化されたすべての依存関係も含まれます。
    */
    "packages": [
        {
            /* パッケージの名前。 */
            "name": "my-package",
            /* パッケージのバージョン。 */
            "version": "0.1.0",
            /* ドキュメント内でパッケージを参照するため、および多くのコマンドの
               `--package`引数として使用するためのパッケージID
            */
            "id": "file:///path/to/my-package#0.1.0",
            /* マニフェストのlicenseの値、またはnull。 */
            "license": "MIT/Apache-2.0",
            /* マニフェストのlicense-fileの値、またはnull。 */
            "license_file": "LICENSE",
            /* マニフェストのdescriptionの値、またはnull。 */
            "description": "Package description.",
            /* パッケージのソースID。パッケージの取得元を表す「不透明な」
               識別子です。安定性の保証については、上記の「互換性」を
               参照してください。

               パス依存関係とワークスペースメンバーの場合はnullです。

               その他の依存関係の場合は、次の形式の文字列です:
               - レジストリベースの依存関係の場合は"registry+URL"。
                 例: "registry+https://github.com/rust-lang/crates.io-index"
               - gitベースの依存関係の場合は"git+URL"。
                 例: "git+https://github.com/rust-lang/cargo?rev=5e85ba14aaa20f8133863373404cb0af69eeef2c#5e85ba14aaa20f8133863373404cb0af69eeef2c"
               - スパースレジストリからの依存関係の場合は"sparse+URL"
                 例: "sparse+https://my-sparse-registry.org"

               `+`の後の値は明示的に定義されておらず、Cargoのバージョン間で
               変更される可能性があり、設定ファイル内のレジストリ定義など、
               他のものと直接対応しない場合があります。将来、異なる`+`
               接頭辞付きの識別子を持つ新しいソースの種類が追加される可能性があります。
            */
            "source": null,
            /* パッケージのマニフェストで宣言された依存関係の配列。 */
            "dependencies": [
                {
                    /* 依存関係の名前。 */
                    "name": "bitflags",
                    /* 依存関係のソースID。nullの場合があります。パッケージの
                       sourceの説明を参照してください。
                    */
                    "source": "registry+https://github.com/rust-lang/crates.io-index",
                    /* 依存関係のバージョン要件。
                       バージョン要件のない依存関係の値は"*"です。
                    */
                    "req": "^1.0",
                    /* 依存関係の種類。
                       "dev"、"build"、または通常の依存関係の場合はnull。
                    */
                    "kind": null,
                    /* 依存関係の名前が変更されている場合、依存関係の新しい名前を
                       表す文字列。名前が変更されていない場合はnull。
                    */
                    "rename": null,
                    /* これがオプションの依存関係かどうかを表す真偽値。 */
                    "optional": false,
                    /* デフォルトフィーチャーが有効かどうかを表す真偽値。 */
                    "uses_default_features": true,
                    /* 有効化されたフィーチャーの配列。 */
                    "features": [],
                    /* 依存関係のターゲットプラットフォーム。
                       ターゲット依存関係でない場合はnull。
                    */
                    "target": "cfg(windows)",
                    /* ローカルのパス依存関係のファイルシステムパス。
                       パス依存関係でない場合は存在しません。
                    */
                    "path": "/path/to/dep",
                    /* この依存関係の取得元レジストリのURLの文字列。
                       指定されていないかnullの場合、依存関係はデフォルトの
                       レジストリ（crates.io）からのものです。
                    */
                    "registry": null,
                    /* （不安定）これが公開（public）依存関係かどうかを表す
                       真偽値フラグ。このフィールドは
                       `-Zpublic-dependency`が有効な場合にのみ存在します。
                    */
                    "public": false
                }
            ],
            /* Cargoターゲットの配列。 */
            "targets": [
                {
                    /* ターゲットの種類の配列。
                       - libターゲットは、"lib"、"rlib"、"dylib"、
                         "proc-macro"など、マニフェストの`crate-type`の値を
                         列挙します（デフォルトは["lib"]）
                       - バイナリは["bin"]
                       - exampleは["example"]
                       - 結合テストは["test"]
                       - ベンチマークは["bench"]
                       - ビルドスクリプトは["custom-build"]
                    */
                    "kind": [
                        "bin"
                    ],
                    /* クレートタイプの配列。
                       - libおよびexampleのライブラリは、"lib"、"rlib"、"dylib"、
                         "proc-macro"など、マニフェストの`crate-type`の値を
                         列挙します（デフォルトは["lib"]）
                       - その他のすべてのターゲットの種類は["bin"]
                    */
                    "crate_types": [
                        "bin"
                    ],
                    /* ターゲットの名前。
                       libターゲットの場合、ダッシュはアンダースコアに置き換えられます。
                    */
                    "name": "my-package",
                    /* ターゲットのルートソースファイルへの絶対パス。 */
                    "src_path": "/path/to/my-package/src/main.rs",
                    /* ターゲットのRustエディション。
                       デフォルトはパッケージのエディションです。
                    */
                    "edition": "2018",
                    /* 必須フィーチャーの配列。
                       必須フィーチャーが設定されていない場合、このプロパティは含まれません。
                    */
                    "required-features": ["feat1"],
                    /* ターゲットを`cargo doc`でドキュメント化するかどうか。 */
                    "doc": true,
                    /* このターゲットでドキュメントテストが有効になっており、
                       かつターゲットがドキュメントテストに対応しているかどうか。
                    */
                    "doctest": false,
                    /* このターゲットを`--test`でビルドして実行するかどうか
                    */
                    "test": true
                }
            ],
            /* パッケージに定義されたフィーチャーの集合。
               各フィーチャーは、それが有効にするフィーチャーまたは依存関係の
               配列に対応付けられます。
            */
            "features": {
                "default": [
                    "feat1"
                ],
                "feat1": [],
                "feat2": []
            },
            /* このパッケージのマニフェストへの絶対パス。 */
            "manifest_path": "/path/to/my-package/Cargo.toml",
            /* パッケージのメタデータ。
               メタデータが指定されていない場合はnullです。
            */
            "metadata": {
                "docs": {
                    "rs": {
                        "all-features": true
                    }
                }
            },
            /* このパッケージを公開できるレジストリのリスト。
               nullの場合は公開に制限はなく、空の配列の場合は公開が禁止されます。 */
            "publish": [
                "crates-io"
            ],
            /* マニフェストのauthorsの配列。
               authorsが指定されていない場合は空の配列。
            */
            "authors": [
                "Jane Doe <user@example.com>"
            ],
            /* マニフェストのcategoriesの配列。 */
            "categories": [
                "command-line-utilities"
            ],
            /* cargo runで選択されるデフォルトのバイナリを表すオプションの文字列。 */
            "default_run": null,
            /* サポートされる最小のRustバージョンを表すオプションの文字列 */
            "rust_version": "1.56",
            /* マニフェストのkeywordsの配列。 */
            "keywords": [
                "cli"
            ],
            /* マニフェストのreadmeの値、または指定されていない場合はnull。 */
            "readme": "README.md",
            /* マニフェストのrepositoryの値、または指定されていない場合はnull。 */
            "repository": "https://github.com/rust-lang/cargo",
            /* マニフェストのhomepageの値、または指定されていない場合はnull。 */
            "homepage": "https://rust-lang.org",
            /* マニフェストのdocumentationの値、または指定されていない場合はnull。 */
            "documentation": "https://doc.rust-lang.org/stable/std",
            /* パッケージのデフォルトのエディション。
               個々のターゲットは異なるエディションを持つ場合があることに注意してください。
            */
            "edition": "2018",
            /* パッケージがリンクしているネイティブライブラリの名前を表す
               オプションの文字列。
            */
            "links": null,
        }
    ],
    /* ワークスペースのメンバーの配列。
       各エントリはパッケージのパッケージIDです。
    */
    "workspace_members": [
        "file:///path/to/my-package#0.1.0",
    ],
    /* ワークスペースのデフォルトメンバーの配列。
       各エントリはパッケージのパッケージIDです。
    */
    "workspace_default_members": [
        "file:///path/to/my-package#0.1.0",
    ],
    // ワークスペース全体の解決済みの依存関係グラフ。有効化される
    // フィーチャーは、「現在の」パッケージで有効化されたフィーチャーに基づきます。
    // 有効化されていないオプションの依存関係は列挙されません。
    //
    // --no-depsが指定された場合はnullです。
    //
    // デフォルトでは、すべてのターゲットプラットフォームのすべての依存関係が含まれます。
    // `--filter-platform`フラグを使用して、特定のターゲットタプルに
    // 絞り込むことができます。
    "resolve": {
        /* 依存関係グラフ内のノードの配列。
           各ノードはパッケージです。
        */
        "nodes": [
            {
                /* このノードのパッケージID。 */
                "id": "file:///path/to/my-package#0.1.0",
                /* このパッケージの依存関係。パッケージIDの配列。 */
                "dependencies": [
                    "https://github.com/rust-lang/crates.io-index#bitflags@1.0.4"
                ],
                /* このパッケージの依存関係。追加情報を含む、"dependencies"の
                   代替です。特に、名前が変更された依存関係を
                   扱います。
                */
                "deps": [
                    {
                        /* 依存関係のライブラリターゲットの名前。
                           名前が変更された依存関係の場合は、新しい
                           名前です。
                        */
                        "name": "bitflags",
                        /* 依存関係のパッケージID。 */
                        "pkg": "https://github.com/rust-lang/crates.io-index#bitflags@1.0.4"
                        /* 依存関係の種類の配列。Cargo 1.40で追加されました。 */
                        "dep_kinds": [
                            {
                                /* 依存関係の種類。
                                   "dev"、"build"、または通常の依存関係の場合はnull。
                                */
                                "kind": null,
                                /* 依存関係のターゲットプラットフォーム。
                                   ターゲット依存関係でない場合はnull。
                                */
                                "target": "cfg(windows)"
                            }
                        ]
                    }
                ],
                /* このパッケージで有効化されたフィーチャーの配列。 */
                "features": [
                    "default"
                ]
            }
        ],
        /* 現在の作業ディレクトリにあるパッケージ（--manifest-pathが指定されていない場合）。
           仮想ワークスペースの場合はnullです。それ以外の場合は
           パッケージのパッケージIDです。
        */
        "root": "file:///path/to/my-package#0.1.0",
    },
    /* Cargoが出力を配置するターゲットディレクトリへの絶対パス。 */
    "target_directory": "/path/to/my-package/target",
    /* Cargoが中間ビルド成果物を配置するビルドディレクトリへの絶対パス。（不安定） */
    "build_directory": "/path/to/my-package/build-dir",
    /* このメタデータ構造のスキーマのバージョン。
       互換性のない変更が行われた場合に変更されます。
    */
    "version": 1,
    /* ワークスペースのルートへの絶対パス。 */
    "workspace_root": "/path/to/my-package"
    /* ワークスペースのメタデータ。
       メタデータが指定されていない場合はnullです。 */
    "metadata": {
        "docs": {
            "rs": {
                "all-features": true
            }
        }
    }
}
````

注記:
- `"id"`フィールドの構文については、リファレンスの[パッケージIDの仕様][Package ID Specifications]を参照してください。

## オプション {#options}

### 出力オプション {#output-options}

<dl>

<dt class="option-term" id="option-cargo-metadata---no-deps"><a class="option-anchor" href="#option-cargo-metadata---no-deps"><code>--no-deps</code></a></dt>
<dd class="option-desc"><p>ワークスペースメンバーに関する情報のみを出力し、依存関係を取得しません。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---format-version"><a class="option-anchor" href="#option-cargo-metadata---format-version"><code>--format-version</code> <em>version</em></a></dt>
<dd class="option-desc"><p>使用する出力形式のバージョンを指定します。現在指定可能な値は<code>1</code>のみです。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---filter-platform"><a class="option-anchor" href="#option-cargo-metadata---filter-platform"><code>--filter-platform</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p><code>resolve</code>の出力を、指定された<a href="../appendix/glossary.html#target">ターゲットタプル</a>向けの依存関係のみを含むように絞り込みます。リテラルの<code>"host-tuple"</code>を使用でき、これは内部的にホストのターゲットに置き換えられます。このフラグがない場合、resolveにはすべてのターゲットが含まれます。</p>
<p>「packages」配列に列挙される依存関係には、引き続きすべての依存関係が含まれることに注意してください。各パッケージ定義は、<code>Cargo.toml</code>内の情報を変更せずに再現したものであることを意図しています。</p>
</dd>


</dl>

### フィーチャーの選択 {#feature-selection}

フィーチャーフラグを使用すると、どのフィーチャーを有効にするかを制御できます。
フィーチャーオプションが指定されていない場合、選択されたすべてのパッケージで
`default`フィーチャーが有効になります。

詳細については、[フィーチャーのドキュメント](../reference/features.html#command-line-feature-options)
を参照してください。

<dl>

<dt class="option-term" id="option-cargo-metadata--F"><a class="option-anchor" href="#option-cargo-metadata--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-metadata---features"><a class="option-anchor" href="#option-cargo-metadata---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>有効にするフィーチャーの、スペースまたはカンマ区切りのリスト。ワークスペースメンバーのフィーチャーは<code>package-name/feature-name</code>構文で有効にできます。このフラグは複数回指定でき、指定されたすべてのフィーチャーが有効になります。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---all-features"><a class="option-anchor" href="#option-cargo-metadata---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>選択されたすべてのパッケージの、利用可能なすべてのフィーチャーを有効にします。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---no-default-features"><a class="option-anchor" href="#option-cargo-metadata---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>選択されたパッケージの<code>default</code>フィーチャーを有効にしません。</p>
</dd>


</dl>

### 表示オプション {#display-options}

<dl>
<dt class="option-term" id="option-cargo-metadata--v"><a class="option-anchor" href="#option-cargo-metadata--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-metadata---verbose"><a class="option-anchor" href="#option-cargo-metadata---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>詳細な出力を使用します。2回指定すると、依存関係の警告やビルドスクリプトの出力などの追加出力を含む「非常に詳細な」出力になります。<code>term.verbose</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata--q"><a class="option-anchor" href="#option-cargo-metadata--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-metadata---quiet"><a class="option-anchor" href="#option-cargo-metadata---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Cargoのログメッセージを出力しません。<code>term.quiet</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---color"><a class="option-anchor" href="#option-cargo-metadata---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>カラー出力を使用するタイミングを制御します。有効な値:</p>
<ul>
<li><code>auto</code>（デフォルト）: ターミナルでカラー表示がサポートされているかを自動的に検出します。</li>
<li><code>always</code>: 常にカラーで表示します。</li>
<li><code>never</code>: カラーで表示しません。</li>
</ul>
<p><code>term.color</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>

</dl>

### マニフェストオプション {#manifest-options}

<dl>
<dt class="option-term" id="option-cargo-metadata---manifest-path"><a class="option-anchor" href="#option-cargo-metadata---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><code>Cargo.toml</code>ファイルへのパス。デフォルトでは、Cargoは現在のディレクトリまたは任意の親ディレクトリから<code>Cargo.toml</code>ファイルを探します。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---locked"><a class="option-anchor" href="#option-cargo-metadata---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>既存の<code>Cargo.lock</code>ファイルが最初に生成されたときとまったく同じ依存関係とバージョンが使用されることを保証します。次のいずれかの状況が発生した場合、Cargoはエラーで終了します:</p>
<ul>
<li>ロックファイルが存在しない。</li>
<li>異なる依存関係の解決により、Cargoがロックファイルを変更しようとした。</li>
</ul>
<p>CIパイプラインなど、決定論的なビルドが望まれる環境で使用できます。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---offline"><a class="option-anchor" href="#option-cargo-metadata---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Cargoがいかなる理由でもネットワークにアクセスしないようにします。このフラグがない場合、Cargoはネットワークへのアクセスが必要でネットワークが利用できないときはエラーで停止します。このフラグがある場合、Cargoは可能であればネットワークなしで処理を続行しようとします。</p>
<p>これにより、オンラインモードとは異なる依存関係の解決になる可能性があることに注意してください。Cargoは、インデックスのローカルコピーにより新しいバージョンがあると示されている場合でも、ローカルにダウンロード済みのクレートに限定して処理します。オフラインになる前に依存関係をダウンロードするには、<a href="cargo-fetch.html">cargo-fetch(1)</a>コマンドを参照してください。</p>
<p><code>net.offline</code>の<a href="../reference/config.html">設定値</a>でも指定できます。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---frozen"><a class="option-anchor" href="#option-cargo-metadata---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p><code>--locked</code>と<code>--offline</code>の両方を指定するのと同じです。</p>
</dd>


</dl>

### 共通オプション {#common-options}

<dl>

<dt class="option-term" id="option-cargo-metadata-+toolchain"><a class="option-anchor" href="#option-cargo-metadata-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Cargoがrustupでインストールされていて、<code>cargo</code>への最初の引数が<code>+</code>で始まる場合、それはrustupのツールチェーン名（<code>+stable</code>や<code>+nightly</code>など）として解釈されます。ツールチェーンのオーバーライドの仕組みの詳細については、<a href="https://rust-lang.github.io/rustup/overrides.html">rustupのドキュメント</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---config"><a class="option-anchor" href="#option-cargo-metadata---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Cargoの設定値を上書きします。引数は<code>KEY=VALUE</code>形式のTOML構文か、追加の設定ファイルへのパスで指定します。このフラグは複数回指定できます。詳細は<a href="../reference/config.html#command-line-overrides">コマンドラインオーバーライドのセクション</a>を参照してください。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata--C"><a class="option-anchor" href="#option-cargo-metadata--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>指定された操作を実行する前に、現在の作業ディレクトリを変更します。これは、Cargoがデフォルトでプロジェクトマニフェスト（<code>Cargo.toml</code>）を探す場所や、<code>.cargo/config.toml</code>を探索するディレクトリなどに影響します。このオプションは、<code>cargo -C path/to/my-project build</code>のように、コマンド名より前に指定する必要があります。</p>
<p>このオプションは<a href="https://doc.rust-lang.org/book/appendix-07-nightly-rust.html">nightlyチャンネル</a>でのみ利用可能で、有効にするには<code>-Z unstable-options</code>フラグが必要です（<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>を参照）。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata--h"><a class="option-anchor" href="#option-cargo-metadata--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-metadata---help"><a class="option-anchor" href="#option-cargo-metadata---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>ヘルプ情報を表示します。</p>
</dd>


<dt class="option-term" id="option-cargo-metadata--Z"><a class="option-anchor" href="#option-cargo-metadata--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. 現在のパッケージに関するJSONを出力する:

       cargo metadata --format-version=1

## 関連項目 {#see-also}

[cargo(1)](cargo.html), [cargo-pkgid(1)](cargo-pkgid.html), [パッケージIDの仕様][Package ID Specifications], [JSONメッセージ][JSON messages]

[Package ID Specifications]: ../reference/pkgid-spec.html
[JSON messages]: ../reference/external-tools.html#json-messages
