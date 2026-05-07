# 🚀 Zeabur 部署說明（亞洲節點，速度快）

## 為什麼用 Zeabur？

Streamlit Cloud 伺服器在美國，台灣連線延遲高。
Zeabur 有 **Tokyo（東京）** 和 **Singapore（新加坡）** 節點，
速度比 Streamlit Cloud 快 3-5 倍。

---

## 部署步驟

### 第一步：把程式碼推上 GitHub

確認 repo 裡有這些檔案：
```
app.py
requirements.txt
zbpack.json
.streamlit/
  config.toml
  secrets.toml     ← 這個不要推上去！加到 .gitignore
```

建立 `.gitignore`，避免 secrets 外洩：
```
.streamlit/secrets.toml
__pycache__/
*.pyc
.env
```

---

### 第二步：註冊 Zeabur

1. 前往 [zeabur.com](https://zeabur.com)
2. 用 GitHub 帳號登入

---

### 第三步：建立專案

1. 點右上角 **New Project**
2. 選擇地區：
   - 🇯🇵 **Asia East (Tokyo)** ← 台灣最近，推薦
   - 🇸🇬 **Asia Southeast (Singapore)** ← 備選
3. 點 **Deploy Service** → **GitHub**
4. 選你的 repo

---

### 第四步：設定環境變數

在 Zeabur Dashboard → 你的 Service → **Variables** 分頁，
新增以下三個變數：

| Key | Value |
|-----|-------|
| `OPENAI_API_KEY` | `sk-proj-...` |
| `SUPABASE_URL` | `https://xxx.supabase.co` |
| `SUPABASE_KEY` | `eyJ...` |

> ⚠️ 注意：Zeabur 的環境變數等同 Streamlit 的 secrets，
> `st.secrets["OPENAI_API_KEY"]` 會自動讀取。

---

### 第五步：綁定網域

1. 進入 Service → **Networking** 分頁
2. 點 **Generate Domain** 取得免費子網域（xxx.zeabur.app）
3. 或點 **Custom Domain** 綁定公司自訂網域

---

### 第六步：等待部署完成

Zeabur 會自動：
- 偵測 Python 環境
- 安裝 requirements.txt 的套件
- 用 zbpack.json 的指令啟動 app

通常 **2-3 分鐘**內完成。

---

## 費用說明

| 方案 | 費用 | 適合情況 |
|------|------|---------|
| Free | $0 | 靜態網站，不支援 Streamlit |
| Developer | $5/月起 | 20 人內部使用，夠用 |
| Team | $20/月起 | 流量較大時 |

20 人內部使用，建議 Developer 方案，
實際費用依 CPU/記憶體用量計算，通常 $5-10/月。

---

## 更新程式碼

之後修改 `app.py` 只需要：
```bash
git add .
git commit -m "update"
git push
```

Zeabur 偵測到 GitHub push 會**自動重新部署**，不需要手動操作。

---

## 常見問題

**Q: 部署後顯示錯誤？**
→ 到 Dashboard → Service → **Logs** 查看錯誤訊息

**Q: 環境變數沒有生效？**
→ 加完變數後要點 **Redeploy** 重新部署

**Q: 想換回 Streamlit Cloud？**
→ 兩個平台可以同時存在，secrets 設定方式不同但程式碼一樣

**Q: PORT 設定問題？**
→ zbpack.json 已設定好 `$PORT`，Zeabur 會自動注入，不需要手動改
