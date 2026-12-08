進入 Week 1 / Lab 4 — Kafka Producer。

請先閱讀 AGENTS.md、architecture_v1.1.md、docs/requirements_v1.0.md、Communication Contract v1.0 及現有程式碼，以實際檔案為準。保持現有 Minimal API、EF Core、MSSQL、Kafka、Docker Compose 架構不變。

實作要求：
1. 使用 Confluent.Kafka，在 ASP.NET Core API 中加入 Kafka Producer，透過 DI 管理生命週期。
2. POST /api/messages 先寫入 MSSQL Pending，再發布至 robot.commands，取得 Kafka broker ACK 後回傳 201 Created 與 Location Header。
3. Kafka key 為 messageId 小寫 D 格式 UUID；JSON value 包含 messageId、type=PING、content、createdAt（UTC），符合現有 Communication Contract。
4. GET /api/messages/{messageId} 保持既有行為。
5. 移除 Lab3:SqlOnlyPost 與 LAB3_SQL_ONLY_POST 的暫時測試分支及設定。
6. Kafka 或 SQL 不可用時回傳 503；不得在 Kafka 未確認時回傳 201。SQL 成功但 Kafka 失敗可留下 Pending 紀錄，明確記錄此限制。
7. 使用現有 Compose Kafka 內部位址 kafka:29092；確保 robot.commands Topic 可建立且測試可重複執行。
8. 新增 Lab 4 自動化整合測試：POST→SQL→Kafka 相同 MessageId、GET 查詢、Kafka 不可用時 503，保留原有 HTTP 錯誤情境測試。
9. 測試完成可以清理獨立測試容器與 Volume，但清理前應保存不含密碼的必要測試紀錄。
10. 不新增 DB Table、不實作 Consumer、ROS2、Outbox、複雜 Retry、Kubernetes 或額外架構。
完成後回報修改檔案、測試命令、實際測試結果、Kafka Topic/Key/Value 範例與已知限制。不得自行 Git commit/push；若有破壞性操作先徵求同意。