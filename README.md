# 桌遊規則裁判助理（Agent＋RAG）

玩黑白棋、五子棋、象棋暗棋有爭議時，用平常的說法提問，App查規則後裁決，並附上規則原文供核對。

- 雲端網址：https://a113222011-hgbmbh2xjdw89wcndh8ylp.streamlit.app/
- Repo：https://github.com/a113222016-cyber/a113222011
- [SPEC.md](SPEC.md)｜[期末驗收表.md](期末驗收表.md)｜[AI使用紀錄.md](AI使用紀錄.md)

## 1 功能

| 功能 | 例子 |
|---|---|
| 規則裁決 | 五子棋連六顆算贏嗎？ |
| 多步驟裁決 | 暗棋炮吃掉將之後對方不能動，誰贏？ |
| 裁決單草稿 | 卒吃了相鄰的帥，幫我開裁決單 |
| 不亂猜 | 「我這一步可以吃嗎？」→ 說明缺什麼資訊 |

**哪裡是RAG**：`search_rules`把該遊戲的規則段落做Embedding與cosine排名，取前3段。
**哪裡是Agent**：模型決定查哪個遊戲、查幾次、要不要開裁決單；程式負責檢查參數、次數上限與引用。

## 2 架構

```text
問題 → Responses（兩個工具）→ check_call＋stop_reason → search_rules 或 draft_ruling_card
            ↑________________ 工具結果交回（最多5輪）______________|
        不再用工具 → check_answer → 畫面
```

| 檔案 | 內容 |
|---|---|
| `app.py`第1節 | RAG函式（沿用第11週）與`load_chunks` |
| 第2節 | 兩個工具 |
| 第3節 | 上限、給模型的規則、檢查、`run_agent` |
| 第4、5節 | 畫面 |
| `data/` | 三種遊戲的規則 |

## 3 使用方式

### 本機執行（Windows PowerShell）

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
copy .env.example .env
.\.venv\Scripts\python.exe -m streamlit run app.py
```

在`.env`填`OPENAI_API_KEY`。

### 部署到Streamlit Community Cloud

1. 在GitHub建Repo，把本資料夾的內容放在最上層（`app.py`在根目錄）。
2. 確認Repo裡**沒有**`.env`和`.streamlit/secrets.toml`。
3. 到 share.streamlit.io 用GitHub登入，建立新App，選Repo與分支，Main file path填`app.py`。
4. 在進階設定的Secrets貼上`.streamlit/secrets.example.toml`的內容，換成真的金鑰。
5. 部署完用**沒登入的無痕視窗**打開網址，問一題確認，再把網址填到本頁最上方。

## 4 限制

- 只支援三種遊戲，且是本組採用的版本；其他地方的玩法可能不同。
- 每題獨立，不記得上一題。
- 看不到盤面，只能依使用者的文字描述判斷。
- 程式只檢查引用的段落確實查過，**不保證裁決內容正確**，請展開原文核對。
- 40次請求上限以session計算，重新整理會重算；費用保護要靠OpenAI後台的用量上限。

## 5 成本估算

單價（查詢日期2026-12-23，OpenAI官方頁面）：gpt-5.4-mini 輸入US$0.75、輸出US$4.50／百萬token；text-embedding-3-small US$0.02／百萬token（此項取自第三方價格彙整頁，繳交前請到官方頁面確認）。

下表的token數是2026-12-24雲端實測值（單次紀錄），費用＝token數×上述單價。

| 情況 | 實測token（輸入／輸出） | 請求次數 | 估計費用 |
|---|---|---:|---:|
| 範圍外、資訊不足（不查規則） | 733／54 | 1 | 約US$0.0008 |
| 查1次就回答 | 1,949／106 | 3 | 約US$0.0019 |
| 查1次＋裁決單 | 3,190／135 | 4 | 約US$0.0030 |
| 查2次（多步驟） | 3,615／155 | 5 | 約US$0.0034 |

Embedding金額極小，未列入。
