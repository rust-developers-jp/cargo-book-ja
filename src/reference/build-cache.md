# ビルドキャッシュ {#build-cache}

Cargoはビルドの出力を「target」ディレクトリと「build」ディレクトリに保存します。デフォルトでは、
どちらのディレクトリも[*ワークスペース*][def-workspace]のルートにある`target`という名前のディレクトリを指します。
target-dirの場所を変更するには、`CARGO_TARGET_DIR`[環境変数][environment variable]、[`build.target-dir`]設定値、
または`--target-dir`コマンドラインフラグを設定します。build-dirの場所を変更するには、
`CARGO_BUILD_BUILD_DIR`[環境変数][environment variable]または[`build.build-dir`]設定値を設定します。

成果物は2つのカテゴリーに分けられます。
* 最終ビルド成果物
  * 最終ビルド成果物は、Cargoのエンドユーザー向けの出力です
  * 例：binクレートのバイナリ、`cargo doc`の出力、Cargoの`--timings`レポート
  * target-dirに保存されます
* 中間ビルド成果物
  * 中間ビルド成果物は、CargoおよびRustコンパイラーの内部で使われるものです
  * エンドユーザーが中間ビルド成果物を直接扱う必要は通常ありません
  * Cargoのbuild-dirに保存されます

ディレクトリレイアウトは、特定のプラットフォーム向けにビルドするための`--target`
フラグを使用しているかどうかによって異なります。`--target`が指定されていない場合、Cargoは
ホストアーキテクチャー向けにビルドするモードで動作します。出力はtargetディレクトリのルートに置かれ、
各[プロファイル][profile]は別々のサブディレクトリに保存されます。

ディレクトリ | 説明
----------|------------
<code style="white-space: nowrap">target/debug/</code> | `dev`プロファイルの出力を格納します。
<code style="white-space: nowrap">target/release/</code> | `release`プロファイル（`--release`オプション使用時）の出力を格納します。
<code style="white-space: nowrap">target/foo/</code> | `foo`プロファイル（`--profile=foo`オプション使用時）のビルド出力を格納します。

歴史的な理由により、`dev`プロファイルと`test`プロファイルは`debug`ディレクトリに、
`release`プロファイルと`bench`プロファイルは`release`ディレクトリに保存されます。
ユーザー定義のプロファイルは、プロファイルと同じ名前のディレクトリに保存されます。

`--target`を使って別のターゲット向けにビルドする場合、出力は[ターゲット][target]の名前の
ディレクトリに置かれます。

ディレクトリ | 例
----------|--------
<code style="white-space: nowrap">target/&lt;tuple&gt;/debug/</code> | <code style="white-space: nowrap">target/thumbv7em-none-eabihf/debug/</code>
<code style="white-space: nowrap">target/&lt;tuple&gt;/release/</code> | <code style="white-space: nowrap">target/thumbv7em-none-eabihf/release/</code>

> [!NOTE]
> `--target`を使用しない場合、Cargoは依存関係をビルドスクリプトや手続きマクロと
> 共有することになります。[`RUSTFLAGS`]はすべての`rustc`呼び出しで共有されます。
> `--target`フラグを使用すると、ビルドスクリプトと手続きマクロは（ホストアーキテクチャー向けに）
> 別々にビルドされ、`RUSTFLAGS`を共有しません。

プロファイルディレクトリ（`debug`や`release`など）の中では、成果物は次のディレクトリに
配置されます。

ディレクトリ | 説明
----------|------------
<code style="white-space: nowrap">target/debug/</code> | ビルド対象パッケージの出力（[バイナリ実行ファイル][binary executables]と[ライブラリターゲット][library targets]）を格納します。
<code style="white-space: nowrap">target/debug/examples/</code> | [exampleターゲット][example targets]を格納します。

一部のコマンドは、`target`ディレクトリの最上位にある専用ディレクトリに
出力を置きます。

ディレクトリ | 説明
----------|------------
<code style="white-space: nowrap">target/doc/</code> | rustdocのドキュメント（[`cargo doc`]）を格納します。
<code style="white-space: nowrap">target/package/</code> | [`cargo package`]の出力を格納します。

Cargoは、ビルドプロセスに必要な他のディレクトリやファイルもbuild-dir内にいくつか作成します。
build-dirのレイアウトはCargoの内部的なものとみなされ、変更される可能性があります。
それらのディレクトリの一部を以下に示します。

ディレクトリ | 説明
----------|------------
<code style="white-space: nowrap">\<build-dir>/debug/incremental/</code> | `rustc`の[インクリメンタル出力][incremental output]。以降のビルドを高速化するためのキャッシュです。
<code style="white-space: nowrap">\<build-dir>/debug/build/</code> | コンパイル成果物や[ビルドスクリプト][build script]の出力を含む、ビルドステップの結果。

> [!NOTE]
> build-dirのレイアウトはCargo 1.100.0で変更されたため、それより前のバージョンでは異なるレイアウトが使われています。（[#15010](https://github.com/rust-lang/cargo/issues/15010)を参照）

## dep-infoファイル {#dep-info-files}

コンパイルされた各成果物の隣には、`.d`という拡張子を持つ「dep info」ファイルがあります。
このファイルはMakefileに似た構文で、成果物を再ビルドするために必要なすべてのファイル
依存関係を示します。これらは外部のビルドシステムで使用することを意図しており、
Cargoを再実行する必要があるかどうかを検出できるようにします。ファイル内のパスはデフォルトで絶対パスです。
相対パスを使用するには、[`build.dep-info-basedir`]設定オプションを参照してください。

```Makefile
# target/debug/foo.dにあるdep-infoファイルの例
/path/to/myproj/target/debug/foo: /path/to/myproj/src/lib.rs /path/to/myproj/src/main.rs
```

## 共有キャッシュ {#shared-cache}

サードパーティーツールである[sccache]を使うと、ビルド済みの依存関係を
異なるワークスペース間で共有できます。

`sccache`をセットアップするには、`cargo install --locked sccache`でインストールし、
Cargoを呼び出す前に`RUSTC_WRAPPER`環境変数を`sccache`に設定します。
bashを使用している場合は、`.bashrc`に`export RUSTC_WRAPPER=sccache`を追加するとよいでしょう。
または、[Cargoの設定][config]で[`build.rustc-wrapper`]を設定することもできます。
詳細はsccacheのドキュメントを参照してください。

[`RUSTFLAGS`]: ../reference/config.md#buildrustflags
[`build.dep-info-basedir`]: ../reference/config.md#builddep-info-basedir
[`build.rustc-wrapper`]: ../reference/config.md#buildrustc-wrapper
[`build.target-dir`]: ../reference/config.md#buildtarget-dir
[`build.build-dir`]: ../reference/config.md#buildbuild-dir
[`cargo doc`]: ../commands/cargo-doc.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo publish`]: ../commands/cargo-publish.md
[build script]: ../reference/build-scripts.md
[config]: ../reference/config.md
[def-workspace]:  ../appendix/glossary.md#workspace  '「ワークスペース」（用語集の項目）'
[target]: ../appendix/glossary.md#target '「ターゲット」（用語集の項目）'
[environment variable]: ../reference/environment-variables.md
[incremental output]: ../reference/profiles.md#incremental
[sccache]: https://github.com/mozilla/sccache
[profile]: ../reference/profiles.md
[binary executables]: ../reference/cargo-targets.md#binaries
[library targets]: ../reference/cargo-targets.md#library
[example targets]: ../reference/cargo-targets.md#examples
