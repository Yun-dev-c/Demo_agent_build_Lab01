在 C:\Dev\Demo_Project 開始 Week 1 / Lab 1。

請先閱讀：
- AGENTS.md
- README.md
- docs/architecture_v1.1.md
- docs/requirements_v1.0.md
- docs/communication_contract_v1.0.md
- docs/data_model_v1.0.md
目標：建立 ASP.NET Core Web API 專案骨架與本機 Docker Compose 基礎環境。

要求：
1. 依現有 Architecture 規劃建立目錄，不任意更動已核准架構。
2. 建立 ASP.NET Core Web API 專案，使用目前環境可支援的正式 LTS .NET 版本。
3. 建立 Docker Compose，包含 SQL Server 與 Kafka（單節點 KRaft）。
4. 為 MSSQL、Kafka 設定必要的持久化 Volume。
5. 正確設定容器內部通訊與本機開發用連線位址。
6. 使用 .env.example 說明環境變數，不提交真實密碼。
7. 設定適當的 .gitignore。
8. 不建立 EF Core Migration。
9. 不實作 POST / GET API。
10. 不實作 Kafka Producer 或 Consumer。
11. 不加入 ROS2、Python Bridge 或 Kubernetes。
12. 不修改已核准的設計文件。
完成後列出新增及修改的檔案、Docker Compose 網路與 Port、本機啟停指令、環境驗證結果及未完成項目。
不要 Git Commit 或 Push。完成後等待下一步指示。