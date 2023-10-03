Welcome to the nanny wiki!

## GAS

LINE bot（というか「公式アカウント」？） と GAS の連携は初めてだったので初期設定等は [ここ](https://sskshogo.com/2022/10/22/989/) を参考に作業した。

### 設定値の取得

かつては `ScriptProperties.getProperty(‘プロパティキー’)` で取得できたが 2023-06 でサポート終了した
→ 現在は `PropertiesService.getScriptProperties().getProperty('プロパティキー’)` を使うべき

### ライブラリはどうやって探す？

[ここ](https://github.com/contributorpw/google-apps-script-awesome-list) にリンク集がある

## ローカルで開発するには

[clasp](https://github.com/google/clasp) を使うのがよかろう

## 参考情報

- **LINE**
  - [Messaging API リファレンス](https://developers.line.biz/ja/reference/messaging-api/)
- **GAS**
  - [スクリプトプロパティの取得方法](https://auto-worker.com/blog/?p=7793)
  - [PropertiesService - GAS 公式](https://developers.google.com/apps-script/guides/properties?hl=ja)
  - [getProperties - GAS 公式](https://developers.google.com/apps-script/reference/properties/properties?hl=ja#getProperties())