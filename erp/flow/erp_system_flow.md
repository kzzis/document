# 製造業向けERP システムフロー

本資料は、国内工場を中心に、国内購買・外注および海外生産拠点からの輸入を含むERPの業務とデータの流れを整理した汎用モデルである。全体像から個別業務、共通データ、会計・外部連携の順に説明する。

## 配色・表記ルール

| 色 | 業務領域 |
| --- | --- |
| 青 | 販売管理 |
| 緑 | 生産管理 |
| 黄 | 購買・外注管理 |
| 橙 | 輸入管理 |
| 水色 | 在庫管理 |
| ピンク | 原価管理 |
| 紫 | 会計管理 |
| 薄いグレー | マスター・共通情報 |
| 濃いグレー | 社外関係者・外部システム |

実線は主な業務処理・データ連携、破線は参照情報や補助的な連携を示す。矢印は必ずしも物理的な物流や厳密な処理順序を示すものではない。

## 1. ERP全体システムフロー

顧客から内内示・内示・確定受注を受領し、需要情報管理・内示消込を経て生産・調達計画を立案する。確定受注から出荷要求を連携し、調達計画は内製・国内購入・国内外注・海外輸入へ展開する。部品は社内製造に使用し、輸入完成品は製品在庫に直接入庫する。出荷から請求・入金までの販売処理と、仕入から支払までの購買処理を会計に連携する。

```mermaid
flowchart TD
    subgraph Order["受注・需要管理"]
        direction TB
        A[顧客] -->|内内示・内示・確定受注| B[受注管理]
        B --> B1[内内示]
        B --> B2[内示]
        B --> B3[確定受注]
        B1 --> B4[需要情報管理・内示消込]
        B2 --> B4
        B3 --> B4
    end

    B4 --> C[生産・調達計画]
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

    %% 参照情報・フィードバック
    D -.-|在庫参照| L
    D -.-|在庫参照| O
    B3 -. 出荷要求 .-> P

    %% 配色定義
    classDef sales fill:#dbeafe,stroke:#60a5fa,color:#1e3a8a
    classDef production fill:#dcfce7,stroke:#86efac,color:#166534
    classDef purchase fill:#fef3c7,stroke:#fbbf24,color:#92400e
    classDef import fill:#ffedd5,stroke:#fb923c,color:#9a3412
    classDef inventory fill:#cffafe,stroke:#22d3ee,color:#155e75
    classDef cost fill:#fce7f3,stroke:#f472b6,color:#831843
    classDef accounting fill:#ede9fe,stroke:#a78bfa,color:#5b21b6
    classDef external fill:#64748b,stroke:#475569,color:#ffffff
    class B,B1,B2,B3,B4,P,Q,R,S sales
    class C,D,E,H,M,N production
    class F,G,K purchase
    class X1,X2,X4,X5 import
    class L,O inventory
    class V cost
    class T,U,W,Z accounting
    class A,I,J,X3 external

    style Order fill:transparent,stroke:#60a5fa,stroke-width:1px
```

在庫が充足している場合は新規製造・調達を行わず出荷できる。図は不足分の調達を中心に表現している。

## 2. 受注・需要管理から製造指示まで

顧客から内内示・内示・確定受注を受注管理で受領し、需要情報として管理する。需要情報に基づいて計画を段階的に更新する。確定受注と予測の重複を防ぐため、顧客・品目・対象期間などのルールに従って内示を消し込む。

```mermaid
flowchart TD
    A[顧客] -->|内内示・内示・確定受注| A1

    subgraph Sales[販売管理]
        A1[受注管理]
        A1 --> B[内内示]
        A1 --> C[内示]
        A1 --> D[確定受注]
        E[需要情報管理・内示消込]
        B --> E
        C --> E
        D --> E
    end

    E --> F

    subgraph Planning[生産計画]
        F[中長期生産計画]
        G[月次生産計画]
        H[週次・日次生産計画]
        I[基準生産計画・MPS]
        F --> G --> H --> I
    end

    I --> J

    subgraph MRP[所要量展開]
        J[BOM展開]
        K[総所要量計算]
        L[正味所要量計算]
        M[調達数量・日程計算]
        J --> K --> L --> M
    end

    N[(BOM・品目マスター)] -.-> J
    O[(在庫・入荷予定・仕掛情報)] -.-> L
    P[(リードタイム・ロットサイズ)] -.-> M

    M --> Q{調達区分}

    Q -->|内製| R[製造予定オーダー]
    Q -->|国内購入| S[購買要求]
    Q -->|国内外注| T[外注要求]
    Q -->|海外部品| U[部品輸入要求]
    Q -->|海外完成品| U2[完成品輸入要求]

    subgraph Execution[製造指示]
        R --> V[負荷・能力調整]
        V --> W[製造オーダー確定]
        W --> X[製造指示]
    end

    V -. 能力不足時は計画見直し .-> I

    classDef sales fill:#dbeafe,stroke:#60a5fa,color:#1e3a8a
    classDef production fill:#dcfce7,stroke:#86efac,color:#166534
    classDef purchase fill:#fef3c7,stroke:#fbbf24,color:#92400e
    classDef import fill:#ffedd5,stroke:#fb923c,color:#9a3412
    classDef master fill:#f1f5f9,stroke:#94a3b8,color:#334155
    classDef external fill:#64748b,stroke:#475569,color:#ffffff
    class A1,B,C,D,E sales
    class F,G,H,I,J,K,L,M,Q,R,V,W,X production
    class S,T purchase
    class U,U2 import
    class N,O,P master
    class A external
```

