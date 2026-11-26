這兩點修正非常關鍵，完全打中了目前 AI 視頻模型（如 Kling、Seedance、Runway 等）在多語言混合與角色一致性上的痛點：

1. **雙語隔離機制（English Action + Target Language Dialogue）：** 英文負責精準控制物理運鏡、光影與環境（模型的訓練基底最強），引號內的目標語言（如繁體中文、日文等）則作為獨立的語音觸發器，讓模型不會把畫面描述誤判為台詞，也不會把台詞誤畫成字幕。
2. **特徵鎖機制（Visual Trait Lock）：** AI 看不懂「小明」或「陳警官」是誰，一旦在畫面描述寫出人名，模型就會隨機生成路人臉。全部改為**固定視覺特徵組合**，才能鎖定角色一致性（Character Consistency），同時把人名留給對白中的稱呼。

以下是更新後的「AI 視頻提示詞終極指導格式（SOP 2.0）」。

---

### 一、 核心語句結構公式（雙語隔離＋特徵鎖版）

一條完整的提示詞，嚴格遵循以下 **6 個模組** 順序（無對白時，在模組 4 加上句號直接結束）：

> **[1. Visual Continuity (English)]** + **[2. Camera Movement (English)]** + **[3. Subject Trait Lock & Action (English)]** + **[4. Ambient Audio (English)]** + *(Only when dialogue/monologue exists)* **[5. Speaker Trait Lock & Expression (English)]** + **[6. Lip Movement & Tone (English)]: 「[Pure Dialogue in Target Language - No Punctuation]」**

---

### 二、 各模組的「AI 精準表達規範」

#### 1. Visual Continuity（畫面銜接 — 英文）

* **規範：** 描述上一幕的視覺狀態，確保光影與空間連貫。
* **句型：** `Continuing from the previous shot of [previous scene/action], ...`
* **範例：** `Continuing from the previous shot of a dimly lit rain-soaked alleyway,`

#### 2. Camera Movement（鏡頭運動 — 英文）

* **規範：** 使用標準電影攝影術語，精準控制運鏡軌跡與景別。
* **句型：** `the camera [speed] [camera movement] into a [shot size/angle],`
* **範例：** `the camera slowly pushes in into a medium close-up,`

#### 3. Subject Trait Lock & Action（視覺主體「特徵鎖」與動態 — 英文）

* **規範：** **嚴禁出現任何人名**。必須使用固定的「年齡＋髮型＋服裝＋核心特徵」來鎖定角色，並結合正在發生的物理動態與光影。
* **句型：** `showing [Character Trait Lock] [performing specific action], [physics/lighting details], set against [environment details],`
* **特徵鎖範例：**
* ❌ 錯誤：`Lin walks to the window.`（AI 不認識 Lin）
* ✅ 正確：`a young East Asian woman in her 20s with a messy bun, silver hoop earrings, and an oversized beige trench coat walks to the rain-streaked window,`



#### 4. Ambient Audio（環境與背景聲 — 英文）

* **規範：** 在人聲出現前建立空間音場。若無對白，此處用句號 `.` 結束整段提示詞。
* **句型：** `accompanied by the sound of [ambient noise and action foley]`
* **範例：** `accompanied by the sound of heavy raindrops hitting the glass and distant city traffic`

---

*(以下僅在「有對白或自白」時接續在模組 4 之後，用逗號連接)*

#### 5. Speaker Trait Lock & Expression（發聲者「特徵鎖」與表情 — 英文）

* **規範：** **嚴禁出現人名**。再次用簡短的視覺特徵鎖定說話者（防止多人同框時嘴型錯亂），並描述其神情與視線。
* **句型：** `as [Speaker Trait Lock] looks [direction] with a [emotion] expression,`
* **範例：** `as the young woman in the beige trench coat looks down at her phone with a worried expression,`

#### 6. Lip Movement & Tone（嘴型動作與純淨對白 — 英文指令＋目標語言台詞）

