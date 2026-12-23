# 周映妤

<p align="center">
  <em>醫學資訊背景的軟體開發者，專注於網頁開發與生成式 AI 應用</em>
</p>

<div align="center">
  <img alt="專長：後端與 RAG" src="https://img.shields.io/badge/專長-後端與%20RAG-4C51BF" />
  <img alt="領域：醫療資訊" src="https://img.shields.io/badge/領域-醫療資訊-2ea44f" />
  <img alt="證照：醫務管理師" src="https://img.shields.io/badge/證照-醫務管理師-fe7d37" />
</div>

---

## 💼 經歷

| 職稱 | 單位 | 期間 |
|------|------|------|
| 實習軟體工程師 | 哲煜科技 | 2026.08 – 2026.10 |

**公司內部 EIP 系統**

- 開發新功能：加班申請、彈性工時申請、部門聚會申請、值日生輪值表
- 系統重構：把各申請單重複實作的簽核流程、審核人解析、Teams 通知卡片抽成共用模組，並修正工時判斷錯誤
- 用 Power Automate 串接 SharePoint 與 Teams，自動化簽核通知流程

**外部專案（當舖系統、汽車 App）**：負責後端 API 與後台開發

- 依 DDD 分層架構開發，實作 SSE 即時推送、S3 檔案上傳、稽核日誌
- 以 SDD／TDD 流程開發，使用 Swagger 測試 API，透過 CI/CD 部署

## 🛠️ 使用過的技術

| 類別 | 技術 |
|------|------|
| 前端與 App | HTML、CSS、JavaScript、Angular、Flutter、Android Studio |
| 後端 | Python、PHP（Laravel）、RESTful API、Redis、Power Automate |
| 資料庫與雲端 | MySQL、SQLite、Firebase、Supabase、Azure、Cloudflare |
| 生成式 AI | LLM、RAG、LangChain、LangGraph、n8n |
| 資料分析與機器學習 | Python、R、TensorFlow/Keras、PyTorch |

## 🚀 精選專案

### 護理資訊系統 AI 客服（大三專題，2025.09 – 2026.06）

協助護理人員快速取得系統操作指引的 AI 客服，三人團隊，個人貢獻 40%。

- **第一版（Web）**：負責建置 RAG 問答、向量資料庫與關聯式資料庫，並完成前端頁面、帳號權限、知識庫管理與問題追蹤
- **第二版（LINE + n8n）**：負責資料前處理，把系統操作影片整理成結構化文件；建置圖片辨識流程，用兩個 AI Agent 擷取截圖中的錯誤訊息，再透過 RAG 產生操作指引
- 完成 FAQ 查詢、報修進度查詢與 Gmail 通知功能

### 醫療 AI 實作

| 主題 | 方法 | 結果 |
|------|------|------|
| [乳癌良惡性分類](https://github.com/evelynchou1220-beep/1029_breast-cancer-classification) | LDA、QDA、SVM 比較（R） | RBF-SVM 測試集 F1 0.988 |
| 心電圖異常偵測（五類） | 1D 殘差網路 + Focal Loss | 測試集 macro F1 約 0.94 |
| 皮膚病變分類（七類） | EfficientNetB0 遷移學習 | 測試集 macro F1 0.65（自建 CNN 為 0.53） |
| 眼底血管分割 | 簡化 U-Net | 驗證集 Dice 0.77 |

### 其他專案

- **[盤前雷達](https://github.com/evelynchou1220-beep/premarket-radar)**：台股開盤前的 AI 多空分析網站，用 GitHub Actions 每個開盤日自動抓資料、產生預測，收盤後再對答案統計命中率
- **[喵皇御前問答](https://github.com/evelynchou1220-beep/1029HW7)**：貓咪飼養 RAG 對話機器人，用 FAISS 檢索加 Cross-Encoder 重排，回答附上出處
- **文藝導覽微服務**：用 Flutter 串接台北市資料大平台 API（2025 台北秋季程式設計節 城市通微服務大黑客松）

## 🎓 學歷

- **輔仁大學**：醫學資訊創新與應用學士學位學程

## 🏆 證照與成果

- 醫務管理師證照（2025.12）
- iThome：2024 鐵人賽完賽（Azure 雲端）、2025 30 天自主學習（大型語言模型與 RAG）

---

<div align="center">

📫 evelynchou1220@gmail.com

</div>
