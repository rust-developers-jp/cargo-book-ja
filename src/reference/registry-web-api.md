# ウェブAPI {#web-api}

レジストリは、以下に挙げるいずれかの操作をサポートするために、`config.json`で定義された場所でウェブAPIをホストできます。

Cargoは、認証を必要とするリクエストに`Authorization`ヘッダーを含めます。
ヘッダーの値はAPIトークンです。
トークンが有効でない場合、サーバーは403レスポンスコードで応答すべきです。
ユーザーはレジストリのウェブサイトにアクセスしてトークンを取得することが想定されており、
Cargoは[`cargo login`]コマンドを使うか、コマンドラインでトークンを渡すことで、トークンを保存できます。

レスポンスは、成功時に2xxのレスポンスコードを使います。
エラー時には、404など適切なレスポンスコードを使うべきです。
失敗時のレスポンスは、次の構造のJSONオブジェクトを持つべきです。

```javascript
{
    // ユーザーに表示するエラーの配列。
    "errors": [
        {
            // 文字列のエラーメッセージ。
            "detail": "error message text"
        }
    ]
}
```

レスポンスがこの構造を持つ場合、レスポンスコードが200であっても、Cargoは詳細メッセージをユーザーに表示します。
レスポンスコードがエラーを示しており、内容がこの構造を持たない場合、
Cargoはサーバーエラーのデバッグを助けるためのメッセージをユーザーに表示します。
サーバーが`errors`オブジェクトを返すことで、レジストリはより詳細な、あるいはユーザー中心のエラーメッセージを提供できます。

後方互換性のために、サーバーは予期しないクエリパラメーターやJSONフィールドを無視すべきです。
JSONフィールドが欠けている場合は、nullとみなすべきです。
エンドポイントはパスの`v1`の部分でバージョン管理されており、
将来必要になった場合に後方互換性のためのフォールバックを処理するのはCargoの責任です。

Cargoはすべてのリクエストで、`User-Agent`ヘッダーを`cargo/1.32.0 (8610973aa 2019-01-02)`のようなCargoのバージョンに設定します。
これは、ユーザーが設定値で変更できます。
1.29で追加されました。

その他のヘッダーはエンドポイントによって異なり、以下で説明します。

## 公開 {#publish}

- エンドポイント: `/api/v1/crates/new`
- メソッド: PUT
- 認証: あり
- ヘッダー:
    - `Content-Type`: `application/octet-stream`
    - `Accept`: `application/json`
- ボディ: あり（下記参照）

公開エンドポイントは、クレートの新しいバージョンを公開するために使われます。
サーバーは、クレートを検証し、ダウンロード可能にし、インデックスに追加すべきです。

成功のレスポンスを送る前にインデックスを更新しておく必要はありません。
成功のレスポンスの後、Cargoは新しいクレートが追加されたことを確認するために、短い間インデックスをポーリングします。
短い時間が経ってもクレートがインデックスに現れない場合、Cargoは新しいクレートがまだ利用できないことをユーザーに知らせる警告を表示します。

Cargoが送信するデータのボディは次のとおりです。

- JSONデータの長さを表す32ビット符号なしリトルエンディアン整数。
- JSONオブジェクトとしてのパッケージのメタデータ。
- `.crate`ファイルの長さを表す32ビット符号なしリトルエンディアン整数。
- `.crate`ファイル。

以下は、コメント付きのJSONオブジェクトの例です。
[crates.io]が課す制限に関するいくつかの注記は、行える検証の種類についての提案を示すためだけに含めたものであり、
[crates.io]が課す制限の網羅的なリストとみなすべきではありません。

