# レジストリの運用 {#running-a-registry}

最小限のレジストリは、インデックスを含むgitリポジトリと、
[`cargo package`]で作成された圧縮済みの`.crate`ファイルを置いたサーバーを用意することで実装できます。
ユーザーはCargoを使ってそこに公開することはできませんが、閉じた環境ではこれで十分な場合があります。
インデックスの形式は[レジストリインデックス][Registry Index]で説明されています。

公開をサポートするフル機能のレジストリでは、
Cargoが使うAPIに準拠したウェブAPIサービスも必要になります。
ウェブAPIは[レジストリのウェブAPI][Registry Web API]で説明されています。

レジストリを構築・運用するための商用およびコミュニティのプロジェクトがあります。
利用可能なものの一覧については、<https://github.com/rust-lang/cargo/wiki/Third-party-registries>を参照してください。

[Registry Web API]: registry-web-api.md
[Registry Index]: registry-index.md
[`cargo publish`]: ../commands/cargo-publish.md
[`cargo package`]: ../commands/cargo-package.md
