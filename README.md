# PikPak Infuse 串流設定完整教學：WebDAV 怎麼開啟？Infuse 怎麼連線？哪個套餐值得買？（附 Apple TV 4K 影音配置全攻略）

你有沒有試過，把一部 4K 電影存進雲端，然後想在客廳的 Apple TV 上直接播放，結果折騰了一個下午還沒搞定？

我懂那種感覺。

其實這件事沒有你想的那麼複雜。只要把 **PikPak** 的 WebDAV 功能開好，然後接上 **Infuse**，你的雲端影片庫就能直接在 iPhone、iPad、Apple TV 甚至 Mac 上串流播放——原畫質，不轉碼，不壓縮。

這篇文章從頭講到尾，手把手帶你完成 PikPak Infuse 串流設定的每一個步驟。

---

**PikPak 是什麼？和 Infuse 的關係是？**

先說背景，免得有些人對 PikPak 還不太熟。

**PikPak** 是一個「私密雲盤」，核心功能是用超高速幫你把 Torrent、磁力連結、社群媒體影片鏈接存到你的私人雲端空間，整個下載過程都在伺服器端完成——你只需要丟一個連結進去，幾秒內就存好了。存好之後，你可以在任何裝置登入 PikPak App 線上播放，或者透過 **WebDAV** 讓第三方播放器直接讀取你的雲端檔案庫。

**Infuse** 則是蘋果生態系裡公認最強的影音播放 App，支援幾乎所有影音格式，能連接 NAS、WebDAV、SMB 等多種來源直接串流，並且自動幫你的影片刮削海報、演員資訊、評分，讓你的影音庫看起來有 Netflix 那個質感。

這兩個東西組合在一起，邏輯就一句話：

> **PikPak 負責存影片 → 透過 WebDAV 暴露給 Infuse → Infuse 在你的 Apple 裝置上串流播放**

不需要 Alist，不需要自己搭伺服器，直連就行。

---

**開始之前：你需要 PikPak Premium 會員**

這是最關鍵的前提，很多人踩過這個坑——

> ⚠️ **PikPak 的 WebDAV 功能只對 Premium 付費會員開放，免費版沒有這個功能。**

免費版的儲存空間只有 6 GB，而 Premium 一升級就直接跳到 10 TB，差距非常大。如果你還沒有 Premium，可以先看完這篇了解整套流程，再決定要不要升級。

