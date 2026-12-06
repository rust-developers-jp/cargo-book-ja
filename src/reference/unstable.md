# 不安定な機能 {#unstable-features}

実験的なCargoの機能は、[nightlyチャンネル][nightly channel]でのみ利用できます。
これらの機能を試してみて、ニーズを満たすかどうか、また何か問題がないかを確かめることが推奨されます。
機能の詳細については、以下に記載されているリンク先のトラッキングissueを確認してください。
今後の更新を受け取りたい場合は、GitHubのsubscribeボタンをクリックしてください。

しばらく経って、その機能に大きな懸念がなければ、[安定化][stabilized]されることがあります。
安定化されると、現在のnightlyリリースがstableチャンネルに到達した時点で（6〜12週間後）、stableで利用できるようになります。

不安定な機能は、その機能の仕組みに応じて、3つの異なる方法で有効にできます。

* `Cargo.toml`の新しい構文には、`Cargo.toml`の先頭、どのテーブルよりも前に`cargo-features`キーが必要です。
  例えば次のようになります。

  ```toml
  # これは、どの新しいCargo.tomlの機能を有効にするかを指定する。
  cargo-features = ["test-dummy-unstable"]

  [package]
  name = "my-package"
  version = "0.1.0"
  im-a-teapot = true  # これはtest-dummy-unstableで有効になる新しいオプション。
  ```

* 新しいコマンドラインフラグ、オプション、サブコマンドには、`-Z unstable-options` CLIオプションも併せて指定する必要があります。
  例えば、新しい`--artifact-dir`オプションはnightlyでのみ利用できます。

  ```cargo +nightly build --artifact-dir=out -Z unstable-options```

