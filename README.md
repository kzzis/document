# Document Repository

## 命名規則

- ファイル名・フォルダ名は **英語・小文字・ケバブケース**（例: `rfp-writing-guide.md`）
- 拡張子を必ず付ける（Markdownは `.md`）
- Pythonスクリプトのみ、モジュール名の慣習に合わせて **スネークケース**（例: `install_osv_scan.py`）
- カテゴリごとにフォルダを分け、同一テーマが複数ファイルになる場合はサブフォルダを作る

## フォルダ構成

| カテゴリ | ファイル | 内容 |
|---|---|---|
| `cost-accounting/` | `cost-accounting-inventory-valuation-hearing-checklist.md` | 原価計算と在庫評価のヒアリング確認項目 |
| | `cost-types-and-costing-methods.xlsx` | 原価の種類と原価計算方法の詳細一覧 |
| | `cost-classification-mcframe-vs-infor-ln.xlsx` | 原価区分と原価計算（mcframe / Infor比較） |
| `erp/infor-ln/` | `infor-ln-prototype-management-and-purchasing.md` | Infor LNにおける試作品管理・試作購買の整理 |
| `rfp/` | `rfp-writing-guide.md` | RFPの作成ポイント |
| | `requirements-gathering-guide.md` | 要求整理・ヒアリングの進め方 |
| `security/osv-scan/` | `osv-scan-cve-triage.md` | OsvScan CVEトリアージ基準・未決事項 |
| | `osv-scan-installer-prompt.md` | OsvScanインストーラ実装指示プロンプト |
| | `install_osv_scan.py` | OsvScanインストーラ本体 |
| `security/sbom/` | `master-bom-spec.md` | マスターBOM（許可ライブラリ一覧）管理仕様書 |
| `power-platform/` | `power-automate-on-prem-api-gateway-design.md` | Power Automate オンプレミスAPI共通連携基盤 設計構想 |
| `dev-environment/` | `pi-oh-my-pi-sakana-windows-setup.md` | Pi / Oh My Pi + Sakana AI セットアップ（Windows） |
