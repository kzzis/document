# C# 共通アーキテクチャテスト基盤 仕様書

- バージョン: 1.0（導入案）
- 対象: ASP.NET Core / 3レイヤーアーキテクチャ
- 採用技術: ArchUnitNET、xUnit、Roslyn Analyzers、EditorConfig、GitHub Actions

## 1. 目的

設計規約を実行可能なテストとして管理し、人間・AIによる実装の双方に適用する。新規クラスの追加ごとにアーキテクチャテストを記述する必要がない共通基盤を構築する。違反時はCIを失敗させ、原則としてマージを禁止する。

## 2. スコープ

依存方向、レイヤー飛び越し、具象クラスへの依存、循環依存、DBアクセス、命名規則、検査対象漏れを検証する。業務ロジックの正当性、DB正規化、動的SQLの安全性、実行時の挙動は別途検証する。

## 3. アーキテクチャ

```mermaid
flowchart TD
    C[Controller] --> IS[IService]
    S[Service] -. implements .-> IS
    S --> IR[IRepository]
    R[Repository] -. implements .-> IR
    R --> DB[(Database)]
    ROOT[Composition Root] -. DI登録 .-> S
    ROOT -. DI登録 .-> R
```

矢印は静的依存または実装関係を示す。実行時にはDIでインターフェースと実装を結び付ける。

| 依存元 | Controller | Service契約 | Service実装 | Repository契約 | Repository実装 | DBアクセスAPI |
|---|---|---|---|---|---|---|
| Controller | 同層規則 | 許可 | 禁止 | 禁止 | 禁止 | 禁止 |
| Service実装 | 禁止 | 許可 | 禁止※ | 許可 | 禁止 | 禁止 |
| Repository実装 | 禁止 | 禁止 | 禁止 | 許可 | 禁止※ | 許可 |

※ 自身の型への参照や同層の補助型は別分類とし、他のService/Repository具象実装への直接依存を禁止する。DTO、契約、共通型は独立した分類とする。Composition Rootとマイグレーションは明示的な例外とする。

## 4. プロジェクト構成

```text
src/
  MyApp.Api/                 # Controllers, Program.cs
  MyApp.Services/            # Interfaces, Implementations
  MyApp.Repositories/        # Interfaces, Implementations, Persistence
  MyApp.Contracts/           # DTO等の共有契約
  MyApp.Bootstrap/           # DI登録（必要に応じて分離）
tests/
  MyApp.ArchitectureTests/
    ArchitectureFixture.cs
    ArchitectureProfile.cs
    LayerDependencyTests.cs
    InterfaceDependencyTests.cs
    CircularDependencyTests.cs
    DatabaseAccessTests.cs
    NamingConventionTests.cs
    CoverageTests.cs
    DependencyInjectionTests.cs
  MyApp.UnitTests/
  MyApp.IntegrationTests/
shared/
  Company.ArchitectureTesting/ # 共通ルールライブラリ
.github/workflows/ci.yml
.editorconfig
Directory.Build.props
```

共通ライブラリは検証ロジックを提供し、各アプリのテストプロジェクトがプロファイルと対象アセンブリを指定する。初期段階ではリポジトリ内共有、複数案件展開時は社内NuGet配布を推奨する。プロジェクト参照は必要最小限にし、推移的参照による飛び越しもArchUnitNETで検査する。

## 5. 機能要件

| ID | ルール | 検証方法 |
|---|---|---|
| ARCH-001 | Controller→Repository禁止 | 静的依存 |
| ARCH-002 | 下位層→上位層禁止 | 静的依存 |
| ARCH-003 | Controller→具象Service禁止 | 静的依存 |
| ARCH-004 | Service→具象Repository禁止 | 静的依存 |
| ARCH-005 | Service/Repositoryの契約実装必須 | 型・インターフェース検査 |
| ARCH-006 | 機能モジュール間の循環禁止 | Slice検査 |
| ARCH-007 | 同層のクラス間循環禁止 | 依存グラフ検査 |
| ARCH-008 | Repository/Persistence以外のDB API利用禁止 | 外部型依存検査 |
| ARCH-009 | Controller/Service/Repositoryの命名規則 | 型名検査 |
| ARCH-010 | 検査対象漏れ・未分類型禁止 | アセンブリ・型分類検査 |
| ARCH-011 | DI登録の解決可能性・循環禁止 | DI検証テスト |
| ARCH-012 | 共通契約から業務実装への依存禁止 | 静的依存 |

全ルールを初期導入時に登録する。新規クラス・依存変更は既存ルールで自動検査する。新規アセンブリや名前空間構成変更はプロファイル更新が必要になる場合がある。

## 6. 共通設定と検査対象

プロファイルに対象アセンブリ、名前空間、契約型、実装型、モジュール境界、禁止外部API、例外を定義する。アセンブリはマーカー型で明示的にロードする。CIでsrc配下の対象プロジェクト一覧と登録一覧を照合し、追加漏れを検出する。分類対象が0件の場合は原則失敗とする。生成コード等は明示的に除外する。

## 7. 実装例

```bash
dotnet add tests/MyApp.ArchitectureTests package TngTech.ArchUnitNET.xUnit
```

以下はxUnit v2を想定したサンプル。実際のパッケージバージョンは導入時に固定する。

