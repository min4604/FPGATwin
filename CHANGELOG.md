# 更新紀錄

格式參考 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，版本號依 [語意化版本](https://semver.org/lang/zh-TW/)。1.0 之前介面與檔案格式仍可能變動。

## [Unreleased]

### 新增

- **練習題**（`exercises/`，只有題目與約束檔、不附解答）：入門的按鈕計數器（`sp601_led_counter`）、中階的七段顯示器計時器（`sp601_seg7_timer`）、進階的 UART 指令控制台（`sp601_uart_console`）

### 修正

- Windows 上，原始檔所在的資料夾有系統字碼頁無法表示的檔名（例如英文版 Windows 上的中文檔名）時，編譯不再失敗
- 沒有指定頂層模組時，改選 port 與約束檔對得上的模組中階層最高的（同階層再比對中的 net 數）。之前資料夾裡有 testbench 會被選成頂層，所有約束都對不上、虛擬板沒有反應；testbench 有 `#` 延遲、`@(...)`、`wait` 或 `fork` 時則編譯失敗。仍無法判斷時會直接報錯，並提示用 `--top` 或網頁的「Top 模組」欄指定。練習題 README 也補上說明：同一個資料夾裡有 testbench 也沒關係，選錯時再用 `--top` 指定

## [0.1.0] - 2026-12-21

第一個公開版本（Alpha）。

### 新增

- **虛擬 SP601 開發板**（`fpgatwin ui`）：在瀏覽器上看 LED、撥 DIP 開關、按按鈕。可以直接在網頁上選擇 RTL 與約束檔並編譯；沒有工具鏈時可改用內建的 Demo 引擎
- **自訂 RTL 模擬**：以 Verilator 編譯行為級 Verilog / SystemVerilog，依 `.ucf` / `.xdc` 接到板上的時脈、LED、開關、按鈕；時脈邊緣時間精確、不累積誤差
- **腳位層級的 UART**：模擬板上的 USB-UART 晶片（8N1，可選鮑率），跑的是設計自己的 UART 邏輯；網頁有終端機（文字／HEX），鮑率不符時會顯示框架錯誤
- **波形擷取**：在網頁上錄下 1–100 ms 的模擬（含子模組內部訊號），下載 VCD 用 GTKWave / Surfer 檢視
- **七段顯示器**：模擬接在 SP601 FMC-LPC（J1）的擴充子板，一組 4 位數掃描式加 4 顆 1 位數，共陽極。亮度依實際點亮時間計算，所以掃描顯示看起來穩定，掃描太慢會閃爍。腳位見 [`docs/sp601_fmc_expansion.md`](docs/sp601_fmc_expansion.md)
- **Spartan-6 原語**：`IBUF`、`IBUFG`、`IBUFDS`、`IBUFGDS`、`OBUF`、`BUFG`（clean-room 撰寫）
- **命令列**：`fpgatwin boards`、`fpgatwin board`、`fpgatwin build`（只編譯並列出腳位對應）、`fpgatwin ui`
- **範例**：`examples/sp601_blinky`、`examples/sp601_uart_echo`、`examples/sp601_seg7`
- **編譯快取**：相同設計直接重用，新設計約 8–12 秒

### 效能

- 27 MHz 的範例設計全速約為實際速度的 1.4–2 倍，預設 1 倍速可跑滿。時脈邊緣的主迴圈直接執行 Verilator 的排程階段，略過 `eval()` 每次呼叫的額外管理工作；只有在編譯時確認模型結構相符才啟用，否則自動退回 `eval()`

### 已知限制

- 僅支援 SP601；尚未支援 `inout` port、超過 64 位元的 port、DCM/PLL、UART 與七段顯示器以外的周邊、`.xdc` 的萬用字元與 `-filter`、非 8N1 的 UART 格式
- 需要 Verilator 5 與 g++，建議用 `environment.yml` 建立 conda 環境；只用 `pip install` 不會安裝工具鏈
- 主要在 Windows 上開發與測試

[Unreleased]: https://github.com/min4604/FPGATwin/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/min4604/FPGATwin/releases/tag/v0.1.0
