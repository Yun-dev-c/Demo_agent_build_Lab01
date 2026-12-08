請在 C:\Dev\Demo_Project 執行 Week 2 / Lab 7 Step 1：
ROS2 跨 Container 通訊驗證。

背景：
Lab 6 已完成，HTTP API → Kafka robot.commands
→ Python Bridge → ROS2 /demo/commands 已通過驗收。

任務：
1. 閱讀 AGENTS.md、架構與 Communication Contract。
2. 檢查 Bridge 的 ROS2 環境設定與 Docker Network。
3. 建立一次性 ROS2 Jazzy 測試 Container，
   訂閱 /demo/commands。
4. 從 HTTP API 發送新的 PING。
5. 確認另一個 Container 收到相同 messageId。
6. 如失敗，收集 DDS Discovery 與網路診斷證據。
7. 測試後清理一次性 Container。
限制：
- 原則上不修改程式碼或 compose.yaml。
- 不修改已凍結的文件。
- 不執行 Git Commit / Push。
- 不刪除既有 Docker Volume 或 Image。
- 不提前實作 Lab 7 Step 2。
回報：
執行指令、測試結果、HTTP messageId、
Bridge Log、ROS2 Subscriber 輸出及 PASS/FAIL。


---
請在 C:\Dev\Demo_Project 執行 Week 2 / Lab 7 Step 2：
ROS2 Simulator + Receipt。

已驗收：
Lab 7 Step 1 PASS，跨 Container DDS 通訊成功。

開始前：
閱讀 AGENTS.md 與所有已凍結的架構、需求、
Communication Contract、Data Model 文件。

實作：
1. 建立獨立 ROS2 Simulator Container。
2. 訂閱 /demo/commands。
3. 收到 PING 後依既有契約產生 Receipt。
4. 發布 Receipt 到 /demo/receipts。
5. Bridge 訂閱 /demo/receipts。
6. Bridge 透過 Kafka Producer 發布到 robot.events。
7. 更新必要的 Compose、Dockerfile、README。
驗收：
HTTP API → Kafka robot.commands → Bridge
→ Simulator → ROS2 /demo/receipts
→ Bridge → Kafka robot.events。

確認原始 messageId 全程一致，
並測試必要的失敗處理。

限制：
- 不修改已凍結契約。
- 不提前實作 Lab 8。
- 不執行 Git Commit / Push。
- 不刪除既有 Docker Volume 或 Image。
回報：
變更檔案、實際訊息、測試證據、
PASS/FAIL、風險與 git status。