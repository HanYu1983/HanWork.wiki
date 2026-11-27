你的思路非常清晰，且切中了「小說轉視頻（Novel-to-Video）」最核心的兩個痛點：**音畫同步與節奏控制**，以及**跨鏡頭的角色與資產一致性（Consistency）**。

以「聲音單元」作為分段基準，能確保配音、音效與畫面節奏咬合；而在第一階段就先做「狀態推論與上下文回溯（如外骨骼裝甲的延續性判斷）」，能避免第二階段寫出前後矛盾的生圖/生影提示詞（Prompt）。

下面先為你設計一套**第一階段的 JSON 結構規範與範例**，並提供**第二階段的提示詞撰寫框架**。由於你尚未提供具體的小說片段，我先用一個帶有「外骨骼裝甲」與「無對白環境音」的科幻短片段作為示範，方便你直接套用或修改。

---

### 一、 第一階段：聲音分段、一致性推論與 JSON 結構設計

在第一階段，每一個片段（Segment）建議包含以下核心欄位：

* **`segment_id` 與 `time_range**`：控制單段時長上限為 `10` 秒，並確保前後段首尾相接。
* **`audio_unit`**：明確標示是 `dialogue`（對白）、`monologue`（自白/旁白）或 `ambient_music`（白噪聲/音樂填充），並估算時長。
* **`source_text`**：保留小說原始文本；若為純環境音/音樂填充，則標記為 `null` 並在 `audio_unit.sound_design` 說明填充內容。
* **`participants`**：列出該段出現的角色，拆解其 `costume`（服裝）與 `accessories`（配件）。
* **`consistency_audit`（一致性稽核）**：針對前一段已存在的關鍵裝備/服裝，若本段文本未提及且無明確移除/轉場，預設推論延續（`inferred_continuation`）；若經回溯上下文判斷不應存在，則將 `should_persist` 設為 `false` 並在 `audit_reason` 寫明理由。

#### 第一階段 JSON 範例

```json
{
  "stage": 1,
  "title": "走廊突襲與通訊確認（示範片段）",
  "max_segment_duration_sec": 10,
  "segments": [
    {
      "segment_id": "seg_001",
      "time_range": {
        "start_sec": 0,
        "end_sec": 6,
        "duration_sec": 6,
        "connects_to_next": true
      },
      "audio_unit": {
        "type": "dialogue",
        "speaker": "林默",
        "estimated_duration_sec": 6,
        "sound_design": "低沉男聲對白，伴隨輕微伺服馬達運作聲"
      },
      "source_text": "「別出聲，氣閘門後面的東西不是巡邏機器人。」林默壓低聲音，右臂上的外骨骼裝甲發出極輕微的液壓嘶鳴。",
      "participants": [
        {
          "character": "林默",
          "role_state": "警戒、壓低身形",
          "costume": "深灰防撕裂作戰內襯、黑色戰術背心",
          "accessories": [
            "MK-IV 軍用外骨骼裝甲（含右臂液壓關節與肩部護甲）",
            "戰術腰帶與備用彈匣",
            "單邊戰術目鏡"
          ]
        }
      ],
      "consistency_audit": {
        "checked_items": [
          {
            "item": "MK-IV 軍用外骨骼裝甲",
            "status_in_prev_segment": "present",
            "mentioned_in_current_text": true,
            "transition_or_removal_explicit": false,
            "should_persist": true,
            "inference_mode": "explicit_in_text",
            "audit_reason": "小說原文明確提及右臂外骨骼裝甲發出液壓嘶鳴，裝備處於穿戴狀態。"
          }
        ]
      }
    },
    {
      "segment_id": "seg_002",
      "time_range": {
        "start_sec": 6,
        "end_sec": 14,
        "duration_sec": 8,
        "connects_to_next": true
      },
      "audio_unit": {
        "type": "ambient_music",
        "speaker": null,
        "estimated_duration_sec": 8,
        "sound_design": "低頻白噪聲（通風管氣流聲）混合懸疑合成器長音"
      },
      "source_text": null,
      "audio_fill_note": "此處無對白或自白，以走廊低頻白噪聲與緊張氛圍音樂填充，銜接林默警戒觀察的畫面。",
      "participants": [
        {
          "character": "林默",
          "role_state": "屏息聆聽、緩慢移動至掩體後方",
          "costume": "深灰防撕裂作戰內襯、黑色戰術背心",
          "accessories": [
            "MK-IV 軍用外骨骼裝甲（含右臂液壓關節與肩部護甲）",
            "戰術腰帶與備用彈匣",
            "單邊戰術目鏡"
          ]
        }
      ],
      "consistency_audit": {
        "checked_items": [
          {
            "item": "MK-IV 軍用外骨骼裝甲",
            "status_in_prev_segment": "present",
            "mentioned_in_current_text": false,
            "transition_or_removal_explicit": false,
            "should_persist": true,
            "inference_mode": "inferred_continuation",
            "audit_reason": "本段為純白噪聲與音樂填充，無場景跳轉或卸除裝甲描寫，依一致性規則推論外骨骼裝甲繼續穿戴。"
          }
        ]
      }
    },
    {
      "segment_id": "seg_003",
      "time_range": {
        "start_sec": 14,
        "end_sec": 22,
        "duration_sec": 8,
        "connects_to_next": false
      },
      "audio_unit": {
        "type": "monologue",
        "speaker": "林默",
        "estimated_duration_sec": 8,
        "sound_design": "內心自白（帶輕微耳機通訊濾波音色），背景保留低頻白噪聲"
      },
      "source_text": "（如果能源核心撐不到安全屋，我就得在這裡把它拆下來當誘餌了。）",
      "participants": [
        {
          "character": "林默",
          "role_state": "凝重思索、眼神掃視走廊盡頭",
          "costume": "深灰防撕裂作戰內襯、黑色戰術背心",
          "accessories": [
            "MK-IV 軍用外骨骼裝甲（含右臂液壓關節與肩部護甲）",
            "戰術腰帶與備用彈匣",
            "單邊戰術目鏡"
          ]
        }
      ],
      "consistency_audit": {
        "checked_items": [
          {
            "item": "MK-IV 軍用外骨骼裝甲",
            "status_in_prev_segment": "present",
            "mentioned_in_current_text": false,
            "transition_or_removal_explicit": false,
            "should_persist": true,
            "inference_mode": "context_verified_continuation",
            "audit_reason": "自白提到『撐不到安全屋才拆下來當誘餌』，回溯上下文確認目前尚未拆解，因此裝甲仍應繼續存在。"
          }
        ]
      }
    }
  ]
}

```

