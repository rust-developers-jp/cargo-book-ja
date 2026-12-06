# ビルドスクリプト {#build-scripts}

一部のパッケージは、サードパーティーのRust以外のコード（例えばCライブラリ）を
コンパイルする必要があります。また、システム上にあるか、ソースからビルドする必要が
あるかもしれないCライブラリにリンクする必要があるパッケージもあります。さらに、
ビルド前のコード生成（パーサージェネレーターを思い浮かべてください）などの機能を
必要とするパッケージもあります。

Cargoは、これらの作業に最適化された他のツールを置き換えることを目指しているわけではありませんが、
カスタムビルドスクリプトによってそれらのツールと統合します。パッケージのルートに
`build.rs`という名前のファイルを置くと、Cargoはパッケージをビルドする直前に
そのスクリプトをコンパイルして実行します。

```rust,ignore
// カスタムビルドスクリプトの例。
fn main() {
    // 指定したファイルが変更されたら、このビルドスクリプトを再実行するようCargoに伝える。
    println!("cargo::rerun-if-changed=src/hello.c");
    // `cc`クレートを使ってCファイルをビルドし、静的にリンクする。
    cc::Build::new()
        .file("src/hello.c")
        .compile("hello");
}
```

ビルドスクリプトのユースケースの例をいくつか挙げます。

* 同梱されたCライブラリのビルド。
* ホストシステム上のCライブラリの検出。
* 仕様からのRustモジュールの生成。
* クレートに必要なプラットフォーム固有の設定の実行。

以下のセクションではビルドスクリプトの仕組みを説明し、[例の
章](build-script-examples.md)ではスクリプトの書き方のさまざまな例を示します。