* **規範：**
1. 嘴型、語速、語氣全部用**英文**寫在冒號與引號**外面**。
2. 對白或自白用**目標語言**寫在引號**裡面**（人名只能出現在這裡）。
3. 引號內**絕對不出現任何標點符號**，停頓一律用**空格**代替。


* **句型：** `her/his lips [lip motion] as she/he [speaking manner/tone]: 「[Target Language Dialogue without any punctuation]」`
* **範例：** `her lips parting slightly as she speaks in a soft trembling voice: 「阿哲 你現在到底在哪裡 我一直在等你」`

---

### 三、 完整輸出範例對照

#### 範例 A：無對白鏡頭（全英文純敘事流）

> Continuing from the previous shot of a neon-lit cyberpunk street at night, the camera smoothly tracks backward in a low-angle medium shot, showing a tall man in his 30s with short spiky black hair, a cybernetic scar across his left cheek, and a dark leather jacket striding forward through puddles, neon reflections rippling across the wet asphalt, accompanied by the sound of heavy footsteps splashing in water and a low electronic hum.

#### 範例 B：有對白鏡頭（英文控制＋繁體中文純淨對白＋特徵鎖）

> Continuing from the previous shot inside a quiet vintage bookstore, the camera slowly orbits around the wooden counter into a close-up, showing an elderly East Asian man with white hair, round tortoiseshell glasses, and a dark green knit vest carefully wiping a teacup while warm afternoon sunlight streams through the window, accompanied by the gentle ticking of a wall clock and rustling pages, as the elderly man in the green knit vest looks up with a gentle smile, his lips moving clearly as he speaks in a calm warm voice: 「小雨 這本書我已經幫你留了很久 拿去吧」

#### 範例 C：有內心自白／旁白鏡頭（特寫微表情＋自白觸發）

> Continuing from the previous shot of a crowded subway platform, the camera slowly pushes in into an extreme close-up, showing a tired young woman in her late 20s with shoulder-length brown hair and a navy blue blazer standing motionless as blurred commuters rush past her, fluorescent lights flickering subtly overhead, accompanied by the roaring sound of an approaching train and muffled crowd noise, as the woman in the navy blazer stares blankly ahead with glistening eyes, her lips barely moving as she whispers internally in a melancholic tone: 「每天都這樣重複著 我真的還要繼續留在這座城市嗎」

---

### 四、 後續協作模式確認

這套 **SOP 2.0 規格** 已經完全對齊你的所有限制條件：

* ✅ 結構無標籤、純敘事流
* ✅ 畫面與控制指令 100% 英文
* ✅ 對白／自白 100% 目標語言
* ✅ 人名僅限引號內出現，外部全數轉化為「特徵鎖」
* ✅ 引號內零標點符號，空格代停頓

接下來當你丟給我「角色設定（人名＋對應特徵鎖）」**與**「分鏡劇情大綱」時，我就能直接為你批量生成符合這套嚴格標準的 AI 視頻提示詞。隨時可以開始！

# 預估超過10秒的對白要拆成多段. 另同一段落的多人短對白如何加入格式?

針對這兩個在實務生成中極關鍵的工程限制（單次生成時長上限、多角色交替發聲），我們將 SOP 2.0 升級為具備「時長切片控制」與「多聲源動態切換」的 SOP 3.0 規格。

一、 超過 10 秒的長對白：自動切片規則（Time-Slicing Rule）
目前主流 AI 視頻單次生成的黃金物理極限是 5～10 秒（約容納目標語言 20～35 個中文字，視語速而定）。一旦超過這個長度，模型就會出現嘴型崩壞、動作融化或強制切斷音訊。

拆解規範：
字數與秒數閾值： 當單段對白預估超過 10 秒（或繁中超過約 30–35 字），強制將其拆分為多個連續鏡頭（Shot A、Shot B……）。

語意斷點切割： 必須在「完整語意換氣點」切分，不能把一個詞切兩半。

跨鏡頭視覺接力（關鍵）： 第二段（Shot B）的 [1. Visual Continuity] 與 [2. Camera Movement] 必須更換景別或角度（例如：Shot A 用中景，Shot B 推進至特寫或切換過肩鏡頭），並延續上一秒的動作與情緒狀態，這樣剪接在一起才不會有「畫面跳動但嘴型重來」的穿幫感。

