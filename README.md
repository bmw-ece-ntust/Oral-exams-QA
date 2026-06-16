# 徐銘鴻 2026/06/15 口試 Q&A

### **Prof. Ray**

* dynamic changing the I/P load without reset
* p. 25，測試時間要拉長
* p. 26，要說明為什麼用 DGX Spark：因為要讓 PNF/VNF 用相同設備
* Demo video 要加上配音、要暫停影片，並在影片上加上文字說明你想強調的重點

---

### **Prof. S. L. Tsao**

* 有沒有考慮 Buffer Management：PNF/VNF 兩邊各自需要有多少 Buffer 才能符合需求？
* 你的貢獻與 AI Agent 的貢獻大致是多少？

---

### **Prof. S. T. Sheu**

**【Delay 限制與 FR1/FR2】**

* 250 us 的 Delay 限制？ 目前現在的方法是否可以應用在 FR2？是否需要新的演算法？250us delay -> FR1 only? FR2?

**【傳輸協定 (TCP/UDP) 與 RTT】**

* VNF – PNF 使用 TCP 還是 UDP?
* 如果有 TCP，是否可以從 Driver 拿 RTT 來作為設計參考？
* 如果 PNF 直接計算 RTT？
* 直接使用 Linux TCP 量測結果？
* 參考 TCP CUBE
* Adaptive Slots Ahead Control -> AIMD 相反，CUBE Algo.?

**【演算法設計與 Kalman filter/EWMA】**

* p. 14 補上完整的理論來設計更新演算法
* Kalman filter vs. EWMA ？ Gain K 可以調整？
* 參考 Kalman Filter，來取代 EWMA，看看是否有比較好的結果

**【時間同步 (PTP/1588) 與 Clock Drift】**

* 是否有用 Linux PTP？or 1588?
* 使用 Linux PTP 網卡須支援 HW Timestamp，若未支援，如何解決 node sync?
* Node sync -> clock drift -> using IEEE 1588v2? There is timestamp-delay uncertainty
* 目前 PNF/VNF 之間的 Clock Drift 是多少？
* p. 25，可以用示波器觀察 PNF/VNF 的 CLOCK 時間差嗎？使用示波器觀察時間同步誤差？
* Fig. 4.6 是如何得到時間差？

**【Wireless FAPI / nFAPI】**

* 是否嘗試 FAPI over wireless ？(delay of our solution is less than 500us)

**【HARQ 與 Slots Ahead 機制】**

* HARQ RTT 如何量測？這是 DL HARQ or UL HARQ？
* Can Adaptive Slots Ahead Mechanism be deployed at PNF ？

**【其他系統及硬體問題】**

* OAI 版本？
* p. 17 Fig. 4.2 DGX Spark 的用途？

---

### **Prof. T. Y. Hsu**

* p. 22 slot 單位？slot ahead 對 K_0~K_2 的影響？
* Midhaul 的頻寬是多少？1G or 1.5G bps
* 為什麼不用 1588？ 啟用 1588 之後測試看看。

---

### **Prof. R. T. Wang**

* α & β 的效果，要設計實驗去比較不同值的結果
* p. 22，要先說明為什麼考慮 HARQ Latency
* 要呈現的結論需要標示在圖上，介紹圖之前，要先介紹 X, Y 軸
* p. 24，Packet Loss 的影響
* Error Recovery: 有沒有協定錯誤後重新 restore 的測項？恢復時間。
