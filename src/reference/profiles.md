# プロファイル {#profiles}

プロファイルは、コンパイラーの設定を変更する手段を提供し、最適化やデバッグシンボルなどに影響を与えます。

Cargoには、`dev`、`release`、`test`、`bench`の4つの組み込みプロファイルがあります。
コマンドラインでプロファイルが指定されていない場合、実行するコマンドに基づいてプロファイルが自動的に選ばれます。
組み込みのプロファイルに加えて、ユーザー定義のカスタムプロファイルも指定できます。

プロファイルの設定は、[`Cargo.toml`](manifest.md)の`[profile]`テーブルで変更できます。
各名前付きプロファイル内では、次のようにキーと値のペアで個々の設定を変更できます。

```toml
[profile.dev]
opt-level = 1               # やや良い最適化を使う。
overflow-checks = false     # 整数オーバーフローのチェックを無効にする。
```

Cargoは、ワークスペースのルートにある`Cargo.toml`マニフェストのプロファイル設定のみを参照します。
依存関係で定義されたプロファイル設定は無視されます。

さらに、プロファイルは[config]の定義からオーバーライドすることもできます。
設定ファイルや環境変数でプロファイルを指定すると、`Cargo.toml`の設定がオーバーライドされます。

[config]: config.md

## プロファイルの設定 {#profile-settings}

以下は、プロファイルで制御できる設定の一覧です。

### opt-level

`opt-level`設定は、最適化のレベルを制御する[`-C opt-level`フラグ][`-C opt-level` flag]を制御します。
最適化レベルを高くすると、コンパイル時間が長くなる代わりに、実行時により高速なコードが生成される可能性があります。
また、レベルを高くすると、コンパイルされたコードが変更・再配置され、デバッガーで扱いにくくなる場合があります。

有効なオプションは次のとおりです。

* `0`: 最適化なし
* `1`: 基本的な最適化
* `2`: ある程度の最適化
* `3`: すべての最適化
* `"s"`: バイナリサイズを最適化する
* `"z"`: バイナリサイズを最適化し、さらにループのベクトル化を無効にする

プロジェクトに適したバランスを見つけるために、さまざまなレベルを試してみることをお勧めします。
レベル`3`がレベル`2`より遅かったり、`"s"`や`"z"`レベルが必ずしも小さくならなかったりするなど、
意外な結果になることがあります。
また、新しいバージョンの`rustc`で最適化の挙動が変わるため、時間の経過とともに設定を見直すとよいでしょう。

より高度な最適化手法については、[プロファイルガイド最適化][Profile Guided Optimization]も参照してください。

[`-C opt-level` flag]: ../../rustc/codegen-options/index.html#opt-level
[Profile Guided Optimization]: ../../rustc/profile-guided-optimization.html

### debug

`debug`設定は、コンパイルされたバイナリに含まれるデバッグ情報の量を制御する[`-C debuginfo`フラグ][`-C debuginfo` flag]を制御します。

有効なオプションは次のとおりです。