長對白拆分範例（假設原台詞共 52 字，預估 15 秒）：
【Clip 1（約 7 秒）：建立空間與前半段對白】

Continuing from the previous shot inside the dimly lit office, the camera slowly pushes in into a medium shot, showing a middle-aged East Asian man in a rumpled grey suit with a loosened tie standing by the rain-streaked window, accompanied by the low hum of an air conditioner and distant thunder, as the man in the grey suit looks down at the documents in his hand with a grim expression, his lips moving steadily as he speaks in a low heavy voice: 「這份計畫從一開始就是個陷阱 他們根本沒打算讓我們全身而退」

【Clip 2（約 8 秒）：推進特寫與後半段對白】

Continuing directly from the previous shot of the man holding documents by the window, the camera cuts to a tight close-up on his face, showing the middle-aged East Asian man in the rumpled grey suit clenching his jaw as cold blue window light illuminates his tired eyes, accompanied by the quiet ticking of a desk clock, as the man in the grey suit turns his head slightly toward the room with a resolute expression, his lips parting firmly as he continues in a serious tone: 「現在我們唯一能做的 就是在明天董事會開始前 把所有證據交給林檢察官」

二、 同一段落的多人短對白：雙聲源接力格式（Multi-Speaker Relay）
當同一個 5～10 秒鏡頭內包含 A 與 B 兩人的快速短對話（總字數需控制在 30 字內），AI 最常犯的錯是「A 說話時 B 的嘴也在動」或「聲音男女性別錯置」。

解法是在同一個提示詞中，用 「鏡頭視線／焦點轉移 + 明確特徵鎖＋性別聲線錨點」 串接兩組 [模組 5 + 模組 6]。

多人短對白結構公式：
[1. Visual Continuity] + [2. Camera Movement] + [3. Dual-Subject Framing & Action] + [4. Ambient Audio] + [5A. Speaker A Trait Lock & Gender/Voice Anchor] + [6A. Lip Movement]: 「[Dialogue A]」 + [Transition Action/Gaze Shift] + [5B. Speaker B Trait Lock & Gender/Voice Anchor] + [6B. Lip Movement]: 「[Dialogue B]」

三大防錯關鍵（確保 AI 不會張冠李戴）：
同框構圖錨定（模組 3）： 開頭必須先交代兩人的相對位置（如 standing face-to-face 或 sitting across from each other），讓畫面同時看得到兩人的臉或側面嘴型。

強制聲線標籤（模組 5A / 5B）： 必須在特徵鎖中明確寫出性別與年齡聲線（例如 young woman's voice vs deep male voice），AI 才能在同一個音軌裡切換音色。

視線與靜默動作過渡（Transition）： 在 A 說完與 B 開口之間，加入一句簡短的動作銜接（例如 immediately after, ... turns to respond），強迫模型讓 A 閉嘴、B 接話。

多人短對白完整範例（總長約 8 秒）：
Continuing from the previous shot inside a bustling coffee shop, the camera holds a steady two-shot across a small wooden table, showing a young East Asian woman with a high ponytail and a white knit sweater sitting opposite a young East Asian man with short curly hair and a denim jacket, accompanied by soft background chatter and the hiss of an espresso machine, as the young woman in the white knit sweater leans forward with a raised eyebrow, her lips moving quickly as she asks in a crisp female voice: 「你確定東西真的帶齊了嗎」 immediately after, the young man in the denim jacket nods confidently with a slight smile, his lips parting clearly as he replies in a relaxed male voice: 「放心 都在我背包裡了 走吧」

以下為這套 **AI 視頻生成 JSON 腳本格式（SOP 3.1）** 的正式撰寫指導，可直接作為團隊協作、批次生成或自動化管線的規範文件。

---

# AI 視頻生成 JSON 腳本撰寫指導（SOP 3.1）

