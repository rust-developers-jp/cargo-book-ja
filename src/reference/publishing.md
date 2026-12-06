# crates.ioへの公開 {#publishing-on-cratesio}

世界と共有したいライブラリができたら、[crates.io]に公開しましょう！
クレートの公開とは、特定のバージョンを[crates.io]にアップロードしてホストしてもらうことです。

公開は[一般的に永続的](https://crates.io/policies#package-ownership)なので、
クレートを公開する際には注意してください。
バージョンは決して上書きできず、コードを削除することもできません。
ただし、公開できるバージョンの数に制限はありません。

## 初めて公開する前に {#before-your-first-publish}

まず最初に、APIトークンを取得するために[crates.io]のアカウントが必要です。
そのためには、[ホームページにアクセス][crates.io]し、GitHubアカウントでログインしてください
（現時点では必須です）。
また、[アカウント設定](https://crates.io/settings/profile)ページでメールアドレスを登録し、確認する必要もあります。
それが済んだら、[APIトークンを作成](https://crates.io/settings/tokens)し、必ずコピーしてください。
ページを離れると、二度と表示できなくなります。

次に、[`cargo login`]コマンドを実行します。

```console
$ cargo login
```

そして、プロンプトで指定されたトークンを入力します。
```console
please paste the API Token found on https://crates.io/me below
abcdefghijklmnopqrstuvwxyz012345
```

このコマンドはCargoにAPIトークンを伝え、それをローカルの`~/.cargo/credentials.toml`に保存します。
このトークンは**秘密情報**であり、他の誰とも共有すべきではないことに注意してください。
何らかの理由で漏洩した場合は、ただちに無効化すべきです。

> [!NOTE]
> [`cargo logout`]コマンドを使うと、`credentials.toml`からトークンを削除できます。
> ローカルマシンにトークンを保存しておく必要がなくなった場合に便利です。

## 新しいクレートを公開する前に {#before-publishing-a-new-crate}

[crates.io]のクレート名は、先着順で割り当てられることに注意してください。
一度クレート名が使われると、別のクレートに使うことはできません。

クレートを見つけやすくするために、`Cargo.toml`で[指定できるメタデータ](manifest.md)を確認してください！
公開する前に、次のフィールドを必ず記入してください。

- [`license`または`license-file`][`license` or `license-file`]
- [`description`]
- [`homepage`]
- [`repository`]
- [`readme`]

必須ではありませんが、[`keywords`]や[`categories`]もいくつか含めておくとよいでしょう。

ライブラリを公開する場合は、[Rust APIガイドライン][Rust API Guidelines]も参照するとよいでしょう。

### クレートのパッケージング {#packaging-a-crate}

次のステップは、クレートをパッケージにまとめて[crates.io]にアップロードすることです。
これには[`cargo publish`]サブコマンドを使います。
このコマンドは、次の手順を実行します。

1. パッケージに対していくつかの検証チェックを行う。
2. ソースコードを`.crate`ファイルに圧縮する。
3. `.crate`ファイルを一時ディレクトリに展開し、コンパイルできることを検証する。
4. `.crate`ファイルを[crates.io]にアップロードする。
5. レジストリは、アップロードされたパッケージを追加する前に、いくつかの追加チェックを行う。

警告やエラーがないことを確認するために、公開する前にまず`cargo publish --dry-run`
（またはそれと同等の[`cargo package`]）を実行することをお勧めします。
これは上記の最初の3つの手順を実行します。

```console
$ cargo publish --dry-run
```

生成された`.crate`ファイルは、`target/package`ディレクトリで確認できます。
[crates.io]には現在、`.crate`ファイルに10MBのサイズ制限があります。
テストデータ、ウェブサイトのドキュメント、コード生成用のファイルなど、
パッケージのビルドに必要のない大きなアセットを誤ってパッケージに含めていないことを確かめるために、
`.crate`ファイルのサイズを確認するとよいでしょう。
次のコマンドで、どのファイルが含まれているかを確認できます。

```console
$ cargo package --list
```

Cargoはパッケージング時に、バージョン管理システムで無視されているファイルを自動的に無視しますが、
無視するファイルを追加で指定したい場合は、マニフェストで[`exclude`キー](manifest.md#the-exclude-and-include-fields)を使えます。

```toml
[package]
# ...
exclude = [
    "public/assets/*",
    "videos/*",
]
```

含めるファイルを明示的に列挙したい場合は、Cargoは[`include`キー](manifest.md#the-exclude-and-include-fields)もサポートしています。
これを設定すると、`exclude`キーより優先されます。

```toml
[package]
# ...
include = [
    "**/*.rs",
]
```

## クレートのアップロード {#uploading-the-crate}

公開する準備ができたら、[`cargo publish`]コマンドを使って[crates.io]にアップロードします。

```console
$ cargo publish
```

これで完了です。初めてのクレートを公開できました！

## 既存のクレートの新しいバージョンを公開する {#publishing-a-new-version-of-an-existing-crate}

新しいバージョンをリリースするには、`Cargo.toml`マニフェストで指定されている[`version`の値](manifest.md#the-version-field)を変更します。
何が互換性のある変更なのかについてのガイドラインを示す[SemVerのルール](semver.md)に留意してください。
その後、上記のとおり[`cargo publish`]を実行して新しいバージョンをアップロードします。

> [!TIP]
> リリースプロセス全体を考慮し、自動化できるものは自動化しましょう。
>
> 各バージョンには次のものを含めるべきです。
> - 変更履歴のエントリー。[手作業でまとめたもの](https://keepachangelog.com/en/1.0.0/)が望ましいですが、自動生成されたものでもないよりはましです
> - 公開したコミットを指す[gitタグ](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
>
> さまざまなワークフローを代表するサードパーティーツールの例には、次のようなものがあります（アルファベット順）。
> - [cargo-release](https://crates.io/crates/cargo-release)
> - [cargo-smart-release](https://crates.io/crates/cargo-smart-release)
> - [release-plz](https://crates.io/crates/release-plz)
>
> 他のツールについては、[crates.io](https://crates.io/search?q=cargo%20release)を参照してください。

## crates.ioベースのクレートの管理 {#managing-a-cratesio-based-crate}

クレートの管理は、主に[crates.io]のウェブインターフェースではなく、
コマンドラインの`cargo`ツールを通じて行います。
そのために、クレートを管理するためのいくつかのサブコマンドがあります。

### `cargo yank`

公開したクレートのバージョンが、何らかの理由（構文エラー、ファイルの入れ忘れなど）で
結局壊れていた、ということが起こる場合があります。
このような状況のために、Cargoはクレートのバージョンの「ヤンク」をサポートしています。
<!-- 翻訳者コメント: "yank"は「引き抜く」という意味の語で、公開済みバージョンを新規の依存先として選ばれないようにする操作を指します。本訳では「ヤンク」と表記します。 -->

```console
$ cargo yank --version 1.0.1
$ cargo yank --version 1.0.1 --undo
```

ヤンクはコードを削除**しません**。
この機能は、例えば誤ってアップロードした秘密情報を削除するためのものではありません。
そのようなことが起きた場合は、ただちにその秘密情報をリセットしなければなりません。

ヤンクされたバージョンの意味は、そのバージョンに対して新しい依存関係を作ることはできないが、
既存の依存関係はすべて引き続き機能する、というものです。
[crates.io]の主要な目標の1つは、時間が経っても変化しないクレートの恒久的なアーカイブとして機能することであり、
バージョンの削除を許すことはこの目標に反します。
要するに、ヤンクとは、`Cargo.lock`を持つすべてのパッケージは壊れない一方で、
今後生成される`Cargo.lock`ファイルにはヤンクされたバージョンが記載されない、ということを意味します。

### `cargo owner`

クレートは複数人で開発されることも多く、主要なメンテナーが時間とともに変わることもあります！
クレートの所有者は、クレートの新しいバージョンを公開できる唯一の人物ですが、
所有者は追加の所有者を指名できます。

```console
$ cargo owner --add github-handle
$ cargo owner --remove github-handle
$ cargo owner --add github:rust-lang:owners
$ cargo owner --remove github:rust-lang:owners
```

これらのコマンドに渡す所有者IDは、GitHubのユーザー名またはGitHubのチームでなければなりません。

`--add`にユーザー名を渡すと、そのユーザーはクレートに対する完全な権限を持つ「名前付き」所有者として招待されます。
名前付き所有者は、クレートのバージョンを公開したりヤンクしたりできるだけでなく、
所有者を追加・削除することもでき、それには*自分*を所有者にした所有者*も含まれます*。
言うまでもありませんが、完全に信頼できない人を名前付き所有者にすべきではありません。
名前付き所有者になるには、ユーザーは事前に[crates.io]にログインしたことがなければなりません。

`--add`にチーム名を渡すと、そのチームはクレートに対する制限された権限を持つ「チーム」所有者として招待されます。
チーム所有者は、クレートのバージョンを公開したりヤンクしたりする権限は持ちますが、
所有者を追加・削除することは*できません*。
所有者のグループを管理するのにより便利であることに加えて、
チームは所有者が悪意を持つことに対して少しだけ安全です。

チームの構文は現在`github:org:team`です（上の例を参照してください）。
チームを所有者として招待するには、そのチームのメンバーでなければなりません。
チームを所有者から削除する場合には、そのような制限はありません。

## GitHubの権限 {#github-permissions}

チームのメンバーシップは、GitHubが簡単に公開アクセスを提供しているものではないため、
チームを扱う際に次のメッセージに遭遇する可能性が高いでしょう。

<!-- 翻訳者コメント: 次の引用は、実際に表示されるメッセージをそのまま記載したものであるため、原文のまま残しています。 -->
> It looks like you don’t have permission to query a necessary property from
GitHub to complete this request. You may need to re-authenticate on [crates.io]
to grant permission to read GitHub org memberships.

これは基本的に、「チームを問い合わせようとしたが、5段階あるメンバーシップのアクセス制御のどれかに拒否された」
という場合の包括的なメッセージです。
これは誇張ではありません。
GitHubのチームアクセス制御のサポートは、エンタープライズ級なのです。

この最も可能性の高い原因は、単にこの機能が追加される前に最後にログインしたことです。
私たちは当初、ユーザーを認証する際にGitHubに*何の*権限も要求していませんでした。
ユーザーのトークンを、ログイン以外の目的で実際に使うことはなかったからです。
しかし、あなたに代わってチームのメンバーシップを問い合わせるために、
現在は[`read:org`スコープ][oauth-scopes]を要求しています。

このスコープを拒否するのは自由であり、チームが導入される前に機能していたものはすべて引き続き機能します。
ただし、チームを所有者として追加したり、チーム所有者としてクレートを公開したりすることは決してできません。
それを試みると、上記のエラーが表示されます。
また、まったく所有していないが、たまたまチームを持っているクレートを公開しようとした場合にも、
このエラーが表示されることがあります。

気が変わった場合や、[crates.io]に十分な権限があるかどうか分からない場合は、
いつでも<https://crates.io/>にアクセスして再認証できます。
[crates.io]が必要とするスコープをすべて持っていない場合は、権限を求めるプロンプトが表示されます。

GitHubへの問い合わせに対するもう1つの障壁として、組織がサードパーティーのアクセスを積極的に拒否している場合があります。
これを確認するには、次の場所にアクセスしてください。

```text
https://github.com/organizations/:org/settings/oauth_application_policy
```

ここで`:org`は組織の名前（例: `rust-lang`）です。
次のような画面が表示される場合があります。

![組織のアクセス制御](../images/org-level-acl.png)

ここで、組織のブラックリストから[crates.io]を明示的に削除するか、
単に「Remove Restrictions」ボタンを押して、すべてのサードパーティーアプリケーションがこのデータにアクセスできるようにすることができます。

あるいは、[crates.io]が`read:org`スコープを要求したときに、
その組織名の横にある「Grant Access」ボタンを押して、
[crates.io]がその組織に問い合わせることを明示的にホワイトリストに登録することもできます。

![認証のアクセス制御](../images/auth-level-acl.png)

### GitHubチームのアクセスエラーのトラブルシューティング {#troubleshooting-github-team-access-errors}

GitHubのチームをクレートの所有者として追加しようとすると、次のようなエラーが表示されることがあります。

```text
error: failed to invite owners to crate <crate_name>: api errors (status 200 OK): could not find the github team org/repo
```
その場合は、[GitHubのアプリケーション設定ページ][the GitHub Application settings page]にアクセスし、
`Authorized OAuth Apps`タブにcrates.ioが表示されているかを確認してください。
表示されていない場合は、<https://crates.io/>にアクセスして認可してください。
その後、GitHubのアプリケーション設定ページに戻り、一覧のcrates.ioアプリケーションをクリックして、
あなたまたはあなたの組織が「Organization access」の一覧に緑のチェックマーク付きで表示されていることを確認してください。
`Grant`または`Request`というラベルのボタンがある場合は、アクセスを許可するか、
組織の所有者に許可を依頼してください。

[Rust API Guidelines]: https://rust-lang.github.io/api-guidelines/
[`cargo login`]: ../commands/cargo-login.md
[`cargo logout`]: ../commands/cargo-logout.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo publish`]: ../commands/cargo-publish.md
[`categories`]: manifest.md#the-categories-field
[`description`]: manifest.md#the-description-field
[`documentation`]: manifest.md#the-documentation-field
[`homepage`]: manifest.md#the-homepage-field
[`keywords`]: manifest.md#the-keywords-field
[`license` or `license-file`]: manifest.md#the-license-and-license-file-fields
[`readme`]: manifest.md#the-readme-field
[`repository`]: manifest.md#the-repository-field
[crates.io]: https://crates.io/
[oauth-scopes]: https://developer.github.com/apps/building-oauth-apps/understanding-scopes-for-oauth-apps/
[the GitHub Application settings page]: https://github.com/settings/applications
