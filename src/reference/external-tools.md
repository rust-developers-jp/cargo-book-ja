# 外部ツール {#external-tools}

Cargoの目標の1つは、IDEや他のビルドシステムといったサードパーティーツールとの
シンプルな統合です。統合を容易にするため、Cargoにはいくつかの
機能があります。

* パッケージ構造と依存関係の情報をJSONで出力する[`cargo metadata`]コマンド

* 特定のビルドに関する情報を出力する`--message-format`フラグ

* カスタムサブコマンドのサポート


## パッケージ構造に関する情報 {#information-about-package-structure}

[`cargo metadata`]コマンドを使うと、パッケージの構造と依存関係に関する
情報を取得できます。出力の形式の詳細については、[`cargo metadata`]のドキュメントを
参照してください。

この形式は安定しており、バージョン管理されています。`cargo metadata`を呼び出す際は、
将来の非互換性の危険を避けるため、`--format-version`フラグを明示的に
渡すべきです。

Rustを使用している場合は、[cargo_metadata]クレートを使って
出力をパースできます。

[cargo_metadata]: https://crates.io/crates/cargo_metadata
[`cargo metadata`]: ../commands/cargo-metadata.md

## JSONメッセージ {#json-messages}

`--message-format=json`を渡すと、Cargoはビルド中に次の情報を
出力します。

* コンパイラーのエラーと警告

* 生成された成果物

* ビルドスクリプトの結果（例えば、ネイティブ依存関係）

出力は、1行につき1つのJSONオブジェクトという形式でstdoutに出力されます。`reason`フィールドは
メッセージの種類を区別します。
`package_id`フィールドは、パッケージを参照するための一意の識別子であり、
多くのコマンドの`--package`引数としても使われます。構文の文法は
[パッケージIDの指定][Package ID Specifications]の章にあります。

> [!NOTE]
> `--message-format=json`が制御するのはCargoとRustcの出力のみです。
> 他のツールの出力は制御できません。
> 例えば`cargo run --message-format=json`や、
> 手続きマクロからの任意の出力などです。
> このような状況での回避策としては、`{`で始まる行のみをJSONとして解釈する方法があります。

`--message-format`オプションには、JSONメッセージの計算方法や表示方法を変更する
追加の書式指定値も指定できます。詳細は[buildコマンドのドキュメント][build command documentation]にある
`--message-format`オプションの説明を参照してください。

Rustを使用している場合は、[cargo_metadata]クレートを使って
これらのメッセージをパースできます。

> **MSRV:** `package_id`がパッケージIDの指定になるには1.77が必要です。それより前は不透明な値でした。

[build command documentation]: ../commands/cargo-build.md
[cargo_metadata]: https://crates.io/crates/cargo_metadata
[Package ID Specifications]: ./pkgid-spec.md

### コンパイラーメッセージ {#compiler-messages}

「compiler-message」メッセージには、警告やエラーなどのコンパイラーからの出力が
含まれます。`rustc`のメッセージ形式の詳細については[rustcのJSONの章](../../rustc/json.md)を
参照してください。その形式は次の構造の中に埋め込まれています。

```javascript
{
    /* "reason"はメッセージの種類を示す。 */
    "reason": "compiler-message",
    /* パッケージID。パッケージを参照するための一意の識別子。 */
    "package_id": "file:///path/to/my-package#0.1.0",
    /* パッケージのマニフェストへの絶対パス。 */
    "manifest_path": "/path/to/my-package/Cargo.toml",
    /* メッセージを生成したCargoターゲット（lib、bin、exampleなど）。 */
    "target": {
        /* ターゲットの種類の配列。
           - libターゲットは、マニフェストの`crate-type`の値
             （"lib"、"rlib"、"dylib"、"proc-macro"など）を列挙する
             （デフォルトは["lib"]）
           - binaryは["bin"]
           - exampleは["example"]
           - 結合テストは["test"]
           - ベンチマークは["bench"]
           - ビルドスクリプトは["custom-build"]
        */
        "kind": [
            "lib"
        ],
        /* クレートタイプの配列。
           - libおよびexampleのライブラリは、マニフェストの`crate-type`の値
             （"lib"、"rlib"、"dylib"、"proc-macro"など）を列挙する
             （デフォルトは["lib"]）
           - その他のターゲットの種類はすべて["bin"]
        */
        "crate_types": [
            "lib"
        ],
        /* ターゲットの名前。
           libターゲットでは、ダッシュはアンダースコアに置き換えられる。
        */
        "name": "my_package",
        /* ターゲットのルートソースファイルへの絶対パス。 */
        "src_path": "/path/to/my-package/src/lib.rs",
        /* ターゲットのRustエディション。
           デフォルトはパッケージのエディション。
        */
        "edition": "2018",
        /* 必須フィーチャーの配列。
           必須フィーチャーが設定されていない場合、このプロパティは含まれない。
        */
        "required-features": ["feat1"],
        /* ターゲットを`cargo doc`でドキュメント化すべきかどうか。 */
        "doc": true,
        /* このターゲットでドキュメントテストが有効になっており、
           かつターゲットがドキュメントテストに対応しているかどうか。
        */
        "doctest": true
        /* このターゲットを`--test`付きでビルドして実行すべきかどうか
        */
        "test": true
    },
    /* コンパイラーが出力したメッセージ。

    詳細は https://doc.rust-lang.org/rustc/json.html を参照。
    */
    "message": {
        /* ... */
    }
}
```

