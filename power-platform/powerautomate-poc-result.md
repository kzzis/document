# powerautomate-poc-result

ソースコード(`src/`)からフローを生成し、`pac` でパッケージ化・インポートして、開発環境1つで動作を確認した結果。

## 結果

| 項目                                         | 結果                                                                                     |
| -------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 親子フロー(`AI-Parent-PoC` → `AI-Child-PoC`) | インポート成功、実行確認済み。親の `Compose` が子の `message`(`Hello, Test User!`)を出力 |
| SharePoint 連携(`AI-SharePoint-PoC`)         | インポート成功、実行確認済み。`GetItems` の取得件数を `Compose` が出力                   |
| 接続参照                                     | `Customizations.xml` の定義と、展開設定ファイルでの接続割り当てで動作                    |
| 環境変数                                     | 定義XML、フローからの参照、設定ファイルによる値の注入で動作                              |
| 機密・環境固有の値                           | `src` に含めない構成を維持(接続IDと環境変数の値は `settings/dev.json` のみ、git管理外)   |

### 未検証

- 別環境への展開(`dev.json` 以外の設定ファイル)
- マネージドソリューション
- 手動以外のトリガー
- 同一ソリューションの再インポート(更新)・アンインストール

## 方法

### 1. ソース構成(`pac solution unpack` 形式)

```
src/
  Other/Solution.xml            # RootComponents(フローは type=29)
  Other/Customizations.xml      # connectionreferences を定義
  Workflows/<名前>-<UUID大文字>.json
  Workflows/<名前>-<UUID大文字>.json.data.xml
  environmentvariabledefinitions/<スキーマ名>/environmentvariabledefinition.xml
settings/
  dev.json                      # 実値(git管理外)
  dev.example.json              # テンプレート
```

### 2. フローの作り方

- 新規UUIDを割り当て、`.json` と `.json.data.xml` を生成し、`Solution.xml` の `RootComponents` に `type="29"` で登録する。
- 既存フローの `.data.xml` をテンプレートにする。
- **親子フロー**
  - 子: トリガー `Request`(kind `Button`)に入力スキーマ、`Response`(kind `PowerApp`)に出力と `schema` を定義する。
  - 親: アクション type `Workflow`、`inputs.host.workflowReferenceName` に子のUUIDを設定する。
  - 子の入力キー、親が渡す `body` のキー、子の出力キー、親が参照するキーを一致させる。
- **接続参照**
  - `Customizations.xml` に `connectionreference`(論理名、`connectorid` など)を定義する。
  - フローの `connectionReferences` から論理名を参照する(`runtimeSource: embedded`)。
  - フロー定義に接続IDを埋め込まない。
- **環境変数**
  - 定義XMLを置き、フロー側は `parameters` のキーを `表示名 (スキーマ名)`、`metadata.schemaName` にスキーマ名として追加する。
  - アクションからは `@parameters('<キー>')` で参照する。

### 3. 検証・デプロイ手順

1. 整合性チェック: JSON・XMLの構文、`WorkflowId`・ファイル名・`JsonFileName` の一致、`RootComponents` と実在フローの一致、参照先UUIDの実在、入出力キーの一致。
2. パッケージ化: `dotnet tool run pac -- solution pack --zipfile exports/<名前>.zip --folder src --packagetype Unmanaged`
3. 設定生成: `dotnet tool run pac -- solution create-settings --solution-zip exports/<名前>.zip --settings-file settings/dev.json`。生成後、接続IDと環境変数の値を設定する。`dev.example.json` は値をプレースホルダーにしたもの。
4. 設定とパッケージの整合確認: `create-settings` の生成結果と、設定ファイル・フロー・定義XMLのスキーマ名、型を照合する。
5. インポート(利用者の端末で実行): `dotnet tool run pac -- solution import --path ./exports/<名前>.zip --settings-file ./settings/dev.json --publish-changes`
6. 実行確認: Power Automate でフローを手動実行し、実行履歴で出力を確認する。

### 4. 根拠の取り方

形式が不明な部分は推測せず、次の順で根拠にした。

1. Microsoft公式資料(コンポーネント種別など)
2. 実環境から出力した正常なエクスポート(`pac solution unpack` / GUI エクスポート)
3. 不明な点は報告し、実物を取得してから合わせる

## 失敗例と対処

| 事象                                                                     | 原因                               | 対処                                            |
| ------------------------------------------------------------------------ | ---------------------------------- | ----------------------------------------------- |
| 環境変数入りパッケージのインポートが「ノードの型が違う」で失敗           | 定義XMLに BOM と XML宣言があった   | 実物のエクスポートをそのまま使う(BOM・宣言なし) |
| 環境変数を含む設定ファイルで、定義のないパッケージのインポートが失敗     | 存在しない定義への値が作られた     | 設定ファイルとパッケージを組で管理する          |
| 接続参照を type `10150` で `RootComponents` に追加すると、パック時に警告 | 実物のエクスポートに存在しない形式 | `RootComponents` に追加しない                   |
| 環境変数のスキーマ名の大文字小文字が、依頼書と環境で不一致               | 環境側が `…URL`、`…ID`             | 環境に実在する名前に合わせる                    |

ルールの詳細はリポジトリ直下の `CLAUDE.md` を参照。
