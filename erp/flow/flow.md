一般的な**製造業向けERPのシステムフロー**を、販売管理・生産管理・購買管理・在庫管理・原価管理・会計管理の6領域に分けて整理します。

## **1. ERP全体システムフロー**

```mermaid
flowchart TD
    Customer[顧客] --> Sales

    subgraph Sales[販売管理]
        S1[需要予測・内示] --> S2[受注管理]
        S2 --> S3[出荷指示]
        S3 --> S4[売上計上]
    end

    subgraph Production[生産管理]
        P1[生産計画] --> P2[MRP・所要量計算]
        P2 --> P3[製造指図]
        P3 --> P4[生産実績]
    end

    subgraph Purchase[購買管理]
        B1[購買要求] --> B2[発注]
        B2 --> B3[入荷・検収]
        B3 --> B4[仕入計上]
    end

    subgraph Inventory[在庫管理]
        I1[原材料在庫]
        I2[仕掛品在庫]
        I3[製品在庫]
    end

    subgraph Cost[原価管理]
        C1[材料費]
        C2[労務費・経費]
        C3[製造原価計算]
        C1 --> C3
        C2 --> C3
    end

    subgraph Accounting[会計管理]
        A1[売掛金管理]
        A2[買掛金管理]
        A3[一般会計]
        A4[決算・財務諸表]
        A1 --> A3
        A2 --> A3
        A3 --> A4
    end

    S1 --> P1
    S2 --> P1
    P2 --> B1
    I1 -. 在庫情報 .-> P2
    I3 -. 在庫情報 .-> P2
    B2 --> Supplier[仕入先]
    Supplier --> B3
    B3 --> I1
    P3 -->|材料払出| I1
    I1 --> I2
    P4 -->|完成入庫| I3
    S3 -->|出庫| I3
    S4 --> A1
    B4 --> A2
    I1 --> C1
    P4 --> C2
    C3 --> A3
    Inventory -->|棚卸資産評価| A3

```

## **2. マスターデータの関連**

ERPでは各業務モジュールが共通のマスターデータを参照します。

```mermaid
flowchart LR
    subgraph Master[共通マスター]
        M1[品目マスター]
        M2[BOM・部品表]
        M3[工程・作業区マスター]
        M4[得意先マスター]
        M5[仕入先マスター]
        M6[倉庫マスター]
        M7[勘定科目マスター]
        M8[部門・原価センター]
        M9[単価マスター]
    end

    M1 --> S[販売管理]
    M1 --> P[生産管理]
    M1 --> B[購買管理]
    M1 --> I[在庫管理]
    M2 --> P
    M3 --> P
    M3 --> C[原価管理]
    M4 --> S
    M5 --> B
    M6 --> I
    M7 --> A[会計管理]
    M8 --> C
    M8 --> A
    M9 --> S
    M9 --> B
    M9 --> C

```

## **3. 業務データと会計データの連携**

```mermaid
flowchart LR
    subgraph Operation[業務トランザクション]
        T1[入荷・検収]
        T2[材料払出]
        T3[生産実績]
        T4[製品完成]
        T5[出荷・売上]
        T6[入金]
        T7[支払]
        T8[棚卸差異]
    end

    T1 --> J[自動仕訳生成]
    T2 --> J
    T3 --> J
    T4 --> J
    T5 --> J
    T6 --> J
    T7 --> J
    T8 --> J

    J --> GL[総勘定元帳]
    GL --> TB[試算表]
    TB --> PL[損益計算書]
    TB --> BS[貸借対照表]
    TB --> CF[キャッシュフロー計算書]

```

ERPの重要な特徴は、各部門の業務トランザクションが会計処理につながることです。

| 業務イベント       | 借方     | 貸方           |
| ------------------ | -------- | -------------- |
| 仕入検収・債務計上 | 原材料   | 買掛金         |
| 材料払出           | 仕掛品   | 原材料         |
| 加工費投入         | 仕掛品   | 加工費配賦勘定 |
| 製品完成           | 製品     | 仕掛品         |
| 売上計上           | 売掛金   | 売上高         |
| 売上原価計上       | 売上原価 | 製品           |
| 入金               | 預金     | 売掛金         |
| 支払               | 買掛金   | 預金           |

## **4. 外部システムを含めたERPシステム構成**

```mermaid
flowchart TD
    EDI[顧客EDI] -->|内示・受注| ERP
    CRM[CRM・SFA] <-->|顧客・販売情報| ERP
    PLM[PLM・PDM] -->|品目・BOM| ERP

    subgraph ERP[基幹システム ERP]
        S[販売管理]
        P[生産管理]
        B[購買管理]
        I[在庫管理]
        C[原価管理]
        A[会計管理]
        DB[(統合データベース)]

        S <--> DB
        P <--> DB
        B <--> DB
        I <--> DB
        C <--> DB
        A <--> DB
    end

    ERP -->|製造指図| MES[MES・製造実行システム]
    MES -->|生産実績・消費実績| ERP
    ERP <-->|入出庫指示・実績| WMS[WMS・倉庫管理]
    ERP <-->|検査指示・結果| QMS[品質管理システム]
    HR[人事・給与システム] -->|労務費| ERP
    ERP <-->|申請・承認情報| WF[ワークフロー]
    ERP <-->|入出金情報| BANK[銀行システム]
    ERP -->|業務・会計データ| DWH[(DWH)]
    DWH --> BI[BI・経営分析]

```

ERP導入のRFPやシステム化範囲の検討では、こちらのようなシステム間連携図も重要です。

## **5. ERPの主要業務プロセス**

グローバルERPでは、部門単位ではなく、以下のような業務横断プロセスで整理することも一般的です。

