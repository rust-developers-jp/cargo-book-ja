# Cargoホーム {#cargo-home}

「Cargoホーム」は、ダウンロードとソースのキャッシュとして機能します。[クレート][def-crate]をビルドする際、Cargoはダウンロードしたビルドの依存関係をCargoホームに保存します。Cargoホームの場所は、`CARGO_HOME`[環境変数][env]を設定することで変更できます。Rustクレート内でこの情報が必要な場合は、[home](https://crates.io/crates/home)クレートがこの場所を取得するためのAPIを提供しています。デフォルトでは、Cargoホームは`$HOME/.cargo/`にあります。

Cargoホームの内部構造は安定化されておらず、いつでも変更される可能性があることに注意してください。

Cargoホームは以下の要素で構成されています。

## ファイル： {#files}

* `config.toml`
	Cargoのグローバル設定ファイルです。[リファレンスのconfigの項目][config]を参照してください。

* `credentials.toml`
 	[レジストリ][def-registry]にログインするための、[`cargo login`]によるプライベートなログイン認証情報です。

* `.crates.toml`, `.crates2.json`
	これらの隠しファイルには、[`cargo install`]でインストールされたクレートの[パッケージ][def-package]情報が含まれています。手動で編集しないでください！

## ディレクトリ： {#directories}

* `bin`
binディレクトリには、[`cargo install`]または[`rustup`](https://rust-lang.github.io/rustup/)でインストールされたクレートの実行ファイルが含まれています。これらのバイナリにアクセスできるようにするには、このディレクトリのパスを`$PATH`環境変数に追加してください。

 *  `git`
	Gitのソースはここに保存されます：

    * `git/db`
		クレートがgitリポジトリに依存している場合、Cargoはそのリポジトリをbareリポジトリとしてこのディレクトリにクローンし、必要に応じて更新します。

    * `git/checkouts`
		gitソースが使用される場合、リポジトリの必要なコミットが`git/db`内のbareリポジトリからこのディレクトリにチェックアウトされます。これにより、その依存関係に指定されたコミットにおけるリポジトリに含まれる実際のファイルがコンパイラーに提供されます。同じリポジトリの異なるコミットを複数チェックアウトすることもできます。

* `registry`
	クレートのレジストリ（[crates.io](https://crates.io/)など）のパッケージとメタデータはここに配置されます。

  * `registry/index`
		インデックスは、レジストリで利用可能なすべてのクレートのメタデータ（バージョン、依存関係など）を含むbare gitリポジトリです。

  *  `registry/cache`
		ダウンロードされた依存関係はキャッシュに保存されます。クレートは`.crate`拡張子の名前を持つgzip圧縮アーカイブです。

  * `registry/src`
		ダウンロードされた`.crate`アーカイブがパッケージで必要な場合、それは`registry/src`フォルダーに展開され、rustcはそこで`.rs`ファイルを見つけます。


## CIでCargoホームをキャッシュする {#caching-the-cargo-home-in-ci}

継続的インテグレーションの間にすべてのクレートの依存関係を再ダウンロードするのを避けるために、`$CARGO_HOME`ディレクトリをキャッシュできます。しかし、ディレクトリ全体をキャッシュすると、ダウンロードしたソースが二重に含まれるため、多くの場合非効率です。`serde 1.0.92`のようなクレートに依存していて`$CARGO_HOME`全体をキャッシュすると、実際にはソースを二重にキャッシュすることになります。`registry/cache`内の`serde-1.0.92.crate`と、`registry/src`内に展開されたserdeの`.rs`ファイルです。キャッシュのダウンロード、展開、再圧縮、CIサーバーへの再アップロードには時間がかかることがあるため、これはビルドを不必要に遅くする可能性があります。

[`cargo install`]でインストールしたバイナリをキャッシュしたい場合は、`bin/`フォルダーと、`.crates.toml`および`.crates2.json`ファイルをキャッシュする必要があります。

ビルド間で以下のファイルとディレクトリをキャッシュすれば十分なはずです。

* `.crates.toml`
* `.crates2.json`
* `bin/`
* `registry/index/`
* `registry/cache/`
* `git/db/`



## プロジェクトのすべての依存関係をベンダリングする {#vendoring-all-dependencies-of-a-project}

[`cargo vendor`]サブコマンドを参照してください。



## キャッシュの削除 {#clearing-the-cache}

理論上は、キャッシュのどの部分もいつでも削除でき、クレートがソースを必要とする場合には、Cargoがアーカイブを再展開するか、bareリポジトリをチェックアウトするか、単にWebからソースを再ダウンロードすることで、ソースの復元に最善を尽くします。

あるいは、[cargo-cache](https://crates.io/crates/cargo-cache)クレートが、キャッシュの選択した部分だけを削除したり、その構成要素のサイズをコマンドラインに表示したりするためのシンプルなCLIツールを提供しています。

[`cargo install`]: ../commands/cargo-install.md
[`cargo login`]: ../commands/cargo-login.md
[`cargo vendor`]: ../commands/cargo-vendor.md
[config]: ../reference/config.md
[def-crate]:     ../appendix/glossary.md#crate     '"crate"（用語集の項目）'
[def-package]:   ../appendix/glossary.md#package   '"package"（用語集の項目）'
[def-registry]:  ../appendix/glossary.md#registry  '"registry"（用語集の項目）'
[env]: ../reference/environment-variables.md
