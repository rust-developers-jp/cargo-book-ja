# フィーチャーの例 {#features-examples}

以下は、フィーチャーが実際に使われている実例をいくつか示したものです。

## ビルド時間とファイルサイズの最小化 {#minimizing-build-times-and-file-sizes}

一部のパッケージは、フィーチャーが有効になっていない場合にクレートのサイズを減らし、
コンパイル時間を短縮するためにフィーチャーを使用しています。例をいくつか挙げます。

* [`syn`]は、Rustコードをパースするための人気のクレートです。非常に人気があるため、
  多くのプロジェクトに影響を与えることから、コンパイル時間を短縮することが有益です。
  含まれるコードの量を最小化するために使えるフィーチャーの[明確に文書化された一覧][syn-features]が
  あります。
* [`regex`]には、[よく文書化された][regex-docs][いくつかのフィーチャー][regex-features]があります。
  Unicodeサポートを除外すると、大きなテーブルをいくつか取り除けるため、
  生成されるファイルのサイズを削減できます。
* [`winapi`]には、サポートするWindows APIバインディングを制限する
  [多数の][winapi-features]フィーチャーがあります。
* [`web-sys`]も`winapi`と同様の例で、フィーチャーを使って制限される
  [膨大な範囲][web-sys-features]のAPIバインディングを提供しています。

[`winapi`]: https://crates.io/crates/winapi
[winapi-features]: https://github.com/retep998/winapi-rs/blob/0.3.9/Cargo.toml#L25-L431
[`regex`]: https://crates.io/crates/regex
[`syn`]: https://crates.io/crates/syn
[syn-features]: https://docs.rs/syn/1.0.54/syn/#optional-features
[regex-features]: https://github.com/rust-lang/regex/blob/1.4.2/Cargo.toml#L33-L101
[regex-docs]: https://docs.rs/regex/1.4.2/regex/#crate-features
[`web-sys`]: https://crates.io/crates/web-sys
[web-sys-features]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/crates/web-sys/Cargo.toml#L32-L1395

## 動作の拡張 {#extending-behavior}

[`serde_json`]パッケージには[`preserve_order`フィーチャー][serde_json-preserve_order]があり、
これはJSONマップの[動作を変更して][serde_json-code]、キーが挿入された順序を
保持するようにします。新しい動作を実装するために、オプショナルな依存関係である
[`indexmap`]を有効にしていることに注目してください。

このように動作を変更する場合は、その変更が[SemVer互換][SemVer compatible]であることを
確認するよう注意してください。つまり、フィーチャーを有効にしても、
通常フィーチャーを無効にした状態でビルドされるコードが壊れてはいけません。

[`serde_json`]: https://crates.io/crates/serde_json
[serde_json-preserve_order]: https://github.com/serde-rs/json/blob/v1.0.60/Cargo.toml#L53-L56
[SemVer compatible]: features.md#semver-compatibility
[serde_json-code]: https://github.com/serde-rs/json/blob/v1.0.60/src/map.rs#L23-L26
[`indexmap`]: https://crates.io/crates/indexmap

## `no_std`のサポート {#no_std-support}

一部のパッケージは、[`no_std`]環境と`std`環境の両方をサポートしたいと考えています。これは
組み込みプラットフォームやリソースに制約のあるプラットフォームをサポートしつつ、
完全な標準ライブラリをサポートするプラットフォームでは拡張された機能を
利用できるようにするのに役立ちます。

[`wasm-bindgen`]パッケージは、[デフォルトで有効][wasm-bindgen-default]になっている
[`std`フィーチャー][wasm-bindgen-std]を定義しています。ライブラリの先頭では、
[`no_std`属性を無条件に有効にしています][wasm-bindgen-no_std]。これにより、
`std`と[`std`プレリュード][`std` prelude]が自動的にスコープに入らないようになります。
そして、コード内のさまざまな箇所（[例1][wasm-bindgen-cfg1]、
[例2][wasm-bindgen-cfg2]）で、`#[cfg(feature = "std")]`属性を使って
`std`を必要とする追加機能を条件付きで有効にしています。

