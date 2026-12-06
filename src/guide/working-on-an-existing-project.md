# 既存のCargoパッケージでの作業 {#working-on-an-existing-cargo-package}

Cargoを使用している既存の[パッケージ][def-package]をダウンロードした場合、作業を始めるのはとても簡単です。

まず、どこかからパッケージを入手します。この例では、GitHubのリポジトリからクローンした`regex`を使用します。

```console
$ git clone https://github.com/rust-lang/regex.git
$ cd regex
```

ビルドするには、`cargo build`を使用します。

```console
$ cargo build
   Compiling regex v1.5.0 (file:///path/to/package/regex)
```

これにより、すべての依存関係が取得されてビルドされ、パッケージもあわせてビルドされます。

[def-package]:  ../appendix/glossary.md#package  '"package"（用語集の項目）'