> [!NOTE]
> [`package.build`マニフェストキー](manifest.md#the-build-field)を使うと、
> ビルドスクリプトの名前を変更したり、完全に無効にしたりできます。

## ビルドスクリプトのライフサイクル {#life-cycle-of-a-build-script}

パッケージがビルドされる直前に、Cargoはビルドスクリプトを（まだビルドされていなければ）
実行ファイルにコンパイルします。その後スクリプトを実行し、スクリプトは任意の数の
タスクを実行できます。スクリプトは、`cargo::`という接頭辞が付いた特別な形式の
コマンドをstdoutに出力することで、Cargoと通信できます。

ビルドスクリプトは、そのソースファイルや依存関係のいずれかが変更されると
再ビルドされます。

デフォルトでは、Cargoはパッケージ内のいずれかのファイルが変更されるとビルドスクリプトを
再実行します。通常は、後述の[変更検出](#change-detection)セクションで説明する
`rerun-if`コマンドを使って、ビルドスクリプトの再実行のきっかけとなるものを
絞り込むのが最善です。

ビルドスクリプトの実行が正常に終了すると、パッケージの残りの部分が
コンパイルされます。エラーがあった場合、スクリプトはビルドを停止するために
ゼロ以外の終了コードで終了すべきです。その場合、ビルドスクリプトの出力が
ターミナルに表示されます。

## ビルドスクリプトへの入力 {#inputs-to-the-build-script}

ビルドスクリプトの実行時には、ビルドスクリプトへの入力がいくつかあり、
それらはすべて[環境変数][build-env]の形で渡されます。

環境変数に加えて、ビルドスクリプトの現在のディレクトリは、ビルドスクリプトの
パッケージのルートディレクトリです。

[build-env]: environment-variables.md#environment-variables-cargo-sets-for-build-scripts

> [!WARNING]
> ビルドスクリプトで`target_os`や`target_arch`などの[設定オプション][configuration options]を
> チェックする際は、`cfg!`マクロや`#[cfg]`属性を使わないでください。これらは
> コンパイル対象の**ターゲット**プラットフォームではなく、**ホスト**マシン
> （ビルドスクリプトが実行される場所）をチェックします。この違いはクロスコンパイル時に重要です。
>
> 代わりに、ターゲットの設定を正しく反映する、対応する[`CARGO_CFG_*`][build-env]環境変数を
> 読み取ってください。型付きのAPIとしては、[`build-rs`]クレートの使用を
> 検討してください。詳細は[ビルドスクリプトの例][build script examples]を参照してください。

[configuration options]: ../../reference/conditional-compilation.html
[`build-rs`]: https://crates.io/crates/build-rs
[build script examples]: build-script-examples.md#conditional-compilation

## ビルドスクリプトの出力 {#outputs-of-the-build-script}

ビルドスクリプトは、出力ファイルや中間成果物を[`OUT_DIR`環境変数][build-env]で
指定されたディレクトリに保存できます。スクリプトはそのディレクトリの外にある
ファイルを変更すべきではありません。

> [!IMPORTANT]
> Cargoはビルド間で`OUT_DIR`をクリーンにしたりリセットしたりしません。
> ビルドスクリプトが再実行された場合でも、このディレクトリの内容は再ビルドをまたいで
> 残ることがあります。この動作は、ネイティブコードのコンパイルなどのインクリメンタルビルドを
> サポートするための意図的なものです。
>
>ビルドスクリプトは、`OUT_DIR`が空であることに依存すべきではありません。その内容は
>再ビルドをまたいで残る可能性があるためです。スクリプトがクリーンなディレクトリを
>必要とする場合、現時点では、作成したファイルやサブディレクトリの管理やクリーンアップは
>スクリプト自身の責任です。この分野の今後の改善については議論が進められています
>（[#16427](https://github.com/rust-lang/cargo/issues/16427)と
>[#9661](https://github.com/rust-lang/cargo/issues/9661)を参照）。

ビルドスクリプトは、stdoutに出力することでCargoと通信します。Cargoは
`cargo::`で始まる各行を、パッケージのコンパイルに影響を与える命令として
解釈します。それ以外の行はすべて無視されます。

> ビルドスクリプトが出力する`cargo::`命令の順序は、`cargo`が`rustc`に渡す
> 引数の順序に影響を与える*可能性があります*。そして、`rustc`に渡される引数の
> 順序は、リンカーに渡される引数の順序に影響を与える可能性があります。そのため、
> ビルドスクリプトの命令の順序に注意を払う必要があります。例えば、オブジェクト`foo`が
> ライブラリ`bar`とリンクする必要がある場合、ライブラリ`bar`の
> [`cargo::rustc-link-lib`](#rustc-link-lib)命令が、オブジェクト`foo`をリンクする
> 命令の*後*に現れるようにするとよいでしょう。

スクリプトの出力は、通常のコンパイル中はターミナルに表示されません。
出力をターミナルで直接見たい場合は、`-vv`フラグを付けてCargoを
「非常に詳細」モードで実行してください。これはビルドスクリプトが実行された場合にのみ
起こります。Cargoが何も変更されていないと判断した場合、スクリプトは再実行されません。
詳しくは後述の[変更検出](#change-detection)を参照してください。

ビルドスクリプトがstdoutに出力したすべての行は、`target/debug/build/<pkg>/output`の
ようなファイルに書き込まれます（正確な場所は設定によって異なる場合があります）。
stderrの出力も同じディレクトリに保存されます。

以下は、Cargoが認識する命令の概要です。それぞれについては後で詳しく
説明します。

* [`cargo::rerun-if-changed=PATH`](#rerun-if-changed) --- スクリプトをいつ
  再実行するかをCargoに伝えます。
* [`cargo::rerun-if-env-changed=VAR`](#rerun-if-env-changed) --- スクリプトをいつ
  再実行するかをCargoに伝えます。
* [`cargo::rustc-link-arg=FLAG`](#rustc-link-arg) --- ベンチマーク、バイナリ、
  `cdylib`クレート、example、テスト向けに、カスタムフラグをリンカーに渡します。
* [`cargo::rustc-link-arg-cdylib=FLAG`](#rustc-cdylib-link-arg) --- cdylibクレート向けに
  カスタムフラグをリンカーに渡します。
* [`cargo::rustc-link-arg-bin=BIN=FLAG`](#rustc-link-arg-bin) --- バイナリ`BIN`向けに
  カスタムフラグをリンカーに渡します。
* [`cargo::rustc-link-arg-bins=FLAG`](#rustc-link-arg-bins) --- バイナリ向けに
  カスタムフラグをリンカーに渡します。
* [`cargo::rustc-link-arg-tests=FLAG`](#rustc-link-arg-tests) --- テスト向けに
  カスタムフラグをリンカーに渡します。
* [`cargo::rustc-link-arg-examples=FLAG`](#rustc-link-arg-examples) --- example向けに
  カスタムフラグをリンカーに渡します。
* [`cargo::rustc-link-arg-benches=FLAG`](#rustc-link-arg-benches) --- ベンチマーク向けに
  カスタムフラグをリンカーに渡します。
* [`cargo::rustc-link-lib=LIB`](#rustc-link-lib) --- リンクするライブラリを
  追加します。
* [`cargo::rustc-link-search=[KIND=]PATH`](#rustc-link-search) --- ライブラリ検索パスに
  追加します。
* [`cargo::rustc-flags=FLAGS`](#rustc-flags) --- 特定のフラグをコンパイラーに
  渡します。
* [`cargo::rustc-cfg=KEY[="VALUE"]`](#rustc-cfg) --- コンパイル時の`cfg`設定を
  有効にします。
* [`cargo::rustc-check-cfg=CHECK_CFG`](#rustc-check-cfg) -- 設定のコンパイル時チェックで
  想定されるものとしてカスタムの`cfg`を登録します。
* [`cargo::rustc-env=VAR=VALUE`](#rustc-env) --- 環境変数を設定します。
- [`cargo::error=MESSAGE`](#cargo-error) --- ターミナルにエラーを表示します。
* [`cargo::warning=MESSAGE`](#cargo-warning) --- ターミナルに警告を
  表示します。
* [`cargo::metadata=KEY=VALUE`](#the-links-manifest-key) --- `links`スクリプトで使われる
  メタデータです。

> **MSRV:** `cargo::KEY=VALUE`構文には1.77が必要です。
> 古いバージョンをサポートするには、`cargo:KEY=VALUE`構文を使用してください。

### `cargo::rustc-link-arg=FLAG` {#rustc-link-arg}

`rustc-link-arg`命令は、サポートされているターゲット（ベンチマーク、バイナリ、
`cdylib`クレート、example、テスト）をビルドする場合に限り、[`-C link-arg=FLAG`
オプション][link-arg]をコンパイラーに渡すようCargoに指示します。その使用法は
プラットフォームに大きく依存します。共有ライブラリのバージョンやリンカースクリプトを
設定するのに便利です。

[link-arg]: ../../rustc/codegen-options/index.md#link-arg

### `cargo::rustc-link-arg-cdylib=FLAG` {#rustc-cdylib-link-arg}

`rustc-link-arg-cdylib`命令は、`cdylib`ライブラリターゲットをビルドする場合に限り、
[`-C
link-arg=FLAG`オプション][link-arg]をコンパイラーに渡すようCargoに指示します。その使用法は
プラットフォームに大きく依存します。共有ライブラリのバージョンやランタイムパスを
設定するのに便利です。

歴史的な理由により、`cargo::rustc-cdylib-link-arg`という形式は
`cargo::rustc-link-arg-cdylib`のエイリアスであり、同じ意味を持ちます。

### `cargo::rustc-link-arg-bin=BIN=FLAG` {#rustc-link-arg-bin}

`rustc-link-arg-bin`命令は、`BIN`という名前のバイナリターゲットをビルドする場合に限り、
[`-C
link-arg=FLAG`オプション][link-arg]をコンパイラーに渡すようCargoに指示します。その使用法は
プラットフォームに大きく依存します。リンカースクリプトやその他のリンカーオプションを
設定するのに便利です。

### `cargo::rustc-link-arg-bins=FLAG` {#rustc-link-arg-bins}

`rustc-link-arg-bins`命令は、バイナリターゲットをビルドする場合に限り、
[`-C
link-arg=FLAG`オプション][link-arg]をコンパイラーに渡すようCargoに指示します。その使用法は
プラットフォームに大きく依存します。リンカースクリプトやその他のリンカーオプションを
設定するのに便利です。

### `cargo::rustc-link-arg-tests=FLAG` {#rustc-link-arg-tests}

`rustc-link-arg-tests`命令は、テストターゲットをビルドする場合に限り、
[`-C
link-arg=FLAG`オプション][link-arg]をコンパイラーに渡すようCargoに指示します。

### `cargo::rustc-link-arg-examples=FLAG` {#rustc-link-arg-examples}

`rustc-link-arg-examples`命令は、exampleターゲットをビルドする場合に限り、
[`-C
link-arg=FLAG`オプション][link-arg]をコンパイラーに渡すようCargoに指示します。

### `cargo::rustc-link-arg-benches=FLAG` {#rustc-link-arg-benches}

`rustc-link-arg-benches`命令は、ベンチマークターゲットをビルドする場合に限り、
[`-C
link-arg=FLAG`オプション][link-arg]をコンパイラーに渡すようCargoに指示します。

### `cargo::rustc-link-lib=LIB` {#rustc-link-lib}

`rustc-link-lib`命令は、コンパイラーの[`-l`フラグ][option-link]を使って
指定したライブラリをリンクするようCargoに指示します。これは通常、[FFI]を使って
ネイティブライブラリをリンクするために使われます。

`LIB`文字列はそのままrustcに渡されるため、`-l`がサポートする任意の構文を
サポートします。 \
現在、`LIB`で完全にサポートされている構文は`[KIND[:MODIFIERS]=]NAME[:RENAME]`です。

`-l`フラグは、パッケージのライブラリターゲットにのみ渡されます。ただし、
ライブラリターゲットがない場合は、すべてのターゲットに渡されます。これは、
他のすべてのターゲットがライブラリターゲットに暗黙的に依存しており、リンクする
ライブラリは一度だけ含めるべきだからです。つまり、パッケージがライブラリターゲットと
バイナリターゲットの両方を持つ場合、指定したlibのシンボルにアクセスできるのは
*ライブラリ*であり、バイナリはライブラリターゲットの公開APIを通じてそれらに
アクセスすべきです。

省略可能な`KIND`は、`dylib`、`static`、`framework`のいずれかです。詳細は
[rustcブック][option-link]を参照してください。

[option-link]: ../../rustc/command-line-arguments.md#option-l-link-lib
[FFI]: ../../nomicon/ffi.md

### `cargo::rustc-link-search=[KIND=]PATH` {#rustc-link-search}

`rustc-link-search`命令は、ライブラリ検索パスにディレクトリを追加するために、
[`-L`
フラグ][option-search]をコンパイラーに渡すようCargoに指示します。

省略可能な`KIND`は、`dependency`、`crate`、`native`、
`framework`、`all`のいずれかです。詳細は[rustcブック][option-search]を参照してください。

これらのパスが`OUT_DIR`内にある場合、[動的ライブラリ検索パスの
環境変数](environment-variables.md#dynamic-library-paths)にも追加されます。
この動作に依存することは推奨されません。生成されたバイナリの使用が
難しくなるためです。一般に、ビルドスクリプトで動的ライブラリを作成することは
避けるのが最善です（既存のシステムライブラリを使用するのは問題ありません）。

[option-search]: ../../rustc/command-line-arguments.md#option-l-search-path

### `cargo::rustc-flags=FLAGS` {#rustc-flags}

`rustc-flags`命令は、指定したスペース区切りのフラグをコンパイラーに渡すよう
Cargoに指示します。これは`-l`と`-L`のフラグのみを許可し、
[`rustc-link-lib`](#rustc-link-lib)および
[`rustc-link-search`](#rustc-link-search)を使用するのと同等です。

### `cargo::rustc-cfg=KEY[="VALUE"]` {#rustc-cfg}

`rustc-cfg`命令は、指定した値をコンパイラーの[`--cfg`フラグ][option-cfg]に
渡すようCargoに指示します。これは、[条件付きコンパイル][conditional compilation]を
有効にするための、コンパイル時のフィーチャー検出に使用できます。カスタムのcfgは、
[`cargo::rustc-check-cfg`](#rustc-check-cfg)命令を使って想定されるものとして
登録するか、使用時に[`unexpected_cfgs`][unexpected-cfgs]リントを許可して、
想定外のcfgに関する警告を避ける必要があります。

これはCargoの依存関係の解決には影響*しない*ことに注意してください。これを使って
オプショナルな依存関係を有効にしたり、他のCargoのフィーチャーを有効にしたりすることは
できません。

[Cargoのフィーチャー][Cargo features]は`feature="foo"`という形式を使うことに注意してください。
このフラグで渡される`cfg`値はその形式に制限されず、単一の識別子だけでも、
任意のキーと値のペアでもかまいません。例えば、`cargo::rustc-cfg=abc`を出力すると、
コードで`#[cfg(abc)]`を使えるようになります（`feature=`がないことに注目してください）。
また、`cargo::rustc-cfg=my_component="foo"`のように`=`記号を使って任意のキーと値の
ペアを使うこともできます。キーはRustの識別子、値は文字列であるべきです。

[cargo features]: features.md
[conditional compilation]: ../../reference/conditional-compilation.md
[option-cfg]: ../../rustc/command-line-arguments.md#option-cfg
[unexpected-cfgs]: ../../rustc/lints/listing/warn-by-default.md#unexpected-cfgs

### `cargo::rustc-check-cfg=CHECK_CFG` {#rustc-check-cfg}

[`unexpected_cfgs`][unexpected-cfgs]リントで_到達可能な_cfg式をチェックする際に
使われる、想定される設定名と値のリストに追加します。

`CHECK_CFG`の構文は`rustc`の[`--check-cfg`フラグ][option-check-cfg]と同じです。詳細は
[条件付き設定のチェック][checking-conditional-configurations]を参照してください。

この命令は次のように使用できます。

```rust,no_run
// build.rs
println!("cargo::rustc-check-cfg=cfg(foo, values(\"bar\"))");
if foo_bar_condition {
    println!("cargo::rustc-cfg=foo=\"bar\"");
}
```

現在どのcfgが有効になっているかにかかわらず、可能性のあるすべてのcfgを定義すべきである
ことに注意してください。これには、特定のcfg名が取りうるすべての値が含まれます。

タイポ、check-cfgの漏れ、古くなったcfgなどを避けるために、`cargo::rustc-check-cfg`命令と
[`cargo::rustc-cfg`][option-cfg]命令はできるだけ近くにまとめて
配置することが推奨されます。

[条件付きコンパイル][conditional-compilation-example]の例も
参照してください。

> **MSRV:** 1.80以降で考慮されます

[checking-conditional-configurations]: ../../rustc/check-cfg.html
[option-check-cfg]: ../../rustc/command-line-arguments.md#option-check-cfg
[conditional-compilation-example]: build-script-examples.md#conditional-compilation

### `cargo::rustc-env=VAR=VALUE` {#rustc-env}

`rustc-env`命令は、パッケージをコンパイルする際に指定した環境変数を設定するよう
Cargoに指示します。その値は、コンパイルされるクレート内で[`env!`
マクロ][env-macro]によって取得できます。これは、git HEADのハッシュや
継続的インテグレーションサーバーの一意の識別子など、追加のメタデータを
クレートのコードに埋め込むのに便利です。

[Cargoが自動的に含める環境変数][env-cargo]も
参照してください。

> [!NOTE]
> これらの環境変数は、`cargo run`や`cargo test`で実行ファイルを
> 実行する際にも設定されます。ただし、この使い方は実行ファイルをCargoの
> 実行環境に結びつけてしまうため、推奨されません。
> 通常、これらの環境変数はコンパイル時に`env!`マクロでのみ
> チェックすべきです。

[env-macro]: ../../std/macro.env.html
[env-cargo]: environment-variables.md#environment-variables-cargo-sets-for-crates

### `cargo::error=MESSAGE` {#cargo-error}

`error`命令は、ビルドスクリプトの実行が終了した後にエラーを表示し、
ビルドを失敗させるようCargoに指示します。

 > [!NOTE]
 > ビルドスクリプトのライブラリは、`cargo::error`を使うか`Result`を返すかを
 > 慎重に検討すべきです。`Result`を返し、エラーが致命的かどうかを
 > 呼び出し側に判断させる方がよい場合もあります。
 > その場合、呼び出し側は`Err`バリアントを`cargo::error`で表示するかどうかを
 > 決めることができます。

> **MSRV:** 1.84以降で考慮されます

### `cargo::warning=MESSAGE` {#cargo-warning}

`warning`命令は、ビルドスクリプトの実行が終了した後に警告を表示するよう
Cargoに指示します。警告は`path`依存関係（つまり、ローカルで作業しているもの）に
対してのみ表示されます。そのため、例えば[crates.io]のクレートで出力された警告は、
ビルドが失敗しない限り、デフォルトでは表示されません。
`-vv`の「非常に詳細」フラグを使うと、すべてのクレートの警告をCargoに
表示させることができます。

## ビルド依存関係 {#build-dependencies}

ビルドスクリプトは、他のCargoベースのクレートに依存することもできます。
依存関係は、マニフェストの`build-dependencies`セクションで
宣言します。

```toml
[build-dependencies]
cc = "1.0.46"
```

ビルドスクリプトは、`dependencies`や`dev-dependencies`セクションに列挙された
依存関係には**アクセスできません**（それらはまだビルドされていないからです！）。また、
ビルド依存関係は、`[dependencies]`テーブルにも明示的に追加しない限り、
パッケージ自体からは利用できません。

追加する依存関係はそれぞれ、コンパイル時間、ライセンス、メンテナンスなどへの影響を
考慮して慎重に検討することが推奨されます。依存関係がビルド依存関係と通常の
依存関係の間で共有されている場合、Cargoはそれを再利用しようとします。
しかし、例えばクロスコンパイル時など、常に可能とは限らないため、
コンパイル時間への影響を考慮に入れてください。

## 変更検出 {#change-detection}

パッケージを再ビルドする際、Cargoはビルドスクリプトを再実行する必要があるかどうかを
必ずしも知っているわけではありません。デフォルトでは、パッケージ内のいずれかのファイル
（または[`exclude`および`include`フィールド][`exclude` and `include` fields]で制御される
ファイルのリスト）が変更されると、常にビルドスクリプトを再実行するという保守的な
アプローチを取ります。ほとんどの場合、これは良い選択ではないため、すべての
ビルドスクリプトが`rerun-if`命令（後述）の少なくとも1つを出力することが推奨されます。
これらが出力された場合、Cargoは指定された値が変更された場合にのみスクリプトを再実行します。
Cargoが自分のクレートや依存関係のビルドスクリプトを再実行しており、その理由が
わからない場合は、[FAQの「Why is Cargo rebuilding my code?」](../faq.md#why-is-cargo-rebuilding-my-code)を
参照してください。

[`exclude` and `include` fields]: manifest.md#the-exclude-and-include-fields

### `cargo::rerun-if-changed=PATH` {#rerun-if-changed}

`rerun-if-changed`命令は、指定したパスのファイルが変更された場合にビルドスクリプトを
再実行するようCargoに指示します。現在、Cargoはファイルが変更されたかどうかを判断するために、
ファイルシステムの最終更新「mtime」タイムスタンプのみを使用します。
これを、ビルドスクリプトが最後に実行された時点の内部でキャッシュされたタイムスタンプと
比較します。

パスがディレクトリを指している場合は、ディレクトリ全体をスキャンして
変更を探します。

ビルドスクリプトが本質的にどのような状況でも再実行する必要がない場合は、
`cargo::rerun-if-changed=build.rs`を出力するのが再実行を防ぐ簡単な方法です
（そうしないと、`rerun-if`命令が出力されない場合のデフォルトは、パッケージディレクトリ
全体をスキャンして変更を探すことです）。スクリプト自体を再コンパイルする必要が
あるかどうかはCargoが自動的に処理し、もちろん再コンパイルされた後には
スクリプトが再実行されます。
それ以外の場合、`build.rs`を指定するのは冗長で不要です。

### `cargo::rerun-if-env-changed=NAME` {#rerun-if-env-changed}

`rerun-if-env-changed`命令は、指定した名前の環境変数の値が変更された場合に
ビルドスクリプトを再実行するようCargoに指示します。

ここでの環境変数は`CC`などのグローバルな環境変数を想定したものであり、
[Cargoがビルドスクリプト向けに設定する][build-env]`TARGET`のような環境変数には
使用できないことに注意してください。使用される環境変数は、ビルドスクリプトの
実行ファイルが受け取るものではなく、`cargo`の呼び出しが受け取るものです。

1.46以降、ソースコードで[`env!`][env-macro]や[`option_env!`][option-env-macro]を
使用すると、変更が自動的に検出されて再ビルドがトリガーされます。
これらのマクロですでに参照されている変数については、`rerun-if-env-changed`は
もはや必要ありません。

[option-env-macro]: ../../std/macro.option_env.html

## `links`マニフェストキー {#the-links-manifest-key}

`Cargo.toml`マニフェストで`package.links`キーを設定すると、パッケージが指定した
ネイティブライブラリとリンクすることを宣言できます。このマニフェストキーの目的は、
パッケージが持つネイティブ依存関係の集合をCargoが把握できるようにすることと、
パッケージのビルドスクリプト間でメタデータを受け渡すための体系的な仕組みを
提供することです。

```toml
[package]
# ...
links = "foo"
```

このマニフェストは、パッケージが`libfoo`ネイティブライブラリにリンクすることを
示しています。`links`キーを使用する場合、パッケージはビルドスクリプトを持たなければならず、
ビルドスクリプトは[`rustc-link-lib`命令](#rustc-link-lib)を使ってライブラリを
リンクすべきです。

主に、Cargoは`links`の値ごとにパッケージが最大1つであることを要求します。
言い換えると、2つのパッケージが同じネイティブライブラリにリンクすることは
禁止されています。これにより、クレート間でのシンボルの重複を防ぐことができます。
ただし、これを緩和するための[慣例があります](#-sys-packages)。

ビルドスクリプトは、キーと値のペアの形で任意のメタデータの集合を
生成できます。このメタデータは`cargo::metadata=KEY=VALUE`命令で
設定します。

メタデータは、**依存する側の**パッケージのビルドスクリプトに渡されます。例えば、
パッケージ`foo`が`bar`に依存し、`bar`が`baz`をリンクする場合、`bar`がビルドスクリプトの
メタデータの一部として`key=value`を生成すると、`foo`のビルドスクリプトには
環境変数`DEP_BAZ_KEY=value`が設定されます
（`links`キーの値が使われることと、`key`の大文字小文字が変わることに注意してください）。
これをどのように使えるかの例については、[「別の`sys`クレートを使う」][using-another-sys]を
参照してください。

メタデータは直接の依存元にのみ渡され、推移的な依存元には渡されないことに
注意してください。

> **MSRV:** `cargo::metadata=KEY=VALUE`には1.77が必要です。
> 古いバージョンをサポートするには、`cargo:KEY=VALUE`を使用してください（サポートされていないディレクティブはメタデータのキーとみなされます）。

[using-another-sys]: build-script-examples.md#using-another-sys-crate

## `*-sys`パッケージ {#-sys-packages}

システムライブラリにリンクする一部のCargoパッケージには、`-sys`という接尾辞を付ける
命名規則があります。`foo-sys`という名前のパッケージは、2つの主要な機能を
提供すべきです。

* ライブラリクレートはネイティブライブラリ`libfoo`にリンクすべきです。多くの場合、
  ソースからのビルドに頼る前に、現在のシステムで`libfoo`を探します。
* ライブラリクレートは、`libfoo`の型と関数の**宣言**を提供すべきですが、
  より高レベルの抽象化は**提供すべきではありません**。

`*-sys`パッケージの集合は、ネイティブライブラリへのリンクのための共通の依存関係を
提供します。ネイティブライブラリ関連のパッケージにこの慣例を持つことで、
いくつかの利点が得られます。

* `foo-sys`への共通の依存関係によって、`links`の値ごとに1つのパッケージという
  ルールが緩和されます。
* 他の`-sys`パッケージは、`DEP_LINKS_KEY=value`環境変数を活用して、
  他のパッケージとより良く統合できます。[「別の`sys`クレートを使う」][using-another-sys]の
  例を参照してください。
* 共通の依存関係により、`libfoo`自体を見つける（またはソースからビルドする）ロジックを
  一元化できます。
* これらの依存関係は簡単に[オーバーライド](#overriding-build-scripts)できます。

`-sys`接尾辞を持たないコンパニオンパッケージで、sysパッケージの上に安全で高レベルの
抽象化を提供するのが一般的です。例えば、[`git2`クレート][`git2` crate]は
[`libgit2-sys`クレート][`libgit2-sys` crate]に対する高レベルのインターフェースを
提供しています。

[`git2` crate]: https://crates.io/crates/git2
[`libgit2-sys` crate]: https://crates.io/crates/libgit2-sys

## ビルドスクリプトのオーバーライド {#overriding-build-scripts}

マニフェストに`links`キーが含まれている場合、Cargoは指定されたビルドスクリプトを
カスタムライブラリでオーバーライドすることをサポートしています。この機能の目的は、
対象のビルドスクリプトの実行を完全に回避し、代わりにメタデータを事前に
提供することです。

ビルドスクリプトをオーバーライドするには、受け入れ可能な任意の[`config.toml`](config.md)ファイルに次の設定を記述します。

```toml
[target.x86_64-unknown-linux-gnu.foo]
rustc-link-lib = ["foo"]
rustc-link-search = ["/path/to/foo"]
rustc-flags = "-L /some/path"
rustc-cfg = ['key="value"']
rustc-env = {key = "value"}
rustc-cdylib-link-arg = ["…"]
metadata_key1 = "value"
metadata_key2 = "value"
```

この設定では、パッケージが`foo`にリンクすることを宣言している場合、
ビルドスクリプトはコンパイルも実行も**されず**、代わりに指定されたメタデータが
使われます。

`warning`、`rerun-if-changed`、`rerun-if-env-changed`キーは使用すべきではなく、
無視されます。

## ジョブサーバー {#jobserver}

Cargoと`rustc`は、GNU make向けに開発された[ジョブサーバープロトコル][jobserver protocol]を
使って、プロセス間の並行性を調整します。これは本質的には、同時に実行されるジョブの数を
制御するセマフォです。並行性は`--jobs`フラグで設定でき、デフォルトは
論理CPUの数です。

各ビルドスクリプトはCargoから1つのジョブスロットを継承し、実行中は1つのCPUだけを
使うよう努めるべきです。スクリプトが複数のCPUを並列に使いたい場合は、
[`jobserver`クレート][`jobserver` crate]を使ってCargoと調整すべきです。

例として、[`cc`クレート][`cc` crate]はオプショナルな`parallel`フィーチャーを有効にできます。
これはジョブサーバープロトコルを使って、複数のCファイルを同時にビルドしようと
します。

[`cc` crate]: https://crates.io/crates/cc
[`jobserver` crate]: https://crates.io/crates/jobserver
[jobserver protocol]: http://make.mad-scientist.net/papers/jobserver-implementation/
[crates.io]: https://crates.io/
