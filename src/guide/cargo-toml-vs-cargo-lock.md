# Cargo.tomlとCargo.lock {#cargotoml-vs-cargolock}

`Cargo.toml`と`Cargo.lock`は、2つの異なる目的を果たします。それらについて説明する前に、概要を示します。

* `Cargo.toml`は依存関係を大まかに記述するためのもので、あなたが書くものです。
* `Cargo.lock`には依存関係に関する正確な情報が含まれています。これはCargoによって管理され、手動で編集すべきではありません。

迷ったときは、`Cargo.lock`をバージョン管理システム（例：Git）にチェックインしてください。その理由と代替案についてより深く理解するには、[FAQの「なぜCargo.lockをバージョン管理に含めるのか？」](../faq.md#why-have-cargolock-in-version-control)を参照してください。これを[最新の依存関係の検証](continuous-integration.md#verifying-latest-dependencies)と組み合わせることを推奨します。

もう少し詳しく見ていきましょう。

`Cargo.toml`は[**マニフェスト**][def-manifest]ファイルであり、パッケージに関するさまざまなメタデータを指定できます。例えば、別のパッケージに依存していることを記述できます。

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

このパッケージは、`regex`ライブラリという単一の依存関係を持っています。この場合は、GitHub上にある特定のGitリポジトリに依存することを示しています。他の情報を指定していないため、Cargoは、パッケージのビルドにデフォルトブランチの最新コミットを使用するつもりだと判断します。

良さそうですか？　ところが、1つ問題があります。あなたが今日このパッケージをビルドし、そのコピーを私に送り、私が明日このパッケージをビルドすると、まずいことが起こる可能性があります。その間に`regex`へのコミットが増えているかもしれず、私のビルドには新しいコミットが含まれ、あなたのビルドには含まれないことになります。そのため、異なるビルドになってしまいます。私たちは再現可能なビルドを望んでいるので、これは困ります。

この問題は、`Cargo.toml`に特定の`rev`値を定義し、パッケージのビルド時にどのリビジョンを使うべきかをCargoが正確に把握できるようにすることで解決できます。

```toml
[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git", rev = "9f9f693" }
```

これで私たちのビルドは同じになります。しかし、大きな欠点があります。ライブラリを更新するたびに、SHA-1について手動で考えなければなりません。これは面倒で、間違いも起こりやすい作業です。

そこで`Cargo.lock`の登場です。これが存在するおかげで、正確なリビジョンを手動で追跡する必要はありません。Cargoが代わりに行ってくれます。次のようなマニフェストがある場合：

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

Cargoは最新のコミットを取得し、初めてビルドするときにその情報を`Cargo.lock`に書き出します。そのファイルは次のようになります。

```toml
[[package]]
name = "hello_world"
version = "0.1.0"
dependencies = [
 "regex 1.5.0 (git+https://github.com/rust-lang/regex.git#9f9f693768c584971a4d53bc3c586c33ed3a6831)",
]

[[package]]
name = "regex"
version = "1.5.0"
source = "git+https://github.com/rust-lang/regex.git#9f9f693768c584971a4d53bc3c586c33ed3a6831"
```

ビルドに使用した正確なリビジョンを含め、より多くの情報があることがわかります。これで、パッケージを他の人に渡すと、`Cargo.toml`で指定していなくても、その人はまったく同じSHAを使用することになります。

ライブラリの新しいバージョンを取り入れる準備ができたら、Cargoが依存関係を再計算して更新してくれます。

```console
$ cargo update         # すべての依存関係を更新
$ cargo update regex   # “regex”だけを更新
```

これにより、新しいバージョン情報を含む新しい`Cargo.lock`が書き出されます。なお、`cargo update`の引数は実際には[パッケージID仕様](../reference/pkgid-spec.md)であり、`regex`は短い仕様にすぎません。

[def-manifest]:  ../appendix/glossary.md#manifest  '"manifest"（用語集の項目）'
[def-package]:   ../appendix/glossary.md#package   '"package"（用語集の項目）'
