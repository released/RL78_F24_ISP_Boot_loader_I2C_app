# RL78_F24_ISP_Boot_loader_I2C_app

[繁體中文](README.zh-TW.md) | [English](README.md)

R7F124FPJ5xFB 的 I2C ISP App。工程包含自己的來源碼、設定與建置工具。

## 硬體與介面

| 項目 | 設定 |
| --- | --- |
| Clock | X1 4 MHz／CPU 40 MHz |
| 更新介面 | IICA0 SCL／SDA P62／P63，7-bit 位址 0x20，100 kHz |
| 診斷 Log | UART0 TX／RX P15／P16，115200 8-N-1 |
| 更新 interrupt | IICA0 vector 0x28 |
| Timer vector | 0x2E |
| Flash 實作 | RFD Type02，Flash-busy 呼叫鏈從 RAM 執行 |

- Vector 值為實體 byte 位址，不是 channel 編號。UART0 只傳送文字。
- UART 的 TX／RX 交叉連接，SCL／SDA 同名相接並使用相容電壓的上拉。須共地並確認邏輯電位。

## 映像與中斷所有權

- Boot 區域為 0x0000..0x1FFF，共 8 KiB，至少保留 512 bytes 餘裕。
- App 向量位於 0x2000..0x20FF。Metadata 位於 0x2100..0x21FF，共 256 bytes。App code 從 0x2200 開始。
- 完整 App BIN 上限為 247 KiB。0x3FC00..0x3FFFF 為保護區。映像大小包含向量、metadata、padding 與四個 bytes 的 CRC32。
- Boot 持有實體向量。AA 選擇 Boot handler，55 透過 App table 轉送。一般 handler 使用 RETI，BRK 保留 RETB。

## 設定與應用程式編輯

1. 在 `app_image_config.h` 設定 version、build 與版本控制政策，保留 DEVICE_APP 及所選更新介面。
2. 在 `app_irq_handlers.h` 設定 ISR mapping。Vector 值必須對應此 MCU `iodefine.h` 與硬體手冊中的實體 byte address。
3. 新增不帶 `vect=` 的全域 interrupt handler，在 CS+ 註冊新增的 C 原始檔，並初始化與清除對應的周邊旗標。
4. 應用工作放在 `custom_func.c`。`APP_LOG_TAG` 選擇可見的 V1／V2 counter 標籤，與韌體版本分開。
5. 執行 Rebuild。Pre-build 產生 identity／vectors，post-build 在封裝前檢查已連結的 metadata、所有 App destination 與 RETI／RETB。

- App-only 建置不會重建 Boot。
- Boot 與 App 分別連結，可以使用相同的 ISR 名稱。

## Smart Configurator

- 從 CS+ Smart Configurator 節點開啟此工程的同名 `.scfg`。
- 修改後執行 **Generate Code**，再於 CS+ 執行 **Rebuild**。
- 下列命令列建置為選用入口。
- I2C 更新使用 IICA0。UART0 僅傳送診斷 Log。

- Pre-build 檢查 MCU、腳位、時脈、serial contract 與實際產生的暫存器值。
- 檢查後產生此專案的 `sc_peripheral_config.generated.h`，供 runtime 初始化。此 header 是輸出，不是手動編輯的輸入。
- 更新連線設定變更時，配對 Boot 的 `isp_transport_config.h` 以及 Boot／App／Transfer 的 SC 設定也須相容。

既有 runtime 保留 ISR、queue、mailbox、protocol 與 vector handling。設定步驟及 seven-bit I2C／SVA 換算見 [SC 流程](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-scfg-workflow)。

## 建置與檔案

以 CS+ 與 CC-RL 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

可直接使用已安裝的 CS+／CC-RL 建置。以下為在工程根目錄透過 Windows PowerShell 執行的替代入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

- 不同 CS+ 安裝路徑可使用 `-Compiler <CubeSuite+.exe>`。韌體編寫與建置不需要 Python 或 JSON editor。
- 產生的 INC／identity 檔案為輸出，不作為設定輸入。App／Transfer wrapper 只建置各自工程。

