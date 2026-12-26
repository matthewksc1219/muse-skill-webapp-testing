# Web App 本機測試 Webapp Testing

用 Playwright 實測本機 Web App 主要流程，截圖加日誌做證據，逐項報通過／失敗／未測。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手列驗收清單、起本機環境、逐流程操作截圖、查 console 同網絡錯誤、多尺寸檢查。

## 適用場景
- Web App 交付前驗收。
- 介面行為異常要重現同定位。
- 改版後回歸檢查主要流程。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/webapp_testing/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我實測呢個本機 Web App 嘅搜尋同提交流程，附截圖。」
- "Test my local web app with Playwright: main flows, screenshots and console errors."

## 限制同安全邊界
- 只測自己擁有或獲授權環境，唔測他人網站。
- 唔用真實用戶資料或真付款做測試。
- 未測項目明寫未測，唔扮全過。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創版：只借鑑 Anthropic webapp-testing（Apache-2.0）用途概念致謝，內容自行撰寫，唔複製原文或腳本。

---

## English

Test local web apps with Playwright: main flows, screenshots, console and network logs, reported item by item as pass, fail or not tested.

**Install:** copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, then reload. No extra API key required.

**Use:** "Test my local web app with Playwright: main flows, screenshots and console errors."

**Limits:** only test apps you own or are authorised to test; never use real user data or real payments.

**License:** MIT. Original writing; concept source (Anthropic webapp-testing, Apache-2.0) credited in `SKILL.md`, no copied text or scripts.
