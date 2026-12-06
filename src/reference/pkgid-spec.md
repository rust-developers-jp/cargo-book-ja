# パッケージID指定 {#package-id-specifications}

## パッケージID指定 {#package-id-specifications-1}

Cargoのサブコマンドでは、更新、クリーン、ビルドなどのさまざまな操作のために、
依存関係グラフ内の特定のパッケージを参照する必要がよくあります。
この問題を解決するため、Cargoは*パッケージID指定*（Package ID Specification）をサポートしています。
指定とは、パッケージのグラフ内にある1つのパッケージを一意に参照するために使われる文字列です。

指定は、`registry+https://github.com/rust-lang/crates.io-index#regex@1.4.3`のような完全修飾の形式でも、
`regex`のような省略形でも構いません。
省略形は、依存関係グラフ内の1つのパッケージを一意に識別できる限り使えます。
曖昧さがある場合は、限定子を追加して一意にすることができます。
例えば、グラフ内に`regex`パッケージの2つのバージョンがある場合は、
`regex@1.4.3`のようにバージョンで限定して一意にできます。

例えば[cargo metadata](../commands/cargo-metadata.md)の出力など、cargoが出力するパッケージID指定は完全修飾されています。

### 指定の文法 {#specification-grammar}

パッケージID指定の正式な文法は次のとおりです。

```notrust
spec := pkgname |
        [ kind "+" ] proto "://" hostname-and-path [ "?" query] [ "#" ( pkgname | semver ) ]
query = ( "branch" | "tag" | "rev" ) "=" ref
pkgname := name [ ("@" | ":" ) semver ]
semver := digits [ "." digits [ "." digits [ "-" prerelease ] [ "+" build ]]]

kind = "registry" | "git" | "path"
proto := "http" | "git" | "file" | ...
```

ここで、角括弧はその内容が省略可能であることを示します。

URL形式は、git依存関係に使うことも、異なるレジストリなど異なるソースから来たパッケージを区別するために使うこともできます。

### 指定の例 {#example-specifications}

次は、`crates.io`上の`regex`パッケージへの参照です。

| 指定                                                              | 名前    | バージョン |
|:------------------------------------------------------------------|:-------:|:-------:|
| `regex`                                                           | `regex` | `*`     |
| `regex@1.4`                                                       | `regex` | `1.4.*` |
| `regex@1.4.3`                                                     | `regex` | `1.4.3` |
| `https://github.com/rust-lang/crates.io-index#regex`              | `regex` | `*`     |
| `https://github.com/rust-lang/crates.io-index#regex@1.4.3`        | `regex` | `1.4.3` |
| `registry+https://github.com/rust-lang/crates.io-index#regex@1.4.3` | `regex` | `1.4.3` |

次は、いくつかの異なるgit依存関係に対する指定の例です。

| 指定                                                       | 名前             | バージョン  |
|:-----------------------------------------------------------|:----------------:|:--------:|
| `https://github.com/rust-lang/cargo#0.52.0`                | `cargo`          | `0.52.0` |
| `https://github.com/rust-lang/cargo#cargo-platform@0.1.2`  | <nobr>`cargo-platform`</nobr> | `0.1.2`  |
| `ssh://git@github.com/rust-lang/regex.git#regex@1.4.3`     | `regex`          | `1.4.3`  |
| `git+ssh://git@github.com/rust-lang/regex.git#regex@1.4.3` | `regex`          | `1.4.3`  |
| `git+ssh://git@github.com/rust-lang/regex.git?branch=dev#regex@1.4.3` | `regex`          | `1.4.3`  |

ファイルシステム上のローカルパッケージは、`file://`URLを使って参照できます。

| 指定                                        | 名前  | バージョン |
|:--------------------------------------------|:-----:|:-------:|
| `file:///path/to/my/project/foo`            | `foo` | `*`     |
| `file:///path/to/my/project/foo#1.1.8`      | `foo` | `1.1.8` |
| `path+file:///path/to/my/project/foo#1.1.8` | `foo` | `1.1.8` |

### 指定の簡潔さ {#brevity-of-specifications}

この目的は、依存関係グラフ内のパッケージを参照するための、簡潔な構文と網羅的な構文の両方を可能にすることです。
曖昧な参照は、1つ以上のパッケージを参照する可能性があります。
ほとんどのコマンドは、同じ指定で複数のパッケージを参照できてしまう場合にエラーを生成します。