| 需要情報 | 主な用途 |
| --- | --- |
| 内内示 | 中長期の能力・人員・設備計画 |
| 内示 | 月次計画・先行材料手配 |
| 確定受注 | 納期・数量の確定、週次・日次計画 |

MPS（基準生産計画）をもとにBOM、在庫、入荷予定、リードタイムを参照し、不足数量と調達日程を算出する。内製予定は能力調整を経て製造指示に変換する。実際のMRPは品目階層ごとに正味所要量計算とBOM展開を繰り返す。計画期間や確定前の手配可否は顧客・品目ごとに定義する。

実線は業務処理の流れ、点線は参照データや計画へのフィードバックを示す。図では生産計画を直列に表現しているが、実運用では需要の変更に応じて各期間の計画を直接更新する場合もある。

## 3. 調達区分別の業務フロー

調達区分に応じて発注先と受入先を切り替える。外注では必要に応じて材料を支給し、輸入では輸送・通関を管理する。

```mermaid
flowchart TD
    A[所要量計算・MRP] --> B{調達区分}
    B -->|内製| C[製造指示・社内製造]
    B -->|国内購入| D[購買発注]
    B -->|国内外注| E[外注発注・必要に応じ材料支給]
    B -->|海外部品| F[部品輸入発注]
    B -->|海外完成品| G[完成品輸入発注]
    D --> H[国内仕入先]
    E --> I[外注メーカー]
    F --> J[海外生産拠点]
    G --> J
    H --> K[受入・検収]
    I --> K
    J --> L[輸送・通関・輸入受入]
    K --> M[材料・部品在庫]
    L -->|部品| M
    L -->|完成品| N[製品在庫]
    M -->|材料払出| C
    C -->|完成入庫| N

    classDef production fill:#dcfce7,stroke:#86efac,color:#166534
    classDef purchase fill:#fef3c7,stroke:#fbbf24,color:#92400e
    classDef import fill:#ffedd5,stroke:#fb923c,color:#9a3412
    classDef external fill:#64748b,stroke:#475569,color:#ffffff
    classDef inventory fill:#cffafe,stroke:#22d3ee,color:#155e75
    class A,B,C production
    class D,E,K purchase
    class F,G,L import
    class H,I,J external
    class M,N inventory
```

| 調達区分 | 管理上のポイント |
| --- | --- |
| 内製 | 製造指示、材料消費、完成実績 |
| 国内購入 | 発注残、納期、受入検収 |
| 国内外注 | 外注発注、支給品在庫、加工費 |
| 海外部品 | 輸送中在庫、通関、輸入諸掛 |
| 海外完成品 | 製品への直接入庫、輸入取得原価 |

## 4. マスターデータと業務機能の関連

共通マスターは各業務の処理条件を定義する。品目やBOMの整合性、更新責任、適用開始日を明確にすることが重要である。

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

    classDef master fill:#f1f5f9,stroke:#94a3b8,color:#334155
    classDef sales fill:#dbeafe,stroke:#60a5fa,color:#1e3a8a
    classDef production fill:#dcfce7,stroke:#86efac,color:#166534
    classDef purchase fill:#fef3c7,stroke:#fbbf24,color:#92400e
    classDef inventory fill:#cffafe,stroke:#22d3ee,color:#155e75
    classDef cost fill:#fce7f3,stroke:#f472b6,color:#831843
    classDef accounting fill:#ede9fe,stroke:#a78bfa,color:#5b21b6
    class M1,M2,M3,M4,M5,M6,M7,M8,M9 master
    class S sales
    class P production
    class B purchase
    class I inventory
    class C cost
    class A accounting
```

## 5. 業務データと原価・会計の連携

材料費・労務費・製造経費・外注加工費・輸入諸掛を原価計算に反映する。入荷・材料払出・生産実績・出荷などの業務イベントを原価計算や会計仕訳へ連携し、財務報告につなげる。仕訳の発生条件は会計方針とERP設定に依存する。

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

    T1 --> J[仕訳生成・会計連携]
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

    classDef purchase fill:#fef3c7,stroke:#fbbf24,color:#92400e
    classDef inventory fill:#cffafe,stroke:#22d3ee,color:#155e75
    classDef production fill:#dcfce7,stroke:#86efac,color:#166534
    classDef sales fill:#dbeafe,stroke:#60a5fa,color:#1e3a8a
    classDef accounting fill:#ede9fe,stroke:#a78bfa,color:#5b21b6
    class T1 purchase
    class T2,T8 inventory
    class T3,T4 production
    class T5 sales
    class T6,T7,J,GL,TB,PL,BS,CF accounting
```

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

