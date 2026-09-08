# 🤖 Telegram Personal AI Assistant (Life Inbox)

一個透過 Python、Google Gemini Flash 與 Supabase 打造的極簡、安全、具備幽默感的個人 Telegram 智慧秘書。

## ✨ 核心特色

- 🧠 **大腦與語音支援**：無縫串接 Google Gemini，支援文字與語音訊息直接轉文字與心智摘要。
- 🔒 **絕對安全防護**：內建 `ALLOWED_USER_ID` 白名單機制，徹底阻擋未授權的干擾與消耗。
- ☁️ **雲端持久化**：自動將日常思緒、摘要與提醒同步至 Supabase（PostgreSQL）資料庫。
- 🛡️ **極速響應架構**：輕量級 HTTP 伺服器設計，完美對接外部定時觸發與自動化任務。

---

## ⚙️ 快速開始（給想要部署的朋友）

### 1. 複製專案
```bash
git clone https://github.com/kweiwen2010-svg/brain_cache.git
cd brain_cache