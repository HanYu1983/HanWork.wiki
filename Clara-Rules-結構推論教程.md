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
# 第3章：多事實交叉匹配

## 3.1 學習目標

完成本章後，你將能夠：

- 掌握多個事實之間的交叉匹配技巧
- 理解變數綁定在跨事實關聯中的作用
- 實現複雜的關係推論（如裝備系統、仇恨列表）
- 使用多條件組合進行集合操作
- 避免常見的交叉匹配陷阱

---

## 3.2 核心概念

### 3.2.1 什麼是交叉匹配？

交叉匹配（Cross-matching）是指規則同時匹配多個不同類型的事實，並透過**共享變數**建立它們之間的關聯：

```
┌─────────────────────────────────────────────────────────────┐
│                    交叉匹配示意圖                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Unit (id = "u1")  ←── 共享變數 ?id ──→  Equipment (unit-id = "u1")  │
│        │                              │                     │
│        └────────── 規則觸發 ───────────┘                     │
│                                                             │
│   [Unit (= id ?id)]                                        │
│   [Equipment (= unit-id ?id)]                              │
│   =>                                                       │
│   計算總攻擊力 = Unit.base-attack + Equipment.attack-bonus  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.2.2 交叉匹配的類型

| 類型 | 說明 | 範例 |
|------|------|------|
| **一對一** | 一個事實關聯另一個事實 | 單位 ↔ 裝備 |
| **一對多** | 一個事實關聯多個事實 | 單位 ↔ 多個 Buff |
| **多對多** | 多個事實互相關聯 | 仇恨列表（多個單位互相仇恨） |
| **鏈式關聯** | 透過中間事實間接關聯 | 單位 → 隊伍 → 陣營 |

---

## 3.3 基礎交叉匹配

### 3.3.1 一對一關聯：裝備系統

```clojure
(ns tutorial.ch03
  (:require [clara.rules :refer :all]))

;; 事實定義
(defrecord Unit [id name base-attack base-defense])
(defrecord Equipment [id unit-id slot attack-bonus defense-bonus])
(defrecord TotalStats [unit-id total-attack total-defense])

;; 規則：計算單位總屬性（基礎 + 裝備）
(defrule calculate-total-stats
  [Unit (= id ?id) (= base-attack ?base-attack) (= base-defense ?base-defense)]
  [Equipment (= unit-id ?id) (= attack-bonus ?attack-bonus) (= defense-bonus ?defense-bonus)]
  =>
  (insert! (->TotalStats ?id 
                         (+ ?base-attack ?attack-bonus)
                         (+ ?base-defense ?defense-bonus))))

;; 問題：如果單位有多件裝備，這條規則會觸發多次
```

### 3.3.2 一對多關聯：多件裝備聚合

使用 `accumulate` 聚合多個裝備：

```clojure
;; 規則：聚合所有裝備的加成
(defrule calculate-total-stats-with-accumulate
  [Unit (= id ?id) (= base-attack ?base-attack) (= base-defense ?base-defense)]
  [?equipments <- (acc/all) :from [Equipment (= unit-id ?id)]]
  =>
  (let [total-attack (+ ?base-attack 
                        (reduce + (map :attack-bonus ?equipments)))
        total-defense (+ ?base-defense 
                         (reduce + (map :defense-bonus ?equipments)))]
    (insert! (->TotalStats ?id total-attack total-defense))))
```

---

## 3.4 進階交叉匹配模式

### 3.4.1 鏈式關聯：透過中間事實

```clojure
;; 事實定義
(defrecord Unit [id name team-id])
(defrecord Team [id name bonus-attack])
(defrecord Formation [team-id formation-type])

;; 規則：計算單位在陣型中的加成（單位 → 隊伍 → 陣型）
(defrule calculate-formation-bonus
  [Unit (= id ?unit-id) (= team-id ?team-id)]
  [Team (= id ?team-id) (= bonus-attack ?team-bonus)]
  [Formation (= team-id ?team-id) (= formation-type ?formation)]
  (not [FormationBonus (= unit-id ?unit-id)])
  =>
  (let [formation-bonus (case ?formation
                          :offensive 0.3
                          :defensive 0.1
                          :standard 0.0)]
    (insert! (->FormationBonus ?unit-id (+ ?team-bonus formation-bonus)))))
```

### 3.4.2 多對多關聯：仇恨系統

```clojure
;; 仇恨記錄
(defrecord Hate [source-id target-id amount])

;; 仇恨列表聚合結果
(defrecord TopHateTarget [source-id target-id hate-amount])

;; 規則：為每個攻擊者找出仇恨最高的目標
(defrule find-top-hate-target
  [Unit (= id ?source-id)]  ;; 每個單位
  [?hates <- (acc/all) :from [Hate (= source-id ?source-id)]]  ;; 該單位的所有仇恨
  =>
  (when-let [top-hate (->> ?hates
                           (sort-by :amount >)
                           first)]
    (insert! (->TopHateTarget ?source-id 
                              (:target-id top-hate) 
                              (:amount top-hate)))))

;; 規則：AI 攻擊最高仇恨目標
(defrule ai-attack-top-hate
  [TopHateTarget (= source-id ?source-id) (= target-id ?target-id)]
  [Unit (= id ?source-id) :as ?attacker]
  [Unit (= id ?target-id) (= hp ?hp) (> ?hp 0)]
  (not [AttackCooldown (= unit-id ?source-id)])
  =>
  (insert! (->AttackEvent ?source-id ?target-id 50))
  (insert! (->AttackCooldown ?source-id 1000)))  ;; 冷卻 1 秒
```

### 3.4.3 多重條件約束

```clojure
;; 規則：找出可以被一擊必殺的單位
(defrule find-oneshot-target
  [Unit (= id ?attacker-id) (= attack ?attack)]
  [Unit (= id ?target-id) (= hp ?hp) (= defense ?defense) 
   (not= ?target-id ?attacker-id)]  ;; 不能是自己
  [TotalBonus (= unit-id ?attacker-id) (= bonus ?bonus)]
  (>= (+ ?attack ?bonus) (+ ?hp ?defense))  ;; 總攻擊 ≥ 總防禦+生命
  (not [OneshotTarget (= attacker-id ?attacker-id) (= target-id ?target-id)])
  =>
  (insert! (->OneshotTarget ?attacker-id ?target-id)))
```

---

## 3.5 集合操作與累加器

### 3.5.1 使用 acc/all 收集所有匹配

```clojure
;; 規則：收集戰場上所有敵方單位
(defrule collect-enemies
  [Battlefield (= battle-id ?battle-id)]
  [?enemies <- (acc/all) :from [Unit (= team :enemy) (= battle-id ?battle-id)]]
  =>
  (insert! (->EnemyList ?battle-id ?enemies)))

;; 規則：計算平均敵方等級
(defrule calculate-average-enemy-level
  [?enemies <- (acc/all) :from [Unit (= team :enemy)]]
  (not [AverageEnemyLevel])
  =>
  (let [avg-level (->> ?enemies
                       (map :level)
                       (reduce + 0)
                       (/ (count ?enemies)))]
    (insert! (->AverageEnemyLevel avg-level))))
```

### 3.5.2 使用 acc/max 和 acc/min

```clojure
;; 規則：找出攻擊力最高的單位
(defrule find-max-attack-unit
  [?max-attack <- (acc/max :attack) :from [Unit]]
  [?max-unit <- (acc/all) :from [Unit (= attack ?max-attack)]]
  =>
  (insert! (->HighestAttackUnit (:id (first ?max-unit)) ?max-attack)))

;; 規則：找出生命值最低的友方單位（治療優先級）
(defrule find-lowest-hp-ally
  [?min-hp <- (acc/min :hp) :from [Unit (= team :friendly)]]
  [?target <- (acc/all) :from [Unit (= team :friendly) (= hp ?min-hp)]]
  (not [HealTarget])
  =>
  (insert! (->HealTarget (:id (first ?target)) ?min-hp)))
