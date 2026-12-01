# Power Automate オンプレミスAPI共通連携基盤 設計構想

## 1. 背景・目的

Microsoft 365 E3を利用する業務部門が、Power Automateを通じてオンプレミス環境の社内システムと連携できる共通基盤を構築する。

### 目的

- Power Automate Premiumライセンス費用の抑制
- 業務部門による業務自動化の促進
- オンプレミスAPI接続の一元管理
- カスタムコネクタの共通化
- 認証・認可・監査ログの一元管理
- 情報システム部門によるガバナンス強化
- 業務システム追加時の拡張性確保

## 2. システム構成

```mermaid
flowchart TD
    A[経理部門] --> D[業務フローA]
    B[製造部門] --> E[業務フローB]
    C[総務部門] --> F[業務フローC]

    subgraph PowerPlatform
        D --> G[共通API子フロー]
        E --> G
        F --> G
        G --> H[カスタムコネクタ]
    end

    H --> I[オンプレミスデータゲートウェイ]

    subgraph OnPremise
        I --> J[C# API Gateway]
        J --> K[ERP API]
        J --> L[勤怠API]
        J --> M[社内DB]
        J --> N[その他社内システム]
    end
```

### 2.1 設計方針

業務部門の親フローでは標準コネクタを使用し、Premium機能を情報システム部門が管理する共通子フローに集約する。

オンプレミス環境にはC#による共通API Gatewayを配置し、各業務システムへの接続処理を一元管理する。

## 3. ライセンス設計

### 3.1 基本方針

共通API子フローにPower Automate Processライセンスを直接割り当てる構成を第一候補とする。

| 対象                           | ライセンス方針                |
| ------------------------------ | ----------------------------- |
| 業務部門ユーザー               | Microsoft 365 E3              |
| 業務部門の親フロー             | Microsoft 365付帯利用権の範囲 |
| 共通API子フロー                | Power Automate Process        |
| カスタムコネクタ               | 共通子フローで利用            |
| オンプレミスデータゲートウェイ | 共通接続基盤として利用        |
| C# API Gateway                 | Power Automateライセンス不要  |

### 3.2 PremiumとProcessの比較

| 項目                         | Premium                        | Process                        |
| ---------------------------- | ------------------------------ | ------------------------------ |
| 契約単位                     | ユーザー                       | プロセス                       |
| Premiumコネクタ              | 利用可能                       | 利用可能                       |
| カスタムコネクタ             | 利用可能                       | 利用可能                       |
| オンプレミス接続             | 利用可能                       | 利用可能                       |
| 複数ユーザーによる手動実行   | 原則として個別ライセンスが必要 | ライセンス済みフローで対応可能 |
| 共通子フローへの直接割り当て | 不可                           | 可能                           |
| 1日あたりの要求割当          | 40,000                         | 250,000                        |

要求割当や利用条件については、契約時点の最新の公式情報を確認する。

### 3.3 子フローへのライセンス割り当てに関する公式エビデンス

Microsoft公式のPower AutomateライセンスFAQでは、Premiumコネクタを使用する子フローを、Premiumコネクタを使用しない複数の親フローから呼び出す構成について説明されている。

**公式FAQの趣旨**

Premiumコネクタを使用する子フローにProcessライセンスを直接割り当てることができる。

ライセンス済みの子フローを呼び出すことのみを理由として、親フローに追加のProcessライセンスを割り当てる必要はない。

この仕組みを利用することで、Premium機能を共通子フローに集約する構成を検討できる。

#### 公式エビデンスURL

