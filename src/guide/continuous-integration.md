# 継続的インテグレーション {#continuous-integration}

## はじめに {#getting-started}

基本的なCIでは、プロジェクトのビルドとテストを行います。

### GitHub Actions

GitHub Actionsでパッケージをテストするための`.github/workflows/ci.yml`ファイルのサンプルを次に示します。

```yaml
name: Cargo Build & Test

on:
  push:
  pull_request:

env:
  CARGO_TERM_COLOR: always

jobs:
  build_and_test:
    name: Rust project - latest
    runs-on: ubuntu-latest
    strategy:
      matrix:
        toolchain:
          - stable
          - beta
          - nightly
    steps:
      - uses: actions/checkout@v6
      - run: rustup update ${{ matrix.toolchain }} && rustup default ${{ matrix.toolchain }}
      - run: cargo build --verbose
      - run: cargo test --verbose

```

これにより、3つのリリースチャンネルすべてでテストが行われます（いずれかのツールチェーンのバージョンで失敗すると、ジョブ全体が失敗することに注意してください）。GitHubのUIで`"Actions" > "new workflow"`をクリックしてRustを選択し、[デフォルトの設定](https://github.com/actions/starter-workflows/blob/main/ci/rust.yml)をリポジトリに追加することもできます。詳細は[GitHub Actionsのドキュメント](https://docs.github.com/en/actions)を参照してください。

### GitLab CI

GitLab CIでパッケージをテストするための`.gitlab-ci.yml`ファイルのサンプルを次に示します。

```yaml
stages:
  - build

rust-latest:
  stage: build
  image: rust:latest
  script:
    - cargo build --verbose
    - cargo test --verbose

rust-nightly:
  stage: build
  image: rustlang/rust:nightly
  script:
    - cargo build --verbose
    - cargo test --verbose
  allow_failure: true
```

これにより、stableチャンネルとnightlyチャンネルでテストが行われますが、nightlyで何らかの破損があっても全体のビルドは失敗しません。詳細は[GitLab CIのドキュメント](https://docs.gitlab.com/ce/ci/yaml/index.html)を参照してください。

### builds.sr.ht

sr.htでパッケージをテストするための`.build.yml`ファイルのサンプルを次に示します。`<your repo>`と`<your project>`は、必ずクローンするリポジトリとクローン先のディレクトリに変更してください。

```yaml
image: archlinux
packages:
  - rustup
sources:
  - <your repo>
tasks:
  - setup: |
      rustup toolchain install nightly stable
      cd <your project>/
      rustup run stable cargo fetch
  - stable: |
      rustup default stable
      cd <your project>/
      cargo build --verbose
      cargo test --verbose
  - nightly: |
      rustup default nightly
      cd <your project>/
      cargo build --verbose ||:
      cargo test --verbose  ||:
  - docs: |
      cd <your project>/
      rustup run stable cargo doc --no-deps
      rustup run nightly cargo doc --no-deps ||:
```

これにより、stableチャンネルとnightlyチャンネルでテストとドキュメントのビルドが行われますが、nightlyで何らかの破損があっても全体のビルドは失敗しません。詳細は[builds.sr.htのドキュメント](https://man.sr.ht/builds.sr.ht/)を参照してください。


### CircleCI

CircleCIでパッケージをテストするための`.circleci/config.yml`ファイルのサンプルを次に示します。

```yaml
version: 2.1
jobs:
  build:
    docker:
      # 最新のものについては次を確認してください: https://circleci.com/developer/images/image/cimg/rust#image-tags
      - image: cimg/rust:1.77.2
    steps:
      - checkout
      - run: cargo test
```

フレーキーテストの検出、キャッシュ、アーティファクト管理などを含む、より複雑なパイプラインを実行するには、[CircleCI設定リファレンス](https://circleci.com/docs/configuration-reference/)を参照してください。

## 最新の依存関係の検証 {#verifying-latest-dependencies}

`Cargo.toml`で[依存関係を指定する](../reference/specifying-dependencies.md)場合、一般的にはバージョンの範囲にマッチします。すべてのバージョンの組み合わせを網羅的にテストするのは手に負えません。最新バージョンを検証すれば、少なくとも[`cargo add`]や[`cargo install`]を実行するユーザーに対するテストにはなります。

最新バージョンをテストする際の考慮事項には次のようなものがあります。
- ローカル開発やCIに影響する外部要因を最小限に抑えること
- 新しい依存関係が公開される頻度
- プロジェクトが許容できるリスクのレベル
- CIのコスト（CIサービスに並列ランナーの上限があり、上限に達すると新しいジョブが直列化されるといった間接的なコストを含む）

考えられる解決策には次のようなものがあります。
- [`Cargo.lock`をチェックインしない][why-have-cargolock-in-version-control]
  - PRの頻度によっては、多くのバージョンがテストされないままになる可能性がある
  - 決定性が犠牲になる
- 最新の依存関係を検証するCIジョブを用意し、「失敗しても続行」とマークする
  - CIサービスによっては、失敗が目立たない可能性がある
  - PRの頻度によっては、必要以上にリソースを使用する可能性がある
- 最新の依存関係を検証するスケジュール実行のCIジョブを用意する
  - ホスト型CIサービスは、しばらく更新されていないリポジトリのスケジュール実行ジョブを無効にすることがあり、受動的にメンテナンスされているパッケージに影響する
  - CIサービスによっては、失敗に対処できる人に通知が届かない可能性がある
  - 依存関係の公開頻度とのバランスが取れていないと、テストするバージョンが不十分になったり、冗長なテストを行ったりする可能性がある
- [Dependabot]や[RenovateBot]などを使って、PRを通じて定期的に依存関係を更新する
  - 依存関係ごとに個別のPRに分けることも、1つのPRにまとめることもできる
  - 必要なリソースだけを使用する
  - 頻度を設定して、CIリソースと依存関係のバージョンのカバレッジのバランスを取ることができる

GitHub Actionsを使用した、最新の依存関係を検証するCIジョブの例：
```yaml
jobs:
  latest_deps:
    name: Latest Dependencies
    runs-on: ubuntu-latest
    continue-on-error: true
    env:
      CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS: allow
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: cargo update --verbose
      - run: cargo build --verbose
      - run: cargo test --verbose
```
注：
- [`CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS`](../reference/config.md#resolverincompatible-rust-versions)は、プロジェクトの[Rustバージョン](../reference/rust-version.md)を理由に[リゾルバー](../reference/resolver.md)が選択する依存関係を制限しないようにするために設定されています。

プラットフォームごとやRustバージョンごとの失敗のリスクが高いプロジェクトでは、より多くの組み合わせをテストするとよいでしょう。

## `rust-version`の検証 {#verifying-rust-version}

[`rust-version`](../reference/manifest.md#the-rust-version-field)を指定するパッケージを公開する場合、そのフィールドの正しさを検証することが重要です。

これに役立つサードパーティ製ツールには次のようなものがあります。
- [`cargo-msrv`](https://crates.io/crates/cargo-msrv)
- [`cargo-hack`](https://crates.io/crates/cargo-hack)

GitHub Actionsを使用して、これを行う方法の一例：
```yaml
jobs:
  msrv:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v6
    - uses: taiki-e/install-action@cargo-hack
    - run: cargo hack check --rust-version --workspace --all-targets --ignore-private
```
これは、網羅性と所要時間のバランスを取ろうとしています。
- ほとんどのプロジェクトはプラットフォームに依存しないため、単一のプラットフォームを使用し、プラットフォーム固有の依存関係についてはそれ自身が動作を検証していると信頼する。
- コントリビューターが遭遇する問題のほとんどは動作ではなくAPIの利用可否に関するものであるため、`cargo check`を使用する。
- `rust-version`を気にするのは、検証対象のプロジェクトをレジストリを通じて利用する側だけであると想定しているため、未公開のパッケージはスキップする。

## 警告のチェック {#checking-for-warnings}

慣習的に、プロジェクトでは、公式のブランチでは「警告ゼロ」を保ちつつ、ローカル開発では緩くしておきたいものです。[`build.warnings = "deny"`]を使用すると、警告がある場合にCIジョブを失敗させることができます。

GitHub Actionsを使用した、警告をチェックするCIジョブの例：
```yaml
jobs:
  warnings:
    runs-on: ubuntu-latest
    env:
      CARGO_BUILD_WARNINGS: deny
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: rustup component add clippy
      - run: cargo clippy --all-targets --all-features --keep-going
```

考慮事項：
- 警告に関しては互換性の保証が限られているため、新しいツールチェーンのバージョンによってCIが失敗することがあります。新しいリリース時にツールチェーンをアップグレードするPRを作成する自動ジョブとあわせて、ツールチェーンのバージョンを固定することを検討してください。
- チェックするプラットフォーム、フィーチャー、パッケージ/ビルドターゲットの組み合わせを選ぶ際は、網羅性と所要時間のバランスを取る
- 一部のCIシステムには、lintを報告するための直接的な統合機能がある（例：GitHubで[`clippy-sarif`]を使用する）

## ロックファイルが更新されていることの確認 {#ensuring-the-lockfile-is-updated}

ロックファイルが古いままだと、[ロックファイルをコミットすることの利点][why-have-cargolock-in-version-control]が失われます。

GitHub Actionsを使用した、古いロックファイルをチェックするCIジョブの例：
```yaml
jobs:
  lockfile:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: cargo update --workspace --locked
```

[`build.warnings = "deny"`]: ../reference/config.md#buildwarnings
[`cargo add`]: ../commands/cargo-add.md
[`cargo install`]: ../commands/cargo-install.md
[`clippy-sarif`]: https://crates.io/crates/clippy-sarif
[Dependabot]: https://docs.github.com/en/code-security/dependabot/working-with-dependabot
[RenovateBot]: https://renovatebot.com/
[why-have-cargolock-in-version-control]: ../faq.md#why-have-cargolock-in-version-control