* `0`、`false`、または`"none"`: デバッグ情報をまったく含めません。[`release`](#release)のデフォルトです
* `"line-directives-only"`: 行情報のディレクティブのみ。nvptx*ターゲットでは、これにより[プロファイリング][profiling]が有効になります。その他の用途では、`line-tables-only`の方が、より良く互換性も高い選択です。
* `"line-tables-only"`: 行テーブルのみ。ファイル名と行番号の情報を含むバックトレースのための最小限のデバッグ情報を生成しますが、それ以外の情報、つまり変数や関数の引数の情報は生成しません。
* `1`または`"limited"`: 型や変数レベルの情報を含まないデバッグ情報。`line-tables-only`よりも詳細なモジュールレベルの情報を生成します。
* `2`、`true`、または`"full"`: 完全なデバッグ情報。[`dev`](#dev)のデフォルトです

各オプションが何をするかの詳細については、`rustc`の[debuginfo]に関するドキュメントを参照してください。

必要に応じて、[`split-debuginfo`](#split-debuginfo)オプションも設定するとよいでしょう。

> **MSRV:** `none`、`limited`、`full`、`line-directives-only`、`line-tables-only`には1.71が必要です

[`-C debuginfo` flag]: ../../rustc/codegen-options/index.html#debuginfo
[debuginfo]: ../../rustc/codegen-options/index.html#debuginfo
[profiling]: https://reviews.llvm.org/D46061

### split-debuginfo

`split-debuginfo`設定は、デバッグ情報が生成される場合に、それを実行ファイル自体に配置するか、
その隣に配置するかを制御する[`-C split-debuginfo`フラグ][`-C split-debuginfo` flag]を制御します。

このオプションは文字列で、受け付けられる値は[コンパイラーが受け付けるもの][`-C split-debuginfo` flag]と同じです。
このオプションのデフォルト値は、macOSでデバッグ情報が有効になっているプロファイルでは`unpacked`です。
それ以外の場合、このオプションのデフォルトは[rustcのドキュメントに記載されて][`-C split-debuginfo` flag]おり、
プラットフォーム固有です。
一部のオプションは、[nightlyチャンネル][nightly channel]でのみ利用できます。
Cargoのデフォルトは、さらなるテストが行われ、DWARFのサポートが安定化された後に、将来変更される可能性があります。

Cargoとrustcでは、このオプションのデフォルトが異なることに注意してください。
このオプションは、Cargoがさまざまなフラグの組み合わせを試せるようにするために存在し、
それによってより良いデバッグと開発者体験を提供します。

[nightly channel]: ../../book/appendix-07-nightly-rust.html
[`-C split-debuginfo` flag]: ../../rustc/codegen-options/index.html#split-debuginfo

### strip

`strip`オプションは、rustcにバイナリからシンボルまたはデバッグ情報を取り除くよう指示する[`-C strip`フラグ][`-C strip` flag]を制御します。
これは次のように有効にできます。

```toml
[package]
# ...

[profile.release]
strip = "debuginfo"
```

`strip`に指定できる文字列の値は、`"none"`、`"debuginfo"`、`"symbols"`です。
デフォルトは`"none"`です。

このオプションは、ブール値の`true`または`false`で設定することもできます。
`strip = true`は`strip = "symbols"`と同等です。
`strip = false`は`strip = "none"`と同等で、`strip`を完全に無効にします。

[`-C strip` flag]: ../../rustc/codegen-options/index.html#strip

### debug-assertions

`debug-assertions`設定は、`cfg(debug_assertions)`による[条件付きコンパイル][conditional compilation]のオン/オフを切り替える
[`-C debug-assertions`フラグ][`-C debug-assertions` flag]を制御します。
デバッグアサーションは、デバッグ・開発ビルドでのみ利用できる実行時の検証を含めることを意図したものです。
これらは、リリースビルドでは高コストすぎるものや、その他の理由で望ましくないものの場合があります。
デバッグアサーションは、標準ライブラリの[`debug_assert!`マクロ][`debug_assert!` macro]を有効にします。

有効なオプションは次のとおりです。

* `true`: 有効
* `false`: 無効

[`-C debug-assertions` flag]: ../../rustc/codegen-options/index.html#debug-assertions
[conditional compilation]: ../../reference/conditional-compilation.md#debug_assertions
[`debug_assert!` macro]: ../../std/macro.debug_assert.html

### overflow-checks

`overflow-checks`設定は、[実行時の整数オーバーフロー][runtime integer overflow]の挙動を制御する
[`-C overflow-checks`フラグ][`-C overflow-checks` flag]を制御します。
オーバーフローチェックが有効な場合、オーバーフロー時にパニックが発生します。

有効なオプションは次のとおりです。

* `true`: 有効
* `false`: 無効

[`-C overflow-checks` flag]: ../../rustc/codegen-options/index.html#overflow-checks
[runtime integer overflow]: ../../reference/expressions/operator-expr.md#overflow

### lto

`lto`設定は、LLVMの[リンク時最適化][link time optimizations]を制御する`rustc`の
[`-C lto`]、[`-C linker-plugin-lto`]、[`-C embed-bitcode`]オプションを制御します。
LTOは、プログラム全体の解析を用いて、リンク時間が長くなる代わりに、より最適化されたコードを生成できます。

有効なオプションは次のとおりです。

* `true`または`"fat"`: 依存関係グラフ内のすべてのクレートにわたって最適化を試みる「fat」LTOを実行します。
* `"thin"`: [「thin」LTO]["thin" LTO]を実行します。
  これは「fat」と似ていますが、実行にかかる時間が大幅に短く、それでいて「fat」と同様のパフォーマンス向上が得られます。
* `false`: ローカルクレートに対してのみ、その[コード生成ユニット](#codegen-units)にわたって「thin」LTOを実行する
  「thin local LTO」を実行します。
  コード生成ユニットが1の場合、または[opt-level](#opt-level)が0の場合は、LTOは実行されません。
* `"off"`: LTOを無効にします。

言語をまたいだLTOに興味がある場合は、[linker-plugin-ltoの章][linker-plugin-lto chapter]を参照してください。
これはまだCargoでネイティブにはサポートされていませんが、`RUSTFLAGS`を使って実行できます。

[`-C lto`]: ../../rustc/codegen-options/index.html#lto
[link time optimizations]: https://llvm.org/docs/LinkTimeOptimization.html
[`-C linker-plugin-lto`]: ../../rustc/codegen-options/index.html#linker-plugin-lto
[`-C embed-bitcode`]: ../../rustc/codegen-options/index.html#embed-bitcode
[linker-plugin-lto chapter]: ../../rustc/linker-plugin-lto.html
["thin" LTO]: http://blog.llvm.org/2016/06/thinlto-scalable-and-incremental-lto.html

### panic

`panic`設定は、どのパニック戦略を使うかを制御する[`-C panic`フラグ][`-C panic` flag]を制御します。

有効なオプションは次のとおりです。

* `"unwind"`: パニック時にスタックを巻き戻します。
* `"abort"`: パニック時にプロセスを終了します。

`"unwind"`に設定した場合、実際の値はターゲットプラットフォームのデフォルトに依存します。
例えば、NVPTXプラットフォームは巻き戻しをサポートしていないため、常に`"abort"`を使います。

テスト、ベンチマーク、ビルドスクリプト、手続き型マクロは、`panic`設定を無視します。
`rustc`のテストハーネスは現在、`unwind`の挙動を必要とします。
`abort`の挙動を有効にする不安定なフラグ[`panic-abort-tests`]を参照してください。

さらに、`abort`戦略を使ってテストをビルドする場合、
すべての依存関係も強制的に`unwind`戦略でビルドされます。

[`-C panic` flag]: ../../rustc/codegen-options/index.html#panic
[`panic-abort-tests`]: unstable.md#panic-abort-tests

### incremental

`incremental`設定は、インクリメンタルコンパイルを有効にするかどうかを制御する[`-C incremental`フラグ][`-C incremental` flag]を制御します。
インクリメンタルコンパイルを使うと、`rustc`はクレートを再コンパイルする際に再利用される追加情報をディスクに保存し、
再コンパイルの時間を短縮します。
追加情報は`target`ディレクトリに保存されます。

有効なオプションは次のとおりです。

* `true`: 有効
* `false`: 無効

インクリメンタルコンパイルは、ワークスペースメンバーと「path」依存関係に対してのみ使われます。

incrementalの値は、`CARGO_INCREMENTAL`[環境変数][environment variable]または
[`build.incremental`]設定変数で、全体的にオーバーライドできます。

[`-C incremental` flag]: ../../rustc/codegen-options/index.html#incremental
[environment variable]: environment-variables.md
[`build.incremental`]: config.md#buildincremental

### codegen-units

`codegen-units`設定は、クレートをいくつの「コード生成ユニット」に分割するかを制御する
[`-C codegen-units`フラグ][`-C codegen-units` flag]を制御します。
コード生成ユニットを増やすと、クレートのより多くの部分を並列に処理できるようになり、
コンパイル時間を短縮できる可能性がありますが、生成されるコードが遅くなる場合があります。

このオプションは、0より大きい整数を受け付けます。

デフォルトは、[インクリメンタル](#incremental)ビルドでは256、
非インクリメンタルビルドでは16です。

[`-C codegen-units` flag]: ../../rustc/codegen-options/index.html#codegen-units

### rpath

`rpath`設定は、[`rpath`]を有効にするかどうかを制御する[`-C rpath`フラグ][`-C rpath` flag]を制御します。

[`-C rpath` flag]: ../../rustc/codegen-options/index.html#rpath
[`rpath`]: https://en.wikipedia.org/wiki/Rpath

### trim-paths

`trim-paths`オプションは、ビルド出力におけるパスのサニタイズの範囲を制御します。
パスは、これらの[再マップのルール][remapping rules]に従ってサニタイズされます。

有効なオプションは次のとおりです。

- `"none"` --- パスのサニタイズを無効にします。
- `"object"` --- コンパイルされた実行ファイルやライブラリに埋め込まれたパスをサニタイズします。
  ローカルでの開発への影響を抑えつつ、成果物の再現性を向上させるのに役立ちます。
- `"all"` --- サポートされているすべての場所でパスをサニタイズします。
  成果物と診断がビルド環境に依存しないようにする必要がある、密閉されたビルドやリモートビルドに役立ちます。

> [!WARNING]
> `"all"`オプションは、[コンパイラーのJSONメッセージ](external-tools.md#json-messages)を含め、
> コンパイラーの診断を再マップします。
> 再マップされたパスの中には、ローカルファイルシステム上のファイルに解決できないものがあり、
> 診断の出力を利用するエディターやその他のツールに影響を与える可能性があります。

各範囲の詳細については、rustcの[`--remap-path-scope`]のドキュメントを参照してください。

デフォルトでは、`trim-paths`は`"none"`であり、すべてのプロファイルでパスのサニタイズは無効になっています。
`Cargo.toml`でこのオプションを指定することで有効にできます。

```toml
[profile.dev]
trim-paths = "all"

[profile.release]
trim-paths = "object"
```

[`--remap-path-scope`]: ../../rustc/remap-source-paths.html#--remap-path-scope
[remapping rules]: #remapping-rules

#### 再マップのルール {#remapping-rules}

正確な再マップのパス接頭辞は規定されておらず、Cargoのバージョンによって変わる可能性があります。
成果物に埋め込まれたパスをローカルのソースに対応付けるツールは、
これらの接頭辞を解釈するのではなく、[unremapファイル][unremap files]を利用すべきです。

[unremap files]: #unremap-files

`trim-paths`が`"none"`でない場合、
選択された範囲に次のパスが現れると、それらはサニタイズされます。

1. 標準ライブラリおよびcoreライブラリ（sysroot）のソースファイルへのパスは、`/rustc/<rustc commit hash>`で始まるようになります。
   例: `/home/username/.rustup/toolchains/nightly-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/result.rs` ->
   `/rustc/fe72845f7bb6a77b9e671e6a4f32fe714962cec4/library/core/src/result.rs`
2. ワークスペース内のローカルパッケージへのパスは、ワークスペースルートを置き換える`.`で始まるようになります。
   例: `/home/username/crate/src/lib.rs` -> `./src/lib.rs`
   これは、ワークスペースディレクトリ内にあるパス依存関係にも適用されます。
3. レジストリの依存関係へのパスは、レジストリの展開ディレクトリを置き換える`/cargo/registry/<registry id>`で始まるようになります。
   例: `/home/username/.cargo/registry/src/index.crates.io-6f17d22d3f0a95d1/foo-0.1.0/src/lib.rs` ->
   `/cargo/registry/6f17d22d3f0a95d1/foo-0.1.0/src/lib.rs`
4. gitの依存関係へのパスは、チェックアウトディレクトリを置き換える`/cargo/git/<git source id>/<revision>`で始まるようになります。
   `<revision>`は、ロックファイルに記録された、解決済みのコミットIDの接頭辞です。
5. ワークスペースの外にあるパス依存関係へのパスは、
   `/cargo/deps/<package name>-<package version>`に置き換えられます。
6. 例えば`OUT_DIR`で生成されたソースなど、ビルドディレクトリ内へのパスは、
   `/cargo/build-dir`で始まるようになります。

`<registry id>`と`<git source id>`は、依存関係のソースの不透明で安定したハッシュです。

（[ソースの置換](source-replacement.md)による）レジストリやgitの依存関係のベンダリングされたコピーは、
代わりにファイルの場所に応じてサニタイズされます。
ワークスペースディレクトリ内にある場合はワークスペースのパスと同様に、
それ以外の場合はパス依存関係と同様に扱われます。

#### unremapファイル {#unremap-files}

`object`の範囲が有効で、デバッグ情報が有効になっている場合、
Cargoは最終的な各成果物の隣にunremapファイルを書き出します。
このファイルは、デバッガーがサニタイズされたパスをローカルのパスに置き換えて戻すのを助けることを目的としています。
例えば、GDBの`set substitute-path`やLLDBの`target.source-map`などを使います。

Rustツールチェーンには、unremapファイルを自動的に読み込める`rust-gdb`と`rust-lldb`のラッパーが用意されています。
この統合は現在不安定であり、nightlyツールチェーンでのみ利用できます。
これを有効にするには、それぞれ`RUST_GDB_TRIM_PATHS=unstable`または`RUST_LLDB_TRIM_PATHS=unstable`を設定してください。

unremapファイルの名前は`.trim-paths.json`で終わります。
例えば、
`my-app`実行ファイルには、その隣に`my-app.trim-paths.json`という名前のunremapファイルが付いてきます。

unremapファイルはJSON形式です。

* `v`は形式のバージョンを表します。
* `rust_version`と`workspace_root`はファイルレベルのメタデータで、
  それぞれツールチェーンのバージョンとワークスペースルートです。
* `remaps`はレコードの配列です。
  各レコードは、成果物内のサニタイズされたパス接頭辞（`from`）を、
  それが置き換えたローカルのパス（`to`）に対応付けるもので、
  `from`の接頭辞の順に並んでいます。
  これはデバッガーの置換の方向に従っており、
  `--remap-path-prefix`とは逆であることに注意してください。

unremapファイルの例:

```json
{
  "v": 1,
  "rust_version": "1.96.0-nightly",
  "workspace_root": "/home/me/app",
  "remaps": [
    { "from": ".", "to": "/home/me/app" },
    { "from": "/cargo/build-dir", "to": "/home/me/app/target" },
    { "from": "/cargo/registry/6f17d22d3f0a95d1", "to": "/home/me/.cargo/registry/src/index.crates.io-6f17d22d3f0a95d1" },
    { "from": "/rustc/abc123", "to": "/home/me/.rustup/toolchains/nightly/lib/rustlib/src/rust" }
  ]
}
```

これはデバッグの補助を目的としているため、
システムの絶対パスが含まれており、成果物のプライバシーは保証されません。
成果物を配布する際には、`*.trim-paths.json`ファイルを除外するとよいでしょう。

#### 制限事項 {#limitations}

`trim-paths`は、ソースのパス接頭辞の再マップをベストエフォートでサポートします。
リンカーが、rustcで再マップできないパスを追加する場合があります。
詳しくは、rustcのドキュメントの[制限事項のセクション][remap-limitation]を参照してください。

例えば、macOSでは、
デバッグ情報が有効な場合、リンカーはオブジェクトファイルへの絶対パスを含むOSOエントリーを生成します。
次のプロファイル設定を使うと、デバッグ情報を別のdSYMバンドルに保持しつつ、
これらのパスを実行ファイルに含めないようにできます。

```toml
[profile.release]
debug = true
trim-paths = "object"
split-debuginfo = "packed"
strip = "debuginfo"
```

dSYMバンドルはデバッグに使えますが、
依然として絶対パスを含んでいます。

[remap-limitation]: ../../rustc/remap-source-paths.html#caveats-and-limitations

## デフォルトのプロファイル {#default-profiles}

### dev

`dev`プロファイルは、通常の開発に使われます。
[`cargo build`]のようなビルドコマンドのデフォルトであり、`cargo install --profile dev`でも使われます。

`dev`プロファイルのデフォルトの設定は次のとおりです。

```toml
[profile.dev]
opt-level = 0
debug = true
split-debuginfo = '...'  # プラットフォーム固有。
strip = "none"
debug-assertions = true
overflow-checks = true
lto = false
panic = 'unwind'
incremental = true
codegen-units = 256
rpath = false
trim-paths = "none"
```

### debug {#debug-profile}

`debug`プロファイルは、デバッガーで実行するためのバイナリを作成するために使われます。
`cargo build --profile debug`と`cargo install --debug`で使われます。

`debug`プロファイルのデフォルトの設定は次のとおりです。

```toml
[profile.debug]
inherits = "dev"
debug = true
```

### release

`release`プロファイルは、リリースや本番環境で使う最適化された成果物を意図したものです。
このプロファイルは`--release`フラグを使ったときに使われ、[`cargo install`]のデフォルトです。

`release`プロファイルのデフォルトの設定は次のとおりです。

```toml
[profile.release]
opt-level = 3
debug = false
split-debuginfo = '...'  # プラットフォーム固有。
strip = "none"
debug-assertions = false
overflow-checks = false
lto = false
panic = 'unwind'
incremental = false
codegen-units = 16
rpath = false
trim-paths = "none"
```

### test

`test`プロファイルは、[`cargo test`]で使われるデフォルトのプロファイルです。

`test`プロファイルのデフォルトの設定は次のとおりです。

```toml
[profile.test]
inherits = "dev"
```

### bench

`bench`プロファイルは、[`cargo bench`]で使われるデフォルトのプロファイルです。

`bench`プロファイルのデフォルトの設定は次のとおりです。

```toml
[profile.bench]
inherits = "release"
```

### ビルド依存関係 {#build-dependencies}

素早くコンパイルするために、すべてのプロファイルは、デフォルトでビルド依存関係
（ビルドスクリプト、手続き型マクロ、およびそれらの依存関係）を最適化せず、
ビルド依存関係が実行時の依存関係として使われない場合はデバッグ情報の計算を避けます。
ビルドオーバーライドのデフォルトの設定は次のとおりです。

```toml
[profile.dev.build-override]
opt-level = 0
codegen-units = 256
debug = false # 可能な場合

[profile.release.build-override]
opt-level = 0
codegen-units = 256
```

ただし、ビルド依存関係の実行中にエラーが発生した場合は、完全なデバッグ情報を有効にすると、
必要に応じてバックトレースとデバッグのしやすさが向上します。

```toml
debug = true
```

それ以外の点では、ビルド依存関係は、[プロファイルの選択](#profile-selection)で説明されているように、
使用中のアクティブなプロファイルから設定を継承します。

## カスタムプロファイル {#custom-profiles}

組み込みのプロファイルに加えて、追加のカスタムプロファイルを定義できます。
これらは、複数のワークフローやビルドモードを用意するのに便利な場合があります。
カスタムプロファイルを定義する際は、設定が指定されていない場合にカスタムプロファイルがどのプロファイルから設定を継承するかを指定するために、
`inherits`キーを指定しなければなりません。

例えば、通常のリリースビルドと、[LTO](#lto)最適化を行うリリースビルドを比較したい場合は、
`Cargo.toml`で次のように指定できます。

```toml
[profile.release-lto]
inherits = "release"
lto = true
```

その後、`--profile`フラグを使ってこのカスタムプロファイルを選択できます。

```console
cargo build --profile release-lto
```

各プロファイルの出力は、[`target`ディレクトリ][`target` directory]内の、プロファイルと同じ名前のディレクトリに置かれます。
上の例では、出力は`target/release-lto`ディレクトリに置かれます。

[`target` directory]: build-cache.md

## プロファイルの選択 {#profile-selection}

使用されるプロファイルは、コマンド、`--release`や`--profile`のようなコマンドラインフラグ、
およびパッケージ（[オーバーライド](#overrides)の場合）によって決まります。
何も指定されていない場合のデフォルトのプロファイルは次のとおりです。

| コマンド | デフォルトのプロファイル |
|---------|-----------------|
| [`cargo run`]、[`cargo build`]、<br>[`cargo check`]、[`cargo rustc`] | [`dev`プロファイル](#dev) |
| [`cargo test`] | [`test`プロファイル](#test)
| [`cargo bench`] | [`bench`プロファイル](#bench)
| [`cargo install`] | [`release`プロファイル](#release)

`--profile=NAME`オプションを使うと、指定したプロファイルに切り替えることができます。
`--release`フラグは`--profile=release`と同等です。

選択されたプロファイルは、
[ライブラリ](./cargo-targets.md#library)、
[バイナリ](./cargo-targets.md#binaries)、
[例](./cargo-targets.md#examples)、
[テスト](./cargo-targets.md#tests)、
[ベンチマーク](./cargo-targets.md#benchmarks)を含む、すべてのCargoターゲットに適用されます。

特定のパッケージのプロファイルは、後述の[オーバーライド](#overrides)で指定できます。

[`cargo bench`]: ../commands/cargo-bench.md
[`cargo build`]: ../commands/cargo-build.md
[`cargo check`]: ../commands/cargo-check.md
[`cargo install`]: ../commands/cargo-install.md
[`cargo run`]: ../commands/cargo-run.md
[`cargo rustc`]: ../commands/cargo-rustc.md
[`cargo test`]: ../commands/cargo-test.md

## オーバーライド {#overrides}

プロファイルの設定は、特定のパッケージやビルド時のクレートに対してオーバーライドできます。
特定のパッケージの設定をオーバーライドするには、`package`テーブルを使って、指定したパッケージの設定を変更します。

```toml
# `foo`パッケージは-Copt-level=3フラグを使う。
[profile.dev.package.foo]
opt-level = 3
```

パッケージ名は実際には[パッケージID指定](pkgid-spec.md)なので、
`[profile.dev.package."foo:2.1.0"]`のような構文で、パッケージの個々のバージョンを対象にできます。

すべての依存関係（ただしワークスペースメンバーは除く）の設定をオーバーライドするには、
`"*"`というパッケージ名を使います。

```toml
# 依存関係のデフォルトを設定する。
[profile.dev.package."*"]
opt-level = 2
```

ビルドスクリプト、手続き型マクロ、およびそれらの依存関係の設定をオーバーライドするには、
`build-override`テーブルを使います。

```toml
# ビルドスクリプトと手続き型マクロの設定を行う。
[profile.dev.build-override]
opt-level = 3
```

> [!NOTE]
> ある依存関係が通常の依存関係とビルド依存関係の両方である場合、
> `--target`が指定されていなければ、Cargoはそれを一度だけビルドしようとします。
> `build-override`を使う場合、その依存関係は、通常の依存関係として一度と、
> オーバーライドされたビルド設定でもう一度の、計2回ビルドする必要が生じることがあります。
> これにより、初回のビルド時間が長くなる可能性があります。

どの値が使われるかの優先順位は、次の順序になります（最初にマッチしたものが優先されます）。

1. `[profile.dev.package.name]` --- 名前付きのパッケージ。
2. `[profile.dev.package."*"]` --- ワークスペースメンバー以外のすべて。
3. `[profile.dev.build-override]` --- ビルドスクリプト、手続き型マクロ、およびそれらの依存関係のみ。
4. `[profile.dev]` --- `Cargo.toml`の設定。
5. Cargoに組み込まれたデフォルト値。

オーバーライドでは、`panic`、`lto`、`rpath`の設定を指定できません。

### オーバーライドとジェネリクス {#overrides-and-generics}

ジェネリックなコードがインスタンス化される場所は、そのジェネリックなコードに使われる最適化設定に影響します。
これにより、プロファイルのオーバーライドを使って特定のクレートの最適化レベルを変更する際に、
微妙な相互作用が生じることがあります。
ジェネリック関数を定義している依存関係の最適化レベルを上げようとしても、
それらのジェネリック関数は、ローカルクレートで使われる際には最適化されない可能性があります。
これは、コードがインスタンス化されたクレートで生成されることがあり、
その場合はそのクレートの最適化設定が使われる可能性があるためです。

例えば、[nalgebra]は、ジェネリックパラメーターを多用してベクトルや行列を定義するライブラリです。
ローカルのコードで`Vector4<f64>`のような具体的なnalgebraの型を定義し、そのメソッドを使うと、
対応するnalgebraのコードはあなたのクレート内でインスタンス化され、ビルドされます。
したがって、プロファイルのオーバーライドを使って`nalgebra`の最適化レベルを上げようとしても、
パフォーマンスが向上しない可能性があります。

さらに問題を複雑にしているのが、`rustc`には、単相化されたジェネリクスをクレート間で共有しようとする最適化があることです。
opt-levelが2または3の場合、クレートは他のクレートの単相化されたジェネリクスを使わず、
また、ローカルで定義された単相化アイテムを他のクレートと共有するためにエクスポートすることもありません。
開発用に依存関係の最適化を試す際は、opt-level 1を試すことを検討してください。
これは、単相化されたアイテムの共有を許しつつ、ある程度の最適化を適用します。

[nalgebra]: https://crates.io/crates/nalgebra
