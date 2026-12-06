# Cargoブック {#the-cargo-book}

![Cargoのロゴ](images/Cargo-Logo-Small.png)

Cargoは[Rust]の[*パッケージマネージャー*][def-package-manager]です。CargoはRustの[パッケージ][def-package]の
依存関係をダウンロードし、パッケージをコンパイルし、配布可能なパッケージを作成し、それらを
Rustコミュニティの[*パッケージレジストリ*][def-package-registry]である[crates.io]にアップロードします。この本には
[GitHub]で貢献できます。

## セクション {#sections}

**[入門](getting-started/index.md)**

Cargoを使い始めるには、Cargo（とRust）をインストールし、最初の
[*クレート*][def-crate]をセットアップします。

**[Cargoガイド](guide/index.md)**

このガイドでは、Cargoを使ってRustパッケージを開発するために
知っておくべきことをすべて説明します。

**[Cargoリファレンス](reference/index.md)**

このリファレンスでは、Cargoのさまざまな分野の詳細を扱います。

**[Cargoコマンド](commands/index.md)**

これらのコマンドを使うと、コマンドラインインターフェースを通じてCargoを操作できます。

**[よくある質問](faq.md)**

**付録：**
* [用語集](appendix/glossary.md)
* [Git認証](appendix/git-authentication.md)

**その他のドキュメント：**
* [変更履歴](CHANGELOG.md)
  --- 各リリースにおけるCargoの変更点に関する詳細な記録。
* [Rustドキュメントのウェブサイト](https://doc.rust-lang.org/) --- 公式の
  Rustドキュメントとツールへのリンク。

[def-crate]:            ./appendix/glossary.md#crate            '"crate"（用語集の項目）'
[def-package]:          ./appendix/glossary.md#package          '"package"（用語集の項目）'
[def-package-manager]:  ./appendix/glossary.md#package-manager  '"package manager"（用語集の項目）'
[def-package-registry]: ./appendix/glossary.md#package-registry '"package registry"（用語集の項目）'
[rust]: https://www.rust-lang.org/
[crates.io]: https://crates.io/
[GitHub]: https://github.com/rust-lang/cargo/tree/master/doc/book
