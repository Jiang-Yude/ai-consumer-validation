# AI 消費者驗證（AI Consumer Validation）

用 AI 合成消費者，在花錢做市場調查或找真人訪談之前，先用低成本的方式測試你的產品、方案、課程或 landing page 會得到什麼反應。

這個技能包幫你找出：

- 受眾看不懂你在賣什麼的地方
- 哪些人有理由不買，理由是什麼
- 文案、定價、下一步要怎麼修

## 它在做什麼

直接問 AI「這個產品 1 到 5 分你會買嗎」，只會得到平均、安全、沒什麼用的數字。

這個技能包反過來：先讓 AI 扮演一個很具體的人，用第一人稱寫出最直覺的反應（哪裡心動、哪裡懷疑、為什麼不買、會選什麼替代方案），再把這些反應整理成判斷訊號，最後給你真人驗證的下一步。

方法參考自 PyMC Labs 與 Colgate-Palmolive（高露潔）的研究：
[LLMs Reproduce Human Purchase Intent via Semantic Similarity Elicitation of Likert Ratings (arXiv 2510.08338)](https://arxiv.org/abs/2510.08338)

## 怎麼用

1. 下載這個 repo（或複製 `SKILL.md`）。
2. 放進你的 AI 工具技能包資料夾，或直接把 `SKILL.md` 內容貼給支援技能包的 AI（Claude、ChatGPT 等）。
3. 跟它說「AI 消費者驗證：[你的產品／方案／檔案]」就會開始跑。

想多幾家模型一起測，就在後面加「雙軌」或「三軌」：

- 單軌（沒講就是這個）：你平常用的那一家自己跑，快速抓明顯問題
- 雙軌：兩家不同公司的模型各自跑，再互相對照
- 三軌：三家各自跑，再由最會統整的模型總結，留給很重要的頁面或方案

一般聊天網頁叫不動別家模型，雙軌和三軌要自己把題組貼到別家 AI，跑完再貼回來總結。

## 邊界

它不能取代真人訪談、預購、報名、成交或留存。它是真人驗證前的事前測試工具，幫你把明顯的破綻先找出來，不是市場已經驗證的結論。

研究裡那個「九成」指的是「達到真人自己重複作答時的一致程度的九成」，不是「跟真人答案有九成相同」；而且原研究做的是個人清潔用品問卷，套到高單價顧問、課程、企業服務時要自己再驗證。

## 搭配使用

- 真人這一端的訪談與問卷：[real-needs-investigation](https://github.com/Jiang-Yude/real-needs-investigation)

## 授權

MIT License，歡迎自由使用、修改、分享。

---

## 維護者

江昱德（Jiang Yude）<br>
隱性知識提煉師<br>
AI 知識架構師

[知識官網](https://jiangyude.com/) · [Threads](https://www.threads.com/@jiang_yude_coach)
