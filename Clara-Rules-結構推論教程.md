好的，我將為你規劃一份由簡到難的 Clara Rules 寫作模式教程，涵蓋以上所有推論結構。每個章節都會包含**核心概念、事實設計、規則範例、應用場景**與**進階練習**。

---

# Clara Rules 結構推論教程

## 目錄

### 第一篇：基礎篇 — 從單一事實到關聯推論

| 章節 | 標題 | 內容重點 |
|------|------|----------|
| 第1章 | 規則引擎入門與事實定義 | Clara Rules 基本概念、RETE 演算法簡介、事實（fact）的定義與插入 |
| 第2章 | 條件匹配與單一規則 | `when` / `then` 基本語法、條件約束、事實修改與更新 |
| 第3章 | 多事實交叉匹配 | 多個條件模式、變數綁定、欄位關聯（如 `(== id other-id)`） |
| 第4章 | 累加器入門 | `accumulate` 基礎用法：`count`、`sum`、`min`、`max` |

---

### 第二篇：線性結構篇 — 序列與鏈結

| 章節 | 標題 | 內容重點 |
|------|------|----------|
| 第5章 | 鏈結串列（Linked List） | 透過 `next-id` 建立線性鏈結、規則遍歷鏈結、反向推論 |
| 第6章 | 時序事件序列（Temporal Sequence） | 時間戳記、事件順序比對、連擊系統實作 |
| 第7章 | 優先權佇列（Priority Queue） | `accumulate` 搭配 `:max`/`:min` 選出最佳候選、行動順序系統 |

---

### 第三篇：階層結構篇 — 樹與分層

| 章節 | 標題 | 內容重點 |
|------|------|----------|
| 第8章 | 樹狀結構（Tree） | `parent-id` 父子關係、遞迴推論、繼承效果實作 |
| 第9章 | 分層聚合（Layered Aggregation） | 多維度分層統計、區域→陣營→全局的戰力彙總 |
| 第10章 | 組合結構 / 複合實體（Composite Entity） | ECS 風格的元件聚合、動態實體組裝與完整性檢查 |

---

### 第四篇：網路結構篇 — 圖與約束

| 章節 | 標題 | 內容重點 |
|------|------|----------|
| 第11章 | 圖形結構（Graph） | `Edge` 事實、路徑存在性推論、連通性檢測 |
| 第12章 | 約束網路（Constraint Network） | 變數依存關係、屬性自動重算、資源平衡檢測 |
| 第13章 | 依存圖與傳遞性推論 | 多層依存、變更傳播、增量更新機制 |

---

### 第五篇：空間與關係篇 — 位置與配對

| 章節 | 標題 | 內容重點 |
|------|------|----------|
| 第14章 | 空間索引 / 網格（Spatial Grid） | 座標系統、距離計算、光環效果與範圍傷害 |
| 第15章 | 配對 / 媒合結構（Matching） | Request / Offer 配對、交易系統、技能相互作用 |
| 第16章 | 對稱性與等價結構（Symmetry） | 等價關係推論、傳遞性、鏡像邏輯 |

---

### 第六篇：行為結構篇 — 狀態與行為

| 章節 | 標題 | 內容重點 |
|------|------|----------|
| 第17章 | 狀態機（Finite State Machine） | 狀態事實、轉移規則、回合階段管理 |
| 第18章 | 行為樹簡化實作 | 用狀態機與累加器實作 AI 行為模式（巡邏/警戒/攻擊） |
| 第19章 | 事件驅動的行為鏈 | 事件觸發規則鏈、連鎖反應實作 |

---

### 第七篇：整合實戰篇

| 章節 | 標題 | 內容重點 |
|------|------|----------|
| 第20章 | 多結構協同 — 戰棋遊戲案例 | 整合空間索引、樹狀結構（指揮鏈）、狀態機（回合）、優先權佇列（行動順序） |
| 第21章 | 效能優化與除錯技巧 | 事實索引設計、規則衝突解決、RETE 網路理解、效能瓶頸分析 |
| 第22章 | 完整專案：策略遊戲 AI 決策引擎 | 從零開始建置一個可擴展的遊戲 AI 系統，涵蓋目標選擇、資源分配、戰術推論 |

---

## 附錄

| 編號 | 標題 | 內容 |
|------|------|------|
| A | Clara Rules 語法速查表 | 條件模式、累加器、`insert`/`update`/`retract`、`query` 用法 |
| B | 常見問題與解決方案 | 規則無限循環、事實版本衝突、測試策略 |
| C | 練習題解答 | 各章節練習題的參考實作 |

