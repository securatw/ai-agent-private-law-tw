# AI 代理交易的私法問題：九篇動態論文與 23 個研究題目

AI 代理是能替人下單、回覆、談條件的 AI 程式。它做的交易在臺灣民法上怎麼算？這裡放了九篇論文和 23 個還沒有定論的題目，想幫大家釐清：現階段讓 AI 替自己做事，可以怎麼保護自己。

這九篇是動態論文，寫的是階段性建議。法規變了、實作的經驗多了，或有人指出哪裡不對，內容就跟著更正，每一版都標日期。這是照現在的情況寫的，以後還會再改，歡迎大家一起集思廣益。

我們也希望這些內容能供 AI 代理產業訂自律規範時參考，所以附上一份[自律規範草案](self-regulation/draft.md)。目前沒有提交給任何公會或主管機關。

> 目前狀態
>
> - 九篇都是研究草案，會持續更正。整套這一版的日期是 2026-12-25，各篇自己的日期寫在篇首。沒有投稿，也沒有刊登在任何期刊。
> - 沒有律師或其他人類專家審閱過。
> - 文字由 AI 代理依發起人指示起草。法條比對過全國法規資料庫，從不同立場讀稿的讀者也是 AI。
> - 本研究由省心科技股份有限公司提供。該公司開發 AI 代理交易的系統，對這個主題有利害關係；公開版不寫自家系統的細節，也不拿它當證據。

## 授權條款與修改規則

九篇論文、研究題目和自律規範草案，在授權範圍內可以下載、轉載、翻譯、改寫，商業使用也可以。公開分享時要標示來源和授權；分享改過的版本，還要註明改過，並保留前面的人留下的修改標示。

- 授權條款：創用 CC 姓名標示 4.0（CC BY 4.0），範圍與例外見 [LICENSE.md](LICENSE.md)。
- 修改規則：見 [CONTRIBUTING.md](CONTRIBUTING.md)。

不熟 GitHub 也沒關係：按頁面上的 Code，再按 Download ZIP 就能整包下載；按 Fork 可以複製一份到自己的帳號接著改。

## 九篇論文

| 篇 | 題名 | 這篇在問什麼 | 全文 |
|---|---|---|---|
| 一 | AI 代理表示之歸屬、錯誤與到達：以民法總則為中心 | AI 替人開口做交易時，那些話算誰說的、說錯了怎麼辦、什麼時候算送到？ | [p1](papers/p1.md) |
| 二 | AI 代理締約之成立與履行 | 讓 AI 幫忙下單和處理後續往來，怎樣才算買賣談成，出了狀況又由誰扛？ | [p2](papers/p2.md) |
| 三 | AI 代理締結之契約變更與消滅 | 買賣談好之後，AI 又替人答應改條件，或公司把這個 AI 換掉，原來的約定和發出去的通知還算不算？ | [p3](papers/p3.md) |
| 四 | AI 代理服務契約之定性與責任分界 | 使用者找幾家業者提供 AI 代理時，各家到底答應做什麼，出事時各自要負責哪一段？ | [p4](papers/p4.md) |
| 五 | AI 代理購置之授權範圍與契約效力：以比價、下單、付款與受領之分離為中心 | 只請 AI 幫忙問價錢，它卻一路做到下單、付款、收貨，哪些算使用者自己答應的？ | [p5](papers/p5.md) |
| 六 | AI 代理電子締約之成立時點：以入口進入、已讀、回執與承諾到達之分離為中心 | 雙方都用軟體傳訊息時，一筆買賣是在哪一刻敲定的？ | [p6](papers/p6.md) |
| 七 | AI 代理大量對外交易之危險活動責任：以民法第 191 條之 3 為中心 | AI 在短時間內大量發出訂單、波及交易以外的人時，現行的侵權責任規定用得上嗎？ | [p7](papers/p7.md) |
| 八 | AI 問答介面下之流式定型化契約：定型化性質、個別磋商與版本確認之界線 | 簽約前可以先問 AI、也可以留言提意見，業者事先寫好的條款在法律上會因此不一樣嗎？ | [p8](papers/p8.md) |
| 九 | 業務紀錄構成意思表示之研究：AI 代理協作中的存在、同一與部分 | 系統畫面寫著「已交付」「已授權」「已確認」，在法律上算數嗎，又算在誰身上？ | [p9](papers/p9.md) |

## 產業自律規範草案

[這份草案](self-regulation/draft.md)給業者和公會參考，寫三件事：網站告知、後台狀態和 AI 的回覆怎麼保持一致，自動做出的結果要留什麼底稿，出現異常怎麼更正和回報。每一條都標明是現行法要求、契約裡要寫的事，還是提議的門檻。

它不是任何公會的規範，沒有生效，也沒有律師審閱。

## 接一個研究題目

每一題的全文在 [discussions/](discussions) 資料夾，一題一個檔案，用小寫題號命名，例如 [s1.md](discussions/s1.md)。每一題寫明要找什麼、要交回什麼，並附虛構場景、一個可能是錯的猜想，以及還要查證的事項。多數題目另附現行法條文和 AI 擬的相反見解，有些還沒有。

一個題目對應一則 [issue](https://github.com/securatw/ai-agent-private-law-tw/issues)（GitHub 上的討論串），題號和[網站研究頁](https://securatw.com/conjectures/)相同。想做哪一題，就在那一則留言說你要接。同一題可以好幾個人接，接題沒有約定任何報酬。

## 怎麼引用

引用或轉述時，請寫明版本日期，附上本專案連結。GitHub 頁面上的「Cite this repository」讀的是 [CITATION.cff](CITATION.cff)。

整套：

> 陳柏諭（省心科技股份有限公司），《AI 代理交易的私法問題：九篇動態論文與 23 個研究題目》，2026-12-25 版，https://github.com/securatw/ai-agent-private-law-tw 。

單篇：

> 陳柏諭（省心科技股份有限公司），〈AI 代理締約之成立與履行〉（動態論文，研究草案，2026-12-24 版），https://github.com/securatw/ai-agent-private-law-tw ，papers/p2.md。

## 怎麼提修改

法條抄錯、出處查不到、推論有漏洞，都歡迎指出來。論文可以開 issue 說明，或送 pull request（把你改好的版本送回來，請我們併入）。研究題目請在它的 issue 裡提。細節見 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 這裡不提供法律意見

內容是研究中的問題與看法，場景都是虛構的。它不能當作現行法的說明，也不是個案法律意見。遇到自己的事情，請找律師。

聯絡：hello@securatw.com

開放日期：2026-12-24

## In English

This repository holds nine living papers and 23 research topics, written in Traditional Chinese. They ask private-law questions about AI agents that make transactions under the Civil Code of Taiwan. The aim is to help people see how they can protect themselves when they let AI act for them today. The papers are research drafts. Their suggestions are provisional, and we correct them as the law, practice and comments change. We hope that the industry can use them as a reference when it writes rules for self-regulation. A draft for such rules is included (self-regulation/draft.md). No association has adopted it. Nothing here has been submitted to any industry association or authority. AI agents drafted the texts under the direction of the initiator (version 2026-12-25). No lawyer or other human expert has reviewed them. They have not been submitted to or published in any journal. The provider, 省心科技股份有限公司, develops systems for such transactions, so it has an interest in the subject. Nothing here is legal advice. To the extent copyright exists, the papers, the topic data and the self-regulation draft are licensed under CC BY 4.0. To cite: 陳柏諭（省心科技股份有限公司）, "AI 代理交易的私法問題：九篇動態論文與 23 個研究題目", version 2026-12-25, https://github.com/securatw/ai-agent-private-law-tw.
