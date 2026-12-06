# ビルドパフォーマンスの最適化 {#optimizing-build-performance}

Cargoの設定オプションやソースコードの構成パターンを用いて、状況によってはそれほど重要でない他の側面よりもビルドパフォーマンスを優先することで、ビルドパフォーマンスを向上させることができます。

ランタイムパフォーマンスを最適化する場合と同様に、これらの変更は必ず実際に重視するワークフローに対して計測してください。ここで示すのは一般的なガイドラインであり、状況は異なる可能性があるため、これらのアプローチの中には、あなたのユースケースではかえってビルドパフォーマンスを悪化させるものがあるかもしれません。

検討すべきワークフローの例には次のようなものがあります。
- 開発中のコンパイラーからのフィードバック（コードを変更した後の`cargo check`）
- 開発中のテストからのフィードバック（コードを変更した後の`cargo test`）
- CIビルド

## Cargoとコンパイラーの設定 {#cargo-and-compiler-configuration}

Cargoは、デバッグのしやすさ、ランタイムパフォーマンス、ビルドパフォーマンス、バイナリサイズなど、いくつかの側面のバランスを取ろうとする設定のデフォルト値を使用しています。このセクションでは、これらのデフォルト値を変更するためのいくつかのアプローチを説明します。これらはビルドパフォーマンスを最大化するように設計されているはずのものです。

