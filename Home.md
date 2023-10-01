Welcome to the nanny wiki!

## GAS

### 設定値の取得

かつては `ScriptProperties.getProperty(‘プロパティキー’)` で取得できたが 2023-06 でサポート終了した
→ 現在は `PropertiesService.getScriptProperties().getProperty('プロパティキー’)` を使うべき