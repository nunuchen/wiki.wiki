## ## Test Configuration ## 
本文檔中描述的一致性測試需要具有特定功能的測試設備來支持每個協議的測試，包括 M-Plane、U-Plane、C-Plane 和 S-Plane。此外，測試定義了測試設備和被測設備之間的特定連接。本節從高層次描述了測試設備要求。詳細信息包含在每個測試中。
正如範圍段落的介紹中所指出的，M-Plane、C-Plane 和 U-Plane 一致性測試的初始重點是 O-RU。除了 O-RU 的 S 平面測試之外，2.00 版及更高版本還包括 O-DU 的 S 平面測試。下面的初始測試配置描述側重於測試 O-RU 所需的測試設備和配置。 S-Plane 的 O-DU 測試配置描述包含在本文檔的 S-Plane 部分。
##2.1	Test Configuration for O-RU as the Device Under Test## 
在測試 O-RU 時，它連接到稱為測試設備 O-RU (TER) 的測試設備。 TER 如下圖 2.1 3.1.1.1 1 所示。 TER 圍繞 DUT 並連接到前傳接口本身和無線電接口。在無線接口，TER 從 DUT（下行）收集 RF 信號，並將 RF 信號發送到 DUT 接收器（上行）。因此，TER 由三個主要組件組成：CUSM-Plane Emulator (CUSM-E)、信號分析儀和信號發生器，如圖 2.1 3.1.1.1 1. RF 測試接口在 TS 36.141 中描述，用於LTE、用於 NR 進行的 TS 38.141-1 和用於非進行測試的 TS 38.141-2。前傳接口是如上所述的標準以太網。在這種情況下，DL 數據流是根據信號分析器在 RF 域中接收到的由 O-RU 輻射的內容來評估的，而 UL 數據流是根據 RF 中信號發生器發出的內容來評估的域並由 CUSM-E 接收。

## O-RAN Plugfest 插拔大會測試 ##
### O-RU conformance test ###
#### 3.2.5.1.1 FR1 TDD Conducted 1 Signal Tests####
##### UC-Plane O-RU Scenario Class NR testing Generic (NRG) #####
###### UC-Plane O-RU Scenario Class Base 3GPP DL/UL ######