---

## 章節結構說明

每個章節將依循以下模板：

1. **學習目標** — 本章將掌握的技能
2. **核心概念** — 該結構的定義與 Clara 實作方式
3. **事實設計** — 需要定義哪些 fact 類型
4. **規則範例** — 完整可執行的程式碼（Clojure 語法）
5. **推論流程圖** — 事實變動時的推論鏈視覺化
6. **應用場景** — 遊戲或業務中的具體用例
7. **進階練習** — 延伸挑戰題
8. **小結** — 本章重點回顧

---

這樣的章節規劃從**基礎語法**開始，逐步深入到**各類結構的實作模式**，最後以**整合實戰**收尾，確保學習者能循序漸進掌握 Clara Rules 的推論設計思維。

你想從哪個章節開始撰寫具體內容？或者需要我先提供某個章節的完整範例（例如第5章「鏈結串列」或第8章「樹狀結構」）？
好的，我們開始撰寫第一章。

---

# 第1章：規則引擎入門與事實定義

## 1.1 學習目標

完成本章後，你將能夠：

- 理解 Clara Rules 的基本概念與 RETE 演算法原理
- 定義事實（fact）型別
- 建立並執行一個簡單的規則引擎工作階段（session）
- 理解事實的插入、更新與撤回機制

---

## 1.2 核心概念

### 1.2.1 什麼是規則引擎？

規則引擎是一種**宣告式程式設計**工具。傳統程式碼告訴電腦「如何做」（how），而規則引擎讓你告訴電腦「要做什麼」（what），由引擎決定何時執行以及如何執行。

```
傳統程式碼：if (health < 0) { killUnit(unit); }
規則引擎：  當 單位.生命值 <= 0 時，該單位應該被標記為死亡
```

### 1.2.2 Clara Rules 的特點

Clara Rules 是基於 Clojure 的現代規則引擎：

| 特點 | 說明 |
|------|------|
| **RETE 演算法** | 高效的事實匹配與增量更新機制 |
| **Clojure 原生** | 完全整合 Clojure 語法，規則就是函式 |
| **不可變資料** | 符合函數式編程精神，易於測試與推理 |
| **累加器（Accumulator）** | 強大的聚合功能 |

### 1.2.3 RETE 演算法簡介

RETE 演算法的核心思想是**快取匹配結果**，避免重複計算：

```
┌─────────────────────────────────────────────────────────┐
│                      RETE 網路                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   事實輸入 ──→ [型別節點] ──→ [條件節點] ──→ [連接節點] ──→ 規則觸發  │
│                     │              │              │       │
│                     ▼              ▼              ▼       │
│                 型別快取       條件快取       部分匹配快取    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

當一個事實插入或更新時，只有受影響的節點會被重新評估，而非所有規則。

---

## 1.3 環境設定

### 1.3.1 專案依賴

在你的 `project.clj` 或 `deps.edn` 中加入：

```clojure
;; project.clj
:dependencies [[org.clojure/clojure "1.11.1"]
               [com.cerner/clara-rules "0.24.0"]]

;; deps.edn
{:deps {org.clojure/clojure {:mvn/version "1.11.1"}
        com.cerner/clara-rules {:mvn/version "0.24.0"}}}
```

### 1.3.2 命名空間導入

```clojure
(ns tutorial.ch01
  (:require [clara.rules :refer :all]))
```

---

## 1.4 事實（Fact）定義

### 1.4.1 什麼是事實？

事實是規則引擎推論的基礎資料單位。在 Clara Rules 中，事實可以是任何 Clojure 記錄（record）或普通 map。

**核心原則**：
- 事實應該是**不可變**的
- 每個事實代表一個**狀態片段**
- 透過欄位關聯來表達事實之間的關係

### 1.4.2 使用 defrecord 定義事實

```clojure
;; 定義一個單位事實
(defrecord Unit [id
                 name
                 unit-type
                 hp
                 max-hp
                 x
                 y])

;; 定義一個裝備事實
(defrecord Equipment [id
                      unit-id      ;; 所屬單位
                      equipment-type
                      attack-bonus
                      defense-bonus])

;; 定義一個戰鬥狀態事實
(defrecord CombatState [unit-id
                        is-in-combat
                        current-target-id
                        last-attack-time])

