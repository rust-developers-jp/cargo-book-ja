# ソースの置換 {#source-replacement}

このドキュメントは、[レジストリ][registries]や[gitベースの依存関係][git-based dependencies]のリポジトリとの通信を、
元のレジストリをミラーリングするサーバーや完全なローカルコピーなど、別のデータソースにリダイレクトすることについて説明します。

個々の依存関係にパッチを当てたい場合は、このドキュメントの[依存関係のオーバーライド][overriding dependencies]のセクションを参照してください。
Cargoがネットワークリクエストを行う方法を制御したい場合は、[`[http]`](config.md#http)と[`[net]`](config.md#net)の設定を参照してください。

*ソース*とは、パッケージの依存関係として含められるクレートを提供するものです。
Cargoは、次のような戦略を表現するために、**あるソースを別のソースで置き換える**機能をサポートしています。

* ベンダリング --- ローカルファイルシステム上のクレートを表すカスタムソースを定義できます。
  これらのソースは置き換え対象のソースのサブセットであり、必要に応じてパッケージにチェックインできます。

* ミラーリング --- ソースを、crates.io自体のキャッシュとして機能する同等のものに置き換えることができます。

Cargoには、ソースの置換について、両方のソースのソースコードがまったく同じであるという中核的な前提があります。
これは、置換先のソースが、元のソースに存在しないクレートを持つことは許されないということも意味します。

その結果、ソースの置換は、依存関係へのパッチやプライベートレジストリのような状況には適していません。
Cargoは、[`[patch]`キー][overriding dependencies]を使った依存関係へのパッチをサポートしており、
プライベートレジストリのサポートについては[レジストリの章][registries]で説明しています。

ソースの置換を使う場合、レジストリに直接接続する必要があるコマンド[^1]を実行するには、`--registry`オプションを渡す必要があります。
これにより、どのレジストリに接続するかについての曖昧さが避けられ、指定したレジストリの認証トークンが使われます。

[^1]: そのようなコマンドの例は[公開コマンド][Publishing Commands]にあります。

[Publishing Commands]: ../commands/publishing-commands.md
[overriding dependencies]: overriding-dependencies.md
[registries]: registries.md

## 設定 {#configuration}

置換先のソースの設定は[`.cargo/config.toml`][config]で行い、利用可能なキーの全体は次のとおりです。

```toml
# `source`テーブルには、ソースの置換に関連するすべてのキーが
# 格納されます。
[source]

# `source`テーブルの下には、他のテーブルがいくつかあり、そのキーは
# 該当するソースの名前です。例えばこのセクションでは、`my-vendor-source`
# という新しいソースを定義しています。このソースは、この`.cargo/config.toml`
# ファイルを含むディレクトリからの相対パスで`vendor`にあるディレクトリから
# 取得されます
[source.my-vendor-source]
directory = "vendor"

# crates.ioのデフォルトのクレートのソースは、"crates-io"という名前で
# 利用できます。ここでは、`replace-with`キーを使って、それを上記の
# ソースで置き換えることを示しています。
#
# `replace-with`キーは、`[registries]`テーブルで定義された代替レジストリの
# 名前を参照することもできます。
[source.crates-io]
replace-with = "my-vendor-source"

# 各ソースは独自のテーブルを持ち、キーはソースの名前です
[source.the-source-name]

# `the-source-name`を、別の場所で定義された`another-source`で置き換える
# ことを示します
replace-with = "another-source"

# いくつかの種類のソースを指定できます（詳細は後述）:
registry = "https://example.com/path/to/index"
local-registry = "path/to/registry"
directory = "path/to/vendor"

# gitソースでは、必要に応じてbranch/tag/revも指定できます
git = "https://example.com/path/to/repo"
# branch = "master"
# tag = "v1.0.1"
# rev = "313f44e8"
```

[config]: config.md

## レジストリソース {#registry-sources}

「レジストリソース」は、crates.io自体と同じように機能するものです。
これは、https://doc.rust-lang.org/cargo/reference/registry-index.html の仕様に準拠したインデックスで、
クレートのダウンロード元を示す設定ファイルを持ちます。

レジストリソースでは、[gitプロトコルとスパースHTTPプロトコルのどちらも][protocols]使えます。

```toml
# gitプロトコル
registry = "ssh://git@example.com/path/to/index.git"

# スパースHTTPプロトコル
registry = "sparse+https://example.com/path/to/index"

# HTTPS gitプロトコル
registry = "https://example.com/path/to/index"
```

[protocols]: registries.md#registry-protocols

[crates.io index]: registry-index.md

## ローカルレジストリソース {#local-registry-sources}

「ローカルレジストリソース」は、別のレジストリソースのサブセットを、ローカルファイルシステム上で利用できるようにすることを意図したものです
（いわゆるベンダリング）。
ローカルレジストリは事前にダウンロードされ、通常は`Cargo.lock`と同期されており、
通常のレジストリと同様に、`*.crate`ファイルの集合とインデックスで構成されています。

ローカルレジストリソースを管理・作成する主な方法は、
[`cargo-local-registry`][cargo-local-registry]サブコマンドを使うことです。
これは[crates.ioで入手でき][cargo-local-registry]、
`cargo install --locked cargo-local-registry`でインストールできます。

[cargo-local-registry]: https://crates.io/crates/cargo-local-registry

ローカルレジストリは1つのディレクトリに収められ、crates.ioからダウンロードされた多数の`*.crate`ファイルと、
crates.io-indexプロジェクトと同じ形式の`index`ディレクトリ（存在するクレートのエントリーのみが入っています）を含みます。

## ディレクトリソース {#directory-sources}

「ディレクトリソース」は、ローカルファイルシステム上で利用可能な多数のクレートを含み、
依存関係のベンダリングに適しているという点で、ローカルレジストリソースに似ています。
ディレクトリソースは、主に`cargo vendor`サブコマンドで管理されます。

ただし、ディレクトリソースは`*.crate`ファイルを展開したものを含むという点でローカルレジストリとは異なり、
すべてをソース管理にチェックインする場合など、状況によってはこちらの方が適しています。
ディレクトリソースは、クレートのソースコード（`*.crate`ファイルを展開したもの）を含む多数のディレクトリを含む、単なるディレクトリです。
現在、各ディレクトリの名前に制限はありません。

ディレクトリソース内の各クレートには、誤って変更されるのを防ぐために、
関連するメタデータファイル`.cargo-checksum.json`もあります。
これはセキュリティの仕組みではなく、悪意のある変更を防ぐものではありません。

## gitソース {#git-sources}

gitソースは、[gitベースの依存関係][git-based dependencies]で使われるリポジトリを表します。
これらは、どのgitベースの依存関係を別のソースで置き換えるかを指定するために使われます。

gitソースは[gitレジストリ][protocols]とは*無関係*であり、
レジストリソースを置き換えるために使うことはできません。

[git-based dependencies]: specifying-dependencies.md#specifying-dependencies-from-git-repositories
