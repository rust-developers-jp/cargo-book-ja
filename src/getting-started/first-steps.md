# Cargoの第一歩 {#first-steps-with-cargo}

このセクションでは、`cargo`コマンドラインツールの概要を簡単に紹介します。
新しい[***パッケージ***][def-package]を生成する機能、パッケージ内の
[***クレート***][def-crate]をコンパイルする機能、
そしてできあがったプログラムを実行する機能を実演します。

Cargoで新しいパッケージを始めるには、`cargo new`を使います：

```console
$ cargo new hello_world
```

Cargoはデフォルトで`--bin`を使い、バイナリプログラムを作成します。ライブラリを作成する場合は、
代わりに`--lib`を渡します。

Cargoが何を生成したか見てみましょう：

```console
$ cd hello_world
$ tree .
.
├── Cargo.toml
└── src
    └── main.rs

1 directory, 2 files
```

始めるにはこれだけで十分です。まずは`Cargo.toml`を見てみましょう：

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
```

これは[***マニフェスト***][def-manifest]と呼ばれ、
Cargoがパッケージをコンパイルするために必要なすべてのメタデータが含まれています。

`src/main.rs`の内容は次のとおりです：

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargoは「hello world」プログラム、別名
[***バイナリクレート***][def-crate]を生成してくれました。コンパイルしてみましょう：

```console
$ cargo build
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

そして実行します：

```console
$ ./target/debug/hello_world
Hello, world!
```

`cargo run`を使えば、コンパイルと実行を一度に行うこともできます：

```console
$ cargo run
     Fresh hello_world v0.1.0 (file:///path/to/package/hello_world)
   Running `target/hello_world`
Hello, world!
```

## さらに先へ {#going-further}

Cargoの使い方の詳細については、[Cargoガイド](../guide/index.md)を参照してください

[def-crate]:     ../appendix/glossary.md#crate     '「クレート」（用語集の項目）'
[def-manifest]:  ../appendix/glossary.md#manifest  '「マニフェスト」（用語集の項目）'
[def-package]:   ../appendix/glossary.md#package   '「パッケージ」（用語集の項目）'