| DefaultBuild 內的檔案 | 用途 |
| --- | --- |
| `RL78_F24_ISP_Boot_loader_I2C_app_update.bin` | Tool 更新映像，包含向量、metadata、code／padding 與最後 CRC32 |
| `app_build_report.html` | 與實際 BIN metadata、vectors、CRC 及 hash 綁定的瀏覽器報告 |

App HEX／合併工程映像不是 Tool 使用的更新 BIN。

## Tool 操作與協定

1. 以燒錄器安裝 Boot，在 Tool 選 **I2C > I2C ISP**。
2. 載入配對 App update BIN，執行 **Discover Target**。
3. 若目前執行 App，先 **Enter Boot**，在有效 App 的 30 秒 inactivity window 到期前 **Start Device Update**。
4. 若 discovery 已確認 Boot，可直接開始更新。

- Framed ISP request 先暫存 metadata，在依序寫入 64-byte 資料前檢查 START。
- END 在 reset 前檢查完整長度、儲存的 trailer、完整 CRC32、metadata 與 App vectors。

- I2C 每次傳送一個以 STOP 結束的 request，最大 110 bytes，再輪詢固定 111-byte read window。
- Status 00 代表 busy，A5 代表 ready，後接 framed reply 與 FF padding。
- Main loop 執行 Flash 工作，IICA ISR 只搬移 mailbox bytes。ENTER／END reset 等待完整 ready read、最後 NACK 與 STOP 後才執行。

- 只有有效的已安裝 App 會提供版本下限。政策啟用時，允許相同或較新的版本。
- 明確的 force 操作僅針對單次 transaction 略過版本排序。Identity、layout、最低 Boot 版本、metadata、vector 與 CRC 檢查仍然有效。

本地 [協定參考](PROTOCOL.md) 說明 byte layout 與 transport 行為。[Tool 操作與接線](https://released.github.io/slide_simple_renesas_isp_tool/#uart-device-operation) 提供共用流程與報告入口。

離線建置與 model 結果，不能代表電氣、實體 IRQ／Flash、動態 stack、restart 或斷電情境已通過實板驗證。

## App 計時測試映像

- 成功建置 App 後，`test_bins/auto/` 會產生以 FF 填充的測試 BIN。`test_bins/auto/index.html` 依實際 size、CRC 與 hash 列出可選映像。
- 測試集包含支援的 Flash-budget tiers 與宣告的 App capacity。小於可執行映像或大於實體 Flash 的 tier 會略過。
- `DefaultBuild/*_update.bin`、code、IRQ tables 與 release 設定保持不變。僅更新測試映像的長度、FF padding 與最後 CRC。
- 自動重建僅更新這組受管理的檔案，遇到已變更或未知的檔案時停止取代。手動 `generate_test_bins.bat` 另建一批。
- 量測時使用相符的 ISP workflow，保留 JSON／HTML operation report。

詳見 [測試映像指南](https://released.github.io/slide_boot_loader_for_RL78/#device-test-images)。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 本機 console

- 診斷 UART0 使用 115200、8-N-1，UART1 或 I2C 保留 binary ISP traffic。
- `z` 或 `Z` 要求一般 MCU reset，等待目前 reply 完整送出後才執行。I2C 包含最後 NACK／STOP。
- Foreground RX／TX trace 顯示 16-bit sequence、command、length 與完整 validated payload。`LOG_DROP` 計算被丟棄的文字紀錄。

## I2C 操作與配對工程

- [Custom Transfer](https://github.com/released/RL78_F24_I2C_Slave_Transfer)
- [ISP Boot](https://github.com/released/RL78_F24_ISP_Boot_loader_I2C)
- [ISP App](https://github.com/released/RL78_F24_ISP_Boot_loader_I2C_app)
- [Tool 操作與 App 更新量測](https://released.github.io/slide_simple_renesas_isp_tool/serial-isp.html#f24-i2c-update-measurements)

## Repository 更新

- 工程本地 `github_push.bat -DryRun` 預覽此 repository 的 source 與精確交付檔。
- `github_push.bat` 保留目前版本的實板 acceptance 與 PUSH 確認，不建置、不燒錄，也不建立 repository。
- Compiler outputs、IDE user settings、raw logs 與工程紀錄留在本地。

## 角色與啟動流程

- 角色：App。
- [F24／I2C Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-i2c)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
