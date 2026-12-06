# Git認証 {#git-authentication}

デフォルトでは、Cargoはgit依存関係やレジストリを使用する際の認証をgitに委ねます。この付録には、[`net.git-fetch-with-cli`]が無効な場合にCargoと連携して動作するようにgit認証を設定するための情報を記載しています、
<!-- 翻訳者コメント: 原文はこの文がピリオドではなくカンマ（,）で終わっているため、そのまま読点で終えています。 -->

> [!NOTE]
> Cargoは公開されているgit依存関係に対して認証を必要としないため、そのような状況で認証エラーが発生した場合は、URLが正しいことを確認してください。

## HTTPS認証 {#https-authentication}

HTTPS認証には[`credential.helper`]の仕組みが必要です。認証情報ヘルパーは複数存在し、使用したいものをグローバルなgit設定ファイルで指定します。

```ini
# ~/.gitconfig

[credential]
helper = store
```

Cargoはパスワードを要求しないため、ほとんどのヘルパーでは、Cargoを実行する前に初期のユーザー名とパスワードをヘルパーに与えておく必要があります。その方法の1つは、プライベートなgitリポジトリを`git clone`して、ユーザー名とパスワードを入力することです。

> [!TIP]
> macOSユーザーはosxkeychainヘルパーの使用を検討するとよいでしょう。<br>
> Windowsユーザーは[GCM]ヘルパーの使用を検討するとよいでしょう。

> [!NOTE]
> Windowsユーザーは、`sh`シェルが`PATH`で利用可能であることを確認する必要があります。これは通常、Git for Windowsのインストールによって利用可能になります。

## SSH認証 {#ssh-authentication}

SSH認証では、SSH鍵を取得するために`ssh-agent`が実行されている必要があります。適切な環境変数（ほとんどのUnix系システムでは`SSH_AUTH_SOCK`）が設定されていること、および正しい鍵が（`ssh-add`で）追加されていることを確認してください。

Windowsでは、Pageant（[PuTTY]の一部）または`ssh-agent`を使用できます。`ssh-agent`を使用するには、CargoがWindowsの一部として配布されているOpenSSHを使用する必要があります。CargoはMinGWやCygwinで使用される疑似的なUnixドメインソケットをサポートしていないためです。Windowsでのインストールに関する詳細は[Microsoftのインストールドキュメント][Microsoft installation documentation]に記載されており、[鍵の管理][key management]に関するページには`ssh-agent`の起動方法と鍵の追加方法が説明されています。

> [!NOTE]
> Cargoは`git@example.com:user/repo.git`のようなgitの省略形SSH URLをサポートしていません。`ssh://git@example.com/user/repo.git`のような完全なSSH URLを使用してください。

> [!NOTE]
> SSH設定ファイル（OpenSSHの`~/.ssh/config`など）は、Cargoの組み込みSSHライブラリでは使用されません。より高度な要件がある場合は[`net.git-fetch-with-cli`]を使用してください。

### SSHの既知のホスト {#ssh-known-hosts}

SSHホストに接続する際、Cargoは「既知のホスト（known hosts）」、つまりホスト鍵のリストを使用してホストの身元を検証する必要があります。Cargoは、これらの既知のホストを、標準的な場所（ホームディレクトリ内の`.ssh/known_hosts`、またはUnix系プラットフォームでは`/etc/ssh/ssh_known_hosts`、Windowsでは`%PROGRAMDATA%\ssh\ssh_known_hosts`）にあるOpenSSH形式の`known_hosts`ファイルから探すことができます。これらのファイルに関する詳細は[sshdのmanページ][sshd man page]に記載されています。あるいは、[`net.ssh.known-hosts`]を使用してCargoの設定ファイルで鍵を設定することもできます。

既知のホストが設定される前にSSHホストに接続すると、Cargoはホスト鍵の追加方法を説明するエラーメッセージを表示します。これには「フィンガープリント」も含まれます。フィンガープリントはホスト鍵のより小さなハッシュで、目視で確認しやすくなっています。サーバー管理者は、公開鍵に対して`ssh-keygen`を実行することでフィンガープリントを取得できます（例：`ssh-keygen -l -f /etc/ssh/ssh_host_ecdsa_key.pub`）。有名なサイトはフィンガープリントをWeb上で公開している場合があります。たとえば、GitHubは<https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints>で公開しています。

Cargoには[github.com](https://github.com)のホスト鍵が組み込まれています。それらが変更された場合は、新しい鍵を設定ファイルまたはknown_hostsファイルに追加できます。

> [!WARNING]
> Cargoは`known_hosts`ファイル内の`@cert-authority`や`@revoked`マーカーをサポートしていません。この機能を利用するには[`net.git-fetch-with-cli`]を使用してください。これは、CargoのSSHクライアントが期待どおりに動作しない場合にも役立つヒントです。

[`credential.helper`]: https://git-scm.com/book/en/v2/Git-Tools-Credential-Storage
[`net.git-fetch-with-cli`]: ../reference/config.md#netgit-fetch-with-cli
[`net.ssh.known-hosts`]: ../reference/config.md#netsshknown-hosts
[GCM]: https://github.com/microsoft/Git-Credential-Manager-Core/
[PuTTY]: https://www.chiark.greenend.org.uk/~sgtatham/putty/
[Microsoft installation documentation]: https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse
[key management]: https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement
[sshd man page]: https://man.openbsd.org/sshd#SSH_KNOWN_HOSTS_FILE_FORMAT