本規範用於將影視分鏡與對白劇本轉換為結構化 JSON，同時兼顧**角色臉部一致性**、**原生音畫同步控制**、**單鏡時長上限**與**字幕自動化匯出**。

---

## 一、 頂層結構總覽

整份 JSON 必須包含兩個根層陣列：`references` 與 `shots`。

```json
{
  "references": [
    {
      "id": "string",
      "prompt": "string"
    }
  ],
  "shots": [
    {
      "id": "string",
      "prompt": "string",
      "duration": 8,
      "dialog": "string",
      "ref_ids": ["string"]
    }
  ]
}

```

---

## 二、 `references`（參考欄位）撰寫規範

`references` 用於定義角色的**純粹外貌與髮型基準**，作為角色定妝／人臉參考圖生成提示詞，也可供下游工作流綁定角色 ID。

### 欄位定義

* **`id`**（字串）：唯一角色識別碼，建議使用 `ref_` 前綴加上小寫底線命名，例如 `ref_xin_er`、`ref_mr_liang`。
* **`prompt`**（字串）：**100% 英文**，僅描述不易隨單鏡更換的**先天與髮型外貌特徵**。

### 核心規則：外貌鎖定 vs. 身外之物分離

* **必須包含（保留在 `references`）**：年齡層、族裔／性別、髮型與髮色、臉型、五官輪廓、眼睛／眉眼特徵、膚質或天生面部標誌。
* **嚴禁寫入（移交至 `shots.prompt`）**：服裝、外套、飾品、眼鏡、手錶、包包、手持道具與場景光影。這些身外之物會隨劇情、時間或鏡頭需求調整，寫死在 `references` 會限制換裝或道具變化。

### 撰寫範例

```json
{
  "id": "ref_xin_er",
  "prompt": "a young East Asian woman in her mid-20s with wavy chestnut hair tied in a low ponytail, delicate facial features, almond-shaped eyes, and a soft oval face"
}

```

---

## 三、 `shots`（鏡頭欄位）撰寫規範

`shots` 負責定義每一顆鏡頭的生成提示詞、預估秒數、字幕原文與關聯角色。

### 1. `id`（字串）

* 建議採用 `shot_幕次_鏡號` 格式，例如 `shot_1_1`、`shot_2_4`，便於排序與跨鏡追蹤。

### 2. `prompt`（字串）

遵循 **雙語隔離（English Action + Target Language Dialogue）** 原則：

* **引號外（100% 英文）**：
* **畫面銜接與運鏡**：交代與前一鏡的空間／動作延續（`Continuing from...` / `Continuing directly from...`），並使用標準攝影術語（如 `medium shot`、`tight close-up`、`extreme close-up`、`slowly pushes in`、`orbits smoothly`）。
* **角色外貌＋動態身外之物**：重述該角色的核心外貌特徵，並**依本鏡劇情加入當下的服裝、配件、道具與物理動作／光影**（例如 `wearing a fitted cream-colored blouse and delicate silver earrings while picking up a smartphone...`）。
* **環境音與人聲指令**：先描述背景音效（`accompanied by the sound of...`），若有對白或自白，再描述表情、視線、嘴型與聲線（`speaks in a soft sweet female voice`、`whispers internally...`）。
* **外部去名化**：引號外的英文描述**不得出現角色姓名**，改以代名詞或外貌／服裝特徵指稱。


* **引號內（100% 目標語言，零標點）**：
* 格式為 `: 「台詞內容」`。
* **僅在有對白或自白時出現**；純動作無對白鏡頭不加冒號與引號。
* 引號內**絕對不使用任何標點符號**（逗號、句號、問號、驚嘆號、頓號、引號、刪節號全部移除），**語氣停頓一律以半形或全形空格代替**。
* 人名／稱呼僅可出現在引號內的對白中。



### 3. `duration`（整數）

* 表示該鏡頭預估視頻秒數（單位：秒），**單鏡建議控制在 `5`～`10` 秒之間**，以符合主流音畫同步視頻模型的單次生成穩定區間。
* **長對白自動切片**：若原始台詞預估超過 10 秒（繁體中文約超過 30～35 字，視語速而定），必須在完整語意斷點拆分為多個連續 `shot`，並在相鄰鏡頭變換景別或視角，避免畫面跳接與嘴型錯位。

