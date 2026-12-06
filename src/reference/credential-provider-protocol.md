# 認証情報プロバイダープロトコル {#credential-provider-protocol}
このドキュメントでは、Cargoの認証情報プロバイダーを作成するための情報を説明します。認証情報プロバイダーの
セットアップや使用方法については、[レジストリ認証](registry-authentication.md)を参照してください。

外部の認証情報プロバイダーを使用する場合、Cargoは認証情報プロバイダーとの間で、
1行のJSONとして渡されるstdin/stdoutメッセージを使って通信します。

Cargoは常に`--cargo-plugin`引数を付けて認証情報プロバイダーを実行します。
これにより、認証情報プロバイダーの実行ファイルは、Cargoが必要とする以上の追加機能を
持つことができます。追加の引数はJSONの`args`フィールドに含まれます。

## JSONメッセージ {#json-messages}
このドキュメントのJSONメッセージには、読みやすさのために改行が追加されています。
実際のメッセージには改行を含めてはいけません。

### 認証情報のhello {#credential-hello}
* 送信元：認証情報プロバイダー
* 目的：プロセス起動時に、サポートしているプロトコルを識別するために使われます
```javascript
{
    "v":[1]
}
```

Cargoから送信されるリクエストには、ここに列挙されたバージョンのいずれかが設定された`v`フィールドが含まれます。
認証情報プロバイダーが提示したバージョンをCargoが1つもサポートしていない場合、Cargoは
エラーを発生させ、認証情報プロセスを終了させます。

### レジストリ情報 {#registry-information}
* 送信元：Cargo
それ自体はメッセージではありません。Cargoが送信するすべてのメッセージに`registry`フィールドとして含まれます。
```javascript
{
    // レジストリのインデックスURL
    "index-url":"https://github.com/rust-lang/crates.io-index",
    // 設定におけるレジストリの名前（省略可能）
    "name": "crates-io",
    // 認証付きレジストリへのアクセスを試みた際に受け取ったHTTPヘッダー（省略可能）
    "headers": ["WWW-Authenticate: cargo"]
}
```

### ログインリクエスト {#login-request}
* 送信元：Cargo
* 目的：認証情報を収集して保存します
```javascript
{
    // プロトコルのバージョン
    "v":1,
    // 実行するアクション：ログイン
    "kind":"login",
    // レジストリ情報（「レジストリ情報」を参照）
    "registry":{"index-url":"sparse+https://registry-url/index/", "name": "my-registry"},
    // stdinまたはコマンドラインからユーザーが指定したトークン（省略可能）
    "token": "<the token value>",
    // ユーザーがトークンを取得するためにアクセスできるURL（省略可能）
    "login-url": "http://registry-url/login",
    // 追加のコマンドライン引数（省略可能）
    "args":[]
}
```

`token`フィールドが設定されている場合、認証情報プロバイダーは提供されたトークンを使用すべきです。
`token`が設定されていない場合、認証情報プロバイダーはユーザーにトークンの入力を求めるべきです。

設定で認証情報プロバイダーに渡される引数に加えて、`cargo login`は
`cargo login -- <additional args>`によって追加のコマンドライン引数を渡すこともサポートしています。
これらの追加の引数は、Cargoの設定からの引数の後に`args`フィールドに含まれます。

### 読み取りリクエスト {#read-request}
* 送信元：Cargo
* 目的：クレート情報を読み取るための認証情報を取得します
```javascript
{
    // プロトコルのバージョン
    "v":1,
    // リクエストの種類：認証情報の取得
    "kind":"get",
    // 実行するアクション：クレート情報の読み取り
    "operation":"read",
    // レジストリ情報（「レジストリ情報」を参照）
    "registry":{"index-url":"sparse+https://registry-url/index/", "name": "my-registry"},
    // 追加のコマンドライン引数（省略可能）
    "args":[]
}
```

### 公開リクエスト {#publish-request}
* 送信元：Cargo
* 目的：クレートを公開するための認証情報を取得します
```javascript
{
    // プロトコルのバージョン
    "v":1,
    // リクエストの種類：認証情報の取得
    "kind":"get",
    // 実行するアクション：クレートの公開
    "operation":"publish",
    // クレート名
    "name":"sample",
    // クレートのバージョン
    "vers":"0.1.0",
    // クレートのチェックサム
    "cksum":"...",
    // レジストリ情報（「レジストリ情報」を参照）
    "registry":{"index-url":"sparse+https://registry-url/index/", "name": "my-registry"},
    // 追加のコマンドライン引数（省略可能）
    "args":[]
}
```