```javascript
{
    // パッケージの名前。
    "name": "foo",
    // 公開されるパッケージのバージョン。
    "vers": "0.1.0",
    // パッケージの直接の依存関係の配列。
    "deps": [
        {
            // 依存関係の名前。
            // 依存関係が元のパッケージ名から名前を変更されている場合、
            // これは元の名前です。新しいパッケージ名は
            // `explicit_name_in_toml`フィールドに格納されます。
            "name": "rand",
            // この依存関係のSemVer要件。
            "version_req": "^0.6",
            // この依存関係で有効にするフィーチャー（文字列）の配列。
            "features": ["i128_support"],
            // オプショナルな依存関係かどうかを表すブール値。
            "optional": false,
            // デフォルトのフィーチャーが有効かどうかを表すブール値。
            "default_features": true,
            // 依存関係のターゲットプラットフォーム。
            // ターゲット依存関係でない場合はnull。
            // それ以外の場合は"cfg(windows)"のような文字列。
            "target": null,
            // 依存関係の種類。
            // "dev"、"build"、"normal"のいずれか。
            "kind": "normal",
            // この依存関係が由来するレジストリのインデックスのURL（文字列）。
            // 指定されていないかnullの場合、依存関係は
            // 現在のレジストリにあるとみなされます。
            "registry": null,
            // 依存関係の名前が変更されている場合、これは新しいパッケージ名の
            // 文字列です。指定されていないかnullの場合、この依存関係の
            // 名前は変更されていません。
            "explicit_name_in_toml": null,
        }
    ],
    // パッケージで定義されているフィーチャーの集合。
    // 各フィーチャーは、それが有効にするフィーチャーや依存関係の配列に対応付けられます。
    // Cargoはフィーチャー名に制限を課しませんが、crates.ioでは
    // ASCII英数字、`_`、`-`の文字が必要です。
    "features": {
        "extras": ["rand/simd_support"]
    },
    // 作者の文字列のリスト。
    // 空でも構いません。
    "authors": ["Alice <a@example.com>"],
    // マニフェストのdescriptionフィールド。
    // nullでも構いません。crates.ioでは何らかの内容が必要です。
    "description": null,
    // このパッケージのドキュメントのウェブサイトのURLの文字列。
    // nullでも構いません。
    "documentation": null,
    // このパッケージのホームページのウェブサイトのURLの文字列。
    // nullでも構いません。
    "homepage": null,
    // READMEファイルの内容の文字列。
    // nullでも構いません。
    "readme": null,
    // クレート内のREADMEファイルへの相対パスの文字列。
    // nullでも構いません。
    "readme_file": null,
    // パッケージのキーワードの文字列の配列。
    "keywords": [],
    // パッケージのカテゴリーの文字列の配列。
    "categories": [],
    // パッケージのライセンスの文字列。
    // nullでも構いません。crates.ioでは`license`か`license_file`のどちらかの設定が必要です。
    "license": null,
    // クレート内のライセンスファイルへの相対パスの文字列。
    // nullでも構いません。
    "license_file": null,
    // このパッケージのソースリポジトリのウェブサイトのURLの文字列。
    // nullでも構いません。
    "repository": null,
    // 「ステータス」バッジのオブジェクト（省略可能）。各値は、
    // 任意の文字列から文字列への対応付けのオブジェクトです。
    // crates.ioは、バッジの形式を独自に解釈します。
    "badges": {
        "travis-ci": {
            "branch": "master",
            "repository": "rust-lang/cargo"
        }
    },
    // パッケージのマニフェストにある`links`の文字列値。指定されていない
    // 場合はnull。このフィールドは省略可能で、デフォルトはnullです。
    "links": null,
    // 最小のサポート対象Rustバージョン（省略可能）
    // 演算子を含まない（例: `=`を含まない）有効なバージョン要件でなければなりません
    "rust_version": null
}
```

成功のレスポンスには、次のJSONオブジェクトが含まれます。

```javascript
{
    // ユーザーに表示する警告のオブジェクト（省略可能）。
    "warnings": {
        // 無効で無視されたカテゴリーの文字列の配列。
        "invalid_categories": [],
        // 無効で無視されたバッジ名の文字列の配列。
        "invalid_badges": [],
        // ユーザーに表示する任意の警告の文字列の配列。
        "other": []
    }
}
```

## ヤンク {#yank}

- エンドポイント: `/api/v1/crates/{crate_name}/{version}/yank`
- メソッド: DELETE
- 認証: あり
- ヘッダー:
    - `Accept`: `application/json`
- ボディ: なし

ヤンクエンドポイントは、インデックス内の指定されたクレートのバージョンの`yank`フィールドを`true`に設定します。

成功のレスポンスには、次のJSONオブジェクトが含まれます。

```javascript
{
    // ヤンクが成功したことを示します。常にtrueです。
    "ok": true,
}
```

## ヤンクの取り消し {#unyank}

- エンドポイント: `/api/v1/crates/{crate_name}/{version}/unyank`
- メソッド: PUT
- 認証: あり
- ヘッダー:
    - `Accept`: `application/json`
- ボディ: なし

ヤンク取り消しエンドポイントは、インデックス内の指定されたクレートのバージョンの`yank`フィールドを`false`に設定します。

成功のレスポンスには、次のJSONオブジェクトが含まれます。

```javascript
{
    // ヤンクの取り消しが成功したことを示します。常にtrueです。
    "ok": true,
}
```