👉 [點我查看 PikPak Premium 套餐與價格](https://bit.ly/PIkpak)

---

**第一步：在 PikPak 開啟 WebDAV 功能**

建議在**網頁版**操作，介面最完整。

1. 登入你的 PikPak 帳號（網頁版）
2. 點右上角的 **「設定 (Settings)」**
3. 找到 **「存取與整合 (Access & Integrations)」→「WebDAV」**
4. 點擊啟用 WebDAV
5. 建立一組 WebDAV 憑證，系統會給你三樣東西：
   - **伺服器地址**：`http://dav.mypikpak.com`
   - **使用者名稱**：你的 WebDAV 專屬帳號
   - **密碼**：系統產生的 WebDAV 密碼

把這三個資訊記下來，等一下填進 Infuse 要用。

> 📌 這組使用者名稱和密碼**不是**你登入 PikPak 用的帳號密碼，是 WebDAV 專屬憑證，請妥善保管，不要洩露給他人。

設定完成後，你可以在「帳號與安全 → 已連接的 App」管理這組憑證，隨時查看使用紀錄或撤銷。

---

**第二步：在 Infuse 新增 PikPak WebDAV 連線**

WebDAV 開好之後，去 Infuse 這邊操作。Infuse 支援 iPhone、iPad、Apple TV、Mac，介面大致相同。

1. 打開 **Infuse App**
2. 點右下角的 **「設定（齒輪圖示）」**
3. 選 **「新增共享 / Add Files」**
4. 連線方式選 **「WebDAV」**
5. 填入以下資訊：

| 欄位 | 填入內容 |
| --- | --- |
| 名稱 (Name) | 隨意填，例如「PikPak」 |
| 地址 (Address) | `dav.mypikpak.com` |
| 連接埠 (Port) | `80`（HTTP）或 `443`（HTTPS） |
| 路徑 (Path) | `/`（根目錄） |
| 使用者名稱 | PikPak WebDAV 憑證的帳號名 |
| 密碼 | PikPak WebDAV 憑證的密碼 |

6. 點 **「連線 / Connect」**

連線成功後，Infuse 會列出你 PikPak 雲端空間裡的所有資料夾。選擇存放影片的資料夾，加入媒體庫，Infuse 就會自動開始刮削海報和影片資訊。

到這一步，你的 PikPak Infuse 串流設定基本上就完成了。

---

**常見問題排解**

**Q：連線後讀取速度慢，影片一直在緩衝？**

幾個方向可以排查：

- **確認 Premium 會員狀態**：如果帳號剛好 Premium 到期，WebDAV 會停止工作，串流自然出問題。
- **網路品質**：WebDAV 串流對網路穩定性有要求，建議確認連線穩定。
- **套餐速度上限差異**：全球會員最高 20 MB/s（約 160 Mbps），4K HDR 內容通常需要 50～80 Mbps，全球會員跑 4K 基本沒問題。

**Q：WebDAV 連線顯示成功，但找不到影片？**

確認 PikPak 雲端裡有影片，路徑有選對。另外 Infuse 需要掃描媒體庫才會顯示，可以手動在「設定 → 媒體庫 → 立即掃描」觸發一次。

**Q：Infuse 認不出我的影片，海報刮不出來？**

Infuse 的刮削非常依賴**檔案命名規範**。建議改成以下格式：

- **電影**：`片名 (年份).mkv` → 例：`Oppenheimer (2023).mkv`
- **影集**：`影集名/Season 01/影集名.S01E01.mkv` → 例：`The Bear/Season 1/The Bear.S01E01.mkv`

命名規範後，刮削成功率大幅提升。如果還是不行，在 Infuse 裡長按該影片 →「修改元數據」→ 手動輸入正確片名搜尋。

**Q：一定要 Alist 嗎？不用 Alist 能直接連嗎？**

可以直連，完全不需要 Alist。PikPak 官方支援 WebDAV 協議，Infuse 直接填 `dav.mypikpak.com` 就能連，不需要任何中間橋接工具。這是 PikPak 相對其他雲盤的一大優勢。

**Q：Infuse 免費版能連 PikPak WebDAV 嗎？**

可以。Infuse 免費版支援 WebDAV 連線，基本串流功能都有。但若要播放杜比視界 (Dolby Vision)、Dolby Atmos 等高規格格式，需要 Infuse Pro 訂閱。

---

**PikPak 套餐完整對比表**

PikPak 提供兩大 Premium 類型：**全球會員 (Global Premium)** 和 **區域會員 (Regional Premium)**。台灣屬於全球會員地區，最高可享 20 MB/s 單連線下載速度。

| 套餐方案 | 儲存空間 | 最高下載速度 | 計費週期 | 參考價格 | 購買連結 |
| --- | --- | --- | --- | --- | --- |
| **免費版 (Free)** | 6 GB | 受限 | — | US$0 | [免費註冊](https://bit.ly/PIkpak) |
| **區域會員・月付** | 10 TB | 最高 8 MB/s | 每月自動續費 | 約 US$4.69/月 | [立即訂閱](https://bit.ly/PIkpak) |
| **區域會員・年付** | 10 TB | 最高 8 MB/s | 年繳一次 | 約 US$46.79/年 | [立即訂閱](https://bit.ly/PIkpak) |
| **全球會員・月付** | 10 TB | 最高 20 MB/s | 每月自動續費 | US$7.59/月 | [立即訂閱](https://bit.ly/PIkpak) |
| **全球會員・年付** | 10 TB | 最高 20 MB/s | 年繳一次 | US$51.99/年 | [立即訂閱](https://bit.ly/PIkpak) |

> 📌 價格以新加坡幣換算，實際收費金額隨匯率略有浮動。PikPak 支援信用卡、PayPal、加密貨幣、支付寶、銀聯等多種付款方式。

**怎麼選？**

- **台灣、日本、美國、加拿大**等全球會員地區用戶 → 系統自動分配全球會員，建議選**年付方案**，折算每月費用更低。
- **東南亞等其他地區**用戶 → 區域會員性價比更高，月付約 US$4.69 起。
- 全球會員與區域會員除速度與地區外，**其他功能完全相同**——包括 WebDAV、10 TB 空間、無限雲端下載次數、4K 線上播放、無廣告。
