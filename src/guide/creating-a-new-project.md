# 新しいパッケージの作成 {#creating-a-new-package}

Cargoで新しい[パッケージ][def-package]を始めるには、`cargo new`を使用します。

```console
$ cargo new hello_world --bin
```

ここではバイナリプログラムを作成するので`--bin`を渡しています。ライブラリを作成する場合は`--lib`を渡します。これはデフォルトで新しい`git`リポジトリも初期化します。そうしたくない場合は、`--vcs none`を渡してください。

Cargoが何を生成したか見てみましょう。

```console
$ cd hello_world
$ tree .
.
├── Cargo.toml
└── src
    └── main.rs

1 directory, 2 files
```

`Cargo.toml`をもっと詳しく見てみましょう。

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]

```

これは[***マニフェスト***][def-manifest]と呼ばれ、Cargoがパッケージをコンパイルするために必要なすべてのメタデータが含まれています。このファイルは[TOML]形式（発音は/tɑməl/）で書かれています。

`src/main.rs`の内容は次のとおりです。

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargoは「hello world」プログラム、つまり[*バイナリクレート*][def-crate]を生成してくれました。これをコンパイルしてみましょう。

```console
$ cargo build
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

そして実行します。

```console
$ ./target/debug/hello_world
Hello, world!
```

`cargo run`を使って、コンパイルと実行を1ステップで行うこともできます（前回のコンパイル以降に変更を加えていない場合、`Compiling`の行は表示されません）。

```console
$ cargo run
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
     Running `target/debug/hello_world`
Hello, world!
```

新しいファイル`Cargo.lock`ができていることに気づくでしょう。これには依存関係に関する情報が含まれています。まだ依存関係がないので、あまり面白いものではありません。

リリースの準備ができたら、`cargo build --release`を使って、最適化を有効にしてファイルをコンパイルできます。

```console
$ cargo build --release
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

`cargo build --release`は、生成されたバイナリを`target/debug`ではなく`target/release`に置きます。

開発時はデバッグモードでのコンパイルがデフォルトです。コンパイラーが最適化を行わないためコンパイル時間は短くなりますが、コードの実行は遅くなります。リリースモードはコンパイルに時間がかかりますが、コードの実行は速くなります。

[TOML]: https://toml.io/
[def-crate]:     ../appendix/glossary.md#crate     '"crate"（用語集の項目）'
[def-manifest]:  ../appendix/glossary.md#manifest  '"manifest"（用語集の項目）'
[def-package]:   ../appendix/glossary.md#package   '"package"（用語集の項目）'