[`no_std`]: ../../reference/names/preludes.html#the-no_std-attribute
[`wasm-bindgen`]: https://crates.io/crates/wasm-bindgen
[`std` prelude]: ../../std/prelude/index.html
[wasm-bindgen-std]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/Cargo.toml#L25
[wasm-bindgen-default]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/Cargo.toml#L23
[wasm-bindgen-no_std]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/lib.rs#L8
[wasm-bindgen-cfg1]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/lib.rs#L270-L273
[wasm-bindgen-cfg2]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/lib.rs#L67-L75

## 依存関係のフィーチャーの再エクスポート {#re-exporting-dependency-features}

依存関係のフィーチャーを再エクスポートすると便利な場合があります。これにより、
そのクレートに依存するユーザーは、依存関係を直接指定することなく、
それらのフィーチャーを制御できます。例えば、[`regex`]は[`regex_syntax`][regex_syntax-features]
パッケージの[フィーチャーを再エクスポートしています][regex-re-export]。`regex`のユーザーは
`regex_syntax`パッケージについて知る必要はありませんが、それに含まれるフィーチャーには
アクセスできます。

[regex-re-export]: https://github.com/rust-lang/regex/blob/1.4.2/Cargo.toml#L65-L89
[regex_syntax-features]: https://github.com/rust-lang/regex/blob/1.4.2/regex-syntax/Cargo.toml#L17-L32

## Cライブラリのベンダリング {#vendoring-of-c-libraries}

一部のパッケージは、一般的なCライブラリへのバインディングを提供しています
（[「sys」クレート][sys]と呼ばれることもあります）。こうしたパッケージでは、
システムにインストールされたCライブラリを使うか、ソースからビルドするかを選べることがあります。
例えば、[`openssl`]パッケージには[`vendored`フィーチャー][openssl-vendored]があり、
これは[`openssl-sys`]の対応する`vendored`フィーチャーを有効にします。
`openssl-sys`のビルドスクリプトには[条件付きのロジック][openssl-sys-cfg]があり、
システムのバージョンを使う代わりに、OpenSSLのソースコードのローカルコピーから
ビルドするようにします。

[`curl-sys`]パッケージも別の例で、[`static-curl`
フィーチャー][curl-sys-static]によってlibcurlをソースからビルドします。
また、[`force-system-lib-on-osx`][curl-sys-macos]フィーチャーもあり、
これはstatic-curlの設定を上書きして、[システムのlibcurlを使用する][curl-sys-macos-code]ことを
強制します。

[`openssl`]: https://crates.io/crates/openssl
[`openssl-sys`]: https://crates.io/crates/openssl-sys
[sys]: build-scripts.md#-sys-packages
[openssl-vendored]: https://github.com/sfackler/rust-openssl/blob/openssl-v0.10.31/openssl/Cargo.toml#L19
[build script]: build-scripts.md
[openssl-sys-cfg]: https://github.com/sfackler/rust-openssl/blob/openssl-v0.10.31/openssl-sys/build/main.rs#L47-L54
[`curl-sys`]: https://crates.io/crates/curl-sys
[curl-sys-static]: https://github.com/alexcrichton/curl-rust/blob/0.4.34/curl-sys/Cargo.toml#L49
[curl-sys-macos]: https://github.com/alexcrichton/curl-rust/blob/0.4.34/curl-sys/Cargo.toml#L52
[curl-sys-macos-code]: https://github.com/alexcrichton/curl-rust/blob/0.4.34/curl-sys/build.rs#L15-L20

## フィーチャーの優先順位 {#feature-precedence}

パッケージによっては、相互に排他的なフィーチャーを持つ場合があります。これに対処する
方法の1つは、あるフィーチャーを別のフィーチャーより優先することです。[`log`]パッケージが
その例です。[ここ][log-docs]で説明されているように、コンパイル時に最大ログレベルを選択するための
[いくつかのフィーチャー][log-features]があります。[`cfg-if`]を使って[優先順位を
選択しています][log-cfg-if]。複数のフィーチャーが有効になっている場合、より高い「max」
レベルがより低いレベルよりも優先されます。

