# 依存関係のオーバーライド {#overriding-dependencies}

依存関係をオーバーライドしたくなる場面は、さまざまなシナリオで生じます。
しかし、そのほとんどは、[crates.io]に公開される前のクレートを扱えるようにしたい、という点に集約されます。
例えば次のような場合です。

* 作業中のクレートが、同じく作業中のはるかに大きなアプリケーションでも使われており、
  ライブラリのバグ修正をその大きなアプリケーションの中でテストしたい。
* 自分が開発していない上流のクレートのgitリポジトリのmasterブランチに、
  試してみたい新機能やバグ修正がある。
* 自分のクレートの新しいメジャーバージョンを公開しようとしているが、
  新しいメジャーバージョンが動作することを確かめるために、パッケージ全体にわたる統合テストを行いたい。
* 見つけたバグについて上流のクレートに修正を提出したが、
  バグ修正がマージされるのを待たずに済むよう、すぐに修正済みバージョンのクレートにアプリケーションを依存させたい。

これらのシナリオは、[`[patch]`マニフェストセクション](#the-patch-section)で解決できます。

この章では、いくつかの異なるユースケースを順に説明し、
依存関係をオーバーライドするさまざまな方法の詳細を紹介します。

* ユースケースの例
    * [バグ修正のテスト](#testing-a-bugfix)
    * [未公開のマイナーバージョンを扱う](#working-with-an-unpublished-minor-version)
        * [リポジトリURLのオーバーライド](#overriding-repository-url)
    * [破壊的変更の事前公開](#prepublishing-a-breaking-change)
    * [複数のバージョンで`[patch]`を使う](#using-patch-with-multiple-versions)
* リファレンス
    * [`[patch]`セクション](#the-patch-section)
    * [`[replace]`セクション](#the-replace-section)
    * [`paths`オーバーライド](#paths-overrides)

> [!NOTE]
> [複数の場所][multiple locations]を使った依存関係の指定も参照してください。
> これは、ローカルパッケージ内の1つの依存関係宣言について、ソースをオーバーライドするために使えます。

## バグ修正のテスト {#testing-a-bugfix}

[`uuid`クレート][`uuid` crate]を使って作業しているときに、バグを見つけたとしましょう。
あなたはなかなか意欲的なので、そのバグを自分で修正してみることにしました！
元のマニフェストは次のようになっています。

[`uuid` crate]: https://crates.io/crates/uuid

```toml
[package]
name = "my-library"
version = "0.1.0"

[dependencies]
uuid = "1.0"
```

まず、次のようにして[`uuid`リポジトリ][uuid-repository]をローカルにクローンします。

```console
$ git clone https://github.com/uuid-rs/uuid.git
```

次に、`my-library`のマニフェストを編集して、次の内容を含めます。

```toml
[patch.crates-io]
uuid = { path = "../path/to/uuid" }
```

ここでは、`crates-io`というソースを新しい依存関係で*パッチ*することを宣言しています。
これにより、ローカルにチェックアウトした`uuid`のバージョンが、
ローカルパッケージにとってのcrates.ioレジストリに実質的に追加されます。

次に、パッケージがcrates.ioのものではなくローカルにチェックアウトしたコピーを使うように、
ロックファイルがこの新しいバージョンの`uuid`を使うよう更新されていることを確認する必要があります。
`[patch]`の仕組みは、`../path/to/uuid`にある依存関係を読み込み、
crates.ioに`uuid`のバージョンを問い合わせるたびに、ローカルのバージョン*も*返す、というものです。

つまり、ローカルのチェックアウトのバージョン番号は重要であり、パッチが使われるかどうかに影響します。
マニフェストでは`uuid = "1.0"`と宣言しているので、`>= 1.0.0, < 2.0.0`の範囲にのみ解決されます。
また、Cargoの貪欲な解決アルゴリズムにより、その範囲内の最大のバージョンに解決されます。
通常、gitリポジトリのバージョンはcrates.ioに公開されている最大のバージョン以上になっているはずなので、
これが問題になることはほとんどありませんが、念頭に置いておくことが重要です！

いずれにせよ、通常は次のようにするだけで済みます。

```console
$ cargo build
   Compiling uuid v1.0.0 (.../uuid)
   Compiling my-library v0.1.0 (.../my-library)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

これで完了です！ローカルバージョンの`uuid`を使ってビルドできるようになりました
（ビルド出力の括弧内にあるパスに注目してください）。
ローカルのパスのバージョンがビルドされていない場合は、
`cargo update uuid --precise $version`を実行する必要があるかもしれません。
ここで`$version`は、ローカルにチェックアウトした`uuid`のコピーのバージョンです。

最初に見つけたバグを修正したら、次にすることはおそらく、
その修正を`uuid`クレート自体にプルリクエストとして提出することでしょう。
それを済ませたら、`[patch]`セクションも更新できます。
`[patch]`内の記述は`[dependencies]`セクションとまったく同じなので、
プルリクエストがマージされたら、`path`依存関係を次のように変更できます。

```toml
[patch.crates-io]
uuid = { git = 'https://github.com/uuid-rs/uuid.git' }
```

[uuid-repository]: https://github.com/uuid-rs/uuid

## 未公開のマイナーバージョンを扱う {#working-with-an-unpublished-minor-version}

ここで少し話を変えて、バグ修正から機能追加に移りましょう。
`my-library`の開発中に、`uuid`クレートにまったく新しい機能が必要だと分かったとします。
その機能を実装し、上記の`[patch]`でローカルにテストし、プルリクエストを提出しました。
実際に公開される前に、それを引き続き使ってテストする方法を見ていきましょう。

また、crates.io上の`uuid`の現在のバージョンが`1.0.0`で、
その後gitリポジトリのmasterブランチが`1.0.1`に更新されたとしましょう。
このブランチには、先ほど提出した新機能が含まれています。
このリポジトリを使うには、`Cargo.toml`を次のように編集します。

```toml
[package]
name = "my-library"
version = "0.1.0"

[dependencies]
uuid = "1.0.1"

[patch.crates-io]
uuid = { git = 'https://github.com/uuid-rs/uuid.git' }
```

`uuid`へのローカルな依存関係が`1.0.1`に更新されていることに注意してください。
これは、クレートが公開されたときに実際に必要とするバージョンだからです。
ただし、このバージョンはcrates.io上に存在しないので、
マニフェストの`[patch]`セクションでそれを提供しています。

これで、ライブラリをビルドするときには、crates.ioからバージョンをダウンロードしようとするのではなく、
gitリポジトリから`uuid`を取得し、リポジトリ内の1.0.1に解決されます。
1.0.1がcrates.ioに公開されたら、`[patch]`セクションは削除できます。

また、`[patch]`は*推移的に*適用されることも注目に値します。
例えば、`my-library`を次のようなより大きなパッケージで使っているとします。

```toml
[package]
name = "my-binary"
version = "0.1.0"

[dependencies]
my-library = { git = 'https://example.com/git/my-library' }
uuid = "1.0"

[patch.crates-io]
uuid = { git = 'https://github.com/uuid-rs/uuid.git' }
```

`[patch]`は*推移的に*適用できますが、*トップレベル*でしか定義できないことを覚えておいてください。
そのため、`my-library`を利用する側は、必要に応じて`[patch]`セクションを繰り返し書く必要があります。
ただしここでは、新しい`uuid`クレートは、`uuid`への直接の依存関係と、
`my-library -> uuid`という依存関係の*両方*に適用されます。
`uuid`クレートは、このクレートグラフ全体で1つのバージョン1.0.1に解決され、
gitリポジトリから取得されます。

### リポジトリURLのオーバーライド {#overriding-repository-url}

オーバーライドしたい依存関係が`crates.io`から読み込まれていない場合は、
`[patch]`の使い方を少し変える必要があります。
例えば、依存関係がgit依存関係である場合、次のようにしてローカルパスでオーバーライドできます。

```toml
[patch."https://github.com/your/repository"]
my-library = { path = "../my-library/path" }
```

これで完了です！

## 破壊的変更の事前公開 {#prepublishing-a-breaking-change}

次に、通常は破壊的変更を伴う、クレートの新しいメジャーバージョンを扱う方法を見てみましょう。
これまでのクレートを引き続き使うと、ここでは`uuid`クレートのバージョン2.0.0を作成することになります。
すべての変更を上流に提出した後、`my-library`のマニフェストを次のように更新できます。

```toml
[dependencies]
uuid = "2.0"

[patch.crates-io]
uuid = { git = "https://github.com/uuid-rs/uuid.git", branch = "2.0.0" }
```

これで完了です！先ほどの例と同様に、2.0.0バージョンは実際にはcrates.io上に存在しませんが、
`[patch]`セクションを使うことで、git依存関係を通じてそれを組み込むことができます。
思考実験として、先ほどの`my-binary`のマニフェストをもう一度見てみましょう。

```toml
[package]
name = "my-binary"
version = "0.1.0"

[dependencies]
my-library = { git = 'https://example.com/git/my-library' }
uuid = "1.0"

[patch.crates-io]
uuid = { git = 'https://github.com/uuid-rs/uuid.git', branch = '2.0.0' }
```

この場合、実際には`uuid`クレートの2つのバージョンに解決されることに注意してください。
`my-binary`クレートは引き続き`uuid`クレートの1.x.y系列を使いますが、
`my-library`クレートは`uuid`の`2.0.0`バージョンを使います。
これにより、すべてを一度に更新することを強いられることなく、
依存関係グラフを通じてクレートの破壊的変更を段階的に展開できます。

## 複数のバージョンで`[patch]`を使う {#using-patch-with-multiple-versions}

依存関係の名前を変更するために使われる`package`キーを使うと、
同じクレートの複数のバージョンをパッチとして組み込むことができます。
例えば、`serde`クレートに`1.*`系列で使いたいバグ修正がある一方で、
gitリポジトリにあるserdeの`2.0.0`バージョンも試作で使ってみたいとします。
これを設定するには、次のようにします。

```toml
[patch.crates-io]
serde = { git = 'https://github.com/serde-rs/serde.git' }
serde2 = { git = 'https://github.com/example/serde.git', package = 'serde', branch = 'v2' }
```

1つ目の`serde = ...`という指定は、serde `1.*`をgitリポジトリから使う（必要なバグ修正を取り込む）ことを示し、
2つ目の`serde2 = ...`という指定は、`serde`パッケージを`https://github.com/example/serde`の`v2`ブランチからも取得することを示しています。
ここでは、そのブランチの`Cargo.toml`にバージョン`2.0.0`と記載されていると仮定しています。

`package`キーを使う場合、ここでの`serde2`という識別子は実際には無視されることに注意してください。
他のパッチ対象のクレートと衝突しない、一意の名前でありさえすれば構いません。

## `[patch]`セクション {#the-patch-section}

`Cargo.toml`の`[patch]`セクションは、依存関係を別のコピーでオーバーライドするために使えます。
構文は[`[dependencies]`][dependencies]セクションと似ています。

```toml
[patch.crates-io]
foo = { git = 'https://github.com/example/foo.git' }
bar = { path = 'my/local/bar' }

[dependencies.baz]
git = 'https://github.com/example/baz.git'

[patch.'https://github.com/example/baz']
baz = { git = 'https://github.com/example/patched-baz.git', branch = 'my-branch' }
```

> [!NOTE]
> `[patch]`テーブルは、`.cargo/config.toml`ファイルや、
> `--config 'patch.crates-io.rand.path="rand"'`のようなCLIオプションなど、
> [設定オプション](config.md)として指定することもできます。
> これは、コミットしたくないローカル専用の変更や、パッチを一時的にテストする場合に便利です。

`[patch]`テーブルは、依存関係に似たサブテーブルで構成されます。
`[patch]`の後の各キーは、パッチ対象のソースのURL、またはレジストリの名前です。
`crates-io`という名前は、デフォルトのレジストリである[crates.io]をオーバーライドするために使えます。
上の例の1つ目の`[patch]`は[crates.io]のオーバーライドを示し、
2つ目の`[patch]`はgitソースのオーバーライドを示しています。

これらのテーブルの各エントリーは、マニフェストの`[dependencies]`セクションにあるものと同じ、通常の依存関係の指定です。
`[patch]`セクションに記載された依存関係は解決され、指定されたURLのソースをパッチするために使われます。
上のマニフェストの一部は、`crates-io`ソース（すなわちcrates.io自体）を`foo`クレートと`bar`クレートでパッチしています。
また、`https://github.com/example/baz`ソースを、別の場所から取得した`my-branch`でパッチしています。

ソースは、存在しないバージョンのクレートでパッチすることも、すでに存在するバージョンのクレートでパッチすることもできます。
ソースにすでに存在するバージョンのクレートでソースをパッチした場合、
ソースの元のクレートは置き換えられます。

Cargoは、ワークスペースのルートにある`Cargo.toml`マニフェストのパッチ設定のみを参照します。
依存関係で定義されたパッチ設定は無視されます。

## `[replace]`セクション {#the-replace-section}

> [!IMPORTANT]
> `[replace]`は非推奨です。
> 代わりに[`[patch]`](#the-patch-section)テーブルを使ってください。

Cargo.tomlのこのセクションは、依存関係を別のコピーでオーバーライドするために使えます。
構文は`[dependencies]`セクションと似ています。

```toml
[replace]
"foo:0.1.0" = { git = 'https://github.com/example/foo.git' }
"bar:1.0.2" = { path = 'my/local/bar' }
```

`[replace]`テーブルの各キーは[パッケージID指定](pkgid-spec.md)であり、
依存関係グラフ内の任意のノードを選んでオーバーライドできます（3つの部分からなるバージョン番号が必須です）。
各キーの値は、依存関係を指定するための`[dependencies]`の構文と同じですが、
フィーチャーを指定できない点が異なります。
クレートをオーバーライドする場合、オーバーライドに使うコピーは名前とバージョンの両方が同じでなければなりませんが、
別のソース（例: gitやローカルパス）から取得しても構わないことに注意してください。

Cargoは、ワークスペースのルートにある`Cargo.toml`マニフェストのreplace設定のみを参照します。
依存関係で定義されたreplace設定は無視されます。

## `paths`オーバーライド {#paths-overrides}

クレートを一時的に扱うだけなので、上記の`[patch]`セクションのように`Cargo.toml`を変更したくない場合があります。
このようなユースケースのために、Cargoは**パスオーバーライド**と呼ばれる、
はるかに機能が限定されたオーバーライドを提供しています。

パスオーバーライドは、`Cargo.toml`ではなく[`.cargo/config.toml`](config.md)で指定します。
`.cargo/config.toml`の中で、`paths`というキーを指定します。

```toml
paths = ["/path/to/uuid"]
```

この配列には、`Cargo.toml`を含むディレクトリを記入します。
この例では`uuid`だけを追加しているので、オーバーライドされるのはそれだけです。
このパスは、絶対パスか、`.cargo`フォルダーを含むディレクトリからの相対パスのいずれかです。

ただし、パスオーバーライドは`[patch]`セクションよりも制限されており、
依存関係グラフの構造を変更することはできません。
パスによる置き換えを使う場合、以前の依存関係の集合は新しい`Cargo.toml`の指定とすべて完全に一致しなければなりません。
例えば、これはパスオーバーライドを使ってクレートへの依存関係の追加を試すことができないことを意味します。
そのような場合は、代わりに`[patch]`を使う必要があります。
結果として、パスオーバーライドの使用は通常、大きな変更ではなく、
ちょっとしたバグ修正に限られます。

> [!NOTE]
> ローカルの設定を使ったパスのオーバーライドは、
> [crates.io]に公開されているクレートに対してのみ機能します。
> この機能を使って、ローカルの未公開クレートの場所をCargoに伝えることはできません。


[crates.io]: https://crates.io/
[multiple locations]: specifying-dependencies.md#multiple-locations
[dependencies]: specifying-dependencies.md