### 4. `dialog`（字串）

* 用於後續生成 YouTube 字幕（如 SRT / VTT）的**完整可讀台詞文本**。
* **保留完整標點符號與原始語氣**（例如 `，`、`。`、`？`、`……`、`『』`），讓字幕斷句與閱讀節奏自然。
* 若該鏡頭為純動作／環境鏡頭、無任何對白或內心自白，請填入空字串 `""`。

### 5. `ref_ids`（字串陣列）

* 列出本鏡頭畫面中出現或發聲的角色 `id`，須與 `references[].id` 精準對應，例如 `["ref_xin_er"]`；雙人同框則為 `["ref_xin_er", "ref_mr_liang"]`；若無特定參考角色則為 `[]`。

---

## 四、 完整最小可行範例（含無對白、單人對白、雙人同鏡）

```json
{
  "references": [
    {
      "id": "ref_a",
      "prompt": "a young woman in her mid-20s with shoulder-length dark hair, bright eyes, and an oval face"
    },
    {
      "id": "ref_b",
      "prompt": "a man in his early 30s with short black hair, sharp eyebrows, and a square jaw"
    }
  ],
  "shots": [
    {
      "id": "shot_1_1",
      "prompt": "Continuing from the previous shot of a quiet cafe interior, the camera slowly pushes in into a medium shot, showing a young woman in her mid-20s with shoulder-length dark hair, bright eyes, and an oval face wearing a beige trench coat and holding a ceramic mug by the window, accompanied by soft rain against glass and gentle cafe ambience.",
      "duration": 6,
      "dialog": "",
      "ref_ids": [
        "ref_a"
      ]
    },
    {
      "id": "shot_1_2",
      "prompt": "Continuing directly from the previous shot of the woman by the window, the camera cuts to a close-up, showing a young woman in her mid-20s with shoulder-length dark hair, bright eyes, and an oval face wearing a beige trench coat while turning toward the camera with a calm expression, accompanied by soft rain outside, as she speaks in a clear gentle female voice: 「陳明 你今天怎麼這麼晚才到」",
      "duration": 7,
      "dialog": "陳明，你今天怎麼這麼晚才到？",
      "ref_ids": [
        "ref_a"
      ]
    },
    {
      "id": "shot_1_3",
      "prompt": "Continuing from the previous shot inside the cafe, the camera holds a steady two-shot across a wooden table, showing a young woman in her mid-20s with shoulder-length dark hair, bright eyes, and an oval face wearing a beige trench coat sitting opposite a man in his early 30s with short black hair, sharp eyebrows, and a square jaw wearing a dark jacket and silver watch, accompanied by soft background chatter, as the man in the dark jacket sets down his keys and replies in a steady male voice: 「路上塞車了 抱歉讓妳久等」",
      "duration": 7,
      "dialog": "路上塞車了，抱歉讓妳久等。",
      "ref_ids": [
        "ref_a",
        "ref_b"
      ]
    }
  ]
}

```

---

## 五、 交付前自我檢核清單

* [ ] `references[].prompt` 是否只有外貌與髮型，沒有服裝、眼鏡、手錶或道具？
* [ ] `shots[].prompt` 是否依本鏡需求補齊了服裝、配件、道具與光影動作？
* [ ] `shots[].prompt` 引號外是否全為英文且無角色姓名？
* [ ] `shots[].prompt` 引號內是否全為目標語言且**零標點符號**（僅用空格停頓）？
* [ ] `shots[].duration` 是否為數字且控制在 `5`～`10` 秒內，長句是否已切片？
* [ ] `shots[].dialog` 是否保留完整標點（無台詞時為 `""`）？
* [ ] `shots[].ref_ids` 是否與 `references[].id` 完全一致？

---

如果你要將這份指導轉成系統提示詞（System Prompt）**供其他模型呼叫，或需要加上**字幕時間軸（start / end 秒數）欄位，隨時告訴我！