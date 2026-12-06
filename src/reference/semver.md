# SemVer互換性 {#semver-compatibility}

この章では、パッケージの新しいリリースにおいて、慣例的に何が互換性のある、または破壊的なSemVerの変更とみなされるかについて詳しく説明します。
SemVerとは何か、またCargoがライブラリの互換性を確保するためにそれをどのように使っているかについては、
[SemVer互換性][SemVer compatibility]のセクションを参照してください。

これらは*ガイドライン*にすぎず、すべてのプロジェクトが従う厳格なルールであるとは限りません。
[変更のカテゴリー][Change categories]のセクションでは、このガイドが変更のレベルと重大度をどのように分類しているかを詳しく説明しています。
このガイドの大部分は、以前は動作していたものを`cargo`と`rustc`がビルドできなくなるような変更に焦点を当てています。
ほとんどすべての変更には実行時の挙動に悪影響を与えるリスクが伴いますが、
そのような場合に、それがSemVer非互換の変更であるかどうかは、通常プロジェクトのメンテナーの判断に委ねられます。

[Change categories]: #change-categories
[SemVer compatibility]: resolver.md#semver-compatibility

## 変更のカテゴリー {#change-categories}

以下に挙げるすべての方針は、変更のレベルによって分類されています。

* **メジャー変更**: SemVerのメジャーバージョンを上げる必要がある変更。
* **マイナー変更**: SemVerのマイナーバージョンを上げるだけでよい変更。
* **破壊的である可能性がある変更**: プロジェクトによってメジャーとみなすこともマイナーとみなすこともある変更。

「破壊的である可能性がある」カテゴリーは、更新時に壊れる*可能性*はあるものの、必ずしも壊れるとは限らない変更を対象としています。
これらの変更の影響は、慎重に検討すべきです。
具体的な性質は、変更の内容とプロジェクトのメンテナーの方針によって異なります。

プロジェクトによっては、マイナー変更でパッチ番号だけを上げることを選ぶ場合もあります。
SemVerの仕様に従い、パッチリリースではバグ修正のみを適用することが推奨されます。
ただし、バグ修正のために「マイナー変更」とマークされたAPIの変更が必要になる場合もあり、それは互換性に影響すべきではありません。
マイナー変更とパッチ変更の違いは変更の性質に依存する慣習であるため、
このガイドでは、個々の「マイナー変更」をどのように扱うべきかについての立場は取りません。

ビルドを壊すリスクがあるにもかかわらず、「マイナー」とマークされている変更もあります。
これは、その可能性が極めて低く、壊れる可能性のあるコードが慣用的なRustでは書かれそうにないか、
特に使用が推奨されていない状況のためです。

このガイドでは、「メジャー」と「マイナー」という用語を、「1.0.0」以降のリリースに関するものとして使っています。
「0.y.z」で始まる初期開発のリリースでは、「y」の変更をメジャーリリース、「z」の変更をマイナーリリースとして扱えます。
「0.0.z」のリリースは常にメジャー変更です。
これは、Cargoが、ゼロでない最も左の要素の変更だけを非互換とみなすという慣習を採用しているためです。