### 成果物メッセージ {#artifact-messages}

コンパイルステップごとに、次の構造を持つ「compiler-artifact」メッセージが
出力されます。

```javascript
{
    /* "reason"はメッセージの種類を示す。 */
    "reason": "compiler-artifact",
    /* パッケージID。パッケージを参照するための一意の識別子。 */
    "package_id": "file:///path/to/my-package#0.1.0",
    /* パッケージのマニフェストへの絶対パス。 */
    "manifest_path": "/path/to/my-package/Cargo.toml",
    /* 成果物を生成したCargoターゲット（lib、bin、exampleなど）。
       詳細は上記の`compiler-message`の定義を参照。
    */
    "target": {
        "kind": [
            "lib"
        ],
        "crate_types": [
            "lib"
        ],
        "name": "my_package",
        "src_path": "/path/to/my-package/src/lib.rs",
        "edition": "2018",
        "doc": true,
        "doctest": true,
        "test": true
    },
    /* プロファイルは、どのコンパイラー設定が使われたかを示す。 */
    "profile": {
        /* 最適化レベル。 */
        "opt_level": "0",
        /* デバッグレベル。整数の0、1、2、または文字列の
           "line-directives-only"か"line-tables-only"。`null`の場合、
           rustcのデフォルトである0を意味する。
        */
        "debuginfo": 2,
        /* デバッグアサーションが有効かどうか。 */
        "debug_assertions": true,
        /* オーバーフローチェックが有効かどうか。 */
        "overflow_checks": true,
        /* `--test`フラグが使われているかどうか。 */
        "test": false
    },
    /* 有効化されたフィーチャーの配列。 */
    "features": ["feat1", "feat2"],
    /* このステップで生成されたファイルの配列。 */
    "filenames": [
        "/path/to/my-package/target/debug/deps/libmy_package-be9f3faac0a26ef0.rlib",
        "/path/to/my-package/target/debug/deps/libmy_package-be9f3faac0a26ef0.rmeta"
    ],
    /* 作成された実行ファイルへのパスの文字列。このステップで実行ファイルが
       生成されなかった場合はnull。
    */
    "executable": null,
    /* このステップが実際に実行されたかどうか。
       `true`の場合、既存の成果物が最新であり、
       `rustc`が実行されなかったことを意味する。`false`の場合、
       成果物を生成するために`rustc`が実行されたことを意味する。
    */
    "fresh": true
}

```

### ビルドスクリプトの出力 {#build-script-output}

「build-script-executed」メッセージには、ビルドスクリプトのパースされた出力が
含まれます。これはビルドスクリプトが実行されなかった場合でも出力されることに注意してください。
その場合、以前にキャッシュされた値が表示されます。ビルドスクリプトの出力の詳細は
[ビルドスクリプトの章](build-scripts.md)にあります。