- [Microsoft公式：Power AutomateライセンスFAQ（英語）](https://learn.microsoft.com/en-us/power-platform/admin/power-automate-licensing/faqs)
- [Microsoft公式：Power AutomateライセンスFAQ（日本語）](https://learn.microsoft.com/ja-jp/power-platform/admin/power-automate-licensing/faqs)
- [Microsoft公式：子フローのライセンスに関する該当箇所](https://learn.microsoft.com/en-us/power-platform/admin/power-automate-licensing/faqs#:~:text=I%20have%20a%20child%20flow)
- [Microsoft公式：必要なProcessライセンス数](https://learn.microsoft.com/en-us/power-platform/admin/power-automate-licensing/faqs#how-many-power-automate-process-licenses-do-i-need)
- [Microsoft公式：子フローの作成方法](https://learn.microsoft.com/ja-jp/power-automate/create-child-flows)
- [Microsoft公式：Power Automateの価格](https://www.microsoft.com/ja-jp/power-platform/products/power-automate/pricing)

### 3.4 ライセンス構成図

```mermaid
flowchart TD
    A["経理部門<br/>Microsoft 365 E3"] --> D
    B["製造部門<br/>Microsoft 365 E3"] --> E
    C["総務部門<br/>Microsoft 365 E3"] --> F

    D["親フローA<br/>標準コネクタ"] --> G
    E["親フローB<br/>標準コネクタ"] --> G
    F["親フローC<br/>標準コネクタ"] --> G

    G["共通子フロー<br/>Processライセンス"] --> H
    H[カスタムコネクタ] --> I
    I[オンプレミスデータゲートウェイ] --> J
    J[C# API Gateway]

    style G fill:#dbeafe,stroke:#2563eb
```

### 3.5 ライセンス上の未確定事項

子フローへのProcessライセンスの直接割り当てと、複数の独立した業務プロセスを単一ライセンスで運用することは、別の論点として扱う。

MicrosoftまたはCSP契約代理店に以下の事項を確認する。

- 全社共通API子フローへのProcessライセンス集約可否
- 異なる業務部門からの呼び出し条件
- 異なる業務プロセスからの呼び出し条件
- 多重化（Multiplexing）への該当有無
- 必要なProcessライセンス契約数
- サービスアカウントの利用条件
- Microsoft 365 E3ユーザーによる親フローの作成・実行条件
- Power Platformリクエスト上限

単一のProcessライセンスで全社のAPI連携をカバーできることは、現時点では確定事項としない。

## 4. C# API Gateway設計

### 4.1 技術スタック

| 項目           | 採用候補                         |
| -------------- | -------------------------------- |
| 言語           | C#                               |
| フレームワーク | ASP.NET Core                     |
| API実装        | Minimal API                      |
| 設計パターン   | Handlerパターン                  |
| データ形式     | JSON                             |
| API仕様管理    | OpenAPI                          |
| 認証           | ゲートウェイ対応の認証方式を選定 |
| ログ           | Serilog                          |
| 配置先         | オンプレミスサーバー             |

### 4.2 共通エンドポイント

Power Automateからは単一のエンドポイントを呼び出す。

```http
POST /api/v1/execute
Content-Type: application/json
```

処理の種類はoperationパラメータで指定する。

### 4.3 リクエスト仕様

```json
{
  "requestId": "REQ-0001",
  "operation": "employee.get",
  "payload": {
    "employeeId": "10001"
  }
}
```

| パラメータ | 型     | 内容                 |
| ---------- | ------ | -------------------- |
| requestId  | string | リクエスト識別子     |
| operation  | string | 実行する処理名       |
| payload    | object | 処理固有の入力データ |

### 4.4 レスポンス仕様

正常時：

```json
{
  "requestId": "REQ-0001",
  "success": true,
  "data": {
    "employeeId": "10001",
    "department": "製造部"
  }
}
```

異常時の設計例：

```json
{
  "requestId": "REQ-0001",
  "success": false,
  "error": {
    "code": "INVALID_OPERATION",
    "message": "指定された処理は存在しません"
  }
}
```

### 4.5 Operation一覧

| Operation         | 処理内容       |
| ----------------- | -------------- |
| employee.get      | 社員情報取得   |
| attendance.create | 勤怠データ登録 |
| inventory.get     | 在庫照会       |
| purchase.create   | 購買データ登録 |
| accounting.create | 会計データ登録 |

Operationは許可リスト方式で管理する。

任意のURLやSQLを指定して実行できる仕組みにはしない。

## 5. C#実装例

### 5.1 ディレクトリ構成

```text
ApiGateway/
├── Program.cs
├── Contracts/
│   └── ApiRequest.cs
├── Handlers/
│   ├── IApiHandler.cs
│   ├── EmployeeGetHandler.cs
│   └── AttendanceCreateHandler.cs
├── Services/
├── Infrastructure/
├── Middleware/
└── appsettings.json
```

### 5.2 リクエストモデル

```csharp
using System.Text.Json;

public record ApiRequest(
    string RequestId,
    string Operation,
    JsonElement Payload
);
```

### 5.3 Handlerインターフェース

```csharp
using System.Text.Json;

public interface IApiHandler
{
    string Operation { get; }

    Task<object> ExecuteAsync(
        JsonElement payload,
        CancellationToken ct);
}
```

### 5.4 社員情報取得Handler

```csharp
using System.Text.Json;

public class EmployeeGetHandler : IApiHandler
{
    public string Operation => "employee.get";

    public Task<object> ExecuteAsync(
        JsonElement payload,
        CancellationToken ct)
    {
        var employeeId = payload
            .GetProperty("employeeId")
            .GetString();

        // 実際には社内APIまたはDBから取得する
        return Task.FromResult<object>(new
        {
            employeeId,
            department = "製造部"
        });
    }
}
```

### 5.5 勤怠登録Handler

```csharp
using System.Text.Json;

public class AttendanceCreateHandler : IApiHandler
{
    public string Operation => "attendance.create";

    public Task<object> ExecuteAsync(
        JsonElement payload,
        CancellationToken ct)
    {
        var employeeId = payload
            .GetProperty("employeeId")
            .GetString();

        // 実際には勤怠APIへの登録処理を実装する
        // 以下はモックレスポンス
        return Task.FromResult<object>(new
        {
            employeeId,
            status = "mock"
        });
    }
}
```

### 5.6 共通エンドポイント

Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<
    IApiHandler, EmployeeGetHandler>();

builder.Services.AddScoped<
    IApiHandler, AttendanceCreateHandler>();

var app = builder.Build();

app.MapPost("/api/v1/execute", async (
    ApiRequest request,
    IEnumerable<IApiHandler> handlers,
    CancellationToken ct) =>
{
    var handler = handlers.FirstOrDefault(
        h => h.Operation == request.Operation);

    if (handler is null)
    {
        return Results.BadRequest(new
        {
            request.RequestId,
            success = false,
            error = new
            {
                code = "INVALID_OPERATION",
                message = "Unknown operation"
            }
        });
    }

    var result = await handler.ExecuteAsync(
        request.Payload, ct);

    return Results.Ok(new
    {
        request.RequestId,
        success = true,
        data = result
    });
});

app.Run();
```

### 5.7 API追加時の対応

新しい業務APIを追加する場合は、以下の対応を行う。

1. Operation名を定義する。
2. Handlerクラスを作成する。
3. DIコンテナに登録する。
4. Operation単位のアクセス権限を設定する。
5. テストを実施する。
6. API仕様書を更新する。

共通リクエスト形式が維持される限り、カスタムコネクタおよび共通子フローのインターフェース変更は原則不要とする。

## 6. Power Automate側の実装

### 6.1 親フロー

業務部門が作成・管理する。

1. SharePointへの登録または手動操作を検知する。
2. Operation名を指定する。
3. リクエストJSONを生成する。
4. 共通API子フローを呼び出す。
5. レスポンスを取得する。
6. 後続の業務処理を実行する。

親フローでは標準コネクタのみを使用する方針とする。

### 6.2 共通API子フロー

情報システム部門が作成・管理する。

1. 親フローからリクエストを受信する。
2. カスタムコネクタを実行する。
3. オンプレミスデータゲートウェイを経由する。
4. C# API Gatewayを呼び出す。
5. API実行結果を取得する。
6. 親フローへレスポンスを返却する。

### 6.3 子フローの実装条件

- 親フローと子フローを同じソリューションに配置する。
- Dataverseを備えたPower Platform環境を準備する。
- 子フローには手動トリガーを設定する。
- 親フローではRun a Child Flowアクションを使用する。
- 子フローの接続および接続参照を適切に設定する。
- 子フローにProcessライセンスを割り当てる。

### 6.4 処理シーケンス

```mermaid
sequenceDiagram
    participant U as 業務部門
    participant P as 親フロー
    participant C as 共通子フロー
    participant G as データゲートウェイ
    participant A as C# API Gateway
    participant S as 社内システム

    U->>P: 業務処理実行
    P->>C: Operation・Payload
    C->>G: カスタムコネクタ実行
    G->>A: POST /api/v1/execute
    A->>A: 認証・認可・Handler選択
    A->>S: 業務API実行
    S-->>A: 処理結果
    A-->>G: JSONレスポンス
    G-->>C: 処理結果
    C-->>P: レスポンス返却
    P-->>U: 処理完了
```

## 7. セキュリティ・運用要件

### 7.1 セキュリティ

- API認証
- Operation単位のアクセス制御
- 最小権限の原則
- 入力値のバリデーション
- HTTPS通信
- 機密情報のマスキング
- 任意URLへのアクセス禁止
- 認証情報の安全な管理
- Power PlatformのDLPポリシー設定

共通子フローが単一の接続情報を利用する場合、API側から見える実行主体が共通アカウントになる可能性がある。

業務部門や実行者単位の認可を行う場合は、信頼できる実行者情報の取得・検証方法を別途設計する。親フローから渡されたユーザーIDのみを信用しない。

### 7.2 運用

- 実行ログ・監査ログ
- リクエストIDによるトレース
- 二重登録防止（冪等性）
- タイムアウト制御
- リトライ制御
- 障害通知
- APIバージョン管理
- ゲートウェイの稼働監視
- ライセンス使用量・リクエスト数の監視

### 7.3 ログ管理項目

| 項目       | 内容             |
| ---------- | ---------------- |
| RequestId  | リクエスト識別子 |
| Operation  | 実行処理         |
| Caller     | 検証済み実行主体 |
| StartedAt  | 処理開始日時     |
| FinishedAt | 処理終了日時     |
| Duration   | 処理時間         |
| Status     | 成功・失敗       |
| ErrorCode  | エラーコード     |

## 8. 管理責任の分離

| 管理対象           | 担当                       |
| ------------------ | -------------------------- |
| 業務フロー         | 各業務部門                 |
| 共通API子フロー    | 情報システム部門           |
| Power Platform環境 | 情報システム部門           |
| カスタムコネクタ   | 情報システム部門           |
| データゲートウェイ | 情報システム部門           |
| API Gateway        | 情報システム部門           |
| Operation利用権限  | 情報システム部門・業務部門 |
| 業務データ         | 各データオーナー           |
| ライセンス管理     | 情報システム部門           |

## 9. PoC実施計画

### Phase 1：ライセンス確認

- [ ] Microsoft公式FAQの最新記載確認
- [ ] CSP契約代理店への構成提示
- [ ] 必要なProcessライセンス数の確認
- [ ] 多重化への該当有無の確認
- [ ] Dataverse環境の利用条件確認

### Phase 2：接続検証

- [ ] ASP.NET Core APIの構築
- [ ] オンプレミスデータゲートウェイのインストール
- [ ] カスタムコネクタの作成
- [ ] API接続・JSON送受信の検証
- [ ] 認証方式の検証

### Phase 3：フロー検証

- [ ] ソリューションの作成
- [ ] 共通子フローの作成
- [ ] Processライセンスの割り当て
- [ ] 複数の親フローの作成
- [ ] Premium未付与ユーザーによる実行検証
- [ ] 自動実行・手動実行の検証
- [ ] 複数Operationの呼び出し検証

### Phase 4：本番運用検証

- [ ] 認証・認可の実装
- [ ] 監査ログの実装
- [ ] 冪等性の実装
- [ ] エラー処理の実装
- [ ] 負荷試験
- [ ] 障害試験
- [ ] 運用手順書の作成

## 10. Microsoft・CSP代理店への確認内容

### 問い合わせ文案

当社ではMicrosoft 365 E3を利用しています。

各業務部門が標準コネクタのみを使用したPower Automateの親フローを作成し、情報システム部門が管理する共通子フローを呼び出す構成を検討しています。

共通子フローにはPower Automate Processライセンスを直接割り当て、カスタムコネクタおよびオンプレミスデータゲートウェイを経由して、社内の共通API Gatewayを呼び出します。

API Gatewayでは、勤怠、ERP、購買、会計などの異なる業務システムへの接続処理を振り分けます。

以下について、ライセンス上の適合性をご確認ください。

1. 業務部門の利用者にPremiumライセンスを個別付与せずに運用できるか。
2. 共通子フローに単一のProcessライセンスを割り当て、複数の親フローから利用できるか。
3. 異なる業務部門・業務プロセスから共通子フローを利用する場合、追加のProcessライセンスが必要か。
4. 本構成が多重化（Multiplexing）の禁止事項に該当しないか。
5. 本構成に必要なDataverse環境および作成者・管理者のライセンス条件は何か。

## 11. 期待される効果

### コスト

- 社員数に比例したPremiumライセンス費用の増加抑制
- カスタムコネクタ管理工数の削減
- API連携開発工数の削減

### 開発

- 共通インターフェースによるAPI連携
- Handler追加による機能拡張
- 業務フローと社内システムの疎結合化
- 接続処理の再利用

### ガバナンス

- オンプレミス接続経路の統一
- APIアクセス権限の一元管理
- 監査ログの一元管理
- 業務部門と情報システム部門の責任分離

## 12. 注意事項・未確定事項

- 全社共通API子フローを単一のProcessライセンスで運用できるかは未確定である。
- 技術的に実行可能であることと、ライセンス上認められることは別である。
- Microsoft公式FAQの引用趣旨およびリンクは、本番導入前に最新版を再確認する。
- C#の実装例はPoC向けのサンプルである。
- 認証・認可・例外処理・冪等性は未実装である。
- 社員情報取得および勤怠登録処理はモック実装である。
- コードのコンパイルおよび動作検証は未実施である。
- ASP.NET Core Minimal APIとHandlerパターンは現時点での採用候補である。

## 13. 結論

Power AutomateのPremium機能を共通子フローに集約し、オンプレミス環境のC# API Gatewayを通じて各業務システムと連携する。

業務部門は標準コネクタを中心に業務フローを構築し、情報システム部門は共通接続基盤の管理に専念する。

Processライセンスの集約が認められる場合、ライセンス費用を抑制しながら、全社的な業務自動化基盤を構築できる。

まずはMicrosoftまたはCSP契約代理店へのライセンス確認を優先し、その回答に基づいてPoCを実施する。

### 3.6 段階的なライセンス導入方針

初期導入時は利用者および対象業務が限定されるため、Power Automate Premiumライセンスを採用する。

利用者数や対象業務が増加した段階で、共通API子フローへのPower Automate Processライセンスの割り当てを検討する。

初期段階からProcessライセンスへの移行を想定したシステム構成とすることで、将来的な改修コストを最小限に抑える。

#### Phase 1：小規模導入

- 必要なユーザーにのみPremiumライセンスを付与する。
- 親フローの実行方式に応じて必要なライセンスを付与する。
- 共通API子フローを構築する。
- カスタムコネクタを共通化する。
- オンプレミスデータゲートウェイを構築する。
- C# API Gatewayを構築する。
- ソリューションおよび接続参照を利用する。

#### Phase 2：利用部門の拡大

- Premiumライセンスの必要数を把握する。
- 業務部門ごとの利用状況を把握する。
- API実行回数を監視する。
- 対象業務プロセス数を把握する。
- Processライセンスへの移行による費用対効果を評価する。

#### Phase 3：Processライセンスへの移行

- Processライセンスを購入する。
- 対象のPower Platform環境に容量を割り当てる。
- 共通API子フローにProcessライセンスを割り当てる。
- Microsoft 365 E3のみのユーザーによる実行を検証する。
- 不要となったPremiumライセンスを整理する。

### 3.7 ライセンス費用比較

以下はPremium月額2,248円、Process月額22,488円を前提とした税別参考試算である。

| Premium契約数 | Premium月額 | Premium年額 | Process年額（1契約） |
| ------------: | ----------: | ----------: | -------------------: |
|             1 |     2,248円 |    26,976円 |            269,856円 |
|             3 |     6,744円 |    80,928円 |            269,856円 |
|             5 |    11,240円 |   134,880円 |            269,856円 |
|            10 |    22,480円 |   269,760円 |            269,856円 |
|            20 |    44,960円 |   539,520円 |            269,856円 |
|            30 |    67,440円 |   809,280円 |            269,856円 |
|            50 |   112,400円 | 1,348,800円 |            269,856円 |

Processライセンス1契約で対象業務をカバーできる場合、Premiumライセンスが10契約程度必要となる段階を移行検討の目安とする。

ただし、自動実行フローでは原則として所有者のライセンスが適用されるため、利用者数と必要なPremiumライセンス数は必ずしも一致しない。

実際の契約価格についてはCSP契約代理店に確認する。

### 3.8 移行前後の構成比較

| 項目                | 初期導入                               | 全社展開              |
| ------------------- | -------------------------------------- | --------------------- |
| ライセンス          | Premium                                | Process               |
| 利用者              | 情シス・一部業務部門                   | 全業務部門            |
| 親フロー            | 実行方式に応じたPremium付与            | 原則E3の利用範囲      |
| 共通子フロー        | 親フローのライセンスコンテキストを継承 | Processを直接割り当て |
| カスタムコネクタ    | 共通                                   | 変更なし              |
| データゲートウェイ  | 共通                                   | 変更なし              |
| C# API Gateway      | 共通                                   | 変更なし              |
| APIインターフェース | 共通                                   | 変更なし              |

### 3.9 ライセンス移行を考慮した設計原則

ライセンス体系とシステムアーキテクチャを可能な限り分離する。

初期段階から以下の構成を採用する。

- ソリューションによるフロー管理
- 接続参照による接続情報管理
- 共通API子フローによるPremium機能の集約
- C# API GatewayによるAPI処理の集約
- Operation単位のアクセス制御
- 実行回数および利用状況の監視

ライセンス移行時は、原則として共通子フローへのライセンス割り当て変更を中心とし、C# API Gatewayや業務フローの改修を最小限に抑える。

### 3.10 公式エビデンス

- [Microsoft公式：Power AutomateライセンスFAQ](https://learn.microsoft.com/ja-jp/power-platform/admin/power-automate-licensing/faqs)
- [Microsoft公式：Power Automateライセンスの種類](https://learn.microsoft.com/ja-jp/power-platform/admin/power-automate-licensing/types)
- [Microsoft公式：子フローの作成方法](https://learn.microsoft.com/ja-jp/power-automate/create-child-flows)
- [Microsoft公式：Power Automate価格表](https://www.microsoft.com/ja-jp/power-platform/products/power-automate/pricing/)

### 3.11 注意事項

- 全社の異なる業務プロセスを単一のProcessライセンスでカバーできるかは未確定とする。
- PremiumからProcessへの移行は、利用者数だけでなく、実行方式、必要ライセンス数、処理量、業務プロセス数を考慮して判断する。
- ライセンス移行後も必要に応じて作成者・管理者のPremiumライセンスを維持する。
- 多重化に関するライセンス規定を遵守する。
- 本番導入前にMicrosoftまたはCSP契約代理店へ確認する。
