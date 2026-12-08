開始 Robotics Fleet Operations Platform Week 1 / Lab 2 — EF Core + MSSQL。
專案路徑：C:\Dev\Demo_Project

先閱讀 AGENTS.md、docs/data_model_v1.0.md、docs/communication_contract_v1.0.md、compose.yaml 與現有 API 專案。

目標：實作已核准的 MSSQL Data Model，並驗證 EF Core Migration。

要求：
1. 使用與 .NET 10 相容的正式 EF Core 版本。
2. 建立 Message Entity、MessageStatus enum 與 DbContext。
3. 嚴格遵守已核准的資料模型：MessageId uniqueidentifier / Guid / PK；Content nvarchar(max)；Status tinyint (0 Pending, 1 Acknowledged)；CreatedAt datetimeoffset(7)；ReceivedAt datetimeoffset(7) nullable。
4. API 產生 UUID v4，不使用資料庫自動產生主鍵。
5. 使用 Fluent API 設定欄位、Clustered PK 與 CHECK Constraints。
6. 設定 Docker Compose 環境下的 MSSQL Connection String。
7. 不將密碼寫入程式碼、Dockerfile 或 Git 追蹤檔案。
8. 建立第一版 EF Core Migration。
9. 使用現有 Docker 環境執行 Migration。
10. 驗證 dbo.Messages、欄位型別、Primary Key 與 CHECK Constraints。
11. 驗證容器重建後資料仍存在。
12. 說明如何執行與回復 Migration。
限制：不建立 POST / GET API；不建立 Kafka Producer / Consumer；不新增資料表或改變已核准契約；不使用 EnsureCreated 取代 Migration；不在 API 每次啟動時自動執行 Migration；不修改已核准設計文件；不 Commit、不 Push。

完成後回報新增及修改檔案、EF Core / SQL Server 套件版本、Migration 結果、SQL Schema 驗證、Volume 持久化測試及未解決問題。完成後停止，等待 Lab 2 驗收。