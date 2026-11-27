# AI 視頻提示詞與 JSON 腳本規範（SOP 3.2）

## 一、 核心設計原則

1. **雙語隔離（English Action + Target Language Dialogue）**
* 引號外（100% 英文）：控制運鏡、構圖、物理動作、光影、環境音、嘴型與聲線。
* 引號內（100% 目標語言）：作為語音觸發器，**絕對不出現任何標點符號**，停頓一律以空格代替；角色姓名／稱呼僅可出現在此。


2. **全面外觀鎖定（Visual Trait Lock，去名化）**
* 角色、關鍵道具、背景皆以可觀測的視覺特徵鎖定，不在英文畫面描述中寫入人名、專有品牌或抽象代號。


3. **時長切片與雙聲源接力**
* 單鏡控制在 5～10 秒；預估超過 10 秒（繁中約 30–35 字以上）的對白須在語意斷點拆分為連續鏡頭並變換景別／視角。
* 同鏡多人短對白须交代相對空間位置、標註性別聲線並加入視線／動作轉移，避免嘴型與聲線錯亂。


4. **每鏡必鎖定至少一個背景**
* 每個 `shot` 的 `ref_ids` 都必須至少包含一個場景背景 ID，確保空間與光影可追溯。



---

## 二、 提示詞敘事結構（SOP 2.0 / 3.0 規則）

### 1. 單人／無對白鏡頭結構

`[1. Visual Continuity (EN)] + [2. Camera Movement (EN)] + [3. Subject & Prop Trait Lock + Action + Environment (EN)] + [4. Ambient Audio (EN)]`
（若有對白或自白，於模組 4 後接續：）
`+ [5. Speaker Trait Lock & Expression (EN)] + [6. Lip Movement & Tone (EN)]: 「[Target Language Dialogue - No Punctuation]」`

* **無對白鏡頭**：在模組 4 加上句號 `.` 結束，不加冒號與引號。
* **長對白拆分（超過 10 秒）**：拆為多個連續 `shot`，相鄰鏡頭調整景別或角度（如 `medium shot` 切至 `tight close-up` 或反向／側拍），延續動作與情緒。

### 2. 同鏡雙聲源短對白結構（總長建議 5～10 秒，台詞總字數約 30 字內）

`[1. Visual Continuity] + [2. Camera Movement] + [3. Dual-Subject & Prop Framing + Action + Environment] + [4. Ambient Audio] + [5A. Speaker A Trait Lock & Gender/Voice Anchor] + [6A. Lip Movement]: 「[Dialogue A]」 + [Transition Action/Gaze Shift] + [5B. Speaker B Trait Lock & Gender/Voice Anchor] + [6B. Lip Movement]: 「[Dialogue B]」`

* 模組 3 須明確寫出兩人相對位置（如 `standing face-to-face`、`sitting across from each other`）。
* 模組 5A / 5B 須明確寫出性別與年齡聲線（如 `crisp female voice`、`low male voice`）並以視線或動作過渡切換發聲者。

---

## 三、 JSON 腳本結構（SOP 3.1 升級版）