```csharp
using ArchUnitNET.Domain;
using ArchUnitNET.Loader;
using ArchUnitNET.xUnit;
using Xunit;
using static ArchUnitNET.Fluent.ArchRuleDefinition;

public class LayerDependencyTests
{
    private static readonly Architecture Model = new ArchLoader()
        .LoadAssemblies(typeof(ApiMarker).Assembly,
                        typeof(ServiceMarker).Assembly,
                        typeof(RepositoryMarker).Assembly)
        .Build();

    [Fact]
    public void ARCH_001_Controllers_Must_Not_Depend_On_Repositories()
    {
        Types().That().ResideInNamespace("MyApp.Api.Controllers", true)
            .Should().NotDependOnAny(
                Types().That().ResideInNamespace("MyApp.Repositories", true))
            .Check(Model);
    }

    [Fact]
    public void ARCH_003_Controllers_Must_Not_Depend_On_Concrete_Services()
    {
        Classes().That().ResideInNamespace("MyApp.Api.Controllers", true)
            .Should().NotDependOnAny(
                Classes().That().ResideInNamespace("MyApp.Services.Implementations", true))
            .Check(Model);
    }
}
```

マーカー型は各対象プロジェクトで定義する。実際の名前空間に合わせて設定を変更する。共有DTO等を具象Serviceとして誤分類しないこと。

### 7.1 循環依存

機能別名前空間を採用する場合の例:

```csharp
[Fact]
public void ARCH_006_Modules_Must_Not_Have_Cycles()
{
    Slices().Matching("MyApp.Modules.(*)")
        .Should().BeFreeOfCycles().Check(Model);
}
```

Slice検査は指定した名前空間単位であり、同一Slice内の循環を保証しない。3レイヤー構成で機能別名前空間を持たない場合は、クラス単位の検査を適用する。

クラス単位の検査はArchUnitNETから取得した静的依存情報を有向グラフに変換し、Tarjan法等で強連結成分を検出する。2頂点以上の成分を違反とする。自己参照は通常の型参照と区別し対象外とする。インターフェース経由の実行時循環は静的解析だけでは保証できないためDI検証を併用する。依存抽出APIは採用バージョンで確認する。

### 7.2 DI検証

実際のサービス登録を使用して `BuildServiceProvider(new ServiceProviderOptions { ValidateOnBuild = true, ValidateScopes = true })` で検証する。主要なサービスをスコープ内で解決する。オープンジェネリック、ファクトリ内部、動的解決等は個別の統合テストで補完する。

### 7.3 DBアクセス制限

EF Core、DbContext、ADO.NET、Dapper、採用DBドライバへの依存をRepository/Persistenceに限定する。禁止型・名前空間をプロファイルで管理し、対象外部アセンブリの解析可否を導入時に確認する。DI登録・マイグレーションの例外は個別に設定する。

## 8. CI/CD

```yaml
name: CI
on: [pull_request, push]
jobs:
  architecture-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'
      - run: dotnet restore
      - run: dotnet build --no-restore -c Debug
      - run: dotnet test tests/MyApp.ArchitectureTests --no-build -c Debug --logger trx
```

.NET 10は暫定例。既存社内標準に合わせる。Windows依存がある場合はWindows runnerを使用する。main/stagingへのPRでarchitecture-testsを必須チェックにし、失敗時はマージ不可とする。テストコード・共通ルールの変更もレビュー対象とする。

## 9. 非機能・運用要件

- 違反時はルールID、依存元、依存先、修正方針を表示する。
- テストはDBやネットワークに接続せず実行できること（DI統合検証は必要に応じ別ジョブ）。
- 例外には理由、承認者、期限、対象型を記録する。包括的な除外は禁止する。
- 共通ライブラリはSemVerで管理し、ルール追加・変更をリリースノートに記載する。
- Roslyn AnalyzersとEditorConfigでコーディング規約を補完する。
- AI向けAGENTS.mdに設計ルール、テスト実行コマンド、例外禁止方針を記載する。

## 10. 受入条件

| ケース | 期待結果 |
|---|---|
| 正常なController→IService→IRepository構成 | 成功 |
| 新規ControllerがRepositoryを参照 | テスト追加なしで失敗 |
| 新規Serviceが具象Repositoryを参照 | テスト追加なしで失敗 |
| RepositoryがControllerを参照 | 失敗 |
| A→B→C→Aの静的循環 | 失敗 |
| 同一名前空間内のクラス循環 | 失敗 |
| DI経由のコンストラクタ循環 | DI検証失敗 |
| ControllerがDbContextを参照 | 失敗 |
| 対象アセンブリの登録漏れ | 失敗 |
| 新規型が規定の分類に該当しない | 失敗 |
| CIで違反発生 | PRの必須チェック失敗 |

各ルールについて正常系と意図的な違反を含むテスト用アセンブリを用意し、共通ルール自体を検証する。

## 11. 導入手順

1. 既存プロジェクトの名前空間と依存関係を棚卸しする。
2. 共通プロファイルとARCH-001〜012を実装する。
3. 正常・違反フィクスチャでルールの検出能力を確認する。
4. 既存違反を解消し、必要な例外を承認する。
5. CI必須チェックを有効化する。
6. 新規プロジェクトテンプレートへ組み込む。
7. 複数案件で利用する段階で社内NuGet化する。

## 12. 制約・未確定事項

本書は新規の共通基盤仕様案であり、既存コードへの適用やサンプルのコンパイル・実行は未実施。ArchUnitNETのAPI、パッケージバージョン、依存抽出方法、CI環境はPoCで確定する。静的解析で動的依存を完全に検出することはできない。テストの追加が不要なのは、既存ルール・分類・検査対象の範囲内に限る。

## 参考

- https://github.com/TNG/ArchUnitNET
- https://archunitnet.readthedocs.io/en/latest/
- https://www.nuget.org/packages/TngTech.ArchUnitNET.xUnit