;; 定義一個死亡標記事實（推論結果）
(defrecord DeadUnit [unit-id])
```

### 1.4.3 事實設計原則

| 原則 | 說明 | 範例 |
|------|------|------|
| **原子性** | 每個事實應代表一個獨立概念 | `Unit` 和 `Equipment` 分開，而非把所有裝備塞在 Unit 裡 |
| **關聯欄位** | 透過欄位建立事實間的連結 | `Equipment` 的 `unit-id` 關聯到 `Unit` |
| **可推論性** | 推論結果應獨立成新事實 | `DeadUnit` 是推論出的結果，不修改原 `Unit` |
| **時間標記** | 涉及時序時加入時間戳 | `last-attack-time` 用於時序推論 |

---

## 1.5 規則語法入門

### 1.5.1 基本規則結構

```clojure
(defrule 規則名稱
  "規則描述（可選）"
  [條件模式1]
  [條件模式2]
  =>
  (行動1)
  (行動2))
```

### 1.5.2 條件模式（Pattern）

條件模式用於匹配工作記憶（working memory）中的事實：

```clojure
;; 匹配任何 Unit
[Unit]

;; 匹配特定 ID 的 Unit
[Unit (= id "unit-001")]

;; 匹配生命值小於 50 的 Unit
[Unit (< hp 50)]

;; 綁定變數，後續規則可使用
[Unit (= id ?id) (= hp ?hp)]
```

### 1.5.3 行動（Action）

行動是規則觸發時執行的 Clojure 程式碼：

```clojure
;; 插入新事實
(insert! (->DeadUnit unit-id))

;; 更新既有事實（需搭配綁定變數）
(update! ?unit assoc :hp 0)

;; 撤回事實
(retract! ?unit)

;; 執行任意 Clojure 函式
(println "Unit" unit-id "is dead!")
```

---

## 1.6 完整範例：單位死亡推論

### 1.6.1 範例說明

我們將實作一個簡單的規則：當單位的生命值小於等於 0 時，自動推論該單位死亡。

### 1.6.2 事實定義

```clojure
(ns tutorial.ch01
  (:require [clara.rules :refer :all]))

;; 定義單位事實
(defrecord Unit [id name hp max-hp])

;; 定義死亡單位事實（推論結果）
(defrecord DeadUnit [unit-id name])
```

### 1.6.3 規則定義

```clojure
(defrule unit-dies
  "當單位生命值 <= 0 時，標記為死亡"
  [Unit (= id ?id) (= name ?name) (<= hp 0)]
  (not [DeadUnit (= unit-id ?id)])  ;; 避免重複插入
  =>
  (insert! (->DeadUnit ?id ?name)))
