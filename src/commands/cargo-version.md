# cargo-version(1)

## 名前 {#name}

cargo-version --- バージョン情報を表示する

## 書式 {#synopsis}

`cargo version` [_options_]

## 説明 {#description}

Cargoのバージョンを表示します。

## オプション {#options}

<dl>

<dt class="option-term" id="option-cargo-version--v"><a class="option-anchor" href="#option-cargo-version--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-version---verbose"><a class="option-anchor" href="#option-cargo-version---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>追加のバージョン情報を表示します。</p>
</dd>


</dl>

## 例 {#examples}

1. バージョンを表示する：

       cargo version

2. バージョンはフラグでも取得できる：

       cargo --version
       cargo -V

3. 追加のバージョン情報を表示する：

       cargo -Vv

## 関連項目 {#see-also}
[cargo(1)](cargo.html)
