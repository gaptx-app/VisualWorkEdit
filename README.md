# VisualWorkEdit

**Windows 桌面上的整合設計環境**：2D CAD、3D 零件與組合件、CAM、電路圖與 PCB、空油壓、鋼構、光學、電機等工具，都在同一個視窗裡。

> 🧪 **目前是公開測試版 1.0.0 Beta 2**，免費使用到 **2027 年 12 月 31 日**。安裝好就能用，不需要註冊或輸入序號。

## 畫面截圖

| 室內設計：2D 平面 (自動面積表、家具清單) | 室內設計：3D |
|---|---|
| ![室內設計 2D 平面](docs/screenshots/interior-2d-window.png) | ![室內設計 3D](docs/screenshots/interior-3d.png) |
| **電路圖** (階層式子圖頁) | **PCB 布局** |
| ![電路圖](docs/screenshots/schematic-window.png) | ![PCB 布局](docs/screenshots/pcb-layout-window.png) |
| **PCB 3D** | **光學設計：反射式望遠鏡光路** |
| ![PCB 3D](docs/screenshots/pcb-3d.png) | ![反射式望遠鏡光路](docs/screenshots/optics-telescope-3d.png) |

## 下載

到 [Releases](../../releases) 下載最新版本的安裝檔 (檔名格式為 `VisualWorkEdit-<版本>-x64-Setup.exe`，例如 `VisualWorkEdit-1.0.0-Beta2-x64-Setup.exe`)。

下載後建議先核對 SHA-256 雜湊，確認檔案完整、沒被改過。雜湊值寫在每一版的版本說明裡。PowerShell 指令：

```powershell
Get-FileHash .\VisualWorkEdit-*-x64-Setup.exe -Algorithm SHA256
```

## 系統需求

| 項目 | 需求 |
|---|---|
| 作業系統 | Windows 10 / 11，64 位元 (x64) |
| 顯示卡 | 支援 OpenGL，驅動程式請保持最新 (3D 檢視需要) |

## 測試版包含的功能

| 類別 | 模組 |
|---|---|
| 機械與製造 | 2D CAD 製圖、3D 零件 / 板金 / 組合件、有限元素分析、CAM 加工 |
| 電子與流體 | 電路圖、PCB 布局 (含高頻分析)、空油壓與管路、自動化控制圖 |
| 結構與空間 | 鋼構分析與出圖、室內空間設計 |
| 光學與電機 | 光學設計 (序列 / 非序列)、電機機械 (變壓器、馬達、電磁 FEM)、2D 場分析 |
| 其他 | 數值計算、通訊 (串列埠 / TCP / Modbus)、HMI 人機介面、3D 展演 |

## 安裝與使用

1. 執行安裝程式，照畫面步驟完成安裝。
2. 安裝程式還沒有 Windows 程式碼簽章 (Authenticode)，Windows 可能出現「Windows 已保護您的電腦」。按「其他資訊」→「仍要執行」即可。請只從本頁的 Releases 下載，並核對 SHA-256。
3. 開啟 VisualWorkEdit 就能直接使用。

## 更新

- 從 Beta 2 起，程式會每天檢查一次 GitHub 上有沒有新版本 (可在「更新設定」關閉)，也可從「檔案」選單或分頁列的「更新」按鈕手動檢查。
- 下載與安裝前都會先詢問。下載的更新會用程式內建的公鑰驗證發行時附上的簽章檔 (`vwe-update.json.sig`)，驗證不過就不會安裝。這是更新檔的簽章，和上面的 Windows 程式碼簽章是兩回事。
- 檢查更新時 GitHub 會看到您的 IP 位址，程式不會傳送其他資料。
- Beta 1 沒有自動更新，請手動下載安裝新版。

## 測試期與正式版

- 測試版可以使用到 **2027/12/31**。之後啟動時會說明測試期已結束，然後關閉。
- 正式版推出後，改裝正式版會有**完整 30 天試用**，不受測試版使用期間影響。
- 測試版建立的檔案，正式版都能開啟。

## 回報問題與建議

歡迎到 [Issues](../../issues) 回報。回報錯誤時請附上：

- Windows 版本
- 操作步驟，以及預期和實際的結果
- 如果當機了：程式會在本機留下當機報告，位置請見使用手冊「疑難排解」一章

## 授權

本軟體依「使用者授權合約」(EULA) 提供，不是開放原始碼軟體。所用第三方元件的授權資訊隨安裝程式一起提供。

---

作者：廖元佑　｜　© 2025–2027 悠喜工作室
