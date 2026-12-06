# テスト {#tests}

Cargoは`cargo test`コマンドでテストを実行できます。Cargoは2つの場所で実行するテストを探します。各`src`ファイル内と、`tests/`内のテストです。`src`ファイル内のテストは、単体テストと[ドキュメンテーションテスト][documentation tests]であるべきです。`tests/`内のテストは、結合テスト形式のテストであるべきです。そのため、`tests`内のファイルでは自分のクレートをインポートする必要があります。

以下は、現在テストが1つもない[パッケージ][def-package]で`cargo test`を実行した例です。

```console
$ cargo test
   Compiling regex v1.5.0 (https://github.com/rust-lang/regex.git#9f9f693)
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
     Running target/test/hello_world-9c2b65bbb79eabce

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

パッケージにテストがあれば、正しいテスト数とともにより多くの出力が表示されます。

フィルターを渡して、特定のテストを実行することもできます。

```console
$ cargo test foo
```

これにより、名前に`foo`を含むすべてのテストが実行されます。

`cargo test`は追加のチェックも実行します。含まれているサンプルがコンパイルできることを確認するために、それらをコンパイルします。また、ドキュメンテーションコメント内のコードサンプルがコンパイルできることを確認するために、ドキュメンテーションテストも実行します。テストの書き方と構成の概要については、Rustドキュメントの[テストガイド][testing]を参照してください。Cargoにおけるさまざまなスタイルのテストについて詳しくは、[Cargoターゲット：テスト][Cargo Targets: Tests]を参照してください。

[documentation tests]: ../../rustdoc/write-documentation/documentation-tests.html
[def-package]:  ../appendix/glossary.md#package  '"package"（用語集の項目）'
[testing]: ../../book/ch11-00-testing.html
[Cargo Targets: Tests]: ../reference/cargo-targets.html#tests