```

### 3.5.3 自定義累加器

```clojure
;; 自定義累加器：計算標準差
(defn std-dev-accumulator []
  (let [values (atom [])]
    (reify clara.rules.accumulators/Accumulator
      (add [this fact]
        (swap! values conj fact)
        this)
      (remove [this fact]
        (swap! values #(remove #{fact} %))
        this)
      (retract [this fact]
        (swap! values #(remove #{fact} %))
        this)
      (value [this]
        (let [n (count @values)
              mean (/ (reduce + @values) n)
              variance (/ (reduce + (map #(Math/pow (- % mean) 2) @values)) n)]
          (Math/sqrt variance))))))

;; 使用自定義累加器
(defrule calculate-hp-std-dev
  [?hp-values <- (std-dev-accumulator) :from [Unit (= hp ?hp)]]
  =>
  (insert! (->HPStandardDeviation ?hp-values)))
```

---

## 3.6 完整範例：團隊戰鬥系統

### 3.6.1 事實定義

```clojure
(ns tutorial.ch03
  (:require [clara.rules :refer :all]))

;; 單位
(defrecord Unit [id name team hp max-hp attack defense level])

;; 技能
(defrecord Skill [id name type power cooldown])

;; 增益效果
(defrecord Buff [id unit-id type value duration])

;; 戰鬥事件
(defrecord AttackEvent [source-id target-id damage])
(defrecord HealEvent [source-id target-id amount])

;; 推論結果
(defrecord UnitTotalStats [unit-id total-attack total-defense])
(defrecord NearbyEnemies [unit-id enemies])
(defrecord BestHealTarget [target-id priority])
(defrecord TeamAdvantage [team-id advantage-score])
```

### 3.6.2 規則定義

```clojure
;; 規則1：計算單位總屬性（考慮 Buff）
(defrule calculate-unit-stats
  [Unit (= id ?id) (= attack ?base-attack) (= defense ?base-defense)]
  [?buffs <- (acc/all) :from [Buff (= unit-id ?id)]]
  =>
  (let [attack-bonus (reduce + (map :value (filter #(= :attack (:type %)) ?buffs)) 0)
        defense-bonus (reduce + (map :value (filter #(= :defense (:type %)) ?buffs)) 0)]
    (insert! (->UnitTotalStats ?id 
                               (+ ?base-attack attack-bonus)
                               (+ ?base-defense defense-bonus)))))

;; 規則2：找出附近的敵人（距離 < 10）
(defrule find-nearby-enemies
  [Unit (= id ?id) (= team ?team) (= x ?x) (= y ?y)]
  [?enemies <- (acc/all) :from [Unit (= team ?enemy-team) 
                                 (not= ?enemy-team ?team)
                                 (< (Math/sqrt (+ (Math/pow (- x x) 2) 
                                                  (Math/pow (- y y) 2))) 10)]]
  =>
  (insert! (->NearbyEnemies ?id (map :id ?enemies))))

;; 規則3：AI 選擇攻擊目標（優先攻擊血量最低的附近敵人）
(defrule ai-select-target
  [Unit (= id ?id) (= team :enemy) (not [AttackCooldown (= unit-id ?id)])]
  [NearbyEnemies (= unit-id ?id) (= enemies ?enemies)]
  [?min-hp <- (acc/min :hp) :from [Unit (= id ?enemy-id) (contains? (set ?enemies) ?enemy-id)]]
  [?target <- (acc/all) :from [Unit (= id ?enemy-id) (= hp ?min-hp) (contains? (set ?enemies) ?enemy-id)]]
  =>
  (let [target-id (:id (first ?target))]
    (insert! (->AttackEvent ?id target-id 50))))

;; 規則4：治療者選擇治療目標（優先治療血量最低的友方）
(defrule healer-select-target
  [Unit (= id ?id) (= team :friendly) (= role :healer)]
  [?min-hp <- (acc/min :hp) :from [Unit (= team :friendly) (not= id ?id) (> hp 0)]]
  [?target <- (acc/all) :from [Unit (= team :friendly) (= hp ?min-hp) (not= id ?id)]]
  (not [HealCooldown (= unit-id ?id)])
  =>
  (let [target-id (:id (first ?target))
        heal-amount 30]
    (insert! (->HealEvent ?id target-id heal-amount))))

;; 規則5：計算團隊優勢（統計雙方總戰力）
(defrule calculate-team-advantage
  [?friendly-stats <- (acc/all) :from [UnitTotalStats (= unit-id ?id)] 
                       :from [Unit (= id ?id) (= team :friendly)]]
  [?enemy-stats <- (acc/all) :from [UnitTotalStats (= unit-id ?id)] 
                     :from [Unit (= id ?id) (= team :enemy)]]
  =>
  (let [friendly-power (reduce + (map :total-attack ?friendly-stats))
        enemy-power (reduce + (map :total-attack ?enemy-stats))
        advantage (- friendly-power enemy-power)]
    (insert! (->TeamAdvantage :friendly advantage))))

;; 規則6：劣勢方獲得士氣加成
(defrule underdog-morale-bonus
  [TeamAdvantage (= team-id :friendly) (= advantage-score ?score) (< ?score 0)]
  [Unit (= team :friendly) (= id ?id) :as ?unit]
  (not [Buff (= unit-id ?id) (= type :morale)])
  =>
  (insert! (->Buff (str "morale-" ?id) ?id :morale 20 5)))
```

### 3.6.3 執行範例

```clojure
(defn simulate-team-battle []
  (let [session (-> (mk-session 'tutorial.ch03)
                    (insert (->Unit "u1" "戰士" :friendly 100 100 30 20 5))
                    (insert (->Unit "u2" "牧師" :friendly 80 80 10 15 4))
                    (insert (->Unit "u3" "法師" :friendly 70 70 40 10 6))
                    (insert (->Unit "e1" "獸人" :enemy 90 90 35 15 5))
                    (insert (->Unit "e2" "哥布林" :enemy 50 50 20 5 3))
                    (insert (->Unit "e3" "巨魔" :enemy 120 120 25 20 4))
                    (fire-rules))]
    
    (println "=== 團隊戰鬥分析 ===")
    (println "單位總屬性:" (query session UnitTotalStats))
    (println "團隊優勢:" (query session TeamAdvantage))
    (println "士氣加成:" (query session Buff))
    (println "攻擊事件:" (query session AttackEvent))
    (println "治療事件:" (query session HealEvent))))
```

---

## 3.7 常見陷阱與解決方案

### 3.7.1 規則無限循環

```clojure
;; ❌ 錯誤：會導致無限循環
(defrule infinite-loop
  [Unit (= id ?id) (= hp ?hp)]
  (not [UnitStatus (= id ?id)])
  =>
  (insert! (->UnitStatus ?id :active))
  (update! ?unit assoc :hp ?hp))  ;; 更新觸發規則重新匹配

;; ✅ 正確：使用標記避免重複處理
(defrule safe-update
  [Unit (= id ?id) (= hp ?hp) (not [UpdatingUnit (= id ?id)])]
  =>
  (insert! (->UpdatingUnit ?id))
  (update! ?unit assoc :hp (calculate-new-hp ?hp)))
```

### 3.7.2 重複觸發

```clojure
;; ❌ 錯誤：多個裝備會觸發多次
(defrule duplicate-trigger
  [Unit (= id ?id)]
  [Equipment (= unit-id ?id)]
  =>
  (println "Processing unit" ?id))  ;; 每件裝備觸發一次

;; ✅ 正確：使用累加器避免重複
(defrule single-trigger
  [Unit (= id ?id)]
  [?equipments <- (acc/all) :from [Equipment (= unit-id ?id)]]
  =>
  (println "Processing unit" ?id "with" (count ?equipments) "equipments"))
```

### 3.7.3 事實版本衝突

```clojure
;; ❌ 錯誤：同時更新多個事實導致不一致
(defrule inconsistent-update
  [Unit (= id ?id) (= hp ?hp) :as ?unit]
  [Buff (= unit-id ?id) (= value ?buff-value)]
  =>
  (update! ?unit assoc :hp (+ ?hp ?buff-value))
  (retract! ?buff))  ;; 可能在 update 後 Buff 已變化

;; ✅ 正確：先計算再更新
(defrule consistent-update
  [Unit (= id ?id) (= hp ?hp) :as ?unit]
  [?buffs <- (acc/all) :from [Buff (= unit-id ?id)]]
  =>
  (let [total-buff (reduce + (map :value ?buffs) 0)
        new-hp (+ ?hp total-buff)]
    (update! ?unit assoc :hp new-hp)
    (doseq [?buff ?buffs]
      (retract! ?buff))))
```

---

## 3.8 推論流程圖

```
┌─────────────────────────────────────────────────────────────────┐
│                  團隊戰鬥系統推論流程                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   初始事實: 3個友方單位 + 3個敵方單位                           │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 階段1: 屬性計算                                      │        │
│   │ 規則: calculate-unit-stats                          │        │
│   │ 輸入: Unit + Buff                                   │        │
│   │ 輸出: UnitTotalStats                                │        │
│   └────────────────────────────────────────────────────┘        │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 階段2: 位置分析                                      │        │
│   │ 規則: find-nearby-enemies                           │        │
│   │ 輸入: Unit (位置)                                   │        │
│   │ 輸出: NearbyEnemies                                 │        │
│   └────────────────────────────────────────────────────┘        │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 階段3: 目標選擇                                      │        │
│   │ 規則: ai-select-target + healer-select-target       │        │
│   │ 輸入: Unit + NearbyEnemies + UnitTotalStats        │        │
│   │ 輸出: AttackEvent + HealEvent                       │        │
│   └────────────────────────────────────────────────────┘        │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 階段4: 團隊分析                                      │        │
│   │ 規則: calculate-team-advantage + underdog-morale-bonus│     │
│   │ 輸入: UnitTotalStats                                │        │
│   │ 輸出: TeamAdvantage + Buff (士氣)                    │        │
│   └────────────────────────────────────────────────────┘        │
│                    │                                            │
│                    ▼                                            │
│   ┌────────────────────────────────────────────────────┐        │
│   │ 階段5: 循環                                          │        │
│   │ 新 Buff 觸發規則1重新計算屬性 → 可能觸發新目標選擇     │        │
│   └────────────────────────────────────────────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3.9 進階練習

### 練習1：連鎖反應系統

實作一個元素反應系統，包含：

- `FireStatus`、`WaterStatus`、`ElectricStatus`
- 規則1：`FireStatus` + `WaterStatus` → `VaporizeEvent`（傷害 × 1.5）
- 規則2：`WaterStatus` + `ElectricStatus` → `ElectroshockEvent`（持續傷害 3 回合）
- 規則3：`FireStatus` + `ElectricStatus` → `OverloadEvent`（範圍爆炸）
- 規則4：反應觸發後，消耗原有狀態

### 練習2：指揮鏈系統

實作一個軍隊指揮系統：

- `Commander`（指揮官，帶有 aura-radius 和 aura-bonus）
- `Soldier`（士兵，帶有 commander-id）
- 規則1：計算士兵在指揮官光環內的加成
- 規則2：指揮官死亡時，移除所有加成並插入 `MoraleBreak` 狀態
- 規則3：選出新的指揮官（等級最高或軍階最高）

### 練習3：資源分配系統

實作一個團隊資源分配系統：

- `Resource`（資源總量）
- `Request`（單位請求資源，帶有 priority 和 amount）
- 規則1：計算總請求量
- 規則2：若資源充足，按優先級分配
- 規則3：若資源不足，按優先級比例分配
- 規則4：分配後更新資源餘額

---

## 3.10 小結

本章涵蓋了多事實交叉匹配的核心概念：

| 重點 | 說明 |
|------|------|
| **共享變數** | 透過相同變數名在不同事實間建立關聯 |
| **一對一/一對多** | 使用累加器處理多個相關事實 |
| **鏈式關聯** | 透過中間事實建立間接關係 |
| **集合操作** | `acc/all`、`acc/max`、`acc/min` 和自定義累加器 |
| **常見陷阱** | 無限循環、重複觸發、事實版本衝突 |

下一步，我們將在第4章學習**累加器進階用法**，掌握更複雜的聚合與統計功能。

---

是否需要我繼續撰寫**第4章：累加器進階用法**？
# 第4章：累加器進階用法

## 4.1 學習目標

完成本章後，你將能夠：

- 掌握 Clara Rules 內建累加器的完整用法
- 理解累加器的增量更新機制
- 實作自定義累加器解決複雜聚合問題
- 使用累加器進行條件篩選與轉換
- 組合多個累加器實現複雜統計

---

## 4.2 核心概念

### 4.2.1 什麼是累加器？

累加器（Accumulator）是 Clara Rules 中最強大的功能之一，它允許規則對一組匹配的事實進行**聚合計算**，並在底層事實變動時**增量更新**結果。

```
┌─────────────────────────────────────────────────────────────┐
│                    累加器工作原理                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   事實流 ──→ [篩選條件] ──→ [累加器] ──→ 聚合結果           │
│                │              │                            │
│                ▼              ▼                            │
│           只匹配符合條件   增量更新（不重新計算全部）          │
│               的事實                                        │
│                                                             │
│   範例：                                                    │
│   [?total-hp <- (acc/sum :hp) :from [Unit (= team :friendly)]] │
│                                                             │
│   當插入/更新/撤回 Unit 時，total-hp 自動更新                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2.2 內建累加器一覽

| 累加器 | 說明 | 回傳值 | 範例 |
|--------|------|--------|------|
| `acc/count` | 計數 | 整數 | `(acc/count)` |
| `acc/sum` | 加總 | 數值 | `(acc/sum :hp)` |
| `acc/min` | 最小值 | 數值 | `(acc/min :hp)` |
| `acc/max` | 最大值 | 數值 | `(acc/max :attack)` |
| `acc/all` | 收集所有事實 | 集合 | `(acc/all)` |
| `acc/query` | 執行子查詢 | 查詢結果 | `(acc/query :some-query)` |
| `acc/distinct` | 去重收集 | 集合 | `(acc/distinct :team)` |
| `acc/avg` | 平均值（需自定義） | 數值 | 見自定義範例 |

---

## 4.3 內建累加器詳解

### 4.3.1 acc/count — 計數

```clojure
(ns tutorial.ch04
  (:require [clara.rules :refer :all]))

(defrecord Unit [id team hp])

;; 規則：統計雙方單位數量
(defrule count-units-by-team
  [?friendly-count <- (acc/count) :from [Unit (= team :friendly)]]
  [?enemy-count <- (acc/count) :from [Unit (= team :enemy)]]
  (not [UnitCount])
  =>
  (insert! (->UnitCount :friendly ?friendly-count))
  (insert! (->UnitCount :enemy ?enemy-count)))

;; 規則：檢查是否寡不敵眾
(defrule outnumbered-check
  [?friendly-count <- (acc/count) :from [Unit (= team :friendly)]]
  [?enemy-count <- (acc/count) :from [Unit (= team :enemy)]]
  (>= (* ?friendly-count 2) ?enemy-count)  ;; 敵方數量是友方2倍以上
  (not [Outnumbered])
  =>
  (insert! (->Outnumbered :friendly true)))
```

### 4.3.2 acc/sum — 加總

```clojure
;; 規則：計算雙方總生命值
(defrule sum-hp-by-team
  [?friendly-hp <- (acc/sum :hp) :from [Unit (= team :friendly)]]
  [?enemy-hp <- (acc/sum :hp) :from [Unit (= team :enemy)]]
  =>
  (println (str "友方總生命: " ?friendly-hp ", 敵方總生命: " ?enemy-hp)))

;; 規則：計算總經驗值（支援條件過濾）
(defrecord Experience [unit-id amount])
(defrecord Level [unit-id level])

(defrule sum-experience-for-level-up
  [Unit (= id ?id)]
  [?total-exp <- (acc/sum :amount) :from [Experience (= unit-id ?id)]]
  [Level (= unit-id ?id) (= level ?level)]
  (>= ?total-exp (* ?level 100))  ;; 每級需要100經驗
  (not [LevelUpReady (= unit-id ?id)])
  =>
  (insert! (->LevelUpReady ?id)))
```

### 4.3.3 acc/min 與 acc/max

```clojure
;; 規則：找出生命值最低的單位（治療優先）
(defrule find-lowest-hp-unit
  [?min-hp <- (acc/min :hp) :from [Unit (> hp 0)]]  ;; 排除已死亡的
  [?targets <- (acc/all) :from [Unit (= hp ?min-hp) (> hp 0)]]
  (not [LowestHpTarget])
  =>
  (let [target-id (:id (first ?targets))]
    (insert! (->LowestHpTarget target-id ?min-hp))))

;; 規則：找出攻擊力最高的單位（威脅評估）
(defrule find-highest-attack-unit
  [?max-attack <- (acc/max :attack) :from [Unit (= team :enemy)]]
  [?threats <- (acc/all) :from [Unit (= team :enemy) (= attack ?max-attack)]]
  (not [ThreatTarget])
  =>
  (let [target-id (:id (first ?threats))]
    (insert! (->ThreatTarget target-id ?max-attack))))

;; 規則：找出最高等級的指揮官
(defrecord Commander [unit-id rank])

(defrule find-highest-rank-commander
  [?max-rank <- (acc/max :rank) :from [Commander]]
  [?commanders <- (acc/all) :from [Commander (= rank ?max-rank)]]
  (not [SupremeCommander])
  =>
  (let [commander-id (:unit-id (first ?commanders))]
    (insert! (->SupremeCommander commander-id ?max-rank))))
```

### 4.3.4 acc/all — 收集所有事實

```clojure
;; 規則：收集所有敵方單位進行範圍攻擊
(defrule collect-all-enemies
  [?enemies <- (acc/all) :from [Unit (= team :enemy) (> hp 0)]]
  (not [EnemyList])
  =>
  (insert! (->EnemyList ?enemies)))

;; 規則：收集所有增益效果進行總和計算
(defrecord Buff [unit-id type value])

(defrule sum-all-buffs
  [Unit (= id ?id)]
  [?buffs <- (acc/all) :from [Buff (= unit-id ?id)]]
  =>
  (let [attack-bonus (->> ?buffs
                          (filter #(= :attack (:type %)))
                          (map :value)
                          (reduce + 0))
        defense-bonus (->> ?buffs
                           (filter #(= :defense (:type %)))
                           (map :value)
                           (reduce + 0))]
    (insert! (->TotalBuff ?id attack-bonus defense-bonus))))

;; 規則：收集特定類型的單位
(defrule collect-damage-dealers
  [?damage-dealers <- (acc/all) :from [Unit (or (= role :warrior) 
                                                (= role :mage)
                                                (= role :archer))]]
  (not [DamageDealerList])
  =>
  (insert! (->DamageDealerList ?damage-dealers)))
```

### 4.3.5 acc/distinct — 去重收集

```clojure
;; 規則：收集所有不同的隊伍
(defrule collect-distinct-teams
  [?teams <- (acc/distinct :team) :from [Unit]]
  (not [TeamList])
  =>
  (insert! (->TeamList ?teams)))

;; 規則：收集所有不同的單位類型
(defrule collect-distinct-unit-types
  [?types <- (acc/distinct :unit-type) :from [Unit]]
  (not [UnitTypeList])
  =>
  (println "戰場上的單位類型:" ?types))
```

---

## 4.4 自定義累加器

### 4.4.1 基本自定義累加器結構

```clojure
(defn my-accumulator []
  (let [state (atom nil)]
    (reify clara.rules.accumulators/Accumulator
      ;; 添加事實時呼叫
      (add [this fact]
        (swap! state update-state-with-add fact)
        this)
      
      ;; 移除事實時呼叫（用於撤回）
      (remove [this fact]
        (swap! state update-state-with-remove fact)
        this)
      
      ;; 撤回事實時呼叫（用於更新舊版本）
      (retract [this fact]
        (swap! state update-state-with-retract fact)
        this)
      
      ;; 回傳當前聚合值
      (value [this]
        @state))))
```

### 4.4.2 實作平均值累加器

```clojure
(defn acc-avg [field]
  (let [sum (atom 0)
        count (atom 0)]
    (reify clara.rules.accumulators/Accumulator
      (add [this fact]
        (swap! sum + (field fact))
        (swap! count inc)
        this)
      (remove [this fact]
        (swap! sum - (field fact))
        (swap! count dec)
        this)
      (retract [this fact]
        (swap! sum - (field fact))
        (swap! count dec)
        this)
      (value [this]
        (if (zero? @count)
          0
          (/ @sum @count))))))

;; 使用自定義平均值累加器
(defrule calculate-average-hp
  [?avg-hp <- (acc-avg :hp) :from [Unit (= team :friendly)]]
  (not [AverageHp])
  =>
  (insert! (->AverageHp :friendly ?avg-hp)))
```

### 4.4.3 實作標準差累加器

```clojure
(defn acc-std-dev [field]
  (let [values (atom [])]
    (reify clara.rules.accumulators/Accumulator
      (add [this fact]
        (swap! values conj (field fact))
        this)
      (remove [this fact]
        (swap! values #(remove #{ (field fact) } %))
        this)
      (retract [this fact]
        (swap! values #(remove #{ (field fact) } %))
        this)
      (value [this]
        (let [n (count @values)
              mean (/ (reduce + @values) n)
              variance (/ (reduce + (map #(Math/pow (- % mean) 2) @values)) n)]
          (Math/sqrt variance))))))

;; 使用標準差累加器分析戰力平衡
(defrule analyze-power-balance
  [?friendly-attack-std <- (acc-std-dev :attack) :from [Unit (= team :friendly)]]
  [?enemy-attack-std <- (acc-std-dev :attack) :from [Unit (= team :enemy)]]
  (not [PowerBalance])
  =>
  (insert! (->PowerBalance ?friendly-attack-std ?enemy-attack-std)))
```

### 4.4.4 實作中位數累加器

```clojure
(defn acc-median [field]
  (let [values (atom [])]
    (reify clara.rules.accumulators/Accumulator
      (add [this fact]
        (swap! values #(sort (conj % (field fact))))
        this)
      (remove [this fact]
        (swap! values #(remove #{ (field fact) } %))
        this)
      (retract [this fact]
        (swap! values #(remove #{ (field fact) } %))
        this)
      (value [this]
        (let [n (count @values)
              mid (int (/ n 2))]
          (if (odd? n)
            (nth @values mid)
            (/ (+ (nth @values (dec mid)) (nth @values mid)) 2)))))))

;; 使用中位數累加器
(defrule calculate-median-hp
  [?median-hp <- (acc-median :hp) :from [Unit]]
  (not [MedianHp])
  =>
  (insert! (->MedianHp ?median-hp)))
```

### 4.4.5 實作加權平均累加器

```clojure
(defn acc-weighted-avg [value-field weight-field]
  (let [weighted-sum (atom 0)
        total-weight (atom 0)]
    (reify clara.rules.accumulators/Accumulator
      (add [this fact]
        (let [value (value-field fact)
              weight (weight-field fact)]
          (swap! weighted-sum + (* value weight))
          (swap! total-weight + weight))
        this)
      (remove [this fact]
        (let [value (value-field fact)
              weight (weight-field fact)]
          (swap! weighted-sum - (* value weight))
          (swap! total-weight - weight))
        this)
      (retract [this fact]
        (let [value (value-field fact)
              weight (weight-field fact)]
          (swap! weighted-sum - (* value weight))
          (swap! total-weight - weight))
        this)
      (value [this]
        (if (zero? @total-weight)
          0
          (/ @weighted-sum @total-weight))))))

;; 使用加權平均（例如：按等級加權的平均攻擊力）
(defrule calculate-weighted-average-attack
  [?avg-attack <- (acc-weighted-avg :attack :level) :from [Unit (= team :friendly)]]
  (not [WeightedAverageAttack])
  =>
  (insert! (->WeightedAverageAttack ?avg-attack)))
```

---

## 4.5 條件篩選與轉換

### 4.5.1 在累加器中使用條件

```clojure
;; 規則：只統計血量 > 50% 的單位
(defrule count-healthy-units
  [?healthy-count <- (acc/count) :from [Unit (> hp (* max-hp 0.5))]]
  =>
  (println "健康單位數量:" ?healthy-count))

;; 規則：只統計特定等級範圍的單位
(defrule count-mid-level-units
  [?mid-level-count <- (acc/count) :from [Unit (>= level 5) (<= level 10)]]
  =>
  (println "中階單位數量:" ?mid-level-count))

;; 規則：排除特定狀態的單位
(defrule count-active-units
  [?active-count <- (acc/count) :from [Unit (not= status :dead)]]
  =>
  (println "活躍單位數量:" ?active-count))
```

### 4.5.2 多層條件篩選

```clojure
;; 規則：統計每個隊伍的精英單位數量（等級 > 10）
(defrule count-elite-units-by-team
  [?friendly-elite <- (acc/count) :from [Unit (= team :friendly) (> level 10)]]
  [?enemy-elite <- (acc/count) :from [Unit (= team :enemy) (> level 10)]]
  (not [EliteCount])
  =>
  (insert! (->EliteCount :friendly ?friendly-elite))
  (insert! (->EliteCount :enemy ?enemy-elite)))

;; 規則：統計不同類型的單位數量
(defrule count-units-by-type
  [?warriors <- (acc/count) :from [Unit (= unit-type :warrior)]]
  [?mages <- (acc/count) :from [Unit (= unit-type :mage)]]
  [?archers <- (acc/count) :from [Unit (= unit-type :archer)]]
  =>
  (println (str "戰士:" ?warriors ", 法師:" ?mages ", 弓手:" ?archers)))
```

### 4.5.3 使用 :from 進行轉換

```clojure
;; 規則：收集單位的 ID 列表（而非整個事實）
(defrule collect-unit-ids
  [?ids <- (acc/all) :from [Unit (= id ?id)]]
  (not [UnitIdList])
  =>
  (insert! (->UnitIdList ?ids)))

;; 規則：收集單位的名字列表
(defrule collect-unit-names
  [?names <- (acc/all) :from [Unit (= name ?name)]]
  (not [UnitNameList])
  =>
  (insert! (->UnitNameList ?names)))
```

---

## 4.6 多累加器組合

### 4.6.1 同時使用多個累加器

```clojure
;; 規則：同時計算多個統計指標
(defrule comprehensive-unit-stats
  [?count <- (acc/count) :from [Unit (= team :friendly)]]
  [?total-hp <- (acc/sum :hp) :from [Unit (= team :friendly)]]
  [?min-hp <- (acc/min :hp) :from [Unit (= team :friendly)]]
  [?max-hp <- (acc/max :hp) :from [Unit (= team :friendly)]]
  [?avg-hp <- (acc-avg :hp) :from [Unit (= team :friendly)]]
  (not [TeamStats])
  =>
  (insert! (->TeamStats :friendly 
                        ?count 
                        ?total-hp 
                        ?min-hp 
                        ?max-hp 
                        ?avg-hp)))
```

### 4.6.2 累加器之間的依賴

```clojure
;; 規則：先收集所有單位，再計算進階統計
(defrule advanced-statistics
  [?units <- (acc/all) :from [Unit (= team :friendly)]]
  (not [AdvancedStats])
  =>
  (let [count (count ?units)
        total-hp (reduce + (map :hp ?units))
        avg-hp (/ total-hp count)
        hp-variance (reduce + (map #(Math/pow (- (:hp %) avg-hp) 2) ?units))
        hp-std-dev (Math/sqrt (/ hp-variance count))]
    (insert! (->AdvancedStats count total-hp avg-hp hp-std-dev))))
```

---

## 4.7 完整範例：戰場統計系統

### 4.7.1 事實定義

```clojure
(ns tutorial.ch04
  (:require [clara.rules :refer :all]))

;; 單位
(defrecord Unit [id name team unit-type hp max-hp attack defense level x y])

;; 戰鬥事件
(defrecord DamageEvent [source-id target-id damage])
(defrecord KillEvent [killer-id victim-id])

;; 統計結果
(defrecord TeamStats [team unit-count total-hp avg-hp total-attack avg-attack])
(defrecord ThreatAssessment [most-threatening-id threat-score])
(defrecord BattleReport [duration total-damage total-kills winning-team])
(defrecord PerformanceMetric [unit-id damage-dealt damage-taken kills deaths])
```

### 4.7.2 規則定義

```clojure
;; 規則1：基礎團隊統計
(defrule basic-team-stats
  [?count <- (acc/count) :from [Unit (= team ?team)]]
  [?total-hp <- (acc/sum :hp) :from [Unit (= team ?team)]]
  [?total-attack <- (acc/sum :attack) :from [Unit (= team ?team)]]
  [?units <- (acc/all) :from [Unit (= team ?team)]]
  (not [TeamStats (= team ?team)])
  =>
  (let [avg-hp (if (> ?count 0) (/ ?total-hp ?count) 0)
        avg-attack (if (> ?count 0) (/ ?total-attack ?count) 0)]
    (insert! (->TeamStats ?team ?count ?total-hp avg-hp ?total-attack avg-attack))))

;; 規則2：威脅評估（找出攻擊力最高的敵方單位）
(defrule threat-assessment
  [?max-attack <- (acc/max :attack) :from [Unit (= team :enemy)]]
  [?threats <- (acc/all) :from [Unit (= team :enemy) (= attack ?max-attack)]]
  (not [ThreatAssessment])
  =>
  (let [most-threatening-id (:id (first ?threats))
        threat-score ?max-attack]
    (insert! (->ThreatAssessment most-threatening-id threat-score))))

;; 規則3：個人戰績統計
(defrule individual-performance
  [Unit (= id ?id)]
  [?damage-dealt <- (acc/sum :damage) :from [DamageEvent (= source-id ?id)]]
  [?damage-taken <- (acc/sum :damage) :from [DamageEvent (= target-id ?id)]]
  [?kills <- (acc/count) :from [KillEvent (= killer-id ?id)]]
  [?deaths <- (acc/count) :from [KillEvent (= victim-id ?id)]]
  (not [PerformanceMetric (= unit-id ?id)])
  =>
  (insert! (->PerformanceMetric ?id 
                                ?damage-dealt 
                                ?damage-taken 
                                ?kills 
                                ?deaths)))

;; 規則4：戰力平衡分析
(defrule power-balance-analysis
  [?friendly-stats <- (acc/all) :from [TeamStats (= team :friendly)]]
  [?enemy-stats <- (acc/all) :from [TeamStats (= team :enemy)]]
  (not [PowerBalance])
  =>
  (let [friendly-power (->> ?friendly-stats first :total-attack)
        enemy-power (->> ?enemy-stats first :total-attack)
        power-ratio (if (> enemy-power 0) 
                      (/ friendly-power enemy-power) 
                      1)]
    (insert! (->PowerBalance friendly-power enemy-power power-ratio))))

;; 規則5：戰鬥報告生成
(defrule generate-battle-report
  [?total-damage <- (acc/sum :damage) :from [DamageEvent]]
  [?total-kills <- (acc/count) :from [KillEvent]]
  [?friendly-stats <- (acc/all) :from [TeamStats (= team :friendly)]]
  [?enemy-stats <- (acc/all) :from [TeamStats (= team :enemy)]]
  (not [BattleReport])
  =>
  (let [friendly-count (->> ?friendly-stats first :unit-count)
        enemy-count (->> ?enemy-stats first :unit-count)
        winning-team (cond
                       (zero? enemy-count) :friendly
                       (zero? friendly-count) :enemy
                       :else :ongoing)]
    (insert! (->BattleReport 0 ?total-damage ?total-kills winning-team))))
```

### 4.7.3 執行範例

```clojure
(defn simulate-battle-statistics []
  (let [session (-> (mk-session 'tutorial.ch04)
                    (insert (->Unit "u1" "戰士" :friendly :warrior 100 100 30 20 5 0 0))
                    (insert (->Unit "u2" "法師" :friendly :mage 80 80 40 10 6 1 0))
                    (insert (->Unit "u3" "牧師" :friendly :cleric 90 90 15 25 4 2 0))
                    (insert (->Unit "e1" "獸人" :enemy :warrior 120 120 35 15 5 5 0))
                    (insert (->Unit "e2" "哥布林" :enemy :archer 60 60 25 10 3 6 0))
                    (insert (->DamageEvent "u1" "e1" 25))
                    (insert (->DamageEvent "u1" "e1" 30))
                    (insert (->DamageEvent "e1" "u1" 40))
                    (insert (->KillEvent "u1" "e2"))
                    (fire-rules))]
    
    (println "=== 戰場統計報告 ===")
    (println "團隊統計:" (query session TeamStats))
    (println "威脅評估:" (query session ThreatAssessment))
    (println "個人戰績:" (query session PerformanceMetric))
    (println "戰力平衡:" (query session PowerBalance))
    (println "戰鬥報告:" (query session BattleReport))))
```

---

## 4.8 效能考量

### 4.8.1 累加器效能比較

| 累加器 | 時間複雜度 | 空間複雜度 | 適用場景 |
|--------|-----------|-----------|----------|
| `acc/count` | O(1) | O(1) | 簡單計數 |
| `acc/sum` | O(1) | O(1) | 數值加總 |
| `acc/min`/`acc/max` | O(1) | O(1) | 極值查找 |
| `acc/all` | O(n) | O(n) | 需要完整列表 |
| 自定義累加器 | 依實作而定 | 依實作而定 | 特殊需求 |

### 4.8.2 優化技巧

```clojure
;; ❌ 效率差：重複計算相同聚合
(defrule inefficient-rule
  [?count <- (acc/count) :from [Unit]]
  [?total-hp <- (acc/sum :hp) :from [Unit]]
  [?avg-hp <- (acc-avg :hp) :from [Unit]]
  =>
  ;; 三個累加器各自遍歷所有 Unit
  )

;; ✅ 效率好：一次收集所有資料再計算
(defrule efficient-rule
  [?units <- (acc/all) :from [Unit]]
  =>
  (let [count (count ?units)
        total-hp (reduce + (map :hp ?units))
        avg-hp (/ total-hp count)]
    ;; 一次遍歷完成所有計算
    ))
```

### 4.8.3 累加器與事實索引

```clojure
;; 使用索引加速查詢
(defrecord Unit [id team hp level])

;; 為常用查詢欄位建立索引
;; Clara Rules 會自動為記錄的欄位建立索引

;; 高效查詢：使用索引欄位
(defrule efficient-query
  [?friendly-units <- (acc/all) :from [Unit (= team :friendly)]]  ;; team 有索引
  =>
  )

;; 低效查詢：使用非索引欄位進行複雜計算
(defrule inefficient-query
  [?units <- (acc/all) :from [Unit (> hp (* level 10))]]  ;; 需要計算
  =>
  )
```

---

## 4.9 進階練習

### 練習1：自定義百分位數累加器

實作一個可以計算任意百分位數的累加器：

- `acc-percentile` 接受一個百分位參數（如 0.5 表示中位數，0.9 表示第 90 百分位）
- 支援增量更新
- 用於分析傷害分佈、生命值分佈等

### 練習2：滑動窗口累加器

實作一個時間窗口累加器：

- `acc-sliding-window` 接受窗口大小（如 5 秒）
- 只統計窗口內的事件
- 用於即時 DPS 計算、短期趨勢分析

### 練習3：多維度分組累加器

實作一個支援多維度分組的累加器：

- 同時按 `team` 和 `unit-type` 分組
- 計算每個組的數量、平均攻擊力等
- 輸出分組統計結果

---

## 4.10 小結

本章涵蓋了累加器的進階用法：

| 重點 | 說明 |
|------|------|
| **內建累加器** | `acc/count`、`acc/sum`、`acc/min`、`acc/max`、`acc/all`、`acc/distinct` |
| **自定義累加器** | 實作 `add`、`remove`、`retract`、`value` 方法 |
| **條件篩選** | 在 `:from` 中使用條件約束 |
| **多累加器組合** | 同時使用多個累加器或依賴關係 |
| **效能優化** | 避免重複遍歷，善用索引 |

下一步，我們將在第5章學習**鏈結串列（Linked List）**的實作與推論。

---

是否需要我繼續撰寫**第5章：鏈結串列**？
# 第5章：鏈結串列（Linked List）

## 5.1 學習目標

完成本章後，你將能夠：

- 理解如何在規則引擎中表示鏈結串列結構
- 實現串列的遍歷、插入、刪除操作
- 使用規則推論串列的屬性（長度、環路檢測等）
- 掌握串列結構在遊戲邏輯中的應用（如連擊、任務鏈）
- 理解鏈結串列與其他結構的組合使用

---

## 5.2 核心概念

### 5.2.1 為什麼需要鏈結串列？

在規則引擎中，傳統的序列（如 Clojure vector）是**靜態**的，修改後需要重新插入整個序列。鏈結串列允許我們：

- **增量修改**：只修改受影響的節點
- **反應式推論**：當節點變化時自動更新關聯屬性
- **動態結構**：支援運行時的插入、刪除、重排

```
┌─────────────────────────────────────────────────────────────┐
│                    鏈結串列結構                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Node A ──next──→ Node B ──next──→ Node C ──next──→ nil   │
│     ↑                                                        │
│     │                                                        │
│   head                                                       │
│                                                             │
│   每個節點包含：                                             │
│   - id: 節點唯一標識                                         │
│   - next-id: 下一個節點的 id                                 │
│   - data: 節點承載的資料                                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.2.2 鏈結串列的表達方式

```clojure
;; 節點事實
(defrecord ListNode [id next-id data])

;; 串列頭部標記
(defrecord ListHead [id first-node-id])

;; 串列尾部標記（可選）
(defrecord ListTail [id last-node-id])
```

---

## 5.3 基礎鏈結串列操作

### 5.3.1 事實定義

```clojure
(ns tutorial.ch05
  (:require [clara.rules :refer :all]))

;; 鏈結串列節點
(defrecord ListNode [id next-id value])

;; 串列頭部
(defrecord LinkedList [id head-id])

;; 輔助：用於遍歷的中間結果
(defrecord TraversalState [list-id current-node-id position])
(defrecord ListLength [list-id length])
(defrecord NodePosition [list-id node-id position])
```

### 5.3.2 遍歷串列

```clojure
;; 規則1：開始遍歷（從頭部開始）
(defrule start-traversal
  [LinkedList (= id ?list-id) (= head-id ?head-id)]
  (not [TraversalState (= list-id ?list-id)])
  =>
  (insert! (->TraversalState ?list-id ?head-id 0)))

;; 規則2：遍歷下一個節點
(defrule traverse-next
  [TraversalState (= list-id ?list-id) 
                  (= current-node-id ?current-id)
                  (= position ?pos)]
  [ListNode (= id ?current-id) (= next-id ?next-id) (not= ?next-id nil)]
  (not [TraversalState (= list-id ?list-id) (= current-node-id ?next-id)])
  =>
  (insert! (->TraversalState ?list-id ?next-id (inc ?pos))))

;; 規則3：記錄節點位置
(defrule record-node-position
  [TraversalState (= list-id ?list-id) 
                  (= current-node-id ?node-id)
                  (= position ?pos)]
  (not [NodePosition (= list-id ?list-id) (= node-id ?node-id)])
  =>
  (insert! (->NodePosition ?list-id ?node-id ?pos)))

;; 規則4：計算串列長度（遍歷到尾部）
(defrule calculate-length
  [TraversalState (= list-id ?list-id) 
                  (= current-node-id ?node-id)
                  (= position ?pos)]
  [ListNode (= id ?node-id) (= next-id nil)]
  (not [ListLength (= list-id ?list-id)])
  =>
  (insert! (->ListLength ?list-id (inc ?pos))))
```

### 5.3.3 完整遍歷範例

```clojure
(defn demonstrate-list-traversal []
  ;; 建立串列: A -> B -> C
  (let [session (-> (mk-session 'tutorial.ch05)
                    (insert (->ListNode "A" "B" {:name "節點A" :value 10}))
                    (insert (->ListNode "B" "C" {:name "節點B" :value 20}))
                    (insert (->ListNode "C" nil {:name "節點C" :value 30}))
                    (insert (->LinkedList "list-1" "A"))
                    (fire-rules))]
    
    (println "=== 遍歷結果 ===")
    (println "節點位置:" (query session NodePosition))
    (println "串列長度:" (query session ListLength))))
```

---

## 5.4 進階串列操作

### 5.4.1 在特定位置插入節點

```clojure
;; 插入請求事實
(defrecord InsertRequest [list-id after-node-id new-node-id new-node-value])

;; 規則：在指定節點後插入新節點
(defrule insert-after-node
  [InsertRequest (= list-id ?list-id) 
                  (= after-node-id ?after-id)
                  (= new-node-id ?new-id)
                  (= new-node-value ?value)]
  [ListNode (= id ?after-id) (= next-id ?old-next) :as ?after-node]
  (not [ListNode (= id ?new-id)])  ;; 確保新節點不存在
  =>
  ;; 1. 更新原節點的 next-id 指向新節點
  (update! ?after-node assoc :next-id ?new-id)
  ;; 2. 插入新節點，next-id 指向原來的下一個節點
  (insert! (->ListNode ?new-id ?old-next ?value)))

;; 規則：在串列頭部插入
(defrule insert-at-head
  [InsertRequest (= list-id ?list-id) 
                  (= after-node-id :head)  ;; 特殊標記表示頭部插入
                  (= new-node-id ?new-id)
                  (= new-node-value ?value)]
  [LinkedList (= id ?list-id) (= head-id ?old-head) :as ?list]
  (not [ListNode (= id ?new-id)])
  =>
  (update! ?list assoc :head-id ?new-id)
  (insert! (->ListNode ?new-id ?old-head ?value)))
```

### 5.4.2 刪除節點

```clojure
;; 刪除請求事實
(defrecord DeleteRequest [list-id node-id])

;; 規則：刪除節點（處理頭部刪除）
(defrule delete-head-node
  [DeleteRequest (= list-id ?list-id) (= node-id ?node-id)]
  [LinkedList (= id ?list-id) (= head-id ?node-id) :as ?list]
  [ListNode (= id ?node-id) (= next-id ?next-id)]
  =>
  (update! ?list assoc :head-id ?next-id)
  (retract! ?node))

;; 規則：刪除節點（處理非頭部刪除）
(defrule delete-node
  [DeleteRequest (= list-id ?list-id) (= node-id ?node-id)]
  [ListNode (= id ?prev-id) (= next-id ?node-id) :as ?prev-node]
  [ListNode (= id ?node-id) (= next-id ?next-id) :as ?target-node]
  (not [LinkedList (= head-id ?node-id)])  ;; 不是頭部
  =>
  (update! ?prev-node assoc :next-id ?next-id)
  (retract! ?target-node))
```

### 5.4.3 串列反轉

```clojure
;; 反轉請求
(defrecord ReverseList [list-id])

;; 輔助：反轉過程中的狀態
(defrecord ReverseState [list-id current-node-id prev-node-id])

;; 規則：開始反轉
(defrule start-reverse
  [ReverseList (= list-id ?list-id)]
  [LinkedList (= id ?list-id) (= head-id ?head-id)]
  (not [ReverseState (= list-id ?list-id)])
  =>
  (insert! (->ReverseState ?list-id ?head-id nil)))

;; 規則：反轉節點的 next 指針
(defrule reverse-node
  [ReverseState (= list-id ?list-id) 
                 (= current-node-id ?current)
                 (= prev-node-id ?prev)]
  [ListNode (= id ?current) (= next-id ?original-next) :as ?node]
  =>
  (update! ?node assoc :next-id ?prev)
  (if (nil? ?original-next)
    ;; 到達原尾部，更新頭部
    (do (update! (first (query session LinkedList #(-> % :id (= ?list-id)))) 
                 assoc :head-id ?current)
        (retract! (first (query session ReverseState #(-> % :list-id (= ?list-id))))))
    ;; 繼續處理下一個節點
    (insert! (->ReverseState ?list-id ?original-next ?current))))
```

---

## 5.5 串列屬性推論

### 5.5.1 計算串列總和

```clojure
;; 規則：計算節點值總和
(defrule calculate-list-sum
  [LinkedList (= id ?list-id) (= head-id ?head-id)]
  [?sum <- (acc/sum :value) :from [ListNode (->> (collect-nodes ?list-id) (contains? ?node-id))]]
  (not [ListSum (= list-id ?list-id)])
  =>
  (insert! (->ListSum ?list-id ?sum)))

;; 輔助函數：收集串列中所有節點（使用累加器）
(defrule collect-all-nodes
  [LinkedList (= id ?list-id) (= head-id ?head-id)]
  [?nodes <- (acc/all) :from [ListNode (is-in-list? ?list-id node-id)]]
  (not [AllNodes (= list-id ?list-id)])
  =>
  (insert! (->AllNodes ?list-id ?nodes)))

;; 輔助函數：判斷節點是否屬於某個串列
(defn is-in-list? [list-id node-id]
  ;; 實現略，需要遍歷或使用位置記錄
  )
```

### 5.5.2 環路檢測

```clojure
;; 環路檢測狀態
(defrecord CycleDetectionState [list-id slow-node-id fast-node-id])

;; 規則：開始環路檢測（Floyd 判圈算法）
(defrule start-cycle-detection
  [LinkedList (= id ?list-id) (= head-id ?head-id)]
  (not [CycleDetectionState (= list-id ?list-id)])
  (not [HasCycle (= list-id ?list-id)])
  =>
  (insert! (->CycleDetectionState ?list-id ?head-id ?head-id)))

;; 規則：移動快慢指針
(defrule move-pointers
  [CycleDetectionState (= list-id ?list-id) 
                        (= slow-node-id ?slow)
                        (= fast-node-id ?fast)]
  [ListNode (= id ?slow) (= next-id ?slow-next)]
  [ListNode (= id ?fast) (= next-id ?fast-next1)]
  [ListNode (= id ?fast-next1) (= next-id ?fast-next2)]
  (not (and (= ?slow-next ?fast-next2) (not (nil? ?fast-next2))))  ;; 未相遇
  =>
  (insert! (->CycleDetectionState ?list-id ?slow-next ?fast-next2)))

;; 規則：檢測到環路
(defrule cycle-detected
  [CycleDetectionState (= list-id ?list-id) 
                        (= slow-node-id ?slow)
                        (= fast-node-id ?fast)]
  [ListNode (= id ?slow) (= next-id ?slow-next)]
  [ListNode (= id ?fast) (= next-id ?fast-next)]
  (= ?slow-next ?fast)  ;; 快慢指針相遇
  (not [HasCycle (= list-id ?list-id)])
  =>
  (insert! (->HasCycle ?list-id true))
  (retract! (first (query session CycleDetectionState #(-> % :list-id (= ?list-id))))))
```

---

## 5.6 完整範例：連擊系統

### 5.6.1 場景說明

實現一個格鬥遊戲的連擊系統：
- 玩家可以執行輕攻擊、重攻擊、特殊技
- 特定順序的攻擊組合觸發連擊技
- 連擊有時間限制（3秒內未輸入則重置）
- 連擊計數器顯示當前連擊數

### 5.6.2 事實定義

```clojure
(ns tutorial.ch05.combo-system
  (:require [clara.rules :refer :all]))

;; 攻擊事件
(defrecord AttackInput [player-id attack-type timestamp])

;; 連擊鏈節點
(defrecord ComboNode [id next-id attack-type combo-name damage])

;; 當前連擊狀態
(defrecord CurrentCombo [player-id current-node-id combo-count last-attack-time])

;; 連擊結果
(defrecord ComboExecuted [player-id combo-name damage timestamp])

;; 連擊重置
(defrecord ComboReset [player-id reason])

;; 預定義連擊鏈
(defrecord ComboChain [id head-id name])
```

### 5.6.3 連擊鏈定義

```clojure
;; 建立連擊鏈：輕攻擊 → 輕攻擊 → 重攻擊 → 特殊技
(def combo-chains
  [(->ComboChain "chain-1" "L1" "三連擊")
   (->ComboNode "L1" "L2" :light nil 10)
   (->ComboNode "L2" "H1" :light nil 15)
   (->ComboNode "H1" "S1" :heavy nil 25)
   (->ComboNode "S1" nil :special "真·三連擊" 50)])
```

### 5.6.4 規則定義

```clojure
;; 規則1：開始新連擊（第一次攻擊）
(defrule start-new-combo
  [AttackInput (= player-id ?player-id) (= attack-type ?type) (= timestamp ?ts)]
  (not [CurrentCombo (= player-id ?player-id)])
  [ComboChain (= id ?chain-id) (= head-id ?head-id)]
  [ComboNode (= id ?head-id) (= attack-type ?type) :as ?first-node]
  =>
  (insert! (->CurrentCombo ?player-id ?head-id 1 ?ts)))

;; 規則2：延續連擊（匹配下一個攻擊）
(defrule continue-combo
  [AttackInput (= player-id ?player-id) (= attack-type ?type) (= timestamp ?ts)]
  [CurrentCombo (= player-id ?player-id) 
                (= current-node-id ?current-id)
                (= combo-count ?count)
                (= last-attack-time ?last-ts)]
  (< (- ?ts ?last-ts) 3000)  ;; 3秒內
  [ComboNode (= id ?current-id) (= next-id ?next-id) (not= ?next-id nil)]
  [ComboNode (= id ?next-id) (= attack-type ?type) :as ?next-node]
  =>
  (update! (first (query session CurrentCombo #(-> % :player-id (= ?player-id))))
           assoc 
           :current-node-id ?next-id
           :combo-count (inc ?count)
           :last-attack-time ?ts))

;; 規則3：完成連擊（到達鏈尾）
(defrule complete-combo
  [AttackInput (= player-id ?player-id) (= attack-type ?type) (= timestamp ?ts)]
  [CurrentCombo (= player-id ?player-id) 
                (= current-node-id ?current-id)
                (= combo-count ?count)
                (= last-attack-time ?last-ts)]
  (< (- ?ts ?last-ts) 3000)
  [ComboNode (= id ?current-id) (= next-id nil) (= combo-name ?combo-name) (= damage ?damage)]
  (= attack-type ?type)  ;; 匹配最後一擊的類型
  =>
  (insert! (->ComboExecuted ?player-id ?combo-name ?damage ?ts))
  (retract! (first (query session CurrentCombo #(-> % :player-id (= ?player-id))))))

;; 規則4：連擊超時重置
(defrule combo-timeout
  [CurrentCombo (= player-id ?player-id) (= last-attack-time ?last-ts)]
  [AttackInput (= player-id ?player-id) (= timestamp ?ts)]
  (>= (- ?ts ?last-ts) 3000)
  =>
  (insert! (->ComboReset ?player-id :timeout))
  (retract! (first (query session CurrentCombo #(-> % :player-id (= ?player-id))))))

;; 規則5：錯誤輸入重置
(defrule wrong-input-reset
  [AttackInput (= player-id ?player-id) (= attack-type ?type) (= timestamp ?ts)]
  [CurrentCombo (= player-id ?player-id) (= current-node-id ?current-id)]
  [ComboNode (= id ?current-id) (= next-id ?next-id)]
  [ComboNode (= id ?next-id) (= attack-type ?expected-type) (not= ?type ?expected-type)]
  =>
  (insert! (->ComboReset ?player-id :wrong-input))
  (retract! (first (query session CurrentCombo #(-> % :player-id (= ?player-id))))))
```

### 5.6.5 執行範例

```clojure
(defn simulate-combo-system []
  (let [session (-> (mk-session 'tutorial.ch05.combo-system)
                    (insert-all combo-chains)
                    (insert (->AttackInput "player-1" :light 1000))
                    (insert (->AttackInput "player-1" :light 1200))
                    (insert (->AttackInput "player-1" :heavy 1400))
                    (insert (->AttackInput "player-1" :special 1600))
                    (fire-rules))]
    
    (println "=== 連擊系統執行結果 ===")
    (println "執行的連擊:" (query session ComboExecuted))
    (println "重置事件:" (query session ComboReset))
    (println "當前連擊狀態:" (query session CurrentCombo))))
```

---

## 5.7 應用場景

### 5.7.1 任務鏈系統

```clojure
;; 任務節點
(defrecord QuestNode [id next-id quest-name requirements rewards])

;; 玩家進度
(defrecord PlayerQuestProgress [player-id current-quest-id completed-quests])

;; 規則：完成任務後自動解鎖下一個
(defrule complete-quest-unlock-next
  [QuestComplete (= player-id ?player-id) (= quest-id ?quest-id)]
  [PlayerQuestProgress (= player-id ?player-id) (= current-quest-id ?quest-id)]
  [QuestNode (= id ?quest-id) (= next-id ?next-id)]
  =>
  (update! (first (query session PlayerQuestProgress #(-> % :player-id (= ?player-id))))
           assoc 
           :current-quest-id ?next-id
           :completed-quests (conj completed-quests ?quest-id)))
```

### 5.7.2 技能樹系統

```clojure
;; 技能節點
(defrecord SkillNode [id next-id skill-name required-level required-skill])

;; 玩家技能狀態
(defrecord PlayerSkills [player-id learned-skills])

;; 規則：學習前置技能後解鎖新技能
(defrule unlock-skill
  [PlayerSkills (= player-id ?player-id) (= learned-skills ?learned)]
  [SkillNode (= id ?skill-id) (= required-skill ?required)]
  (contains? ?learned ?required)
  (not [UnlockedSkill (= player-id ?player-id) (= skill-id ?skill-id)])
  =>
  (insert! (->UnlockedSkill ?player-id ?skill-id)))
```

### 5.7.3 對話樹系統

```clojure
;; 對話節點
(defrecord DialogNode [id next-id speaker text options])

;; 對話狀態
(defrecord DialogState [player-id current-node-id history])

;; 規則：根據玩家選擇切換對話節點
(defrule handle-dialog-choice
  [DialogChoice (= player-id ?player-id) (= choice ?choice)]
  [DialogState (= player-id ?player-id) (= current-node-id ?node-id)]
  [DialogNode (= id ?node-id) (= next-id ?next-id-map)]
  =>
  (let [next-id (get ?next-id-map ?choice)]
    (update! (first (query session DialogState #(-> % :player-id (= ?player-id))))
             assoc 
             :current-node-id next-id
             :history (conj history ?node-id))))
```

---

## 5.8 效能考量與最佳實踐

### 5.8.1 避免長鏈遞迴

```clojure
;; ❌ 避免：深度遞迴遍歷
(defrule recursive-traverse
  [TraverseState (= current-id ?id)]
  [ListNode (= id ?id) (= next-id ?next)]
  =>
  (insert! (->TraverseState ?next)))  ;; 可能導致大量規則觸發

;; ✅ 推薦：使用累加器一次性收集
(defrule efficient-traverse
  [LinkedList (= id ?list-id) (= head-id ?head)]
  [?nodes <- (acc/all) :from [ListNode (in-list? ?list-id node-id)]]
  =>
  (process-nodes ?nodes))
```

### 5.8.2 使用索引加速查詢

```clojure
;; 為常用查詢建立輔助事實
(defrule index-nodes-by-list
  [ListNode (= id ?node-id) :as ?node]
  (not [NodeInList (= list-id ?list-id) (= node-id ?node-id)])
  =>
  ;; 預先計算節點所屬串列，避免每次遍歷
  (insert! (->NodeInList (find-list-id ?node-id) ?node-id)))
```

### 5.8.3 批量操作優化

```clojure
;; ❌ 避免：逐個插入節點
(doseq [node new-nodes]
  (insert node))

;; ✅ 推薦：批量插入
(insert-all new-nodes)
```

---

## 5.9 進階練習

### 練習1：雙向鏈結串列

擴展現有實作，支援雙向鏈結串列：

- 節點增加 `prev-id` 欄位
- 實作向前遍歷
- 實作從任意位置高效刪除

### 練習2：跳躍串列（Skip List）

實作一個跳躍串列結構：

- 節點有多層 next 指針
- 實作 O(log n) 的查找
- 用於排行榜系統

### 練習3：循環鏈結串列

實作循環鏈結串列（最後一個節點指向頭部）：

- 修改節點結構支援循環
- 實現環路檢測（已有）
- 實現約瑟夫問題（Josephus Problem）的規則解法

### 練習4：LRU 快取

使用鏈結串列實現 LRU 快取：

- 雙向鏈結串列維護訪問順序
- HashMap 記錄節點位置
- 規則：訪問節點時移動到頭部
- 規則：快取滿時移除尾部節點

---

## 5.10 小結

本章涵蓋了鏈結串列在規則引擎中的完整實作：

| 重點 | 說明 |
|------|------|
| **結構表示** | 使用 `ListNode` 和 `LinkedList` 事實 |
| **基本操作** | 遍歷、插入、刪除、反轉 |
| **屬性推論** | 長度、總和、環路檢測 |
| **應用場景** | 連擊系統、任務鏈、技能樹、對話樹 |
| **效能優化** | 避免深度遞迴、使用索引、批量操作 |

鏈結串列是其他複雜結構的基礎。掌握後，我們將在第6章學習**時序事件序列**，處理基於時間的事件鏈。

---

是否需要我繼續撰寫**第6章：時序事件序列**？

# 第6章：時序事件序列（Temporal Sequence）

## 6.1 學習目標

完成本章後，你將能夠到：

- 理解在規則引擎中表示和處理時間的概念
- 實現事件序列的順序匹配
- 實作時間窗口內的模式檢測
- 掌握連擊系統、行為識別等時序應用
- 處理時間相關的常見陷阱

---

## 6.2 核心概念

### 6.2.1 什麼是時序事件序列？

時序事件序列（Temporal Sequence）是指**隨著時間推移發生的事件流**，規則引擎需要識別這些事件之間的**順序關係**和**時間約束**。

```
┌─────────────────────────────────────────────────────────────┐
│                    時序事件序列                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   時間軸 ──────────────────────────────────────────────►    │
│          │         │         │         │                  │
│          ▼         ▼         ▼         ▼                  │
│       事件A     事件B     事件C     事件D                   │
│       (t=0)    (t=100)   (t=250)   (t=300)                │
│                                                             │
│   模式檢測：                                                │
│   - 順序模式：A → B → C                                    │
│   - 時間窗口：B 和 C 之間 < 200ms                          │
│   - 重複模式：A 出現 3 次                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 6.2.2 時序模式類型

| 模式類型 | 說明 | 範例 |
|----------|------|------|
| **嚴格順序** | A 必須在 B 之前 | 登入 → 購買 |
| **時間窗口** | 事件在指定時間內發生 | 3秒內完成連擊 |
| **重複模式** | 相同事件重複 N 次 | 輕攻擊 × 3 |
| **缺失檢測** | 某事件未發生 | 10秒未收到心跳 |
| **複合模式** | 多種模式組合 | (A→B) 且 C 在 5秒內 |

---

## 6.3 基礎時序表示

### 6.3.1 帶時間戳的事實

```clojure
(ns tutorial.ch06
  (:require [clara.rules :refer :all]))

;; 基礎事件
(defrecord Event [id type timestamp data])

;; 帶時間戳的遊戲事件
(defrecord GameEvent [player-id event-type timestamp value])

;; 時序狀態記錄
(defrecord TemporalState [player-id last-event-type last-timestamp event-count])

;; 檢測到的模式
(defrecord PatternDetected [player-id pattern-name start-time end-time])
```

### 6.3.2 簡單順序檢測

```clojure
;; 規則：檢測 A → B 順序
(defrule detect-a-then-b
  [GameEvent (= player-id ?player-id) (= event-type :event-a) (= timestamp ?t1)]
  [GameEvent (= player-id ?player-id) (= event-type :event-b) (= timestamp ?t2)
   (> ?t2 ?t1)]  ;; B 在 A 之後
  (not [PatternDetected (= player-id ?player-id) (= pattern-name "A→B")])
  =>
  (insert! (->PatternDetected ?player-id "A→B" ?t1 ?t2)))

;; 規則：檢測連續的相同事件
(defrule detect-consecutive-same-event
  [GameEvent (= player-id ?player-id) (= event-type ?type) (= timestamp ?t1)]
  [GameEvent (= player-id ?player-id) (= event-type ?type) (= timestamp ?t2)
   (> ?t2 ?t1)]
  (not [GameEvent (= player-id ?player-id) (= event-type ?type) 
                 (> timestamp ?t1) (< timestamp ?t2)])  ;; 中間沒有其他相同事件
  =>
  (insert! (->PatternDetected ?player-id (str ?type "→" ?type) ?t1 ?t2)))
```

### 6.3.3 使用累加器收集事件序列

```clojure
;; 規則：收集玩家最近的事件序列（最多10個）
(defrule collect-recent-events
  [GameEvent (= player-id ?player-id) (= timestamp ?ts)]
  (not [PlayerEventHistory (= player-id ?player-id)])
  =>
  (insert! (->PlayerEventHistory ?player-id [])))

(defrule update-event-history
  [GameEvent (= player-id ?player-id) (= event-type ?type) (= timestamp ?ts) :as ?event]
  [PlayerEventHistory (= player-id ?player-id) (= events ?events) :as ?history]
  =>
  (let [new-events (take 10 (conj ?events ?event))]  ;; 保留最近10個
    (update! ?history assoc :events new-events)))
```

---

## 6.4 時間窗口檢測

### 6.4.1 固定時間窗口

```clojure
;; 規則：檢測 5 秒內的連續攻擊
(defrule detect-combo-in-window
  [GameEvent (= player-id ?player-id) (= event-type :attack) (= timestamp ?t1)]
  [GameEvent (= player-id ?player-id) (= event-type :attack) (= timestamp ?t2)
   (> ?t2 ?t1) (<= (- ?t2 ?t1) 5000)]  ;; 5秒內
  (not [GameEvent (= player-id ?player-id) (= event-type :attack)
                 (> timestamp ?t1) (< timestamp ?t2)])
  (not [ComboDetected (= player-id ?player-id) (= start ?t1)])
  =>
  (insert! (->ComboDetected ?player-id ?t1 ?t2 2)))

;; 規則：檢測 3 秒內的技能連招
(defrule detect-skill-combo
  [GameEvent (= player-id ?player-id) (= event-type :skill) (= timestamp ?t1)]
  [GameEvent (= player-id ?player-id) (= event-type :skill) (= timestamp ?t2)
   (> ?t2 ?t1) (<= (- ?t2 ?t1) 3000)]
  (not [SkillComboDetected (= player-id ?player-id)])
  =>
  (insert! (->SkillComboDetected ?player-id ?t1 ?t2)))
```

### 6.4.2 滑動時間窗口

```clojure
;; 規則：檢測 10 秒內的傷害總和
(defrule damage-in-window
  [?damage-events <- (acc/all) :from [GameEvent (= event-type :damage) (> timestamp ?window-start)]]
  [WindowState (= window-start ?window-start) (= window-end ?window-end)]
  (not [DamageSum])
  =>
  (let [total-damage (reduce + (map :value ?damage-events))]
    (insert! (->DamageSum ?window-start ?window-end total-damage))))

;; 規則：滑動窗口更新（每秒）
(defrule slide-time-window
  [WindowState (= window-start ?old-start) (= window-end ?old-end) :as ?state]
  [TimerEvent (= type :tick) (= timestamp ?now)]
  (>= ?now (+ ?old-start 1000))  ;; 每秒滑動
  =>
  (update! ?state assoc 
           :window-start (+ ?old-start 1000)
           :window-end (+ ?old-end 1000)))
```

### 6.4.3 衰減窗口

```clojure
;; 規則：指數衰減的加權事件計數
(defrecord DecayingCounter [player-id value last-update decay-rate])

(defrule update-decaying-counter
  [GameEvent (= player-id ?player-id) (= timestamp ?now) :as ?event]
  [DecayingCounter (= player-id ?player-id) (= value ?old-value) 
                   (= last-update ?last) :as ?counter]
  (not [CounterUpdated (= player-id ?player-id)])
  =>
  (let [time-delta (- ?now ?last)
        decay-factor (Math/exp (- (* ?decay-rate time-delta)))
        new-value (+ 1 (* ?old-value decay-factor))]
    (update! ?counter assoc :value new-value :last-update ?now)))
```

---

## 6.5 複雜時序模式

### 6.5.1 缺失事件檢測

```clojure
;; 規則：檢測心跳超時
(defrule detect-heartbeat-timeout
  [GameEvent (= player-id ?player-id) (= event-type :heartbeat) (= timestamp ?last-heartbeat)]
  [CurrentTime (= now ?now)]
  (> (- ?now ?last-heartbeat) 30000)  ;; 30秒未收到心跳
  (not [TimeoutDetected (= player-id ?player-id)])
  =>
  (insert! (->TimeoutDetected ?player-id :heartbeat-timeout)))

;; 規則：檢測連擊中斷
(defrule detect-combo-break
  [GameEvent (= player-id ?player-id) (= event-type :attack) (= timestamp ?t1)]
  (not [GameEvent (= player-id ?player-id) (= event-type :attack) 
                 (> timestamp ?t1) (< timestamp (+ ?t1 3000))])
  [CurrentTime (= now ?now)]
  (> ?now (+ ?t1 3000))
  [ComboState (= player-id ?player-id) (= combo-count ?count) (> ?count 0)]
  (not [ComboBroken (= player-id ?player-id)])
  =>
  (insert! (->ComboBroken ?player-id ?count ?t1)))
```

### 6.5.2 閾值觸發模式

```clojure
;; 規則：檢測短時間內多次傷害
(defrule detect-burst-damage
  [?damage-events <- (acc/all) :from [GameEvent (= event-type :damage) 
                                       (= target-id ?target-id)
                                       (> timestamp (- ?now 2000))]]
  [CurrentTime (= now ?now)]
  (let [total-damage (reduce + (map :value ?damage-events))
        event-count (count ?damage-events)]
    (and (> total-damage 500) (> event-count 3)))
  (not [BurstDamageDetected (= target-id ?target-id)])
  =>
  (insert! (->BurstDamageDetected ?target-id total-damage event-count)))

;; 規則：檢測治療量不足
(defrule detect-insufficient-healing
  [?damage-events <- (acc/sum :value) :from [GameEvent (= event-type :damage)
                                              (= target-id ?target-id)
                                              (> timestamp (- ?now 5000))]]
  [?heal-events <- (acc/sum :value) :from [GameEvent (= event-type :heal)
                                            (= target-id ?target-id)
                                            (> timestamp (- ?now 5000))]]
  [CurrentTime (= now ?now)]
  (< ?heal-events (* ?damage-events 0.5))  ;; 治療量不足傷害量的50%
  (not [HealingInsufficient (= target-id ?target-id)])
  =>
  (insert! (->HealingInsufficient ?target-id ?damage-events ?heal-events)))
```

### 6.5.3 模式否定與排除

```clojure
;; 規則：檢測無閃避的連續命中
(defrule detect-no-dodge-streak
  [GameEvent (= player-id ?attacker) (= event-type :hit) (= timestamp ?t1)]
  [GameEvent (= player-id ?attacker) (= event-type :hit) (= timestamp ?t2)
   (> ?t2 ?t1) (<= (- ?t2 ?t1) 2000)]
  (not [GameEvent (= player-id ?defender) (= event-type :dodge)
                 (> timestamp ?t1) (< timestamp ?t2)])  ;; 期間無閃避
  (not [NoDodgeStreak (= attacker ?attacker)])
  =>
  (insert! (->NoDodgeStreak ?attacker ?t1 ?t2)))
```

---

## 6.6 完整範例：連擊系統（強化版）

### 6.6.1 事實定義

```clojure
(ns tutorial.ch06.combo-system
  (:require [clara.rules :refer :all]))

;; 玩家動作事件
(defrecord ActionEvent [player-id action timestamp frame])

;; 連擊規則定義
(defrecord ComboRule [id name actions required-time-window damage])

;; 連擊狀態
(defrecord ComboState [player-id current-step last-action-time matched-actions])

;; 連擊執行結果
(defrecord ComboExecuted [player-id combo-name damage timestamp])

;; 連擊超時
(defrecord ComboTimeout [player-id])

;; 預定義連擊規則
(def combo-rules
  [(->ComboRule "combo-1" "三連擊" [:light :light :heavy] 3000 50)
   (->ComboRule "combo-2" "快速連打" [:light :light :light] 1500 40)
   (->ComboRule "combo-3" "重擊終結" [:light :heavy :special] 4000 80)
   (->ComboRule "combo-4" "極限連段" [:special :light :heavy :special] 5000 150)])
```

### 6.6.2 規則定義

```clojure
;; 規則1：開始新連擊
(defrule start-combo
  [ActionEvent (= player-id ?player-id) (= action ?action) (= timestamp ?ts)]
  (not [ComboState (= player-id ?player-id)])
  [ComboRule (= id ?rule-id) (= actions [?action & _])]
  =>
  (insert! (->ComboState ?player-id 1 ?ts [?action])))

;; 規則2：延續連擊
(defrule continue-combo
  [ActionEvent (= player-id ?player-id) (= action ?action) (= timestamp ?ts)]
  [ComboState (= player-id ?player-id) (= current-step ?step) 
              (= last-action-time ?last-ts) (= matched-actions ?matched)
              :as ?state]
  [ComboRule (= actions ?actions) (contains? (nth ?actions ?step) ?action)]
  (<= (- ?ts ?last-ts) ?time-window)
  =>
  (let [new-step (inc ?step)
        new-matched (conj ?matched ?action)]
    (update! ?state assoc 
             :current-step new-step
             :last-action-time ?ts
             :matched-actions new-matched)))

;; 規則3：完成連擊
(defrule complete-combo
  [ComboState (= player-id ?player-id) (= current-step ?step)
              (= matched-actions ?matched) (= last-action-time ?ts)
              :as ?state]
  [ComboRule (= id ?rule-id) (= actions ?actions) (= name ?name)
             (= damage ?damage)]
  (= ?step (count ?actions))  ;; 已匹配所有動作
  =>
  (insert! (->ComboExecuted ?player-id ?name ?damage ?ts))
  (retract! ?state))

;; 規則4：連擊超時
(defrule combo-timeout
  [ComboState (= player-id ?player-id) (= last-action-time ?last-ts) :as ?state]
  [ActionEvent (= player-id ?player-id) (= timestamp ?ts)]
  (> (- ?ts ?last-ts) 3000)  ;; 3秒無動作
  =>
  (insert! (->ComboTimeout ?player-id))
  (retract! ?state))

;; 規則5：連擊失敗（動作不匹配）
(defrule combo-failure
  [ActionEvent (= player-id ?player-id) (= action ?action) (= timestamp ?ts)]
  [ComboState (= player-id ?player-id) (= current-step ?step) 
              (= last-action-time ?last-ts) :as ?state]
  [ComboRule (= actions ?actions)]
  (not= ?action (nth ?actions ?step))  ;; 動作不匹配
  (<= (- ?ts ?last-ts) 3000)
  =>
  (retract! ?state))
```

### 6.6.3 執行範例

```clojure
(defn simulate-combo-system []
  (let [session (-> (mk-session 'tutorial.ch06.combo-system)
                    (insert-all combo-rules)
                    (insert (->ActionEvent "player-1" :light 1000 1))
                    (insert (->ActionEvent "player-1" :light 1200 2))
                    (insert (->ActionEvent "player-1" :heavy 1400 3))
                    (insert (->ActionEvent "player-1" :light 1600 4))
                    (insert (->ActionEvent "player-1" :heavy 1800 5))
                    (insert (->ActionEvent "player-1" :special 2000 6))
                    (fire-rules))]
    
    (println "=== 連擊系統執行結果 ===")
    (println "執行的連擊:" (query session ComboExecuted))
    (println "連擊超時:" (query session ComboTimeout))
    (println "連擊狀態:" (query session ComboState))))
```

---

## 6.7 應用場景

### 6.7.1 玩家行為分析

```clojure
;; 規則：檢測新手玩家特徵
(defrule detect-newbie-pattern
  [ActionEvent (= player-id ?player-id) (= action :move-random) (= timestamp ?t1)]
  [ActionEvent (= player-id ?player-id) (= action :attack-air) (= timestamp ?t2)
   (> ?t2 ?t1) (<= (- ?t2 ?t1) 1000)]
  [ActionEvent (= player-id ?player-id) (= action :panic-roll) (= timestamp ?t3)
   (> ?t3 ?t2) (<= (- ?t3 ?t2) 1000)]
  (not [PlayerTag (= player-id ?player-id) (= tag :newbie)])
  =>
  (insert! (->PlayerTag ?player-id :newbie "表現出新手特徵")))

;; 規則：檢測高手玩家特徵
(defrule detect-expert-pattern
  [ActionEvent (= player-id ?player-id) (= action :parry) (= timestamp ?t1)]
  [ActionEvent (= player-id ?player-id) (= action :counter) (= timestamp ?t2)
   (<= (- ?t2 ?t1) 200)]
  [ActionEvent (= player-id ?player-id) (= action :combo) (= timestamp ?t3)
   (<= (- ?t3 ?t2) 500)]
  (not [PlayerTag (= player-id ?player-id) (= tag :expert)])
  =>
  (insert! (->PlayerTag ?player-id :expert "表現出高手特徵")))
```

### 6.7.2 異常檢測

```clojure
;; 規則：檢測可能的作弊行為（異常快的反應時間）
(defrule detect-cheating-suspicion
  [ActionEvent (= player-id ?player-id) (= action :dodge) (= timestamp ?t1)]
  [ActionEvent (= player-id ?player-id) (= action :attack) (= timestamp ?t2)
   (> ?t2 ?t1) (<= (- ?t2 ?t1) 50)]  ;; 50ms內反應，人類不可能
  (not [CheatSuspicion (= player-id ?player-id)])
  =>
  (insert! (->CheatSuspicion ?player-id :impossible-reaction-time)))

;; 規則：檢測資源異常增長
(defrule detect-resource-anomaly
  [?resource-events <- (acc/all) :from [ResourceEvent (= player-id ?player-id)
                                         (> timestamp (- ?now 60000))]]
  [CurrentTime (= now ?now)]
  (let [growth-rate (calculate-growth-rate ?resource-events)]
    (> growth-rate 1000))  ;; 每秒增長超過1000，異常
  (not [ResourceAnomaly (= player-id ?player-id)])
  =>
  (insert! (->ResourceAnomaly ?player-id growth-rate)))
```

### 6.7.3 遊戲平衡性分析

```clojure
;; 規則：檢測某技能過於強勢
(defrule detect-op-skill
  [?skill-usage <- (acc/count) :from [GameEvent (= event-type :use-skill) 
                                       (= skill-id ?skill-id)
                                       (> timestamp (- ?now 300000))]]  ;; 5分鐘內
  [?skill-wins <- (acc/count) :from [GameEvent (= event-type :match-win)
                                      (= winning-skill ?skill-id)
                                      (> timestamp (- ?now 300000))]]
  [CurrentTime (= now ?now)]
  (> (/ ?skill-wins ?skill-usage) 0.7)  ;; 使用後勝率超過70%
  (not [OverpoweredSkill (= skill-id ?skill-id)])
  =>
  (insert! (->OverpoweredSkill ?skill-id 
                                (/ ?skill-wins ?skill-usage)
                                ?skill-usage)))
```

---

## 6.8 常見陷阱與解決方案

### 6.8.1 時間同步問題

```clojure
;; ❌ 問題：使用系統時間，不同節點可能不同步
(defrule problematic-time
  [GameEvent (= timestamp (System/currentTimeMillis))]  ;; 依賴系統時間
  =>
  )

;; ✅ 解決：使用統一的邏輯時間
(defrecord GameTick [tick-number timestamp])

(defrule use-logical-time
  [GameEvent (= tick ?tick)]  ;; 使用遊戲刻數
  [GameTick (= tick-number ?current-tick)]
  (<= (- ?current-tick ?tick) 5)  ;; 5刻內
  =>
  )
```

### 6.8.2 事件順序不確定性

```clojure
;; ❌ 問題：同一時間戳的事件順序不確定
(defrule problematic-order
  [Event (= timestamp ?ts) (= type :event-a)]
  [Event (= timestamp ?ts) (= type :event-b)]  ;; 相同時間戳，順序不定
  =>
  )

;; ✅ 解決：使用序列號或更精細的時間
(defrecord Event [id type timestamp sequence])

(defrule deterministic-order
  [Event (= timestamp ?ts) (= sequence ?seq1) (= type :event-a)]
  [Event (= timestamp ?ts) (= sequence ?seq2) (= type :event-b)
   (> ?seq2 ?seq1)]  ;; 使用序列號保證順序
  =>
  )
```

### 6.8.3 事件爆炸問題

```clojure
;; ❌ 問題：累積過多歷史事件導致效能下降
(defrule memory-blow
  [?all-events <- (acc/all) :from [Event]]  ;; 收集所有事件
  =>
  )

;; ✅ 解決：使用時間窗口限制歷史
(defrule bounded-history
  [?recent-events <- (acc/all) :from [Event (> timestamp (- now 60000))]]  ;; 只保留最近1分鐘
  [CurrentTime (= now ?now)]
  =>
  )
```

---

## 6.9 效能優化

### 6.9.1 事件分組與索引

```clojure
;; 為常用查詢建立輔助事實
(defrule index-events-by-player
  [GameEvent (= player-id ?player-id) (= timestamp ?ts) :as ?event]
  (not [PlayerEventIndex (= player-id ?player-id) (= event-id (:id ?event))])
  =>
  (insert! (->PlayerEventIndex ?player-id (:id ?event) ?ts)))

;; 使用索引加速查詢
(defrule fast-player-query
  [PlayerEventIndex (= player-id ?player-id) (= event-id ?event-id)]
  [GameEvent (= id ?event-id) (= event-type ?type)]
  =>
  ;; 快速查找玩家事件
  )
```

### 6.9.2 時間分桶

```clojure
;; 將事件按時間分桶，減少比對次數
(defrecord TimeBucket [bucket-start events])

(defrule bucket-events
  [GameEvent (= timestamp ?ts) :as ?event]
  (not [TimeBucket (= bucket-start ?bucket-start)])
  =>
  (let [bucket-start (* (int (/ ?ts 1000)) 1000)]  ;; 每秒一個桶
    (insert! (->TimeBucket bucket-start [?event]))))

(defrule add-to-bucket
  [GameEvent (= timestamp ?ts) :as ?event]
  [TimeBucket (= bucket-start ?bucket-start) (= events ?events) :as ?bucket]
  (= ?bucket-start (* (int (/ ?ts 1000)) 1000))
  =>
  (update! ?bucket assoc :events (conj ?events ?event)))
```

---

## 6.10 進階練習

### 練習1：複雜連擊系統

擴展連擊系統，支援：
- 分支連擊（多種可能的後續動作）
- 連擊中斷與懲罰
- 連擊傷害遞增公式
- 視覺化的連擊路徑

### 練習2：即時策略遊戲的開局檢測

檢測即時策略遊戲中的常見開局戰術：
- 快攻（5分鐘內生產戰鬥單位）
- 經濟開局（優先發展經濟）
- 科技開局（快速升級）
- 根據檢測結果給予玩家提示

### 練習3：異常檢測系統

實現一個遊戲中的反作弊系統：
- 檢測異常快的反應時間
- 檢測重複的完美操作模式
- 檢測資源數值的異常波動
- 生成可疑玩家報告

### 練習4：時序預測

實現一個簡單的預測系統：
- 根據歷史行為預測玩家下一步動作
- 動態調整遊戲難度
- 預測命中與閃避機率

---

## 6.11 小結

本章涵蓋了時序事件序列在規則引擎中的完整實作：

| 重點 | 說明 |
|------|------|
| **時間表示** | 使用時間戳或邏輯時間表示事件順序 |
| **順序檢測** | A→B 模式，確保時間遞增 |
| **時間窗口** | 固定窗口、滑動窗口、衰減窗口 |
| **缺失檢測** | 檢測應該發生但未發生的事件 |
| **應用場景** | 連擊系統、行為分析、異常檢測 |
| **效能優化** | 事件分組、時間分桶、限制歷史 |

時序事件序列是規則引擎中最強大的功能之一，它讓靜態的規則能夠理解時間維度上的動態行為。

下一步，我們將在第7章學習**優先權佇列（Priority Queue）**，掌握如何從多個候選中選出最優者。

---

是否需要我繼續撰寫**第7章：優先權佇列**？

# 第7章：優先權佇列（Priority Queue）

## 7.1 學習目標

完成本章後，你將能夠：

- 理解在規則引擎中實現優先權佇列的原理
- 掌握使用累加器選出最高/最低優先級元素
- 實現行動順序系統、目標選擇系統
- 處理動態優先級變化與衝突解決
- 應用優先權佇列於遊戲 AI 與資源分配

---

## 7.2 核心概念

### 7.2.1 什麼是優先權佇列？

優先權佇列（Priority Queue）是一種抽象資料結構，每個元素都有關聯的優先級，規則引擎需要**動態選出當前優先級最高（或最低）的元素**。

```
┌─────────────────────────────────────────────────────────────┐
│                    優先權佇列結構                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   元素列表：                                                │
│   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│   │ 元素A   │  │ 元素B   │  │ 元素C   │  │ 元素D   │     │
│   │ 優先級:5│  │ 優先級:9│  │ 優先級:2│  │ 優先級:7│     │
│   └─────────┘  └─────────┘  └─────────┘  └─────────┘     │
│        │            │            │            │           │
│        └────────────┴────────────┴────────────┘           │
│                        │                                   │
│                        ▼                                   │
│              ┌─────────────────┐                          │
│              │  最高優先級元素  │                          │
│              │  元素B (優先級9) │                          │
│              └─────────────────┘                          │
│                                                             │
│   特性：                                                    │
│   - 動態變化：元素可被添加/移除，優先級可實時更新            │
│   - 即時選取：規則引擎自動維護當前最高優先級元素              │
│   - 反應式：當元素或優先級變化時，結果自動更新               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 7.2.2 優先權佇列的表達方式

```clojure
;; 帶優先級的任務
(defrecord Task [id name priority status])

;; 帶優先級的單位行動
(defrecord ActionRequest [unit-id action-type priority timestamp])

;; 當前最高優先級元素（推論結果）
(defrecord CurrentHighest [item-id priority])

;; 行動隊列（排序後的結果）
(defrecord ActionQueue [queue ordered-items])
```

---

## 7.3 基礎優先權佇列

### 7.3.1 使用 acc/max 找出最高優先級

```clojure
(ns tutorial.ch07
  (:require [clara.rules :refer :all]))

;; 事實定義
(defrecord ActionItem [id name priority executor])

;; 規則：找出當前最高優先級的行動
(defrule find-highest-priority
  [?max-priority <- (acc/max :priority) :from [ActionItem]]
  [?highest-items <- (acc/all) :from [ActionItem (= priority ?max-priority)]]
  (not [CurrentHighest])
  =>
  (let [best-item (first ?highest-items)]
    (insert! (->CurrentHighest (:id best-item) ?max-priority))))

;; 規則：執行最高優先級行動
(defrule execute-highest-priority
  [CurrentHighest (= item-id ?item-id)]
  [ActionItem (= id ?item-id) (= name ?name) (= executor ?executor) :as ?item]
  (not [ActionExecuted (= item-id ?item-id)])
  =>
  (println "執行:" ?name "由" ?executor)
  (insert! (->ActionExecuted ?item-id))
  (retract! ?item))  ;; 執行後移除
```

### 7.3.2 使用 acc/min 找出最低優先級

```clojure
;; 規則：找出當前最低優先級的行動（例如：可延遲的任務）
(defrule find-lowest-priority
  [?min-priority <- (acc/min :priority) :from [ActionItem]]
  [?lowest-items <- (acc/all) :from [ActionItem (= priority ?min-priority)]]
  (not [CurrentLowest])
  =>
  (let [worst-item (first ?lowest-items)]
    (insert! (->CurrentLowest (:id worst-item) ?min-priority))))

;; 規則：延遲低優先級行動
(defrule postpone-low-priority
  [CurrentLowest (= item-id ?item-id) (= priority ?priority)]
  [ActionItem (= id ?item-id) :as ?item]
  (< ?priority 3)  ;; 優先級太低
  (not [ActionPostponed (= item-id ?item-id)])
  =>
  (println "延遲低優先級行動:" (:name ?item))
  (insert! (->ActionPostponed ?item-id))
  (retract! ?item))
```

### 7.3.3 多維度優先級

```clojure
;; 帶多個優先級維度的任務
(defrecord ComplexTask [id name urgency importance deadline])

;; 規則：計算綜合優先級
(defrule calculate-composite-priority
  [ComplexTask (= id ?id) (= urgency ?u) (= importance ?i) (= deadline ?d) :as ?task]
  (not [TaskPriority (= id ?id)])
  =>
  (let [composite-priority (+ (* ?u 0.5) (* ?i 0.3) (* (calculate-deadline-urgency ?d) 0.2))]
    (insert! (->TaskPriority ?id composite-priority))))

;; 規則：找出綜合優先級最高的任務
(defrule find-highest-composite-priority
  [?max-priority <- (acc/max :priority) :from [TaskPriority]]
  [?highest-tasks <- (acc/all) :from [TaskPriority (= priority ?max-priority)]]
  (not [HighestPriorityTask])
  =>
  (let [best-task (first ?highest-tasks)]
    (insert! (->HighestPriorityTask (:id best-task) ?max-priority))))
```

---

## 7.4 動態優先級

### 7.4.1 基於狀態的優先級變化

```clojure
(defrecord Unit [id hp max-hp attack mp status])

(defrecord UnitAction [unit-id action-type base-priority])

;; 規則：根據單位狀態動態調整優先級
(defrule adjust-priority-by-health
  [Unit (= id ?id) (= hp ?hp) (= max-hp ?max-hp)]
  [UnitAction (= unit-id ?id) (= base-priority ?base) :as ?action]
  (not [AdjustedPriority (= unit-id ?id)])
  =>
  (let [health-ratio (/ ?hp ?max-hp)
        priority-modifier (cond
                            (< health-ratio 0.2) 100  ;; 瀕死，緊急治療
                            (< health-ratio 0.5) 50   ;; 重傷
                            (< health-ratio 0.8) 10   ;; 輕傷
                            :else 0)]
    (insert! (->AdjustedPriority ?id (+ ?base priority-modifier)))))

;; 規則：根據是否有增益效果調整優先級
(defrule adjust-priority-by-buff
  [Unit (= id ?id)]
  [Buff (= unit-id ?id) (= type :enrage) (= value ?value)]
  [UnitAction (= unit-id ?id) (= base-priority ?base) :as ?action]
  (not [AdjustedPriority (= unit-id ?id)])
  =>
  (insert! (->AdjustedPriority ?id (+ ?base (* ?value 2)))))
```

### 7.4.2 冷卻時間與優先級

```clojure
(defrecord Ability [unit-id ability-id cooldown-remaining base-priority])

;; 規則：根據冷卻時間調整優先級（冷卻越久，優先級越高）
(defrule adjust-priority-by-cooldown
  [Ability (= unit-id ?id) (= ability-id ?aid) (= cooldown-remaining ?cd) 
           (= base-priority ?base) :as ?ability]
  (not [AbilityPriority (= unit-id ?id) (= ability-id ?aid)])
  =>
  (let [priority-modifier (* ?cd 0.1)]  ;; 每1秒冷卻增加0.1優先級
    (insert! (->AbilityPriority ?id ?aid (+ ?base priority-modifier)))))

;; 規則：冷卻完成時立即提升優先級
(defrule cooldown-complete-boost
  [Ability (= unit-id ?id) (= ability-id ?aid) (= cooldown-remaining 0)]
  [AbilityPriority (= unit-id ?id) (= ability-id ?aid) (= priority ?old-prio) :as ?ap]
  (not [CooldownBoostApplied (= unit-id ?id) (= ability-id ?aid)])
  =>
  (update! ?ap assoc :priority (+ ?old-prio 1000))  ;; 冷卻完成，大幅提升優先級
  (insert! (->CooldownBoostApplied ?id ?aid)))
```

### 7.4.3 威脅值動態優先級

```clojure
(defrecord Threat [target-id source-id value])

(defrecord AttackTarget [target-id priority])

;; 規則：根據累積威脅值計算攻擊優先級
(defrule calculate-threat-priority
  [?threats <- (acc/all) :from [Threat (= source-id ?source-id)]]
  (not [AttackPriority (= source-id ?source-id)])
  =>
  (let [total-threat-by-target (group-by :target-id ?threats)
        highest-threat (->> total-threat-by-target
                            (map (fn [[target threats]] 
                                   [target (reduce + (map :value threats))]))
                            (sort-by second >)
                            first)]
    (when highest-threat
      (insert! (->AttackPriority (first highest-threat) (second highest-threat))))))
```

---

## 7.5 行動順序系統

### 7.5.1 回合制行動順序

```clojure
(ns tutorial.ch07.turn-order
  (:require [clara.rules :refer :all]))

(defrecord Character [id name speed action-points])

(defrecord TurnOrder [character-id initiative])

(defrecord CurrentTurn [character-id])

(defrecord TurnQueue [ordered-characters])

;; 規則：計算先攻值（速度 + 隨機值）
(defrule calculate-initiative
  [Character (= id ?id) (= speed ?speed)]
  (not [TurnOrder (= character-id ?id)])
  =>
  (let [initiative (+ ?speed (rand-int 20))]  ;; 速度 + 隨機 0-19
    (insert! (->TurnOrder ?id initiative))))

;; 規則：建立行動順序隊列（按先攻值排序）
(defrule build-turn-queue
  [?orders <- (acc/all) :from [TurnOrder]]
  (not [TurnQueue])
  =>
  (let [sorted-orders (->> ?orders
                           (sort-by :initiative >)  ;; 降序
                           (map :character-id))]
    (insert! (->TurnQueue sorted-orders))))

;; 規則：開始當前回合
(defrule start-turn
  [TurnQueue (= ordered-characters [?first & _]) :as ?queue]
  (not [CurrentTurn])
  =>
  (insert! (->CurrentTurn ?first)))

;; 規則：結束當前回合，移動到下一個
(defrule end-turn
  [CurrentTurn (= character-id ?current-id)]
  [TurnQueue (= ordered-characters [?current-id & ?rest]) :as ?queue]
  (not [TurnEnded (= character-id ?current-id)])
  =>
  (if (empty? ?rest)
    ;; 回合結束，重新計算先攻值
    (do (retract! ?queue)
        (doseq [order (query session TurnOrder)]
          (retract! order))
        (insert! (->TurnEndMarker)))
    ;; 繼續下一個角色
    (do (update! ?queue assoc :ordered-characters ?rest)
        (retract! (first (query session CurrentTurn)))
        (insert! (->CurrentTurn (first ?rest))))))
```

### 7.5.2 即時行動優先級

```clojure
(defrecord ActionRequest [character-id action-type priority timestamp])

(defrecord ActionExecution [character-id action-type timestamp])

;; 規則：從多個行動請求中選出最高優先級
(defrule select-next-action
  [?max-priority <- (acc/max :priority) :from [ActionRequest]]
  [?best-actions <- (acc/all) :from [ActionRequest (= priority ?max-priority)]]
  (not [ActionSelected])
  =>
  (let [selected (->> ?best-actions
                      (sort-by :timestamp)  ;; 同優先級時選最早的
                      first)]
    (insert! (->ActionSelected (:character-id selected) 
                               (:action-type selected)
                               (:priority selected)))))

;; 規則：執行選中的行動
(defrule execute-selected-action
  [ActionSelected (= character-id ?id) (= action-type ?action)]
  [ActionRequest (= character-id ?id) (= action-type ?action) :as ?request]
  (not [ActionExecution (= character-id ?id)])
  =>
  (insert! (->ActionExecution ?id ?action (System/currentTimeMillis)))
  (retract! ?request)
  (retract! (first (query session ActionSelected))))
```

### 7.5.3 搶先行動系統

```clojure
(defrecord Interrupt [character-id interrupt-type priority])

(defrecord NormalAction [character-id action-type priority])

;; 規則：中斷優先級高於普通行動
(defrule interrupt-override
  [?max-interrupt <- (acc/max :priority) :from [Interrupt]]
  [?max-normal <- (acc/max :priority) :from [NormalAction]]
  (or (nil? ?max-normal) (> ?max-interrupt ?max-normal))
  (not [ActionSelected])
  =>
  (insert! (->ActionSelected :interrupt ?max-interrupt)))

;; 規則：執行中斷
(defrule execute-interrupt
  [ActionSelected (= action-type :interrupt) (= priority ?priority)]
  [?interrupt <- (acc/all) :from [Interrupt (= priority ?priority)]]
  =>
  (let [best-interrupt (first ?interrupt)]
    (println "中斷執行!" (:character-id best-interrupt) (:interrupt-type best-interrupt))
    (retract! best-interrupt)
    (retract! (first (query session ActionSelected)))))
```

---

## 7.6 完整範例：AI 目標選擇系統

### 7.6.1 場景說明

實現一個 RPG 戰鬥的 AI 目標選擇系統：
- 每個敵人有威脅值計算
- 考慮距離、生命值、仇恨值等多個因素
- 動態調整攻擊目標
- 支持群體控制和優先擊殺邏輯

### 7.6.2 事實定義

```clojure
(ns tutorial.ch07.target-selection
  (:require [clara.rules :refer :all]))

;; 單位
(defrecord Unit [id name team hp max-hp attack distance threat-value])

;; 仇恨值
(defrecord Hate [source-id target-id value])

;; 增益效果
(defrecord Buff [unit-id type value duration])

;; 目標選擇請求
(defrecord TargetSelection [ai-unit-id priority-criteria])

;; 候選目標
(defrecord CandidateTarget [target-id score factors])

;; 最終選定的目標
(defrecord SelectedTarget [ai-unit-id target-id reason])
```

### 7.6.3 規則定義

```clojure
;; 規則1：計算基礎威脅分數
(defrule calculate-base-threat
  [Unit (= id ?ai-id) (= team :enemy)]
  [Unit (= id ?target-id) (= team :friendly) (= hp ?hp) (= max-hp ?max-hp) 
   (= distance ?dist) (= threat-value ?base-threat)]
  (not [CandidateTarget (= target-id ?target-id)])
  =>
  (let [health-factor (/ (- ?max-hp ?hp) ?max-hp)  ;; 血量越低分數越高
        distance-factor (/ 1 (max 1 ?dist))         ;; 距離越近分數越高
        threat-score (* ?base-threat 
                        (+ 0.5 (* 2 health-factor) (* 0.3 distance-factor)))]
    (insert! (->CandidateTarget ?target-id threat-score 
                                 {:health health-factor 
                                  :distance distance-factor
                                  :base ?base-threat}))))

;; 規則2：考慮仇恨值調整分數
(defrule adjust-by-hate
  [CandidateTarget (= target-id ?target-id) (= score ?score) :as ?candidate]
  [?total-hate <- (acc/sum :value) :from [Hate (= source-id ?ai-id) (= target-id ?target-id)]]
  (not [HateAdjusted (= target-id ?target-id)])
  =>
  (let [hate-factor (min 2.0 (/ ?total-hate 100))  ;; 仇恨值最高提升2倍
        new-score (* ?score (+ 1 hate-factor))]
    (update! ?candidate assoc :score new-score)
    (insert! (->HateAdjusted ?target-id))))

;; 規則3：考慮增益效果調整分數
(defrule adjust-by-buff
  [CandidateTarget (= target-id ?target-id) (= score ?score) :as ?candidate]
  [Buff (= unit-id ?target-id) (= type :defense-buff) (= value ?value)]
  (not [BuffAdjusted (= target-id ?target-id)])
  =>
  (let [defense-penalty (/ 1 (+ 1 (* ?value 0.1)))  ;; 防禦增益降低優先級
        new-score (* ?score defense-penalty)]
    (update! ?candidate assoc :score new-score)
    (insert! (->BuffAdjusted ?target-id))))

;; 規則4：特殊目標優先級（例如：治療者優先擊殺）
(defrule prioritize-healers
  [CandidateTarget (= target-id ?target-id) (= score ?score) :as ?candidate]
  [Unit (= id ?target-id) (= name ?name) (re-find #"Priest|Cleric|Healer" ?name)]
  (not [HealerPriority (= target-id ?target-id)])
  =>
  (update! ?candidate assoc :score (* ?score 1.5))  ;; 治療者優先級提升50%
  (insert! (->HealerPriority ?target-id)))

;; 規則5：瀕死目標優先擊殺
(defrule prioritize-low-health
  [CandidateTarget (= target-id ?target-id) (= score ?score) :as ?candidate]
  [Unit (= id ?target-id) (= hp ?hp) (= max-hp ?max-hp)]
  (< ?hp (* ?max-hp 0.15))  ;; 生命低於15%
  (not [LowHealthPriority (= target-id ?target-id)])
  =>
  (update! ?candidate assoc :score (* ?score 2.0))  ;; 瀕死目標優先級提升100%
  (insert! (->LowHealthPriority ?target-id)))

;; 規則6：選出最終目標（最高分數）
(defrule select-best-target
  [?max-score <- (acc/max :score) :from [CandidateTarget]]
  [?best-targets <- (acc/all) :from [CandidateTarget (= score ?max-score)]]
  [TargetSelection (= ai-unit-id ?ai-id)]
  (not [SelectedTarget (= ai-unit-id ?ai-id)])
  =>
  (let [target (first ?best-targets)
        reason (get-reason (:factors target))]
    (insert! (->SelectedTarget ?ai-id (:target-id target) reason))))

;; 規則7：沒有候選目標時的行為
(defrule no-target-found
  [TargetSelection (= ai-unit-id ?ai-id)]
  (not [CandidateTarget])
  (not [SelectedTarget (= ai-unit-id ?ai-id)])
  =>
  (insert! (->SelectedTarget ?ai-id nil "無可用目標")))
```

### 7.6.4 執行範例

```clojure
(defn simulate-target-selection []
  (let [session (-> (mk-session 'tutorial.ch07.target-selection)
                    (insert (->Unit "ai-1" "哥布林領袖" :enemy 150 150 30 0 50))
                    (insert (->Unit "player-1" "戰士" :friendly 80 100 20 5 30))
                    (insert (->Unit "player-2" "牧師" :friendly 60 80 15 8 40))
                    (insert (->Unit "player-3" "法師" :friendly 45 60 35 10 35))
                    (insert (->Hate "ai-1" "player-1" 45))
                    (insert (->Hate "ai-1" "player-2" 30))
                    (insert (->Hate "ai-1" "player-3" 60))
                    (insert (->Buff "player-2" :defense-buff 5 10))
                    (insert (->TargetSelection "ai-1" [:threat :health :distance]))
                    (fire-rules))]
    
    (println "=== AI 目標選擇結果 ===")
    (println "候選目標:" (query session CandidateTarget))
    (println "最終選定:" (query session SelectedTarget))))
```

---

## 7.7 應用場景

### 7.7.1 資源分配系統

```clojure
(defrecord ResourceRequest [request-id unit-id resource-type amount priority])

(defrecord ResourcePool [resource-type total-available allocated])

;; 規則：按優先級分配資源
(defrule allocate-resources-by-priority
  [?max-priority <- (acc/max :priority) :from [ResourceRequest]]
  [?highest-requests <- (acc/all) :from [ResourceRequest (= priority ?max-priority)]]
  [ResourcePool (= resource-type ?type) (= total-available ?total) (= allocated ?alloc) :as ?pool]
  (not [AllocationComplete])
  =>
  (let [remaining (- ?total ?alloc)
        request (first ?highest-requests)
        amount-to-allocate (min (:amount request) remaining)]
    (when (> amount-to-allocate 0)
      (insert! (->ResourceAllocation (:request-id request) amount-to-allocate))
      (update! ?pool assoc :alloc (+ ?alloc amount-to-allocate)))))

;; 規則：資源不足時按比例分配
(defrule proportional-allocation
  [ResourcePool (= resource-type ?type) (= total-available ?total) (= allocated ?alloc)]
  [?requests <- (acc/all) :from [ResourceRequest]]
  (>= (+ ?alloc (reduce + (map :amount ?requests))) ?total)  ;; 總需求超過供給
  (not [ProportionalAllocation])
  =>
  (let [remaining (- ?total ?alloc)
        total-demand (reduce + (map :amount ?requests))
        ratio (/ remaining total-demand)]
    (doseq [req ?requests]
      (insert! (->ResourceAllocation (:request-id req) (* (:amount req) ratio))))))
```

### 7.7.2 技能施放優先級

```clojure
(defrecord Skill [id name mana-cost cooldown base-priority])

(defrecord Caster [unit-id mana hp status])

;; 規則：動態計算技能優先級
(defrule calculate-skill-priority
  [Skill (= id ?sid) (= mana-cost ?cost) (= cooldown ?cd) (= base-priority ?base)]
  [Caster (= unit-id ?uid) (= mana ?mana) (= hp ?hp) (= status ?status)]
  (not [SkillPriority (= unit-id ?uid) (= skill-id ?sid)])
  =>
  (let [priority-modifier (cond
                            (<= ?mana ?cost) -1000  ;; 魔力不足
                            (= ?status :enraged) 50   ;; 狂暴狀態加成
                            (= ?status :poisoned) -20 ;; 中毒狀態減益
                            :else 0)
        cooldown-factor (* ?cd 0.1)
        final-priority (+ ?base priority-modifier cooldown-factor)]
    (insert! (->SkillPriority ?uid ?sid final-priority))))

;; 規則：選擇最高優先級技能
(defrule select-best-skill
  [?max-priority <- (acc/max :priority) :from [SkillPriority (= unit-id ?uid)]]
  [?best-skills <- (acc/all) :from [SkillPriority (= unit-id ?uid) (= priority ?max-priority)]]
  [Caster (= unit-id ?uid)]
  (not [SkillSelected (= unit-id ?uid)])
  =>
  (let [best-skill (first ?best-skills)]
    (insert! (->SkillSelected ?uid (:skill-id best-skill) ?max-priority))))
```

### 7.7.3 事件處理優先級

```clojure
(defrecord GameEvent [id type priority timestamp handler])

;; 規則：按優先級處理事件隊列
(defrule process-events-by-priority
  [?max-priority <- (acc/max :priority) :from [GameEvent]]
  [?highest-events <- (acc/all) :from [GameEvent (= priority ?max-priority)]]
  (not [EventProcessing])
  =>
  (let [next-event (->> ?highest-events
                        (sort-by :timestamp)  ;; 同優先級先到先處理
                        first)]
    (insert! (->EventProcessing (:id next-event)))
    (insert! (->EventToProcess (:handler next-event) (:data next-event)))))

;; 規則：事件處理完成後移除
(defrule event-processed
  [EventProcessing (= event-id ?eid)]
  [GameEvent (= id ?eid) :as ?event]
  (not [EventProcessingComplete])
  =>
  (retract! ?event)
  (retract! (first (query session EventProcessing)))
  (insert! (->EventProcessingComplete)))
```

---

## 7.8 效能考量與最佳實踐

### 7.8.1 避免重複計算優先級

```clojure
;; ❌ 避免：每次查詢都重新計算
(defrule inefficient-priority
  [?max-priority <- (acc/max :priority) :from [Item]]  ;; 每次都遍歷所有 Item
  =>
  )

;; ✅ 推薦：緩存優先級結果
(defrule cache-priority
  [?max-priority <- (acc/max :priority) :from [Item]]
  (not [CachedMaxPriority])
  =>
  (insert! (->CachedMaxPriority ?max-priority)))  ;; 緩存結果

(defrule use-cached-priority
  [CachedMaxPriority (= priority ?max)]
  [Item (= priority ?max) :as ?best-item]
  =>
  (process-best-item ?best-item))
```

### 7.8.2 優先級分組

```clojure
;; 按優先級級別分組，減少比較範圍
(defrecord PriorityGroup [level items])

(defrule group-by-priority
  [Item (= priority ?priority) :as ?item]
  (not [PriorityGroup (= level ?priority)])
  =>
  (insert! (->PriorityGroup ?priority [?item])))

(defrule add-to-group
  [Item (= priority ?priority) :as ?item]
  [PriorityGroup (= level ?priority) (= items ?items) :as ?group]
  (not (contains? (set ?items) ?item))
  =>
  (update! ?group assoc :items (conj ?items ?item)))

;; 快速獲取最高優先級組
(defrule get-highest-priority-group
  [?max-level <- (acc/max :level) :from [PriorityGroup]]
  [?highest-group <- (acc/all) :from [PriorityGroup (= level ?max-level)]]
  =>
  (let [best-group (first ?highest-group)]
    (insert! (->CurrentHighestGroup (:level best-group) (:items best-group)))))
```

### 7.8.3 優先級閾值過濾

```clojure
;; 只考慮高於閾值的項目
(defrule filter-by-threshold
  [Item (= priority ?priority) (> ?priority 10)]  ;; 只考慮優先級 > 10 的項目
  [?high-priority-items <- (acc/all) :from [Item (> priority 10)]]
  =>
  (process-high-priority-items ?high-priority-items))

;; 忽略低優先級項目，避免干擾
(defrule ignore-low-priority
  [Item (= priority ?priority) (<= ?priority 5)]
  =>
  (retract! ?item))  ;; 直接移除低優先級項目
```

---

## 7.9 進階練習

### 練習1：動態優先級隊列

實現一個支援優先級動態變化的隊列：
- 元素的優先級可以實時更新
- 更新後自動重新排序
- 支援優先級提升與降低
- 實現優先級衰減（隨著時間降低）

### 練習2：多隊列優先級系統

實現一個多層次的優先級系統：
- 全局優先級（影響所有隊列）
- 隊列內優先級
- 跨隊列調度（從多個隊列中選擇最高優先級元素）
- 優先級繼承與覆蓋

### 練習3：優先級與資源限制

結合資源管理：
- 每個任務需要不同數量的資源
- 優先級高的任務優先分配資源
- 資源不足時，高優先級任務可以搶佔低優先級任務的資源
- 實現資源鎖定與釋放

### 練習4：實時策略遊戲的生產隊列

實現 RTS 遊戲的單位生產隊列：
- 玩家可以排隊生產多個單位
- 每個單位有不同的生產時間和資源成本
- 支援取消、優先級調整
- 根據戰況自動調整生產優先級

---

## 7.10 小結

本章涵蓋了優先權佇列在規則引擎中的完整實作：

| 重點 | 說明 |
|------|------|
| **基礎選取** | 使用 `acc/max` 和 `acc/min` 找出極值 |
| **動態優先級** | 根據狀態、冷卻、威脅值實時調整 |
| **行動順序** | 回合制和即時制的行動優先級系統 |
| **目標選擇** | 多因素綜合評估的 AI 目標選擇 |
| **資源分配** | 按優先級分配有限資源 |
| **效能優化** | 緩存結果、優先級分組、閾值過濾 |

優先權佇列是規則引擎中實現智能決策的核心模式。掌握後，你將能夠構建複雜的 AI 行為、資源管理和調度系統。

下一步，我們將在第8章學習**樹狀結構（Tree）**，處理層次化的資料組織與繼承關係。

---

是否需要我繼續撰寫**第8章：樹狀結構**？