| プロセス                 | 業務範囲                 |
| ------------------------ | ------------------------ |
| O2C（Order to Cash）     | 受注から入金まで         |
| P2P（Procure to Pay）    | 購買要求から支払まで     |
| P2P（Plan to Produce）   | 生産計画から製品完成まで |
| R2R（Record to Report）  | 取引記録から財務報告まで |
| D2P（Design to Produce） | 製品設計から生産まで     |

ERP導入の要件定義では、この業務横断プロセスを軸に整理すると、部門間のデータ連携やデータオーナーシップも明確にしやすくなります。

なお、今回は製造業を前提とした汎用モデルです。MES・WMS・品質管理などは外部システムとして仮置きしており、実際のERP製品によって内包する機能や仕訳の発生タイミングは異なります。

```mermaid
flowchart TD
    A[生産計画] --> B[MRP・所要量計算]
    B --> C{調達区分}

    C -->|内製| D1[製造指図]
    D1 --> D2[社内製造]
    D2 --> D3[完成入庫]

    C -->|購入| E1[購買発注]
    E1 --> E2[仕入先納品]
    E2 --> E3[受入検収]

    C -->|外製| F1[外注発注]
    F1 --> F2[必要に応じて材料支給]
    F2 --> F3[外注メーカー製造・加工]
    F3 --> F4[受入検収]

    D3 --> G[在庫管理]
    E3 --> G
    F4 --> G

    G --> H[原価管理]
    H --> I[会計管理]

```

```mermaid
flowchart TD
    A[顧客] -->|内示・受注| B[受注管理]
    B --> C[生産・調達計画]
    C --> D[所要量計算・MRP]
    D --> E{調達区分}

    E -->|国内購入| F[購買発注]
    E -->|国内外注| G[外注発注]
    E -->|内製| H[製造指示]
    E -->|海外部品| X1[部品輸入発注]
    E -->|海外完成品| X2[完成品輸入発注]

    F --> I[仕入先メーカー]
    G -->|発注・材料支給| J[外注メーカー]

    X1 --> X3[海外生産拠点]
    X2 --> X3

    I -->|納入| K[受入・検収]
    J -->|納入| K

    X3 -->|海外出荷| X4[輸送・通関]
    X4 --> X5[輸入品受入・検収]

    K --> L[材料・部品在庫]
    X5 -->|輸入部品| L
    X5 -->|輸入完成品| O

    L --> M[社内製造]
    H --> M

    M --> N[生産実績・完成報告]
    N --> O[製品在庫]
    O --> P[出荷・納品]
    P --> Q[売上計上]
    Q --> R[請求・売掛金管理]
    R --> S[入金・消込]

    K --> T[仕入・買掛金管理]
    X5 --> T
    T --> U[支払・消込]

    K -. 購入費・外注費 .-> V[原価管理]
    X5 -. 輸入品取得原価 .-> V
    N -. 材料費・加工費 .-> V
    P -. 出庫実績 .-> V

    V --> W[会計管理]
    Q --> W
    T --> W
    S --> W
    U --> W
    W --> Z[月次・年次決算]

    classDef sales fill:#dbeafe,stroke:#60a5fa,color:#1e3a8a
    classDef production fill:#dcfce7,stroke:#86efac,color:#166534
    classDef purchase fill:#fef3c7,stroke:#fbbf24,color:#92400e
    classDef inventory fill:#f1f5f9,stroke:#94a3b8,color:#334155
    classDef accounting fill:#ede9fe,stroke:#a78bfa,color:#5b21b6
    classDef external fill:#64748b,stroke:#475569,color:#fff
    classDef import fill:#ffedd5,stroke:#fb923c,color:#9a3412

    class B,P,Q,R,S sales
    class C,D,E,H,M,N production
    class F,G,K purchase
    class L,O inventory
    class T,U,V,W,Z accounting
    class A,I,J,X3 external
    class X1,X2,X4,X5 import

```

## 受注生産計画フロー

```mermaid
flowchart TD
    A[顧客]

    subgraph Sales[販売管理]
        B[内内示]
        C[内示]
        D[確定受注]
        E[需要情報管理]
        B --> E
        C --> E
        D --> E
    end

    A --> B
    A --> C
    A --> D

    subgraph Planning[生産計画]
        F[中長期生産計画]
        G[月次生産計画]
        H[週次・日次生産計画]
        I[基準生産計画・MPS]
        F --> G --> H --> I
    end

    E --> F
    E --> G
    E --> H

    subgraph MRP[所要量展開]
        J[BOM展開]
        K[総所要量計算]
        L[正味所要量計算]
        M[調達数量・日程計算]
        J --> K --> L --> M
    end

    I --> J
    N[(BOM・品目マスター)] --> J
    O[(在庫・入荷予定・仕掛情報)] --> L
    P[(リードタイム・ロットサイズ)] --> M

    M --> Q{調達区分}

    Q -->|内製| R[製造予定オーダー]
    Q -->|国内購入| S[購買要求]
    Q -->|国内外注| T[外注要求]
    Q -->|海外部品・完成品| U[輸入調達要求]

    R --> V[負荷・能力調整]
    V --> W[製造オーダー確定]
    W --> X[製造指示]

    classDef sales fill:#dbeafe,stroke:#60a5fa,color:#1e3a8a
    classDef planning fill:#dcfce7,stroke:#86efac,color:#166534
    classDef mrp fill:#fef3c7,stroke:#fbbf24,color:#92400e
    classDef master fill:#f1f5f9,stroke:#94a3b8,color:#334155
    classDef execution fill:#ede9fe,stroke:#a78bfa,color:#5b21b6

    class B,C,D,E sales
    class F,G,H,I planning
    class J,K,L,M,Q mrp
    class N,O,P master
    class R,S,T,U,V,W,X execution

```