上表は簡略化した仕訳例であり、入荷と債務計上のタイミングが異なる場合や、標準原価差異などは別途定義する。

## 6. 外部システムとの連携

ERPを業務データの中核として、顧客EDI、設計、製造実行、倉庫、品質、人事、銀行、分析システムなどと連携する。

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

    classDef sales fill:#dbeafe,stroke:#60a5fa,color:#1e3a8a
    classDef production fill:#dcfce7,stroke:#86efac,color:#166534
    classDef purchase fill:#fef3c7,stroke:#fbbf24,color:#92400e
    classDef inventory fill:#cffafe,stroke:#22d3ee,color:#155e75
    classDef cost fill:#fce7f3,stroke:#f472b6,color:#831843
    classDef accounting fill:#ede9fe,stroke:#a78bfa,color:#5b21b6
    classDef master fill:#f1f5f9,stroke:#94a3b8,color:#334155
    classDef external fill:#64748b,stroke:#475569,color:#ffffff
    class S sales
    class P production
    class B purchase
    class I inventory
    class C cost
    class A accounting
    class DB master
    class EDI,CRM,PLM,MES,WMS,QMS,HR,WF,BANK,DWH,BI external
```

MES・WMS・QMS等は外部システムとして仮置きしており、実際の導入範囲や連携方式は製品選定・要件定義で決定する。

## 7. ERPの主要業務プロセス

部門別の機能だけでなく、業務横断プロセスで責任範囲とデータの受け渡しを整理する。

| プロセス | 業務範囲 |
| --- | --- |
| O2C（Order to Cash） | 受注から入金まで |
| P2P（Procure to Pay） | 購買要求から支払まで |
| Plan to Produce | 生産計画から製品完成まで |
| R2R（Record to Report） | 取引記録から財務報告まで |
| D2P（Design to Produce） | 製品設計から生産まで |

## 8. 受注・在庫引当・出荷フロー

確定受注に対して出荷可能な製品在庫を確認し、充足する場合は製造を経由せず出荷する。不足する場合は既存の生産・調達計画や入荷予定を確認し、必要な不足分を計画に反映する。

```mermaid
flowchart TD
    A[顧客] --> B[受注管理]
    B --> C[確定受注]
    C --> D[出荷可能在庫確認]
    I[(製品在庫)] -.-|在庫参照| D
    D --> E{在庫充足判定}
    E -->|充足| F[在庫引当]
    E -->|不足| G[不足数量・納期確認]
    G --> H[生産・調達計画]
    H --> J[所要量計算・MRP]
    J --> K[製造・調達]
    K --> L[製品入庫]
    L --> F
    F --> M[出荷指示]
    M --> N[ピッキング・出庫]
    N --> O[出荷・納品]
    O --> P[売上計上]
    P --> Q[請求・売掛金管理]
    Q --> R[入金・消込]
    N -. 出庫実績 .-> S[原価管理]
    S --> T[会計管理]
    P --> T
    R --> T

    classDef sales fill:#dbeafe,stroke:#60a5fa,color:#1e3a8a
    classDef production fill:#dcfce7,stroke:#86efac,color:#166534
    classDef inventory fill:#cffafe,stroke:#22d3ee,color:#155e75
    classDef cost fill:#fce7f3,stroke:#f472b6,color:#831843
    classDef accounting fill:#ede9fe,stroke:#a78bfa,color:#5b21b6
    classDef external fill:#64748b,stroke:#475569,color:#ffffff
    class A external
    class B,C,M,O,P,Q,R sales
    class D,E,F,I,L,N inventory
    class G,H,J,K production
    class S cost
    class T accounting
```

| 処理 | 内容 |
| --- | --- |
| 出荷可能在庫確認 | 現在庫から引当済数量や出荷不可在庫などを除いて確認する |
| 在庫引当 | 対象受注に製品在庫を確保する |
| 不足数量・納期確認 | 既存の生産予定・入荷予定を確認し、必要な追加手配を判断する |
| 生産・調達計画 | 不足分を計画に反映し、内製・外注・輸入などで補充する |
| 出荷指示・出庫 | 引当済製品の出荷を指示し、出庫実績を登録する |
| 売上・請求・入金 | 売上計上から債権回収までを管理する |

※ 全量出荷を前提とした簡略モデル。部分引当・分納、納期回答、引当解除などは詳細フローで定義する。売上計上のタイミングは取引条件による。

## 前提・対象外

本資料は汎用モデルであり、特定ERPの仕様を示すものではない。工程外注の戻り先、完成品の国内外注、有償支給、返品・再加工、グループ会社間取引消去、個別の輸入会計処理などは詳細設計で扱う。統合DBは論理的な表現であり、物理構成を指定しない。
