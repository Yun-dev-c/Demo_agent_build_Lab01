Robotics Fleet Operations Platform — Week 2 / Lab 8
工作目標
專案路徑：`C:\Dev\Demo_Project`

實作 C# Kafka Event Consumer，完成以下端到端流程：
HTTP API
  → Kafka robot.commands
  → Python Bridge
  → ROS2 Simulator
  → ROS2 /demo/receipts
  → Python Bridge
  → Kafka robot.events
  → C# Event Consumer
  → MSSQL dbo.Messages
  → GET /api/messages/{messageId}
本次目標是讓原本 Pending 的訊息，在收到有效的 RECEIVED Receipt 後更新為 Acknowledged。
Step 1 — 檢查現有專案
實作前必須閱讀：
- AGENTS.md
- architecture_v1.1.md
- docs/requirements_v1.0.md
- docs/communication_contract_v1.0.md
- docs/data_model_v1.0.md
檢查現有 C# API、EF Core、Kafka Producer、Docker Compose、Lab 7 Bridge 與 Simulator 實作。

先執行 git status，確認 Lab 7 是否已 Commit。不得覆蓋或清理使用者既有變更。

以 Repository 實際檔案位置和已核准契約為準，不得自行修改凍結文件。
Step 2 — 實作 C# Kafka Consumer
使用 ASP.NET Core BackgroundService 實作 Kafka Consumer。

要求：
1. 訂閱 Kafka Topic robot.events。
2. 使用獨立 Consumer Group，不與 Python Bridge 共用。
3. 關閉 Kafka 自動 Offset Commit。
4. 正確處理服務啟動、停止、CancellationToken 和 DI Scope。
5. 解析並驗證 Receipt JSON、`messageId`、`type`、`receivedAt` 與 Kafka Key。
6. 使用現有 EF Core DbContext 更新資料，不建立新的資料表。
Receipt 格式：
{
  "messageId": "UUID-v4",
  "type": "RECEIVED",
  "source": "ros2-simulator",
  "receivedAt": "UTC timestamp"
}
Step 3 — MSSQL 更新與 Offset Commit
按照現有 Communication Contract 實作：
情況	資料庫處理	Offset
首次收到有效 Receipt	Pending → Acknowledged，儲存 receivedAt	更新成功後 Commit
Duplicate Receipt	保留首次儲存的 receivedAt	確認後 Commit
Unmatched Receipt	Warning Log，不建立新資料	確認不存在後 Commit
MSSQL 更新或查詢失敗	不視為處理成功	不 Commit


使用 EF Core 原子條件更新，避免重複 Receipt 覆寫資料。

確保資料庫失敗時，不會繼續提交同一 Partition 中後續訊息的 Offset，導致失敗訊息被跳過。

對於格式錯誤的 Kafka 訊息，依既有契約處理；若契約沒有定義處置規則，先回報設計選項，不要自行加入永久跳過或無限重試策略。
Step 4 — 整合 Docker Compose
確認 C# Consumer 可以在現有 API 容器內執行。
- 沿用現有 Kafka、MSSQL 設定。
- 不新增不必要的容器或框架。
- 不影響現有 HTTP API。
- 不修改 Lab 7 的正常通訊流程。
Step 5 — 測試
執行可用的編譯、單元測試與整合測試，並進行以下驗收：
1. POST 建立新訊息，取得 messageId。
2. 驗證完整 Kafka → ROS2 → Kafka 流程。
3. 確認 C# Consumer 收到對應 Receipt。
4. 確認 MSSQL 狀態更新為 Acknowledged。
5. GET 回傳 Acknowledged 與正確的 receivedAt。
6. 重複 Receipt 不覆寫原本時間。
7. Unmatched Receipt 不建立資料。
8. MSSQL 故障時不錯誤 Commit Offset。
9. 確認 Consumer Group 的 Offset 與 Lag。
測試必須區分 PASS、FAIL、NOT RUN，不得將未執行的測試標為通過。
Step 6 — 回報結果
完成後提供：
- 修改的檔案清單與用途
- C# Consumer 架構與執行流程
- Kafka Consumer Group 設定
- Offset Commit 的程式位置及時機
- MSSQL 更新方式
- 測試指令及實際結果
- HTTP messageId、GET 結果與資料庫證據
- Duplicate、Unmatched、故障測試結果
- 已知限制
- git diff --check
- git status
提供可直接在 Windows PowerShell 執行的手動驗收指令。
限制
- 不修改已凍結的架構、需求、通訊契約、資料模型。
- 不提前導入 Kubernetes、Outbox、額外資料表或大型框架。
- 不執行 git commit 或 git push。
- 不執行 docker compose down -v、刪除 Volume 或其他破壞性清理。
- 不擴大 Lab 8 的實作範圍。
完成實作與測試後停止，等待我審查並決定是否 Commit。