デフォルト値を上書きする一般的な場所は次のとおりです。
- [`Cargo.toml`マニフェスト](../reference/profiles.md)
  - プロジェクトに貢献するすべての開発者が利用できる
  - サポートされる設定が限られている（これを拡張することについては[#12738](https://github.com/rust-lang/cargo/issues/12738)を参照）
- [`$WORKSPACE_ROOT/.cargo/config.toml`設定ファイル](../reference/config.md)
  - プロジェクトに貢献するすべての開発者が利用できる
  - `Cargo.toml`とは異なり、`cargo`をどのディレクトリから実行するかに影響される（[#2930](https://github.com/rust-lang/cargo/issues/2930)を参照）
- [`$CARGO_HOME/.cargo/config.toml`設定ファイル](../reference/config.md)
  - 開発者が自身の開発用のデフォルト値を制御するためのもの

### 生成されるデバッグ情報の量を減らす {#reduce-amount-of-generated-debug-information}

推奨：`Cargo.toml`または`.cargo/config.toml`に以下を追加します。

```toml
[profile.dev]
debug = "line-tables-only"

[profile.dev.package."*"]
debug = false
```

これにより、次のようになります。
- [`dev`プロファイル](../reference/profiles.md#dev)（開発用コマンドのデフォルト）を次のように変更します。
  - ワークスペースメンバーの[デバッグ情報](../reference/profiles.md#debug)を、有用なパニックのバックトレースに必要なものに限定する
  - 依存関係のデバッグ情報を一切生成しない

トレードオフ：
- ✅ コード生成の高速化（`cargo build`）
- ✅ リンク時間の短縮
- ✅ `target`ディレクトリのディスク使用量の削減
- ❌ 高品質なデバッガー体験を得るには、[`--profile debug`](../reference/profiles.md#debug-profile)による完全な再ビルドが必要

### 代替のコード生成バックエンドを使用する {#use-an-alternative-codegen-backend}

推奨：

- Craneliftコード生成バックエンドのrustupコンポーネントをインストールします
    ```console
    $ rustup component add rustc-codegen-cranelift-preview --toolchain nightly
    ```
- `Cargo.toml`または`.cargo/config.toml`に以下を追加します。
    ```toml
    [profile.dev]
    codegen-backend = "cranelift"
    ```
- `-Z codegen-backend`を付けてCargoを実行するか、`.cargo/config.toml`で[`codegen-backend`](../reference/unstable.md#codegen-backend)機能を有効にします。
  - これは現在不安定な機能であるため必要です。

これにより、[`dev`プロファイル](../reference/profiles.md#dev)が、デフォルトのLLVMバックエンドの代わりに[Craneliftコード生成バックエンド](https://github.com/rust-lang/rustc_codegen_cranelift)を使用してマシンコードを生成するように変更されます。CraneliftバックエンドはLLVMよりも高速にコードを生成するはずであり、その結果ビルドパフォーマンスが向上するはずです。

トレードオフ：
- ✅ コード生成の高速化（`cargo build`）
- ❌ **nightly版のRustと[不安定なCargoの機能][codegen-backend-feature]の使用が必要**
- ❌ 生成されたコードのランタイムパフォーマンスが低下する
  - `cargo test`のビルド部分は高速化されるが、テスト実行部分は遅くなる可能性がある
- ❌ [特定のターゲット](https://github.com/rust-lang/rustc_codegen_cranelift?tab=readme-ov-file#platform-support)でのみ利用可能
- ❌ Rustのすべての機能（例：アンワインド）をサポートしていない可能性がある

[codegen-backend-feature]: ../reference/unstable.md#codegen-backend

### 実験的な並列フロントエンドを有効にする {#enable-the-experimental-parallel-frontend}

推奨：`.cargo/config.toml`に以下を追加します。

```toml
[build]
rustflags = "-Zthreads=8"
```

この[`rustflags`][build.rustflags]は、Rustコンパイラーの[並列フロントエンド][parallel-frontend-blog]を有効にし、`n`個のスレッドを使用するよう指示します。`n`の値はシステムで利用可能なコア数に応じて選ぶべきですが、増やすほど効果は逓減します。スレッド数は最大でも`8`にすることを推奨します。

トレードオフ：
- ✅ ビルド時間の短縮（`cargo check`と`cargo build`の両方）
- ❌ **nightly版のRustと[不安定なRustの機能][parallel-frontend-issue]の使用が必要**

[parallel-frontend-blog]: https://blog.rust-lang.org/2023/11/09/parallel-rustc/
[parallel-frontend-issue]: https://github.com/rust-lang/rust/issues/113349
[build.rustflags]: ../reference/config.md#buildrustflags

### 代替のリンカーを使用する {#use-an-alternative-linker}

検討：[LLD](https://lld.llvm.org/)、[mold](https://github.com/rui314/mold)、[wild](https://github.com/davidlattimore/wild)などの代替リンカーをインストールして設定すること。例えば、Linuxでmoldを設定するには、`.cargo/config.toml`に以下を追加します。

```toml
[target.'cfg(target_os = "linux")']
# GCC 12以降がある場合のmold
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# それ以外の場合のmold
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=/path/to/mold"]
```

依存関係は並列にビルドされることがありますが、すべての依存関係のリンクはビルドの最後に一度に行われるため、特にインクリメンタルな再ビルドでは、リンクがビルド時間の大半を占めることがあります。多くの場合、Rustが使用するリンカーはすでにかなり高速であり、切り替えによる効果はそれに見合わないかもしれませんが、常にそうとは限りません。例えば、`x86_64-unknown-linux-gnu`以外のLinuxターゲットでは、依然としてかなり遅いLinuxのシステムリンカーが使用されています（詳細は[rust#39915](https://github.com/rust-lang/rust/issues/39915)を参照）。

トレードオフ：
- ✅ リンク時間の短縮
- ❌ すべてのユースケースをサポートしていない可能性がある。特にCやC++の依存関係に依存している場合

### ワークスペース全体でフィーチャーを解決する {#resolve-features-for-the-whole-workspace}

<!-- 翻訳者コメント: 「フィーチャー」は原文の「features」の訳で、Cargoのフィーチャー（features）を指します。一般的な意味の「feature」は「機能」と訳しています。 -->

検討：プロジェクトの`.cargo/config.toml`に以下を追加すること

```toml
[resolver]
feature-unification = "workspace"
```

`cargo`を実行すると、選択したワークスペースメンバーに基づいて[フィーチャーが有効化されます][resolver-features]。しかし、アプリケーションに貢献する際には、アプリケーション内のさまざまなパッケージをビルドしてテストする必要がある場合があり、共通の依存関係に対して異なるフィーチャーの組み合わせが有効化されるために、余分な再ビルドが発生することがあります。[`feature-unification`][feature-unification]を使用すると、現在ビルド・テストしているパッケージにかかわらず同じ依存関係のフィーチャーの組み合わせが有効化されるようにすることで、より多くの依存関係のビルドを再利用できます。

トレードオフ：
- ✅ ワークスペース内の異なるパッケージをビルドする際の再ビルドの削減
- ❌ **nightly版のRustと[不安定なCargoの機能][feature-unification]の使用が必要**
- ❌ あるパッケージがフィーチャーを有効化することで、本来そのフィーチャーを有効化すべきなのにしていない他のパッケージのバグが隠れてしまう可能性がある
- ❌ `--workspace`によるフィーチャーの統合がうまくいかない場合、この方法もうまくいかない

[resolver-features]: ../reference/resolver.md#features
[feature-unification]: ../reference/unstable.md#feature-unification

## ビルドされるコードを減らす {#reducing-built-code}

### 未使用の依存関係を削除する {#removing-unused-dependencies}

[`cargo::unused_dependencies`](../reference/lints.md#unused_dependencies)は、ほとんどの未使用の依存関係を、誤検知が少ない形で特定します。

それ以外のものについては、非表示になっている[`cargo::unused_dependencies`]の結果を定期的に確認してください。
```console
$ CARGO_LOG=cargo::diagnostics::rules::unused_dependencies=debug cargo check --workspace --all-targets
```
これにより、次のものについて未使用の可能性がある依存関係が表示されます。
- レジストリおよびgitの依存関係
- [`package.rust-version`]が古すぎて`[lints.cargo]`を使用できない場合
- 依存関係が推移的な依存関係のバージョンを制約するために使われている*かもしれない*場合（代わりに`[target."cfg(false)".dependencies]`を使用してください）
- 依存関係が推移的な依存関係のフィーチャーを有効化するために使われている*かもしれない*場合
- `[dev-dependencies]`（これらを利用するものがすべてビルドされることを保証する方法がまだないため）

コードを変更する際、ある依存関係がもう使われておらず削除できることは見落としやすいものです。

トレードオフ：
- ✅ フルビルドとリンクの時間の短縮
- ❌ 誤検知の中から未使用の依存関係を見分けるのに手間がかかる

[`cargo::unused_dependencies`]: ../reference/lints.md#unused_dependencies
[`package.rust-version`]: ../reference/rust-version.md

### 依存関係の未使用のフィーチャーを削除する {#removing-unused-features-from-dependencies}

推奨：[cargo-features-manager](https://crates.io/crates/cargo-features-manager)、[cargo-unused-features](https://crates.io/crates/cargo-unused-features)などのサードパーティ製ツールを使用して、依存関係の未使用のフィーチャーを削除できるか定期的に確認してください。

コードを変更する際、依存関係のフィーチャーがもう使われておらず削除できることは見落としやすいものです。これにより、ビルドされる推移的な依存関係の数を減らしたり、クレート内でビルドされるコードの量を減らしたりできます。フィーチャーを削除する際には特に注意が必要です。フィーチャーは、コンパイルやテストからは必ずしも明らかでない、望ましい動作やパフォーマンスの変化のために使われている場合もあるためです。

トレードオフ：
- ✅ フルビルドとリンクの時間の短縮
- ❌ フィーチャーを誤って未使用と判定する可能性がある