```javascript
{
    /* "reason"はメッセージの種類を示す。 */
    "reason": "build-script-executed",
    /* パッケージID。パッケージを参照するための一意の識別子。 */
    "package_id": "file:///path/to/my-package#0.1.0",
    /* `cargo::rustc-link-lib`命令で指示された、リンクするライブラリの
       配列。文字列には"KIND="という接頭辞が含まれる場合があり、
       KINDはライブラリの種類である。
    */
    "linked_libs": ["foo", "static=bar"],
    /* `cargo::rustc-link-search`命令で指示された、ライブラリ検索パスに
       含めるパスの配列。文字列には"KIND="という接頭辞が含まれる場合があり、
       KINDはライブラリの種類である。
    */
    "linked_paths": ["/some/path", "native=/another/path"],
    /* `cargo::rustc-cfg`命令で指示された、有効にするcfg値の
       配列。
    */
    "cfgs": ["cfg1", "cfg2=\"string\""],
    /* `cargo::rustc-env`命令で指示された、設定する環境変数の
       [KEY, VALUE]配列の配列。
    */
    "env": [
        ["SOME_KEY", "some value"],
        ["ANOTHER_KEY", "another value"]
    ],
    /* 現在のパッケージをコンパイルする際に`OUT_DIR`環境変数の値として
       使われる絶対パス。
    */
    "out_dir": "/some/path/in/target/dir"
}
```

### ビルド終了 {#build-finished}

「build-finished」メッセージは、ビルドの最後に出力されます。

```javascript
{
    /* "reason"はメッセージの種類を示す。 */
    "reason": "build-finished",
    /* ビルドが正常に終了したかどうか。 */
    "success": true,
}
````

このメッセージは、ツールがJSONメッセージの読み取りをいつ止めればよいかを知るのに
役立ちます。`cargo test`や`cargo run`などのコマンドは、ビルドの終了後に追加の
出力を生成することがあります。このメッセージにより、ツールはCargoがこれ以上JSONメッセージを
生成しないことを知ることができますが、その後に追加の出力が生成される可能性は
あります（`cargo run`で実行されたプログラムが生成する出力など）。

> [!NOTE]
> テスト向けのJSON出力には実験的なnightly限定のサポートがあり、
> それが有効になっている場合、「build-finished」メッセージの後に
> テスト固有の追加のJSONメッセージが届き始めることがあります。

## カスタムサブコマンド {#custom-subcommands}

Cargoは、Cargo自体を変更することなく新しいサブコマンドで拡張できるように設計されています。
これは、cargo `(?<command>[^ ]+)`という形式のcargoの呼び出しを、外部ツール
`cargo-${command}`の呼び出しに変換することで実現されています。外部ツールは、ユーザーの
`$PATH`ディレクトリのいずれかに存在しなければなりません。

> [!NOTE]
> Cargoはデフォルトで、`$PATH`よりも`$CARGO_HOME/bin`にある外部ツールを
> 優先します。ユーザーは`$CARGO_HOME/bin`を`$PATH`に追加することで、
> この優先順位を上書きできます。

Cargoがカスタムサブコマンドを呼び出す場合、サブコマンドへの最初の引数は
通常どおりカスタムサブコマンドのファイル名になります。2番目の引数は
サブコマンド名そのものになります。例えば、`cargo-${command}`を呼び出す場合、
2番目の引数は`${command}`になります。コマンドライン上の追加の引数は
そのまま転送されます。

Cargoは`cargo help ${command}`でカスタムサブコマンドのヘルプ出力を表示することもできます。
Cargoは、3番目の引数が`--help`の場合にサブコマンドがヘルプメッセージを出力すると
想定しています。したがって、`cargo help ${command}`は
`cargo-${command} ${command} --help`を呼び出します。

カスタムサブコマンドは、`CARGO`環境変数を使ってCargoを呼び出し返すことができます。
あるいは、`cargo`クレートをライブラリとしてリンクすることもできますが、
この方法には欠点があります。

* ライブラリとしてのCargoは不安定です：APIが非推奨化を経ずに変更される可能性があります
* リンクされたCargoライブラリのバージョンが、Cargoバイナリと異なる可能性があります

代わりに、CLIインターフェースを使ってCargoを操作することが推奨されます。
[`cargo metadata`]コマンドを使うと、現在のプロジェクトに関する情報を取得できます
（[`cargo_metadata`]クレートはこのコマンドに対するRustのインターフェースを提供します）。

[`cargo metadata`]: ../commands/cargo-metadata.md
[`cargo_metadata`]: https://crates.io/crates/cargo_metadata
