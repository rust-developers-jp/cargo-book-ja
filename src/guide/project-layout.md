# パッケージのレイアウト {#package-layout}

Cargoはファイル配置の規約を用いることで、新しいCargo[パッケージ][def-package]に取り掛かりやすくしています。

```text
.
├── Cargo.lock
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── main.rs
│   └── bin/
│       ├── named-executable.rs
│       ├── another-executable.rs
│       └── multi-file-executable/
│           ├── main.rs
│           └── some_module.rs
├── benches/
│   ├── large-input.rs
│   └── multi-file-bench/
│       ├── main.rs
│       └── bench_module.rs
├── examples/
│   ├── simple.rs
│   └── multi-file-example/
│       ├── main.rs
│       └── ex_module.rs
└── tests/
    ├── some-integration-tests.rs
    └── multi-file-test/
        ├── main.rs
        └── test_module.rs
```

* `Cargo.toml`と`Cargo.lock`は、パッケージのルート（*パッケージルート*）に置かれます。
* ソースコードは`src`ディレクトリに置きます。
* デフォルトのライブラリファイルは`src/lib.rs`です。
* デフォルトの実行ファイルは`src/main.rs`です。
    * その他の実行ファイルは`src/bin/`に置くことができます。
* ベンチマークは`benches`ディレクトリに置きます。
* サンプルは`examples`ディレクトリに置きます。
* 結合テストは`tests`ディレクトリに置きます。

バイナリ、サンプル、ベンチマーク、結合テストが複数のソースファイルで構成される場合は、`src/bin`、`examples`、`benches`、`tests`のいずれかのディレクトリ内のサブディレクトリに、`main.rs`ファイルと追加の[*モジュール*][def-module]を置きます。実行ファイルの名前はディレクトリ名になります。

> [!NOTE]
> 慣例により、バイナリ、サンプル、ベンチマーク、結合テストは、互換性上の理由（例：既存のバイナリ名との互換性）がない限り、`kebab-case`の命名スタイルに従います。それらのターゲット内のモジュールは、[Rustの標準](https://rust-lang.github.io/rfcs/0430-finalizing-naming-conventions.html)に従って`snake_case`にします。

Rustのモジュールシステムについて詳しくは、[the book][book-modules]を参照してください。
<!-- 翻訳者コメント: 「the book」は、Rustの公式書籍『The Rust Programming Language』の通称です。 -->

ターゲットを手動で設定する方法の詳細については、[ターゲットの設定][Configuring a target]を参照してください。Cargoがターゲット名を自動的に推測する方法を制御することについての詳細は、[ターゲットの自動検出][Target auto-discovery]を参照してください。

[book-modules]: ../../book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[Configuring a target]: ../reference/cargo-targets.md#configuring-a-target
[def-package]:           ../appendix/glossary.md#package          '"package"（用語集の項目）'
[def-module]:            ../appendix/glossary.md#module           '"module"（用語集の項目）'
[Target auto-discovery]: ../reference/cargo-targets.md#target-auto-discovery