## 所有者 {#owners}

Cargoには、ユーザーや所有者という固有の概念はありませんが、
クレートを管理する権限を持つ人を管理するのに役立つ`owner`コマンドを提供しています。
ユーザーと所有者を具体的にどう扱うかは、レジストリが決めることです。
[crates.io]がGitHubのユーザーとチームを通じて所有者をどのように扱っているかについては、
[公開に関するドキュメント][publishing documentation]を参照してください。

### 所有者: 一覧 {#owners-list}

- エンドポイント: `/api/v1/crates/{crate_name}/owners`
- メソッド: GET
- 認証: あり
- ヘッダー:
    - `Accept`: `application/json`
- ボディ: なし

所有者エンドポイントは、クレートの所有者の一覧を返します。

成功のレスポンスには、次のJSONオブジェクトが含まれます。

```javascript
{
    // クレートの所有者の配列。
    "users": [
        {
            // 所有者の一意な32ビット符号なし整数。
            "id": 70,
            // 所有者の一意なユーザー名。
            "login": "github:rust-lang:core",
            // 所有者の名前。
            // これは省略可能で、nullでも構いません。
            "name": "Core",
        }
    ]
}
```

### 所有者: 追加 {#owners-add}

- エンドポイント: `/api/v1/crates/{crate_name}/owners`
- メソッド: PUT
- 認証: あり
- ヘッダー:
    - `Content-Type`: `application/json`
    - `Accept`: `application/json`
- ボディ: あり（下記参照）

PUTリクエストは、クレートに新しい所有者を追加するリクエストをレジストリに送ります。
リクエストをどう扱うかはレジストリ次第です。
例えば、[crates.io]はユーザーに招待を送り、ユーザーはそれを承諾しなければ追加されません。

リクエストには、次のJSONオブジェクトを含める必要があります。

```javascript
{
    // 追加する所有者の`login`文字列の配列。
    "users": ["login_name"]
}
```

成功のレスポンスには、次のJSONオブジェクトが含まれます。

```javascript
{
    // 追加が成功したことを示します。常にtrueです。
    "ok": true,
    // ユーザーに表示する文字列。
    "msg": "user ehuss has been invited to be an owner of crate cargo"
}
```

### 所有者: 削除 {#owners-remove}

- エンドポイント: `/api/v1/crates/{crate_name}/owners`
- メソッド: DELETE
- 認証: あり
- ヘッダー:
    - `Content-Type`: `application/json`
    - `Accept`: `application/json`
- ボディ: あり（下記参照）

DELETEリクエストは、クレートから所有者を削除します。
リクエストには、次のJSONオブジェクトを含める必要があります。

```javascript
{
    // 削除する所有者の`login`文字列の配列。
    "users": ["login_name"]
}
```

成功のレスポンスには、次のJSONオブジェクトが含まれます。

```javascript
{
    // 削除が成功したことを示します。常にtrueです。
    "ok": true
    // ユーザーに表示する文字列。現在cargoでは無視されます。
    "msg": "owners successfully removed",
}
```

## 検索 {#search}

- エンドポイント: `/api/v1/crates`
- メソッド: GET
- 認証: なし
- ヘッダー:
    - `Accept`: `application/json`
- ボディ: なし
- クエリパラメーター:
    - `q`: 検索クエリ文字列。
    - `per_page`: 結果の数。デフォルトは10、最大は100。

検索リクエストは、サーバーで定義された基準を使ってクレートの検索を行います。

成功のレスポンスには、次のJSONオブジェクトが含まれます。

```javascript
{
    // 結果の配列。
    "crates": [
        {
            // クレートの名前。
            "name": "rand",
            // 利用可能な最も高いバージョン。
            "max_version": "0.6.1",
            // クレートの説明文。
            "description": "Random number generators and other randomness functionality.\n",
        }
    ],
    "meta": {
        // サーバー上で利用可能な結果の総数。
        "total": 119
    }
}
```

## ログイン {#login}

- エンドポイント: `/me`

「ログイン」エンドポイントは、実際のAPIリクエストではありません。
これは、[`cargo login`]コマンドが、ログインしてAPIトークンを取得するためにユーザーがウェブブラウザーでアクセスすべきURLを表示するためだけに存在します。

[`cargo login`]: ../commands/cargo-login.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo publish`]: ../commands/cargo-publish.md
[alphanumeric]: ../../std/primitive.char.html#method.is_alphanumeric
[config]: config.md
[crates.io]: https://crates.io/
[publishing documentation]: publishing.md#cargo-owner
