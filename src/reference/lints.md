# リント {#lints}

> [!NOTE]
> この章では、`cargo`自体が出すリントについて説明します。

## Cargoリントの設定 {#configuring-cargo-lints}

Cargoリントは、`Cargo.toml`マニフェストの`[lints.cargo]`テーブルで設定できます。
キーは、`cargo::`接頭辞を除いたリント名です。
例えば次のようになります。

```toml
[lints.cargo]
unused_dependencies = "deny"
```

リントレベルと優先度の詳細については、[`[lints]`セクション](manifest.md#the-lints-section)を参照してください。

## リントグループ {#lint-groups}

Cargoには「リントグループ」という概念があり、
1つの名前で複数の警告をまとめて切り替えることができます。


| グループ             | 説明                                                              | デフォルトレベル |
|----------------------|-------------------------------------------------------------------|---------------|
| `cargo::default`     | デフォルトで有効なすべてのリント（correctness、style、suspicious） | warn/deny     |
| `cargo::correctness` | 明らかに誤っているか無意味なコード                                | deny          |
| `cargo::style`       | より慣用的な書き方をすべきコード                                  | warn          |
| `cargo::suspicious`  | 誤っているか無意味である可能性が高いコード                        | warn          |
| `cargo::pedantic`    | かなり厳格であるか、時折誤検知があるリント                        | allow         |
| `cargo::restriction` | Cargoの機能の使用を防ぐリント                                     | allow         |


## デフォルトでallow {#allowed-by-default}

これらのリントは、すべてデフォルトで「allow」レベルに設定されています。
- [`manual_readme`](#manual_readme)
- [`non_kebab_case_bins`](#non_kebab_case_bins)
- [`non_kebab_case_features`](#non_kebab_case_features)
- [`non_kebab_case_packages`](#non_kebab_case_packages)
- [`non_snake_case_features`](#non_snake_case_features)
- [`non_snake_case_packages`](#non_snake_case_packages)

## デフォルトでwarn {#warn-by-default}

これらのリントは、すべてデフォルトで「warn」レベルに設定されています。
- [`blanket_hint_mostly_unused`](#blanket_hint_mostly_unused)
- [`missing_lints_inheritance`](#missing_lints_inheritance)
- [`redundant_homepage`](#redundant_homepage)
- [`unknown_lints`](#unknown_lints)
- [`unused_dependencies`](#unused_dependencies)
- [`unused_workspace_dependencies`](#unused_workspace_dependencies)
- [`unused_workspace_package_fields`](#unused_workspace_package_fields)

## デフォルトでdeny {#deny-by-default}

これらのリントは、すべてデフォルトで「deny」レベルに設定されています。
- [`text_direction_codepoint_in_comment`](#text_direction_codepoint_in_comment)
- [`text_direction_codepoint_in_literal`](#text_direction_codepoint_in_literal)

## `blanket_hint_mostly_unused`

- グループ: `suspicious`
- レベル: `warn`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does}
`hint-mostly-unused`がすべての依存関係に適用されているかどうかをチェックします。

### なぜ悪いのか {#why-is-this-bad}
`hint-mostly-unused`は、クレートのAPIの大部分が、それに依存するものから使われないことを示します。
このヒントは、まったく使われないアイテムのコンパイル時間を最小化しようとすることで、ビルドを高速化できます。
この基準に当てはまらないクレートに誤って適用すると、ビルドは速くなるどころか遅くなります。
このヒントは、これらの基準を満たす依存関係に選択的に適用すべきです。
全体に適用するのは常に誤った適用であり、ビルドを遅くする可能性が高いです。

### 例 {#example}
```toml
[profile.dev.package."*"]
hint-mostly-unused = true
```

代わりに次のようにすべきです。
```toml
[profile.dev.package.huge-mostly-unused-dependency]
hint-mostly-unused = true
```


## `manual_readme`

- グループ: `pedantic`
- レベル: `allow`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-1}

推測可能な`package.readme`フィールドをチェックします。

[`package.readme`のリファレンスドキュメント](manifest.md#the-readme-field)も参照してください。

### なぜ悪いのか {#why-is-this-bad-1}

ボイラープレートが増えます。

### 欠点 {#drawbacks}

ファイル名を正しく付けたかどうかが分かりにくくなる可能性があります。

### 例 {#example-1}

```toml
[package]
name = "foo"
readme = "README.md"
```

次のように書くべきです。

```toml
[package]
name = "foo"
```


## `missing_lints_inheritance`

- グループ: `suspicious`
- レベル: `warn`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-2}

`workspace.lints`が存在するのに`lints`テーブルを持たないパッケージをチェックします。

### なぜ悪いのか {#why-is-this-bad-2}

多くの人が、`workspace.lints`は暗黙的に継承されると誤解していますが、実際にはそうではありません。

### 欠点 {#drawbacks-1}

### 例 {#example-2}

```toml
[workspace.lints.cargo]
```

次のように書くべきです。

```toml
[workspace.lints.cargo]

[lints]
workspace = true
```

または、空の`[lints]`テーブルを追加して、継承するつもりがないことを明示してください。

```toml
[workspace.lints.cargo]

[lints]
```


## `non_kebab_case_bins`

- グループ: `pedantic`
- レベル: `allow`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-3}

明示的・暗黙的なものを含め、ケバブケースでないバイナリ名を検出します。

### なぜ悪いのか {#why-is-this-bad-3}

ケバブケースのバイナリ名は、コマンドラインツールで一般的な慣習です。

### 欠点 {#drawbacks-2}

バイナリ名を変更すると、既存のユーザーに混乱を招きます。

バイナリは、外部で管理されている慣習に従う必要がある場合があり、その中には異なる命名規則が含まれることがあります。

GUIアプリケーションでは、「Title Case」や「Sentence case」のような、よりユーザー向けの命名規則を選びたい場合があります。

### 例 {#example-3}

```toml
[[bin]]
name = "foo_bar"
```

次のように書くべきです。

```toml
[[bin]]
name = "foo-bar"
```


## `non_kebab_case_features`

- グループ: `restriction`
- レベル: `allow`


### 何をするか {#what-it-does-4}

ケバブケースでないフィーチャー名を検出します。

### なぜ制限するのか {#why-restrict-this}

ワークスペース内に複数の命名スタイルがあると、混乱を招く可能性があります。

### 欠点 {#drawbacks-3}

ユーザーは、依存関係と密接に結びついたフィーチャーの名前が、その依存関係の名前と一致することを期待するでしょう。

### 例 {#example-4}

```toml
[features]
foo_bar = []
```

次のように書くべきです。

```toml
[features]
foo-bar = []
```


## `non_kebab_case_packages`

- グループ: `restriction`
- レベル: `allow`


### 何をするか {#what-it-does-5}

ケバブケースでないパッケージ名を検出します。

### なぜ制限するのか {#why-restrict-this-1}

ワークスペース内に複数の命名スタイルがあると、混乱を招く可能性があります。

### 欠点 {#drawbacks-4}

ユーザーは、パッケージ名をRustの名前空間に頭の中で変換しなければなりません。

### 例 {#example-5}

```toml
[package]
name = "foo_bar"
```

次のように書くべきです。

```toml
[package]
name = "foo-bar"
```


## `non_snake_case_features`

- グループ: `restriction`
- レベル: `allow`


### 何をするか {#what-it-does-6}

スネークケースでないフィーチャー名を検出します。

### なぜ制限するのか {#why-restrict-this-2}

ワークスペース内に複数の命名スタイルがあると、混乱を招く可能性があります。

### 欠点 {#drawbacks-5}

ユーザーは、依存関係と密接に結びついたフィーチャーの名前が、その依存関係の名前と一致することを期待するでしょう。

### 例 {#example-6}

```toml
[features]
foo-bar = []
```

次のように書くべきです。

```toml
[features]
foo_bar = []
```


## `non_snake_case_packages`

- グループ: `restriction`
- レベル: `allow`


### 何をするか {#what-it-does-7}

スネークケースでないパッケージ名を検出します。

### なぜ制限するのか {#why-restrict-this-3}

ワークスペース内に複数の命名スタイルがあると、混乱を招く可能性があります。

### 欠点 {#drawbacks-6}

ユーザーは、パッケージ名をRustの名前空間に頭の中で変換しなければなりません。

### 例 {#example-7}

```toml
[package]
name = "foo_bar"
```

次のように書くべきです。

```toml
[package]
name = "foo-bar"
```


## `redundant_homepage`

- グループ: `style`
- レベル: `warn`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-8}

`package.homepage`の値が、すでに別のフィールドでカバーされているかどうかをチェックします。

[`package.homepage`のリファレンスドキュメント](manifest.md#the-homepage-field)も参照してください。

### なぜ悪いのか {#why-is-this-bad-4}

パッケージブラウザが各リンクを表示する際、冗長なリンクは視覚的なノイズになります。

### 欠点 {#drawbacks-7}

### 例 {#example-8}

```toml
[package]
name = "foo"
homepage = "https://github.com/rust-lang/cargo/"
repository = "https://github.com/rust-lang/cargo/"
```

次のように書くべきです。

```toml
[package]
name = "foo"
repository = "https://github.com/rust-lang/cargo/"
```


## `text_direction_codepoint_in_comment`

- グループ: `correctness`
- レベル: `deny`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-9}
マニフェストのコメント内にある、画面上のテキストの見た目を、メモリ上の表現と一致しない形で変更するUnicodeコードポイントを検出します。

### なぜ悪いのか {#why-is-this-bad-5}
Unicodeでは、右から左に書かれる文字体系をサポートするために、画面上のテキストの視覚的な流れを変更できます。
しかし、特別に細工されたコメントを使うと、コードを読むソフトウェアによっては、コンパイルされるコードがコメントの一部であるかのように見せかけることができます。
CVE-2021-42574のような潜在的な問題や混乱を避けるため、
デフォルトではこれらの使用を禁止しています。


## `text_direction_codepoint_in_literal`

- グループ: `correctness`
- レベル: `deny`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-10}
マニフェストのリテラル内にある、画面上のテキストの見た目を、メモリ上の表現と一致しない形で変更するUnicodeコードポイントを検出します。

### なぜ悪いのか {#why-is-this-bad-6}
Unicodeでは、右から左に書かれる文字体系をサポートするために、画面上のテキストの視覚的な流れを変更できます。
しかし、特別に細工されたリテラルを使うと、コードを読むソフトウェアによっては、コンパイルされるコードがリテラルの一部であるかのように見せかけることができます。
CVE-2021-42574のような潜在的な問題や混乱を避けるため、
デフォルトではこれらの使用を禁止しています。


## `unknown_lints`

- グループ: `suspicious`
- レベル: `warn`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-11}
`[lints.cargo]`テーブル内の未知のリントをチェックします。

### なぜ悪いのか {#why-is-this-bad-7}
- リント名のスペルが間違っている可能性があり、期待どおりに動作しない理由が分からず混乱を招きます
- 将来`cargo`が同じ名前のリントを作った場合、その未知のリントがエラーを引き起こす可能性があります

### 例 {#example-9}
```toml
[lints.cargo]
this-lint-does-not-exist = "warn"
```


## `unused_dependencies`

- グループ: `style`
- レベル: `warn`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-12}

どのCargoターゲットからも使われていない依存関係をチェックします。

### なぜ悪いのか {#why-is-this-bad-8}

コンパイル時間が長くなります。

### 欠点 {#drawbacks-8}

依存関係テーブルごとに複数のCargoターゲットが存在し、依存関係が未使用かどうかを知るにはそれらすべてをビルドする必要があるため、このリントは特定の状況でのみ出されます。
現在は、他のほとんどのリントのようにすべての`path`依存関係をチェックするのではなく、選択されたパッケージのみをチェックします。
どの依存関係テーブルがチェックされるかは、どのパッケージが選択されているかとは無関係に、Cargoターゲットの選択フラグによって決まります。
`[dev-dependencies]`を使うすべてのCargoターゲットを選択する方法はないため、
`[dev-dependencies]`はチェックされません。

例:
- `cargo check`は`[build-dependencies]`と`[dependencies]`をリントします
- `cargo check --all-targets`でも、リントされるのは`[build-dependencies]`と`[dependencies]`のみで、`[dev-dependencies]`はリントされません
- `cargo check --bin foo`は、`foo`が唯一のバイナリであっても`[dependencies]`をリントしませんが、`[build-dependencies]`はチェックされます
- `cargo check -p foo`は、`bar`が`[lib]`しか持たない場合でも、`path`依存関係である`bar`の依存関係テーブルを一切リントしません

フィーチャーを有効化するために推移的依存関係に依存している場合、誤検知が発生することがあります。

`Cargo.toml`で推移的依存関係のバージョンを固定していることによる誤検知の場合は、
その依存関係を`target."cfg(false)".dependencies`テーブルに移動してください。

### 例 {#example-10}

```toml
[package]
name = "foo"

[dependencies]
unused = "1"
```

次のように書くべきです。

```toml
[package]
name = "foo"
```


## `unused_workspace_dependencies`

- グループ: `suspicious`
- レベル: `warn`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-13}
`[workspace.dependencies]`内の、継承されていないエントリーをチェックします。

### なぜ悪いのか {#why-is-this-bad-9}
それらの依存関係が使われているという誤った印象を与える可能性があります。

### 例 {#example-11}
```toml
[workspace.dependencies]
regex = "1"

[dependencies]
```


## `unused_workspace_package_fields`

- グループ: `suspicious`
- レベル: `warn`
- 最小の[`package.rust-version`]: `1.79.0`


### 何をするか {#what-it-does-14}
`[workspace.package]`内の、継承されていないフィールドをチェックします。

### なぜ悪いのか {#why-is-this-bad-10}
それらのフィールドが使われているという誤った印象を与える可能性があります。

### 例 {#example-12}
```toml
[workspace.package]
edition = "2024"

[package]
name = "foo"
```



[`package.rust-version`]: rust-version.md
