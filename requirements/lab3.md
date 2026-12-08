開始 Week 1 / Lab 3 — HTTP API。
專案：C:\Dev\Demo_Project

先閱讀 AGENTS.md、Communication Contract v1.0、Data Model v1.0，以及現有 Lab 2 程式碼。

目標：建立 POST /api/messages 與 GET /api/messages/{messageId}。

要求：
1. 沿用現有 ASP.NET Core + EF Core 架構。
2. POST 驗證 JSON content 不可為空或純空白。
3. API 產生 UUID v4，建立 Pending 資料列。
4. GET 依 MessageId 查詢 MSSQL。
5. 回傳契約規定的 JSON 欄位及 UTC 時間格式。
6. 實作既有 Communication Contract 的 HTTP 驗證與錯誤回應規則，不自行更改。
7. 加入必要的自動化測試。
8. 因 Kafka Producer 尚未實作，不得宣稱 POST 已滿足正式 201 Created 成功條件。請採用清楚標示的暫時測試方式，並說明 Lab 4 如何接回正式流程。
9. 不新增資料表或 Migration。
10. 不實作 Kafka、ROS2 或 Python Bridge。
11. 不修改已核准文件。
驗證：正常輸入寫入 MSSQL、相同 MessageId 可查詢、初始 Pending、無效 Content 被拒絕、不存在的 MessageId 回傳 404、MSSQL 不可用時正確處理錯誤。

完成後回報修改檔案、測試結果及限制。不要 Commit 或 Push，等待驗收。