### 取得成功レスポンス {#get-success-response}
* 送信元：認証情報プロバイダー
* 目的：Cargoに認証情報を渡します
```javascript
{"Ok":{
    // レスポンスの種類：これはgetリクエストへの応答
    "kind":"get",
    // レジストリに送信するトークン
    "token":"...",
    // キャッシュの制御。次のいずれかを指定できる：
    // * "never": キャッシュしない
    // * "session": 現在のcargoセッションの間キャッシュする
    // * "expires": 有効期限まで、現在のcargoセッションの間キャッシュする
    "cache":"expires",
    // Unixタイムスタンプ（"cache": "expires"の場合のみ）
    "expiration":1693942857,
    // トークンは操作に依存しないか？
    "operation_independent":true
}}
```

`token`は、`Authorization` HTTPヘッダーの値としてレジストリに送信されます。

`operation_independent`は、トークンを異なる操作（公開や取得など）をまたいでキャッシュできるかどうかを
示します。一般に、プロバイダーが特定の操作にスコープを限定したトークンを生成したい場合を除き、
これは`true`にすべきです。

### ログイン成功レスポンス {#login-success-response}
* 送信元：認証情報プロバイダー
* 目的：ログインが成功したことを示します
```javascript
{"Ok":{
    // レスポンスの種類：これはloginリクエストへの応答
    "kind":"login"
}}
```

### ログアウト成功レスポンス {#logout-success-response}
* 送信元：認証情報プロバイダー
* 目的：ログアウトが成功したことを示します
```javascript
{"Ok":{
    // レスポンスの種類：これはlogoutリクエストへの応答
    "kind":"logout"
}}
```

### 失敗レスポンス（URLがサポートされていない） {#failure-response-url-not-supported}
* 送信元：認証情報プロバイダー
* 目的：Cargoにエラー情報を渡します
```javascript
{"Err":{
    "kind":"url-not-supported"
}}
```
認証情報プロバイダーが特定のレジストリURLのみを扱うように設計されており、
与えられたURLがサポートされていない場合に送信されます。
別のプロバイダーが利用可能であれば、Cargoはそれを試みます。

### 失敗レスポンス（見つからない） {#failure-response-not-found}
* 送信元：認証情報プロバイダー
* 目的：Cargoにエラー情報を渡します
```javascript
{"Err":{
    // エラー：プロバイダー内で認証情報が見つからなかった。
    "kind":"not-found"
}}
```
認証情報が見つからなかった場合に送信されます。これは、認証情報が利用できない
`get`リクエストや、消去するものが見つからない`logout`リクエストで想定されるものです。

### 失敗レスポンス（操作がサポートされていない） {#failure-response-operation-not-supported}
* 送信元：認証情報プロバイダー
* 目的：Cargoにエラー情報を渡します
```javascript
{"Err":{
    // エラー：プロバイダー内で認証情報が見つからなかった。
    "kind":"operation-not-supported"
}}
```
認証情報プロバイダーが要求された操作をサポートしていない場合に送信されます。
プロバイダーが`get`のみをサポートしていて`login`が要求された場合、
プロバイダーはこのエラーで応答すべきです。

### 失敗レスポンス（その他） {#failure-response-other}
* 送信元：認証情報プロバイダー
* 目的：Cargoにエラー情報を渡します
```javascript
{"Err":{
    // エラー：その他の何かが失敗した
    "kind":"other",
    // 表示されるエラーメッセージ文字列
    "message": "free form string error message",
    // エラーの詳細な原因チェーン（省略可能）
    "caused-by": ["cause 1", "cause 2"]
}}
```

## 読み取り用のトークンを要求する通信の例： {#example-communication-to-request-a-token-for-reading}
1. Cargoが認証情報プロセスを起動し、stdinとstdoutを取得します。
2. 認証情報プロセスがHelloメッセージをCargoに送信します
    ```javascript
    { "v": [1] }
   ```
3. CargoがCredentialRequestメッセージを認証情報プロセスに送信します（読みやすさのために改行を追加しています）。
    ```javascript
    {
        "v": 1,
        "kind": "get",
        "operation": "read",
        "registry":{"index-url":"sparse+https://registry-url/index/"}
    }
    ```
4. 認証情報プロセスがCredentialResponseをCargoに送信します（読みやすさのために改行を追加しています）。
    ```javascript
    {
        "token": "...",
        "cache": "session",
        "operation_independent": true
    }
    ```
5. Cargoが認証情報プロバイダーへのstdinパイプを閉じ、プロバイダーが終了します。
6. Cargoは、このレジストリとやり取りする際、セッションの残りの間（Cargoが終了するまで）そのトークンを使用します。
