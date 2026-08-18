# business-deck skills — 設計基礎

本文件萃取自 open-slide 原生的 `packages/core/skills/`(create-slide、slide-authoring、
create-theme、apply-comments、current-slide),作為 `skills/business-deck/` 下三個新
skill 的共同設計依據。開工前先讀這份文件。

## 目標三個 skill

1. `template-from-reference` — 讀一份參考投影片,萃取架構編排、用字句型,產出可複用模板規格
2. `build-slide-grill-me` — 依模板 + grill-me 五原則拷問後,製作嚴謹商業報告投影片
3. `exec-review` — 以主管視角審查排版整齊、用字精簡、資訊完整度

## 從原生 skills 萃取的精神

### 1. 職責單一、互相引用不複述
每個 skill 只管一件事,需要別的知識就在文中寫「讀 X skill」,不要複製貼上內容。
三個新 skill 的分工:
- `template-from-reference` 產出模板規格(文件)
- `build-slide-grill-me` 讀模板規格 + 呼叫 grill-me 拷問 + 呼叫 open-slide 原生
  `create-slide`/`slide-authoring` 完成實際頁面撰寫
- `exec-review` 只審查,不動手改——如同 `review-animations` 的定位("預設打回,核准需
  掙得"),發現問題時交還給 `build-slide-grill-me` 或使用者決定是否修

### 2. AskUserQuestion 的两种模式,刻意分流
- `create-slide` Step 2 是「一次性多問」:單一 `AskUserQuestion` call 內塞多個必答題,
  每個選項給具體可想像的方案（vibe + 視覺線索),標「(Recommended)」。
- 我們的 grill-me 刻意採**相反模式**:一次只問一題,問完暫停等回應。這是使用者明確要求
  的差異化設計,不是疏漏——原因是 grill-me 針對的是「決策樹分支」的深度拷問,認知負荷
  必須降到最低,不能像原生 skill 那樣一次攤開全部問題。
- 但兩者共通:每個問題都要附「AI 建議答案 + 理由」,讓使用者用「審查提案」而非「面對
  空白提示詞」的方式回答——這點 grill-me 原則 4 與 create-slide 完全一致,直接沿用。

### 3. 嚴格 Step-by-Step 流程,步步有明確產出
仿照 create-slide(選主題→澄清需求→定 id→規劃結構→定視覺方向→寫檔→自我審查→交付)
的節奏設計三個 skill 各自的步驟清單。

### 4. 事實靠查閱,決策才發問（grill-me 原則 3 的既有先例）
- `current-slide` skill：使用者說「這一頁」時,先讀 `current.json` 取得事實,絕不用
  `AskUserQuestion` 問「你在哪一頁」。
- `create-theme` Step 2：如果使用者提供了既有 slide 或圖片,直接讀取萃取,不得憑空捏造
  調色盤或字體。
- 對應到 `build-slide-grill-me`:任何能從已上傳的參考資料、公司既有 `themes/`、目標
  slide 現有內容中查到的事實(數字、既有主題色、既有頁數限制),必須先用 Read/Grep 查,
  不得問使用者。只有真正無法從資料推得的「決策」（例如「這頁該不該拆成兩頁」「風險段落
  要不要獨立成一節」)才進入 grill-me 問答。

### 5. 可執行的自我審查 checklist 收尾
每個 skill 結尾都要有 `- [ ]` checklist,把隱性品質要求變顯性。`exec-review` 本身就是
一份放大版的自我審查 checklist,可直接參考 `slide-authoring` 的「Self-review before
finishing」清單結構(結構正確性 → 排版紀律 → 資產存在性)延伸成「資訊表達精確 → 排版
整齊 → 用字精簡 → 無資訊遺漏」四大類。

### 6. 明確的 Anti-patterns 列表
用 ❌ 具體反例比空泛原則好執行。三個 skill 都要有這節。

### 7. 模板產出 = 成對文件 + 固定 section 順序
`create-theme` 產出 `<id>.md`(文件)+ `<id>.demo.tsx`(可執行預覽),section 順序固定
(Palette/Typography/Layout/Fixed components/Motion/Aesthetic/Example usage)。

`template-from-reference` 直接沿用這個骨架,產出：
- `templates/<id>.md` — 架構編排規格(章節順序、每頁角色、資訊密度、用字句型規則)
- 章節順序建議固定為：**Structure(頁面角色與順序)→ Density(每頁資訊密度上限)→
  Language(用字句型：句長、語氣、術語慣例、主動被動)→ Layout notes(排版慣例)→
  Example outline(套用範例)**
- 不需要 `.demo.tsx`——因為這是「商業報告文字/結構模板」而非視覺主題,但如果參考投影片
  的視覺設計也值得留存,可另外呼叫原生 `create-theme` skill 產出配對的視覺主題,兩者互相
  連結而不重複。

### 8. 技術細節拆到 references/,主文件只留摘要 + 索引
`slide-authoring` 把 Steps/Transitions/Morph 等拆到 `references/*.md`。
`build-slide-grill-me` 若決策樹很長,拆成 `references/grill-tree.md`(決策樹分支範本、
常見 edge case 清單)、`references/grill-etiquette.md`(五原則的問答話術範例)。

## 可直接借用的具體工具

- **Vertical budget 算法**(`usable height = 1080 − padding×2`,
  `element height = font_size × line_height × lines`)——`exec-review` 判斷「排版整齊、
  有無溢出/擁擠」時直接複用這套公式覆核每頁。
- **`meta.createdAt` 用 Bash 取真實時間戳**——體現「事實靠查閱」,grill-me 任何時間戳/
  既有數據都比照辦理,不得憑記憶編造。
- **一律使用 kebab-case id、檢查既有目錄避免碰撞**——`template-from-reference` 產出的
  `templates/<id>.md`、`build-slide-grill-me` 產出的 `slides/<id>/` 都比照辦理。

## 與 grill-me 五原則的對應關係

| 原則 | 對應到 skill 設計 |
|---|---|
| 1. 決策樹建模 | `build-slide-grill-me` 動工前先在內部（或 `references/grill-tree.md`）列出本次報告的決策樹,逐分支走訪,含 edge case |
| 2. 一次只問一個問題 | 與 create-slide 的「一次多問」模式刻意相反,每題用單獨一次 `AskUserQuestion`,問完等回應才問下一題 |
| 3. 事實靠查閱,決策才發問 | 呼應 `current-slide` / `create-theme` 的既有做法,查得到的先用 Read/Grep 查 |
| 4. 提供建議解答 | 呼應 `create-slide` Step 2 的「(Recommended)」+ 理由寫法 |
| 5. 確認後才動工 | 呼應 `create-slide`「先問四題鎖定方向,再寫檔」的節奏,但拉長到「決策樹全部分支有共識」才能進入 `slide-authoring` 實際寫碼 |

## 下一步

依此文件呼叫 `skill-creator`,依序建立：
1. `template-from-reference`
2. `build-slide-grill-me`
3. `exec-review`
