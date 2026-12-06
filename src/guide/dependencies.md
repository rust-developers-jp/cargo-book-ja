# 依存関係 {#dependencies}

[crates.io]は、Rustコミュニティの中心的な[*パッケージレジストリ*][def-package-registry]であり、[パッケージ][def-package]を見つけてダウンロードする場所として機能します。`cargo`は、要求されたパッケージを見つけるためにデフォルトでこれを使用するよう設定されています。

[crates.io]でホストされているライブラリに依存するには、それを`Cargo.toml`に追加します。

[crates.io]: https://crates.io/

## 依存関係の追加 {#adding-a-dependency}

`Cargo.toml`にまだ`[dependencies]`セクションがない場合はそれを追加し、使用したい[クレート][def-crate]の名前とバージョンを記述します。この例では、`time`クレートへの依存関係を追加しています。

```toml
[dependencies]
time = "0.1.12"
```

バージョン文字列は[SemVer]のバージョン要件です。ここで指定できるオプションの詳細については、[依存関係の指定](../reference/specifying-dependencies.md)のドキュメントを参照してください。

[SemVer]: https://semver.org

`regex`クレートへの依存関係も追加したい場合でも、記述するクレートごとに`[dependencies]`を追加する必要はありません。`time`クレートと`regex`クレートに依存する場合、`Cargo.toml`ファイル全体は次のようになります。

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
time = "0.1.12"
regex = "0.1.41"
```

`cargo build`を再実行すると、Cargoは新しい依存関係とその依存関係のすべてを取得し、それらをすべてコンパイルして、`Cargo.lock`を更新します。

```console
$ cargo build
      Updating crates.io index
   Downloading memchr v0.1.5
   Downloading libc v0.1.10
   Downloading regex-syntax v0.2.1
   Downloading memchr v0.1.5
   Downloading aho-corasick v0.3.0
   Downloading regex v0.1.41
     Compiling memchr v0.1.5
     Compiling libc v0.1.10
     Compiling regex-syntax v0.2.1
     Compiling memchr v0.1.5
     Compiling aho-corasick v0.3.0
     Compiling regex v0.1.41
     Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

`Cargo.lock`には、これらすべての依存関係でどのリビジョンが使用されたかについての正確な情報が含まれています。

これで、`regex`が更新されても、`cargo update`を実行することを選ぶまでは、同じリビジョンでビルドされ続けます。

これで、`main.rs`で`regex`ライブラリを使用できます。

```rust,ignore
use regex::Regex;

fn main() {
    let re = Regex::new(r"^\d{4}-\d{2}-\d{2}$").unwrap();
    println!("Did our date match? {}", re.is_match("2014-01-01"));
}
```

実行すると次のように表示されます。

```console
$ cargo run
   Running `target/hello_world`
Did our date match? true
```

[def-crate]:             ../appendix/glossary.md#crate             '"crate"（用語集の項目）'
[def-package]:           ../appendix/glossary.md#package           '"package"（用語集の項目）'
[def-package-registry]:  ../appendix/glossary.md#package-registry  '"package-registry"（用語集の項目）'
