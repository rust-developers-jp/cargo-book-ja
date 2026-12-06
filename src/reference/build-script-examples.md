# ビルドスクリプトの例 {#build-script-examples}

以下のセクションでは、ビルドスクリプトを書く例をいくつか紹介します。

一般的なビルドスクリプトの機能の一部は、[crates.io]上のクレートで見つけることができます。
利用可能なものを確認するには、[`build-dependencies`
キーワード](https://crates.io/keywords/build-dependencies)を見てください。以下は人気のあるクレートの
一部です[^†]。

* [`bindgen`](https://crates.io/crates/bindgen) --- CライブラリへのRust
  FFIバインディングを自動生成します。
* [`cc`](https://crates.io/crates/cc) --- C/C++/アセンブリをコンパイルします。
* [`pkg-config`](https://crates.io/crates/pkg-config) --- `pkg-config`ユーティリティを使って
  システムライブラリを検出します。
* [`cmake`](https://crates.io/crates/cmake) --- `cmake`ビルドツールを実行してネイティブライブラリをビルドします。
* [`autocfg`](https://crates.io/crates/autocfg)、
  [`rustc_version`](https://crates.io/crates/rustc_version)、
  [`version_check`](https://crates.io/crates/version_check) --- これらのクレートは、
  コンパイラーのバージョンなど、現在の`rustc`に基づく条件付きコンパイルを
  実装する方法を提供します。

[^†]: この一覧は推奨を意味するものではありません。どれがプロジェクトに適しているかは、
依存関係を評価して判断してください。

## コード生成 {#code-generation}

一部のCargoパッケージでは、さまざまな理由から、コンパイルの直前にコードを生成する
必要があります。ここでは、ビルドスクリプトの一部としてライブラリ呼び出しを生成する
簡単な例を順に見ていきます。

まず、このパッケージのディレクトリ構造を見てみましょう。

```text
.
├── Cargo.toml
├── build.rs
└── src
    └── main.rs

1 directory, 3 files
```

ここでは、`build.rs`ビルドスクリプトと、`main.rs`にあるバイナリがあることがわかります。
このパッケージには基本的なマニフェストがあります。

```toml
# Cargo.toml

[package]
name = "hello-from-generated-code"
version = "0.1.0"
edition = "2024"
```

ビルドスクリプトの中身を見てみましょう。

```rust,no_run
// build.rs

use std::env;
use std::fs;
use std::path::Path;

fn main() {
    let out_dir = env::var_os("OUT_DIR").unwrap();
    let dest_path = Path::new(&out_dir).join("hello.rs");
    fs::write(
        &dest_path,
        "pub fn message() -> &'static str {
            \"Hello, World!\"
        }
        "
    ).unwrap();
    println!("cargo::rerun-if-changed=build.rs");
}
```

ここでいくつか注目すべき点があります。

* スクリプトは`OUT_DIR`環境変数を使って、出力ファイルを置くべき場所を
  見つけます。入力ファイルの場所を見つけるにはプロセスの現在の作業ディレクトリを
  使えますが、この例では入力ファイルはありません。
* 一般に、ビルドスクリプトは`OUT_DIR`の外にあるファイルを変更すべきではありません。
  一見問題ないように思えるかもしれませんが、そのようなクレートを依存関係として使うと
  問題が生じます。なぜなら、`.cargo/registry`内のソースは不変であるべきという
  *暗黙の*不変条件があるからです。`cargo`はパッケージング時にそのようなスクリプトを
  許可しません。
  * プロジェクトによっては、生成されたファイルをチェックインしてソースコードとして扱いたい
    場合があります。しかしその場合、ファイルは`build.rs`から生成すべきではありません。
    代わりに、ファイルが生成されたバージョンと正確に一致するかをチェックし、*一致しない場合は
    失敗する*テストなどを用意し、そのテストをCIの一部として実行してください。（テストは
    比較用の一時ファイルを生成でき、生成されたファイルを更新したい場合は、
    チェックインされたファイルをその一時ファイルで置き換えればよいです。）
* このスクリプトは小さな生成ファイルを書き出すだけなので、比較的単純です。
  例えば、Cヘッダーファイルや他の言語の定義からRustモジュールを生成するなど、
  より複雑な操作を行うことも考えられます。
* [`rerun-if-changed`命令](build-scripts.md#rerun-if-changed)は、
  ビルドスクリプト自体が変更された場合にのみビルドスクリプトを再実行すればよいことを
  Cargoに伝えます。この行がない場合、Cargoはパッケージ内のいずれかのファイルが変更されると
  自動的にビルドスクリプトを実行します。コード生成で入力ファイルを使う場合は、
  ここでそれらの各ファイルの一覧を出力します。

次に、ライブラリ本体を見てみましょう。

```rust,ignore
// src/main.rs

include!(concat!(env!("OUT_DIR"), "/hello.rs"));

fn main() {
    println!("{}", message());
}
```

ここで本当の魔法が起こります。ライブラリは、rustcが定義する
[`include!`マクロ][include-macro]を[`concat!`][concat-macro]マクロおよび[`env!`][env-macro]マクロと
組み合わせて使い、生成されたファイル（`hello.rs`）をクレートのコンパイルに取り込んでいます。

ここで示した構造を使えば、クレートはビルドスクリプト自体から任意の数の生成ファイルを
取り込むことができます。

[include-macro]: ../../std/macro.include.html
[concat-macro]: ../../std/macro.concat.html
[env-macro]: ../../std/macro.env.html

## ネイティブライブラリのビルド {#building-a-native-library}

パッケージの一部として、ネイティブのCやC++のコードをビルドする必要がある場合があります。
これは、Rustクレート自体よりも前にビルドスクリプトを活用してネイティブライブラリを
ビルドする、もう1つの優れたユースケースです。例として、Cを呼び出して
「Hello, World!」を出力するRustライブラリを作成します。

先ほどと同様に、まずパッケージのレイアウトを見てみましょう。

```text
.
├── Cargo.toml
├── build.rs
└── src
    ├── hello.c
    └── main.rs

1 directory, 4 files
```

先ほどとかなり似ています！次にマニフェストです。

```toml
# Cargo.toml

[package]
name = "hello-world-from-c"
version = "0.1.0"
edition = "2024"
```

今のところビルド依存関係は使わないので、ビルドスクリプトを見てみましょう。

```rust,no_run
// build.rs

use std::process::Command;
use std::env;
use std::path::Path;

fn main() {
    let out_dir = env::var("OUT_DIR").unwrap();

    // このアプローチにはいくつかの欠点があることに注意。以下のコメントでは、
    // これらのコマンドの移植性を改善する方法を詳しく説明する。
    Command::new("gcc").args(&["src/hello.c", "-c", "-fPIC", "-o"])
                       .arg(&format!("{}/hello.o", out_dir))
                       .status().unwrap();
    Command::new("ar").args(&["crus", "libhello.a", "hello.o"])
                      .current_dir(&Path::new(&out_dir))
                      .status().unwrap();

    println!("cargo::rustc-link-search=native={}", out_dir);
    println!("cargo::rustc-link-lib=static=hello");
    println!("cargo::rerun-if-changed=src/hello.c");
}
```

このビルドスクリプトは、まず（`gcc`を呼び出して）Cファイルをオブジェクトファイルに
コンパイルし、次に（`ar`を呼び出して）このオブジェクトファイルを静的ライブラリに
変換します。最後のステップは、出力が`out_dir`にあること、そしてコンパイラーが
`-l static=hello`フラグによってクレートを`libhello.a`に静的にリンクすべきであることを
Cargo自身にフィードバックすることです。

このハードコードされたアプローチにはいくつかの欠点があることに注意してください。

* `gcc`コマンド自体はプラットフォーム間で移植性がありません。例えば、Windowsプラットフォームに
  `gcc`がある可能性は低く、すべてのUnixプラットフォームに`gcc`があるとも限りません。
  `ar`コマンドも同様の状況です。
* これらのコマンドはクロスコンパイルを考慮していません。Androidのようなプラットフォーム向けに
  クロスコンパイルする場合、`gcc`がARM実行ファイルを生成する可能性は低いでしょう。

でも心配はいりません。ここで`build-dependencies`のエントリーが役に立ちます！
Cargoのエコシステムには、この種の作業をはるかに簡単で、移植性が高く、標準化されたものにする
パッケージが数多くあります。[crates.io]の[`cc`
クレート](https://crates.io/crates/cc)を試してみましょう。まず、`Cargo.toml`の
`build-dependencies`にこれを追加します。

```toml
[build-dependencies]
cc = "1.0"
```

そして、このクレートを使うようにビルドスクリプトを書き直します。

```rust,ignore
// build.rs

fn main() {
    cc::Build::new()
        .file("src/hello.c")
        .compile("hello");
    println!("cargo::rerun-if-changed=src/hello.c");
}
```

[`cc`クレート][`cc` crate]は、Cコードに対するビルドスクリプトのさまざまな要件を抽象化します。

* 適切なコンパイラーを呼び出します（Windowsの場合はMSVC、MinGWの場合は`gcc`、
  Unixプラットフォームの場合は`cc`など）。
* 使用するコンパイラーに適切なフラグを渡すことで、`TARGET`変数を考慮します。
* `OPT_LEVEL`や`DEBUG`などの他の環境変数も、すべて自動的に
  処理されます。
* stdoutへの出力や`OUT_DIR`の場所も`cc`ライブラリによって
  処理されます。

ここから、すべてのビルドスクリプトでロジックを重複させるのではなく、
できるだけ多くの機能を共通のビルド依存関係に任せることの大きな利点が
見えてきます！

ケーススタディに戻って、`src`ディレクトリの中身を簡単に見てみましょう。

```c
// src/hello.c

#include <stdio.h>

void hello() {
    printf("Hello, World!\n");
}
```

```rust,ignore
// src/main.rs

// `#[link]`属性がないことに注目。リンクするものを選択する責任を
// ソースファイルにハードコードするのではなく、ビルドスクリプトに委ねている。
unsafe extern { fn hello(); }

fn main() {
    unsafe { hello(); }
}
```

これで完成です！これで、ビルドスクリプト自体を使ってCargoパッケージからCコードを
ビルドする例は完了です。また、多くの状況でビルド依存関係を使うことが
いかに重要で、さらにずっと簡潔にもなる理由もわかります！

また、ビルドスクリプトが、実行時のクレート自体のためではなく、純粋にビルドプロセスの
ためだけにクレートを依存関係として使用する簡単な例も見ました。

[`cc` crate]: https://crates.io/crates/cc

## システムライブラリへのリンク {#linking-to-system-libraries}

この例では、システムライブラリをリンクする方法と、このユースケースをサポートするために
ビルドスクリプトがどのように使われるかを示します。

Rustクレートは、システムが提供するネイティブライブラリにリンクして、その機能をバインドしたり、
単に実装の詳細の一部として使用したりしたいことがよくあります。これをプラットフォームに
依存しない方法で行うのは、非常に微妙な問題です。可能であれば、利用者にとって
できるだけ簡単になるように、できるだけ多くの作業を外部に任せるのが最善です。

この例では、システムのzlibライブラリへのバインディングを作成します。
これは、ほとんどのUnix系システムに一般的に存在する、データ圧縮を提供するライブラリです。
これはすでに[`libz-sys`
クレート][`libz-sys` crate]でラップされていますが、この例では極めて単純化したバージョンを作ります。
完全な例については[ソースコード][libz-source]を参照してください。

ライブラリの場所を簡単に見つけるために、[`pkg-config`クレート][`pkg-config` crate]を使います。
このクレートは、システムの`pkg-config`ユーティリティを使ってライブラリに関する情報を
検出します。ライブラリをリンクするために必要なことを自動的にCargoに伝えてくれます。
これはおそらく、`pkg-config`がインストールされたUnix系システムでのみ動作します。
まずマニフェストをセットアップしましょう。

```toml
# Cargo.toml

[package]
name = "libz-sys"
version = "0.1.0"
edition = "2024"
links = "z"

[build-dependencies]
pkg-config = "0.3.16"
```

`package`テーブルに`links`キーを含めていることに注目してください。これは、
`libz`ライブラリにリンクしていることをCargoに伝えます。これを活用する例については
[「別の`sys`クレートを使う」](#using-another-sys-crate)を参照してください。

ビルドスクリプトはかなり単純です。

```rust,ignore
// build.rs

fn main() {
    pkg_config::Config::new().probe("zlib").unwrap();
    println!("cargo::rerun-if-changed=build.rs");
}
```

基本的なFFIバインディングで例を仕上げましょう。

```rust,ignore
// src/lib.rs

use std::os::raw::{c_uint, c_ulong};

unsafe extern "C" {
    pub fn crc32(crc: c_ulong, buf: *const u8, len: c_uint) -> c_ulong;
}

#[test]
fn test_crc32() {
    let s = "hello";
    unsafe {
        assert_eq!(crc32(0, s.as_ptr(), s.len() as c_uint), 0x3610a686);
    }
}
```

`cargo build -vv`を実行すると、ビルドスクリプトからの出力を確認できます。`libz`が
すでにインストールされているシステムでは、次のようになるでしょう。

```text
[libz-sys 0.1.0] cargo::rustc-link-search=native=/usr/lib
[libz-sys 0.1.0] cargo::rustc-link-lib=z
[libz-sys 0.1.0] cargo::rerun-if-changed=build.rs
```

いいですね！`pkg-config`がライブラリを見つけ、その場所をCargoに伝える作業を
すべて行ってくれました。

パッケージがライブラリのソースを同梱し、システム上でライブラリが見つからない場合や、
フィーチャーまたは環境変数が設定されている場合に、それを静的にビルドすることは
珍しくありません。例えば、実際の[`libz-sys`クレート][`libz-sys` crate]は、
環境変数`LIBZ_SYS_STATIC`または`static`フィーチャーをチェックして、システムライブラリを
使う代わりにソースからビルドします。より完全な例については[ソース][libz-source]を
参照してください。

[`libz-sys` crate]: https://crates.io/crates/libz-sys
[`pkg-config` crate]: https://crates.io/crates/pkg-config
[libz-source]: https://github.com/rust-lang/libz-sys

## 別の`sys`クレートを使う {#using-another-sys-crate}

`links`キーを使用すると、クレートは、それに依存する他のクレートが読み取れる
メタデータを設定できます。これにより、クレート間で情報を伝達する仕組みが
提供されます。この例では、実際の[`libz-sys`クレート][`libz-sys` crate]のzlibを使用する
Cライブラリを作成します。

zlibに依存するCライブラリがある場合、[`libz-sys`
クレート][`libz-sys` crate]を活用して、zlibを自動的に見つけたりビルドしたりできます。
これは、zlibが通常インストールされていないWindowsなどのクロスプラットフォームサポートに
最適です。`libz-sys`は、zlibのヘッダーファイルの場所を他のパッケージに伝えるために
[`include`
メタデータを設定します](https://github.com/rust-lang/libz-sys/blob/3c594e677c79584500da673f918c4d2101ac97a1/build.rs#L156)。
ビルドスクリプトは`DEP_Z_INCLUDE`環境変数でそのメタデータを読み取ることができます。
以下に例を示します。

```toml
# Cargo.toml

[package]
name = "z_user"
version = "0.1.0"
edition = "2024"

[dependencies]
libz-sys = "1.0.25"

[build-dependencies]
cc = "1.0.46"
```

ここでは`libz-sys`を含めています。これにより、最終的なライブラリで使われる`libz`が
1つだけになることが保証され、ビルドスクリプトからそれにアクセスできるようになります。

```rust,ignore
// build.rs

fn main() {
    let mut cfg = cc::Build::new();
    cfg.file("src/z_user.c");
    if let Some(include) = std::env::var_os("DEP_Z_INCLUDE") {
        cfg.include(include);
    }
    cfg.compile("z_user");
    println!("cargo::rerun-if-changed=src/z_user.c");
}
```

`libz-sys`が面倒な作業をすべて行ってくれるので、Cのソースコードはzlibのヘッダーを
インクルードできるようになり、まだインストールされていないシステムでも
ヘッダーが見つかるはずです。

```c
// src/z_user.c

#include "zlib.h"

// … zlibを使用する残りのコード。
```
## ターゲット設定の読み取り {#reading-target-configuration}

ビルドスクリプトがターゲットプラットフォームに基づいて判断する必要がある場合は、`cfg!`や
`#[cfg]`属性を使うのではなく、`CARGO_CFG_*`環境変数を読み取るべきです。これは、
ビルドスクリプトが*ホスト*マシン向けにコンパイルされてホストマシン上で実行される一方、
`CARGO_CFG_*`変数は*ターゲット*プラットフォームを反映するためです。
これはクロスコンパイル時に重要な違いです。
```rust,ignore
// build.rs

fn main() {
    // TARGETの設定を読み取る
    let target_os = std::env::var("CARGO_CFG_TARGET_OS").unwrap();

    if target_os == "windows" {
        println!("cargo::rustc-link-lib=userenv");
    } else if target_os == "linux" {
        println!("cargo::rustc-link-lib=pthread");
    }
}
```

一部の設定値には、カンマで区切られた複数の値が含まれる場合があることに注意してください
（例えば、`CARGO_CFG_TARGET_FAMILY`は`unix,wasm`になることがあります）。
これらの値をチェックする際は、適切に処理するようにしてください。

より便利な型付きのAPIとして、これらの詳細を処理してくれる[`build-rs`]クレートの
使用を検討してください。

[`build-rs`]: https://crates.io/crates/build-rs

## 条件付きコンパイル {#conditional-compilation}

ビルドスクリプトは[`rustc-cfg`命令][`rustc-cfg` instructions]を出力して、コンパイル時に
チェックできる条件を有効にすることができます。この例では、[`openssl`クレート][`openssl` crate]が
これを使ってOpenSSLライブラリの複数のバージョンをどのようにサポートしているかを見ていきます。

[`openssl-sys`クレート][`openssl-sys` crate]は、OpenSSLライブラリのビルドとリンクを実装しています。
複数の異なる実装（LibreSSLなど）と複数のバージョンをサポートしています。
`links`キーを利用して、他のビルドスクリプトに情報を渡せるようにしています。
渡すものの1つが`version_number`キーで、これは検出されたOpenSSLのバージョンです。
ビルドスクリプトのコードは[次の
ような](https://github.com/sfackler/rust-openssl/blob/dc72a8e2c429e46c275e528b61a733a66e7877fc/openssl-sys/build/main.rs#L216)ものです。

```rust,ignore
println!("cargo::metadata=version_number={openssl_version:x}");
```

この命令により、`openssl-sys`に直接依存するすべてのクレートで
`DEP_OPENSSL_VERSION_NUMBER`環境変数が設定されます。

より高レベルのインターフェースを提供する`openssl`クレートは、
`openssl-sys`を依存関係として指定しています。`openssl`のビルドスクリプトは、
`openssl-sys`のビルドスクリプトが生成したバージョン情報を
`DEP_OPENSSL_VERSION_NUMBER`環境変数で読み取ることができます。これを使って
いくつかの[`cfg`
値](https://github.com/sfackler/rust-openssl/blob/dc72a8e2c429e46c275e528b61a733a66e7877fc/openssl/build.rs#L18-L36)を生成します。

```rust,ignore
// （build.rsの一部）

println!("cargo::rustc-check-cfg=cfg(ossl101,ossl102)");
println!("cargo::rustc-check-cfg=cfg(ossl110,ossl110g,ossl111)");

if let Ok(version) = env::var("DEP_OPENSSL_VERSION_NUMBER") {
    let version = u64::from_str_radix(&version, 16).unwrap();

    if version >= 0x1_00_01_00_0 {
        println!("cargo::rustc-cfg=ossl101");
    }
    if version >= 0x1_00_02_00_0 {
        println!("cargo::rustc-cfg=ossl102");
    }
    if version >= 0x1_01_00_00_0 {
        println!("cargo::rustc-cfg=ossl110");
    }
    if version >= 0x1_01_00_07_0 {
        println!("cargo::rustc-cfg=ossl110g");
    }
    if version >= 0x1_01_01_00_0 {
        println!("cargo::rustc-cfg=ossl111");
    }
}
```

これらの`cfg`値は、[`cfg`属性][`cfg` attribute]や[`cfg`
マクロ][`cfg` macro]と組み合わせて使い、コードを条件付きで含めることができます。例えば、
SHA3のサポートはOpenSSL 1.1.1で追加されたため、古いバージョンでは[条件付きで
除外されます](https://github.com/sfackler/rust-openssl/blob/dc72a8e2c429e46c275e528b61a733a66e7877fc/openssl/src/hash.rs#L67-L85)。

```rust,ignore
// （opensslクレートの一部）

#[cfg(ossl111)]
pub fn sha3_224() -> MessageDigest {
    unsafe { MessageDigest(ffi::EVP_sha3_224()) }
}
```

もちろん、これを使う際には注意が必要です。生成されるバイナリがビルド環境に
さらに依存するようになるためです。この例では、バイナリが別のシステムに配布された場合、
そのシステムにまったく同じ共有ライブラリがない可能性があり、問題を引き起こす
おそれがあります。

[`cfg` attribute]: ../../reference/conditional-compilation.md#the-cfg-attribute
[`cfg` macro]: ../../std/macro.cfg.html
[`rustc-cfg` instructions]: build-scripts.md#rustc-cfg
[`openssl` crate]: https://crates.io/crates/openssl
[`openssl-sys` crate]: https://crates.io/crates/openssl-sys

[crates.io]: https://crates.io/
