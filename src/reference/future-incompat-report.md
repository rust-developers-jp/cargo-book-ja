# 将来の非互換性レポート {#future-incompat-report}

Cargoは、すべての依存関係について将来の非互換性の警告をチェックします。これは、将来ハードエラーに
なる可能性があり、依存関係が将来のバージョンのrustcでビルドできなくなる原因となる
変更に対する警告です。警告が見つかった場合、警告が見つかったことを示す小さな
通知が表示され、完全なレポートを表示する方法が案内されます。

例えば、ビルドの最後に次のような表示が出ることがあります。

```text
warning: the following packages contain code that will be rejected by a future
         version of Rust: rental v0.5.5
note: to see what the problems were, use the option `--future-incompat-report`,
      or run `cargo report future-incompatibilities --id 1`
```

完全なレポートは、`cargo report future-incompatibilities
--id ID`コマンドを実行するか、`--future-incompat-report`フラグを付けて
ビルドを再実行することで表示できます。その後、開発者は依存関係を問題が修正された
バージョンに更新するか、依存関係の開発者と協力して問題の解決を
手助けすべきです。

## 設定 {#configuration}

この機能は、`.cargo/config.toml`の[`[future-incompat-report]`][config]
セクションで設定できます。現在サポートされているオプションは次のとおりです。

```toml
[future-incompat-report]
frequency = "always"
```

frequencyでサポートされている値は`"always"`と`"never"`で、`cargo build` / `cargo check`の
最後にメッセージを表示するかどうかを制御します。

[config]: config.md#future-incompat-report