* API互換性
    * アイテム
        * [メジャー: 公開アイテムの名前の変更/移動/削除](#item-remove)
        * [マイナー: 新しい公開アイテムの追加](#item-new)
    * 型
        * [メジャー: 明確に定義された型のアラインメント、レイアウト、サイズの変更](#type-layout)
    * 構造体
        * [メジャー: 現在のフィールドがすべて公開されているときに、非公開の構造体フィールドを追加する](#struct-add-private-field-when-public)
        * [メジャー: 非公開フィールドが存在しないときに、公開フィールドを追加する](#struct-add-public-field-when-no-private)
        * [マイナー: すでに少なくとも1つ存在するときに、非公開フィールドを追加または削除する](#struct-private-fields-with-private)
        * [マイナー: すべてのフィールドが非公開（少なくとも1つのフィールドを持つ）のタプル構造体から通常の構造体への変更、またはその逆](#struct-tuple-normal-with-private)
    * 列挙型
        * [メジャー: （`non_exhaustive`なしで）新しい列挙型のバリアントを追加する](#enum-variant-new)
        * [メジャー: 列挙型のバリアントに新しいフィールドを追加する](#enum-fields-new)
    * トレイト
        * [メジャー: デフォルトを持たないトレイトアイテムの追加](#trait-new-item-no-default)
        * [メジャー: トレイトアイテムのシグネチャーの変更](#trait-item-signature)
        * [破壊的である可能性がある: デフォルトを持つトレイトアイテムの追加](#trait-new-default-item)
        * [メジャー: トレイトをオブジェクト安全でなくするトレイトアイテムの追加](#trait-object-safety)
        * [メジャー: デフォルトのない型パラメーターの追加](#trait-new-parameter-no-default)
        * [マイナー: デフォルトを持つトレイトの型パラメーターの追加](#trait-new-parameter-default)
    * 実装
        * [破壊的である可能性がある変更: 固有アイテムの追加](#impl-item-new)
    * ジェネリクス
        * [メジャー: ジェネリックな境界を厳しくする](#generic-bounds-tighten)
        * [マイナー: ジェネリックな境界を緩める](#generic-bounds-loosen)
        * [マイナー: デフォルトを持つ型パラメーターの追加](#generic-new-default)
        * [マイナー: 型をジェネリクスを使うように一般化する（同一の型の場合）](#generic-generalize-identical)
        * [メジャー: 型をジェネリクスを使うように一般化する（異なる型になる可能性がある場合）](#generic-generalize-different)
        * [マイナー: ジェネリックな型を、よりジェネリックな型に変更する](#generic-more-generic)
        * [メジャー: RPITでより多くのジェネリックパラメーターをキャプチャーする](#generic-rpit-capture)
    * 関数
        * [メジャー: 関数のパラメーターの追加/削除](#fn-change-arity)
        * [破壊的である可能性がある: 関数に新しい型パラメーターを導入する](#fn-generic-new)
        * [マイナー: 関数をジェネリクスを使うように一般化する（元の型をサポートする場合）](#fn-generalize-compatible)
        * [メジャー: 関数を型の不一致を伴うジェネリクスを使うように一般化する](#fn-generalize-mismatch)
        * [マイナー: `unsafe`関数を安全にする](#fn-unsafe-safe)
    * 属性
        * [メジャー: `no_std`のサポートから`std`を必要とするように切り替える](#attr-no-std-to-std)
        * [メジャー: 非公開フィールドを持たない既存の列挙型、バリアント、構造体に`non_exhaustive`を追加する](#attr-adding-non-exhaustive)
* ツールと環境の互換性
    * [破壊的である可能性がある: 必要なRustの最小バージョンの変更](#env-new-rust)
    * [破壊的である可能性がある: プラットフォームと環境の要件の変更](#env-change-requirements)
    * [マイナー: 新しいリントの導入](#new-lints)
    * Cargo
        * [マイナー: 新しいCargoのフィーチャーの追加](#cargo-feature-add)
        * [メジャー: Cargoのフィーチャーの削除](#cargo-feature-remove)
        * [メジャー: 機能や公開アイテムが変わる場合に、フィーチャーのリストからフィーチャーを削除する](#cargo-feature-remove-another)
        * [破壊的である可能性がある: オプショナルな依存関係の削除](#cargo-remove-opt-dep)
        * [マイナー: 依存関係のフィーチャーの変更](#cargo-change-dep-feature)
        * [マイナー: 依存関係の追加](#cargo-dep-add)
* [アプリケーションの互換性](#application-compatibility)

## API互換性 {#api-compatibility}

以下のすべての例は、元のコード、変更後のコード、そして別のプロジェクトに現れる可能性のあるコードの使用例の3つの部分で構成されています。
マイナー変更では、使用例は変更前と変更後のどちらのバージョンでも正常にビルドできるべきです。

### メジャー: 公開アイテムの名前の変更/移動/削除 {#item-remove}

公開されている[アイテム][items]がなくなると、そのアイテムを使っている箇所はすべてコンパイルに失敗します。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub fn foo() {}

///////////////////////////////////////////////////////////
// 変更後
// ... アイテムが削除されている

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    updated_crate::foo(); // Error: cannot find function `foo`
}
```

これには、[条件付きコンパイル][conditional compilation]に基づいて利用可能なアイテムや挙動を変更できる、
あらゆる種類の[`cfg`属性][`cfg` attribute]の追加も含まれます。

緩和策:
* 削除するアイテムを[非推奨][deprecated]としてマークし、後日SemVerを破壊するリリースで削除する。
* 名前を変更したアイテムを[非推奨][deprecated]としてマークし、[`pub use`]アイテムを使って古い名前で再エクスポートする。

### マイナー: 新しい公開アイテムの追加 {#item-new}

新しい公開[アイテム][items]の追加は、マイナー変更です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
// ... アイテムが存在しない

///////////////////////////////////////////////////////////
// 変更後
pub fn foo() {}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
// `foo`は以前は存在しなかったので使われていない。
```

まれなケースとして、グロブインポートのためにこれが**破壊的変更**になる可能性があることに注意してください。
例えば、新しいトレイトを追加し、あるプロジェクトがそのトレイトをスコープに取り込むグロブインポートを使っていて、
新しいトレイトが、それが実装されている型と衝突する関連アイテムを導入した場合、
曖昧さのためにコンパイル時エラーが発生する可能性があります。
例:

```rust,ignore
// 破壊的変更の例

///////////////////////////////////////////////////////////
// 変更前
// ... トレイトが存在しない

///////////////////////////////////////////////////////////
// 変更後
pub trait NewTrait {
    fn foo(&self) {}
}

impl NewTrait for i32 {}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::*;

pub trait LocalTrait {
    fn foo(&self) {}
}

impl LocalTrait for i32 {}

fn main() {
    123i32.foo(); // Error:  multiple applicable items in scope
}
```

慣例的に、グロブインポートは前方互換性に関する既知の危険とされているため、これはメジャー変更とはみなされません。
外部クレートのアイテムのグロブインポートは避けるべきです。

### メジャー: 明確に定義された型のアラインメント、レイアウト、サイズの変更 {#type-layout}

以前は明確に定義されていた型のアラインメント、レイアウト、サイズを変更することは、破壊的変更です。

一般に、[デフォルトの表現][the default representation]を使う型は、明確に定義されたアラインメント、レイアウト、サイズを持ちません。
コンパイラーはアラインメント、レイアウト、サイズを自由に変更できるため、コードはそれらについていかなる仮定もすべきではありません。

> [!NOTE]
> 型が明確に定義されていなくても、外部のクレートがその型のアラインメント、レイアウト、サイズについて仮定を置いている場合、それが壊れる可能性はあります。
> そのような仮定は置くべきではないため、これはSemVerを破壊する変更とはみなされません。

破壊的変更ではない変更の例をいくつか示します（このガイドの他のルールに違反していないことを前提とします）。

* デフォルトの表現の構造体、共用体、列挙型のフィールドについて、このガイドの他のルールに従う形で
  （例えば、`non_exhaustive`を使ってそれらの変更を可能にする場合や、すでに非公開のフィールドを変更する場合など）、
  フィールドを追加、削除、並べ替え、変更すること。
  [struct-add-private-field-when-public](#struct-add-private-field-when-public)、[struct-add-public-field-when-no-private](#struct-add-public-field-when-no-private)、[struct-private-fields-with-private](#struct-private-fields-with-private)、[enum-fields-new](#enum-fields-new)を参照してください。
* 列挙型が`non_exhaustive`を使っている場合に、デフォルトの表現の列挙型にバリアントを追加すること。
  これにより列挙型のアラインメントやサイズが変わる可能性がありますが、それらは明確に定義されていません。
  [enum-variant-new](#enum-variant-new)を参照してください。
* このガイドの他のルールに従って（例えば、`non_exhaustive`を使う場合や、他の非公開フィールドがすでに存在するときに非公開フィールドを追加する場合など）、
  `repr(C)`の構造体、共用体、列挙型の非公開フィールドを追加、削除、並べ替え、変更すること。
  [repr-c-private-change](#repr-c-private-change)を参照してください。
* 列挙型が`non_exhaustive`を使っている場合に、`repr(C)`の列挙型にバリアントを追加すること。
  [repr-c-enum-variant-new](#repr-c-enum-variant-new)を参照してください。
* デフォルトの表現の構造体、共用体、列挙型に`repr(C)`を追加すること。
  [repr-c-add](#repr-c-add)を参照してください。
* 列挙型に`repr(<int>)`の[プリミティブ表現][primitive representation]を追加すること。
  [repr-int-enum-add](#repr-int-enum-add)を参照してください。
* デフォルトの表現の構造体や列挙型に`repr(transparent)`を追加すること。
  [repr-transparent-add](#repr-transparent-add)を参照してください。

[`repr`属性][`repr` attribute]を使う型は、何らかの方法で定義されたアラインメントとレイアウトを持つと言え、
コードはそれについてある程度の仮定を置くことがあり、その型を変更した結果としてそれが壊れる可能性があります。

場合によっては、`repr`属性を持つ型が、明確に定義されたアラインメント、レイアウト、サイズを持たないことがあります。
そのような場合は、型を変更しても安全なことがありますが、注意が必要です。
例えば、アラインメント、レイアウト、サイズの保証を別途文書化していない非公開フィールドを持つ型は、
公開APIがその型のアラインメント、レイアウト、サイズを完全には定義していないため、外部のクレートが頼りにすることはできません。

*非公開*フィールドを持つ型が明確に定義されている一般的な例は、
ジェネリックな型を持つ単一の非公開フィールドを持ち、`repr(transparent)`を使い、
ドキュメントの説明でそれがジェネリックな型に対して透過的であることが述べられている型です。
例えば、[`UnsafeCell`]を参照してください。

破壊的変更の例をいくつか示します。

* 構造体や共用体に`repr(packed)`を追加すること。
  [repr-packed-add](#repr-packed-add)を参照してください。
* 構造体、共用体、列挙型に`repr(align)`を追加すること。
  [repr-align-add](#repr-align-add)を参照してください。
* 構造体や共用体から`repr(packed)`を削除すること。
  [repr-packed-remove](#repr-packed-remove)を参照してください。
* アラインメントやレイアウトが変わる場合に、`repr(packed(N))`の値Nを変更すること。
  [repr-packed-n-change](#repr-packed-n-change)を参照してください。
* アラインメントが変わる場合に、`repr(align(N))`の値Nを変更すること。
  [repr-align-n-change](#repr-align-n-change)を参照してください。
* 構造体、共用体、列挙型から`repr(align)`を削除すること。
  [repr-align-remove](#repr-align-remove)を参照してください。
* `repr(C)`型の公開フィールドの順序を変更すること。
  [repr-c-shuffle](#repr-c-shuffle)を参照してください。
* 構造体、共用体、列挙型から`repr(C)`を削除すること。
  [repr-c-remove](#repr-c-remove)を参照してください。
* 列挙型から`repr(<int>)`を削除すること。
  [repr-int-enum-remove](#repr-int-enum-remove)を参照してください。
* `repr(<int>)`列挙型のプリミティブ表現を変更すること。
  [repr-int-enum-change](#repr-int-enum-change)を参照してください。
* 構造体や列挙型から`repr(transparent)`を削除すること。
  [repr-transparent-remove](#repr-transparent-remove)を参照してください。

[the default representation]: ../../reference/type-layout.html#the-default-representation
[primitive representation]: ../../reference/type-layout.html#primitive-representations
[`repr` attribute]: ../../reference/type-layout.html#representations
[`std::mem::transmute`]: ../../std/mem/fn.transmute.html
[`UnsafeCell`]: ../../std/cell/struct.UnsafeCell.html#memory-layout

#### マイナー: `repr(C)`の非公開フィールドの追加、削除、変更 {#repr-c-private-change}

このガイドの他のガイドラインに従っていれば
（[struct-add-private-field-when-public](#struct-add-private-field-when-public)、[struct-add-public-field-when-no-private](#struct-add-public-field-when-no-private)、[struct-private-fields-with-private](#struct-private-fields-with-private)、[enum-fields-new](#enum-fields-new)を参照）、
`repr(C)`の構造体、共用体、列挙型の非公開フィールドを追加、削除、変更することは通常安全です。

例えば、非公開フィールドの追加は、他の非公開フィールドがすでにある場合か、`non_exhaustive`である場合にのみ行えます。
公開フィールドは、非公開フィールドがある場合か、`non_exhaustive`である場合で、かつその追加が他のフィールドのレイアウトを変えない場合に追加できます。

ただし、これにより型のサイズとアラインメントが変わる可能性があります。
サイズやアラインメントが変わる場合は注意が必要です。
コードは、文書化されたサイズやアラインメントがない限り、非公開フィールドを持つ型や`non_exhaustive`の型のサイズやアラインメントについて仮定を置くべきではありません。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
#[derive(Default)]
#[repr(C)]
pub struct Example {
    pub f1: i32,
    f2: i32, // 非公開フィールド
}

///////////////////////////////////////////////////////////
// 変更後
#[derive(Default)]
#[repr(C)]
pub struct Example {
    pub f1: i32,
    f2: i32,
    f3: i32, // 新しいフィールド
}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
fn main() {
    // 注: サイズやアラインメントは文書化されていないため、
    // ユーザーはそれらについて仮定を置くべきではない。
    let f = updated_crate::Example::default();
}
```

#### マイナー: `repr(C)`の列挙型バリアントの追加 {#repr-c-enum-variant-new}

列挙型が`non_exhaustive`を使っている場合、`repr(C)`の列挙型にバリアントを追加することは通常安全です。
詳しい議論については[enum-variant-new](#enum-variant-new)を参照してください。

これは型のサイズとアラインメントを変えるため、破壊的変更になる可能性があることに注意してください。
同様の懸念については[repr-c-private-change](#repr-c-private-change)を参照してください。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(C)]
#[non_exhaustive]
pub enum Example {
    Variant1 { f1: i16 },
    Variant2 { f1: i32 },
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(C)]
#[non_exhaustive]
pub enum Example {
    Variant1 { f1: i16 },
    Variant2 { f1: i32 },
    Variant3 { f1: i64 }, // 追加
}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
fn main() {
    // 注: サイズやアラインメントは規定されていないため、ユーザーは
    // それらについて仮定を置くべきではない。例えば、この変更でサイズは
    // 8バイトから16バイトに増えた。
    let f = updated_crate::Example::Variant2 { f1: 123 };
}
```

#### マイナー: デフォルトの表現に`repr(C)`を追加する {#repr-c-add}

[デフォルトの表現][the default representation]を持つ構造体、共用体、列挙型に`repr(C)`を追加することは安全です。
ユーザーはデフォルトの表現を持つ型のアラインメント、レイアウト、サイズについて仮定を置くべきではないため、これは安全です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Example {
    pub f1: i32,
    pub f2: i16,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(C)] // 追加
pub struct Example {
    pub f1: i32,
    pub f2: i16,
}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
fn main() {
    let f = updated_crate::Example { f1: 123, f2: 456 };
}
```

#### マイナー: 列挙型に`repr(<int>)`を追加する {#repr-int-enum-add}

[デフォルトの表現][the default representation]を持つ列挙型に`repr(<int>)`の[プリミティブ表現][primitive representation]を追加することは安全です。
ユーザーはデフォルトの表現を持つ列挙型のアラインメント、レイアウト、サイズについて仮定を置くべきではないため、これは安全です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub enum E {
    Variant1,
    Variant2(i32),
    Variant3 { f1: f64 },
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(i32)] // 追加
pub enum E {
    Variant1,
    Variant2(i32),
    Variant3 { f1: f64 },
}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
fn main() {
    let x = updated_crate::E::Variant3 { f1: 1.23 };
}
```

#### マイナー: デフォルトの表現の構造体や列挙型に`repr(transparent)`を追加する {#repr-transparent-add}

[デフォルトの表現][the default representation]を持つ構造体や列挙型に`repr(transparent)`を追加することは安全です。
ユーザーはデフォルトの表現を持つ構造体や列挙型のアラインメント、レイアウト、サイズについて仮定を置くべきではないため、これは安全です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
#[derive(Default)]
pub struct Example<T>(T);

///////////////////////////////////////////////////////////
// 変更後
#[derive(Default)]
#[repr(transparent)] // 追加
pub struct Example<T>(T);

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
fn main() {
    let x = updated_crate::Example::<i32>::default();
}
```

#### メジャー: 構造体や共用体に`repr(packed)`を追加する {#repr-packed-add}

構造体や共用体に`repr(packed)`を追加することは破壊的変更です。
型を`repr(packed)`にすると、フィールドへの参照を取ることが無効になったり、
クロージャーの分離キャプチャーが切り詰められたりするなど、コードを壊す可能性のある変更が生じます。

<!-- TODO: If all fields are private, should this be safe to do? -->

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Example {
    pub f1: u8,
    pub f2: u16,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(packed)] // 追加
pub struct Example {
    pub f1: u8,
    pub f2: u16,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    let f = updated_crate::Example { f1: 1, f2: 2 };
    let x = &f.f2; // Error: error[E0793]: reference to field of packed struct is unaligned
}
```

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Example(pub i32, pub i32);

///////////////////////////////////////////////////////////
// 変更後
#[repr(packed)]
pub struct Example(pub i32, pub i32);

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    let mut f = updated_crate::Example(123, 456);
    let c = || {
        // repr(packed)がない場合、クロージャーは`&f.0`を正確にキャプチャーする。
        // repr(packed)がある場合、クロージャーは未定義動作を避けるために`&f`をキャプチャーする。
        let a = f.0;
    };
    f.1 = 789; // Error: cannot assign to `f.1` because it is borrowed
    c();
}
```

#### メジャー: 構造体、共用体、列挙型に`repr(align)`を追加する {#repr-align-add}

構造体、共用体、列挙型に`repr(align)`を追加することは破壊的変更です。
型のアラインメントを、それを含む`repr(packed(N))`型の`N`より大きくすると、
そのフィールドへの参照がアラインされていない状態になり、それは許可されていません。

<!-- TODO: This seems like it should be extraordinarily rare. Should there be any exceptions carved out for this? -->

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Aligned {
    pub a: i32,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(align(8))] // 追加
pub struct Aligned {
    pub a: i32,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Aligned;

#[repr(packed(4))]
pub struct Packed {
    f1: Aligned,
}

fn main() {
    let p = Packed {
        f1: Aligned { a: 123 },
    };
    let f1 = &p.f1; // Error: reference to field of packed struct is unaligned
}
```

#### メジャー: 構造体や共用体から`repr(packed)`を削除する {#repr-packed-remove}

構造体や共用体から`repr(packed)`を削除することは破壊的変更です。
これにより、外部のクレートが頼りにしているアラインメントやレイアウトが変わる可能性があります。

いずれかのフィールドが公開されている場合、`repr(packed)`を削除すると、クロージャーの分離キャプチャーの動作が変わる可能性があります。
場合によっては、[エディションガイド][edition-closures]で概説されているものと同様に、これによってコードが壊れることがあります。

[edition-closures]: ../../edition-guide/rust-2021/disjoint-capture-in-closures.html

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(C, packed)]
pub struct Packed {
    pub a: u8,
    pub b: u16,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(C)] // packedを削除
pub struct Packed {
    pub a: u8,
    pub b: u16,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Packed;

fn main() {
    let p = Packed { a: 1, b: 2 };
    // 型のサイズについての何らかの仮定。
    // `packed`がない場合、サイズは4なのでこれは失敗する。
    const _: () = assert!(std::mem::size_of::<Packed>() == 3); // Error: assertion failed
}
```

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(C, packed)]
pub struct Packed {
    pub a: *mut i32,
    pub b: i32,
}
unsafe impl Send for Packed {}

///////////////////////////////////////////////////////////
// 変更後
#[repr(C)] // packedを削除
pub struct Packed {
    pub a: *mut i32,
    pub b: i32,
}
unsafe impl Send for Packed {}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Packed;

fn main() {
    let mut x = 123;

    let p = Packed {
        a: &mut x as *mut i32,
        b: 456,
    };

    // 構造体がpackedだったときは、クロージャーはSendである`p`をキャプチャーする。
    // `packed`を削除すると、Sendではない`p.a`をキャプチャーすることになる。
    std::thread::spawn(move || unsafe {
        *(p.a) += 1; // Error: cannot be sent between threads safely
    });
}
```

#### メジャー: アラインメントやレイアウトが変わる場合に`repr(packed(N))`の値Nを変更する {#repr-packed-n-change}

アラインメントやレイアウトが変わる場合に、`repr(packed(N))`のNの値を変更することは破壊的変更です。
これにより、外部のクレートが頼りにしているアラインメントやレイアウトが変わる可能性があります。

値`N`を公開フィールドのアラインメントより小さくすると、そのフィールドの参照を取ろうとするコードはすべて壊れます。

`N`の変更の中には、アラインメントやレイアウトを変えないものもあることに注意してください。
例えば、現在の値がすでに型の自然なアラインメントと等しい場合に、それを大きくする場合などです。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(packed(4))]
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(packed(2))] // 2に変更
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Packed;

fn main() {
    let p = Packed { a: 1, b: 2 };
    let x = &p.b; // Error: error[E0793]: reference to field of packed struct is unaligned
}
```

#### メジャー: アラインメントが変わる場合に`repr(align(N))`の値Nを変更する {#repr-align-n-change}

アラインメントが変わる場合に、`repr(align(N))`の値`N`を変更することは破壊的変更です。
これにより、外部のクレートが頼りにしているアラインメントが変わる可能性があります。

[型のレイアウト](#type-layout)で説明したように、型が明確に定義されていない場合
（いずれかの非公開フィールドを持ち、アラインメントやレイアウトが文書化されていない場合など）、
この変更は安全に行えるはずです。

`N`の変更の中には、アラインメントやレイアウトを変えないものもあることに注意してください。
例えば、現在の値がすでに型の自然なアラインメント以下である場合に、それを小さくする場合などです。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(align(8))]
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(align(4))] // 4に変更
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Packed;

fn main() {
    let p = Packed { a: 1, b: 2 };
    // 型のサイズについての何らかの仮定。
    // アラインメントが8から4に変わった。
    const _: () = assert!(std::mem::align_of::<Packed>() == 8); // Error: assertion failed
}
```

#### メジャー: 構造体、共用体、列挙型から`repr(align)`を削除する {#repr-align-remove}

レイアウトが明確に定義されていた場合、構造体、共用体、列挙型から`repr(align)`を削除することは破壊的変更です。
これにより、外部のクレートが頼りにしているアラインメントやレイアウトが変わる可能性があります。

[型のレイアウト](#type-layout)で説明したように、型が明確に定義されていない場合
（いずれかの非公開フィールドを持ち、アラインメントが文書化されていない場合など）、
この変更は安全に行えるはずです。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(C, align(8))]
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(C)] // alignを削除
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Packed;

fn main() {
    let p = Packed { a: 1, b: 2 };
    // 型のサイズについての何らかの仮定。
    // アラインメントが8から4に変わった。
    const _: () = assert!(std::mem::align_of::<Packed>() == 8); // Error: assertion failed
}
```

#### メジャー: `repr(C)`型の公開フィールドの順序を変更する {#repr-c-shuffle}

`repr(C)`型の公開フィールドの順序を変更することは破壊的変更です。
外部のクレートが、フィールドの特定の順序を頼りにしている可能性があります。

```rust,ignore,run-fail
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(C)]
pub struct SpecificLayout {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(C)]
pub struct SpecificLayout {
    pub b: u32, // 順序を変更
    pub a: u8,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::SpecificLayout;

unsafe extern "C" {
    // このC関数は、Cのヘッダーで定義された特定のレイアウトを前提としている。
    fn c_fn_get_b(x: &SpecificLayout) -> u32;
}

fn main() {
    let p = SpecificLayout { a: 1, b: 2 };
    unsafe { assert_eq!(c_fn_get_b(&p), 2) } // Error: value not equal to 2
}

# mod cdep {
#     // これは、通常はビルドスクリプトから取り込まれるものをシミュレートしている。
#     // この定義はCのヘッダーにあるものとする。
#     #[repr(C)]
#     pub struct SpecificLayout {
#         pub a: u8,
#         pub b: u32,
#     }
#
#     #[no_mangle]
#     pub fn c_fn_get_b(x: &SpecificLayout) -> u32 {
#         x.b
#     }
# }
```

#### メジャー: 構造体、共用体、列挙型から`repr(C)`を削除する {#repr-c-remove}

構造体、共用体、列挙型から`repr(C)`を削除することは破壊的変更です。
外部のクレートが、型の特定のレイアウトを頼りにしている可能性があります。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(C)]
pub struct SpecificLayout {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 変更後
// repr(C)を削除
pub struct SpecificLayout {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::SpecificLayout;

unsafe extern "C" {
    // このC関数は、Cのヘッダーで定義された特定のレイアウトを前提としている。
    fn c_fn_get_b(x: &SpecificLayout) -> u32; // Error: is not FFI-safe
}

fn main() {
    let p = SpecificLayout { a: 1, b: 2 };
    unsafe { assert_eq!(c_fn_get_b(&p), 2) }
}

# mod cdep {
#     // これは、通常はビルドスクリプトから取り込まれるものをシミュレートしている。
#     // この定義はCのヘッダーにあるものとする。
#     #[repr(C)]
#     pub struct SpecificLayout {
#         pub a: u8,
#         pub b: u32,
#     }
#
#     #[no_mangle]
#     pub fn c_fn_get_b(x: &SpecificLayout) -> u32 {
#         x.b
#     }
# }
```

#### メジャー: 列挙型から`repr(<int>)`を削除する {#repr-int-enum-remove}

列挙型から`repr(<int>)`を削除することは破壊的変更です。
外部のクレートが、判別値が特定のサイズであることを前提としている可能性があります。
例えば、列挙型の[`std::mem::transmute`]が失敗する場合があります。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(u16)]
pub enum Example {
    Variant1,
    Variant2,
    Variant3,
}

///////////////////////////////////////////////////////////
// 変更後
// repr(u16)を削除
pub enum Example {
    Variant1,
    Variant2,
    Variant3,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。

fn main() {
    let e = updated_crate::Example::Variant2;
    let i: u16 = unsafe { std::mem::transmute(e) }; // Error: cannot transmute between types of different sizes
}
```

#### メジャー: `repr(<int>)`列挙型のプリミティブ表現を変更する {#repr-int-enum-change}

`repr(<int>)`列挙型のプリミティブ表現を変更することは破壊的変更です。
外部のクレートが、判別値が特定のサイズであることを前提としている可能性があります。
例えば、列挙型の[`std::mem::transmute`]が失敗する場合があります。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(u16)]
pub enum Example {
    Variant1,
    Variant2,
    Variant3,
}

///////////////////////////////////////////////////////////
// 変更後
#[repr(u8)] // reprのサイズを変更
pub enum Example {
    Variant1,
    Variant2,
    Variant3,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。

fn main() {
    let e = updated_crate::Example::Variant2;
    let i: u16 = unsafe { std::mem::transmute(e) }; // Error: cannot transmute between types of different sizes
}
```

#### メジャー: 構造体や列挙型から`repr(transparent)`を削除する {#repr-transparent-remove}

構造体や列挙型から`repr(transparent)`を削除することは破壊的変更です。
外部のクレートが、その型が透過的なフィールドのアラインメント、レイアウト、サイズを持つことを頼りにしている可能性があります。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[repr(transparent)]
pub struct Transparent<T>(T);

///////////////////////////////////////////////////////////
// 変更後
// reprを削除
pub struct Transparent<T>(T);

///////////////////////////////////////////////////////////
// 壊れる使用例。
#![deny(improper_ctypes)]
use updated_crate::Transparent;

unsafe extern "C" {
    fn c_fn() -> Transparent<f64>; // Error: is not FFI-safe
}

fn main() {}
```

### メジャー: 現在のフィールドがすべて公開されているときに、非公開の構造体フィールドを追加する {#struct-add-private-field-when-public}

以前はすべてのフィールドが公開されていた構造体に非公開フィールドを追加すると、
[構造体リテラル][struct literal]でそれを構築しようとするコードはすべて壊れます。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo {
    pub f1: i32,
}

///////////////////////////////////////////////////////////
// 変更後
pub struct Foo {
    pub f1: i32,
    f2: i32,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    let x = updated_crate::Foo { f1: 123 }; // Error: cannot construct `Foo`
}
```

緩和策:
* すべてのフィールドが公開されている構造体に、新しいフィールドを追加しない。
* 構造体を最初に導入する際に[`#[non_exhaustive]`][non_exhaustive]としてマークし、
  ユーザーが構造体リテラル構文を使えないようにして、代わりにコンストラクターメソッドや[Default]実装を提供する。

### メジャー: 非公開フィールドが存在しないときに、公開フィールドを追加する {#struct-add-public-field-when-no-private}

すべてのフィールドが公開されている構造体に公開フィールドを追加すると、
[構造体リテラル][struct literal]でそれを構築しようとするコードはすべて壊れます。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo {
    pub f1: i32,
}

///////////////////////////////////////////////////////////
// 変更後
pub struct Foo {
    pub f1: i32,
    pub f2: i32,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    let x = updated_crate::Foo { f1: 123 }; // Error: missing field `f2`
}
```

緩和策:
* すべてのフィールドが公開されている構造体に、新しいフィールドを追加しない。
* 構造体を最初に導入する際に[`#[non_exhaustive]`][non_exhaustive]としてマークし、
  ユーザーが構造体リテラル構文を使えないようにして、代わりにコンストラクターメソッドや[Default]実装を提供する。

### マイナー: すでに少なくとも1つ存在するときに、非公開フィールドを追加または削除する {#struct-private-fields-with-private}

構造体がすでに少なくとも1つの非公開フィールドを持っている場合、
構造体に非公開フィールドを追加したり削除したりすることは安全です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
#[derive(Default)]
pub struct Foo {
    f1: i32,
}

///////////////////////////////////////////////////////////
// 変更後
#[derive(Default)]
pub struct Foo {
    f2: f64,
}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
fn main() {
    // 非公開フィールドにはアクセスできない。
    let x = updated_crate::Foo::default();
}
```

既存のコードは、[構造体リテラル][struct literal]を使ってそれを構築することも、その内容を網羅的にマッチすることもできないため、これは安全です。

タプル構造体の場合、タプルが公開フィールドを含み、非公開フィールドの追加や削除によっていずれかの公開フィールドのインデックスが変わる場合は、
これは**メジャー変更**であることに注意してください。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#[derive(Default)]
pub struct Foo(pub i32, i32);

///////////////////////////////////////////////////////////
// 変更後
#[derive(Default)]
pub struct Foo(f64, pub i32, i32);

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    let x = updated_crate::Foo::default();
    let y = x.0; // Error: is private
}
```

### マイナー: すべてのフィールドが非公開（少なくとも1つのフィールドを持つ）のタプル構造体から通常の構造体への変更、またはその逆 {#struct-tuple-normal-with-private}

すべてのフィールドが非公開であれば、タプル構造体を通常の構造体に（またはその逆に）変更することは安全です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
#[derive(Default)]
pub struct Foo(i32);

///////////////////////////////////////////////////////////
// 変更後
#[derive(Default)]
pub struct Foo {
    f1: i32,
}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
fn main() {
    // 非公開フィールドにはアクセスできない。
    let x = updated_crate::Foo::default();
}
```

既存のコードは、[構造体リテラル][struct literal]を使ってそれを構築することも、その内容をマッチすることもできないため、これは安全です。

### メジャー: （`non_exhaustive`なしで）新しい列挙型のバリアントを追加する {#enum-variant-new}

列挙型が[`#[non_exhaustive]`][non_exhaustive]属性を使っていない場合、新しい列挙型のバリアントを追加することは破壊的変更です。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub enum E {
    Variant1,
}

///////////////////////////////////////////////////////////
// 変更後
pub enum E {
    Variant1,
    Variant2,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    use updated_crate::E;
    let x = E::Variant1;
    match x { // Error: `E::Variant2` not covered
        E::Variant1 => {}
    }
}
```

緩和策:
* 列挙型を導入する際に、それを[`#[non_exhaustive]`][non_exhaustive]としてマークし、
  ユーザーに新しいバリアントを捕捉するための[ワイルドカードパターン][wildcard patterns]の使用を強制する。

### メジャー: 列挙型のバリアントに新しいフィールドを追加する {#enum-fields-new}

すべてのフィールドは公開されており、構築やマッチングがコンパイルに失敗するため、
列挙型のバリアントに新しいフィールドを追加することは破壊的変更です。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub enum E {
    Variant1 { f1: i32 },
}

///////////////////////////////////////////////////////////
// 変更後
pub enum E {
    Variant1 { f1: i32, f2: i32 },
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    use updated_crate::E;
    let x = E::Variant1 { f1: 1 }; // Error: missing f2
    match x {
        E::Variant1 { f1 } => {} // Error: missing f2
    }
}
```

緩和策:
* 列挙型を導入する際に、バリアントを[`non_exhaustive`][non_exhaustive]としてマークし、
  ワイルドカードなしでは構築もマッチもできないようにする。
  ```rust,ignore,skip
  pub enum E {
      #[non_exhaustive]
      Variant1{f1: i32}
  }
  ```
* 列挙型を導入する際に、値として明示的な構造体を使い、フィールドの可視性を制御できるようにする。
  ```rust,ignore,skip
  pub struct Foo {
     f1: i32,
     f2: i32,
  }
  pub enum E {
      Variant1(Foo)
  }
  ```

### メジャー: デフォルトを持たないトレイトアイテムの追加 {#trait-new-item-no-default}

トレイトにデフォルトを持たないアイテムを追加することは破壊的変更です。
これにより、そのトレイトの実装者はすべて壊れます。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub trait Trait {}

///////////////////////////////////////////////////////////
// 変更後
pub trait Trait {
    fn foo(&self);
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {}  // Error: not all trait items implemented
```

緩和策:
* 新しい関連トレイトアイテムには、常にデフォルトの実装や値を提供する。
* トレイトを導入する際に、[シールドトレイト][sealed trait]の手法を使って、クレート外のユーザーがそのトレイトを実装できないようにする。

### メジャー: トレイトアイテムのシグネチャーの変更 {#trait-item-signature}

トレイトアイテムのシグネチャーに何らかの変更を加えることは破壊的変更です。
これにより、そのトレイトの外部の実装者が壊れる可能性があります。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub trait Trait {
    fn f(&self, x: i32) {}
}

///////////////////////////////////////////////////////////
// 変更後
pub trait Trait {
    // シールドトレイトや通常の関数であれば、ジェネリクスによる一般化は
    // 使い方の可能性を厳密に広げるだけなので、これはマイナー変更になる。
    // しかしこの場合、トレイトの実装は同じシグネチャーを使わなければならない。
    fn f<V>(&self, x: V) {}
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {
    fn f(&self, x: i32) {}  // Error: trait declaration has 1 type parameter
}
```

緩和策:
* 既存のアイテムを変更する代わりに、新しい機能をカバーするデフォルト実装を持つ新しいアイテムを導入する。
* トレイトを導入する際に、[シールドトレイト][sealed trait]の手法を使って、クレート外のユーザーがそのトレイトを実装できないようにする。

### 破壊的である可能性がある: デフォルトを持つトレイトアイテムの追加 {#trait-new-default-item}

デフォルトを持つトレイトアイテムを追加することは、通常は安全です。
ただし、これによってコンパイルエラーが発生することがあります。
例えば、別のトレイトに同じ名前のメソッドが存在する場合、曖昧さが生じる可能性があります。

```rust,ignore
// 破壊的変更の例

///////////////////////////////////////////////////////////
// 変更前
pub trait Trait {}

///////////////////////////////////////////////////////////
// 変更後
pub trait Trait {
    fn foo(&self) {}
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Trait;
struct Foo;

trait LocalTrait {
    fn foo(&self) {}
}

impl Trait for Foo {}
impl LocalTrait for Foo {}

fn main() {
    let x = Foo;
    x.foo(); // Error: multiple applicable items in scope
}
```

[固有実装][inherent implementations]はトレイトアイテムより優先されるため、
固有実装との名前の衝突ではこの曖昧さは*生じない*ことに注意してください。

トレイトアイテムを追加する際に考慮すべき特殊なケースについては、[trait-object-safety](#trait-object-safety)を参照してください。

緩和策:
* 特に新しいアイテムの名前が既存のコードと衝突する可能性が低い場合、
  プロジェクトによってはこれを許容可能な破壊とみなすことがあります。
  このような衝突を避けるために、名前を慎重に選んでください。
  さらに、依存関係を更新する際に、正しい関数を選択するための[曖昧さ回避の構文][disambiguation syntax]を
  下流のユーザーに追加してもらうことを求めても許容できる場合があります。

### メジャー: トレイトをオブジェクト安全でなくするトレイトアイテムの追加 {#trait-object-safety}

トレイトを[オブジェクト安全][object safe]でないものに変えるトレイトアイテムを追加することは、破壊的変更です。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub trait Trait {}

///////////////////////////////////////////////////////////
// 変更後
pub trait Trait {
    // 関連定数があると、トレイトはオブジェクト安全でなくなる。
    const CONST: i32 = 123;
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {}

fn main() {
    let obj: Box<dyn Trait> = Box::new(Foo); // Error: the trait `updated_crate::Trait` is not dyn compatible
}
```

その逆（オブジェクト安全でないトレイトをオブジェクト安全なトレイトにすること）は安全です。

### メジャー: デフォルトのない型パラメーターの追加 {#trait-new-parameter-no-default}

トレイトにデフォルトのない型パラメーターを追加することは破壊的変更です。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub trait Trait {}

///////////////////////////////////////////////////////////
// 変更後
pub trait Trait<T> {}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {}  // Error: missing generics
```

緩和策:
* [デフォルトを持つトレイトの型パラメーターの追加](#trait-new-parameter-default)を参照してください。

### マイナー: デフォルトを持つトレイトの型パラメーターの追加 {#trait-new-parameter-default}

デフォルトを持つ限り、トレイトに型パラメーターを追加することは安全です。
外部の実装者は、パラメーターを指定することなくデフォルトを使います。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub trait Trait {}

///////////////////////////////////////////////////////////
// 変更後
pub trait Trait<T = i32> {}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {}
```

### 破壊的である可能性がある変更: 固有アイテムの追加 {#impl-item-new}

固有アイテムはトレイトアイテムより優先されるため、通常、実装に固有アイテムを追加することは安全です。
ただし、名前が、シグネチャーの異なる実装済みのトレイトアイテムと同じである場合など、
衝突が問題を引き起こすことがあります。

```rust,ignore
// 破壊的変更の例

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo;

///////////////////////////////////////////////////////////
// 変更後
pub struct Foo;

impl Foo {
    pub fn foo(&self) {}
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Foo;

trait Trait {
    fn foo(&self, x: i32) {}
}

impl Trait for Foo {}

fn main() {
    let x = Foo;
    x.foo(1); // Error: this method takes 0 arguments but 1 argument was supplied
}
```

シグネチャーが一致する場合は、コンパイル時エラーにはなりませんが、
（別の関数が実行されるようになるため）実行時の挙動が気づかないうちに変わる可能性があることに注意してください。

緩和策:
* 特に新しいアイテムの名前が既存のコードと衝突する可能性が低い場合、
  プロジェクトによってはこれを許容可能な破壊とみなすことがあります。
  このような衝突を避けるために、名前を慎重に選んでください。
  さらに、依存関係を更新する際に、正しい関数を選択するための[曖昧さ回避の構文][disambiguation syntax]を
  下流のユーザーに追加してもらうことを求めても許容できる場合があります。

### メジャー: ジェネリックな境界を厳しくする {#generic-bounds-tighten}

型のジェネリックな境界を厳しくすることは、より緩い境界を期待しているユーザーを壊す可能性があるため、破壊的変更です。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo<A> {
    pub f1: A,
}

///////////////////////////////////////////////////////////
// 変更後
pub struct Foo<A: Eq> {
    pub f1: A,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Foo;

fn main() {
    let s = Foo { f1: 1.23 }; // Error: the trait bound `{float}: Eq` is not satisfied
}
```

### マイナー: ジェネリックな境界を緩める {#generic-bounds-loosen}

型のジェネリックな境界を緩めることは、許可される範囲を広げるだけなので安全です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo<A: Clone> {
    pub f1: A,
}

///////////////////////////////////////////////////////////
// 変更後
pub struct Foo<A> {
    pub f1: A,
}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
use updated_crate::Foo;

fn main() {
    let s = Foo { f1: 123 };
}
```

### マイナー: デフォルトを持つ型パラメーターの追加 {#generic-new-default}

デフォルトを持つ限り、型に型パラメーターを追加することは安全です。
既存の参照はすべて、パラメーターを指定することなくデフォルトを使います。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
#[derive(Default)]
pub struct Foo {}

///////////////////////////////////////////////////////////
// 変更後
#[derive(Default)]
pub struct Foo<A = i32> {
    f1: A,
}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
use updated_crate::Foo;

fn main() {
    let s: Foo = Default::default();
}
```

### マイナー: 型をジェネリクスを使うように一般化する（同一の型の場合） {#generic-generalize-identical}

構造体や列挙型のフィールドは、その変更によってすべての既存のユースケースで同一の型になる限り、
具体的な型からジェネリックな型パラメーターに変更できます。
例えば、次の変更は許可されます。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo(pub u8);

///////////////////////////////////////////////////////////
// 変更後
pub struct Foo<T = u8>(pub T);

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
use updated_crate::Foo;

fn main() {
    let s: Foo = Foo(123);
}
```

これは、`Foo`の既存の使用はすべて`Foo<u8>`の省略形であり、同一のフィールドの型になるためです。

### メジャー: 型をジェネリクスを使うように一般化する（異なる型になる可能性がある場合） {#generic-generalize-different}

構造体や列挙型のフィールドを具体的な型からジェネリックな型パラメーターに変更すると、
型が変わる可能性がある場合には壊れることがあります。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo<T = u8>(pub T, pub u8);

///////////////////////////////////////////////////////////
// 変更後
pub struct Foo<T = u8>(pub T, pub T);

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::Foo;

fn main() {
    let s: Foo<f32> = Foo(3.14, 123); // Error: mismatched types
}
```

### マイナー: ジェネリックな型を、よりジェネリックな型に変更する {#generic-more-generic}

ジェネリックな型を、よりジェネリックな型に変更することは安全です。
例えば、次の例では元の型をデフォルトとするジェネリックパラメーターを追加しています。
既存のユーザーはすべて両方のフィールドに同じ型を使っており、
デフォルトを持つパラメーターを指定する必要はないため、これは安全です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo<T>(pub T, pub T);

///////////////////////////////////////////////////////////
// 変更後
pub struct Foo<T, U = T>(pub T, pub U);

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
use updated_crate::Foo;

fn main() {
    let s: Foo<f32> = Foo(1.0, 2.0);
}
```

### メジャー: RPITでより多くのジェネリックパラメーターをキャプチャーする {#generic-rpit-capture}

[RPIT]（戻り値の位置のimpl trait）で追加のジェネリックパラメーターをキャプチャーすることは破壊的変更です。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub fn f<'a, 'b>(x: &'a str, y: &'b str) -> impl Iterator<Item = char> + use<'a> {
    x.chars()
}

///////////////////////////////////////////////////////////
// 変更後
pub fn f<'a, 'b>(x: &'a str, y: &'b str) -> impl Iterator<Item = char> + use<'a, 'b> {
    x.chars().chain(y.chars())
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    let a = String::new();
    let b = String::new();
    let iter = updated_crate::f(&a, &b);
    drop(b); // Error: cannot move out of `b` because it is borrowed
}
```

RPITにジェネリックパラメーターを追加すると、結果の型の使い方に追加の制約が課されます。

`use<>`構文が指定されていない場合は、暗黙のキャプチャーがあることに注意してください。
Rust 2021以前のエディションでは、ライフタイムパラメーターは、RPITの型シグネチャー内の境界に構文的に現れる場合にのみキャプチャーされます。
Rust 2024以降では、すべてのライフタイムパラメーターが無条件にキャプチャーされます。
つまり、Rust 2024以降ではデフォルトが最大限に互換性のあるものになっており、
より少なくキャプチャーしたい場合には明示する必要があり、それはSemVer上の約束になります。

RPITのキャプチャーについての詳細は、[エディションガイド][rpit-capture-guide]と[リファレンス][rpit-reference]を参照してください。

RPITでキャプチャーするジェネリックパラメーターを減らすことは、マイナー変更です。

> [!NOTE]
> スコープ内にあるすべての型と定数のジェネリックパラメーターは、暗黙的にキャプチャーされる（`+ use<…>`が指定されていない）か、
> 明示的にキャプチャーされる（`+ use<…>`に列挙されていなければならない）かのいずれかであるため、
> 現在、それらの種類のジェネリクスについてキャプチャーするものを変更することは許可されていません。

[RPIT]: ../../reference/types/impl-trait.md#abstract-return-types
[rpit-capture-guide]: ../../edition-guide/rust-2024/rpit-lifetime-capture.html
[rpit-reference]: ../../reference/types/impl-trait.md#capturing

### メジャー: 関数のパラメーターの追加/削除 {#fn-change-arity}

関数の引数の数を変更することは破壊的変更です。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub fn foo() {}

///////////////////////////////////////////////////////////
// 変更後
pub fn foo(x: i32) {}

///////////////////////////////////////////////////////////
// 壊れる使用例。
fn main() {
    updated_crate::foo(); // Error: this function takes 1 argument
}
```

緩和策:
* 新しいシグネチャーを持つ新しい関数を導入し、必要に応じて古いものを[非推奨][deprecated]にする。
* 構造体を引数に取る関数を導入し、その構造体はビルダーパターンで構築するようにする。
  これにより、将来、構造体に新しいフィールドを追加できるようになります。

### 破壊的である可能性がある: 関数に新しい型パラメーターを導入する {#fn-generic-new}

通常、デフォルトのない型パラメーターを追加することは安全ですが、場合によっては破壊的変更になることがあります。

```rust,ignore
// 破壊的変更の例

///////////////////////////////////////////////////////////
// 変更前
pub fn foo<T>() {}

///////////////////////////////////////////////////////////
// 変更後
pub fn foo<T, U>() {}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::foo;

fn main() {
    foo::<u8>(); // Error: function takes 2 generic arguments but 1 generic argument was supplied
}
```

ただし、このような明示的な呼び出しは十分にまれであり（また、通常は別の方法で書くことができるため）、
この破壊は通常許容されます。
問題の関数が明示的な型引数付きで呼び出されている可能性がどの程度あるかを考慮すべきです。

### マイナー: 関数をジェネリクスを使うように一般化する（元の型をサポートする場合） {#fn-generalize-compatible}

関数のパラメーターや戻り値の型は、元の型でインスタンス化できる限り、
新しい型パラメーターを導入することも含めて、ジェネリクスを使うように*一般化*できます。
例えば、次の変更は許可されます。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub fn foo(x: u8) -> u8 {
    x
}
pub fn bar<T: Iterator<Item = u8>>(t: T) {}

///////////////////////////////////////////////////////////
// 変更後
use std::ops::Add;
pub fn foo<T: Add>(x: T) -> T {
    x
}
pub fn bar<T: IntoIterator<Item = u8>>(t: T) {}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
use updated_crate::{bar, foo};

fn main() {
    foo(1);
    bar(vec![1, 2, 3].into_iter());
}
```

これは、既存の使用はすべて新しいシグネチャーのインスタンス化であるためです。

やや意外かもしれませんが、すべてのトレイトはそれ自身を実装しているため、一般化はトレイトオブジェクトにも適用されます。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub trait Trait {}
pub fn foo(t: &dyn Trait) {}

///////////////////////////////////////////////////////////
// 変更後
pub trait Trait {}
pub fn foo<T: Trait + ?Sized>(t: &T) {}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。
use updated_crate::{foo, Trait};

struct Foo;
impl Trait for Foo {}

fn main() {
    let obj = Foo;
    foo(&obj);
}
```

（`?Sized`の使用は不可欠です。そうしないと、元のシグネチャーを復元できません。）

このような方法でジェネリクスを導入すると、型推論の失敗を引き起こす可能性があります。
これは通常まれであり、追加の型注釈で修正できるため、プロジェクトによっては許容可能な破壊である場合があります。

```rust,ignore
// 破壊的変更の例

///////////////////////////////////////////////////////////
// 変更前
pub fn foo() -> i32 {
    0
}

///////////////////////////////////////////////////////////
// 変更後
pub fn foo<T: Default>() -> T {
    Default::default()
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::foo;

fn main() {
    let x = foo(); // Error: type annotations needed
}
```

### メジャー: 関数を型の不一致を伴うジェネリクスを使うように一般化する {#fn-generalize-mismatch}

ジェネリックな型が以前許可されていた型を制約したり変更したりする場合、
関数のパラメーターや戻り値の型を変更することは破壊的変更です。
例えば、次の例では、既存のコードが満たさない可能性のあるジェネリックな制約を追加しています。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub fn foo(x: Vec<u8>) {}

///////////////////////////////////////////////////////////
// 変更後
pub fn foo<T: Copy + IntoIterator<Item = u8>>(x: T) {}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::foo;

fn main() {
    foo(vec![1, 2, 3]); // Error: `Copy` is not implemented for `Vec<u8>`
}
```

### マイナー: `unsafe`関数を安全にする {#fn-unsafe-safe}

以前は`unsafe`だった関数を、コードを壊すことなく安全にすることができます。

ただし、以下の例のように[`unused_unsafe`][unused_unsafe]リントが発生する可能性があり、
それによって`#![deny(warnings)]`を指定しているローカルのクレートがコンパイルできなくなることに注意してください。
[新しいリントの導入](#new-lints)によれば、更新によって新しい警告が導入されることは許可されています。

逆方向の変更（安全な関数を`unsafe`にすること）は破壊的変更です。

```rust,ignore
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub unsafe fn foo() {}

///////////////////////////////////////////////////////////
// 変更後
pub fn foo() {}

///////////////////////////////////////////////////////////
// リントを発生させるライブラリの使用例。
use updated_crate::foo;

unsafe fn bar(f: unsafe fn()) {
    f()
}

fn main() {
    unsafe { foo() }; // ここで`unused_unsafe`リントが発生する
    unsafe { bar(foo) };
}
```

構造体/列挙型の、以前は`unsafe`だった関連関数やメソッドを安全にすることもマイナー変更ですが、
トレイトの関連関数については同じことは当てはまりません
（[トレイトアイテムのシグネチャーの変更](#trait-item-signature)を参照）。

### メジャー: `no_std`のサポートから`std`を必要とするように切り替える {#attr-no-std-to-std}

ライブラリが特に[`no_std`]環境をサポートしている場合、`std`を必要とする新しいリリースを行うことは破壊的変更です。

```rust,ignore,skip
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
#![no_std]
pub fn foo() {}

///////////////////////////////////////////////////////////
// 変更後
pub fn foo() {
    std::time::SystemTime::now();
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
// no_stdターゲットには`std`クレートがないため、これはリンクに失敗する。
#![no_std]
use updated_crate::foo;

fn example() {
    foo();
}
```

緩和策:
* これを避けるための一般的なイディオムは、`std`のサポートを任意で有効にする`std` [Cargoのフィーチャー][Cargo feature]を用意し、
  そのフィーチャーが無効な場合はライブラリを`no_std`環境で使えるようにすることです。

### メジャー: 非公開フィールドを持たない既存の列挙型、バリアント、構造体に`non_exhaustive`を追加する {#attr-adding-non-exhaustive}

アイテムを[`#[non_exhaustive]`][non_exhaustive]にすると、それらが定義されているクレートの外での使い方が変わります。

- non-exhaustiveな構造体と列挙型のバリアントは、
  [関数型更新構文][functional update syntax]を含め、[構造体リテラル][struct literal]構文を使って構築できません。
- non-exhaustiveな構造体のパターンマッチには`..`が必要であり、
  列挙型のマッチは網羅性の判定に含まれません。
- `as`を使って列挙型のバリアントをその判別値にキャストすることは許可されません。

非公開フィールドを持つ構造体は、[`#[non_exhaustive]`][non_exhaustive]が使われているかどうかに関係なく、
[構造体リテラル][struct literal]構文を使って構築できません。
そのような構造体に[`#[non_exhaustive]`][non_exhaustive]を追加することは破壊的変更ではありません。

```rust,ignore
// メジャー変更

///////////////////////////////////////////////////////////
// 変更前
pub struct Foo {
    pub bar: usize,
}

pub enum Bar {
    X,
    Y(usize),
    Z { a: usize },
}

pub enum Quux {
    Var,
}

///////////////////////////////////////////////////////////
// 変更後
#[non_exhaustive]
pub struct Foo {
    pub bar: usize,
}

pub enum Bar {
    #[non_exhaustive]
    X,

    #[non_exhaustive]
    Y(usize),

    #[non_exhaustive]
    Z { a: usize },
}

#[non_exhaustive]
pub enum Quux {
    Var,
}

///////////////////////////////////////////////////////////
// 壊れる使用例。
use updated_crate::{Bar, Foo, Quux};

fn main() {
    let foo = Foo { bar: 0 }; // Error: cannot create non-exhaustive struct using struct expression

    let bar_x = Bar::X; // Error: unit variant `X` is private
    let bar_y = Bar::Y(0); // Error: tuple variant `Y` is private
    let bar_z = Bar::Z { a: 0 }; // Error: cannot create non-exhaustive variant using struct expression

    let q = Quux::Var;
    match q {
        Quux::Var => 0,
        // Error: non-exhaustive patterns: `_` not covered
    };
}
```

緩和策:
* 構造体、列挙型、列挙型のバリアントは、後から[`#[non_exhaustive]`][non_exhaustive]を追加するのではなく、
  最初に導入する際に[`#[non_exhaustive]`][non_exhaustive]としてマークする。

## ツールと環境の互換性 {#tooling-and-environment-compatibility}

### 破壊的である可能性がある: 必要なRustの最小バージョンの変更 {#env-new-rust}

Rustの新しいリリースの新機能を使い始めると、古いバージョンのRustを使っているプロジェクトが壊れる可能性があります。
これには、Cargoの新しいリリースの新機能を使うことや、
以前はstableで動作していたクレートでnightly専用の機能の使用を必要とすることも含まれます。

[さまざまな理由][msrv-is-minor]から、これはメジャー変更ではなくマイナー変更として扱うことが一般に推奨されます。
新しいバージョンのRustに更新することは、通常は比較的簡単です。
また、Rustには6週間という速いリリースサイクルがあり、プロジェクトによっては、
ある範囲のリリース（現在のstableリリースとその前のN個のリリースなど）の中で互換性を提供しています。
ただし、大規模なプロジェクトの中には、Rustツールチェーンをすぐに更新できないものもあることに留意してください。

緩和策:
* [`package.rust-version`]を設定してパッケージの最小のサポート対象Rustバージョンを文書化し、
  Cargoの依存関係の解決が必要に応じて[パッケージの古いバージョンを選択][select older versions of your package]しようとできるようにする。
  その際は、[サポートの想定][support expectations]を必ず考慮してください。
* [Cargoのフィーチャー][Cargo features]を使って、新しい機能をオプトインにする。
* 古いリリースに対して、広い範囲のサポートを提供する。
* 可能であれば、新しい標準ライブラリのアイテムのソースをコピーし、
  古いバージョンを使い続けながら新しい機能を活用できるようにする。
* 重要なバグ修正のバックポートを受けられる、古いマイナーリリースの別ブランチを提供する。
* 新しい機能のためのオプトインの仕組みを提供する[`[cfg(version(..))]`][cfg-version]と
  [`#[cfg(accessible(..))]`][cfg-accessible]の機能に注目しておく。
  これらは現在不安定であり、nightlyチャンネルでのみ利用できます。

[select older versions of your package]: resolver.md#rust-version
[support expectations]: rust-version.md#support-expectations

### 破壊的である可能性がある: プラットフォームと環境の要件の変更 {#env-change-requirements}

ライブラリは、ホストプラットフォーム、オペレーティングシステムのバージョン、利用可能なサービス、ファイルシステムのサポートなど、
実行環境について非常に幅広い仮定を置いています。
例えば、より新しいバージョンのオペレーティングシステムを必要とするなど、
以前サポートしていたものを制限する新しいリリースを行うと、破壊的変更になる可能性があります。
自動的にテストされていない環境で変更が壊れるかどうかを常に知ることができるとは限らないため、
これらの変更は追跡が難しい場合があります。

特に、ほとんどのユーザーにとって破壊が起こりにくい場合や、プロジェクトにすべての環境をサポートするリソースがない場合、
プロジェクトによってはこれを許容可能な破壊とみなすことがあります。
もう1つの注目すべき状況は、ベンダーが一部のハードウェアやOSのサポートを終了した場合に、
プロジェクトもサポートを終了するのが妥当だとみなす場合です。

緩和策:
* 特にサポートしているプラットフォームと環境を文書化する。
* CIで幅広い環境でコードをテストする。

### マイナー: 新しいリントの導入 {#new-lints}

ライブラリに対する変更の中には、そのライブラリのユーザーで新しいリントを発生させるものがあります。
これは一般に、互換性のある変更とみなすべきです。

```rust,ignore,dont-deny
// マイナー変更

///////////////////////////////////////////////////////////
// 変更前
pub fn foo() {}

///////////////////////////////////////////////////////////
// 変更後
#[deprecated]
pub fn foo() {}

///////////////////////////////////////////////////////////
// 安全に動作するライブラリの使用例。

fn main() {
    updated_crate::foo(); // Warning: use of deprecated function
}
```

プロジェクトが警告を明示的に拒否しており、更新されたクレートが直接の依存関係である場合、
技術的にはこれによってプロジェクトが失敗する可能性があることに注意してください。
警告の拒否は、新しいリントが時間とともに導入される可能性があることを理解したうえで、注意して行うべきです。
ただし、ライブラリの作者は新しい警告の導入に慎重であるべきであり、ユーザーへの潜在的な影響を考慮するとよいでしょう。

以下のリントは、依存関係を更新した際に導入される可能性のあるリントの例です。

* [`deprecated`][deprecated-lint] --- 使っているアイテムに依存関係が[`#[deprecated]`属性][deprecated]を追加した場合に導入されます。
* [`unused_must_use`] --- 結果を消費していないアイテムに依存関係が[`#[must_use]`属性][must-use-attr]を追加した場合に導入されます。
* [`unused_unsafe`] --- 依存関係が関数から`unsafe`修飾子を*削除*し、それがunsafeブロック内で呼び出されている唯一のunsafe関数である場合に導入されます。

さらに、`rustc`を新しいバージョンに更新すると、新しいリントが導入される場合があります。

Cargoは依存関係内のすべてのリントを抑制するために[`--cap-lints`](../../rustc/lints/levels.html#capping-lints)を使うため、
新しいリントを導入する推移的依存関係は、通常は失敗を引き起こすべきではありません。

緩和策:
* 警告を拒否してビルドする場合は、依存関係を更新するたびに新しい警告の解決に対処する必要があるかもしれないことを理解しておく。
  RUSTFLAGSを使って`-Dwarnings`を渡している場合は、`-Adeprecated`のように、
  問題を引き起こす可能性が高いリントを許可する`-A`フラグも追加する。
* [フィーチャー][Cargo features]の背後で非推奨化を導入する。
  例えば、`#[cfg_attr(feature = "deprecated", deprecated="use bar instead")]`のようにします。
  そうすれば、将来のSemVerを破壊する変更でアイテムを削除する予定がある場合に、
  非推奨のアイテムの使用を取り除くために、更新*前*に`deprecated`フィーチャーを有効にすべきだとユーザーに伝えることができます。
  これにより、ユーザーは非推奨化にすぐに対応する必要なく、いつ対応するかを選べます。
  欠点は、メジャーアップデートに備えてこれらの手動の手順を踏む必要があることをユーザーに伝えるのが難しい場合があることです。

[`unused_must_use`]: ../../rustc/lints/listing/warn-by-default.html#unused-must-use
[deprecated-lint]: ../../rustc/lints/listing/warn-by-default.html#deprecated
[must-use-attr]: ../../reference/attributes/diagnostics.html#the-must_use-attribute
[`unused_unsafe`]: ../../rustc/lints/listing/warn-by-default.html#unused-unsafe

### Cargo

#### マイナー: 新しいCargoのフィーチャーの追加 {#cargo-feature-add}

新しい[Cargoのフィーチャー][Cargo features]を追加することは、通常は安全です。
そのフィーチャーが破壊的変更を引き起こす新しい変更を導入する場合、
より厳しい後方互換性のニーズを持つプロジェクトにとって問題を引き起こす可能性があります。
そのような場合は、フィーチャーを「default」リストに追加するのを避け、
必要に応じてフィーチャーを有効にした場合の影響を文書化してください。

```toml
# マイナー変更

###########################################################
# 変更前
[features]
# ..空

###########################################################
# 変更後
[features]
std = []
```

#### メジャー: Cargoのフィーチャーの削除 {#cargo-feature-remove}

[Cargoのフィーチャー][Cargo features]を削除することは、通常は破壊的変更です。
これにより、そのフィーチャーを有効にしていたプロジェクトはすべてエラーになります。

```toml
# メジャー変更

###########################################################
# 変更前
[features]
logging = []

###########################################################
# 変更後
[dependencies]
# ..loggingを削除
```

緩和策:
* フィーチャーを明確に文書化する。
  内部用や実験的なフィーチャーがある場合は、ユーザーがそのフィーチャーの状態を把握できるように、そのことを明示する。
* 古いフィーチャーを`Cargo.toml`に残しつつ、その機能は削除する。
  そのフィーチャーが非推奨であることを文書化し、将来のSemVerのメジャーリリースで削除する。

#### メジャー: 機能や公開アイテムが変わる場合に、フィーチャーのリストからフィーチャーを削除する {#cargo-feature-remove-another}

別のフィーチャーからフィーチャーを削除すると、既存のユーザーがそのフィーチャーを通じてその機能が利用できることを期待している場合、
それらのユーザーが壊れる可能性があります。

```toml
# 破壊的変更の例

###########################################################
# 変更前
[features]
default = ["std"]
std = []

###########################################################
# 変更後
[features]
default = []  # stdが有効であることを期待しているパッケージが失敗する可能性がある。
std = []
```

#### 破壊的である可能性がある: オプショナルな依存関係の削除 {#cargo-remove-opt-dep}

別のプロジェクトが[Cargoのフィーチャー][Cargo features]を介してその依存関係を有効にしている可能性があるため、
[オプショナルな依存関係][opt-dep]を削除すると、ライブラリを使っているプロジェクトが壊れる可能性があります。

オプショナルな依存関係がある場合、cargoは、その依存関係を有効にし、それが有効かどうかをチェックする仕組みを提供するために、
同じ名前のフィーチャーを暗黙的に定義します。
この問題は、`[features]`テーブルで`dep:`構文を使うことで避けられます。
これにより、この暗黙のフィーチャーが無効になります。
`dep:`を使うと、オプショナルな依存関係の存在を、より意味的に適切な名前の下に隠すことができ、
それらはより安全に変更できます。

```toml
# 破壊的変更の例

###########################################################
# 変更前
[dependencies]
curl = { version = "0.4.31", optional = true }

###########################################################
# 変更後
[dependencies]
# ..curlを削除
```

```toml
# マイナー変更
#
# この例は、オプショナルな依存関係で破壊的変更を避ける方法を示している。

###########################################################
# 変更前
[dependencies]
curl = { version = "0.4.31", optional = true }

[features]
networking = ["dep:curl"]

###########################################################
# 変更後
[dependencies]
# ここでは、あるオプショナルな依存関係を別のものに置き換えた。
hyper = { version = "0.14.27", optional = true }

[features]
networking = ["dep:hyper"]
```

緩和策:
* そもそもオプショナルな依存関係を公開しないように、`[features]`テーブルで`dep:`構文を使う。
  詳細については[オプショナルな依存関係][opt-dep]を参照してください。
* フィーチャーを明確に文書化する。
  オプショナルな依存関係が文書化されたフィーチャーのリストに含まれていない場合は、
  文書化されていないエントリーを変更しても安全だと判断することもできます。
* オプショナルな依存関係を残しておき、ライブラリ内でそれを使わないようにする。
* オプショナルな依存関係を、何もしない[Cargoのフィーチャー][Cargo feature]に置き換え、それが非推奨であることを文書化する。
* オプショナルな依存関係を有効にする高レベルのフィーチャーを使い、
  それらを拡張機能を有効にするための推奨される方法として文書化する。
  例えば、ライブラリが「networking」のようなものを任意でサポートしている場合は、
  「networking」の実装に必要なオプショナルな依存関係を有効にする、「networking」という汎用的なフィーチャー名を作成します。
  そして、「networking」フィーチャーを文書化します。

[opt-dep]: features.md#optional-dependencies

#### マイナー: 依存関係のフィーチャーの変更 {#cargo-change-dep-feature}

そのフィーチャーが破壊的変更を導入しない限り、依存関係のフィーチャーを変更することは通常は安全です。

```toml
# マイナー変更

###########################################################
# 変更前
[dependencies]
rand = { version = "0.7.3", features = ["small_rng"] }


###########################################################
# 変更後
[dependencies]
rand = "0.7.3"
```

#### マイナー: 依存関係の追加 {#cargo-dep-add}

新しい依存関係が破壊的変更につながる新しい要件を導入しない限り、新しい依存関係を追加することは通常は安全です。
例えば、以前はstableで動作していたプロジェクトに、nightlyを必要とする新しい依存関係を追加することはメジャー変更です。

```toml
# マイナー変更

###########################################################
# 変更前
[dependencies]
# ..空

###########################################################
# 変更後
[dependencies]
log = "0.4.11"
```

## アプリケーションの互換性 {#application-compatibility}

Cargoプロジェクトには、独自のインターフェース（CLIインターフェース、OSレベルのやり取りなど）を持つ実行可能バイナリが含まれることもあります。
これらはCargoパッケージの一部であるため、多くの場合、パッケージと同じバージョンを使い、共有します。
アプリケーションに加える変更において、ユーザーとのSemVerの契約を採用するかどうか、またどのように採用するかを決める必要があります。
アプリケーションに対する破壊的な変更と互換性のある変更の可能性はあまりに多く、列挙しきれないため、
アプリケーションにバージョニングをどのように適用するかの判断の指針として[SemVer]仕様の精神を活用するか、
少なくとも自分の約束が何であるかを文書化することが推奨されます。

[`cfg` attribute]: ../../reference/conditional-compilation.md#the-cfg-attribute
[`no_std`]: ../../reference/names/preludes.html#the-no_std-attribute
[`package.rust-version`]: rust-version.md
[`pub use`]: ../../reference/items/use-declarations.html
[Cargo feature]: features.md
[Cargo features]: features.md
[cfg-accessible]: https://github.com/rust-lang/rust/issues/64797
[cfg-version]: https://github.com/rust-lang/rust/issues/64796
[conditional compilation]: ../../reference/conditional-compilation.md
[Default]: ../../std/default/trait.Default.html
[deprecated]: ../../reference/attributes/diagnostics.html#the-deprecated-attribute
[disambiguation syntax]: ../../reference/expressions/call-expr.html#disambiguating-function-calls
[functional update syntax]: ../../reference/expressions/struct-expr.html#functional-update-syntax
[inherent implementations]: ../../reference/items/implementations.html#inherent-implementations
[items]: ../../reference/items.html
[non_exhaustive]: ../../reference/attributes/type_system.html#the-non_exhaustive-attribute
[object safe]: ../../reference/items/traits.html#object-safety
[rust-feature]: https://doc.rust-lang.org/nightly/unstable-book/
[sealed trait]: https://rust-lang.github.io/api-guidelines/future-proofing.html#sealed-traits-protect-against-downstream-implementations-c-sealed
[SemVer]: https://semver.org/
[struct literal]: ../../reference/expressions/struct-expr.html
[wildcard patterns]: ../../reference/patterns.html#wildcard-pattern
[unused_unsafe]: ../../rustc/lints/listing/warn-by-default.html#unused-unsafe
[msrv-is-minor]: https://github.com/rust-lang/api-guidelines/discussions/231