```json
{
  "references": [
    {
      "id": "string",
      "type": "character | prop | environment",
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

### 1. `references` 欄位規範

* `id`：唯一識別碼，建議加上類別前綴與小寫底線，例如 `ref_char_lin`、`ref_prop_locket`、`ref_env_alley`。
* `type`：固定為 `"character"`、`"prop"` 或 `"environment"` 之一，方便下游工作流分類管理。
* `prompt`（100% 英文）：只寫核心視覺外觀，**不寫名稱或外部劇情變數**：
* **角色（`character`）**：年齡層、族裔／性別、髮型與髮色、臉型、五官輪廓、眼睛／眉眼特徵、膚質或天生面部標誌。**不寫**當鏡服裝、飾品、眼鏡、手錶、包包或手持道具（移至 `shots[].prompt`）。
* **關鍵道具（`prop`）**：材質、形狀、尺寸比例、顏色、表面紋理與獨特結構細節（如 `an antique tarnished brass pocket watch with a cracked glass cover and Roman numerals`）。**不寫**角色名或劇情用途。
* **場景背景（`environment`）**：空間類型、建築／自然結構、主要材質、陳設佈局與基礎光影氛圍（如 `a narrow rain-slicked urban alleyway at night lined with brick walls, rusted pipes, and glowing neon signs`）。



### 2. `shots` 欄位規範

* `id`：建議 `shot_幕次_鏡號`，例如 `shot_1_1`、`shot_1_2`。
* `prompt`：遵循雙語隔離與外觀鎖定；若涉及關鍵道具或特定背景，須在英文描述中以該道具／背景的視覺外觀融入畫面與互動，不可只寫道具代號或人名。
* `duration`：整數（秒），建議 `5`～`10` 秒。
* `dialog`：字幕用完整台詞（含標點符號，如 `，`、`？`、`。`、`……`）；無對白或純內心獨白若不需外顯字幕可依專案約定處理（無台詞時填 `""`）。
* `ref_ids`：字串陣列，**至少包含 1 個 `environment` 的 `id**`，並列出該鏡出現或互動的角色與關鍵道具 `id`。

---

## 四、 完整範例（含角色、關鍵道具、背景、無對白、單人對白、雙人同鏡）

```json
{
  "references": [
    {
      "id": "ref_char_woman",
      "type": "character",
      "prompt": "a young East Asian woman in her mid-20s with shoulder-length dark hair, bright almond eyes, and a soft oval face"
    },
    {
      "id": "ref_char_man",
      "type": "character",
      "prompt": "a man in his early 30s with short black hair, sharp eyebrows, and a square jaw"
    },
    {
      "id": "ref_prop_watch",
      "type": "prop",
      "prompt": "a vintage silver pocket watch with a scratched round casing, delicate chain, and pale dial"
    },
    {
      "id": "ref_env_cafe",
      "type": "environment",
      "prompt": "a quiet corner of a wooden cafe with rain-streaked glass windows, warm pendant lamps, and dark timber tables"
    }
  ],
  "shots": [
    {
      "id": "shot_1_1",
      "prompt": "Continuing from the previous shot inside a quiet corner of a wooden cafe with rain-streaked glass windows, warm pendant lamps, and dark timber tables, the camera slowly pushes in into a medium shot, showing a young East Asian woman in her mid-20s with shoulder-length dark hair, bright almond eyes, and a soft oval face wearing a beige trench coat and holding a vintage silver pocket watch with a scratched round casing, delicate chain, and pale dial by the window, soft rain tapping the glass and warm lamp light glinting off the metal, accompanied by the sound of gentle rain against glass and soft cafe ambience.",
      "duration": 6,
      "dialog": "",
      "ref_ids": [
        "ref_env_cafe",
        "ref_char_woman",
        "ref_prop_watch"
      ]
    },
    {
      "id": "shot_1_2",
      "prompt": "Continuing directly from the previous shot inside a quiet corner of a wooden cafe with rain-streaked glass windows, warm pendant lamps, and dark timber tables, the camera cuts to a close-up, showing a young East Asian woman in her mid-20s with shoulder-length dark hair, bright almond eyes, and a soft oval face wearing a beige trench coat while resting a vintage silver pocket watch with a scratched round casing, delicate chain, and pale dial on the dark timber table and looking up calmly, accompanied by soft rain outside, as the woman in the beige trench coat looks toward the entrance with a gentle expression, her lips moving softly as she speaks in a clear gentle female voice: 「陳明 你今天怎麼這麼晚才到」",
      "duration": 7,
      "dialog": "陳明，你今天怎麼這麼晚才到？",
      "ref_ids": [
        "ref_env_cafe",
        "ref_char_woman",
        "ref_prop_watch"
      ]
    },
    {
      "id": "shot_1_3",
      "prompt": "Continuing from the previous shot inside a quiet corner of a wooden cafe with rain-streaked glass windows, warm pendant lamps, and dark timber tables, the camera holds a steady two-shot across a dark timber table, showing a young East Asian woman in her mid-20s with shoulder-length dark hair, bright almond eyes, and a soft oval face wearing a beige trench coat sitting opposite a man in his early 30s with short black hair, sharp eyebrows, and a square jaw wearing a dark jacket and silver wristwatch with a vintage silver pocket watch with a scratched round casing, delicate chain, and pale dial lying between them, accompanied by soft background chatter, as the man in the dark jacket sets down his keys and speaks in a steady male voice: 「路上塞車了 抱歉讓妳久等」 immediately after, the woman in the beige trench coat tilts her head with a slight smile, her lips parting clearly as she replies in a crisp female voice: 「先坐下吧 我們慢慢說」",
      "duration": 8,
      "dialog": "路上塞車了，抱歉讓妳久等。／先坐下吧，我們慢慢說。",
      "ref_ids": [
        "ref_env_cafe",
        "ref_char_woman",
        "ref_char_man",
        "ref_prop_watch"
      ]
    }
  ]
}

```

---

## 五、 交付前自我檢核清單

* [ ] `references[]` 是否清楚標示 `type`（`character` / `prop` / `environment`），且 `prompt` 皆為英文外觀描述、不含專有名稱？
* [ ] 角色 `prompt` 是否僅保留先天與髮型外貌，未寫入當鏡服裝、配件或手持道具？
* [ ] `shots[].ref_ids` 是否**每個鏡頭都至少包含一個背景 ID**，且與 `references[].id` 完全一致？
* [ ] `shots[].prompt` 引號外是否全為英文且無角色／道具／背景名稱，並以固定外觀描述融入畫面？
* [ ] `shots[].prompt` 引號內是否全為目標語言且**零標點符號**（停頓僅用空格）？
* [ ] `shots[].duration` 是否控制在 5～10 秒，超過 10 秒的對白是否已完成切片與景別／視角變化？
* [ ] `shots[].dialog` 是否保留完整標點符號（無台詞時為 `""`）？