```

### 1.6.4 建立 Session 並執行

```clojure
;; 建立包含規則的 session
(def session
  (mk-session 'tutorial.ch01))

;; 建立一個死亡的單位事實
(def dead-unit
  (->Unit "unit-001" "戰士" 0 100))

;; 插入事實並觸發規則
(def session-with-facts
  (-> session
      (insert dead-unit)
      (fire-rules)))

;; 查詢結果
(defn get-dead-units [session]
  (query session DeadUnit))

;; 執行
(get-dead-units session-with-facts)
;; => ({:unit-id "unit-001", :name "戰士"})
```

### 1.6.5 完整可執行程式碼

```clojure
(ns tutorial.ch01
  (:require [clara.rules :refer :all]))

;; 1. 定義事實
(defrecord Unit [id name hp max-hp])
(defrecord DeadUnit [unit-id name])

;; 2. 定義規則
(defrule unit-dies
  [Unit (= id ?id) (= name ?name) (<= hp 0)]
  (not [DeadUnit (= unit-id ?id)])
  =>
  (insert! (->DeadUnit ?id ?name)))

;; 3. 建立 session
(def rule-session
  (mk-session 'tutorial.ch01))

;; 4. 執行並測試
(defn -main []
  ;; 插入一個死亡單位
  (let [session (-> rule-session
                    (insert (->Unit "unit-001" "戰士" 0 100))
                    (fire-rules))
        dead-units (query session DeadUnit)]
    (println "死亡的單位:" dead-units)))
```

---

## 1.7 推論流程圖

以下展示當插入一個 `Unit` 事實時，RETE 網路的處理流程：

```
┌─────────────────────────────────────────────────────────────────┐
│                        事實插入流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   (insert (->Unit "u1" "戰士" 0 100))                           │
│                     │                                           │
│                     ▼                                           │
│   ┌─────────────────────────────────────┐                       │
│   │  型別節點: Unit                      │                       │
│   │  所有 Unit 事實存入快取              │                       │
│   └─────────────────────────────────────┘                       │
│                     │                                           │
│                     ▼                                           │
│   ┌─────────────────────────────────────┐                       │
│   │  條件節點: (<= hp 0)                 │                       │
│   │  過濾出符合條件的 Unit               │                       │
│   │  命中: unit-001 (hp=0)              │                       │
│   └─────────────────────────────────────┘                       │
│                     │                                           │
│                     ▼                                           │
│   ┌─────────────────────────────────────┐                       │
│   │  條件節點: (not [DeadUnit ...])     │                       │
│   │  檢查是否已有死亡標記                │                       │
│   │  通過: 尚未標記                     │                       │
│   └─────────────────────────────────────┘                       │
│                     │                                           │
│                     ▼                                           │
│   ┌─────────────────────────────────────┐                       │
│   │  規則觸發: unit-dies                 │                       │
│   │  執行 (insert! (->DeadUnit ...))    │                       │
│   └─────────────────────────────────────┘                       │
│                     │                                           │
│                     ▼                                           │
│   ┌─────────────────────────────────────┐                       │
│   │  結果: DeadUnit 事實加入工作記憶     │                       │
│   └─────────────────────────────────────┘                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1.8 應用場景

### 1.8.1 遊戲開發

| 場景 | 事實類型 | 推論規則 |
|------|----------|----------|
| 角色死亡 | `Unit` | `hp <= 0` → `DeadUnit` |
| 等級提升 | `Unit`, `ExpGained` | 經驗值足夠 → 更新等級 |
| 裝備效果 | `Unit`, `Equipment` | 計算裝備加成 → 更新屬性 |

### 1.8.2 業務邏輯

| 場景 | 事實類型 | 推論規則 |
|------|----------|----------|
| 訂單審核 | `Order`, `User` | 金額 > 門檻 → `NeedApproval` |
| 風險評估 | `Transaction` | 異常行為模式 → `SuspiciousActivity` |
| 庫存管理 | `Inventory`, `OrderItem` | 庫存不足 → `Backorder` |

---

## 1.9 進階練習

### 練習1：多規則協作

請擴充範例，加入以下規則：

1. **瀕死判斷**：當 `hp <= max-hp * 0.2` 時，插入 `NearDeath` 事實
2. **自動回血**：當單位處於瀕死狀態且 `hp > 0` 時，每條規則觸發回復 5 點生命
3. **防止過度治療**：`hp` 不應超過 `max-hp`

> **提示**：使用 `update!` 修改事實，並注意規則的執行順序。

### 練習2：加入時間維度

1. 在 `Unit` 中加入 `last-heal-time` 欄位
2. 建立規則：單位每 10 秒只能被治療一次
3. 使用時間戳判斷是否允許治療

### 練習3：事實版本管理

1. 建立一個 `UnitHistory` 事實，記錄生命值的變化軌跡
2. 規則：每次 `Unit` 的 `hp` 改變時，自動插入一條歷史記錄

---

## 1.10 小結

本章涵蓋了 Clara Rules 的核心基礎：

| 重點 | 說明 |
|------|------|
| **事實** | 使用 `defrecord` 定義，應保持原子性與關聯性 |
| **規則** | 由條件模式（左側）與行動（右側）組成 |
| **Session** | 工作階段管理事實與規則執行 |
| **RETE** | 高效的事實匹配與增量更新機制 |
| **推論模式** | 透過插入新事實來表達推論結果，而非修改原事實 |

下一步，我們將在第2章學習更複雜的條件匹配與單一規則的進階用法。

---

是否需要我繼續撰寫**第2章：條件匹配與單一規則**？還是希望先針對第1章進行補充或調整？

# 第2章：條件匹配與單一規則

## 2.1 學習目標

完成本章後，你將能夠：

- 掌握多種條件約束運算符的使用
- 理解變數綁定與跨事實關聯
- 使用 `test` 進行複雜條件判斷
- 掌握事實的插入、更新與撤回操作
- 理解規則執行順序與衝突解決

---

## 2.2 核心概念

### 2.2.1 條件匹配的層次

```
┌─────────────────────────────────────────────────────────────┐
│                     條件匹配的層次                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  第1層：型別匹配                                            │
│    [Unit]  ← 匹配所有 Unit 事實                            │
│                                                             │
│  第2層：欄位約束                                            │
│    [Unit (= id "u1")]  ← 匹配特定 ID                       │
│    [Unit (< hp 50)]    ← 匹配生命值小於 50                  │
│                                                             │
│  第3層：多條件組合                                          │
│    [Unit (= id ?id) (> hp 0) (<= mp 10)]                   │
│                                                             │
│  第4層：跨事實關聯                                          │
│    [Unit (= id ?id)]                                       │
│    [Equipment (= unit-id ?id)]                             │
│                                                             │
│  第5層：複雜邏輯                                            │
│    [Unit (= id ?id)]                                       │
│    [CombatState (= unit-id ?id) (test is-in-combat?)]      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2.2 條件約束運算符

| 運算符 | 語法 | 說明 | 範例 |
|--------|------|------|------|
| 等於 | `(= field value)` | 欄位等於某值 | `(= id "u1")` |
| 不等於 | `(not= field value)` | 欄位不等於某值 | `(not= status :dead)` |
| 大於 | `(> field value)` | 欄位大於某值 | `(> hp 0)` |
| 小於 | `(< field value)` | 欄位小於某值 | `(< hp 100)` |
| 大於等於 | `(>= field value)` | 欄位大於等於某值 | `(>= level 10)` |
| 小於等於 | `(<= field value)` | 欄位小於等於某值 | `(<= mp 0)` |
| 包含 | `(contains? field value)` | 集合包含某元素 | `(contains? tags :fire)` |
| 正則 | `(re-find #pattern field)` | 正則匹配 | `(re-find #"^BOSS" name)` |

### 2.2.3 變數綁定

變數以 `?` 開頭，用於在條件間傳遞值：

```clojure
;; 單一條件綁定
[Unit (= id ?unit-id) (= hp ?hp)]

;; 跨條件綁定（相同變數名自動關聯）
[Unit (= id ?unit-id)]
[Equipment (= unit-id ?unit-id) (= type :weapon)]

;; 使用 :as 綁定整個事實
[Unit (= id ?unit-id) :as ?unit]
```

---

## 2.3 條件匹配進階

### 2.3.1 多條件組合

```clojure
(ns tutorial.ch02
  (:require [clara.rules :refer :all]))

(defrecord Unit [id name hp max-hp mp max-mp level status])

;; 規則：受傷且魔力不足的單位進入撤退狀態
(defrule retreat-when-injured-and-low-mp
  [Unit (= id ?id)
        (= name ?name)
        (< hp (* max-hp 0.3))    ;; 生命低於30%
        (< mp (* max-mp 0.2))    ;; 魔力低於20%
        (not= status :retreating)] ;; 尚未撤退
  =>
  (insert! (->Unit ?id ?name ?hp ?max-hp ?mp ?max-mp ?level :retreating)))
```

### 2.3.2 使用 test 進行複雜判斷

`test` 允許執行任意 Clojure 函式，但**不會綁定變數**：

```clojure
;; 輔助函式
(defn is-prime? [n]
  (and (> n 1) (not-any? #(zero? (mod n %)) (range 2 (Math/sqrt n)))))

(defn can-cast-ultimate? [unit]
  (and (>= (:mp unit) 50)
       (>= (:hp unit) (* (:max-hp unit) 0.5))))

;; 規則：質數等級的單位獲得祝福
(defrule prime-level-blessing
  [Unit (= id ?id) (= level ?level)
   (test (is-prime? ?level))]
  (not [Blessing (= unit-id ?id)])
  =>
  (insert! (->Blessing ?id :prime-blessing)))

;; 規則：終極技能施放條件
(defrule cast-ultimate
  [Unit (= id ?id) :as ?unit]
  (test (can-cast-ultimate? ?unit))
  (not [UltimateCooldown (= unit-id ?id)])
  =>
  (insert! (->UltimateCast ?id)))
```

### 2.3.3 否定條件

使用 `not` 匹配不存在的條件：

```clojure
;; 規則：孤立單位（沒有裝備的單位獲得懲罰）
(defrule isolated-unit-penalty
  [Unit (= id ?id) :as ?unit]
  (not [Equipment (= unit-id ?id)])  ;; 沒有任何裝備
  (not [IsolatedPenalty (= unit-id ?id)])  ;; 尚未懲罰
  =>
  (insert! (->IsolatedPenalty ?id -5)))

;; 規則：新人類（沒有任何戰鬥記錄的單位獲得經驗加成）
(defrule newbie-bonus
  [Unit (= id ?id)]
  (not [CombatRecord (= unit-id ?id)])
  (not [NewbieBonus (= unit-id ?id)])
  =>
  (insert! (->NewbieBonus ?id 1.5)))
```

### 2.3.4 存在條件

使用 `exists` 檢查是否存在至少一個匹配（不綁定變數）：

```clojure
;; 規則：團隊作戰加成（當有至少一個隊友在附近）
(defrule team-combat-bonus
  [Unit (= id ?id) (= x ?x) (= y ?y)]
  (exists [Unit (= id ?other-id)
           (not= ?other-id ?id)
           (< (Math/abs (- ?x x)) 5)
           (< (Math/abs (- ?y y)) 5)])
  (not [TeamBonus (= unit-id ?id)])
  =>
  (insert! (->TeamBonus ?id 0.2)))

;; 規則：BOSS 登場（當有 3 個以上單位在場）
(defrule boss-spawn
  (exists [Unit]
          (>= (count (query session Unit)) 3))
  (not [BossSpawned])
  =>
  (insert! (->BossSpawned)))
```

---

## 2.4 事實操作

### 2.4.1 插入事實

```clojure
;; 基本插入
(insert! (->Unit "u1" "戰士" 100 100 50 50 1 :idle))

;; 批量插入
(insert-all! [(->Unit "u1" "戰士" 100 100 50 50 1 :idle)
              (->Unit "u2" "法師" 80 80 100 100 1 :idle)])
```

### 2.4.2 更新事實

**重要**：Clara Rules 中的事實是不可變的，`update!` 實際上是撤回舊事實並插入新事實。

```clojure
;; 基本更新
(defrule unit-takes-damage
  [DamageEvent (= unit-id ?id) (= amount ?amount)]
  [Unit (= id ?id) (= hp ?hp) (= max-hp ?max-hp) :as ?unit]
  =>
  (let [new-hp (max 0 (- ?hp ?amount))]
    (update! ?unit assoc :hp new-hp)))

;; 多重更新
(defrule unit-heals
  [HealEvent (= unit-id ?id) (= amount ?amount)]
  [Unit (= id ?id) (= hp ?hp) (= max-hp ?max-hp) :as ?unit]
  =>
  (let [new-hp (min ?max-hp (+ ?hp ?amount))]
    (update! ?unit assoc :hp new-hp :status :healing)))
```

### 2.4.3 撤回事實

```clojure
;; 撤銷單一事實
(retract! ?unit)

;; 規則：清除死亡單位（定期清理）
(defrule cleanup-dead-units
  [DeadUnit (= unit-id ?id)]
  [Unit (= id ?id) :as ?unit]
  =>
  (retract! ?unit)   ;; 移除單位
  (retract! ?dead))  ;; 移除死亡標記
```

---

## 2.5 規則執行順序

### 2.5.1 默認行為

Clara Rules 的規則執行是**非確定性**的，不保證特定順序：

```clojure
(defrule rule-a
  [Event (= type :attack)]
  =>
  (println "Rule A executed"))

(defrule rule-b
  [Event (= type :attack)]
  =>
  (println "Rule B executed"))

;; 執行結果不保證順序
```

### 2.5.2 使用 salience 控制優先級

`sallience` 值越高，優先級越高：

```clojure
(defrule high-priority-rule
  "優先級最高的規則"
  [Event (= type :critical)]
  :salience 100
  =>
  (println "High priority rule executed"))

(defrule normal-priority-rule
  "普通優先級規則"
  [Event (= type :critical)]
  :salience 0
  =>
  (println "Normal priority rule executed"))

(defrule low-priority-rule
  "低優先級規則"
  [Event (= type :critical)]
  :salience -100
  =>
  (println "Low priority rule executed"))
```

### 2.5.3 規則依賴與執行順序

```clojure
;; 規則1：計算總攻擊力（先執行）
(defrule calculate-total-attack
  [Unit (= id ?id) (= base-attack ?base)]
  [Equipment (= unit-id ?id) (= attack-bonus ?bonus)]
  (not [TotalAttack (= unit-id ?id)])
  :salience 10
  =>
  (let [total (+ ?base ?bonus)]
    (insert! (->TotalAttack ?id total))))

;; 規則2：判斷是否可秒殺（後執行，依賴 TotalAttack）
(defrule can-oneshot
  [TotalAttack (= unit-id ?id) (= total-attack ?attack)]
  [Enemy (= id ?enemy-id) (= hp ?hp)]
  (>= ?attack ?hp)
  =>
  (insert! (->OneshotAvailable ?id ?enemy-id)))
```

---

## 2.6 完整範例：戰鬥系統

### 2.6.1 事實定義

```clojure
(ns tutorial.ch02
  (:require [clara.rules :refer :all]))

;; 單位
(defrecord Unit [id name hp max-hp attack defense level status])

;; 裝備
(defrecord Equipment [id unit-id type attack-bonus defense-bonus])

;; 事件
(defrecord DamageEvent [unit-id amount source-id])
(defrecord HealEvent [unit-id amount source-id])

;; 狀態標記
(defrecord DeadUnit [unit-id])
(defrecord Poisoned [unit-id duration remaining])
(defrecord Enraged [unit-id attack-bonus])

;; 推論結果
(defrecord TotalAttack [unit-id value])
(defrecord TotalDefense [unit-id value])
```

### 2.6.2 規則定義

```clojure
;; 規則1：計算總攻擊力（基礎 + 裝備）
(defrule calculate-total-attack
  [Unit (= id ?id) (= attack ?base)]
  [Equipment (= unit-id ?id) (= attack-bonus ?bonus)]
  =>
  (insert! (->TotalAttack ?id (+ ?base ?bonus))))

;; 規則2：計算總防禦力
(defrule calculate-total-defense
  [Unit (= id ?id) (= defense ?base)]
  [Equipment (= unit-id ?id) (= defense-bonus ?bonus)]
  =>
  (insert! (->TotalDefense ?id (+ ?base ?bonus))))

;; 規則3：傷害計算與應用
(defrule apply-damage
  [DamageEvent (= unit-id ?id) (= amount ?damage)]
  [TotalDefense (= unit-id ?id) (= value ?defense)]
  [Unit (= id ?id) (= hp ?hp) :as ?unit]
  (not [DeadUnit (= unit-id ?id)])
  =>
  (let [reduced-damage (max 1 (- ?damage ?defense))
        new-hp (max 0 (- ?hp reduced-damage))]
    (update! ?unit assoc :hp new-hp)
    (when (<= new-hp 0)
      (insert! (->DeadUnit ?id)))))

;; 規則4：瀕死狂暴（生命值 < 30% 時獲得攻擊加成）
(defrule near-death-rage
  [Unit (= id ?id) (= hp ?hp) (= max-hp ?max-hp)
   (< ?hp (* ?max-hp 0.3))]
  (not [Enraged (= unit-id ?id)])
  =>
  (insert! (->Enraged ?id 50)))

;; 規則5：中毒持續傷害
(defrule poison-damage
  [Poisoned (= unit-id ?id) (= remaining ?remaining) :as ?poison]
  [Unit (= id ?id) (= hp ?hp) :as ?unit]
  (>= ?remaining 1)
  (not [DeadUnit (= unit-id ?id)])
  =>
  (let [new-hp (max 0 (- ?hp 10))
        new-remaining (dec ?remaining)]
    (update! ?unit assoc :hp new-hp)
    (update! ?poison assoc :remaining new-remaining)
    (when (<= new-hp 0)
      (insert! (->DeadUnit ?id)))))
```

### 2.6.3 執行範例

```clojure
(defn simulate-combat []
  (let [session (-> (mk-session 'tutorial.ch02)
                    (insert (->Unit "warrior" "戰士" 100 100 30 20 5 :idle))
                    (insert (->Unit "mage" "法師" 80 80 25 10 5 :idle))
                    (insert (->Equipment "sword" "warrior" :weapon 15 0))
                    (insert (->Equipment "armor" "warrior" :armor 0 10))
                    (insert (->Poisoned "warrior" 3 3))
                    (insert (->DamageEvent "warrior" 30 "mage"))
                    (fire-rules))]
    
    (println "=== 戰鬥結果 ===")
    (println "死亡單位:" (query session DeadUnit))
    (println "狂暴狀態:" (query session Enraged))
    (println "單位狀態:" (query session Unit))))
```

---

## 2.7 推論流程圖

```
┌─────────────────────────────────────────────────────────────────┐
│                    戰鬥傷害推論流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   輸入: DamageEvent (warrior, 30)                               │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 規則3: apply-damage                                 │        │
│   │ 條件:                                               │        │
│   │   ✓ DamageEvent                                     │        │
│   │   ✓ TotalDefense (warrior) → 計算結果: 10           │        │
│   │   ✓ Unit (warrior)                                  │        │
│   │   ✓ not DeadUnit                                    │        │
│   └────────────────────────────────────────────────────┘        │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 計算:                                                │        │
│   │   reduced-damage = max(1, 30 - 10) = 20            │        │
│   │   new-hp = max(0, 100 - 20) = 80                   │        │
│   └────────────────────────────────────────────────────┘        │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 行動:                                                │        │
│   │   1. update! Unit (hp: 80)                         │        │
│   │   2. new-hp > 0 → 不插入 DeadUnit                   │        │
│   └────────────────────────────────────────────────────┘        │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 規則4: near-death-rage                              │        │
│   │ 條件檢查: 80 < 30? → false (不觸發)                  │        │
│   └────────────────────────────────────────────────────┘        │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 規則5: poison-damage                                 │        │
│   │ 條件檢查: remaining=3 ≥ 1 → true                    │        │
│   │ 計算: new-hp = 80 - 10 = 70                         │        │
│   │ 行動: update! Unit (hp: 70), update! Poisoned (2)  │        │
│   └────────────────────────────────────────────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2.8 應用場景

### 2.8.1 遊戲中的條件匹配

| 場景 | 條件模式 | 應用 |
|------|----------|------|
| 範圍法術 | `[Unit (< (distance x y target-x target-y) 5)]` | 找出範圍內所有單位 |
| 連擊系統 | 多個 `AttackEvent` 的時間順序 | 判斷連擊數 |
| 仇恨系統 | `[DamageEvent]` + `[AggroTable]` | 更新仇恨值 |

### 2.8.2 業務中的條件匹配

| 場景 | 條件模式 | 應用 |
|------|----------|------|
| 訂單審核 | `[Order (> amount 10000)]` + `[User (< credit-score 600)]` | 高風險訂單標記 |
| 保險理賠 | `[Claim]` + `[Policy]` + `[FraudIndicator]` | 理賠自動審核 |
| 庫存預警 | `[Inventory (< quantity reorder-point)]` | 觸發補貨 |

---

## 2.9 進階練習

### 練習1：複合條件匹配

實作一個「元素反應」系統：

- 定義 `FireStatus`、`WaterStatus`、`ElectricStatus`
- 規則1：`FireStatus` + `WaterStatus` → 觸發蒸發（傷害加成）
- 規則2：`WaterStatus` + `ElectricStatus` → 觸發感電（持續傷害）
- 規則3：`FireStatus` + `ElectricStatus` → 觸發超載（範圍爆炸）

### 練習2：動態條件計算

實作一個「技能冷卻」系統：

- 定義 `Skill` 事實（skill-id, cooldown, remaining-cooldown）
- 規則1：每過一回合，所有冷卻時間減 1
- 規則2：當 `remaining-cooldown = 0` 時，觸發 `SkillReady` 事件
- 規則3：使用技能時，重置 `remaining-cooldown = cooldown`

### 練習3：優先級與規則衝突

實作一個「AI 決策」系統：

- 定義 `AIState`（idle, patrol, chase, attack）
- 定義 `ThreatLevel`（low, medium, high）
- 定義多條規則，使用 `salience` 控制優先級
- 確保最高威脅的行為覆蓋低威脅行為

---

## 2.10 小結

本章涵蓋了條件匹配與規則執行的核心概念：

| 重點 | 說明 |
|------|------|
| **條件約束** | `=`、`<`、`>`、`contains?`、`re-find` 等運算符 |
| **變數綁定** | 用 `?var` 在條件間傳遞值，自動關聯相同變數名 |
| **test** | 執行任意 Clojure 函式，用於複雜條件判斷 |
| **否定/存在** | `not` 和 `exists` 用於檢查條件的不存在或存在 |
| **事實操作** | `insert!`、`update!`、`retract!` 管理工作記憶 |
| **規則順序** | `:salience` 控制優先級，高值優先執行 |

下一步，我們將在第3章學習**多事實交叉匹配**，掌握如何在多個事實之間建立複雜的關聯推論。

---

是否需要我繼續撰寫**第3章：多事實交叉匹配**？