---

### 二、 第二階段：根據第一階段結果撰寫提示詞（Prompt）

第二階段直接讀取第一階段的 JSON，把 `participants`（已通過一致性稽核的服裝與配件）、`role_state` 與 `audio_unit` 轉化為**可直接餵給 AI 視頻生成工具（如 Kling、Runway、Sora、Veo 等）或分鏡生圖 + 圖生影管線**的提示詞。

建議每個段落產出兩組資訊：

1. **視覺與鏡頭提示詞（Visual / Video Prompt）**：鎖定角色外觀、服裝、配件、動作與光影，避免模型「忘記」外骨骼裝甲或亂改配件。
2. **音訊與節奏提示詞（Audio / Pacing Note）**：標記時長（小於等於 10 秒）、對白/自白內容或白噪聲/音樂填充，以及與前一段的銜接方式。

#### 第二階段提示詞範例（對應上方 `seg_001` ～ `seg_003`）

* **`seg_001`（0s–6s｜6秒｜對白）**
* **畫面提示詞：** `Medium close-up of a tense male operative named Lin Mo crouching in a dimly lit sci-fi corridor, wearing a dark grey ripstop tactical shirt, black tactical vest, single-eye tactical monocle, tactical belt with spare magazines, and a heavy MK-IV military exoskeleton armor with mechanical hydraulic joints on his right arm and shoulder guards. Subtle hydraulic hiss and cautious posture, cinematic sci-fi lighting, shallow depth of field, consistent character design, 6 seconds.`
* **聲音與銜接：** 對白：「別出聲，氣閘門後面的東西不是巡邏機器人。」（低沉男聲＋輕微液壓聲）；尾韻自然銜接 `seg_002`。


* **`seg_002`（6s–14s｜8秒｜白噪聲/音樂填充）**
* **畫面提示詞：** `Tracking shot from behind and slightly to the side of Lin Mo moving slowly toward cover in a shadowy sci-fi corridor, keeping identical appearance: dark grey tactical shirt, black vest, single-eye monocle, belt with pouches, and MK-IV exoskeleton armor on right arm and shoulders. Holding breath, alert eyes scanning ahead, moody atmospheric rim light, smooth continuation from previous shot, 8 seconds.`
* **聲音與銜接：** 無對白；以低頻通風管白噪聲＋懸疑合成器長音填充，承接 `seg_001` 動作並帶出 `seg_003` 的緊張感。


* **`seg_003`（14s–22s｜8秒｜自白）**
* **畫面提示詞：** `Close-up on Lin Mo's focused, troubled face in the dim sci-fi corridor, maintaining exact costume and gear: dark grey tactical shirt, black vest, single-eye tactical monocle, and MK-IV exoskeleton armor visible on shoulder and right arm frame. Eyes scanning down the corridor in deep thought, subtle breathing motion, cinematic film grain, consistent outfit and accessories, 8 seconds.`
* **聲音與銜接：** 自白：「如果能源核心撐不到安全屋，我就得在這裡把它拆下來當誘餌了。」（內心獨白＋低頻白噪聲底噪）；接續 `seg_002` 鏡頭。



---

### 三、 實作時的兩個小提醒

1. **超過 10 秒的對白/自白拆分原則**：若某句對白或自白預估超過 10 秒，建議在自然語意停頓點（逗號、分號或換氣處）拆成兩段，並在第二段提示詞加上「延續上一句語氣與同鏡位/微變鏡位」，這樣既符合 10 秒上限，聽感也不會被生硬切斷。
2. **「不該繼續存在」的判定情境**：例如前一段穿戴外骨骼裝甲，下一段場景變成「在狹窄通風管爬行」或「已進入安全屋休息並卸下重裝」，即使作者沒寫「他把裝甲脫了」，`consistency_audit` 也會將 `should_persist` 標為 `false` 並寫出物理/劇情合理性理由，第二階段就會把裝甲從畫面提示詞移除。

---

你可以直接貼上你想轉換的小說段落，也可以先決定要跑哪一個階段；如果你想針對特定視頻生成工具（例如偏向生圖再圖生影，或直接文生影）調整提示詞格式，也可以告訴我。