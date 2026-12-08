請繼續 Robotics Fleet Operations Platform 的 Week 2 / Lab 6。

目標：在現有 src/RoboticsFleet.Bridge 中，將 Lab 5 Kafka Consumer 擴充為 ROS2 Publisher，實現 robot.commands → /demo/commands。

要求：
1. 先閱讀 AGENTS.md、現有架構、Requirements 與 Communication Contract，不得擅自修改已核准的契約。
2. 使用 ROS2 Jazzy、Python 3.12、rclpy、confluent-kafka。
3. ROS2 Topic 使用 /demo/commands，訊息型別為 example_interfaces/msg/String，data 為既定 Kafka Command JSON。
4. QoS：Reliable、Volatile、Keep Last、Depth 10。
5. Kafka Consumer 關閉 Auto Commit，僅在 ROS2 publish() 成功返回後提交對應 Offset。
6. 保留必要的錯誤處理、日誌及 Graceful Shutdown。
7. 優先沿用目前 Lab 6 的 Dockerfile 與專案結構，避免不必要的重構。
8. 不得將本機 ros2-zenoh:backup-20261113 視為可供其他開發者直接取得的正式基礎映像檔；如需使用，明確標註其本機依賴。
9. 完成後執行可行的靜態檢查與測試，並列出需要我手動執行的驗收指令。
10. 本次只完成 Lab 6，不實作 Lab 7 Receipt 或 Lab 8 SQL 更新。
11. 不得自行 Git Commit 或 Push。
完成後回報修改檔案、測試結果及尚未驗證的項目。