[`log`]: https://crates.io/crates/log
[log-features]: https://github.com/rust-lang/log/blob/0.4.11/Cargo.toml#L29-L42
[log-docs]: https://docs.rs/log/0.4.11/log/#compile-time-filters
[log-cfg-if]: https://github.com/rust-lang/log/blob/0.4.11/src/lib.rs#L1422-L1448
[`cfg-if`]: https://crates.io/crates/cfg-if

## 手続きマクロのコンパニオンパッケージ {#proc-macro-companion-package}

一部のパッケージには、それと密接に結びついた手続きマクロがあります。しかし、
すべてのユーザーが手続きマクロを使う必要があるわけではありません。手続きマクロを
オプショナルな依存関係にすることで、それを含めるかどうかを簡単に選べるようになります。
手続きマクロのバージョンを親パッケージと同期させておく必要がある場合もあり、
ユーザーに両方の依存関係を指定させて同期を保たせることは避けたいため、
これは有用です。

その例が[`serde`]で、[`serde_derive`]手続きマクロを有効にする[`derive`][serde-derive]
フィーチャーを持っています。`serde_derive`クレートは`serde`と非常に強く結びついているため、
両者の同期を確実にするために[等号によるバージョン要件][serde-equals]を使用しています。

[`serde`]: https://crates.io/crates/serde
[`serde_derive`]: https://crates.io/crates/serde_derive
[serde-derive]: https://github.com/serde-rs/serde/blob/v1.0.118/serde/Cargo.toml#L34-L35
[serde-equals]: https://github.com/serde-rs/serde/blob/v1.0.118/serde/Cargo.toml#L17

## nightly限定のフィーチャー {#nightly-only-features}

一部のパッケージは、Rustの[nightlyチャンネル][nightly channel]でのみ利用可能なAPIや
言語機能を試したいと考えています。しかし、ユーザーにもnightlyチャンネルの使用を
要求したくはないかもしれません。その例が[`wasm-bindgen`]で、
[`nightly`フィーチャー][wasm-bindgen-nightly]を持っています。これは、この文書の執筆時点で
nightlyチャンネルでのみ利用可能な[`Unsize`]マーカートレイトを使用する
[拡張API][wasm-bindgen-unsize]を有効にします。

クレートのルートでは、[`cfg_attr`を使ってnightlyの
機能を有効にしている][wasm-bindgen-cfg_attr]ことに注意してください。[`feature`属性][`feature` attribute]は
Cargoのフィーチャーとは無関係であり、実験的な言語機能をオプトインで使うために
使用されることに留意してください。

[`rand`]パッケージの[`simd_support`フィーチャー][rand-simd_support]も別の例で、
nightlyチャンネルでのみビルドできる依存関係に依存しています。

[`wasm-bindgen`]: https://crates.io/crates/wasm-bindgen
[nightly channel]: ../../book/appendix-07-nightly-rust.html
[wasm-bindgen-nightly]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/Cargo.toml#L27
[wasm-bindgen-unsize]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/closure.rs#L257-L269
[`Unsize`]: ../../std/marker/trait.Unsize.html
[wasm-bindgen-cfg_attr]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/lib.rs#L11
[`feature` attribute]: ../../unstable-book/index.html
[`rand`]: https://crates.io/crates/rand
[rand-simd_support]: https://github.com/rust-random/rand/blob/0.7.3/Cargo.toml#L40

## 実験的なフィーチャー {#experimental-features}

一部のパッケージには、APIの安定性を約束することなく試したい新しい機能があります。
そのようなフィーチャーは通常、実験的なものであると文書化されており、そのため将来、
マイナーリリースであっても変更されたり壊れたりする可能性があります。その例が[`async-std`]
パッケージで、[`unstable`フィーチャー][async-std-unstable]を持っています。これは、
ユーザーがオプトインで使用できるものの、まだ完全には信頼できる状態にない可能性がある
[新しいAPIを制御しています][async-std-gate]。

[`async-std`]: https://crates.io/crates/async-std
[async-std-unstable]: https://github.com/async-rs/async-std/blob/v1.8.0/Cargo.toml#L38-L42
[async-std-gate]: https://github.com/async-rs/async-std/blob/v1.8.0/src/macros.rs#L46
