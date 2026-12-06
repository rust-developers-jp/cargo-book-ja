# インストール {#installation}

## RustとCargoのインストール {#install-rust-and-cargo}

Cargoを入手する最も簡単な方法は、[rustup]を使って[Rust]の現在の安定版を
インストールすることです。`rustup`を使ってRustをインストールすると、`cargo`もインストールされます。

LinuxおよびmacOSシステムでは、次のようにします：

```console
curl https://sh.rustup.rs -sSf | sh
```

スクリプトがダウンロードされ、インストールが始まります。すべてうまくいけば、
次のように表示されます：

```console
Rust is installed now. Great!
```

Windowsでは、[rustup-init.exe]をダウンロードして実行してください。コンソールでインストールが始まり、
成功すると上記のメッセージが表示されます。

この後、`rustup`コマンドを使って、RustとCargoの`beta`チャンネルや`nightly`
チャンネルもインストールできます。

その他のインストール方法や情報については、Rustウェブサイトの
[インストール][install-rust]ページを参照してください。

## ソースからCargoをビルドしてインストールする {#build-and-install-cargo-from-source}

あるいは、[ソースからCargoをビルド][compiling-from-source]することもできます。

[rust]: https://www.rust-lang.org/
[rustup]: https://rustup.rs/
[rustup-init.exe]: https://win.rustup.rs/
[install-rust]: https://www.rust-lang.org/tools/install
[compiling-from-source]: https://github.com/rust-lang/cargo#compiling-from-source