* `-Z`コマンドラインフラグは、インターフェースを持たない、またはインターフェースがまだ設計されていない新しい機能や、
  Cargoの複数の部分に影響するより複雑な機能を有効にするために使われます。
  例えば、[mtime-on-use](#mtime-on-use)機能は次のようにして有効にできます。

  ```cargo +nightly build -Z mtime-on-use```

  利用可能なフラグの一覧を見るには、`cargo -Z help`を実行してください。

  `-Z`フラグで設定できるものはすべて、cargoの[設定ファイル][config file]（`.cargo/config.toml`）の`unstable`テーブルでも設定できます。
  例えば次のようになります。

  ```toml
  [unstable]
  mtime-on-use = true
  build-std = ["core", "alloc"]
  ```

以下で説明する新しい機能には、それぞれ使い方の説明があるはずです。

*最新のnightlyについては、このページの[nightlyバージョン][nightly version]を参照してください。*

[config file]: config.md
[nightly channel]: ../../book/appendix-07-nightly-rust.html
[stabilized]: https://doc.crates.io/contrib/process/unstable.html#stabilization
[nightly version]: https://doc.rust-lang.org/nightly/cargo/reference/unstable.html

## 不安定な機能の一覧 {#list-of-unstable-features}

* 不安定な機能に特有の機能
    * [-Z allow-features](#allow-features) --- 使用する不安定な機能を制限する手段を提供します。
* ビルドスクリプトとリンク
    * [Metabuild](#metabuild) --- 宣言的なビルドスクリプトを提供します。
    * [複数のビルドスクリプト](#multiple-build-scripts) --- 複数のビルドスクリプトの使用を可能にします。
    * [任意のビルドスクリプトのメタデータ](#any-build-script-metadata) --- 任意のビルドスクリプトが`cargo::metadata=key=value`を介して環境変数を指定できるようにします
* リゾルバーとフィーチャー
    * [no-index-update](#no-index-update) --- cargoがインデックスキャッシュを更新しないようにします。
    * [avoid-dev-deps](#avoid-dev-deps) --- リゾルバーが解決時にdev-dependenciesを含めないようにします。
    * [minimal-versions](#minimal-versions) --- リゾルバーに、最も高いバージョンではなく互換性のある最も低いバージョンを使わせます。
    * [direct-minimal-versions](#direct-minimal-versions) — リゾルバーに、最も高いバージョンではなく互換性のある最も低いバージョンを使わせます。
    * [public-dependency](#public-dependency) --- 依存関係をpublicまたはprivateのいずれかに分類できるようにします。
    * [msrv-policy](#msrv-policy) --- MSRVを考慮したリゾルバーとバージョン選択
    * [prerelease](#prerelease) --- `update --precise`でプレリリースバージョンを選択できるようにします
    * [sbom](#sbom) --- コンパイルされた成果物のSBOMプリカーサーファイルを生成します
    * [feature-unification](#feature-unification) --- ワークスペースで新しいフィーチャーの統一モードを有効にします
    * [lockfile-publish-time](#lockfile-publish-time) --- リゾルバーを、指定した時刻より古いパッケージに制限します
* 出力の挙動
    * [artifact-dir](#artifact-dir) --- 成果物のコピー先となるディレクトリを追加します。
    * [異なるバイナリ名](#different-binary-name) --- ビルドされたバイナリに、クレート名とは別の名前を割り当てます。
    * [root-dir](#root-dir) --- パスを表示する際の基準となるルートディレクトリを制御します
* コンパイルの挙動
    * [mtime-on-use](#mtime-on-use) --- 未使用の成果物を削除する仕組みを提供するために、すべての依存関係が使われるたびにその最終更新タイムスタンプを更新します。
    * [build-std](#build-std) --- ビルド済みのバイナリを使う代わりに、標準ライブラリをビルドします。
    * [build-std-features](#build-std-features) --- 標準ライブラリで使うフィーチャーを設定します。
    * [binary-dep-depinfo](#binary-dep-depinfo) --- dep-infoファイルでバイナリの依存関係を追跡するようにします。
    * [checksum-freshness](#checksum-freshness) --- 指定すると、クレートを再ビルドする必要があるかどうかの判断を、ファイルのmtimeではなくファイルのチェックサムを使って行います。
    * [panic-abort-tests](#panic-abort-tests) --- 「abort」パニック戦略でテストを実行できるようにします。
    * [host-config](#host-config) --- ホスト向けのビルドターゲットに、`[target]`のような設定を行えるようにします。
    * [embed-metadata](#embed-metadata) --- `no`に設定すると、cargoはコンパイラーに`-Zembed-metadata=no`を渡し、ディスク容量を節約するために、rlibとdylibの成果物にメタデータを埋め込まないようにします。
    * [target-applies-to-host](#target-applies-to-host) --- 特定のフラグをホスト向けのビルドターゲットに渡すかどうかを変更します。
    * [gc](#gc) --- グローバルキャッシュのガベージコレクション。
    * [open-namespaces](#open-namespaces) --- 複数のパッケージが同じAPI名前空間に参加できるようにします
    * [panic-immediate-abort](#panic-immediate-abort) --- コンパイラーに`-Cpanic=immediate-abort`を渡します。
    * [compile-time-deps](#compile-time-deps) --- rust-analyzer向けの恒久的に不安定な機能
    * [fine-grain-locking](#fine-grain-locking) --- ビルドキャッシュ全体をロックする代わりに、細粒度のロックを使います
    * [json-target-spec](#json-target-spec) --- `.json`のカスタムターゲット指定の使用を可能にします。
    * [hint-msrv](#hint-msrv) --- Cargoが`-Zhint-msrv`を設定できるようにします
* rustdoc
    * [rustdoc-map](#rustdoc-map) --- ドキュメントから[docs.rs](https://docs.rs/)のような外部サイトにリンクするための対応付けを提供します。
    * [scrape-examples](#scrape-examples) --- ドキュメント内に例を表示します。
    * [output-format](#output-format-for-rustdoc) --- ドキュメントを実験的な[JSON形式](https://doc.rust-lang.org/nightly/nightly-rustc/rustdoc_json_types/)でも出力できるようにします。
    * [rustdoc-depinfo](#rustdoc-depinfo) --- rustdocの再ビルドの検出にdep-infoファイルを使います。
    * [rustdoc-mergeable-info](#rustdoc-mergeable-info) --- rustdocのマージ可能なクレート間情報ファイルを使います。
* `Cargo.toml`の拡張
    * [プロファイルの`rustflags`オプション](#profile-rustflags-option) --- rustcに直接渡されます。
    * [プロファイルの`hint-mostly-unused`オプション](#profile-hint-mostly-unused-option) --- コンパイル時間を最適化するために、依存関係の大部分が使われないことをヒントとして伝えます。
    * [パッケージの`min-opt-level`ヒント](#package-min-opt-level-hint) --- 1つのパッケージに対して、数値による最適化の下限を要求します。
    * [codegen-backend](#codegen-backend) --- rustcが使うコード生成バックエンドを選択します。
    * [per-package-target](#per-package-target) --- 個々のパッケージに使う`--target`を設定します。
    * [artifact dependencies](#artifact-dependencies) --- ビルド成果物を他のビルド成果物に含めたり、異なるターゲット向けにビルドしたりできるようにします。
    * [path bases](#path-bases) --- path依存関係のための名前付きのベースディレクトリ。
    * [feature-metadata](#feature-metadata) --- フィーチャー定義のためのテーブル構文。
    * [`unstable-editions`](#unstable-editions) --- まだ安定していないエディションの使用を可能にします。
    * [builtin-dependencies](#builtin-dependencies) --- 標準ライブラリのクレートへの依存関係を指定できるようにします。
* 情報とメタデータ
    * [unit-graph](#unit-graph) --- Cargoの内部グラフ構造をJSONで出力します。
    * [`cargo rustc --print`](#rustc---print) --- rustcの情報を表示するために、`--print`付きでrustcを呼び出します。
    * [ビルド分析](#build-analysis) --- 詳細なビルドの指標を実行をまたいで記録・保持し、過去のビルドを照会するための新しいコマンドを提供します。
    * [`rustc-unicode`](#rustc-unicode) --- Cargoのエラーメッセージで`rustc`のUnicodeエラー形式を有効にします
    * [`term-graphics`](#term-graphics) --- ターミナル出力でのグラフィックスを制御します
* 設定
    * [`cargo config`](#cargo-config) --- 設定ファイルを表示するための新しいサブコマンドを追加します。
* レジストリ
    * [publish-timeout](#publish-timeout) --- クレートをアップロードしてからインデックスで利用可能になるまでのタイムアウトを制御します
* その他
    * [gitoxide](#gitoxide) --- 一連の操作に`git2`の代わりに`gitoxide`を使います。
    * [script](#script) --- 単一ファイルの`.rs`パッケージのサポートを有効にします。
    * [native-completions](#native-completions) --- cargoのシェル補完をネイティブ補完に移行します。
    * [パッケージのメッセージ形式](#package-message-format) --- `cargo package`のメッセージ形式。
    * [`fix-edition`](#fix-edition) --- 恒久的に不安定なエディション移行の補助機能。
    * [配管サブコマンド](https://github.com/crate-ci/cargo-plumbing) --- `cargo metadata`のような、CargoのAPIとして機能する低レベルのコマンド
<!-- 翻訳者コメント: "Plumbing subcommands"の"plumbing"は、gitの用語と同様に、ユーザー向けの高レベルなコマンド（porcelain）に対する低レベルのコマンドを指します。 -->

## allow-features

この恒久的に不安定なフラグを使うと、列挙された不安定な機能の集合だけを使えるようにできます。
具体的には、`-Zallow-features=foo,bar`を渡すと、引き続き`cargo`に`-Zfoo`と`-Zbar`を渡すことはできますが、
`-Zbaz`を渡すことはできなくなります。
空文字列（`-Zallow-features=`）を渡すと、すべての不安定な機能を禁止できます。

`-Zallow-features`は、`Cargo.toml`の`cargo-features`エントリーに渡せる不安定な機能も制限します。
例えば、次のものを許可したい場合、

```toml
cargo-features = ["test-dummy-unstable"]
```

`test-dummy-unstable`が不安定な機能であれば、その機能も`-Zallow-features=`によって禁止され、
`-Zallow-features=test-dummy-unstable`によって許可されます。

cargoの`-Zallow-features`に渡された機能の一覧は、cargoが最終的に呼び出すRustのツール
（`rustc`や`rustdoc`など）にも渡されます。
したがって、`cargo -Zallow-features=`を実行すると、不安定なCargoの機能*も*Rustの機能も一切使えなくなります。

## no-index-update
* 元のissue: [#3479](https://github.com/rust-lang/cargo/issues/3479)
* トラッキングissue: [#7404](https://github.com/rust-lang/cargo/issues/7404)

`-Z no-index-update`フラグは、Cargoがレジストリのインデックスを更新しようとしないようにします。
これは、多数のCargoコマンドを発行するCraterのようなツールのためのもので、
毎回インデックスを更新するためのネットワークの遅延を避けたい場合に使います。

## mtime-on-use
* 元のissue: [#6477](https://github.com/rust-lang/cargo/pull/6477)
* キャッシュ使用に関するメタトラッキングissue: [#7150](https://github.com/rust-lang/cargo/issues/7150)

`-Z mtime-on-use`フラグは、cargo-sweepのようなツールがどのファイルが古くなっているかを検出しやすくするために、
Cargoに使用したファイルのmtimeを更新させる実験です。
多くのワークフローでは、これをcargoの*すべての*呼び出しで設定する必要があります。
これをより実用的にするために、`.cargo/config.toml`で`unstable.mtime_on_use`フラグを設定するか、
対応する環境変数を設定すると、nightlyのcargoのすべての呼び出しに`-Z mtime-on-use`が適用されます。
（この設定フラグはstableでは無視されます）

## avoid-dev-deps
* 元のissue: [#4988](https://github.com/rust-lang/cargo/issues/4988)
* トラッキングissue: [#5133](https://github.com/rust-lang/cargo/issues/5133)

`cargo install`や`cargo build`などのコマンドを実行する際、Cargoは現在、
dev-dependenciesが使われない場合でもそれらをダウンロードする必要があります。
`-Z avoid-dev-deps`フラグを使うと、必要ない場合にCargoがdev-dependenciesのダウンロードを避けられるようになります。
dev-dependenciesがスキップされた場合、`Cargo.lock`ファイルは生成されません。

## minimal-versions
* 元のissue: [#4100](https://github.com/rust-lang/cargo/issues/4100)
* トラッキングissue: [#5657](https://github.com/rust-lang/cargo/issues/5657)

> [!WARNING]
> この機能の使用は推奨されません。
> すべての推移的依存関係に対して最小バージョンを強制するため、
> すべての外部依存関係が適切なバージョンの下限を宣言しているわけではないことから、その有用性は限られています。
> 将来的には、直接の依存関係に対してのみ最小バージョンを強制するように変更されることが意図されています。

`Cargo.lock`ファイルが生成される際、`-Z minimal-versions`フラグは、
依存関係を（最も大きいバージョンではなく）要件を満たす最小のSemVerバージョンに解決します。

このフラグの想定されるユースケースは、継続的インテグレーションの中で、
Cargo.tomlで指定されたバージョンが、実際に使っている最小バージョンを正しく反映しているかどうかを確認することです。
つまり、Cargo.tomlに`foo = "1.0.0"`と書かれている場合に、
`foo 1.5.0`で初めて追加された機能に誤って依存していないことを確認します。

## direct-minimal-versions
* 元のissue: [#4100](https://github.com/rust-lang/cargo/issues/4100)
* トラッキングissue: [#5657](https://github.com/rust-lang/cargo/issues/5657)

`Cargo.lock`ファイルが生成される際、`-Z direct-minimal-versions`フラグは、
直接の依存関係に限り、依存関係を（最も大きいバージョンではなく）要件を満たす最小のSemVerバージョンに解決します。

このフラグの想定されるユースケースは、継続的インテグレーションの中で、
Cargo.tomlで指定されたバージョンが、実際に使っている最小バージョンを正しく反映しているかどうかを確認することです。
つまり、Cargo.tomlに`foo = "1.0.0"`と書かれている場合に、
`foo 1.5.0`で初めて追加された機能に誤って依存していないことを確認します。

間接的な依存関係は、それらの最小バージョンの検証に阻まれないように、通常どおり解決されます。

## artifact-dir
* 元のissue: [#4875](https://github.com/rust-lang/cargo/issues/4875)
* トラッキングissue: [#6790](https://github.com/rust-lang/cargo/issues/6790)

この機能を使うと、ビルド後に成果物をコピーするディレクトリを指定できます。
通常、成果物は`target/release`または`target/debug`ディレクトリにのみ書き出されます。
しかし、正確なファイル名を特定するにはJSON出力を解析する必要があるため、難しい場合があります。
`--artifact-dir`フラグを使うと、成果物に予測可能な方法でアクセスしやすくなります。
成果物はコピーされるため、元のファイルは引き続き`target`ディレクトリにあることに注意してください。
例:

```sh
cargo +nightly build --artifact-dir=out -Z unstable-options
```

これは`.cargo/config.toml`ファイルで指定することもできます。

```toml
[build]
artifact-dir = "out"
```

## root-dir
* 元のissue: [#9887](https://github.com/rust-lang/cargo/issues/9887)
* トラッキングissue: なし（現在、安定化の予定はありません）

`-Zroot-dir`フラグは、パスを表示する際の基準となるルートディレクトリを設定します。
これは、診断と、`file!()`マクロが出力するパスの両方に影響します。

## Metabuild
* トラッキングissue: [rust-lang/rust#49803](https://github.com/rust-lang/rust/issues/49803)
* RFC: [#2196](https://github.com/rust-lang/rfcs/blob/master/text/2196-metabuild.md)

Metabuildは、宣言的なビルドスクリプトを持つための機能です。
`build.rs`スクリプトを書く代わりに、`Cargo.toml`の`metabuild`キーでビルド依存関係のリストを指定します。
各ビルド依存関係を順番に実行するビルドスクリプトが自動的に生成されます。
その後、Metabuildパッケージは`Cargo.toml`からメタデータを読み取って、その挙動を指定できます。

`Cargo.toml`の先頭に`cargo-features`を、`package`に`metabuild`キーを含め、
`build-dependencies`に依存関係を列挙し、metabuildパッケージが必要とするメタデータを`package.metadata`の下に追加します。
例:

```toml
cargo-features = ["metabuild"]

[package]
name = "mypackage"
version = "0.0.1"
metabuild = ["foo", "bar"]

[build-dependencies]
foo = "1.0"
bar = "1.0"

[package.metadata.foo]
extra-info = "qwerty"
```

Metabuildパッケージは、通常の`build.rs`スクリプトが行うのと同じ処理を行う、`metabuild`という名前の公開関数を持つべきです。

## 複数のビルドスクリプト {#multiple-build-scripts}
* トラッキングissue: [#14903](https://github.com/rust-lang/cargo/issues/14903)
* 元のプルリクエスト: [#15630](https://github.com/rust-lang/cargo/pull/15630)

複数のビルドスクリプトの機能を使うと、パッケージに複数のビルドスクリプトを持つことができます。

機能を有効にするには、`Cargo.toml`の先頭に`cargo-features`を含め、`multiple-build-scripts`を追加します。
ビルドスクリプトのパスを、`package.build`に配列として追加します。
例えば次のようになります。

```toml
cargo-features = ["multiple-build-scripts"]

[package]
name = "mypackage"
version = "0.0.1"
build = ["foo.rs", "bar.rs"]
```

**出力ディレクトリへのアクセス**: 各ビルドスクリプトの出力ディレクトリには、`<script-name>_OUT_DIR`を使ってアクセスできます。
  ここで`<script-name>`は、ビルドスクリプトのファイルステムをそのまま使ったものです。
  例えば、`foo/bar.rs`にあるスクリプトの場合は`bar_OUT_DIR`です。
  （コンパイル中にのみ設定され、`env!`マクロでアクセスできます）

## 任意のビルドスクリプトのメタデータ {#any-build-script-metadata}
* トラッキングissue: [#14903](https://github.com/rust-lang/cargo/issues/3544)

任意のビルドスクリプトが、`cargo::metadata=key=value`を介して環境変数を指定できるようにします。

依存するビルドスクリプトは、実行時に`CARGO_DEP_<dep>_<key>`環境変数を読み取ることで、これらのキーと値のペアにアクセスできます。
`links`を持つクレートのビルドスクリプトでは、`DEP_<links>_<key>`と`CARGO_DEP_<dep>_<key>`の両方が設定されます。

`CARGO_DEP_<dep>_<key>`の`dep`と`key`は大文字に変換され、ハイフン（`-`）はアンダースコア（`_`）に置き換えられることに注意してください。

## public-dependency
* トラッキングissue: [#44663](https://github.com/rust-lang/rust/issues/44663)

「public-dependency」機能を使うと、依存関係を「public」または「private」としてマークできます。
この機能が有効な場合、[exported_private_dependencies](../../rustc/lints/listing/warn-by-default.html#exported-private-dependencies)リントが正しく機能するように、
追加の情報がrustcに渡されます。

この機能を有効にするには、`-Zpublic-dependency`を使うか、

```sh
cargo +nightly run -Zpublic-dependency
```

`[unstable]`テーブルを使います。例えば次のようになります。

```toml
# .cargo/config.toml
[unstable]
public-dependency = true
```

`public-dependency`は`cargo-features`で有効にすることもできますが、**これは非推奨であり、間もなく削除されます**。

```toml
cargo-features = ["public-dependency"]

[dependencies]
my_dep = { version = "1.2.3", public = true }
private_dep = "2.0.0" # デフォルトでは'private'になる
```

ドキュメントの更新:
- ワークスペースの「`dependencies`テーブル」のセクションで、`workspace.dependencies`でサポートされていないフィールドとして`public`を含める
- `public`の使用に必要なMSRVは1.83（[#14507](https://github.com/rust-lang/cargo/pull/14507)を参照）

## msrv-policy
- [RFC: MSRVを考慮したリゾルバー](https://rust-lang.github.io/rfcs/3537-msrv-resolver.html)
- [#9930](https://github.com/rust-lang/cargo/issues/9930)（MSRVを考慮したリゾルバー）

[RFC 2495](https://github.com/rust-lang/rfcs/pull/2495)の下での、MSRVを考慮したcargoの機能のための包括的な不安定機能です。

### MSRVを考慮したcargo add {#msrv-aware-cargo-add}

これは、[#13608](https://github.com/rust-lang/cargo/pull/13608)により1.79で安定化されました。

### MSRVを考慮したリゾルバー {#msrv-aware-resolver}

これは、[#14639](https://github.com/rust-lang/cargo/pull/14639)により1.84で安定化されました。

### `incompatible_toolchain`エラーをリントに変換する {#convert-incompatible_toolchain-error-into-a-lint}

未実装

### `cargo add`、`cargo update`の`--update-rust-version`フラグ {#--update-rust-version-flag-for-cargo-add-cargo-update}

未実装

### `package.rust-version = "toolchain"`

未実装

### `package.rust-version = "toolchain"`を設定するように`cargo new`のテンプレートを更新する {#update-cargo-new-template-to-set-packagerust-version--toolchain}

未実装

## prerelease

* トラッキングissue: [#13290](https://github.com/rust-lang/cargo/issues/13290)
* RFC: [#3493](https://github.com/rust-lang/rfcs/pull/3493)

`-Zprerelease`フラグを使うと、プロジェクトの`Cargo.toml`でプレリリースが指定されていない場合でも、
`update --precise`でプレリリースバージョンを選択できます。

例えば、次の`Cargo.toml`を考えてみましょう。

```toml
[dependencies]
my-dependency = "0.1.1"
```

`update -Zprerelease my-dependency --precise 0.1.2-pre.0`で、`my-dependency`をプレリリースに更新できます。
これは、`0.1.2-pre.0`が`0.1.1`と互換性があるとみなされるためです。
同じ方法で`0.1.1`から`0.2.0-pre.0`にアップグレードすることはできません。
ロックされたプレリリースを維持するには、以降の`cargo`コマンドにも`-Zprerelease`を渡す必要があります。
このフラグがないと、Cargoは再び`0.1.2-pre.0`を`0.1.1`と互換性がないとみなし、
`my-dependency`を`0.1.1`にダウングレードするか、解決エラーで失敗する可能性があります。

`[patch]`エントリーを依存関係の要件と照合する際にも、同じプレリリースの照合が適用されます。

## sbom
* トラッキングissue: [#13709](https://github.com/rust-lang/cargo/pull/13709)
* RFC: [#3553](https://github.com/rust-lang/rfcs/pull/3553)

`sbom`ビルド設定を使うと、コンパイルされた各成果物とともに、いわゆるSBOMプリカーサーファイルを生成できます。
ソフトウェア部品表（SBOM）ツールは、これらの生成されたファイルを取り込んで、
他の方法では取得が困難または不可能な、cargoのビルドプロセスからの重要な情報を収集できます。

この機能を有効にするには、`.cargo/config.toml`で`sbom`フィールドを設定するか、

```toml
[unstable]
sbom = true

[build]
sbom = true
```

`CARGO_BUILD_SBOM`環境変数を`true`に設定します。
この機能は`-Z sbom`フラグの背後で利用できます。

生成される出力ファイルはJSON形式で、`<artifact>.cargo-sbom.json`という命名規則に従います。
JSONファイルには、依存関係、ターゲット、フィーチャー、使用した`rustc`コンパイラーに関する情報が含まれます。

SBOMプリカーサーファイルは、ターゲットディレクトリまたは成果物ディレクトリに引き上げられる、
すべての実行可能な出力とリンク可能な出力に対して生成されます。

### Cargoがクレートに設定する環境変数 {#environment-variables-cargo-sets-for-crates}

* `CARGO_SBOM_PATH` -- 生成されたSBOMプリカーサーファイルのリストで、プラットフォームのPATH区切り文字で区切られています。このリストは`std::env::split_paths`で分割できます。

### SBOMプリカーサーのスキーマ {#sbom-pre-cursor-schema}

```json5
{
  // スキーマのバージョン。
  "version": 1,
  // ルートクレートを指す、crates配列へのインデックス。
  "root": 0,
  // すべてのクレートの配列。同じクレートが異なる方法（異なるopt-level、
  // フィーチャーなど）でコンパイルされた場合、そのクレートが重複することがある。
  "crates": [
    {
      // 完全修飾されたパッケージID指定
      "id": "path+file:///sample-package#0.1.0",
      // ターゲットの種類のリスト: bin, lib, rlib, dylib, cdylib, staticlib, proc-macro, example, test, bench, custom-build
      "kind": ["bin"],
      // 有効になっているフィーチャーフラグ。
      "features": [],
      // このクレートの依存関係。
      "dependencies": [
        {
          // crates配列へのインデックス。
          "index": 1,
          // 依存関係の種類:
          // Normal: このクレートが生成する成果物にリンクされる依存関係。
          // Build: このクレートのビルドに使われる、コンパイル時の依存関係（ビルドスクリプトまたは手続き型マクロ）。
          "kind": "normal"
        },
        {
          // クレートは、別のクレートにnormalとbuildの両方の辺で依存することがある。
          "index": 1,
          "kind": "build"
        }
      ]
    },
    {
      "id": "registry+https://github.com/rust-lang/crates.io-index#zerocopy@0.8.16",
      "kind": ["bin"],
      "features": [],
      "dependencies": []
    }
  ],
  // コンパイルに使われたrustcに関する情報。
  "rustc": {
    // コンパイラーのバージョン
    "version": "1.86.0-nightly",
    // コンパイラーのラッパー
    "wrapper": null,
    // コンパイラーのワークスペースラッパー
    "workspace_wrapper": null,
    // rustcのコミットハッシュ
    "commit_hash": "bef3c3b01f690de16738b1c9f36470fbfc6ac623",
    // ホストのターゲットタプル
    "host": "x86_64-pc-windows-msvc",
    // 詳細なバージョン文字列: `rustc -vV`
    "verbose_version": "rustc 1.86.0-nightly (bef3c3b01 2025-02-04)\nbinary: rustc\ncommit-hash: bef3c3b01f690de16738b1c9f36470fbfc6ac623\ncommit-date: 2025-02-04\nhost: x86_64-pc-windows-msvc\nrelease: 1.86.0-nightly\nLLVM version: 19.1.7\n"
  }
}
```

## build-std
* トラッキングリポジトリ: <https://github.com/rust-lang/wg-cargo-std-aware>

`build-std`機能を使うと、Cargoはクレートグラフのコンパイルの一部として、標準ライブラリ自体をコンパイルできます。
この機能は、歴史的に「std-aware Cargo」としても知られてきました。
この機能はまだ開発のごく初期段階にあり、Cargoにとって大規模な機能追加になる可能性があります。
現在存在する最小限の形であっても、文書化するには非常に大きな機能であるため、
最新の情報を知りたい場合は、[トラッキングリポジトリ](https://github.com/rust-lang/wg-cargo-std-aware)とそのissue群を追いかけるとよいでしょう。

現在実装されている機能は、`-Z build-std`というフラグの背後にあります。
このフラグは、Cargoが、メインのビルド自体と同じプロファイルを使って、標準ライブラリをソースコードからコンパイルすべきであることを示します。
これを機能させるには、標準ライブラリのソースコードが利用可能である必要があることに注意してください。
現時点でサポートされている唯一の方法は、`rust-src`というrustupコンポーネントを追加することです。

```console
$ rustup component add rust-src --toolchain nightly
```

使い方は次のようになります。

```console
$ cargo new foo
$ cd foo
$ cargo +nightly run -Z build-std --target x86_64-unknown-linux-gnu
   Compiling core v0.0.0 (...)
   ...
   Compiling foo v0.1.0 (...)
    Finished dev [unoptimized + debuginfo] target(s) in 21.00s
     Running `target/x86_64-unknown-linux-gnu/debug/foo`
Hello, world!
```

ここでは、（`src/main.rs`がコンパイルされるのと同じように）デバッグアサーション付きのデバッグモードで標準ライブラリを再コンパイルし、
最後にすべてをリンクしました。

`-Z build-std`を使うと、stableのクレートである`core`、`std`、`alloc`、`proc_macro`が暗黙的にコンパイルされます。
`cargo test`を使っている場合は、`test`クレートもコンパイルされます。
これらのクレートの一部をサポートしない環境で作業している場合は、`-Zbuild-std`に引数を渡すこともできます。

```console
$ cargo +nightly build -Z build-std=core,alloc
```

ここでの値は、ビルドする標準ライブラリのクレートのカンマ区切りのリストです。

### 要件 {#requirements}

まとめると、現在`-Z build-std`を使うための要件のリストは次のとおりです。

* `rustup component add rust-src`でlibstdのソースコードをインストールしなければならない
* nightlyのCargoとnightlyのrustcの両方を使わなければならない
* `-Z build-std`フラグを、`cargo`のすべての呼び出しに渡さなければならない

### バグの報告と協力 {#reporting-bugs-and-helping-out}

`-Z build-std`機能は、開発のごく初期段階にあります！
Cargoのこの機能には非常に長い歴史があり、範囲も非常に大きく、これはほんの始まりにすぎません。
バグを報告したい場合は、次のいずれかに報告してください。

* Cargo --- <https://github.com/rust-lang/cargo/issues/new> --- 実装のバグについて
* トラッキングリポジトリ ---
  <https://github.com/rust-lang/wg-cargo-std-aware/issues/new> --- より大きな設計上の疑問について

また、まだ実装されていない機能を見たい場合や、何かが期待どおりに動作しない場合は、
トラッキングリポジトリの[issueトラッカー](https://github.com/rust-lang/wg-cargo-std-aware/issues)を気軽に確認し、
そこになければ新しいissueを登録してください！

### `build-std=always`

build-stdは現在、実装を移行している最中です。
UIは、`-Zbuild-std`を置き換えるcargoの設定キーで構成される予定です。

```
[build]
build-std = { when = "always", crates = "std" }
```

詳細については、[`build-std=always`のRFC](https://rust-lang.github.io/rfcs/3874-build-std-always.html#standard-library-crate-stability)を参照してください。

## build-std-features
* トラッキングリポジトリ: <https://github.com/rust-lang/wg-cargo-std-aware>

このフラグは、`-Zbuild-std`機能フラグの兄弟にあたるものです。
これは、標準ライブラリをビルドする際に、標準ライブラリ自体で有効にするフィーチャーを設定します。
現時点でデフォルトで有効になっているフィーチャーは、`backtrace`と`panic-unwind`です。
このフラグはカンマ区切りのリストを受け取り、指定された場合は、有効にするデフォルトのフィーチャーのリストをオーバーライドします。

## binary-dep-depinfo
* rustcのトラッキングissue: [#63012](https://github.com/rust-lang/rust/issues/63012)

`-Z binary-dep-depinfo`フラグは、Cargoに同じフラグを`rustc`へ転送させます。
すると`rustc`は、すべてのバイナリ依存関係のパスを（`.d`拡張子の）「dep info」ファイルに含めるようになります。
Cargoはその情報を変更検出に使います（いずれかのバイナリ依存関係が変更されると、クレートが再ビルドされます）。
主なユースケースは、コンパイラー自体のビルドです。
コンパイラーは標準ライブラリに暗黙的に依存しており、そうしなければその依存関係は変更検出の対象として追跡されません。

## checksum-freshness
* トラッキングissue: [#14136](https://github.com/rust-lang/cargo/issues/14136)

`-Z checksum-freshness`フラグは、cargoのフィンガープリントにおけるファイルのmtimeの使用を、ファイルのチェックサム値に置き換えます。
これは、mtimeの実装が不十分なシステムや、CI/CDで最も役立ちます。
チェックサムのアルゴリズムは、cargoのバージョン間で予告なく変更される可能性があります。
フィンガープリントは、cargoがクレートを再ビルドする必要があるかどうかを判断するために使われます。

当面の間、`checksum-freshness`が有効な場合でも、ビルドスクリプトが取り込むファイルには引き続きmtimeが使われます。
これは長期的な解決策を意図したものではありません。

```toml
# .cargo/config.toml
[unstable]
checksum-freshness = true

[build]
fingerprint = "content"
```

### `build.fingerprint`

* 型: 文字列
* デフォルト: `"mtime"`
* 環境変数: `CARGO_BUILD_FINGERPRINT`

ソース入力の変更に基づいて、いつビルドを行うべきかを検出するために使う方法を選択します。

* `mtime`: 入力の最終更新時刻
* `content`: 入力のチェックサム

> [!NOTE]
> これは、ビルドスクリプトの`cargo::rerun-if-changed`ディレクティブには影響しません。

## panic-abort-tests
* トラッキングissue: [#67650](https://github.com/rust-lang/rust/issues/67650)
* 元のプルリクエスト: [#7460](https://github.com/rust-lang/cargo/pull/7460)

`-Z panic-abort-tests`フラグは、テストハーネスのクレートを`-Cpanic=abort`でコンパイルするためのnightlyのサポートを有効にします。
このフラグがない場合、Cargoはテストとそれが依存するすべてのものを`-Cpanic=unwind`でコンパイルします。
これが、クレートとしての`test`が動作できる唯一の方法だからです。
しかし、[rust-lang/rust#64158]以降、`test`クレートはテストごとにプロセスを分けることで`-C panic=abort`をサポートしており、
クレートグラフを何度もコンパイルするのを避けるのに役立ちます。

この機能をCargoでどのように安定化するかは現時点では不明ですが、何らかの形で安定化したいと考えています！

[rust-lang/rust#64158]: https://github.com/rust-lang/rust/pull/64158

## target-applies-to-host
* 元のプルリクエスト: [#9322](https://github.com/rust-lang/cargo/pull/9322)
* トラッキングissue: [#9453](https://github.com/rust-lang/cargo/issues/9453)

歴史的に、環境変数や[`[target]`](config.md#target)からの`linker`と`rustflags`の設定オプションが、
ビルドスクリプト、プラグイン、その他*常に*ホストプラットフォーム向けにビルドされる成果物に対して尊重されるかどうかについて、
Cargoの挙動はやや一貫していませんでした。
`--target`が渡され*ない*場合、Cargoはビルドスクリプトに対しても、他のすべてのコンパイル成果物と同じ`linker`と`rustflags`を尊重します。
しかし、`--target`が渡さ*れた*場合、Cargoは[`[target.<host tuple>]`](config.md#targettuplelinker)の`linker`を尊重し、
`rustflags`の設定は一切取り込みません。
この二重の挙動は分かりにくいだけでなく、ホストタプルと[ターゲットタプル][target tuple]がたまたま同じであっても、
ビルドホスト上で実行されることを意図した成果物は異なる設定にすべきであるような場合に、
ビルドを正しく設定することを難しくしています。

`-Ztarget-applies-to-host`は、Cargoの設定ファイルでトップレベルの`target-applies-to-host`設定を有効にし、
ユーザーがこれらのプロパティについて異なる（そしてより一貫した）挙動を選択できるようにします。
設定ファイルで`target-applies-to-host`が未設定であるか`true`に設定されている場合は、
既存のCargoの挙動が維持されます（ただし、そのデフォルトを変更する`-Zhost-config`を参照してください）。
`false`に設定されている場合は、`--target`がCargoに渡されたかどうかに関係なく、
ホスト向けの成果物に対して`[target.<host tuple>]`、`RUSTFLAGS`、`[build]`のオプションは一切尊重されません。
ホスト上で実行されることを意図した成果物をカスタマイズするには、`[host]`（[`host-config`](#host-config)）を使ってください。

将来、より健全で一貫したデフォルトの挙動を提供するために、
`target-applies-to-host`のデフォルトが`false`になる可能性があります。

```toml
# config.toml
target-applies-to-host = false
```

```console
cargo +nightly -Ztarget-applies-to-host build --target x86_64-unknown-linux-gnu
```

## host-config
* 元のプルリクエスト: [#9322](https://github.com/rust-lang/cargo/pull/9322)
* トラッキングissue: [#9452](https://github.com/rust-lang/cargo/issues/9452)

設定ファイルの`host`キーを使うと、クロスコンパイル時にターゲットシステムではなくホストシステム上で実行しなければならない
ビルドスクリプトなどのホスト向けのビルドターゲットに、フラグを渡すことができます。
これは、汎用のテーブルと、ホストのアーキテクチャー固有のテーブルの両方をサポートしています。
一致するホストのアーキテクチャーのテーブルは、汎用のホストテーブルより優先されます。

これには、`-Zhost-config`と`-Ztarget-applies-to-host`のコマンドラインオプションが設定されており、
Cargoの設定ファイルで`target-applies-to-host = false`が設定されている必要があります。

```toml
# config.toml
[host]
linker = "/path/to/host/linker"
runner = "host-runner"
[host.x86_64-unknown-linux-gnu]
linker = "/path/to/host/arch/linker"
runner = "host-arch-runner"
rustflags = ["-Clink-arg=--verbose"]
[target.x86_64-unknown-linux-gnu]
linker = "/path/to/target/linker"
```

`host.runner`設定は、`target.<tuple>.runner`が`cargo run`/`test`/`bench`をラップするのと同様に、
ビルドスクリプトなどのホスト向けのビルドターゲットの実行をラップします。

`x86_64-unknown-linux-gnu`のホスト上でビルドする場合、`host.x86_64-unknown-linux-gnu`テーブルが優先されるため、
上記の汎用の`host`テーブルは完全に無視されます。

`-Zhost-config`を設定すると、`target-applies-to-host`のデフォルトが`true`から`false`に変わります。

```console
cargo +nightly -Ztarget-applies-to-host -Zhost-config build --target x86_64-unknown-linux-gnu
```

## unit-graph
* トラッキングissue: [#8002](https://github.com/rust-lang/cargo/issues/8002)

`--unit-graph`フラグは、任意のビルドコマンド（`build`、`check`、`run`、`test`、`bench`、`doc`など）に渡すことができ、
Cargoの内部のユニットグラフを表すJSONオブジェクトを標準出力に出力します。
実際には何もビルドされず、コマンドは出力した直後に終了します。
各「ユニット」は、コンパイラーの1回の実行に対応します。
これらのオブジェクトには、各ユニットがどのユニットに依存しているかも含まれます。

```
cargo +nightly build --unit-graph -Z unstable-options
```

この構造は、Cargoから見た依存関係の関係について、より完全な視点を提供します。
特に、「features」フィールドは、依存関係を異なるフィーチャーで複数回ビルドできる新しいフィーチャーリゾルバーをサポートしています。
`cargo metadata`は、異なる種類の依存関係間のフィーチャーの関係を根本的に表現できません。
また、フィーチャーは現在、どのコマンドを実行するか、どのパッケージとターゲットが選択されているかに依存します。
さらに、ビルドスクリプトやテストのような、パッケージ内の依存関係についての詳細も提供できます。

以下は、JSON構造の説明です。

```javascript
{
  /* JSON出力構造のバージョン。後方互換性のない変更が行われた場合、
     この値は増やされる。
  */
  "version": 1,
  /* すべてのビルドユニットの配列。 */
  "units": [
    {
      /* パッケージを示す不透明な文字列。
         パッケージに関する情報は`cargo metadata`から取得できる。
      */
      "pkg_id": "my-package 0.1.0 (path+file:///path/to/my-package)",
      /* Cargoターゲット。これらのフィールドの詳細については、
         `cargo metadata`のドキュメントを参照。
         https://doc.rust-lang.org/cargo/commands/cargo-metadata.html
      */
      "target": {
        "kind": ["lib"],
        "crate_types": ["lib"],
        "name": "my_package",
        "src_path": "/path/to/my-package/src/lib.rs",
        "edition": "2018",
        "test": true,
        "doctest": true
      },
      /* このユニットのプロファイル設定。
         これらの値は、マニフェストで定義されたプロファイルと一致しない場合がある。
         ユニットは変更されたプロファイル設定を使うことがある。例えば、"panic"
         設定は、テストでは"unwind"を強制するためにオーバーライドされることがある。
      */
      "profile": {
        /* これらの設定の由来となったプロファイル名。 */
        "name": "dev",
        /* 文字列としての最適化レベル。 */
        "opt_level": "0",
        /* 文字列としてのLTO設定。 */
        "lto": "false",
        /* 整数としてのコード生成ユニット数。
           コンパイラーのデフォルトを使う場合は`null`。
        */
        "codegen_units": null,
        /* 整数としてのデバッグ情報のレベル。
           コンパイラーのデフォルト（0）を使う場合は`null`。
        */
        "debuginfo": 2,
        /* debug-assertionsが有効かどうか。 */
        "debug_assertions": true,
        /* overflow-checksが有効かどうか。 */
        "overflow_checks": true,
        /* rpathが有効かどうか。 */
        "rpath": false,
        /* incrementalが有効かどうか。 */
        "incremental": true,
        /* パニック戦略。"unwind"または"abort"。 */
        "panic": "unwind"
      },
      /* このターゲットがどのプラットフォーム向けにビルドされるか。
         `null`の値はホスト向けであることを示す。
         それ以外の場合は、ターゲットタプルの文字列（例えば
         "x86_64-unknown-linux-gnu"）。
      */
      "platform": null,
      /* このユニットの「モード」。有効な値:

         * "test" --- `rustc`を使ってテストとしてビルドする。
         * "build" --- `rustc`を使ってビルドする。
         * "check" --- `rustc`を使って"check"モードでビルドする。
         * "doc" --- `rustdoc`を使ってビルドする。
         * "doctest" --- `rustdoc`を使ってテストする。
         * "run-custom-build" --- ビルドスクリプトの実行を表す。
      */
      "mode": "build",
      /* このユニットで有効になっているフィーチャーの、文字列の配列。 */
      "features": ["somefeat"],
      /* これが標準ライブラリのユニットかどうか。
         不安定なbuild-std機能の一部。
         設定されていない場合は`false`として扱う。
      */
      "is_std": false,
      /* このユニットの依存関係の配列。 */
      "dependencies": [
        {
          /* 依存関係の"units"配列内のインデックス。 */
          "index": 1,
          /* この依存関係が参照される名前。 */
          "extern_crate_name": "unicode_xid",
          /* この依存関係が"public"かどうか。
             不安定なpublic-dependency機能の一部。
             設定されていない場合、public-dependency機能は有効ではない。
          */
          "public": false,
          /* この依存関係がプレリュードに注入されるかどうか。
             現在はbuild-std機能で使われている。
             設定されていない場合は`false`として扱う。
          */
          "noprelude": false
        }
      ]
    },
    // ...
  ],
  /* 依存関係グラフの「ルート」である、"units"配列内の
     インデックスの配列。
  */
  "roots": [0],
}
```

## プロファイルの`rustflags`オプション {#profile-rustflags-option}
* 元のissue: [rust-lang/cargo#7878](https://github.com/rust-lang/cargo/issues/7878)
* トラッキングissue: [rust-lang/cargo#10271](https://github.com/rust-lang/cargo/issues/10271)

この機能は、rustcに直接渡されるフラグを指定するための新しいオプションを`[profile]`セクションに提供します。
これは次のように有効にできます。

```toml
cargo-features = ["profile-rustflags"]

[package]
# ...

[profile.release]
rustflags = [ "-C", "..." ]
```

Cargoの設定でプロファイルにこれを設定するには、それを有効にするために
`-Z profile-rustflags`または`[unstable]`テーブルのいずれかを使う必要があります。
例えば次のようになります。

```toml
# .cargo/config.toml
[unstable]
profile-rustflags = true

[profile.release]
rustflags = [ "-C", "..." ]
```

## プロファイルの`hint-mostly-unused`オプション {#profile-hint-mostly-unused-option}
* トラッキングissue: [#15644](https://github.com/rust-lang/cargo/issues/15644)

この機能は、rustcの`hint-mostly-unused`オプションを有効にするための新しいオプションを`[profile]`セクションに提供します。
これは主に、特定の依存関係に対して有効にするのに役立ちます。

```toml
[profile.dev.package.huge-mostly-unused-dependency]
hint-mostly-unused = true
```

この機能を有効にするには、`-Zprofile-hint-mostly-unused`を渡します。
ただし、このオプションはヒントであるため、`-Zprofile-hint-mostly-unused`を渡さずに使っても、
警告が出てプロファイルのオプションが無視されるだけです。
この機能が導入される前のバージョンのCargoでは「unused manifest key」の警告が出ますが、
それ以外はエラーにならずに機能します。
これにより、クレートの`Cargo.toml`でヒントを使っても、それをビルドするのに新しいCargoの使用を強制せずに済みます。

クレートは、`[hints]`テーブルを使って、それに依存するクレートに対してこのヒントを自動的に提供することもできます
（これも古いCargoでは無視されます）。

```toml
[hints]
mostly-unused = true
```

これにより、そのクレートはデフォルトでhint-mostly-unusedになります。
ただし、`profile`によってオーバーライドされた場合はそちらが優先され、
`profile`はビルドされているトップレベルのクレートでのみ指定できます。

### ドキュメントの更新 {#documentation-updates}

#### hint-mostly-unused

*新しい[「プロファイルの設定」のエントリー](./profiles.html#profile-settings)として*

`hint-mostly-unused`設定は、クレートのAPIの大部分が、それに依存するものから使われないことを示す
[`-Zhint-mostly-unused`フラグ][`-Zhint-mostly-unused` flag]を制御します。
このヒントは、まったく使われないアイテムのコンパイル時間を最小化しようとすることで、ビルドを高速化できます。
この基準に当てはまらないクレートに誤って適用すると、ビルドは速くなるどころか遅くなる可能性があります。

有効なオプションは次のとおりです。

* `true`: 有効
* `false`: 無効

デフォルトは、クレートの[`mostly-unused`ヒント](#mostly-unused)、
またはクレートがヒントを設定していない場合は`false`です。

これは主に、特定の依存関係に対して有効にするのに役立ちます。

```toml
[profile.dev.package.huge-mostly-unused-dependency]
hint-mostly-unused = true
```

[`blanket_hint_mostly_unused`]リントは、この設定がすべての依存関係に適用されている場合に警告します。

[`-Zhint-mostly-unused` flag]: ../../unstable-book/compiler-flags/hint-mostly-unused.html
[`blanket_hint_mostly_unused`]: lints.md#blanket_hint_mostly_unused

#### `mostly-unused`

*[「`[hints]`セクション」](./manifest.html#the-hints-section)の新しいサブセクションとして。
このセクションには、ヒントごとに1つのサブセクションが追加されることになります*

`mostly-unused`ヒントは、このクレートのAPIの大部分が、それに依存するものから使われないことを示します。
クレートは、それに依存するクレートに対してこのヒントを自動的に提供できます。

```toml
# example-dependencyのCargo.toml内
[hints]
mostly-unused = true
```

これにより、そのクレートはデフォルトで[`hint-mostly-unused`](#hint-mostly-unused)になります。
[プロファイル](profiles.md)の`hint-mostly-unused`設定は、ヒントより優先されます。
プロファイルを設定できるのは、ワークスペースルートの`Cargo.toml`と[Cargoの設定](config.md#profile)だけです。

```toml
# このパッケージは`example-dependency`の大部分を使うので、ヒントは適用されない。
[profile.dev.package.example-dependency]
hint-mostly-unused = false
```

有効な値は`true`と`false`です。
Cargoは、それ以外の値については警告を出して無視します。

ヒントは、それを設定したパッケージにのみ適用され、その依存関係には適用されません。

このヒントは、ほとんどの依存元がクレートのごく一部しか使わないと予想される場合にのみ使ってください。
そうでない場合、ヒントによって依存元のビルドが遅くなる可能性があります。

## パッケージの`min-opt-level`ヒント {#package-min-opt-level-hint}
* トラッキングissue: [#17334](https://github.com/rust-lang/cargo/issues/17334)
* RFC: [#3924](https://github.com/rust-lang/rfcs/pull/3924)

この機能は、`[hints]`テーブルに`min-opt-level`キーを追加します。
これにより、パッケージは、Cargoがそれをビルドする際に使う最も低い最適化レベルを設定できます。

```toml
[hints]
min-opt-level = 2
```

この機能を有効にするには、`-Zhint-min-opt-level`を渡します。
このフラグがない場合、Cargoは警告を出してヒントを無視します。
この機能が導入される前のバージョンのCargoでは「unused manifest key」の警告が出ますが、
それ以外はエラーにならずに機能します。
つまり、ヒントを使ってもパッケージのMSRVは変わりません。

### ドキュメントの更新 {#documentation-updates-1}

#### `min-opt-level`

*[「`[hints]`セクション」](./manifest.html#the-hints-section)の新しいサブセクションとして。
このセクションには、ヒントごとに1つのサブセクションが追加されることになります*

`min-opt-level`ヒントは、Cargoがこのパッケージをビルドする際に使う最も低い[`opt-level`](profiles.md#opt-level)を設定します。
最適化しないと非常に遅いパッケージや、最適化しないとビルドに時間がかかるパッケージがあります。
そのようなパッケージは、最小の最適化レベルを要求できます。

```toml
# example-dependencyのCargo.toml内
[hints]
min-opt-level = 2
```

有効な値は`0`、`1`、`2`、`3`です。
Cargoは、それ以外の値については警告を出して無視します。
`"s"`と`"z"`のレベルは、数値のレベルと比較できず、
またトップレベルのパッケージの方がそれらを選ぶのに適した立場にあるため、有効ではありません。

選択された[プロファイル](profiles.md)の`opt-level`がヒントより低い場合、
Cargoは代わりにヒントで指定されたレベルでパッケージをビルドします。
プロファイルの`opt-level`の方が高い場合、Cargoはより高いレベルを維持します。
これは、プロファイルの`opt-level`がデフォルトであっても、ユーザーによって設定されたものであっても同様です。
また、[ビルド依存関係](profiles.md#build-dependencies)のデフォルトである`opt-level = 0`にも適用されます。

トップレベルのパッケージは、プロファイルの[オーバーライド](profiles.md#overrides)でヒントをオーバーライドできます。
`package`テーブル、`"*"`パッケージ、または`build-override`テーブルで設定された`opt-level`はすべて、ヒントより優先されます。
プロファイルで`opt-level = "s"`または`"z"`を設定した場合もそれが優先されます。
サイズのために最適化するパッケージは、通常、その依存関係にも同じことを望むためです。

```toml
# 依存関係のヒントより低く`opt-level`を下げることはない。
[profile.dev]
opt-level = 0

# `example-dependency`パッケージのヒントをオーバーライドする。
[profile.dev.package.example-dependency]
opt-level = 0

# すべての依存関係のヒントをオーバーライドする。
[profile.dev.package."*"]
opt-level = 1
```

ヒントは、それを設定したパッケージにのみ適用され、その依存関係には適用されません。
遅いコードが依存関係の中にある場合は、その依存関係が独自のヒントを設定する必要があります。

このヒントは、パッケージを最適化することでフルビルドが速くなる場合、
またはパッケージが最適化なしでは何倍も遅くなる場合にのみ使ってください。

## rustdoc-map
* トラッキングissue: [#8296](https://github.com/rust-lang/cargo/issues/8296)

この機能は、依存関係がドキュメント化されていない場合に、
ドキュメントが別の場所でホストされている依存関係へのリンクを生成できるように、
`rustdoc`に渡される設定を追加します。
まず、`.cargo/config`に次を追加します。

```toml
[doc.extern-map.registries]
crates-io = "https://docs.rs/"
```

次に、ドキュメントをビルドする際に、次のフラグを使うと、依存関係へのリンクが[docs.rs](https://docs.rs/)を指すようになります。

```
cargo +nightly doc --no-deps -Zrustdoc-map
```

`registries`テーブルには、レジストリ名からリンク先のURLへの対応付けが含まれます。
URLには`{pkg_name}`と`{version}`というマーカーを含めることができ、それぞれ対応する値に置き換えられます。
どちらも指定されていない場合、Cargoはデフォルトで、URLの末尾に`{pkg_name}/{version}/`を追加します。

標準ライブラリへのリンクをリダイレクトするための別の設定も利用できます。
デフォルトでは、rustdocは<https://doc.rust-lang.org/nightly/>へのリンクを作成します。
この挙動を変更するには、`doc.extern-map.std`設定を使います。

```toml
[doc.extern-map]
std = "local"
```

`"local"`という値は、`rustc`のsysrootにあるドキュメントにリンクすることを意味します。
rustupを使っている場合、このドキュメントは`rustup component add rust-docs`でインストールできます。

デフォルト値は`"remote"`です。

値には、カスタムの場所を示すURLを指定することもできます。

## per-package-target
* トラッキングissue: [#9406](https://github.com/rust-lang/cargo/pull/9406)
* 元のプルリクエスト: [#9030](https://github.com/rust-lang/cargo/pull/9030)
* 元のissue: [#7004](https://github.com/rust-lang/cargo/pull/7004)

`per-package-target`機能は、マニフェストに`package.default-target`と`package.forced-target`の2つのキーを追加します。
前者は、パッケージをデフォルトで（つまり`--target`引数が渡されない場合に）特定のターゲット向けにコンパイルするようにします。
後者は、パッケージを常にそのターゲット向けにコンパイルするようにします。

例:

```toml
[package]
forced-target = "wasm32-unknown-unknown"
```

この例では、クレートは常に`wasm32-unknown-unknown`向けにビルドされます。
例えば、ホスト（またはコマンドラインで指定された）ターゲット上で動作するメインプログラムのプラグインとして使われる予定である場合などです。

## artifact-dependencies

* トラッキングissue: [#9096](https://github.com/rust-lang/cargo/pull/9096)
* 元のプルリクエスト: [#9992](https://github.com/rust-lang/cargo/pull/9992)

成果物依存関係を使うと、Cargoパッケージが`bin`、`cdylib`、`staticlib`のクレートに依存し、
それらのクレートがビルドした成果物をコンパイル時に使えるようになります。

この機能を有効にするには、`-Z bindeps`付きで`cargo`を実行します。

### artifact-dependencies: 依存関係の宣言 {#artifact-dependencies-dependency-declarations}

成果物依存関係は、`Cargo.toml`の依存関係の宣言に次のキーを追加します。

- `artifact` --- ビルドする[Cargoターゲット](cargo-targets.md)を指定します。
  通常、このフィールドがない場合、Cargoは依存関係から`[lib]`ターゲットのみをビルドします。
  このフィールドを使うと、どのターゲットをビルドし、ビルド時にバイナリとして利用可能にするかを指定できます。

  * `"bin"` --- 依存関係のマニフェストにあるすべての`[[bin]]`セクションに対応する、コンパイルされた実行可能バイナリ。
  * `"bin:<bin-name>"` --- 指定した`<bin-name>`で指定される特定のバイナリターゲットに対応する、コンパイルされた実行可能バイナリ。
  * `"cdylib"` --- 依存関係のマニフェストにある、`crate-type = ["cdylib"]`の`[lib]`セクションに対応する、C互換の動的ライブラリ。
  * `"staticlib"` --- 依存関係のマニフェストにある、`crate-type = ["staticlib"]`の`[lib]`セクションに対応する、C互換の静的ライブラリ。

  `artifact`の値は文字列にすることも、複数のターゲットを指定するために文字列の配列にすることもできます。

  例:

  ```toml
  [dependencies]
  bar = { version = "1.0", artifact = "staticlib" }
  zoo = { version = "1.0", artifact = ["bin:cat", "bin:dog"]}
  ```

- `lib` --- 依存関係のライブラリも通常のRustの`lib`依存関係としてビルドするかどうかを示すブール値です。
  このフィールドは、`artifact`が指定されている場合にのみ指定できます。

  `artifact`が指定されている場合、このフィールドのデフォルトは`false`です。
  これを`true`に設定すると、依存関係の`[lib]`ターゲットも、宣言しているパッケージがビルドされる対象のプラットフォームターゲット向けにビルドされます。
  これにより、パッケージは、成果物依存関係に加えて、通常の依存関係と同じようにRustのコードからその依存関係を使えるようになります。

  例:

  ```toml
  [dependencies]
  bar = { version = "1.0", artifact = "bin", lib = true }
  ```

- `target` --- 依存関係をビルドする対象のプラットフォームターゲットです。
  このフィールドは、`artifact`が指定されている場合にのみ指定できます。

  これが指定されていない場合のデフォルトは、依存関係の種類によって異なります。
  ビルド依存関係では、ホストターゲット向けにビルドされます。
  その他のすべての依存関係では、宣言しているパッケージがビルドされるのと同じターゲット向けにビルドされます。

  ビルド依存関係では、`"target"`という特別な値を指定することもでき、
  これはパッケージがビルドされるのと同じターゲット向けに依存関係をビルドすることを意味します。

  ```toml
  [build-dependencies]
  bar = { version = "1.0", artifact = "cdylib", target = "wasm32-unknown-unknown"}
  same-target = { version = "1.0", artifact = "bin", target = "target" }
  ```

### artifact-dependencies: 環境変数 {#artifact-dependencies-environment-variables}

成果物依存関係をビルドした後、Cargoは、成果物にアクセスするために使える次の環境変数を提供します。

- `CARGO_<ARTIFACT-TYPE>_DIR_<DEP>` --- 依存関係からのすべての成果物を含むディレクトリです。

  `<ARTIFACT-TYPE>`は依存関係に指定された`artifact`（`CDYLIB`、`STATICLIB`、`BIN`のように大文字に変換したもの）で、
  `<DEP>`は依存関係の名前です。
  他のCargoの環境変数と同様に、依存関係の名前は大文字に変換され、ダッシュはアンダースコアに置き換えられます。

  マニフェストで依存関係の名前を変更している場合、`<DEP>`は元のパッケージ名ではなく、指定した名前に対応します。

- `CARGO_<ARTIFACT-TYPE>_FILE_<DEP>_<NAME>` --- 成果物へのフルパスです。

  `<ARTIFACT-TYPE>`は依存関係に指定された`artifact`（上記と同様に大文字に変換したもの）、
  `<DEP>`は依存関係の名前（上記と同様に変換したもの）、
  `<NAME>`は依存関係からの成果物の名前です。

  `<NAME>`は、成果物を提供するクレートで指定された`name`、または指定されていない場合はクレート名から、
  一切変更されないことに注意してください。
  例えば、小文字であったり、ダッシュを含んでいたりすることがあります。

  利便性のために、成果物の名前が元のパッケージ名と一致する場合、cargoは追加で、`_<NAME>`接尾辞を省略したこの変数のコピーも提供します。
  例えば、`cmake`クレートが`cmake`という名前のバイナリを提供している場合、
  Cargoは`CARGO_BIN_FILE_CMAKE`と`CARGO_BIN_FILE_CMAKE_cmake`の両方を提供します。

依存関係の種類ごとに、これらの変数は、その種類の依存関係にアクセスできるビルドプロセスの同じ部分に提供されます。

- ビルド依存関係では、これらの変数は`build.rs`スクリプトに提供され、
  [`std::env::var_os`](https://doc.rust-lang.org/std/env/fn.var_os.html)を使ってアクセスできます。
  （OSのファイルパスと同様に、これらは有効なUTF-8である場合もそうでない場合もあります。）
- 通常の依存関係では、これらの変数はクレートのコンパイル中に提供され、[`env!`]マクロを使ってアクセスできます。
- dev-dependenciesでは、これらの変数は例、テスト、ベンチマークのコンパイル中に提供され、[`env!`]マクロを使ってアクセスできます。

[`env!`]: https://doc.rust-lang.org/std/macro.env.html

### artifact-dependencies: 例 {#artifact-dependencies-examples}

#### 例: ビルドスクリプトから実行可能バイナリを使う {#example-use-a-binary-executable-from-a-build-script}

`Cargo.toml`ファイルで、ビルドスクリプトで利用できるようにするバイナリへの依存関係を指定できます。

```toml
[build-dependencies]
some-build-tool = { version = "1.0", artifact = "bin" }
```

すると、ビルドスクリプトの中で、ビルド時にバイナリを実行できます。

```rust
fn main() {
    let build_tool = std::env::var_os("CARGO_BIN_FILE_SOME_BUILD_TOOL").unwrap();
    let status = std::process::Command::new(build_tool)
        .arg("do-stuff")
        .status()
        .unwrap();
    if !status.success() {
        eprintln!("failed!");
        std::process::exit(1);
    }
}
```

#### 例: ビルドスクリプトで_cdylib_成果物を使う {#example-use-cdylib-artifact-in-build-script}

利用する側のパッケージの`Cargo.toml`で、特定のビルドターゲット向けに`bar`ライブラリを`cdylib`としてビルドし…

```toml
[build-dependencies]
bar = { artifact = "cdylib", version = "1.0", target = "wasm32-unknown-unknown" }
```

…`build.rs`のビルドスクリプトと組み合わせます。

```rust
fn main() {
    wasm::run_file(std::env::var("CARGO_CDYLIB_FILE_BAR").unwrap());
}
```

#### 例: バイナリで_バイナリ_成果物とそのライブラリを使う {#example-use-binary-artifact-and-its-library-in-a-binary}

利用する側のパッケージの`Cargo.toml`で、`bar`バイナリを成果物として含めるためにビルドしつつ、
ライブラリとしても利用できるようにし…

```toml
[dependencies]
bar = { artifact = "bin", version = "1.0", lib = true }
```

…`main.rs`を使う実行ファイルと組み合わせます。

```rust
fn main() {
    bar::init();
    command::run(env!("CARGO_BIN_FILE_BAR"));
}
```

## publish-timeout
* トラッキングissue: [11222](https://github.com/rust-lang/cargo/issues/11222)

設定ファイルの`publish.timeout`キーを使うと、`cargo publish`が、パッケージをレジストリに送信してから
それがローカルのインデックスで利用可能になるまでの間、どのくらい待つかを制御できます。

タイムアウトを`0`にすると、チェックは一切行われません。
現在のデフォルトは`60`秒です。

これには、`-Zpublish-timeout`コマンドラインオプションが設定されている必要があります。

```toml
# config.toml
[publish]
timeout = 300  # 秒単位
```

## `cargo config`

* 元のissue: [#2362](https://github.com/rust-lang/cargo/issues/2362)
* トラッキングissue: [#9301](https://github.com/rust-lang/cargo/issues/9301)

`cargo config`サブコマンドは、cargoが読み込む設定ファイルを表示する手段を提供します。
現在は、表示する設定値を省略可能な引数として受け取る`get`サブコマンドが含まれています。

```console
cargo +nightly -Zunstable-options config get build.rustflags
```

設定値が指定されていない場合は、すべての設定値を表示します。
その他の利用可能なオプションについては、`--help`の出力を参照してください。

## rustc `--print`

* トラッキングissue: [#9357](https://github.com/rust-lang/cargo/issues/9357)

`cargo rustc --print=VAL`は、`rustc`から情報を取り出すために、`--print`フラグを`rustc`に転送します。
これは、対応する[`--print`](https://doc.rust-lang.org/rustc/command-line-arguments.html#--print-print-compiler-information)フラグ付きで`rustc`を実行し、
コンパイルせずにただちに終了します。
これをcargoのフラグとして公開することで、cargoは現在の設定に基づいて正しいターゲットとRUSTFLAGSを注入できます。

主なユースケースは、`cargo rustc --print=cfg`を実行して、適切なターゲットの、他のRUSTFLAGSの影響を受けた設定値を取得することです。


## 異なるバイナリ名 {#different-binary-name}

* トラッキングissue: [#9778](https://github.com/rust-lang/cargo/issues/9778)
* PR: [#9627](https://github.com/rust-lang/cargo/pull/9627)

`different-binary-name`機能を使うと、クレート名に課される制限に従うことなく、バイナリのファイル名を設定できます。
例えば、クレート名には`alphanumeric`文字、`-`、`_`のみを使わなければならず、空にすることはできません。

`filename`パラメーターには、バイナリの拡張子を含め**ないで**ください。
`cargo`が適切な拡張子を自分で判断し、それをバイナリに使います。

`filename`パラメーターは、マニフェストの`[[bin]]`セクションでのみ利用できます。

```toml
cargo-features = ["different-binary-name"]

[package]
name =  "foo"
version = "0.0.1"

[[bin]]
name = "foo"
filename = "007bar"
path = "src/main.rs"
```

## scrape-examples

* RFC: [#3123](https://github.com/rust-lang/rfcs/pull/3123)
* トラッキングissue: [#9910](https://github.com/rust-lang/cargo/issues/9910)

`-Z rustdoc-scrape-examples`フラグは、現在のワークスペース内のクレートから関数の呼び出しを検索するようRustdocに指示します。
それらの呼び出し箇所が、ドキュメントとして含められます。
このフラグは次のように使えます。

```
cargo doc -Z unstable-options -Z rustdoc-scrape-examples
```

デフォルトでは、Cargoは、ドキュメント化されるパッケージの例のターゲットから使用例を収集します。
`doc-scrape-examples`フラグを使うと、ターゲットごとに収集の有効・無効を個別に切り替えられます。
例えば次のようになります。

```toml
# ライブラリからの使用例の収集を有効にする
[lib]
doc-scrape-examples = true

# 例のターゲットからの使用例の収集を無効にする
[[example]]
name = "my-example"
doc-scrape-examples = false
```

**テストに関する注意:** テストターゲットで`doc-scrape-examples`を有効にしても、現在は何の効果もありません。
テストからの使用例の収集は、現在作業中です。

**dev-dependenciesに関する注意:** ライブラリをドキュメント化する際には、通常、クレートのdev-dependenciesは必要ありません。
しかし、例のターゲットにはdev-depsが必要です。
後方互換性のために、`-Z rustdoc-scrape-examples`は`cargo doc`に対してdev-depsの要件を持ち込み*ません*。
したがって、次の条件の下では、例のターゲットから使用例は収集*されません*。

1. ドキュメント化されるどのターゲットもdev-depsを必要とせず、かつ
2. ドキュメント化されるターゲットを持つクレートの少なくとも1つがdev-depsを持ち、かつ
3. すべての`[[example]]`ターゲットについて、`doc-scrape-examples`パラメーターが未設定またはfalseである。

例のターゲットから使用例を収集したい場合は、上記の条件のいずれかを満たさないようにする必要があります。
例えば、1つの例のターゲットで`doc-scrape-examples`をtrueに設定すると、
`cargo doc`のためにdev-depsがビルドされても構わないことをCargoに伝えることになります。

## rustdocのoutput-format {#output-format-for-rustdoc}

* トラッキングissue: [#13283](https://github.com/rust-lang/cargo/issues/13283)

このフラグは、`cargo rustdoc`と`cargo doc`の出力形式を決定し、`html`または`json`を受け付けます。
これにより、ツールが[rustdocの実験的なJSON形式](https://doc.rust-lang.org/nightly/nightly-rustc/rustdoc_json_types/)を利用する手段を提供します。

このフラグは次のように使えます。

```
cargo rustdoc -Z unstable-options --output-format json
cargo doc -Z unstable-options --output-format json
```

## codegen-backend

`codegen-backend`機能を使うと、プロファイルを使ってrustcが使うコード生成バックエンドを選択できます。

例:

```toml
[package]
name = "foo"

[dependencies]
serde = "1.0.117"

[profile.dev.package.foo]
codegen-backend = "cranelift"
```

Cargoの設定でプロファイルにこれを設定するには、それを有効にするために
`-Z codegen-backend`または`[unstable]`テーブルのいずれかを使う必要があります。
例えば次のようになります。

```toml
# .cargo/config.toml
[unstable]
codegen-backend = true

[profile.dev.package.foo]
codegen-backend = "cranelift"
```

## gitoxide

* トラッキングissue: [#11813](https://github.com/rust-lang/cargo/issues/11813)

「gitoxide」不安定機能を使うと、すべての、または指定したgit操作が、`git2`の代わりに`gitoxide`クレートによって行われます。

`-Zgitoxide`は現在実装されているすべての機能を有効にしますが、
`-Zgitoxide=operation[,operationN]`構文を使うと、`gitoxide`で実行するgit操作を個別に選択できます。

有効な操作は次のとおりです。

* `fetch` - すべてのフェッチを`gitoxide`で行います。これには、git依存関係とクレートのインデックスの両方が含まれます。
* `checkout` *（予定）* - フィルターとサブモジュールをサポートしたワークツリーのチェックアウト。

## git

* トラッキングissue: [#13285](https://github.com/rust-lang/cargo/issues/13285)

「git」不安定機能を使うと、`gitoxide`と`git2`の両方が、クレートのインデックスとgit依存関係のシャローフェッチを行います。

`-Zgit`は現在実装されているすべての機能を有効にしますが、
`-Zgit=operation[,operationN]`構文を使うと、操作を個別に選択できます。

有効な操作は次のとおりです。

* `shallow-index` - インデックスのシャロークローンを行います。
* `shallow-deps` - git依存関係のシャロークローンを行います。
* `checkout` - `git` CLIでgit依存関係をチェックアウトします

**シャロークローンの詳細**

* シャロークローンを有効にするには、git依存関係のフェッチには`-Zgit=shallow-deps`を、レジストリのインデックスのフェッチには`-Zgit=shallow-index`を追加します。
* シャロークローンおよびシャローチェックアウトされたgitリポジトリは、それぞれ`-shallow`という接尾辞の付いた独自のディレクトリに置かれます。つまり、
  - `~/.cargo/registry/index/*-shallow`
  - `~/.cargo/git/db/*-shallow`
  - `~/.cargo/git/checkouts/*-shallow`
* 不安定機能が有効な場合、gitリポジトリのフェッチ/クローンは常にシャローフェッチになります。これは、あらゆる場所でおおよそ`git fetch --depth 1`を行うのと同じです。
* `Cargo.lock`が存在する場合やコミット`{ rev = "…" }`を指定した場合でも、gitoxideとlibgit2は、既存のリポジトリのシャローを解除することなくシャローフェッチを行えるほど賢くなっています。

## script

* トラッキングissue: [#12207](https://github.com/rust-lang/cargo/issues/12207)

Cargoは、`.rs`ファイルを次のように直接実行できます。
```console
$ cargo +nightly -Zscript file.rs
```
ここで、`file.rs`は次のように単純なものでも構いません。
```rust
fn main() {}
```

ユーザーは、必要に応じて、モジュールレベルのコメント内の`cargo`コードフェンスでマニフェストを指定できます。例えば次のようになります。
````rust
#!/usr/bin/env -S cargo +nightly -Zscript
---cargo
[dependencies]
clap = { version = "4.2", features = ["derive"] }
---

use clap::Parser;

#[derive(Parser, Debug)]
#[clap(version)]
struct Args {
    #[clap(short, long, help = "Path to config")]
    config: Option<std::path::PathBuf>,
}

fn main() {
    let args = Args::parse();
    println!("{:?}", args);
}
````

### 単一ファイルパッケージ {#single-file-packages}

現在の複数ファイルのパッケージ（`Cargo.toml`ファイルと他の`.rs`ファイル）に加えて、
埋め込みマニフェストを含むことができる単一ファイルパッケージという概念を追加しています。
単一ファイルの`.rs`パッケージを、他の`.rs`ファイルと区別するために必要なものはありません。

単一ファイルパッケージは、`cargo test --manifest-path foo.rs`のように、`--manifest-path`で選択できます。
`Cargo.toml`とは異なり、これらのファイルは自動検出できません。

単一ファイルパッケージには、埋め込みマニフェストを含めることができます。
埋め込みマニフェストは、Rustの「フロントマター」内に`TOML`で格納されます。
フロントマターとは、ファイルの先頭にある、情報文字列の先頭に`cargo`を持つMarkdownのコードフェンスです。

推測される/デフォルトのマニフェストフィールド:
- `package.name = <slugified file stem>`
- `package.edition = <current>`。Rustのアップグレード時にスクリプトが壊れる可能性と引き換えに、
  常に埋め込みマニフェストを追加しなければならない事態を避けるためのものです
  - これを意識させるために、`edition`が指定されていない場合は警告します

許可されていないマニフェストフィールド:
- `[workspace]`、`[lib]`、`[[bin]]`、`[[example]]`、`[[test]]`、`[[bench]]`
- `package.workspace`、`package.build`、`package.links`、`package.autolib`、`package.autobins`、`package.autoexamples`、`package.autotests`、`package.autobenches`

単一ファイルパッケージのデフォルトの`CARGO_TARGET_DIR`は`$CARGO_HOME/target/<hash>`にあります。
- 同じディレクトリにある複数の単一ファイルパッケージの衝突を避けるため
- 単一ファイルパッケージの親ディレクトリが読み取り専用である場合の問題を避けるため
- ユーザーのディレクトリを散らかさないため

単一ファイルパッケージのロックファイルは`CARGO_TARGET_DIR`に置かれます。
将来、ワークスペースがサポートされると、ユーザーが永続的なロックファイルを持てるようになります。

### マニフェストコマンド {#manifest-commands}

`foo/Cargo.toml`のようなマニフェストや、`foo.rs`のような単一ファイルパッケージを、
サブコマンドなしで`cargo`コマンドに直接渡すことができます。
これは主に、`#!`行に記述することを意図したものです。

`cargo <subcommand>`の解釈の優先順位は次のとおりです。
1. 組み込みのコマンドか単一ファイルパッケージのいずれか一方
2. エイリアス
3. 外部サブコマンド

パラメーターは、次のいずれかを持つ場合にマニフェストコマンドとして識別されます。
- パスの区切り文字
- `.rs`拡張子
- ファイル名が`Cargo.toml`である

`cargo run --manifest-path <path>`と`cargo <path>`の違い
- `cargo <path>`は、カレントディレクトリではなく`<path>`の設定で実行されます。これは`cargo install --path <path>`に近い挙動です
- `cargo <path>`は、通常のデフォルトよりも1つ低い詳細度レベルで実行されます。通常の出力を得るには`-v`を渡してください。

埋め込みマニフェストを持つパッケージを実行する場合、
[`arg0`](https://doc.rust-lang.org/std/os/unix/process/trait.CommandExt.html#tymethod.arg0)はスクリプトのパスになります。
実行ファイルのパスを取得するには、[`current_exe`](https://doc.rust-lang.org/std/env/fn.current_exe.html)を参照してください。

### ドキュメントの更新 {#documentation-updates-2}

## gc

* トラッキングissue: [#12633](https://github.com/rust-lang/cargo/issues/12633)

`-Zgc`フラグは、cargoのホームディレクトリ内にあるcargoのグローバルキャッシュのガベージコレクションに関連する特定の機能を有効にするために使われます。

#### 自動gcの設定 {#automatic-gc-configuration}

`-Zgc`フラグを使うと、Cargoはガベージコレクションに関連する追加の設定オプションを読み込めるようになります。
利用可能な設定は次のとおりです。

```toml
# config.tomlファイルの例。

# グローバルキャッシュのクリーンアップに関する特定の設定を定義するためのサブテーブル。
[cache.global-clean]
# この期間より古いものは、ソースキャッシュから削除される。
max-src-age = "1 month"
# この期間より古いものは、圧縮されたクレートのキャッシュから削除される。
max-crate-age = "3 months"
# この期間より古いインデックスは、インデックスキャッシュから削除される。
max-index-age = "3 months"
# この期間より古いgitのチェックアウトは、チェックアウトキャッシュから削除される。
max-git-co-age = "1 month"
# この期間より古いgitのクローンは、gitキャッシュから削除される。
max-git-db-age = "3 months"
```

[`cache.auto-clean-frequency`]オプションは、Rust 1.88で安定化されたことに注意してください。

[`cache.auto-clean-frequency`]: config.md#cacheauto-clean-frequency

### `cargo clean`による手動のガベージコレクション {#manual-garbage-collection-with-cargo-clean}

手動での削除は、`cargo clean gc -Zgc`コマンドで行えます。
キャッシュの内容の削除は、次のいずれかのキャッシュオプションを渡すことで実行できます。

- `--max-src-age=DURATION` --- 指定した期間以上使われていないソースキャッシュのファイルを削除します。
- `--max-crate-age=DURATION` --- 指定した期間以上使われていないクレートキャッシュのファイルを削除します。
- `--max-index-age=DURATION` --- 指定した期間以上使われていないレジストリのインデックスを（その`.crate`ファイルと`src`ファイルも含めて）削除します。
- `--max-git-co-age=DURATION` --- 指定した期間以上使われていないgit依存関係のチェックアウトを削除します。
- `--max-git-db-age=DURATION` --- 指定した期間以上使われていないgit依存関係のクローンを削除します。
- `--max-download-age=DURATION` --- 指定した期間以上使われていない、ダウンロードされたキャッシュデータをすべて削除します。
- `--max-src-size=SIZE` --- キャッシュが指定したサイズを下回るまで、最も古いソースキャッシュのファイルを削除します。
- `--max-crate-size=SIZE` --- キャッシュが指定したサイズを下回るまで、最も古いクレートキャッシュのファイルを削除します。
- `--max-git-size=SIZE` --- キャッシュが指定したサイズを下回るまで、最も古いgit依存関係のキャッシュを削除します。
- `--max-download-size=SIZE` --- キャッシュが指定したサイズを下回るまで、最も古いダウンロードされたキャッシュデータを削除します。

DURATIONは、「N seconds/minutes/days/weeks/months」の形式で指定し、Nは整数です。

SIZEは、「N *suffix*」の形式で指定し、*suffix*はB、kB、MB、GB、kiB、MiB、GiBのいずれか、Nは整数または浮動小数点数です。
接尾辞が指定されていない場合、数値はバイト数です。

```sh
cargo clean gc -Zgc
cargo clean gc -Zgc --max-download-age=1week
cargo clean gc -Zgc --max-git-size=0 --max-download-size=100MB
```

## open-namespaces

* トラッキングissue: [#13576](https://github.com/rust-lang/cargo/issues/13576)

複数のパッケージが同じAPI名前空間に参加できるようにします。

これは次のように有効にできます。
```toml
cargo-features = ["open-namespaces"]

[package]
# ...
```

## panic-immediate-abort

* トラッキングissue: [#16042](https://github.com/rust-lang/cargo/issues/16042)
* 上流のトラッキングissue: [rust-lang/rust#147286](https://github.com/rust-lang/rust/issues/147286)

`panic`プロファイル設定を拡張して、[`immediate-abort`](../../rustc/codegen-options/index.html#panic)パニック戦略をサポートします。
これは次のように有効にできます。

```toml
# Cargo.toml
cargo-features = ["panic-immediate-abort"]

[package]
# ...

[profile.release]
panic = "immediate-abort"
```

Cargoの設定でプロファイルにこれを設定するには、
それを有効にするために`-Z panic-immediate-abort` CLIフラグ
または`[unstable]`テーブルのいずれかを使う必要があります。
例えば次のようになります。

```toml
# .cargo/config.toml
[unstable]
panic-immediate-abort = true

[profile.release]
panic = "immediate-abort"
```

## fine-grain-locking

* トラッキングissue: [#4282](https://github.com/rust-lang/cargo/issues/4282)

ビルドキャッシュ全体をロックする代わりに、細粒度のロックを使います。

## パスベース {#path-bases}

* トラッキングissue: [#14355](https://github.com/rust-lang/cargo/issues/14355)

`path`依存関係では、必要に応じて、`base`キーに[設定](config.md)の`[path-bases]`テーブルにあるパスベースの名前、
または[組み込みのパスベース](#built-in-path-bases)のいずれかの名前を設定することで、ベースを指定できます。
そのパスベースの値が`path`の値の前に（必要に応じてパスの区切り文字とともに）付け加えられ、
Cargoが依存関係を探す実際の場所が生成されます。

例えば、`Cargo.toml`に次のように記述されているとします。

```toml
cargo-features = ["path-bases"]

[dependencies]
foo = { base = "dev", path = "foo" }
```

設定に次の内容を含む`[path-bases]`テーブルがある場合、

```toml
[path-bases]
dev = "/home/user/dev/rust/libraries/"
```

`/home/user/dev/rust/libraries/foo`にある`path`依存関係`foo`が生成されます。

パスベースは、絶対パスでも相対パスでも構いません。
相対パスのパスベースは、そのパスベースを宣言した設定ファイルの親ディレクトリからの相対パスです。

パスベースの名前には、[英数字](https://doc.rust-lang.org/std/primitive.char.html#method.is_alphanumeric)、`-`、`_`の文字のみを使わなければならず、
[アルファベット](https://doc.rust-lang.org/std/primitive.char.html#method.is_alphabetic)で始まらなければならず、
空にすることはできません。

依存関係で使われたパスベースの名前が、設定にも組み込みのパスベースにもない場合、Cargoはエラーを発生させます。

#### 組み込みのパスベース {#built-in-path-bases}

Cargoは、`[path-bases]`テーブルで指定する必要なく使える、暗黙のパスベースを提供しています。

* `workspace` - プロジェクトが[ワークスペースまたはワークスペースメンバー](workspaces.md)である場合、
このパスベースは、ワークスペースのルートの`Cargo.toml`の親ディレクトリとして定義されます。

組み込みのパスベースの名前が設定でも宣言されている場合、Cargoは設定の値を優先します。
これにより、Cargoは互換性の問題なく新しい組み込みのパスベースを追加できます
（既存の使用箇所が組み込みの名前を覆い隠すためです）。

## native-completions
* 元のissue: [#6645](https://github.com/rust-lang/cargo/issues/6645)
* トラッキングissue: [#14520](https://github.com/rust-lang/cargo/issues/14520)

この機能は、手書きの補完スクリプトをRustネイティブのものに移行し、
新しい補完の追加、拡張、テストを容易にします。
この機能は、追加の`-Z`オプションを必要とせず、nightlyチャンネルで有効になります。

特にフィードバックを求めている領域
- エスケープやクォートが必要な引数で、正しく処理されていないもの
- 情報の不正確さ
- コマンドラインの解析のバグ
- 補完候補を報告しない引数
- 既知の問題が支障になっている場合

フィードバックは次のように分類できます。
- どの補完候補が報告されるか
  - 既知の問題: [#14520](https://github.com/rust-lang/cargo/issues/14520)、[`A-completions`](https://github.com/rust-lang/cargo/labels/A-completions)
  - [issueを報告する](https://github.com/rust-lang/cargo/issues/new)か、[挙動について議論する](https://github.com/rust-lang/cargo/issues/14520)
- シェルとの統合、コマンドラインの解析、補完の絞り込み
  - 既知の問題: [clap#3166](https://github.com/clap-rs/clap/issues/3166)、[clapの`A-completions`](https://github.com/clap-rs/clap/labels/A-completion)
  - [issueを報告する](https://github.com/clap-rs/clap/issues/new/choose)か、[挙動について議論する](https://github.com/clap-rs/clap/discussions/new/choose)

迷った場合は、[#14520](https://github.com/rust-lang/cargo/issues/14520)または[zulip](https://rust-lang.zulipchat.com/#narrow/stream/246057-t-cargo)で議論できます。

### native-completions機能の使い方: {#how-to-use-native-completions-feature}
- bash:
  `~/.local/share/bash-completion/completions/cargo`に`source <(CARGO_COMPLETE=bash cargo +nightly)`を追加します。

- zsh:
  `.zshrc`に`source <(CARGO_COMPLETE=zsh cargo +nightly)`を追加します。

- fish:
  `$XDG_CONFIG_HOME/fish/completions/cargo.fish`に`source (CARGO_COMPLETE=fish cargo +nightly | psub)`を追加します。

- elvish:
  `$XDG_CONFIG_HOME/elvish/rc.elv`に`eval (E:CARGO_COMPLETE=elvish cargo +nightly | slurp)`を追加します。

- powershell:
  `$PROFILE`に`CARGO_COMPLETE=powershell cargo +nightly | Invoke-Expression`を追加します。

## フィーチャーの統一 {#feature-unification}

* RFC: [#3692](https://github.com/rust-lang/rfcs/blob/master/text/3692-feature-unification.md)
* トラッキングissue: [#14774](https://github.com/rust-lang/cargo/issues/14774)

`-Z feature-unification`は、ワークスペース全体でフィーチャーをどのように統一するかを制御するための
`resolver.feature-unification`設定オプションを有効にします。
`-Z feature-unification`不安定フラグが有効になっていない場合、
`resolver.feature-unification`の設定は無視されます。

### `resolver.feature-unification`

* 型: 文字列
* デフォルト: `"selected"`
* 環境変数: `CARGO_RESOLVER_FEATURE_UNIFICATION`

どのパッケージが[フィーチャーの統一](../reference/features.html#feature-unification)に参加するかを指定します。

* `selected`: 現在のビルドに指定されたすべてのパッケージの依存関係のフィーチャーをマージします。
* `workspace`: 現在のビルドにどのパッケージが指定されているかに関係なく、
  すべてのワークスペースメンバーにわたって依存関係のフィーチャーをマージします。
* `package`: 依存関係のフィーチャーはパッケージごとに考慮され、
  パッケージによって異なるフィーチャーの集合が有効になる場合は、依存関係を重複してビルドすることを優先します。

## lockfile-publish-time

* 元のissue: [#5221](https://github.com/rust-lang/cargo/issues/5221)
* トラッキングissue: [#16271](https://github.com/rust-lang/cargo/issues/16271)

`cargo generate-lockfile -Zunstable-options --publish-time <time>`を使うと、
パッケージの解決において、指定した時刻より新しいパッケージは考慮されなくなります。

## パッケージのメッセージ形式 {#package-message-format}

* 元のissue: [#11666](https://github.com/rust-lang/cargo/issues/11666)
* トラッキングissue: [#15353](https://github.com/rust-lang/cargo/issues/15353)

`cargo package`の`--message-format`フラグは、出力メッセージの形式を制御します。
現在は、`--list`フラグとの組み合わせでのみ機能し、ファイル一覧の形式に影響します。
`-Zunstable-options`が必要です。
詳細については、[`cargo package --message-format`](../commands/cargo-package.md#option-cargo-package---message-format)を参照してください。

## rustdoc depinfo

* 元のissue: [#12266](https://github.com/rust-lang/cargo/issues/12266)
* トラッキングissue: [#15370](https://github.com/rust-lang/cargo/issues/15370)

`-Z rustdoc-depinfo`フラグは、rustdocのdep-infoファイルを活用して、ドキュメントを再生成する必要があるかどうかを判断します。
これを`-Z checksum-freshness`と組み合わせると、ファイルのmtimeではなくチェックサムの変更を検出できます。

## embed-metadata
* 元のプルリクエスト: [#15378](https://github.com/rust-lang/cargo/pull/15378)
* トラッキングissue: [#15495](https://github.com/rust-lang/cargo/issues/15495)

Rustのデフォルトの挙動では、クレートのメタデータを`rlib`と`dylib`の成果物に埋め込みます。
Cargoは、パイプライン化されたコンパイルを可能にするために、これらの中間成果物に対して`--emit=metadata`も渡すため、
多くのメタデータがディスク上で重複することになり、ターゲットディレクトリのディスク容量を無駄にしています。

Cagoに`-Zembed-metadata=no`を渡すと、Cargoはコンパイラーに`-Zembed-metadata=no`フラグを渡し、
rlibとdylibの成果物にメタデータを埋め込まないように指示します。
この場合、メタデータは`.rmeta`ファイルにのみ格納されます。
<!-- 翻訳者コメント: 原文の"Cago"は"Cargo"の誤記と思われますが、原文のまま残しています。 -->

```console
cargo +nightly -Zembed-metadata=no build
```

> このフラグは、`no`の挙動がデフォルトになるべきであるため、将来削除される予定であることに注意してください。

## `unstable-editions`

`cargo-features`リストの`unstable-editions`という値を使うと、`Cargo.toml`マニフェストでまだ安定していないエディションを指定できます。

```toml
cargo-features = ["unstable-editions"]

[package]
name = "my-package"
edition = "future"
```

新しいエディションが導入されると、そのエディションが安定化されるまで、`unstable-editions`機能が必要になります。

特別な「future」エディションは、開発中の新機能のための場所であり、恒久的に不安定です。
「future」エディションは、それ自体では新しい挙動を一切持ちません。
futureエディションでの各変更には、`#![feature(...)]`属性のようなオプトインが必要です。

## `fix-edition`

`-Zfix-edition`は、特にcraterを使う場合に、エディションの移行のテストを支援するための恒久的に不安定なフラグです。
これは`cargo fix`サブコマンドでのみ機能します。
これには2つの異なる形式があります。

- `-Zfix-edition=start=$INITIAL` --- この形式は、現在のエディションが指定された番号と等しいかどうかをチェックします。
  等しくない場合は、（古いエディションは無視したいので）成功として終了します。
  等しい場合は、`cargo check`と同等の処理を実行します。
  これは、craterの「start」ツールチェーンで使い、「before」ツールチェーンのベースラインを設定することを意図しています。
- `-Zfix-edition=end=$INITIAL,$NEXT` --- この形式は、現在のエディションが指定された`$INITIAL`の値と等しいかどうかをチェックします。
  等しくない場合は、成功として終了します。
  等しい場合は、`$NEXT`で指定されたエディションへのエディション移行を行います。
  その後、`Cargo.toml`を変更して適切な`cargo-features = ["unstable-edition"]`を追加し、
  `edition`フィールドを更新し、`cargo check`と同等の処理を実行して、移行が新しいエディションで機能することを検証します。

例えば次のようになります。

```console
cargo +nightly fix -Zfix-edition=end=2024,future
```

## section-timings
* 元のプルリクエスト: [#15780](https://github.com/rust-lang/cargo/pull/15780)
* トラッキングissue: [#15817](https://github.com/rust-lang/cargo/issues/15817)

この機能は、`cargo build --timings`の出力を拡張するために使えます。
これはrustcに個々のコンパイルセクションのタイミングを生成するよう指示し、
それがタイミングのHTML/JSON出力に表示されます。

```console
cargo +nightly -Zsection-timings build --timings
```

## ビルド分析 {#build-analysis}

* 元のissue: [rust-lang/rust-project-goals#332](https://github.com/rust-lang/rust-project-goals/pull/332)
* トラッキングissue: [#15844](https://github.com/rust-lang/cargo/issues/15844)

`-Zbuild-analysis`機能は、詳細なビルドの指標を記録してディスクに保持し、
過去のビルドを照会するための新しいコマンドを提供します。

有効にすると、
CargoはJSONL形式のビルドログを`$CARGO_HOME/log/`ディレクトリに書き出します。
cargoの各呼び出しは、一意のセッションIDで名前が付けられたログファイルを生成します。
これらのログには、タイミング情報、再ビルドの理由、およびその他のビルドのメタデータが含まれており、
`cargo report`サブコマンドで分析できます。

ビルド分析を有効にするには、次の[Cargoの設定](config.md)を追加します。

```toml
# config.tomlファイルの例。

[unstable]
build-analysis = true

# ビルドの指標の収集を有効にする
[build.analysis]
enabled = true
```

stableツールチェーンでこれを設定しても、未知の設定に関する警告が出るだけなので、
Cargoの設定で有効にしたままにしておいても安全です。

### `cargo report`コマンド {#cargo-report-commands}

`-Zbuild-analysis`の下で、次のコマンドが利用できます。

- `cargo report sessions` --- 以前のビルドセッションを一覧表示します。
  他のreportコマンドで使うセッションIDを見つけるために使ってください。
- `cargo report timings` --- 以前のセッションからHTMLのタイミングレポートを生成します。
  `cargo build --timings`と似ていますが、再ビルドは行いません。
- `cargo report rebuilds` --- クレートが再ビルドされた理由を報告し、
  予期しない再コンパイルの診断に役立ちます。

## compile-time-deps

手続き型マクロとビルドスクリプト（およびそれらが必要とする依存関係）のみをビルドし、
ビルドスクリプトを実行するための恒久的に不安定なフラグです。

これはrust-analyzerのようなツールで使うことを意図しており、決して安定化されることはありません。

例:

```console
cargo +nightly build --compile-time-deps -Z unstable-options
cargo +nightly check --compile-time-deps --all-targets -Z unstable-options
```

## `rustc-unicode`
* トラッキングissue: [rust#148607](https://github.com/rust-lang/rust/issues/148607)

Cargoのエラーメッセージで、`rustc`のUnicodeエラー形式を有効にします。

## rustdoc mergeable info

* 元のプルリクエスト: [#16309](https://github.com/rust-lang/cargo/pull/16309)
* トラッキングissue: [#16306](https://github.com/rust-lang/cargo/issues/16306)
* rustcのトラッキングissue: [rust-lang/rust#130676](https://github.com/rust-lang/rust/issues/130676)

`-Z rustdoc-mergeable-info`は、rustdocのマージ可能なクレート情報を活用し、
`cargo doc`が別々の出力ディレクトリからクレート間の情報
（検索インデックス、ソースファイルのインデックスなど）をマージして、
`rustdoc`を並列に実行できるようにします。

## json-target-spec
* トラッキングissue: [rust-lang/rust#151528](https://github.com/rust-lang/rust/issues/151528)

`-Z json-target-spec` CLIフラグは、[カスタムターゲット指定のJSONファイル](https://doc.rust-lang.org/nightly/rustc/targets/custom.html)をターゲットとして使う機能を有効にします。

```console
cargo +nightly build --target my-target.json -Z json-target-spec
```

これは通常、[build-std](#build-std)と組み合わせる必要があります。

## hint-msrv
* トラッキングissue: [rust-lang/rust#157574](https://github.com/rust-lang/rust/issues/157574)

-`Z hint-msrv` CLIフラグは、Cargoが`package.rust-version`をrustcに渡せるようにし、それによって出力されるリントが変わることがあります。

これはグローバルな`~/.cargo/config.toml`で設定でき、
nightlyのCargoは自動的にそれを使い、stableのCargoはその不安定なオプションを何も言わずに無視します。

```toml
[unstable]
hint-msrv = true
```

## builtin-dependencies
* トラッキングissue: [rust-lang/cargo#16960](https://github.com/rust-lang/cargo/issues/16960)
- RFC: [rust-lang/rfcs#3875](https://rust-lang.github.io/rfcs/3875-build-std-explicit-dependencies.html)

次のように、標準ライブラリのクレートへの依存関係を指定できるようにします。

```toml
[dependencies]
std = { builtin = true, optional = true }
core = { builtin = true}
```

組み込みの依存関係を明示的に指定することは、`-Zbuild-std`とよく組み合わさり、
`#[no_std]`クレートにも役立ちます。
詳細についてはRFCを参照してください。

パッケージID指定では、`builtin://.#<name>`という形式で組み込みのパッケージを参照できます。
例えば、`builtin://.#core`は組み込みのcoreパッケージを識別し、
他のソースからの「core」という名前のパッケージと区別します。

## term-graphics
* トラッキングissue: [rust-lang/rust#165164](https://github.com/rust-lang/rust/issues/165164)

`-Z term-graphics`は、Cargoと`rustc`が診断出力でグラフィカルな装飾とソースのスニペットを使うかどうかを制御するための
`term.graphics`設定オプションを有効にします。
`-Z term-graphics`不安定フラグが有効になっていない場合、
`term.term-graphics`の設定は無視されます。


### 設定への追加 {#added-to-configuration}

- 型: ブール値
- デフォルト: 自動検出
- 環境変数: `CARGO_TERM_GRAPHICS`

診断出力でのグラフィカルな装飾とソースのスニペットの使用を制御します。
これが`false`の場合の出力は、主に音声読み上げや点字ディスプレイを利用するユーザーが使えるように設計されています。


# 安定化・削除された機能 {#stabilized-and-removed-features}

## コンパイルの進捗表示 {#compile-progress}

compile-progress機能は1.30リリースで安定化されました。
進捗バーは現在、デフォルトで有効になっています。
この機能の制御の詳細については、[`term.progress`](config.md#termprogresswhen)を参照してください。

## エディション {#edition}

`Cargo.toml`での`edition`の指定は、1.31リリースで安定化されました。
このフィールドの指定の詳細については、[editionフィールド](manifest.md#the-edition-field)を参照してください。

## rename-dependency

`Cargo.toml`での名前を変更した依存関係の指定は、1.31リリースで安定化されました。
依存関係の名前の変更についての詳細は、[依存関係の名前の変更](specifying-dependencies.md#renaming-dependencies-in-cargotoml)を参照してください。

## 代替レジストリ {#alternate-registries}

代替レジストリのサポートは、1.34リリースで安定化されました。
代替レジストリについての詳細は、[レジストリの章](registries.md)を参照してください。

## オフラインモード {#offline-mode}

オフライン機能は1.36リリースで安定化されました。
オフラインモードの使い方の詳細については、[`--offline`フラグ](../commands/cargo.md#option-cargo---offline)を参照してください。

## publish-lockfile

`publish-lockfile`機能は1.37リリースで削除されました。
パッケージがバイナリターゲットを含む場合、パッケージの公開時には常に`Cargo.lock`ファイルが含まれます。
`cargo install`で`Cargo.lock`ファイルを使うには、`--locked`フラグが必要です。
詳細については、[`cargo package`](../commands/cargo-package.md)と
[`cargo install`](../commands/cargo-install.md)を参照してください。

## default-run

`default-run`機能は1.37リリースで安定化されました。
実行するデフォルトのターゲットの指定についての詳細は、[`default-run`フィールド](manifest.md#the-default-run-field)を参照してください。

## cache-messages

コンパイラーのメッセージのキャッシュは、1.40リリースで安定化されました。
コンパイラーの警告は現在、デフォルトでキャッシュされ、Cargoを再実行したときに自動的に再表示されます。

## install-upgrade

`install-upgrade`機能は1.41リリースで安定化されました。
[`cargo install`]は現在、パッケージが古くなっているように見える場合、自動的にアップグレードします。
詳細については[`cargo install`]のドキュメントを参照してください。

[`cargo install`]: ../commands/cargo-install.md

## プロファイルのオーバーライド {#profile-overrides}

プロファイルのオーバーライドは、1.41リリースで安定化されました。
オーバーライドの使い方の詳細については、[プロファイルのオーバーライド](profiles.md#overrides)を参照してください。

## 設定ファイルのプロファイル {#config-profiles}

Cargoの設定ファイルや環境変数でのプロファイルの指定は、1.43リリースで安定化されました。
設定ファイルでの[プロファイル](profiles.md)の指定についての詳細は、[設定の`[profile]`テーブル](config.md#profile)を参照してください。

## crate-versions

`-Z crate-versions`フラグは1.47リリースで安定化されました。
クレートのバージョンは現在、[`cargo doc`](../commands/cargo-doc.md)のドキュメントのサイドバーに自動的に含まれます。

## フィーチャー {#features}

`-Z features`フラグは1.51リリースで安定化されました。
新しいフィーチャーリゾルバーの使い方の詳細については、[フィーチャーリゾルバーバージョン2](features.md#feature-resolver-version-2)を参照してください。

## package-features

`-Z package-features`フラグは1.51リリースで安定化されました。
フィーチャーのCLIオプションの使い方の詳細については、[リゾルバーバージョン2のコマンドラインフラグ](features.md#resolver-version-2-command-line-flags)を参照してください。

## リゾルバー {#resolver}

`Cargo.toml`の`resolver`機能は1.51リリースで安定化されました。
リゾルバーの指定についての詳細は、[リゾルバーバージョン](resolver.md#resolver-versions)を参照してください。

## extra-link-arg

ビルドスクリプトで追加のリンカー引数を指定する`extra-link-arg`機能は、1.56リリースで安定化されました。
追加のリンカー引数の指定についての詳細は、[ビルドスクリプトのドキュメント](build-scripts.md#outputs-of-the-build-script)を参照してください。

## configurable-env

Cargoの設定で環境変数を指定する`configurable-env`機能は、1.56リリースで安定化されました。
環境変数の設定についての詳細は、[設定のドキュメント](config.html#env)を参照してください。

## rust-version

`Cargo.toml`の`rust-version`フィールドは1.56リリースで安定化されました。
`rust-version`フィールドと`--ignore-rust-version`オプションの使い方の詳細については、
[rust-versionフィールド](manifest.html#the-rust-version-field)を参照してください。

## patch-in-config

`-Z patch-in-config`フラグと、それに対応するCargoの設定ファイルでの`[patch]`セクションのサポートは、
1.56リリースで安定化されました。
詳細については[patchフィールド](config.html#patch)を参照してください。

## 2021エディション {#edition-2021}

2021エディションは1.56リリースで安定化されました。
エディションの設定についての詳細は、[`edition`フィールド](manifest.md#the-edition-field)を参照してください。
既存のプロジェクトの移行についての詳細は、[`cargo fix --edition`](../commands/cargo-fix.md)と[エディションガイド](../../edition-guide/index.html)を参照してください。


## カスタム名前付きプロファイル {#custom-named-profiles}

カスタム名前付きプロファイルは、1.57リリースで安定化されました。
詳細については、[プロファイルの章](profiles.md#custom-profiles)を参照してください。

## プロファイルの`strip`オプション {#profile-strip-option}

プロファイルの`strip`オプションは、1.59リリースで安定化されました。
詳細については、[プロファイルの章](profiles.md#strip)を参照してください。

## 将来の非互換性レポート {#future-incompat-report}

将来の非互換性レポートの生成のサポートは、1.59リリースで安定化されました。
詳細については、[将来の非互換性レポートの章](future-incompat-report.md)を参照してください。

## 名前空間付きフィーチャー {#namespaced-features}

名前空間付きフィーチャーは、1.60リリースで安定化されました。
詳細については、[フィーチャーの章](features.md#optional-dependencies)を参照してください。

## 弱い依存関係のフィーチャー {#weak-dependency-features}

弱い依存関係のフィーチャーは、1.60リリースで安定化されました。
詳細については、[フィーチャーの章](features.md#dependency-features)を参照してください。

## timings

`-Ztimings`オプションは、1.60リリースで`--timings`として安定化されました。
タイミングの出力形式のオプション
（例えば、`--timings=html`や、機械可読な`--timings=json`の出力）は、
1.94.0-nightlyで削除されました。

## config-cli

`--config` CLIオプションは1.63リリースで安定化されました。
詳細については、[設定のドキュメント](config.html#command-line-overrides)を参照してください。

## multitarget

`-Z multitarget`オプションは1.64リリースで安定化されました。
デフォルトの[ターゲットプラットフォームのタプル][target tuple]の設定についての詳細は、[`build.target`](config.md#buildtarget)を参照してください。

## crate-type

`cargo rustc`の`--crate-type`フラグは1.64リリースで安定化されました。
詳細については、[`cargo rustc`のドキュメント](../commands/cargo-rustc.md)を参照してください。


## ワークスペースの継承 {#workspace-inheritance}

ワークスペースの継承は、1.64リリースで安定化されました。
詳細については、[workspace.package](workspaces.md#the-package-table)、
[workspace.dependencies](workspaces.md#the-dependencies-table)、
[inheriting-a-dependency-from-a-workspace](specifying-dependencies.md#inheriting-a-dependency-from-a-workspace)を参照してください。

## terminal-width

`-Z terminal-width`オプションは1.68リリースで安定化されました。
Cargoが幅を自動的に検出できるターミナルから実行する場合、ターミナルの幅は常にコンパイラーに渡されます。

## sparse-registry

スパースレジストリのサポートは、1.68リリースで安定化されました。
詳細については、[レジストリプロトコル](registries.md#registry-protocols)を参照してください。

### `cargo logout`

[`cargo logout`]コマンドは1.70リリースで安定化されました。

[target tuple]: ../appendix/glossary.md#target '"target"（用語集）'
[`cargo logout`]: ../commands/cargo-logout.md

## `doctest-in-workspace`

`cargo test`の`-Z doctest-in-workspace`オプションは、1.72リリースで安定化され、デフォルトで有効になりました。
テストのコンパイルと実行における作業ディレクトリについての詳細は、
[`cargo test`のドキュメント](../commands/cargo-test.md#working-directory-of-tests)を参照してください。

## keep-going

`--keep-going`オプションは1.74リリースで安定化されました。
詳細については、例として`cargo build`の[`--keep-going`フラグ](../commands/cargo-build.html#option-cargo-build---keep-going)を参照してください。

## `[lints]`

（`-Zlints`で有効にする）[`[lints]`](manifest.html#the-lints-section)は、1.74リリースで安定化されました。

## credential-process

`-Z credential-process`機能は1.74リリースで安定化されました。

詳細については、[レジストリ認証](registry-authentication.md)のドキュメントを参照してください。

## registry-auth

`-Z registry-auth`機能は、認証情報プロバイダーが設定されているという追加の要件付きで、1.74リリースで安定化されました。

詳細については、[レジストリ認証](registry-authentication.md)のドキュメントを参照してください。

## check-cfg

`-Z check-cfg`機能は、それをデフォルトの挙動にすることで、1.80リリースで安定化されました。

カスタムのcfgの指定についての情報は、[ビルドスクリプトのドキュメント](build-scripts.md#rustc-check-cfg)を参照してください。

## 2024エディション {#edition-2024}

2024エディションは1.85リリースで安定化されました。
エディションの設定についての詳細は、[`edition`フィールド](manifest.md#the-edition-field)を参照してください。
既存のプロジェクトの移行についての詳細は、[`cargo fix --edition`](../commands/cargo-fix.md)と[エディションガイド](../../edition-guide/index.html)を参照してください。

## 自動ガベージコレクション {#automatic-garbage-collection}

古いファイルを自動的に削除する機能のサポートは、Rust 1.88で安定化されました。
詳細は[設定の章](config.md#cache)にあります。

## doctest-xcompile

doctestのクロスコンパイルは、Rust 1.89以降、無条件に有効になりました。
`cargo test`でdoctestを実行すると、`--target`フラグが尊重されるようになりました。

## package-workspace

複数パッケージの公開は、Rust 1.90.0で安定化されました。

## build-dir

`build.build-dir`のサポートは、1.91リリースで安定化されました。
build-dirの変更についての情報は、[設定のドキュメント](config.md#buildbuild-dir)を参照してください。

## Build-plan

`build`コマンドの`--build-plan`引数は、1.93.0-nightlyで削除されました。
削除の理由については、<https://github.com/rust-lang/cargo/issues/7614>を参照してください。

## config-include

`include`設定キーを介した追加の設定ファイルの読み込みのサポートは、1.93.0で安定化されました。
詳細については、[`include`設定のドキュメント](config.md#include)を参照してください。

## pubtime

`pubtime`インデックスフィールドは、Rust 1.94.0で安定化されました。

## feature-metadata

* トラッキングissue: [#14157](https://github.com/rust-lang/cargo/issues/14157)
* RFC: [#3416](https://github.com/rust-lang/rfcs/blob/master/text/3416-feature-metadata.md)

これにより、メタデータテーブルを使ってフィーチャーを定義できるようになります。

```toml
cargo-features = ["feature-metadata"]

[package]
# ...

[features]
# `foo = []`と同じ
foo = { enables = [] }
```

必須の`enables`フィールドは、文字列の配列の構文と同等です。

`feature-metadata`が有効な場合、`cargo metadata --format-version 1`には、
既存の`features`フィールドと並んで`features_v2`フィールドが含まれます。
これは、すべてのフィーチャーを、`enables`配列とその他のメタデータフィールドを持つオブジェクトとして反映したものです。

```json
"features_v2": {
  "foo": { "enables": [] },
  "serde": {
    "enables": ["dep:serde"],
    "doc": "Enables support for serialization via serde."
  }
}
```

その他のメタデータフィールドについては、以下のサブセクションを参照してください。

### feature-documentation

* トラッキングissue: [#17445](https://github.com/rust-lang/cargo/issues/17445)
* RFC: [#3485](https://github.com/rust-lang/rfcs/blob/master/text/3485-feature-documentation.md)

これにより、フィーチャーのドキュメントを提供する`doc`フィールドがフィーチャーのテーブルに追加されます。

```toml
cargo-features = ["feature-metadata"]

[package]
# ...

[features.serde]
enables = []
doc = "Enables support for serialization and deserialization via serde."
```

ドキュメントは、ツールによって利用・表示されることがあります。
Rustのドキュメントコメントと同様に、複数行のTOML文字列にすることができ、複数の段落を含めたり、Markdownのマークアップを使ったりできます。
ツールは状況によっては最初の段落しか表示しないことがあるため、
最初の段落は比較的短くし、説明の残りの部分がなくても意味が通じるようにすべきです。

## lockfile-path

`resolver.lockfile-path`設定フィールドのサポートは、Rust 1.97.0で安定化されました。

## warnings

`build.warnings`設定フィールドは、Rust 1.97で安定化されました。

## update-breaking

`cargo update -Zunstable-options --breaking`フラグは、1.99-nightlyで削除されました。
削除の理由については、<https://github.com/rust-lang/cargo/pull/17333>を参照してください。

## build-dir-new-layout

新しいbuild-dirのファイルシステムレイアウトは、1.100.0リリースで安定化されました。

## `[lints.cargo]`

Cargoのリントシステムと`[lints.cargo]`テーブルは、Rust 1.100で安定化されました。
Cargoのリントの設定についての情報は、[リントの章](lints.md)と[lintsセクション](manifest.md#the-lints-section)を参照してください。

## min-publish-age

依存関係の解決のための公開からの最小経過時間の設定は、Rust 1.100で安定化されました。
詳細については、[公開からの最小経過時間の設定](config.md#registryglobal-min-publish-age)と
[リゾルバーの挙動](resolver.md#publish-age)を参照してください。

## asymmetric-token

`-Z asymmetric-token`フラグと`cargo:paseto`認証情報プロバイダーは、1.100-nightlyで削除されました。
削除の理由については、<https://github.com/rust-lang/cargo/pull/17333>を参照してください。

## trim-paths

`trim-paths`プロファイルオプションは、Rust 1.101で安定化されました。
詳細については、[`trim-paths`プロファイル設定](profiles.md#trim-paths)を参照してください。

## mem-stats

`--timings`のHTML出力でのピークメモリー使用量の報告は、Rust 1.103で安定化されました。
詳細については、[timingsのドキュメント](timings.md#reading-the-graphs)を参照してください。
