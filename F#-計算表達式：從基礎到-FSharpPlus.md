很好的想法！基於我們前面的討論，我建議分成 **8 課**，形成一個從基礎到進階、從實用到抽象的完整學習路徑。

---

## 教科書大綱：《F# 計算表達式：從基礎到 FSharpPlus》

### 第一部份：基礎篇（第 1-3 課）

#### 第 1 課：理解計算表達式是什麼
**目標**：建立對計算表達式的直觀理解

- 1.1 為什麼需要計算表達式？（重複的 boilerplate 程式碼問題）
- 1.2 第一個例子：`async { }` 的直覺理解
- 1.3 `let!` 和 `return` 的語義：解開包裝 vs 包裝回去
- 1.4 內建計算表達式巡禮：
  - `async`：非同步程式設計
  - `seq`：惰性序列產生器
  - `query`：LINQ 風格的查詢
- 1.5 實作練習：改寫一個充滿 callback 的非同步程式為 `async`

**專案練習**：用 `async` 重構一個簡單的 Web API 呼叫程式

---

#### 第 2 課：自定義第一個計算表達式
**目標**：理解計算表達式的建構機制

- 2.1 `Option` 的痛點：巢狀 match 地獄
- 2.2 實作一個簡單的 `option` builder
  - `Bind` 方法：如何串接操作
  - `Return` 方法：如何包裝值
  - `Zero` 方法：空值處理
- 2.3 程式碼解剖：`option { }` 編譯成什麼？
- 2.4 其他常用方法：
  - `ReturnFrom`：直接回傳已有的 option
  - `Delay` 與 `Run`：控制求值時機
  - `Combine` 與 `While`：實現迴圈
- 2.5 實作練習：為 `Result<'T, 'E>` 實作 `result` builder

**專案練習**：用自定義的 `result` builder 重構一個含有多次驗證的業務邏輯

---

#### 第 3 課：計算表達式進階模式
**目標**：掌握常見的計算表達式設計模式

- 3.1 `maybe` vs `result`：不同錯誤處理策略的比較
- 3.2 實作 `validation` builder：錯誤累積而非短路
  - 使用 `Applicative` 風格
  - `map2`、`map3` 等多參數組合
- 3.3 實作 `reader` builder：依賴注入的函數式實現
- 3.4 實作 `state` builder：純函數式的狀態傳遞
- 3.5 計算表達式的組合：如何在一個表達式中使用多個 builder
- 3.6 實作練習：為購物車邏輯實作一個組合驗證和依賴的計算表達式

**專案練習**：實作一個簡單的 DSL 用於訂單處理流程（驗證、計算價格、套用折扣）

---

### 第二部份：應用篇（第 4-5 課）

#### 第 4 課：處理多種效果的疊加
**目標**：解決真實世界中多種效果並存的問題

- 4.1 問題場景：`Async<Result<'T, 'E>>` 的巢狀地獄
- 4.2 手動 unwrap 的痛苦：`match` + `async` 的嵌套
- 4.3 實作 `asyncResult` builder
  - 理解 Transformer 模式的本質
  - 組合兩個計算表達式的策略
  - `let!` 如何同時解開 Async 和 Result
- 4.4 通用化：`asyncOption`、`asyncValidation` 等變體
- 4.5 實作練習：為一個資料存取層實作 `asyncResult` builder

**專案練習**：重構一個含有資料庫查詢、API 呼叫、錯誤處理的完整業務流程

---

#### 第 5 課：計算表達式的設計模式與最佳實踐
**目標**：學會何時、如何設計自己的計算表達式

- 5.1 常見模式重構：從命令式到計算表達式
- 5.2 效能考量：`Delay` 和 `Run` 的正確使用
- 5.3 資源管理：`Use` 方法與 `IDisposable`
- 5.4 客製化語法：自定義關鍵字（`let!` 和 `do!` 以外）
- 5.5 可讀性 vs 抽象程度：避免過度設計
- 5.6 單元測試計算表達式
- 5.7 實作練習：設計一個 Resource 管理計算表達式

**專案練習**：為一個檔案處理系統設計計算表達式，自動管理檔案開啟/關閉

---

### 第三部份：進階篇（第 6-8 課）

#### 第 6 課：FSharpPlus 入門
**目標**：理解 FSharpPlus 解決的問題和基本用法

- 6.1 我們為什麼需要 FSharpPlus？
  - 重複造輪子的問題
  - 通用抽象的價值
- 6.2 FSharpPlus 的核心概念
  - 類型類（Typeclass）介紹
  - 函子（Functor）與 `map`
  - 應用函子（Applicative）與 `apply`
  - 么半群（Monoid）與組合
- 6.3 從 `option` builder 到 `monad { }`
  - 泛化的 `Bind` 和 `Return`
  - `monad { }` 如何適用於任何 Monad
- 6.4 實作練習：用 FSharpPlus 重寫第 2 課的 `option` 範例

**專案練習**：將之前手寫的各種 builder 改為使用 FSharpPlus 的 `monad { }`

---

#### 第 7 課：Monad Transformer 與效果堆疊
**目標**：掌握 FSharpPlus 最強大的功能

- 7.1 回顧第 4 課的痛點：手寫組合效果的局限性
- 7.2 Monad Transformer 的概念
  - `OptionT`：在任意 Monad 中加入 Option 效果
  - `EitherT`：在任意 Monad 中加入 Either 效果
  - `ReaderT`、`StateT`、`WriterT`
- 7.3 Transformer 堆疊：組合多種效果
  - 順序的意義：`OptionT<Async, 'T>` vs `Async<Option<'T>>`
  - `lift` 操作：在不同層級間切換
- 7.4 FSharpPlus.Data 命名空間導覽
- 7.5 實作練習：用 `AsyncResultT` 重構第 4 課的範例

**專案練習**：為一個需要 Async、Result、Reader 的完整應用程式建立 Transformer 堆疊

---

#### 第 8 課：實戰專案與進階主題
**目標**：綜合應用所學，並探索進階領域

- 8.1 實戰案例研究：真實世界的 F# 專案架構
  - 如何組織使用 FSharpPlus 的程式碼
  - 領域驅動設計（DDD）與計算表達式的結合
- 8.2 進階主題選講：
  - 自由么半群（Free Monad）：實現自己的 DSL
  - 可伸縮效應（Eff / Freer Monad）
  - 與 C# 互操作的邊界處理
- 8.3 效能調校與診斷
  - FSharpPlus 的效能開銷分析
  - 何時該避免抽象
- 8.4 總結：計算表達式與 FSharpPlus 的定位
  - 何時用內建計算表達式
  - 何時引入 FSharpPlus
  - 何時需要更高階的抽象

**最終專案**：建立一個完整的 Web API 後端，使用 FSharpPlus 統一處理非同步、錯誤、依賴注入等效果

---

## 附錄

- A. 計算表達式方法參考表（Bind, Return, Zero, Combine, ...）
- B. FSharpPlus 常用類型類速查
- C. Monad Transformer 堆疊常見組合模式
- D. 各課實作練習解答
- E. 進一步學習資源

---

## 教學特色設計

1. **每課一個核心主題**：避免資訊過載，確保循序漸進
2. **真實專案練習**：每個主題都有實用性的練習，而非純理論
3. **前後對照**：每教一個新抽象，都對比之前手動實作的方式
4. **漸進複雜度**：從單一效果到多效果疊加，自然引入 Transformer
5. **實用主義提醒**：每課都有「何時該用，何時不該用」的實務建議

這樣的結構確保學習者能夠：
- **第 1-3 課後**：能自信地自定義計算表達式解決日常問題
- **第 4-5 課後**：能處理真實世界中的多效果疊加場景
- **第 6-8 課後**：能駕馭 FSharpPlus 的高階抽象，設計優雅的可組合程式

你覺得這樣的結構如何？需要我針對某一課展開詳細內容嗎？

# 第 1 課：理解計算表達式是什麼

## 1.1 為什麼需要計算表達式？

讓我們從一個真實的程式設計問題開始。

### 問題：巢狀的 Boilerplate 程式碼

想像你正在寫一個非同步程式，需要：
1. 從資料庫讀取使用者資料
2. 根據使用者資料呼叫 API
3. 處理 API 回傳的結果

在不使用計算表達式的情況下，你可能會寫出這樣的程式碼：

```fsharp
// 沒有計算表達式的版本
let fetchUserData userId =
    async {
        return! fetchUserFromDb userId
    }
    |> Async.RunSynchronously  // 糟糕，已經開始混亂了
```

等等，這其實已經用了 `async`！讓我們看看真正沒有計算表達式的情況：

```fsharp
// 假設這些函數已經存在
// fetchUserFromDb : int -> Async<User>
// fetchPermissions : User -> Async<Permission list>
// fetchAvatar : User -> Async<Avatar option>

let getUserProfile userId =
    // 步驟 1: 取得使用者
    let userAsync = fetchUserFromDb userId
    
    // 步驟 2: 想要取得使用者權限，但需要先解開 Async
    // 必須用 Async.Bind
    Async.Bind(userAsync, fun user ->
        // 步驟 3: 取得權限
        let permissionsAsync = fetchPermissions user
        
        Async.Bind(permissionsAsync, fun permissions ->
            // 步驟 4: 取得頭像
            let avatarAsync = fetchAvatar user
            
            Async.Map(fun avatar ->
                // 步驟 5: 組合結果
                { User = user; Permissions = permissions; Avatar = avatar }
            , avatarAsync)
        )
    )
```

這段程式碼的問題：
- **巢狀越來越深**：每一步都需要一個 lambda 函數
- **樣板程式碼氾濫**：`Async.Bind`、`Async.Map` 隨處可見
- **難以閱讀**：真正的業務邏輯淹沒在樣板程式碼中
- **難以修改**：要加入一個新的非同步步驟，就要再嵌套一層

這就是計算表達式要解決的核心問題。

---

## 1.2 第一個例子：`async { }` 的直覺理解

現在看看用計算表達式改寫後的版本：

```fsharp
let getUserProfile userId = async {
    let! user = fetchUserFromDb userId
    let! permissions = fetchPermissions user
    let! avatar = fetchAvatar user
    return { User = user; Permissions = permissions; Avatar = avatar }
}
```

**這就是魔法的力量**！但這不是魔法，而是語法糖（syntactic sugar）。

### 關鍵直覺

把計算表達式想像成一個**特殊的程式碼區塊**，它改變了 `let!` 和 `return` 的行為：

- **`let!`**：從非同步操作中"解開"（unwrap）值
  - `let! user = fetchUserFromDb userId` 的意思是：
    "執行這個非同步操作，等待它完成，然後把結果綁定到 `user`"

- **`return`**：把普通值"包裝"（wrap）回去
  - `return result` 的意思是：
    "把這個值包裝成一個非同步操作（Async）"

### 視覺化對比

```fsharp
// 沒有計算表達式
Async.Bind(async1, fun x ->
    Async.Bind(async2, fun y ->
        Async.Map(fun z -> (x, y, z), async3)
    )
)

// 有計算表達式
async {
    let! x = async1
    let! y = async2
    let! z = async3
    return (x, y, z)
}
```

**口訣**：`let!` 解開，`return` 包回。

---

## 1.3 `let!` 和 `return` 的語義

### `let!`：解開包裝

```fsharp
async {
    // fetchUserFromDb 回傳 Async<User>
    let! user = fetchUserFromDb userId
    
    // 此時 user 的型別是 User，不是 Async<User>
    printfn "User name: %s" user.Name
    
    // 可以在後續操作中直接使用 user
    let! permissions = fetchPermissions user  // user 是 User 型別
    return permissions
}
```

### `return`：包裝回去

```fsharp
async {
    let calculation = 1 + 2 + 3
    
    // return 把 Int 包裝成 Async<Int>
    return calculation  // 回傳型別是 Async<int>
}
```

### `return!`：直接回傳一個已經包裝好的值

```fsharp
let simpleAsync = async { return 42 }

let complexAsync = async {
    let! value = simpleAsync
    if value > 0 then
        // 直接回傳一個 Async，不需要再包裝
        return! anotherAsync value
    else
        return 0
}
```

**區別**：
- `return x`：把 `x` 包裝起來
- `return! asyncX`：直接使用已經包裝好的 `asyncX`

---

## 1.4 內建計算表達式巡禮

F# 提供了幾個內建的計算表達式，每個都針對不同的情境設計。

### `async`：非同步程式設計

```fsharp
open System.Net
open System.IO

let downloadHtml url = async {
    use client = new WebClient()
    let! html = client.AsyncDownloadString(Uri(url))
    return html.Length
}

// 使用方式
let length = downloadHtml "https://fsharp.org" |> Async.RunSynchronously
printfn "HTML length: %d" length
```

**適用場景**：I/O 操作、網路請求、資料庫查詢、任何需要非同步處理的地方。

### `seq`：惰性序列產生器

```fsharp
let fibonacci = seq {
    let mutable a = 0
    let mutable b = 1
    
    while true do
        yield a
        let temp = a
        a <- b
        b <- temp + b
}

// 取前 10 個費波那契數
fibonacci |> Seq.take 10 |> Seq.toList
// 結果：[0; 1; 1; 2; 3; 5; 8; 13; 21; 34]
```

**關鍵字**：
- `yield`：產生一個值
- `yield!`：產生另一個序列的所有值
- `for`、`while`：控制流程

```fsharp
let flatten nested = seq {
    for list in nested do
        yield! list  // 把子列表的元素一個一個 yield 出來
}

flatten [[1;2]; [3;4]] |> Seq.toList  // [1;2;3;4]
```

**適用場景**：產生資料流、惰性計算、處理大量資料時節省記憶體。

### `query`：LINQ 風格的查詢

```fsharp
open System.Linq

let data = [
    {| Name = "Alice"; Age = 30; City = "Taipei" |}
    {| Name = "Bob"; Age = 25; City = "Taichung" |}
    {| Name = "Charlie"; Age = 35; City = "Taipei" |}
]

let taipeiOver30 = query {
    for person in data do
    where (person.City = "Taipei" && person.Age > 30)
    select person.Name
    sortBy person.Age
}

// 結果：["Charlie"]
```

**適用場景**：資料查詢，特別是對資料庫、集合的複雜查詢。

### 對比這三種計算表達式

| 表達式 | 包裝的型別 | `let!` 的語義 | 使用情境 |
|--------|-----------|--------------|----------|
| `async` | `Async<'T>` | 等待非同步操作完成 | I/O、網路、平行運算 |
| `seq` | `seq<'T>` | 從序列中取得下一個元素 | 惰性資料流、產生器 |
| `query` | `IQueryable<'T>` | 執行查詢取得結果 | 資料庫查詢、集合操作 |

---

## 1.5 實作練習：改寫 Callback 地獄

### 練習目標

假設我們有三個需要依序執行的非同步操作，每個操作完成後會呼叫 callback。請用 `async` 計算表達式改寫。

### 原始程式碼（Callback 風格）

```fsharp
open System

// 模擬非同步 API
let fetchUserId (username: string, callback: int -> unit) =
    printfn "Fetching user id for %s..." username
    // 模擬非同步操作
    callback 123

let fetchUserData (userId: int, callback: string -> unit) =
    printfn "Fetching user data for user %d..." userId
    callback $"User_{userId}_Data"

let processUserData (data: string, callback: string -> unit) =
    printfn "Processing data: %s" data
    callback $"{data}_Processed"

// 現在的程式碼 - Callback 地獄
let getUserProfileCallback username =
    fetchUserId(username, fun userId ->
        fetchUserData(userId, fun userData ->
            processUserData(userData, fun processedData ->
                printfn "Final result: %s" processedData
            )
        )
    )

// 執行看看
getUserProfileCallback "john_doe"
```

### 步驟 1：先將 callback 風格的函數轉換為 Async

```fsharp
// 轉換輔助函數
let toAsync fetchWithCallback arg =
    Async.FromContinuations(fun (cont, _, _) ->
        fetchWithCallback (arg, cont)
    )

// 轉換後的 Async 版本
let fetchUserIdAsync username =
    toAsync fetchUserId username

let fetchUserDataAsync userId =
    toAsync fetchUserData userId

let processUserDataAsync data =
    toAsync processUserData data
```

### 步驟 2：用 async 計算表達式重構

```fsharp
let getUserProfileAsync username = async {
    let! userId = fetchUserIdAsync username
    let! userData = fetchUserDataAsync userId
    let! processedData = processUserDataAsync userData
    return processedData
}
```

### 步驟 3：執行並觀察結果

```fsharp
// 執行
let result = 
    getUserProfileAsync "john_doe"
    |> Async.RunSynchronously

printfn "Final result: %s" result

// 預期輸出：
// Fetching user id for john_doe...
// Fetching user data for user 123...
// Processing data: User_123_Data
// Final result: User_123_Data_Processed
```

### 進階挑戰

1. **加入錯誤處理**：修改程式碼，當任何步驟失敗時回傳錯誤訊息

   ```fsharp
   // 提示：使用 Async.Catch
   let getUserProfileSafe username = async {
       let! userId = fetchUserIdAsync username |> Async.Catch
       match userId with
       | Choice1Of2 id -> 
           // 繼續處理
           let! userData = fetchUserDataAsync id |> Async.Catch
           // ...
       | Choice2Of2 ex ->
           return Error ex.Message
   }
   ```

2. **平行執行**：如果某兩個步驟可以同時執行，如何改寫？

   ```fsharp
   // 提示：使用 Async.Parallel
   let getUserProfileParallel username = async {
       let! userId = fetchUserIdAsync username
       let! userData, permissions = 
           Async.StartChild (fetchUserDataAsync userId)
           |> Async.StartChild (fetchPermissionsAsync userId)
           // ...
   }
   ```

---

## 本課總結

### 你學到了什麼

1. **為什麼需要計算表達式**：解決巢狀 callback 和樣板程式碼的問題
2. **計算表達式的直覺**：`let!` 解開包裝，`return` 包回去
3. **內建計算表達式**：`async`、`seq`、`query` 各自的用途
4. **實戰練習**：將 callback 地獄改寫為優雅的 async 程式碼

### 關鍵概念回顧

- **計算表達式 = 語法糖**：它讓複雜的控制流程看起來像普通的命令式程式碼
- **包裝型別**：每個計算表達式都對應一個包裝型別（Async、seq、IQueryable）
- **let! vs return**：理解這兩個關鍵字的語義是掌握計算表達式的核心

### 下一課預告

第 2 課我們將深入計算表達式的內部機制，學習如何自定義自己的計算表達式（如 `option` 和 `result`），你會發現這些內建表達式背後的原理其實很簡單！

---

## 練習題解答

本課的練習題解答請參考附錄 D。建議先自己嘗試，遇到困難時再查閱解答。

**提示**：完成練習後，試著思考：
- 如果要把 `fetchUserIdAsync` 改為可能失敗（回傳 `Async<Result<int, string>>`），該如何修改？
- 這個問題將在第 4 課「處理多種效果的疊加」中深入探討。

---

*下一課：第 2 課 - 自定義第一個計算表達式*

# 第 2 課：自定義第一個計算表達式

## 2.1 `Option` 的痛點：巢狀 match 地獄

在上一課，我們看到計算表達式如何優雅地處理非同步操作。但現實中，我們經常需要處理**可能不存在的值**，也就是 F# 的 `Option` 型別。

### 問題場景：安全地進行一連串可能失敗的操作

假設我們有一個簡單的業務邏輯：
1. 從字串解析出整數
2. 用這個整數計算平方根
3. 確保結果是偶數

```fsharp
// 基本函數
let tryParseInt (s: string) : int option =
    match System.Int32.TryParse(s) with
    | (true, v) -> Some v
    | _ -> None

let trySqrt (x: int) : float option =
    if x >= 0 then Some (sqrt (float x))
    else None

let isEven (x: float) : bool option =
    if x % 2.0 = 0.0 then Some true
    elif x % 2.0 = 1.0 then Some false
    else None
```

### 巢狀 match 地獄

```fsharp
// 沒有計算表達式的版本
let processNumber (input: string) : string option =
    match tryParseInt input with
    | Some num ->
        match trySqrt num with
        | Some sqrtVal ->
            match isEven sqrtVal with
            | Some isEvenResult ->
                Some (sprintf "Number: %f, IsEven: %b" sqrtVal isEvenResult)
            | None -> None
        | None -> None
    | None -> None

// 執行
processNumber "16"  // Some "Number: 4.000000, IsEven: true"
processNumber "-1"  // None
processNumber "abc" // None
```

這段程式碼的問題：
- **深層嵌套**：每多一個步驟，就多一層 match
- **重複的 None 處理**：每個步驟都要檢查 `None` 並傳遞
- **業務邏輯淹沒**：真正想做的事情被錯誤處理掩蓋了

---

## 2.2 實作一個簡單的 `option` builder

### 認識 Builder 模式

計算表達式的核心是一個**Builder 物件**，它定義了特定的方法來控制表達式的行為。讓我們從最簡單的版本開始：

```fsharp
// 最簡單的 OptionBuilder
type OptionBuilder() =
    member _.Bind(m, f) = Option.bind f m
    member _.Return(x) = Some x
    member _.Zero() = None

// 創建 builder 實例
let option = OptionBuilder()
```

### 逐行解釋

**`Bind` 方法**：這是最重要的方法
```fsharp
member _.Bind(m, f) = Option.bind f m
```
- `m` 是一個 `option<'T>`（包裝的值）
- `f` 是一個函數，接收 `'T` 並回傳 `option<'U>`
- `Option.bind f m` 做的事情：
  - 如果 `m` 是 `Some x`，則執行 `f x`（傳回 `option<'U>`）
  - 如果 `m` 是 `None`，則直接回傳 `None`

**`Return` 方法**：
```fsharp
member _.Return(x) = Some x
```
- 把普通值包裝成 `option`

**`Zero` 方法**：
```fsharp
member _.Zero() = None
```
- 當表達式沒有 `return` 時，提供一個預設值

### 使用我們的 builder

```fsharp
let processNumberWithOption (input: string) = option {
    let! num = tryParseInt input
    let! sqrtVal = trySqrt num
    let! isEvenResult = isEven sqrtVal
    return sprintf "Number: %f, IsEven: %b" sqrtVal isEvenResult
}
```

**編譯器如何轉換這段程式碼？**

```fsharp
// 等價於
let processNumberWithOption (input: string) =
    let builder = OptionBuilder()
    builder.Bind(tryParseInt input, fun num ->
        builder.Bind(trySqrt num, fun sqrtVal ->
            builder.Bind(isEven sqrtVal, fun isEvenResult ->
                builder.Return(sprintf "Number: %f, IsEven: %b" sqrtVal isEvenResult)
            )
        )
    )
```

這就是語法糖的力量！編譯器把 `let!` 轉換成 `Bind` 調用，把 `return` 轉換成 `Return` 調用。

---

## 2.3 程式碼解剖：`option { }` 編譯成什麼？

讓我們用一個更簡單的例子來觀察編譯過程：

```fsharp
// F# 程式碼
let demo = option {
    let! x = Some 5
    let! y = Some 10
    return x + y
}
```

編譯器將它轉換成：

```fsharp
let demo =
    let builder = OptionBuilder()
    builder.Bind(Some 5, fun x ->
        builder.Bind(Some 10, fun y ->
            builder.Return(x + y)
        )
    )
```

而 `OptionBuilder.Bind` 又是怎麼實作的？

```fsharp
// Option.bind 的實作（簡化版）
let bind (m: 'a option) (f: 'a -> 'b option) : 'b option =
    match m with
    | Some x -> f x
    | None -> None

// 所以上面的 Bind 調用變成：
builder.Bind(Some 5, fun x -> 
    // x = 5
    builder.Bind(Some 10, fun y ->
        // y = 10
        builder.Return(x + y)  // Some 15
    )
)
```

如果中間有任何一個步驟是 `None`：

```fsharp
let demo = option {
    let! x = Some 5
    let! y = None  // 這步會失敗
    return x + y
}

// 展開後的執行過程：
builder.Bind(Some 5, fun x ->      // Some 5 -> f 被執行
    builder.Bind(None, fun y ->    // None -> 直接回傳 None
        builder.Return(x + y)
    )
)
// 結果：None
```

**關鍵洞察**：`Bind` 就像是短路運算，一旦遇到 `None`，後續的 `Bind` 都不會執行。

---

## 2.4 其他常用方法

### `ReturnFrom`：直接回傳已有的 option

```fsharp
type OptionBuilder() =
    member _.Bind(m, f) = Option.bind f m
    member _.Return(x) = Some x
    member _.ReturnFrom(m) = m  // 直接使用已有的 option
    member _.Zero() = None

// 使用範例
let getOptionalValue condition = option {
    if condition then
        return! Some 42  // return! 使用 ReturnFrom
    else
        return 0         // return 使用 Return
}
```

### `Delay` 和 `Run`：控制求值時機

```fsharp
type OptionBuilder() =
    member _.Bind(m, f) = Option.bind f m
    member _.Return(x) = Some x
    member _.Delay(f) = f()  // 延遲執行
    member _.Run(f) = f()    // 執行
    member _.Zero() = None

// 這允許更複雜的控制流程
```

### `Combine` 和 `While`：實現迴圈

```fsharp
type OptionBuilder() =
    member _.Bind(m, f) = Option.bind f m
    member _.Return(x) = Some x
    member _.Zero() = None
    member _.Combine(m1, m2) = Option.bind (fun () -> m2) m1
    member _.While(guard, body) =
        if guard() then
            Option.bind (fun () -> this.While(guard, body)) (body())
        else
            this.Zero()

// 使用範例
let findFirstEven (numbers: int list) = option {
    let mutable i = 0
    while i < numbers.Length do
        let n = numbers.[i]
        if n % 2 = 0 then
            return n
        i <- i + 1
    return! None
}
```

### 方法參考表

| 方法 | 簽名 | 對應語法 | 用途 |
|------|------|----------|------|
| `Bind` | `M<'T> * ('T -> M<'U>) -> M<'U>` | `let!`、`do!` | 串接操作 |
| `Return` | `'T -> M<'T>` | `return` | 包裝值 |
| `ReturnFrom` | `M<'T> -> M<'T>` | `return!` | 直接回傳 |
| `Zero` | `unit -> M<'T>` | 表達式結尾無 return | 提供預設值 |
| `Delay` | `(unit -> M<'T>) -> M<'T>` | 整個表達式 | 延遲執行 |
| `Run` | `M<'T> -> 'T` | 整個表達式 | 執行計算 |
| `Combine` | `M<'T> * M<'T> -> M<'T>` | 順序組合 | 實現 `if`、`while` |
| `While` | `(unit -> bool) * M<'T> -> M<'T>` | `while` | 迴圈 |
| `For` | `seq<'T> * ('T -> M<'U>) -> M<'U>` | `for` | 迭代 |

---

## 2.5 實作練習：為 `Result<'T, 'E>` 實作 `result` builder

### 目標

建立一個 `ResultBuilder`，讓你可以優雅地串接可能失敗的操作，並且能夠處理錯誤型別。

### 步驟 1：定義基本的 ResultBuilder

```fsharp
type ResultBuilder() =
    member _.Bind(m, f) =
        match m with
        | Ok x -> f x
        | Error e -> Error e
    
    member _.Return(x) = Ok x
    
    member _.ReturnFrom(m) = m
    
    member _.Zero() = Ok ()

    member _.Delay(f) = f()
    
    member _.Run(f) = f()

let result = ResultBuilder()
```

### 步驟 2：使用 ResultBuilder

```fsharp
// 定義一些可能失敗的函數
let validateAge age =
    if age >= 0 && age <= 150 then Ok age
    else Error "Invalid age"

let validateName name =
    if System.String.IsNullOrWhiteSpace name then Error "Name is required"
    else Ok name

let createUser name age =
    {| Name = name; Age = age |}

// 組合這些操作
let createValidUser name age = result {
    let! validName = validateName name
    let! validAge = validateAge age
    return createUser validName validAge
}

// 測試
createValidUser "Alice" 25   // Ok {| Name = "Alice"; Age = 25 |}
createValidUser "" 25        // Error "Name is required"
createValidUser "Bob" 200    // Error "Invalid age"
```

### 步驟 3：進階功能 - 錯誤累積

有時候我們想要收集所有錯誤，而不是第一個錯誤就短路。讓我們實現一個 `ValidationBuilder`：

```fsharp
open System.Collections.Generic

type ValidationBuilder() =
    member _.Bind(m, f) =
        match m with
        | Ok x -> f x
        | Error e -> Error e
    
    member _.Return(x) = Ok x
    
    // 新增：組合兩個 Result，收集錯誤
    member _.MergeSources(m1, m2) =
        match m1, m2 with
        | Ok x, Ok y -> Ok (x, y)
        | Error e1, Error e2 -> Error (e1 + ", " + e2)
        | Error e, _ -> Error e
        | _, Error e -> Error e

let validation = ValidationBuilder()

// 使用 and! 語法（F# 4.5+）
let validateUser name age = validation {
    let! validName = validateName name
    and! validAge = validateAge age
    return createUser validName validAge
}

// 測試
validateUser "" 200  
// Error "Name is required, Invalid age"  (兩個錯誤都收集到了)
```

### 步驟 4：完整練習 - 使用者註冊流程

實作一個完整的註冊驗證流程：

```fsharp
// 定義錯誤型別
type RegistrationError =
    | InvalidEmail
    | InvalidPassword
    | PasswordTooShort
    | PasswordMissingUppercase
    | PasswordMissingNumber
    | TermsNotAccepted

// 驗證函數
let validateEmail email =
    if email.Contains("@") && email.Contains(".") then Ok email
    else Error InvalidEmail

let validatePassword password =
    if password.Length < 8 then Error PasswordTooShort
    elif not (password |> Seq.exists System.Char.IsUpper) then Error PasswordMissingUppercase
    elif not (password |> Seq.exists System.Char.IsDigit) then Error PasswordMissingNumber
    else Ok password

let validateTerms accepted =
    if accepted then Ok ()
    else Error TermsNotAccepted

// 組合所有驗證
let registerUser email password acceptedTerms = result {
    let! validEmail = validateEmail email
    let! validPassword = validatePassword password
    do! validateTerms acceptedTerms  // do! 用於不產生值的操作
    return {| Email = validEmail; PasswordHash = hash validPassword |}
}

// 測試各種情況
let testCases = [
    registerUser "test" "Pass123" true          // 錯誤：InvalidEmail
    registerUser "test@test.com" "pass" true    // 錯誤：PasswordTooShort
    registerUser "test@test.com" "Pass123" false // 錯誤：TermsNotAccepted
    registerUser "test@test.com" "Pass123" true  // 成功
]

testCases |> List.iter (printfn "%A")
```

### 進階挑戰

1. **實作 `result` builder 的 `Combine` 方法**，讓你可以用 `if` 表達式：

   ```fsharp
   let conditionalExample condition = result {
       if condition then
           return! someResult
       else
           return 42
   }
   ```

2. **實作 `result` builder 的 `TryWith` 和 `TryFinally`**，用於資源管理和異常處理：

   ```fsharp
   let safeOperation = result {
       use file = openFile "data.txt"  // 自動關閉
       let! content = readFile file
       return processContent content
   }
   ```

---

## 本課總結

### 你學到了什麼

1. **巢狀 match 的問題**：重複的錯誤處理掩蓋了業務邏輯
2. **Builder 的核心方法**：`Bind` 和 `Return` 是計算表達式的基礎
3. **編譯過程**：`let!` 和 `return` 如何轉換成 `Bind` 和 `Return` 調用
4. **其他方法**：`ReturnFrom`、`Zero`、`Delay`、`Run`、`Combine`、`While`
5. **實戰應用**：為 `Result` 型別實作了完整的 builder

### 關鍵概念回顧

- **計算表達式 = Builder 物件**：控制語法糖的行為
- **Bind = 短路運算**：決定何時停止執行
- **Return = 包裝**：將普通值放入上下文中
- **Delay/Run = 控制求值**：實現惰性求值

### 心智模型

想像計算表達式是一個**輸送帶系統**：
- 每個 `let!` 是一個檢查站
- `Bind` 決定貨物（值）是否繼續前進
- 如果檢查站發現問題（None、Error），整個輸送帶停止
- `return` 是最終包裝站

### 下一課預告

第 3 課我們將探索更高級的計算表達式模式：
- 實作 `reader` builder：依賴注入的函數式實現
- 實作 `state` builder：純函數式的狀態傳遞
- 實作 `validation` builder：錯誤累積而非短路
- 如何組合多個計算表達式

---

## 練習題

1. **實作一個 `tryCatch` builder**，用於異常處理

   ```fsharp
   // 目標用法
   let safeDivide x y = tryCatch {
       return x / y
   }
   
   safeDivide 10 2   // Ok 5
   safeDivide 10 0   // Error (DivideByZeroException)
   ```

2. **擴展 ResultBuilder，支援 `use` 關鍵字**

   ```fsharp
   // 目標用法
   let readFileSafe path = result {
       use file = new System.IO.StreamReader(path)  // 自動 Dispose
       return! file.ReadToEnd() |> Ok
   }
   ```

3. **實作一個 `log` builder**，在執行過程中記錄步驟

   ```fsharp
   // 目標用法
   let loggedComputation = log {
       let! x = getValue "x"  // 記錄：Getting x
       let! y = getValue "y"  // 記錄：Getting y
       return x + y           // 記錄：Result = sum
   }
   // 輸出日誌：["Getting x"; "Getting y"; "Result = 15"]
   ```

---

*下一課：第 3 課 - 計算表達式進階模式*

# 第 3 課：計算表達式進階模式

## 3.1 回顧與本課目標

在前兩課中，我們學習了：
- **第 1 課**：計算表達式的直覺和內建表達式（`async`、`seq`、`query`）
- **第 2 課**：自定義簡單的 `option` 和 `result` builder

本課將探索更進階的計算表達式模式，這些模式在真實世界的函數式程式設計中非常實用：

1. **Reader 模式**：依賴注入的函數式實現
2. **State 模式**：純函數式的狀態傳遞
3. **Validation 模式**：錯誤累積而非短路
4. **組合多個效果**：如何在一個表達式中混合使用多個 builder

---

## 3.2 Reader 模式：依賴注入的函數式實現

### 問題場景

想像你有一個應用程式，許多函數都需要存取設定、資料庫連線、或服務實例。傳統的做法是：

```fsharp
// 傳統做法：顯式傳遞依賴
let processOrder order dbConnection emailService logger =
    // 使用 dbConnection, emailService, logger
    // ...
    result
```

這種做法會導致：
- **參數爆炸**：每個函數都要帶一堆依賴參數
- **組合困難**：組合兩個函數時要同時傳遞所有依賴

### Reader 模式的核心思想

Reader 模式把依賴封裝在一個型別中：`Reader<'env, 'a>` 表示一個**需要環境 `'env` 才能產生值 `'a` 的計算**。

```fsharp
// Reader 的定義
type Reader<'env, 'a> = Reader of ('env -> 'a)

module Reader =
    let run (Reader f) env = f env
    
    let map f reader = Reader (fun env -> f (run reader env))
    
    let bind f reader = Reader (fun env -> 
        let a = run reader env
        run (f a) env)
    
    let ask = Reader id  // 取得環境本身
    
    let asks f = Reader (fun env -> f env)  // 取得環境的某個部分
    
    let return' x = Reader (fun _ -> x)
```

### 實作 ReaderBuilder

```fsharp
type ReaderBuilder() =
    member _.Bind(reader, f) = Reader.bind f reader
    member _.Return(x) = Reader.return' x
    member _.ReturnFrom(reader) = reader
    member _.Zero() = Reader.return' ()
    
    member _.Delay(f) = f()
    member _.Run(f) = f()

let reader = ReaderBuilder()
```

### 實戰範例：訂單處理系統

```fsharp
// 定義環境型別
type AppConfig = {
    DbConnectionString: string
    SmtpServer: string
    FromEmail: string
    MaxDiscountPercent: float
}

type User = { Id: int; Name: string; Email: string; LoyaltyPoints: int }
type Order = { Id: int; UserId: int; Amount: float; Items: string list }
type Discount = { Percent: float; Reason: string }

// 模擬資料庫操作
let getUser userId = 
    reader {
        let! config = Reader.ask  // 取得環境
        // 實際上這裡會使用 config.DbConnectionString
        return { Id = userId; Name = "Alice"; Email = "alice@example.com"; LoyaltyPoints = 1000 }
    }

let getOrder orderId =
    reader {
        let! config = Reader.ask
        return { Id = orderId; UserId = 1; Amount = 100.0; Items = ["item1"; "item2"] }
    }

// 計算折扣
let calculateDiscount user order =
    reader {
        let! config = Reader.ask
        
        // 使用忠誠點數折扣
        let loyaltyDiscount = 
            float user.LoyaltyPoints / 1000.0 * 5.0  // 每1000點給5%折扣
            |> min 20.0  // 最高20%
        
        // 使用設定檔中的最大折扣
        let finalDiscount = 
            if loyaltyDiscount > config.MaxDiscountPercent then
                { Percent = config.MaxDiscountPercent; Reason = "Loyalty discount capped by policy" }
            else
                { Percent = loyaltyDiscount; Reason = "Loyalty points discount" }
        
        return finalDiscount
    }

// 發送郵件
let sendEmail toAddress subject body =
    reader {
        let! config = Reader.ask
        // 使用 config.SmtpServer 和 config.FromEmail
        printfn "Sending email to %s via %s: %s - %s" 
            toAddress config.SmtpServer subject body
        return ()
    }

// 組合所有操作
let processOrder orderId =
    reader {
        let! order = getOrder orderId
        let! user = getUser order.UserId
        let! discount = calculateDiscount user order
        
        let finalAmount = order.Amount * (1.0 - discount.Percent / 100.0)
        
        do! sendEmail user.Email "Order Processed" 
            (sprintf "Your order total: %.2f (discount: %s)" finalAmount discount.Reason)
        
        return {| OrderId = order.Id; FinalAmount = finalAmount; Discount = discount |}
    }

// 執行
let config = {
    DbConnectionString = "Server=localhost;Database=Shop"
    SmtpServer = "smtp.example.com"
    FromEmail = "noreply@shop.com"
    MaxDiscountPercent = 15.0
}

let result = processOrder 123 |> Reader.run config
printfn "%A" result
```

### Reader 模式的優點

- **依賴顯式化**：函數簽名明確表示它需要什麼環境
- **組合性強**：可以輕鬆組合需要相同環境的計算
- **測試友好**：可以傳入 mock 環境進行單元測試

---

## 3.3 State 模式：純函數式的狀態傳遞

### 問題場景

在純函數式程式設計中，我們避免可變狀態。但有些問題本質上就是狀態機，例如：
- 計數器
- 隨機數產生器
- 狀態機（如遊戲狀態、工作流程）

State 模式把狀態轉換封裝成一個型別：`State<'state, 'a>` 表示一個**接收初始狀態，回傳值和新狀態的計算**。

```fsharp
type State<'state, 'a> = State of ('state -> 'a * 'state)

module State =
    let run (State f) state = f state
    
    let map f state = State (fun s ->
        let (a, newState) = run state s
        (f a, newState))
    
    let bind f state = State (fun s ->
        let (a, newState) = run state s
        run (f a) newState)
    
    let get = State (fun s -> (s, s))
    
    let put newState = State (fun _ -> ((), newState))
    
    let modify f = State (fun s -> ((), f s))
    
    let return' x = State (fun s -> (x, s))
```

### 實作 StateBuilder

```fsharp
type StateBuilder() =
    member _.Bind(state, f) = State.bind f state
    member _.Return(x) = State.return' x
    member _.ReturnFrom(state) = state
    member _.Zero() = State.return' ()

let state = StateBuilder()
```

### 實戰範例：銀行帳戶系統

```fsharp
// 定義帳戶狀態
type Account = {
    Balance: float
    Transactions: string list
    OverdraftLimit: float
}

type TransactionResult = 
    | Success of string
    | InsufficientFunds
    | ExceedsOverdraft

// 存款
let deposit amount description =
    state {
        let! account = State.get
        let newBalance = account.Balance + amount
        let newTransactions = 
            sprintf "Deposit: %.2f - %s" amount description :: account.Transactions
        
        do! State.put { account with Balance = newBalance; Transactions = newTransactions }
        return Success (sprintf "Deposited %.2f" amount)
    }

// 提款
let withdraw amount description =
    state {
        let! account = State.get
        let newBalance = account.Balance - amount
        
        if newBalance < -account.OverdraftLimit then
            return ExceedsOverdraft
        elif newBalance < 0 then
            let newTransactions = 
                sprintf "Overdraft: %.2f - %s" amount description :: account.Transactions
            do! State.put { account with Balance = newBalance; Transactions = newTransactions }
            return Success (sprintf "Withdrew %.2f (overdraft)" amount)
        else
            let newTransactions = 
                sprintf "Withdraw: %.2f - %s" amount description :: account.Transactions
            do! State.put { account with Balance = newBalance; Transactions = newTransactions }
            return Success (sprintf "Withdrew %.2f" amount)
    }

// 查詢餘額
let getBalance =
    state {
        let! account = State.get
        return account.Balance
    }

// 查詢交易歷史
let getTransactions count =
    state {
        let! account = State.get
        return account.Transactions |> List.take (min count account.Transactions.Length)
    }

// 複雜的業務流程
let complexTransfer fromAccount toAccount amount =
    state {
        // 從第一個帳戶提款
        let! withdrawResult = withdraw amount "Transfer out"
        match withdrawResult with
        | Success msg ->
            // 提款成功，存入第二個帳戶
            let! depositResult = deposit amount "Transfer in"
            return sprintf "Transfer completed: %s, %s" msg depositResult
        | ExceedsOverdraft ->
            return "Transfer failed: Exceeds overdraft limit"
        | InsufficientFunds ->
            return "Transfer failed: Insufficient funds"
    }

// 使用範例
let initialAccount = {
    Balance = 1000.0
    Transactions = []
    OverdraftLimit = 500.0
}

// 執行一系列操作
let finalAccount, results =
    state {
        let! r1 = deposit 500.0 "Salary"
        let! r2 = withdraw 200.0 "Groceries"
        let! r3 = withdraw 1500.0 "Rent"
        let! balance = getBalance
        let! recent = getTransactions 3
        return (balance, [r1; r2; r3; sprintf "Final balance: %.2f" balance])
    }
    |> State.run initialAccount

printfn "Final Balance: %.2f" finalAccount.Balance
printfn "Results: %A" results
printfn "All Transactions: %A" finalAccount.Transactions
```

### State 模式的應用場景

- **工作流程引擎**：任務的狀態轉換
- **遊戲開發**：遊戲狀態管理
- **編譯器**：符號表管理
- **模擬系統**：離散事件模擬

---

## 3.4 Validation 模式：錯誤累積

### Option 和 Result 的侷限

之前實作的 `option` 和 `result` builder 都是**短路**的：遇到第一個錯誤就停止。但在某些場景，我們需要**收集所有錯誤**，例如：
- 表單驗證：顯示所有欄位的錯誤
- 資料驗證：收集所有違反的規則

### Validation 的實現

```fsharp
// Validation 型別：要嘛成功，要嘛累積錯誤
type Validation<'a, 'err> = 
    | Success of 'a
    | Failure of 'err list

module Validation =
    let map f = function
        | Success x -> Success (f x)
        | Failure errs -> Failure errs
    
    let apply fVal xVal =
        match fVal, xVal with
        | Success f, Success x -> Success (f x)
        | Failure errs1, Failure errs2 -> Failure (errs1 @ errs2)
        | Failure errs, _ -> Failure errs
        | _, Failure errs -> Failure errs
    
    let return' x = Success x
    
    let fail err = Failure [err]
```

### 實作 ValidationBuilder

```fsharp
type ValidationBuilder() =
    member _.Bind(m, f) =
        match m with
        | Success x -> f x
        | Failure errs -> Failure errs
    
    member _.Return(x) = Validation.return' x
    member _.ReturnFrom(m) = m
    member _.Zero() = Validation.return' ()
    
    // 關鍵：MergeSources 讓 and! 語法可以累積錯誤
    member _.MergeSources(m1, m2) =
        match m1, m2 with
        | Success x, Success y -> Success (x, y)
        | Failure e1, Failure e2 -> Failure (e1 @ e2)
        | Failure e, _ -> Failure e
        | _, Failure e -> Failure e

let validation = ValidationBuilder()
```

### 實戰範例：使用者註冊驗證

```fsharp
type RegistrationData = {
    Username: string
    Email: string
    Password: string
    Age: int
    Country: string
}

type ValidationError =
    | UsernameTooShort
    | UsernameContainsInvalidChars
    | InvalidEmail
    | PasswordTooShort
    | PasswordMissingUppercase
    | PasswordMissingNumber
    | AgeTooYoung
    | CountryNotSupported

// 驗證函數
let validateUsername username =
    if username.Length < 3 then Failure [UsernameTooShort]
    elif not (username |> Seq.forall (fun c -> System.Char.IsLetterOrDigit c || c = '_')) then
        Failure [UsernameContainsInvalidChars]
    else Success username

let validateEmail email =
    if email.Contains("@") && email.Contains(".") then Success email
    else Failure [InvalidEmail]

let validatePassword password =
    let errors = []
    if password.Length < 8 then errors @ [PasswordTooShort]
    if not (password |> Seq.exists System.Char.IsUpper) then errors @ [PasswordMissingUppercase]
    if not (password |> Seq.exists System.Char.IsDigit) then errors @ [PasswordMissingNumber]
    if List.isEmpty errors then Success password
    else Failure errors

let validateAge age =
    if age >= 18 then Success age
    else Failure [AgeTooYoung]

let validateCountry country =
    let supported = ["TW"; "US"; "JP"; "KR"]
    if List.contains country supported then Success country
    else Failure [CountryNotSupported]

// 組合所有驗證
let validateRegistration username email password age country = validation {
    let! validUsername = validateUsername username
    and! validEmail = validateEmail email
    and! validPassword = validatePassword password
    and! validAge = validateAge age
    and! validCountry = validateCountry country
    
    return {
        Username = validUsername
        Email = validEmail
        Password = validPassword
        Age = validAge
        Country = validCountry
    }
}

// 測試
let testData = [
    ("ab", "invalid-email", "weak", 15, "CN")
    ("john_doe", "john@example.com", "StrongPass123", 25, "TW")
    ("valid_user", "user@test.com", "Weak", 20, "US")
]

testData |> List.iter (fun (u, e, p, a, c) ->
    printfn "\nTesting: %s, %s, %s, %d, %s" u e p a c
    match validateRegistration u e p a c with
    | Success data -> printfn "✓ Valid: %A" data
    | Failure errors -> printfn "✗ Errors: %A" errors
)
```

**輸出範例**：
```
Testing: ab, invalid-email, weak, 15, CN
✗ Errors: [UsernameTooShort; InvalidEmail; PasswordTooShort; PasswordMissingUppercase; 
            PasswordMissingNumber; AgeTooYoung; CountryNotSupported]

Testing: john_doe, john@example.com, StrongPass123, 25, TW
✓ Valid: { Username = "john_doe"; Email = "john@example.com"; ... }

Testing: valid_user, user@test.com, Weak, 20, US
✗ Errors: [PasswordTooShort; PasswordMissingUppercase; PasswordMissingNumber]
```

### Validation vs Result 的選擇

| 情境 | 推薦 | 原因 |
|------|------|------|
| 依序操作（如資料庫查詢） | `Result` | 前一步失敗，後一步沒意義 |
| 平行驗證（如表單輸入） | `Validation` | 使用者想知道所有錯誤 |
| 混合場景 | `Result` + `Validation` | 先用 Validation 收集驗證錯誤，再執行依序操作 |

---

## 3.5 組合多個計算表達式

### 問題場景

真實應用經常需要同時處理多種效果，例如：
- 非同步操作 + 錯誤處理：`Async<Result<...>>`
- 狀態 + 錯誤處理：`State<Result<...>>`
- Reader + Async + Result：`Reader<Async<Result<...>>>`

### 解決方案：自定義組合 Builder

```fsharp
// 實例：AsyncResult Builder
type AsyncResultBuilder() =
    member _.Bind(m, f) = async {
        let! result = m
        match result with
        | Ok x -> return! f x
        | Error e -> return Error e
    }
    
    member _.Return(x) = async { return Ok x }
    member _.ReturnFrom(m) = m
    member _.Zero() = async { return Ok () }
    
    member _.Delay(f) = f()
    member _.Run(f) = async { return! f() }

let asyncResult = AsyncResultBuilder()
```

### 使用範例

```fsharp
type DbError = ConnectionError | QueryError of string

let fetchUser id = async {
    // 模擬資料庫查詢
    if id <= 0 then return Error (QueryError "Invalid id")
    else return Ok {| Id = id; Name = "User" + string id |}
}

let fetchOrders userId = async {
    // 模擬 API 呼叫
    if userId = 0 then return Error (QueryError "User not found")
    else return Ok [1; 2; 3]
}

let calculateTotal orders = async {
    // 模擬計算
    return Ok (List.sum orders)
}

let getUserSummary userId = asyncResult {
    let! user = fetchUser userId
    let! orders = fetchOrders user.Id
    let! total = calculateTotal orders
    return {| User = user; OrderCount = List.length orders; Total = total |}
}

// 執行
getUserSummary 1 |> Async.RunSynchronously |> printfn "%A"  // Ok
getUserSummary -1 |> Async.RunSynchronously |> printfn "%A" // Error
```

### 更通用的做法：Monad Transformer

雖然我們要到第 7 課才會詳細介紹，但可以預告：FSharpPlus 的 Monad Transformer 可以讓我們組合任意多個效果，而不需要為每個組合手寫 builder。

```fsharp
// 使用 FSharpPlus（預覽）
open FSharpPlus.Data

let getUserSummary userId = monad {
    let! user = fetchUser userId |> AsyncResultT.lift
    let! orders = fetchOrders user.Id |> AsyncResultT.lift
    let! total = calculateTotal orders |> AsyncResultT.lift
    return {| User = user; OrderCount = List.length orders; Total = total |}
} |> AsyncResultT.run
```

---

## 3.6 實作練習：電子商務訂單系統

### 需求

實作一個電子商務的訂單處理系統，需要處理：
- 驗證訂單資料（使用 `Validation` 模式）
- 庫存檢查（使用 `State` 模式）
- 計算價格（使用 `Reader` 模式讀取價格規則）
- 非同步處理支付（使用 `Async`）

### 步驟 1：定義型別

```fsharp
// 訂單項目
type OrderItem = {
    ProductId: string
    Quantity: int
}

type Order = {
    OrderId: string
    Items: OrderItem list
    UserId: string
    CouponCode: string option
}

// 錯誤型別
type ValidationError =
    | EmptyOrder
    | InvalidProduct of string
    | InvalidQuantity of int
    | InvalidCoupon of string

type StockError =
    | InsufficientStock of string * int  // product, available
    | ProductNotFound of string

type PaymentError =
    | PaymentFailed of string
    | InvalidPaymentMethod

// 環境（Reader 用）
type PricingConfig = {
    TaxRate: float
    ShippingCost: float
    DiscountRules: Map<string, float>  // coupon -> discount percentage
}

// 庫存狀態（State 用）
type StockState = Map<string, int>

// 最終結果
type OrderResult = {
    OrderId: string
    Items: (string * int * float) list  // product, quantity, unit price
    Subtotal: float
    Discount: float
    Tax: float
    Shipping: float
    Total: float
}
```

### 步驟 2：實作驗證層（Validation）

```fsharp
let validateOrder (order: Order) = validation {
    // 檢查訂單不為空
    do! if List.isEmpty order.Items 
        then Validation.fail EmptyOrder
        else Validation.return' ()
    
    // 檢查每個項目
    let! validItems = 
        order.Items 
        |> List.map (fun item -> validation {
            if item.Quantity <= 0 then 
                return! Validation.fail (InvalidQuantity item.Quantity)
            // 假設我們有產品驗證
            elif item.ProductId.Length <> 10 then
                return! Validation.fail (InvalidProduct item.ProductId)
            else
                return item
        })
        |> List.sequence  // 需要實作 sequence 函數
    
    // 驗證優惠券
    let! validCoupon = 
        match order.CouponCode with
        | Some code when code.Length <> 8 -> Validation.fail (InvalidCoupon code)
        | Some code -> Validation.return' (Some code)
        | None -> Validation.return' None
    
    return { order with Items = validItems; CouponCode = validCoupon }
}
```

### 步驟 3：實作庫存檢查（State）

```fsharp
let checkStock (order: Order) = state {
    let! stock = State.get
    let mutable newStock = stock
    
    let results = 
        order.Items |> List.map (fun item ->
            match Map.tryFind item.ProductId stock with
            | Some available when available >= item.Quantity ->
                newStock <- Map.add item.ProductId (available - item.Quantity) newStock
                Ok item
            | Some available -> 
                Error (InsufficientStock (item.ProductId, available))
            | None -> 
                Error (ProductNotFound item.ProductId)
        )
    
    do! State.put newStock
    
    if List.exists (function Error _ -> true | _ -> false) results then
        let errors = results |> List.choose (function Error e -> Some e | _ -> None)
        return Error errors
    else
        return Ok order
}
```

### 步驟 4：實作價格計算（Reader）

```fsharp
let getProductPrice productId = 
    reader {
        // 假設從資料庫或服務獲取價格
        let! config = Reader.ask
        // 簡化：根據產品 ID 的某個規則
        let price = 
            match productId.[0] with
            | 'A' -> 100.0
            | 'B' -> 200.0
            | _ -> 50.0
        return price
    }

let calculatePrice (order: Order) = reader {
    let! config = Reader.ask
    
    // 計算每個項目的價格
    let! itemsWithPrice = 
        order.Items 
        |> List.map (fun item -> reader {
            let! price = getProductPrice item.ProductId
            return (item.ProductId, item.Quantity, price)
        })
        |> List.sequenceReader  // 需要實作
    
    let subtotal = itemsWithPrice |> List.sumBy (fun (_, q, p) -> float q * p)
    
    // 計算折扣
    let discount = 
        match order.CouponCode with
        | Some code -> 
            match Map.tryFind code config.DiscountRules with
            | Some rate -> subtotal * rate / 100.0
            | None -> 0.0
        | None -> 0.0
    
    let afterDiscount = subtotal - discount
    let tax = afterDiscount * config.TaxRate
    let total = afterDiscount + tax + config.ShippingCost
    
    return {
        OrderId = order.OrderId
        Items = itemsWithPrice
        Subtotal = subtotal
        Discount = discount
        Tax = tax
        Shipping = config.ShippingCost
        Total = total
    }
}
```

### 步驟 5：組合所有層次

```fsharp
type OrderProcessingBuilder() =
    member _.Bind(m, f) = 
        match m with
        | Ok order -> 
            // 這裡需要組合 Reader、State、Async
            // 簡化版本，實際需要使用 Transformer
            f order
        | Error e -> Error e
    
    member _.Return(x) = Ok x

let processOrder = OrderProcessingBuilder()

// 完整的處理流程
let processCompleteOrder order initialStock config = async {
    // Step 1: 驗證
    match validateOrder order with
    | Failure errors -> return Error errors
    | Success validOrder ->
        
        // Step 2: 檢查庫存（State）
        let stockResult, finalStock = 
            checkStock validOrder |> State.run initialStock
        
        match stockResult with
        | Error stockErrors -> return Error stockErrors
        | Ok orderWithStock ->
            
            // Step 3: 計算價格（Reader）
            let priceResult = calculatePrice orderWithStock |> Reader.run config
            
            // Step 4: 非同步支付處理（簡化）
            printfn "Processing payment for total: %.2f" priceResult.Total
            do! Async.Sleep 1000  // 模擬非同步操作
            
            return Ok (priceResult, finalStock)
}
```

### 挑戰性練習

1. **實作 `List.sequence` 函數**，用於 Validation 組合
2. **實作 `List.sequenceReader` 函數**，用於 Reader 組合
3. **重構使用 Monad Transformer**（參考第 7 課）
4. **加入日誌效果**：記錄每個步驟

---

## 本課總結

### 你學到了什麼

1. **Reader 模式**：將依賴注入封裝成可組合的計算
2. **State 模式**：純函數式的狀態管理
3. **Validation 模式**：錯誤累積的驗證流程
4. **效果組合**：如何設計 Builder 來組合多種效果

### 三種模式對比

| 模式 | 核心型別 | 用途 | 關鍵方法 |
|------|---------|------|----------|
| Reader | `Reader<'env, 'a>` | 依賴注入 | `ask`, `asks` |
| State | `State<'state, 'a>` | 狀態管理 | `get`, `put`, `modify` |
| Validation | `Validation<'a, 'err>` | 錯誤累積 | `MergeSources` |

### 設計原則

- **單一責任**：每個 builder 處理一種效果
- **可組合性**：Builder 可以互相嵌套使用
- **顯式化**：效果在型別中明確表示

### 下一課預告

第 4 課我們將深入探討**處理多種效果的疊加**：
- 真實世界的 `Async<Result<...>>` 巢狀問題
- 手動 unwrap 的痛苦
- 如何設計組合 Builder（如 `asyncResult`）
- 通用 Transformer 模式的前奏

---

## 練習題

1. **實作一個 `Logger` builder**，可以記錄執行步驟的訊息

   ```fsharp
   // 目標用法
   let loggedCalc = logger {
       do! log "Starting calculation"
       let! x = getValue "x"
       do! log (sprintf "Got x = %d" x)
       let! y = getValue "y"
       do! log (sprintf "Got y = %d" y)
       return x + y
   }
   // 輸出：["Starting calculation"; "Got x = 5"; "Got y = 3"]
   ```

2. **擴展 State builder**，支援 `for` 迴圈

   ```fsharp
   let processMultiple orders = state {
       for order in orders do
           let! result = processOrder order
           do! log (sprintf "Processed order: %A" result)
       return ()
   }
   ```

3. **結合 Reader 和 State**，實作一個依賴注入的狀態機

   ```fsharp
   // 環境包含日誌器，狀態是計數器
   type Env = { Logger: string -> unit }
   type CounterState = int
   
   let increment = readerState {
       let! env = ask
       do! modify ((+) 1)
       let! count = get
       do! lift (env.Logger (sprintf "Count: %d" count))
       return count
   }
   ```

---

*下一課：第 4 課 - 處理多種效果的疊加*

# 第 4 課：處理多種效果的疊加

## 4.1 問題場景：真實世界的巢狀地獄

在前三課中，我們學會了處理單一效果：
- `async` 處理非同步
- `option`/`result` 處理可能失敗
- `reader` 處理依賴注入
- `state` 處理狀態

但在真實世界中，我們經常需要**同時處理多種效果**。例如：

```fsharp
// 一個典型的業務邏輯
let getUserProfile userId =
    async {  // 非同步
        let! user = db.GetUser userId  // Async<User>
        match user with
        | None -> return None  // Option
        | Some u ->
            let! orders = db.GetOrders u.Id  // Async<Order list>
            let! permissions = auth.GetPermissions u.Role  // Async<Permission list>
            return Some { User = u; Orders = orders; Permissions = permissions }
    }
```

這個函數的簽名是 `Async<Option<UserProfile>>`，也就是 `Async<Option<'a>>`。

當我們想要組合多個這樣的操作時，問題就來了：

```fsharp
// 巢狀的 Async<Option<...>>
let getOrderDetails userId orderId = async {
    let! userOption = getUserProfile userId
    match userOption with
    | None -> return None
    | Some user ->
        let! orderOption = async {
            let! order = db.GetOrder orderId
            match order with
            | None -> return None
            | Some o ->
                if o.UserId <> userId then return None
                else return Some o
        }
        match orderOption with
        | None -> return None
        | Some order ->
            let! items = db.GetOrderItems orderId
            return Some { User = user; Order = order; Items = items }
}
```

這就是**巢狀地獄**！而且這還只是兩個效果的疊加（`Async` + `Option`）。

---

## 4.2 手動 unwrap 的痛苦

讓我們用一個更完整的例子來體會這種痛苦。

### 場景：電子商務訂單處理

假設我們有以下函數：

```fsharp
// 模擬型別
type User = { Id: int; Name: string; Email: string; Balance: float }
type Product = { Id: string; Name: string; Price: float; Stock: int }
type Order = { Id: string; UserId: int; Items: (string * int) list; Total: float }

// 可能失敗的函數（回傳 Result）
let validateUser (userId: int) : Result<User, string> =
    if userId <= 0 then Error "Invalid user id"
    else Ok { Id = userId; Name = "Alice"; Email = "alice@test.com"; Balance = 1000.0 }

let validateProduct (productId: string) : Result<Product, string> =
    if productId = "" then Error "Invalid product id"
    else Ok { Id = productId; Name = "Product"; Price = 100.0; Stock = 10 }

let checkStock (product: Product) (quantity: int) : Result<int, string> =
    if quantity <= 0 then Error "Invalid quantity"
    elif quantity > product.Stock then Error "Insufficient stock"
    else Ok (product.Stock - quantity)

// 非同步函數（回傳 Async）
let processPayment (user: User) (amount: float) : Async<Result<string, string>> = async {
    // 模擬支付處理
    do! Async.Sleep 100
    if user.Balance >= amount then
        return Ok "Payment successful"
    else
        return Error "Insufficient balance"
}

let updateInventory (productId: string) (quantity: int) : Async<Result<unit, string>> = async {
    do! Async.Sleep 50
    return Ok ()
}

let sendConfirmationEmail (user: User) (order: Order) : Async<Result<unit, string>> = async {
    do! Async.Sleep 100
    return Ok ()
}

// 現在，讓我們組合這些操作
```

### 手動 unwrap 版本

```fsharp
let placeOrder userId productId quantity = async {
    // Step 1: 驗證使用者
    match validateUser userId with
    | Error err -> return Error err
    | Ok user ->
        
        // Step 2: 驗證產品
        match validateProduct productId with
        | Error err -> return Error err
        | Ok product ->
            
            // Step 3: 檢查庫存
            match checkStock product quantity with
            | Error err -> return Error err
            | Ok newStock ->
                
                // Step 4: 計算總價
                let total = product.Price * float quantity
                
                // Step 5: 處理付款（非同步）
                let! paymentResult = processPayment user total
                match paymentResult with
                | Error err -> return Error err
                | Ok paymentMsg ->
                    
                    // Step 6: 更新庫存（非同步）
                    let! inventoryResult = updateInventory productId quantity
                    match inventoryResult with
                    | Error err -> return Error err
                    | Ok () ->
                        
                        // Step 7: 建立訂單
                        let order = {
                            Id = System.Guid.NewGuid().ToString()
                            UserId = userId
                            Items = [(productId, quantity)]
                            Total = total
                        }
                        
                        // Step 8: 發送郵件（非同步）
                        let! emailResult = sendConfirmationEmail user order
                        match emailResult with
                        | Error err -> return Error err
                        | Ok () ->
                            
                            return Ok (order, paymentMsg)
}
```

這段程式碼的問題：

1. **深層嵌套**：8 層嵌套，每多一個步驟就往右移
2. **重複的錯誤處理**：每個步驟都要 match
3. **業務邏輯淹沒**：真正的業務邏輯被錯誤處理和 Async 操作淹沒
4. **難以維護**：加入新步驟需要重構整個函數
5. **難以測試**：難以單獨測試某個路徑

---

## 4.3 實作組合 Builder：AsyncResult

為了解決這個問題，我們可以建立一個組合 builder，同時處理 `Async` 和 `Result`。

### AsyncResult Builder 的實作

```fsharp
type AsyncResultBuilder() =
    // Bind 是核心：處理 Async<Result<'a, 'e>>
    member _.Bind(m, f) = async {
        let! result = m  // 先解開 Async
        match result with
        | Ok x -> return! f x  // 如果是 Ok，繼續執行 f
        | Error e -> return Error e  // 如果是 Error，直接返回
    }
    
    // Return：包裝成 Async<Result<_, _>>
    member _.Return(x) = async { return Ok x }
    
    // ReturnFrom：直接使用已有的 Async<Result<_, _>>
    member _.ReturnFrom(m) = m
    
    // Zero：用於空表達式
    member _.Zero() = async { return Ok () }
    
    // Delay 和 Run：控制求值時機
    member _.Delay(f) = f()
    member _.Run(f) = async { return! f() }
    
    // Combine：用於 if 表達式
    member _.Combine(m1, m2) = async {
        let! result1 = m1
        match result1 with
        | Ok _ -> return! m2
        | Error e -> return Error e
    }
    
    // While：用於 while 迴圈
    member _.While(guard, body) =
        if guard() then
            async {
                let! result = body
                match result with
                | Ok _ -> return! this.While(guard, body)
                | Error e -> return Error e
            }
        else
            this.Zero()
    
    // TryWith：異常處理
    member _.TryWith(body, handler) =
        async {
            try
                return! body()
            with ex ->
                return! handler ex
        }
    
    // TryFinally：資源清理
    member _.TryFinally(body, compensation) =
        async {
            try
                return! body()
            finally
                compensation()
        }
    
    // Use：自動資源管理
    member _.Use(disposable: #System.IDisposable, f) =
        try
            f disposable
        finally
            match disposable with
            | null -> ()
            | d -> d.Dispose()

let asyncResult = AsyncResultBuilder()
```

### 使用 AsyncResult 重構

現在讓我們用 `asyncResult` 重寫 `placeOrder`：

```fsharp
let placeOrder userId productId quantity = asyncResult {
    // 驗證使用者（自動處理 Result）
    let! user = validateUser userId |> AsyncResult.returnM
    
    // 驗證產品
    let! product = validateProduct productId |> AsyncResult.returnM
    
    // 檢查庫存
    let! newStock = checkStock product quantity |> AsyncResult.returnM
    
    // 計算總價
    let total = product.Price * float quantity
    
    // 處理付款（已經是 Async<Result<...>>）
    let! paymentMsg = processPayment user total
    
    // 更新庫存
    do! updateInventory productId quantity
    
    // 建立訂單
    let order = {
        Id = System.Guid.NewGuid().ToString()
        UserId = userId
        Items = [(productId, quantity)]
        Total = total
    }
    
    // 發送郵件
    do! sendConfirmationEmail user order
    
    return (order, paymentMsg)
}
```

**魔法般的改進**：
- 從 8 層嵌套變成 14 行直線程式碼
- 錯誤處理自動化
- 業務邏輯一目瞭然
- 易於修改和擴展

---

## 4.4 AsyncResult 的輔助函數

為了讓 `asyncResult` 更易用，我們需要一些輔助函數：

```fsharp
module AsyncResult =
    // 將純 Result 提升到 AsyncResult
    let returnM result = async { return result }
    
    // 將純值提升到 AsyncResult
    let pure x = async { return Ok x }
    
    // 將 Async 提升到 AsyncResult
    let liftAsync asyncOp = async {
        let! x = asyncOp
        return Ok x
    }
    
    // 將可能拋異常的同步操作轉換
    let trySync f = async {
        try
            return Ok (f())
        with ex ->
            return Error ex.Message
    }
    
    // 組合多個 AsyncResult
    let sequence results = 
        let rec loop acc = function
            | [] -> async { return List.rev acc |> Ok }
            | head::tail -> asyncResult {
                let! x = head
                let! xs = loop (x::acc) tail
                return x::xs
            }
        loop [] results
    
    // 錯誤時的重試機制
    let retry times delay operation = asyncResult {
        let rec loop attempt = asyncResult {
            let! result = operation
            match result with
            | Ok x -> return x
            | Error e when attempt < times ->
                do! Async.Sleep delay |> liftAsync
                return! loop (attempt + 1)
            | Error e -> return! Error e
        }
        return! loop 1
    }
    
    // 並行執行多個 AsyncResult
    let parallel operations = async {
        let! results = 
            operations
            |> List.map Async.StartAsTask
            |> Async.AwaitTask
        
        if results |> Array.exists (function Error _ -> true | _ -> false) then
            let errors = results |> Array.choose (function Error e -> Some e | _ -> false)
            return Error (System.String.Join(", ", errors))
        else
            let successes = results |> Array.choose (function Ok x -> Some x | _ -> None)
            return Ok (successes |> Array.toList)
    }
```

### 使用輔助函數的範例

```fsharp
// 並行處理多個產品
let placeBulkOrder userId productQuantities = asyncResult {
    let! products = 
        productQuantities
        |> List.map (fun (productId, quantity) -> asyncResult {
            let! product = validateProduct productId |> returnM
            let! newStock = checkStock product quantity |> returnM
            return (product, quantity, newStock)
        })
        |> AsyncResult.parallel  // 並行執行
    
    let total = products |> List.sumBy (fun (p, q, _) -> p.Price * float q)
    
    let! paymentMsg = processPayment userId total
    let! _ = products |> List.map (fun (p, q, _) -> updateInventory p.Id q) |> AsyncResult.sequence
    
    return (products, total, paymentMsg)
}
```

---

## 4.5 其他常見的組合

### AsyncOption Builder

```fsharp
type AsyncOptionBuilder() =
    member _.Bind(m, f) = async {
        let! opt = m
        match opt with
        | Some x -> return! f x
        | None -> return None
    }
    
    member _.Return(x) = async { return Some x }
    member _.ReturnFrom(m) = m
    member _.Zero() = async { return None }
    
    member _.Delay(f) = f()
    member _.Run(f) = async { return! f() }

let asyncOption = AsyncOptionBuilder()
```

### ReaderAsyncResult Builder（三種效果疊加）

```fsharp
// 環境型別
type AppEnv = {
    DbConnection: string
    AuthToken: string
    Log: string -> unit
}

type ReaderAsyncResultBuilder() =
    member _.Bind(m, f) = 
        Reader (fun env -> asyncResult {
            let! x = Reader.run m env  // 解開 Reader
            return! Reader.run (f x) env  // 繼續
        })
    
    member _.Return(x) = Reader (fun _ -> asyncResult { return x })
    member _.ReturnFrom(m) = m
    
    member _.Zero() = Reader (fun _ -> asyncResult { return () })

let readerAsyncResult = ReaderAsyncResultBuilder()

// 使用範例
let getUserProfile userId = readerAsyncResult {
    let! env = Reader.ask  // 取得環境
    do! env.Log "Fetching user" |> asyncResult
    
    // 使用環境中的 DbConnection
    let! user = fetchUser userId  // 假設這個回傳 AsyncResult
    return user
}
```

---

## 4.6 實戰案例：完整的訂單系統

讓我們用 `asyncResult` 實作一個完整的訂單系統：

```fsharp
// 定義錯誤型別
type OrderError =
    | UserNotFound of int
    | ProductNotFound of string
    | InsufficientStock of string * int
    | PaymentFailed of string
    | InventoryUpdateFailed of string
    | EmailSendFailed of string

// 資料存取層
module Db =
    let getUser id = async {
        // 模擬資料庫查詢
        if id = 1 then
            return Ok { Id = 1; Name = "Alice"; Email = "alice@test.com"; Balance = 1000.0 }
        else
            return Error (UserNotFound id)
    }
    
    let getProduct id = async {
        if id = "P001" then
            return Ok { Id = "P001"; Name = "Laptop"; Price = 999.99; Stock = 5 }
        elif id = "P002" then
            return Ok { Id = "P002"; Name = "Mouse"; Price = 29.99; Stock = 20 }
        else
            return Error (ProductNotFound id)
    }
    
    let updateStock productId quantity = async {
        // 模擬更新庫存
        if quantity > 0 then
            return Ok ()
        else
            return Error (InventoryUpdateFailed "Invalid quantity")
    }

// 支付服務
module Payment =
    let processPayment userId amount = async {
        // 模擬支付處理
        if amount <= 1000.0 then
            return Ok "Payment processed"
        else
            return Error (PaymentFailed "Amount too high")
    }

// 郵件服務
module Email =
    let sendConfirmation user order = async {
        if user.Email <> "" then
            return Ok ()
        else
            return Error (EmailSendFailed "Invalid email")
    }

// 業務邏輯層
let processOrder userId productId quantity = asyncResult {
    // 獲取使用者
    let! user = Db.getUser userId |> AsyncResult.liftAsync
    
    // 獲取產品
    let! product = Db.getProduct productId |> AsyncResult.liftAsync
    
    // 檢查庫存
    do! if quantity > product.Stock then
            asyncResult { return! Error (InsufficientStock (productId, product.Stock)) }
        else
            asyncResult { return () }
    
    // 計算總價
    let total = product.Price * float quantity
    
    // 處理付款
    let! paymentResult = Payment.processPayment userId total |> AsyncResult.liftAsync
    
    // 更新庫存
    do! Db.updateStock productId (product.Stock - quantity) |> AsyncResult.liftAsync
    
    // 建立訂單
    let order = {
        Id = System.Guid.NewGuid().ToString()
        UserId = userId
        Items = [(productId, quantity)]
        Total = total
    }
    
    // 發送確認郵件
    do! Email.sendConfirmation user order |> AsyncResult.liftAsync
    
    return order
}

// 進階功能：批量訂單
let processBulkOrder userId items = asyncResult {
    // 並行驗證所有產品
    let! validatedItems = 
        items
        |> List.map (fun (productId, quantity) -> asyncResult {
            let! product = Db.getProduct productId |> AsyncResult.liftAsync
            do! if quantity > product.Stock then
                    Error (InsufficientStock (productId, product.Stock))
                else
                    Ok ()
            return (product, quantity)
        })
        |> AsyncResult.parallel
    
    // 計算總價
    let total = validatedItems |> List.sumBy (fun (p, q) -> p.Price * float q)
    
    // 一次付款
    let! paymentResult = Payment.processPayment userId total |> AsyncResult.liftAsync
    
    // 批量更新庫存
    let! updateResults = 
        validatedItems
        |> List.map (fun (p, q) -> 
            Db.updateStock p.Id (p.Stock - q) |> AsyncResult.liftAsync)
        |> AsyncResult.sequence
    
    // 建立訂單
    let order = {
        Id = System.Guid.NewGuid().ToString()
        UserId = userId
        Items = items
        Total = total
    }
    
    // 發送郵件
    let! user = Db.getUser userId |> AsyncResult.liftAsync
    do! Email.sendConfirmation user order |> AsyncResult.liftAsync
    
    return order
}

// 測試
let test() = async {
    printfn "=== 單一訂單 ==="
    match! processOrder 1 "P001" 2 with
    | Ok order -> printfn "Order placed: %A" order
    | Error err -> printfn "Error: %A" err
    
    printfn "\n=== 批量訂單 ==="
    let items = [("P001", 1); ("P002", 3)]
    match! processBulkOrder 1 items with
    | Ok order -> printfn "Bulk order placed: %A" order
    | Error err -> printfn "Error: %A" err
}

// 執行
test() |> Async.RunSynchronously
```

---

## 4.7 實作練習：購物車系統

### 需求

實作一個購物車系統，需要處理：
1. 加入商品到購物車（可能失敗）
2. 套用優惠券（可能失敗）
3. 計算運費（需要地理位置）
4. 結帳（非同步支付）

### 步驟 1：定義型別

```fsharp
type CartItem = { ProductId: string; Quantity: int; Price: float }
type Cart = { Items: CartItem list; CouponCode: string option; UserId: int }

type Address = { Country: string; City: string; ZipCode: string }
type ShippingCost = float

type CheckoutResult = { OrderId: string; Total: float; Shipping: float; Discount: float }

type CheckoutError =
    | CartEmpty
    | InvalidCoupon of string
    | InvalidAddress
    | ShippingUnavailable of string
    | PaymentError of string
```

### 步驟 2：實作輔助函數

```fsharp
// 驗證購物車
let validateCart (cart: Cart) = asyncResult {
    if List.isEmpty cart.Items then
        return! Error CartEmpty
    else
        return cart
}

// 計算折扣
let calculateDiscount (cart: Cart) = asyncResult {
    match cart.CouponCode with
    | Some "SAVE10" -> 
        let subtotal = cart.Items |> List.sumBy (fun i -> i.Price * float i.Quantity)
        return subtotal * 0.1
    | Some "SAVE20" ->
        let subtotal = cart.Items |> List.sumBy (fun i -> i.Price * float i.Quantity)
        return subtotal * 0.2
    | Some invalid ->
        return! Error (InvalidCoupon invalid)
    | None ->
        return 0.0
}

// 計算運費（模擬需要地址）
let calculateShipping (address: Address) (cart: Cart) = asyncResult {
    // 模擬運費計算 API
    match address.Country with
    | "TW" -> return 100.0
    | "US" -> return 500.0
    | "JP" -> return 300.0
    | _ -> return! Error (ShippingUnavailable address.Country)
}

// 處理支付
let processPayment userId amount = async {
    // 模擬支付
    do! Async.Sleep 500
    if amount <= 10000.0 then
        return Ok "Payment successful"
    else
        return Error (PaymentError "Amount exceeds limit")
}

// 建立訂單
let createOrder userId cart total discount shipping = 
    let orderId = System.Guid.NewGuid().ToString()
    { OrderId = orderId; Total = total; Shipping = shipping; Discount = discount }
```

### 步驟 3：組合所有操作

```fsharp
let checkout (userId: int) (cart: Cart) (address: Address) = asyncResult {
    // 驗證購物車
    let! validCart = validateCart cart
    
    // 計算小計
    let subtotal = validCart.Items |> List.sumBy (fun i -> i.Price * float i.Quantity)
    
    // 計算折扣
    let! discount = calculateDiscount validCart
    
    // 計算運費
    let! shipping = calculateShipping address validCart
    
    // 計算總價
    let total = subtotal - discount + shipping
    
    // 處理支付
    let! paymentResult = processPayment userId total |> AsyncResult.liftAsync
    
    // 建立訂單
    let order = createOrder userId validCart total discount shipping
    
    return order
}
```

### 步驟 4：測試

```fsharp
let testCart = {
    Items = [
        { ProductId = "P001"; Quantity = 2; Price = 100.0 }
        { ProductId = "P002"; Quantity = 1; Price = 50.0 }
    ]
    CouponCode = Some "SAVE10"
    UserId = 1
}

let testAddress = { Country = "TW"; City = "Taipei"; ZipCode = "100" }

let test() = async {
    match! checkout 1 testCart testAddress with
    | Ok order -> 
        printfn "Checkout successful!"
        printfn "Order ID: %s" order.OrderId
        printfn "Subtotal: 250.0"
        printfn "Discount: 25.0"
        printfn "Shipping: 100.0"
        printfn "Total: 325.0"
    | Error err ->
        printfn "Checkout failed: %A" err
}

test() |> Async.RunSynchronously
```

### 進階挑戰

1. **加入庫存檢查**：在 checkout 時檢查商品庫存
2. **並行處理多個商品**：同時驗證所有商品的庫存
3. **重試機制**：支付失敗時自動重試
4. **日誌記錄**：在關鍵步驟記錄日誌
5. **回滾機制**：如果支付成功但更新庫存失敗，需要回滾支付

---

## 本課總結

### 你學到了什麼

1. **巢狀效果的問題**：多個效果疊加時，手動 unwrap 會導致程式碼難以維護
2. **組合 Builder 模式**：如何設計同時處理多種效果的計算表達式
3. **AsyncResult Builder**：一個實用的組合，解決了最常見的 Async + Result 場景
4. **輔助函數**：如何讓組合 Builder 更易用（lift、sequence、parallel 等）
5. **實戰應用**：用組合 Builder 實作完整的訂單系統

### 關鍵概念

- **效果疊加**：`Async<Result<'a, 'e>>` 是兩種效果的組合
- **組合 Builder**：在 Bind 中處理多層 unwrap
- **提升函數**：`lift`、`returnM` 等將純值或單一效果提升到組合效果中

### 常見的組合模式

| 組合 | 用途 | Builder 名稱 |
|------|------|--------------|
| `Async<Result<'a, 'e>>` | 非同步操作，可能失敗 | `asyncResult` |
| `Async<Option<'a>>` | 非同步操作，可能沒有值 | `asyncOption` |
| `Reader<Async<Result<...>>>` | 依賴注入 + 非同步 + 錯誤 | `readerAsyncResult` |
| `State<Result<...>>` | 狀態 + 錯誤 | `stateResult` |

### 設計原則

1. **單一職責**：每個 builder 處理一組特定的效果組合
2. **可組合性**：Builder 本身可以進一步組合
3. **錯誤處理統一**：錯誤路徑在 Bind 中統一處理

### 下一課預告

第 5 課我們將探討**計算表達式的設計模式與最佳實踐**：
- 常見模式重構
- 效能考量
- 資源管理
- 單元測試計算表達式
- 何時該自定義 builder，何時該用現成的

---

## 練習題

1. **實作 `asyncOption` builder**，並用它重構一個非同步查找的函數

2. **實作 `result` builder 的 `retry` 函數**，用於重試可能失敗的操作

3. **設計一個 `readerAsyncResult` builder**，處理依賴注入 + 非同步 + 錯誤的三種效果疊加

4. **將本課的 `checkout` 函數改寫**，加入庫存檢查和並行處理

5. **實作一個 `timed` 函數**，包裝任何 AsyncResult 操作，記錄執行時間

---

*下一課：第 5 課 - 計算表達式的設計模式與最佳實踐*

# 第 5 課：計算表達式的設計模式與最佳實踐

## 5.1 本課目標與回顧

在前四課中，我們學會了：
- **第 1 課**：計算表達式的基礎和內建表達式
- **第 2 課**：自定義 `option` 和 `result` builder
- **第 3 課**：進階模式（Reader、State、Validation）
- **第 4 課**：組合多種效果（AsyncResult）

本課將聚焦於**實務中的設計模式與最佳實踐**，幫助你：
1. 識別何時該使用計算表達式
2. 避免常見的陷阱和反模式
3. 設計高效且易於維護的計算表達式
4. 正確地測試計算表達式
5. 掌握資源管理和效能優化

---

## 5.2 常見模式重構：從命令式到計算表達式

### 模式 1：Null 檢查 → Option

**壞味道**：
```fsharp
// 命令式風格
let getCustomerName customerId =
    let customer = db.FindCustomer(customerId)
    if customer <> null then
        let address = customer.Address
        if address <> null then
            let city = address.City
            if city <> null then
                Some city
            else None
        else None
    else None
```

**重構後**：
```fsharp
// 使用 option builder
let getCustomerName customerId = option {
    let! customer = db.FindCustomer(customerId)  // 假設回傳 Option
    let! address = customer.Address
    let! city = address.City
    return city
}
```

### 模式 2：多重條件驗證 → Validation

**壞味道**：
```fsharp
let validateUser name email age =
    let errors = ResizeArray()
    if String.IsNullOrWhiteSpace name then
        errors.Add "Name is required"
    if not (email.Contains "@") then
        errors.Add "Invalid email"
    if age < 18 then
        errors.Add "Must be 18 or older"
    
    if errors.Count > 0 then Error errors
    else Ok { Name = name; Email = email; Age = age }
```

**重構後**：
```fsharp
let validateUser name email age = validation {
    let! validName = 
        if String.IsNullOrWhiteSpace name then 
            Validation.fail "Name is required"
        else 
            Validation.return' name
    
    and! validEmail = 
        if email.Contains "@" then 
            Validation.return' email
        else 
            Validation.fail "Invalid email"
    
    and! validAge = 
        if age >= 18 then 
            Validation.return' age
        else 
            Validation.fail "Must be 18 or older"
    
    return { Name = validName; Email = validEmail; Age = validAge }
}
```

### 模式 3：資源管理 → Use 關鍵字

**壞味道**：
```fsharp
let readFile path =
    let reader = new StreamReader(path)
    try
        let content = reader.ReadToEnd()
        Some content
    finally
        reader.Dispose()
```

**重構後**：
```fsharp
let readFile path = asyncResult {
    use! reader = AsyncResult.trySync (fun () -> new StreamReader(path))
    let! content = reader.ReadToEndAsync() |> Async.AwaitTask |> AsyncResult.liftAsync
    return content
}
```

---

## 5.3 效能考量與優化

### 原則 1：避免不必要的包裝和解包

**反模式**：
```fsharp
// 過度包裝
let processNumbers numbers = asyncResult {
    let! wrapped = numbers 
        |> List.map (fun n -> asyncResult { return n * 2 })
        |> AsyncResult.sequence
    
    return wrapped |> List.sum
}
```

**優化**：
```fsharp
// 直接在 async 層面處理
let processNumbers numbers = async {
    let! results = 
        numbers
        |> List.map (fun n -> async { return n * 2 })
        |> Async.Parallel
    
    return results |> Array.sum
}
```

### 原則 2：使用 Delay 控制求值時機

```fsharp
type OptimizedBuilder() =
    member _.Bind(m, f) = 
        // 確保 m 是已經求值的
        match m with
        | Ok x -> f x
        | Error e -> Error e
    
    member _.Return(x) = Ok x
    
    // Delay 防止不必要的立即求值
    member _.Delay(f) = fun () -> f()
    
    // Run 執行延遲的計算
    member _.Run(f) = f()

let optimized = OptimizedBuilder()
```

### 原則 3：避免在熱路徑中使用高開銷的抽象

```fsharp
// 不推薦：在迴圈中使用計算表達式
let sumLargeList numbers = asyncResult {
    let mutable total = 0
    for n in numbers do
        let! x = someAsyncOperation n  // 每次迭代都有開銷
        total <- total + x
    return total
}

// 推薦：盡量在外部處理
let sumLargeList numbers = async {
    let! results = 
        numbers
        |> List.map someAsyncOperation
        |> Async.Parallel
    
    return results |> Array.sum
}
```

### 原則 4：測量效能開銷

```fsharp
// 效能測量輔助函數
let measureTime operation = asyncResult {
    let sw = System.Diagnostics.Stopwatch()
    sw.Start()
    let! result = operation
    sw.Stop()
    printfn "Operation took %d ms" sw.ElapsedMilliseconds
    return result
}

// 使用
let optimizedOperation = asyncResult {
    do! measureTime (asyncResult { 
        // 需要測量的操作
    })
}
```

---

## 5.4 資源管理與清理

### 模式 1：使用 Use 關鍵字

```fsharp
type AsyncResultBuilder with
    member _.Use(disposable: #System.IDisposable, f) =
        async {
            try
                return! f disposable
            finally
                match disposable with
                | null -> ()
                | d -> d.Dispose()
        }

// 使用範例
let processDatabaseConnection = asyncResult {
    use! conn = asyncResult {
        let conn = new SqlConnection("connection string")
        do! conn.OpenAsync() |> Async.AwaitTask |> AsyncResult.liftAsync
        return conn
    }
    
    let! result = conn.ExecuteQueryAsync("SELECT * FROM Users") 
                  |> Async.AwaitTask 
                  |> AsyncResult.liftAsync
    
    return result
}
```

### 模式 2：TryFinally 確保清理

```fsharp
let withFile path operation = asyncResult {
    let file = new StreamReader(path)
    try
        return! operation file
    finally
        file.Dispose()
}

// 使用
let readConfig = asyncResult {
    return! withFile "config.json" (fun file -> asyncResult {
        let! content = file.ReadToEndAsync() |> Async.AwaitTask |> AsyncResult.liftAsync
        return parseJson content
    })
}
```

### 模式 3：使用 Result 傳遞資源所有權

```fsharp
type Resource = {
    Id: int
    Data: byte array
    mutable IsDisposed: bool
} with
    interface System.IDisposable with
        member this.Dispose() =
            if not this.IsDisposed then
                printfn "Disposing resource %d" this.Id
                this.IsDisposed <- true

let useResource resourceId = asyncResult {
    // 建立資源
    let resource = { Id = resourceId; Data = [|1uy;2uy|]; IsDisposed = false }
    
    // 使用資源
    try
        let! result = processResource resource
        return Ok (result, resource)  // 回傳資源的所有權
    with ex ->
        // 發生錯誤時立即清理
        (resource :> System.IDisposable).Dispose()
        return Error ex.Message
}
```

---

## 5.5 單元測試計算表達式

### 策略 1：測試純函數部分

```fsharp
// 將業務邏輯提取為純函數
module OrderLogic =
    let calculateDiscount subtotal couponCode =
        match couponCode with
        | Some "SAVE10" -> subtotal * 0.1
        | Some "SAVE20" -> subtotal * 0.2
        | _ -> 0.0
    
    let validateQuantity quantity =
        if quantity <= 0 then Error "Quantity must be positive"
        else Ok quantity

// 測試純函數
[<Tests>]
let tests =
    testList "OrderLogic tests" [
        testCase "Calculate 10% discount" <| fun () ->
            let discount = OrderLogic.calculateDiscount 100.0 (Some "SAVE10")
            Expect.equal discount 10.0 "Should be 10% discount"
        
        testCase "Invalid quantity" <| fun () ->
            let result = OrderLogic.validateQuantity -1
            Expect.isError result "Should be error"
    ]
```

### 策略 2：使用 Mock 測試效果組合

```fsharp
// 定義介面以便 Mock
type IDatabase =
    abstract GetUser: int -> Async<Result<User, string>>
    abstract UpdateUser: User -> Async<Result<unit, string>>

// 實際實作
let processUser (db: IDatabase) userId = asyncResult {
    let! user = db.GetUser userId
    let updatedUser = { user with LastLogin = DateTime.UtcNow }
    do! db.UpdateUser updatedUser
    return updatedUser
}

// 測試時使用 Mock
[<Tests>]
let asyncResultTests =
    testList "AsyncResult tests" [
        testCase "Process user successfully" <| fun () ->
            let mockDb = {
                new IDatabase with
                    member _.GetUser _ = async { return Ok { Id = 1; Name = "Test"; LastLogin = DateTime.MinValue } }
                    member _.UpdateUser user = async { 
                        Expect.isTrue (user.LastLogin > DateTime.MinValue) "LastLogin should be updated"
                        return Ok ()
                    }
            }
            
            let result = processUser mockDb 1 |> Async.RunSynchronously
            Expect.isOk result "Should succeed"
    ]
```

### 策略 3：測試錯誤路徑

```fsharp
[<Tests>]
let errorHandlingTests =
    testList "Error handling tests" [
        testCase "Handle database error" <| fun () ->
            let mockDb = {
                new IDatabase with
                    member _.GetUser _ = async { return Error "Database connection failed" }
                    member _.UpdateUser _ = async { return Ok () }
            }
            
            let result = processUser mockDb 1 |> Async.RunSynchronously
            match result with
            | Error msg -> Expect.equal msg "Database connection failed" "Should propagate error"
            | Ok _ -> failwith "Expected error"
        
        testCase "Handle update error" <| fun () ->
            let mockDb = {
                new IDatabase with
                    member _.GetUser _ = async { return Ok { Id = 1; Name = "Test"; LastLogin = DateTime.MinValue } }
                    member _.UpdateUser _ = async { return Error "Update failed" }
            }
            
            let result = processUser mockDb 1 |> Async.RunSynchronously
            Expect.isError result "Should fail on update"
    ]
```

### 策略 4：使用基於屬性的測試

```fsharp
open FsCheck

// 定義屬性：任何有效的折扣碼都應該產生非負折扣
let discountNonNegative property =
    Prop.forAll (Arb.from<string option>) (fun couponCode ->
        let discount = OrderLogic.calculateDiscount 100.0 couponCode
        discount >= 0.0
    )

// 執行屬性測試
[<Tests>]
let propertyTests =
    testList "Property tests" [
        testProperty "Discount should never be negative" discountNonNegative
    ]
```

---

## 5.6 設計決策：何時自定義 Builder

### 決策矩陣

| 場景 | 推薦方案 | 原因 |
|------|----------|------|
| 只需單一效果（Async、Option 等） | 內建或簡單自定義 | 足夠使用，無需複雜抽象 |
| 兩種效果組合（Async+Result） | 自定義組合 Builder | 常見組合，值得封裝 |
| 三種以上效果組合 | 考慮 FSharpPlus Transformer | 手動組合成本太高 |
| 需要通用抽象（如 Monad） | FSharpPlus | 避免重複實作 |
| 團隊規模小、新手多 | 簡單組合 Builder | 降低學習成本 |
| 大型專案、多人協作 | FSharpPlus + 標準模式 | 統一風格，提高可維護性 |

### 自定義 Builder 檢查清單

在自定義 Builder 之前，問自己：

- [ ] 這個效果組合在專案中會重複使用嗎？
- [ ] 團隊成員能理解這個抽象的開銷嗎？
- [ ] 是否有現成的解決方案（如 FSharpPlus）？
- [ ] 效能開銷是否可接受？
- [ ] 測試是否容易撰寫？

### 範例：何時不該自定義 Builder

```fsharp
// 反模式：為一次性操作自定義 Builder
let processOneTimeData data = asyncResult {
    // 只使用一次的組合
    let! processed = transformData data
    let! saved = saveToDb processed
    return saved
}

// 更好的做法：直接使用 async 和 Result 組合
let processOneTimeData data = async {
    match transformData data with
    | Error e -> return Error e
    | Ok processed ->
        let! saved = saveToDb processed
        return saved
}
```

---

## 5.7 實務案例：從混亂到清晰

### 案例：電子商務結帳流程重構

**原始程式碼（混亂版）**：

```fsharp
let checkout userId cartId couponCode =
    async {
        let! cart = db.GetCart cartId
        match cart with
        | None -> return Error "Cart not found"
        | Some c ->
            if c.UserId <> userId then
                return Error "Unauthorized"
            else
                let! products = 
                    c.Items
                    |> List.map (fun item -> db.GetProduct item.ProductId)
                    |> Async.Parallel
                
                let outOfStock = 
                    products 
                    |> Array.zip c.Items
                    |> Array.filter (fun (item, product) -> 
                        match product with
                        | None -> true
                        | Some p -> p.Stock < item.Quantity)
                
                if outOfStock.Length > 0 then
                    return Error "Out of stock"
                else
                    let subtotal = 
                        products 
                        |> Array.zip c.Items
                        |> Array.sumBy (fun (item, product) -> 
                            product.Value.Price * float item.Quantity)
                    
                    let discount = 
                        match couponCode with
                        | Some "SAVE10" -> subtotal * 0.1
                        | _ -> 0.0
                    
                    let total = subtotal - discount
                    
                    let! payment = payment.Process(userId, total)
                    match payment with
                    | Error e -> return Error e
                    | Ok _ ->
                        let! inventory = 
                            c.Items
                            |> List.map (fun item -> 
                                db.UpdateStock(item.ProductId, -item.Quantity))
                            |> Async.Parallel
                        
                        let order = { Id = Guid.NewGuid(); CartId = cartId; Total = total }
                        let! saved = db.SaveOrder order
                        return Ok order
    }
```

**重構後（清晰版）**：

```fsharp
module CheckoutLogic =
    // 1. 將驗證邏輯提取為純函數
    let validateCartOwnership cart userId =
        if cart.UserId <> userId then Error "Unauthorized"
        else Ok cart
    
    let checkStock items products =
        let stockIssues = 
            List.zip items products
            |> List.choose (fun (item, product) ->
                match product with
                | None -> Some (item.ProductId, "Product not found")
                | Some p when p.Stock < item.Quantity -> Some (item.ProductId, "Insufficient stock")
                | _ -> None)
        
        if List.isEmpty stockIssues then Ok ()
        else Error (sprintf "Stock issues: %A" stockIssues)
    
    let calculateTotal items products couponCode =
        let subtotal = 
            List.zip items products
            |> List.sumBy (fun (item, product) -> 
                product.Price * float item.Quantity)
        
        let discount = 
            match couponCode with
            | Some "SAVE10" -> subtotal * 0.1
            | Some "SAVE20" -> subtotal * 0.2
            | _ -> 0.0
        
        (subtotal - discount, discount)
    
    // 2. 使用計算表達式組合
    let checkout userId cartId couponCode = asyncResult {
        // 獲取購物車
        let! cart = db.GetCart cartId |> AsyncResult.liftAsync
        let! _ = validateCartOwnership cart userId |> AsyncResult.returnM
        
        // 獲取所有產品（並行）
        let! products = 
            cart.Items
            |> List.map (fun item -> 
                db.GetProduct item.ProductId |> AsyncResult.liftAsync)
            |> AsyncResult.parallel
        
        // 檢查庫存
        do! checkStock cart.Items products |> AsyncResult.returnM
        
        // 計算總價
        let total, discount = calculateTotal cart.Items products couponCode
        
        // 處理付款
        do! payment.Process(userId, total) |> AsyncResult.liftAsync
        
        // 更新庫存
        do! cart.Items
            |> List.map (fun item -> 
                db.UpdateStock(item.ProductId, -item.Quantity) 
                |> AsyncResult.liftAsync)
            |> AsyncResult.sequence
            |> AsyncResult.map ignore
        
        // 建立訂單
        let order = { Id = Guid.NewGuid(); CartId = cartId; Total = total }
        let! saved = db.SaveOrder order |> AsyncResult.liftAsync
        
        return saved
    }
```

**改進點**：
1. **關注點分離**：驗證邏輯、計算邏輯、效果執行分離
2. **可測試性**：每個純函數可以單獨測試
3. **可讀性**：計算表達式清楚展現了流程
4. **錯誤處理**：統一使用 asyncResult 處理錯誤
5. **並行優化**：使用 parallel 同時獲取多個產品

---

## 5.8 最佳實踐總結

### DO（應該做）

✅ **使用計算表達式簡化巢狀控制流**
```fsharp
// 好
let result = option {
    let! x = getX()
    let! y = getY()
    return x + y
}
```

✅ **將複雜邏輯提取為純函數**
```fsharp
// 好
let validateInput input = 
    if input > 0 then Ok input else Error "Invalid"

let process = asyncResult {
    let! valid = validateInput input |> AsyncResult.returnM
    // ...
}
```

✅ **使用適當的 Builder 名稱**
```fsharp
// 好：名稱清楚表達效果
let asyncResult = AsyncResultBuilder()
let readerAsync = ReaderAsyncBuilder()
```

✅ **為常見操作提供輔助函數**
```fsharp
// 好
module AsyncResult =
    let liftAsync asyncOp = async { 
        let! x = asyncOp 
        return Ok x 
    }
```

### DON'T（不應該做）

❌ **濫用計算表達式**
```fsharp
// 不好：簡單的運算不需要計算表達式
let add x y = option {
    return x + y  // 太誇張了
}

// 好：直接運算
let add x y = x + y
```

❌ **在計算表達式中執行副作用**
```fsharp
// 不好：副作用隱藏在計算表達式中
let process = asyncResult {
    let! data = fetchData()
    Console.WriteLine("Data fetched")  // 副作用！
    return data
}

// 好：明確的日誌效果
let process = asyncResult {
    let! data = fetchData()
    do! log "Data fetched"  // 使用日誌 builder
    return data
}
```

❌ **過深的嵌套**
```fsharp
// 不好：過度使用 let!
let complex = asyncResult {
    let! a = getA()
    let! b = getB(a)
    let! c = getC(b)
    let! d = getD(c)
    let! e = getE(d)
    // ... 10 層之後難以理解
    return e
}

// 好：將相關操作分組
let complex = asyncResult {
    let! a = getA()
    let! b = getB(a)
    let! (c, d) = asyncResult {
        let! c = getC(b)
        let! d = getD(c)
        return (c, d)
    }
    let! e = getE(d)
    return e
}
```

❌ **忽略效能影響**
```fsharp
// 不好：在迴圈中重複包裝
for i in 1..10000 do
    let! result = asyncResult { return i * 2 }  // 每次迭代都有開銷
    // ...

// 好：批量處理
let! results = 
    [1..10000]
    |> List.map (fun i -> async { return i * 2 })
    |> Async.Parallel
    |> AsyncResult.liftAsync
```

---

## 5.9 實作練習：完整的購物車系統重構

### 目標

重構一個現有的購物車系統，應用本課學到的設計模式。

### 原始程式碼（需要重構）

```fsharp
// 現有程式碼：充滿嵌套和重複邏輯
let placeOrder userId items shippingAddress = 
    async {
        // 驗證使用者
        let! user = db.GetUser(userId)
        match user with
        | None -> return Error "User not found"
        | Some u ->
            if not u.IsActive then 
                return Error "User inactive"
            else
                // 驗證產品和庫存
                let mutable errors = []
                let mutable validItems = []
                for (productId, quantity) in items do
                    let! product = db.GetProduct(productId)
                    match product with
                    | None -> 
                        errors <- (sprintf "Product %s not found" productId) :: errors
                    | Some p ->
                        if p.Stock < quantity then
                            errors <- (sprintf "Insufficient stock for %s" productId) :: errors
                        else
                            validItems <- (p, quantity) :: validItems
                
                if errors.Length > 0 then
                    return Error (String.concat "; " errors)
                else
                    // 計算總價
                    let subtotal = validItems |> List.sumBy (fun (p, q) -> p.Price * float q)
                    let shipping = 
                        match shippingAddress.Country with
                        | "TW" -> 100.0
                        | "US" -> 500.0
                        | _ -> 0.0
                    
                    if shipping = 0.0 then
                        return Error "Shipping not available"
                    else
                        let total = subtotal + shipping
                        
                        // 處理付款
                        let! payment = paymentService.Process(userId, total)
                        match payment with
                        | Error e -> return Error e
                        | Ok _ ->
                            // 更新庫存
                            for (product, quantity) in validItems do
                                do! db.UpdateStock(product.Id, product.Stock - quantity)
                            
                            // 建立訂單
                            let order = {
                                Id = Guid.NewGuid()
                                UserId = userId
                                Items = validItems |> List.map (fun (p,q) -> p.Id, q)
                                Total = total
                                Status = "Placed"
                            }
                            
                            let! saved = db.SaveOrder(order)
                            return Ok saved
    }
```

### 重構任務

請使用本課學到的模式重構這個函數：

1. **提取純函數**：驗證、計算等邏輯
2. **使用組合 Builder**：asyncResult 或自定義 builder
3. **並行處理**：產品驗證應該並行執行
4. **錯誤收集**：使用 Validation 模式收集所有錯誤
5. **資源管理**：確保資源正確清理

### 提示

```fsharp
// 1. 定義錯誤型別
type OrderError =
    | UserNotFound
    | UserInactive
    | ProductNotFound of string
    | InsufficientStock of string * int
    | ShippingNotAvailable of string
    | PaymentFailed of string

// 2. 提取驗證邏輯
module Validators =
    let validateUser user = 
        match user with
        | None -> Error UserNotFound
        | Some u when not u.IsActive -> Error UserInactive
        | Some u -> Ok u
    
    let validateProduct (productId, quantity) = 
        // 回傳 Validation<Product * int, OrderError>
    
    let validateShipping country = 
        // 回傳 Result<float, OrderError>

// 3. 使用 asyncResult 組合
let placeOrder userId items shippingAddress = asyncResult {
    let! user = db.GetUser(userId) |> AsyncResult.liftAsync
    let! validUser = Validators.validateUser user |> AsyncResult.returnM
    
    // 並行驗證所有產品
    let! validItems = 
        items
        |> List.map Validators.validateProduct
        |> Validation.sequence  // 收集所有錯誤或成功
        |> AsyncResult.returnM
    
    let subtotal = calculateSubtotal validItems
    
    let! shipping = Validators.validateShipping shippingAddress.Country 
                    |> AsyncResult.returnM
    
    let total = subtotal + shipping
    
    do! paymentService.Process(userId, total) |> AsyncResult.liftAsync
    
    // 批次更新庫存
    do! validItems
        |> List.map (fun (p, q) -> db.UpdateStock(p.Id, p.Stock - q))
        |> AsyncResult.sequence
        |> AsyncResult.map ignore
    
    let order = createOrder userId validItems total
    let! saved = db.SaveOrder(order) |> AsyncResult.liftAsync
    
    return saved
}
```

---

## 本課總結

### 核心要點

1. **模式識別**：學會將命令式程式碼重構為計算表達式
2. **效能考量**：理解計算表達式的開銷，避免在熱路徑濫用
3. **資源管理**：正確使用 `use`、`try/finally` 管理資源
4. **測試策略**：分離純函數和效果，使用 Mock 測試組合邏輯
5. **設計決策**：知道何時該自定義 builder，何時該使用現成方案

### 最佳實踐清單

- [ ] 將業務邏輯提取為純函數
- [ ] 使用適當的 builder 名稱
- [ ] 提供輔助函數提升易用性
- [ ] 避免過度抽象和嵌套
- [ ] 注意效能開銷
- [ ] 正確處理資源清理
- [ ] 撰寫可測試的程式碼
- [ ] 考慮團隊的學習曲線

### 下一課預告

第 6 課我們將進入**FSharpPlus 入門**：
- FSharpPlus 的核心概念（類型類、Functor、Applicative、Monad）
- 從自定義 builder 到通用的 `monad { }`
- 理解 FSharpPlus 解決的核心問題
- 實戰：用 FSharpPlus 重構本課的購物車系統

---

## 練習題解答提示

1. **提取純函數練習**：
   - 將 `validateUser`、`validateProduct`、`calculateTotal` 等函數提取出來
   - 確保它們沒有副作用

2. **並行處理練習**：
   - 使用 `Async.Parallel` 或 `AsyncResult.parallel` 並行驗證產品

3. **錯誤收集練習**：
   - 使用 `Validation` 模式收集所有驗證錯誤

4. **資源管理練習**：
   - 確保資料庫連線在 `use` 區塊中正確關閉

5. **測試撰寫練習**：
   - 為每個純函數撰寫單元測試
   - 使用 Mock 測試 asyncResult 組合邏輯

---

*下一課：第 6 課 - FSharpPlus 入門*

# 第 6 課：FSharpPlus 入門

## 6.1 我們為什麼需要 FSharpPlus？

在前五課中，我們學會了：
- 自定義各種計算表達式（`option`、`result`、`asyncResult`、`reader`、`state` 等）
- 處理多種效果的組合
- 設計模式和最佳實踐

但你可能已經注意到一個問題：**我們一直在重複造輪子**。

### 重複的樣板程式碼

```fsharp
// 每個專案都要寫一次
type AsyncResultBuilder() =
    member _.Bind(m, f) = async {
        let! result = m
        match result with
        | Ok x -> return! f x
        | Error e -> return Error e
    }
    member _.Return(x) = async { return Ok x }
    // ... 還有很多方法

let asyncResult = AsyncResultBuilder()
```

如果我們還需要：
- `AsyncOption`
- `ReaderAsyncResult`
- `StateResult`
- `ReaderStateAsyncResult`（！）

手寫這些組合會變得非常痛苦。這就是 **FSharpPlus** 要解決的問題。

### FSharpPlus 的承諾

FSharpPlus 提供：
1. **通用的抽象**：Functor、Applicative、Monad、Monoid 等類型類
2. **統一的計算表達式**：`monad { }` 可以適用於任何 Monad
3. **Monad Transformer**：優雅地組合多種效果
4. **標準函數庫**：`traverse`、`sequence`、`mapM` 等，適用於任何可遍歷的結構

---

## 6.2 FSharpPlus 安裝與基本使用

### 安裝

```xml
<!-- Paket.dependencies -->
nuget FSharpPlus
```

```bash
# 或使用 dotnet CLI
dotnet add package FSharpPlus
```

### 基本導入

```fsharp
// 完整導入
open FSharpPlus

// 或只導入需要的模組
open FSharpPlus
open FSharpPlus.Data  // Monad Transformer
open FSharpPlus.Operators  // 運算子重載
```

### 第一個範例：通用的 map

```fsharp
open FSharpPlus

// map 可以作用於任何 Functor
let doubleList = [1;2;3] |> map ((*) 2)  // [2;4;6]
let doubleOption = Some 5 |> map ((*) 2)  // Some 10
let doubleAsync = async { return 5 } |> map ((*) 2)  // Async<int>
```

**關鍵洞察**：在沒有 FSharpPlus 的情況下，我們需要為每個型別寫不同的 map：
- `List.map` for lists
- `Option.map` for options
- `Async.map` for async

FSharpPlus 的 `map` 函數是**多態的**，適用於任何實現了 `Functor` 的型別。

---

## 6.3 核心概念：類型類（Typeclass）

### 什麼是類型類？

類型類是一種**臨床多態**（ad-hoc polymorphism）的形式。它定義了一組行為，任何型別都可以實現這些行為。

```fsharp
// 在 FSharpPlus 中，類型類是以靜態解析的型別參數（SRTP）實現的
// 你不會直接看到 trait 或 interface，而是通過函數簽名體現

// Functor 類型類：定義了 map 操作
// 任何型別 F<'T>，如果有一個 map 函數，就是 Functor

// Applicative 類型類：定義了 pure 和 apply
// 任何型別 F<'T>，如果有 pure 和 apply，就是 Applicative

// Monad 類型類：定義了 bind 和 return
// 任何型別 F<'T>，如果有 bind 和 return，就是 Monad
```

### Functor：最簡單的抽象

```fsharp
open FSharpPlus

// map 簽名：('a -> 'b) -> 'f<'a> -> 'f<'b>
// 這適用於任何 Functor

// 範例：對 Option 使用 map
let opt = Some 5
let result1 = map ((+) 1) opt  // Some 6

// 範例：對 List 使用 map
let list = [1;2;3]
let result2 = map ((+) 1) list  // [2;3;4]

// 範例：對 Result 使用 map
let res = Ok 5
let result3 = map ((+) 1) res  // Ok 6

// 甚至可以用中綴運算符 <!>（是 map 的別名）
let result4 = ((+) 1) <!> opt  // Some 6
```

### Applicative：函數也是容器

```fsharp
open FSharpPlus

// Applicative 讓你可以將函數放在容器中，然後應用到容器中的值

// pure：將值放入容器
let pureValue = pure 5  // 根據上下文推斷型別

// apply (<*>)：將容器中的函數應用到容器中的值
let add = (+) <!> Some 5  // Some (fun x -> 5 + x)
let result = add <*> Some 3  // Some 8

// 更常見的用法：多參數函數
let add3 x y z = x + y + z
let result2 = add3 <!> Some 1 <*> Some 2 <*> Some 3  // Some 6

// 用於 List 的 Applicative
let add3' = add3 <!> [1;2] <*> [10;20] <*> [100]  
// 結果：[111; 121; 112; 122]  （所有組合）
```

### Monad：串接操作

```fsharp
open FSharpPlus

// Monad 提供了 bind（>>=）和 return

// 使用 >>= 運算符
let divide x y = if y = 0 then None else Some (x / y)

let result = Some 10 >>= (fun x -> divide x 2)  // Some 5
let result2 = Some 10 >>= (fun x -> divide x 0)  // None

// 使用 monad 計算表達式
let result3 = monad {
    let! x = Some 10
    let! y = divide x 2
    let! z = divide y 1
    return z
}  // Some 5
```

---

## 6.4 從自定義 Builder 到通用的 `monad { }`

### 回顧：我們的自定義 builder

```fsharp
// 我們在第 2 課寫的 option builder
type OptionBuilder() =
    member _.Bind(m, f) = Option.bind f m
    member _.Return(x) = Some x
    member _.Zero() = None

let option = OptionBuilder()

// 使用
let result = option {
    let! x = Some 5
    let! y = Some 10
    return x + y
}
```

### FSharpPlus 的 monad builder

```fsharp
open FSharpPlus

// monad builder 可以適用於任何 Monad
let result1 = monad {
    let! x = Some 5
    let! y = Some 10
    return x + y
}  // Some 15

let result2 = monad {
    let! x = [1;2;3]
    let! y = [10;20]
    return x + y
}  // [11;21;12;22;13;23]

let result3 = monad {
    let! x = async { return 5 }
    let! y = async { return 10 }
    return x + y
}  // Async<int>
```

**關鍵點**：
- 同一個 `monad { }` 語法適用於所有 Monad
- 不需要為每個 Monad 寫一個 builder
- 編譯器會根據上下文推斷使用哪個 Monad 實例

### 原理：FSharpPlus 如何做到？

FSharpPlus 使用**靜態解析的型別參數**（SRTP）來實現多態：

```fsharp
// 簡化的實現（概念）
type Monad =
    static member inline Bind (m, f, _impl: Default1) = 
        (^M: (member Bind: (^T -> ^R) -> ^R) (m, f))
    static member inline Bind (m: option<_>, f, _impl: Default2) = 
        Option.bind f m
    static member inline Bind (m: list<_>, f, _impl: Default2) = 
        List.collect f m
    // ... 更多實例

let inline bind m f = 
    ((^M or ^R) : (static member Bind: _*_*_ -> _) (m, f, ()))
```

當你寫 `monad { }` 時，編譯器會：
1. 分析表達式中的型別
2. 找到對應的 `Bind` 和 `Return` 實例
3. 生成對應的程式碼

---

## 6.5 FSharpPlus 的核心模組

### FSharpPlus 命名空間

| 模組 | 用途 | 範例 |
|------|------|------|
| `FSharpPlus` | 核心類型類和函數 | `map`、`pure`、`apply`、`bind`、`monad { }` |
| `FSharpPlus.Data` | Monad Transformer | `OptionT`、`EitherT`、`ReaderT`、`StateT` |
| `FSharpPlus.Operators` | 中綴運算符 | `<!>`、`<*>`、`>>=`、`>=>` |
| `FSharpPlus.Lens` | Lens（函數式引用） | `_1`、`_2`、`over`、`set`、`view` |
| `FSharpPlus.Control` | 進階控制結構 | 用於自定義類型類實例 |

### 常用函數

```fsharp
open FSharpPlus

// map (<!>)：將函數應用於容器內的值
let doubled = map ((*) 2) [1;2;3]  // [2;4;6]

// apply (<*>)：將容器中的函數應用於容器中的值
let add = (+) <!> Some 5  // Some (fun x -> 5 + x)
let result = add <*> Some 3  // Some 8

// bind (>>=)：串接 Monad 操作
let safeDiv x y = if y = 0 then None else Some (x / y)
let result2 = Some 10 >>= (fun x -> safeDiv x 2)  // Some 5

// fold：折疊
let sum = fold (+) 0 [1;2;3]  // 6

// traverse：遍歷並收集結果
let parseNumbers strings = 
    traverse (fun s -> 
        match System.Int32.TryParse s with
        | true, n -> Some n
        | _ -> None) strings
// parseNumbers ["1";"2";"abc"] = None
// parseNumbers ["1";"2";"3"] = Some [1;2;3]

// sequence：交換內外層容器
let sequenceExample = sequence [Some 1; Some 2; Some 3]  // Some [1;2;3]
let sequenceExample2 = sequence [Some 1; None; Some 3]  // None
```

### 常用運算符

| 運算符 | 名稱 | 作用 | 範例 |
|--------|------|------|------|
| `<!>` | map | 函數映射 | `(+) 1 <!> Some 5` |
| `<*>` | apply | 應用函數 | `Some (+) <*> Some 5 <*> Some 3` |
| `>>=` | bind | Monad 綁定 | `Some 5 >>= fun x -> Some (x+1)` |
| `>=>` | Kleisli composition | 組合 Monad 函數 | `f >=> g` |
| `<<` | compose | 函數組合 | `(f << g) x` |
| `|>` | pipe | 管道運算 | `x |> f` |

---

## 6.6 實戰：用 FSharpPlus 重構第 4 課的訂單系統

### 原始版本（自定義 asyncResult）

```fsharp
// 第 4 課的自定義 builder
let placeOrder userId productId quantity = asyncResult {
    let! user = validateUser userId |> AsyncResult.returnM
    let! product = validateProduct productId |> AsyncResult.returnM
    let! newStock = checkStock product quantity |> AsyncResult.returnM
    
    let total = product.Price * float quantity
    let! paymentMsg = processPayment user total
    do! updateInventory productId quantity
    let order = createOrder userId productId quantity total
    do! sendConfirmationEmail user order
    
    return (order, paymentMsg)
}
```

### FSharpPlus 版本（使用 monad）

```fsharp
open FSharpPlus
open FSharpPlus.Data

// 定義我們的組合型別
type AsyncResult<'a> = Async<Result<'a, string>>

// 為 AsyncResult 實現 Monad 實例（FSharpPlus 可能已提供）
// 如果沒有，我們可以定義：
module AsyncResult =
    let map f m = async {
        let! result = m
        return Result.map f result
    }
    
    let bind f m = async {
        let! result = m
        match result with
        | Ok x -> return! f x
        | Error e -> return Error e
    }
    
    let return' x = async { return Ok x }
    
    let apply f m = async {
        let! f' = f
        let! m' = m
        match f', m' with
        | Ok f, Ok x -> return Ok (f x)
        | Error e, _ -> return Error e
        | _, Error e -> return Error e
    }

// 現在可以使用 monad
let placeOrder userId productId quantity = monad {
    let! user = validateUser userId |> AsyncResult.return'
    let! product = validateProduct productId |> AsyncResult.return'
    let! _ = checkStock product quantity |> AsyncResult.return'
    
    let total = product.Price * float quantity
    let! paymentMsg = processPayment user total
    do! updateInventory productId quantity
    let order = createOrder userId productId quantity total
    do! sendConfirmationEmail user order
    
    return (order, paymentMsg)
}
```

### 改進：使用 Traverse

```fsharp
// 批量訂單處理
let placeBulkOrder userId items = monad {
    // 使用 traverse 同時驗證所有產品
    let! products = 
        items
        |> List.map (fun (productId, quantity) -> monad {
            let! product = validateProduct productId |> AsyncResult.return'
            let! _ = checkStock product quantity |> AsyncResult.return'
            return (product, quantity)
        })
        |> sequence  // 將 List<AsyncResult<_>> 轉為 AsyncResult<List<_>>
    
    let total = products |> List.sumBy (fun (p, q) -> p.Price * float q)
    
    let! paymentMsg = processPayment userId total
    do! products |> List.map (fun (p, q) -> updateInventory p.Id q) |> sequence |> map ignore
    let order = createBulkOrder userId products total
    do! sendConfirmationEmail userId order
    
    return (order, paymentMsg)
}
```

---

## 6.7 理解 FSharpPlus 的錯誤訊息

FSharpPlus 最大的挑戰之一是錯誤訊息。讓我們看看常見的錯誤和解決方法。

### 錯誤 1：Ambiguous type variable

```fsharp
// 錯誤範例
let ambiguous = monad {
    let! x = Some 5
    return x + 1
}
// 錯誤：Ambiguous type variable 'Monad' ...
```

**原因**：編譯器無法確定要使用哪個 Monad 實例（`option`、`list` 等）。

**解決方法**：添加型別註解

```fsharp
// 解決方案 1：在變數上註解
let ambiguous: option<int> = monad {
    let! x = Some 5
    return x + 1
}

// 解決方案 2：在整個表達式上註解
let ambiguous = monad {
    let! x = Some 5
    return x + 1
} : option<int>
```

### 錯誤 2：Missing method or overload

```fsharp
// 錯誤範例
let customType = monad {
    let! x = MyType(5)
    return x + 1
}
// 錯誤：No overloads match for method 'Bind' ...
```

**原因**：`MyType` 沒有實現 `Bind` 方法。

**解決方法**：為自定義型別實作 Monad 實例

```fsharp
type MyType<'a> = MyType of 'a

module MyType =
    let map f (MyType x) = MyType (f x)
    let bind f (MyType x) = f x
    let return' x = MyType x

// 註冊到 FSharpPlus（進階）
type MyType with
    static member inline Map (x, f) = MyType.map f x
    static member inline Return x = MyType.return' x
    static member inline Bind (x, f) = MyType.bind f x
```

### 錯誤 3：Value restriction

```fsharp
// 錯誤範例
let result = map ((+) 1) [1;2;3]
// 可能出現值限制錯誤
```

**解決方法**：添加型別註解或使函數通用

```fsharp
// 解決方案 1：添加型別註解
let result: int list = map ((+) 1) [1;2;3]

// 解決方案 2：定義為函數
let result() = map ((+) 1) [1;2;3]
```

---

## 6.8 實作練習：重構 Validation 範例

### 目標

使用 FSharpPlus 重構第 3 課的 `Validation` 範例，利用 FSharpPlus 的 `Applicative` 和 `traverse`。

### 原始程式碼

```fsharp
type Validation<'a, 'err> = 
    | Success of 'a
    | Failure of 'err list

module Validation =
    let map f = function
        | Success x -> Success (f x)
        | Failure e -> Failure e
    
    let apply fVal xVal =
        match fVal, xVal with
        | Success f, Success x -> Success (f x)
        | Failure e1, Failure e2 -> Failure (e1 @ e2)
        | Failure e, _ -> Failure e
        | _, Failure e -> Failure e
    
    let return' x = Success x
    let fail err = Failure [err]

type ValidationBuilder() =
    member _.Bind(m, f) = 
        match m with
        | Success x -> f x
        | Failure e -> Failure e
    
    member _.Return(x) = Validation.return' x
    member _.MergeSources(m1, m2) = Validation.apply (Validation.map (fun x y -> (x, y)) m1) m2

let validation = ValidationBuilder()

// 使用
let validateUsername name =
    if String.length name >= 3 then Validation.return' name
    else Validation.fail "Username too short"

let validateEmail email =
    if email.Contains "@" then Validation.return' email
    else Validation.fail "Invalid email"

let validateUser name email = validation {
    let! validName = validateUsername name
    and! validEmail = validateEmail email
    return { Name = validName; Email = validEmail }
}
```

### FSharpPlus 重構版本

```fsharp
open FSharpPlus

// 使用 FSharpPlus 的 Validation（如果可用）
// 或定義我們自己的並註冊到 FSharpPlus

// 定義 Validation 型別
type Validation<'err, 'a> = 
    | Success of 'a
    | Failure of 'err list

// 為 Validation 註冊 Functor、Applicative、Monad 實例
module Validation =
    let map f = function
        | Success x -> Success (f x)
        | Failure e -> Failure e
    
    let pure' x = Success x
    
    let apply fVal xVal =
        match fVal, xVal with
        | Success f, Success x -> Success (f x)
        | Failure e1, Failure e2 -> Failure (e1 @ e2)
        | Failure e, _ -> Failure e
        | _, Failure e -> Failure e
    
    let bind f = function
        | Success x -> f x
        | Failure e -> Failure e

// 註冊到 FSharpPlus（使用擴充方法）
type Validation<'err, 'a> with
    static member inline Map (x, f) = Validation.map f x
    static member inline Return x = Validation.pure' x
    static member inline Apply (f, x) = Validation.apply f x
    static member inline Bind (x, f) = Validation.bind f x

// 現在可以使用 FSharpPlus 的函數和計算表達式
let validateUsername name =
    if String.length name >= 3 then Success name
    else Failure ["Username too short"]

let validateEmail email =
    if email.Contains "@" then Success email
    else Failure ["Invalid email"]

// 使用 Applicative 風格
let validateUser name email = 
    (fun n e -> { Name = n; Email = e })
    <!> validateUsername name
    <*> validateEmail email

// 或使用 monad 計算表達式（但 Validation 通常是 Applicative，不是 Monad）
// 對於錯誤累積，我們更喜歡 Applicative

// 使用 traverse 驗證列表
let validateUsers users =
    traverse (fun (name, email) -> 
        (fun n e -> { Name = n; Email = e })
        <!> validateUsername name
        <*> validateEmail email) users

// 測試
let result1 = validateUser "al" "test@test.com"  // Failure ["Username too short"]
let result2 = validateUser "alice" "invalid"     // Failure ["Invalid email"]
let result3 = validateUser "bob" "bob@test.com"  // Success { Name = "bob"; Email = "bob@test.com" }
```

---

## 6.9 常見陷阱與解決方案

### 陷阱 1：過度使用 monad

```fsharp
// 不推薦：簡單操作也用 monad
let add x y = monad {
    let! a = x
    let! b = y
    return a + b
}

// 推薦：直接使用運算符
let add x y = lift2 (+) x y
// 或
let add x y = (+) <!> x <*> y
```

### 陷阱 2：忘記 type annotation

```fsharp
// 可能編譯失敗
let ambiguous = map ((+) 1) [1;2;3]

// 添加註解
let clear: int list = map ((+) 1) [1;2;3]
```

### 陷阱 3：混淆 Functor 和 Monad

```fsharp
// 需要效果時使用 map（不能控制流程）
let result = map (fun x -> x + 1) (Some 5)  // Some 6

// 需要控制流程時使用 bind
let safeDivide x y = 
    if y = 0 then None else Some (x / y)

let result2 = Some 10 >>= safeDivide 2  // Some 5
```

---

## 本課總結

### 你學到了什麼

1. **為什麼需要 FSharpPlus**：避免重複造輪子，提供統一的抽象
2. **類型類概念**：Functor、Applicative、Monad 等抽象
3. **通用的 monad { }**：一個 builder 適用於所有 Monad
4. **核心模組**：FSharpPlus、FSharpPlus.Data、FSharpPlus.Operators
5. **實戰重構**：用 FSharpPlus 重構之前的範例
6. **錯誤處理**：理解常見錯誤訊息和解決方法

### FSharpPlus vs 自定義 Builder

| 維度 | 自定義 Builder | FSharpPlus |
|------|---------------|------------|
| 學習曲線 | 低 | 中高 |
| 程式碼量 | 每個效果組合都要寫 | 一次定義，到處使用 |
| 類型安全 | 高 | 更高（類型類保證行為） |
| 效能 | 可預測 | 稍有開銷（SRTP 解析） |
| 錯誤訊息 | 清晰 | 可能複雜 |
| 團隊接受度 | 高（容易理解） | 需學習類型類概念 |

### 何時使用 FSharpPlus

✅ **適合**：
- 大型專案，多種效果組合
- 團隊有函數式編程經驗
- 需要高度可組合的程式碼
- 願意投資學習類型類概念

❌ **不適合**：
- 小型專案或原型
- 團隊成員對函數式不熟悉
- 效能極度敏感的場景
- 不需要通用抽象

### 下一課預告

第 7 課我們將深入 **Monad Transformer**：
- 什麼是 Monad Transformer
- 如何使用 `OptionT`、`EitherT`、`ReaderT`
- Transformer 堆疊與效果組合
- 實戰：用 Transformer 重構複雜的業務邏輯

---

## 練習題

1. **將第 3 課的 State 範例改為使用 FSharpPlus**

2. **實現一個 `ReaderAsyncResult` 組合，使用 FSharpPlus 的 Transformer**

3. **使用 `traverse` 和 `sequence` 重構第 4 課的批量訂單處理**

4. **為自定義型別實現 Functor 和 Applicative 實例**

5. **解釋以下程式碼的型別和行為**：
   ```fsharp
   let result = ( (+) ) <!> [1;2] <*> [10;20] <*> [100]
   ```

---

*下一課：第 7 課 - Monad Transformer 與效果堆疊*

# 第 7 課：Monad Transformer 與效果堆疊

## 7.1 回顧與問題重述

在前六課中，我們學會了：
- **第 1-5 課**：自定義各種計算表達式處理單一和組合效果
- **第 6 課**：FSharpPlus 的基礎概念和類型類

但我們仍然面臨一個問題：**當效果越來越多時，手動組合變得極其複雜**。

### 問題：三種效果的疊加

假設我們需要一個函數，它需要：
1. 讀取設定（`Reader`）
2. 可能失敗（`Result`）
3. 非同步執行（`Async`）

在沒有 Transformer 的情況下，我們需要手動處理 `Reader<Async<Result<'a, 'e>>>`：

```fsharp
// 沒有 Transformer 的手動組合
let complexOperation config input = async {
    // 從 Reader 環境中取值
    let timeout = config.Timeout
    
    // 執行非同步操作
    let! result = asyncOperation input timeout
    
    match result with
    | Ok data -> 
        // 繼續處理
        let! processed = processData data
        return Ok processed
    | Error e -> 
        return Error e
}
```

如果我們需要組合多個這樣的函數，嵌套會變得更深。這就是 **Monad Transformer** 要解決的問題。

---

## 7.2 什麼是 Monad Transformer？

### 核心概念

Monad Transformer 是一種**組合 Monad 的方式**，它允許我們將多種效果疊加在一起，同時保持每個效果的獨立性。

```fsharp
// 基本 Monad
type Option<'a> = Some of 'a | None
type Result<'a, 'e> = Ok of 'a | Error of 'e
type Async<'a> = ...

// Monad Transformer：在現有 Monad 上"添加"新效果
type OptionT<'M, 'a> = OptionT of 'M<option<'a>>
type EitherT<'M, 'a, 'e> = EitherT of 'M<Result<'a, 'e>>
type ReaderT<'M, 'env, 'a> = ReaderT of 'env -> 'M<'a>
```

### 為什麼需要 Transformer？

假設我們想要 `Async<Option<'a>>`（非同步操作可能沒有結果）：

```fsharp
// 不使用 Transformer：需要手動處理嵌套
let processData data = async {
    let! opt1 = fetchData1 data
    match opt1 with
    | None -> return None
    | Some x ->
        let! opt2 = fetchData2 x
        match opt2 with
        | None -> return None
        | Some y ->
            return Some y
}

// 使用 OptionT：優雅地處理
let processData data = monad {
    let! x = OptionT (fetchData1 data)
    let! y = OptionT (fetchData2 x)
    return y
} |> OptionT.run  // 回傳 Async<option<'a>>
```

---

## 7.3 FSharpPlus.Data 中的 Transformer

FSharpPlus 提供了多種常見的 Monad Transformer：

| Transformer | 效果 | 底層型別 | 用途 |
|-------------|------|----------|------|
| `OptionT<'M, 'a>` | 可選值 | `'M<option<'a>>` | 在任意 Monad 中添加 `Option` |
| `EitherT<'M, 'a, 'e>` | 錯誤處理 | `'M<Result<'a, 'e>>` | 在任意 Monad 中添加 `Result` |
| `ReaderT<'M, 'env, 'a>` | 依賴注入 | `'env -> 'M<'a>` | 在任意 Monad 中添加 `Reader` |
| `StateT<'M, 's, 'a>` | 狀態管理 | `'s -> 'M<'a * 's>` | 在任意 Monad 中添加 `State` |
| `WriterT<'M, 'w, 'a>` | 日誌記錄 | `'M<'a * 'w>` | 在任意 Monad 中添加 `Writer` |
| `ContT<'M, 'a>` | 延續 | `('a -> 'M<'r>) -> 'M<'r>` | 在任意 Monad 中添加 `Cont` |

### 基本使用模式

```fsharp
open FSharpPlus
open FSharpPlus.Data

// 1. 建立 Transformer
let transformer = OptionT (Some 5)  // OptionT<option<int>>，但通常底層是其他 Monad

// 2. 在 monad 中使用
let result = monad {
    let! x = OptionT (Some 5)
    let! y = OptionT (Some 10)
    return x + y
}

// 3. 執行 Transformer（unwarp）
let final = OptionT.run result  // 回傳底層 Monad（這裡是 option<int>）
```

---

## 7.4 OptionT：為任意 Monad 添加可選性

### OptionT 的定義

```fsharp
// OptionT 包裝了一個底層 Monad，該 Monad 包含一個 option
type OptionT<'M, 'a> = OptionT of 'M<option<'a>>

module OptionT =
    // 運行 OptionT，得到底層 Monad
    let run (OptionT m) = m
    
    // 將底層 Monad 中的 option 提升為 OptionT
    let lift m = OptionT (map Some m)
    
    // 從純值創建 OptionT
    let return' x = OptionT (pure (Some x))
    
    // OptionT 的 bind 實現
    let bind f m = OptionT (
        run m >>= function
        | Some x -> run (f x)
        | None -> pure None
    )
```

### 實戰範例：非同步資料查詢

```fsharp
open FSharpPlus
open FSharpPlus.Data

// 模擬資料庫查詢（回傳 Async<option<'a>>）
let findUser id = async {
    do! Async.Sleep 100
    if id = 1 then 
        return Some {| Id = 1; Name = "Alice"; Age = 30 |}
    else 
        return None
}

let findOrders userId = async {
    do! Async.Sleep 100
    if userId = 1 then
        return Some [ {| Id = 101; Amount = 100.0 |}; {| Id = 102; Amount = 200.0 |} ]
    else
        return None
}

let findPayments orderId = async {
    do! Async.Sleep 100
    if orderId = 101 then
        return Some {| Id = 1; OrderId = 101; Amount = 100.0; Status = "Completed" |}
    else
        return None
}

// 使用 OptionT 組合
let getUserOrderPayment userId orderId = monad {
    // 將 Async<option<'a>> 提升到 OptionT
    let! user = OptionT (findUser userId)
    let! orders = OptionT (findOrders user.Id)
    
    // 在 orders 列表中查找特定訂單
    let! order = 
        orders 
        |> List.tryFind (fun o -> o.Id = orderId)
        |> OptionT.lift  // 將 option 提升到 OptionT
    
    let! payment = OptionT (findPayments order.Id)
    
    return {| User = user; Order = order; Payment = payment |}
}

// 執行
let result = 
    getUserOrderPayment 1 101
    |> OptionT.run  // Async<option<_>>
    |> Async.RunSynchronously

match result with
| Some data -> printfn "Found: %A" data
| None -> printfn "Not found"
```

### OptionT 的優勢

```fsharp
// 沒有 OptionT：需要手動處理每個 None
let withoutOptionT userId orderId = async {
    let! userOpt = findUser userId
    match userOpt with
    | None -> return None
    | Some user ->
        let! ordersOpt = findOrders user.Id
        match ordersOpt with
        | None -> return None
        | Some orders ->
            let order = orders |> List.tryFind (fun o -> o.Id = orderId)
            match order with
            | None -> return None
            | Some o ->
                let! paymentOpt = findPayments o.Id
                match paymentOpt with
                | None -> return None
                | Some payment ->
                    return Some {| User = user; Order = o; Payment = payment |}
}

// 有 OptionT：直線程式碼
let withOptionT userId orderId = monad {
    let! user = OptionT (findUser userId)
    let! orders = OptionT (findOrders user.Id)
    let! order = OptionT.lift (orders |> List.tryFind (fun o -> o.Id = orderId))
    let! payment = OptionT (findPayments order.Id)
    return {| User = user; Order = order; Payment = payment |}
}
```

---

## 7.5 EitherT：為任意 Monad 添加錯誤處理

### EitherT 的定義

```fsharp
// EitherT 包裝了底層 Monad，該 Monad 包含一個 Result
type EitherT<'M, 'a, 'e> = EitherT of 'M<Result<'a, 'e>>

module EitherT =
    let run (EitherT m) = m
    
    // 將底層 Monad 中的 Result 提升為 EitherT
    let lift m = EitherT (map Ok m)
    
    // 從純值創建 EitherT
    let return' x = EitherT (pure (Ok x))
    
    // 創建錯誤
    let left e = EitherT (pure (Error e))
    
    // EitherT 的 bind 實現
    let bind f m = EitherT (
        run m >>= function
        | Ok x -> run (f x)
        | Error e -> pure (Error e)
    )
```

### 實戰範例：非同步 API 呼叫

```fsharp
open FSharpPlus
open FSharpPlus.Data

// 定義錯誤型別
type ApiError = 
    | NotFound of string
    | Unauthorized of string
    | ServerError of string

// 模擬 API 呼叫（回傳 Async<Result<'a, ApiError>>）
let fetchUser id = async {
    do! Async.Sleep 100
    if id = 1 then
        return Ok {| Id = 1; Name = "Alice"; Role = "Admin" |}
    elif id = 2 then
        return Ok {| Id = 2; Name = "Bob"; Role = "User" |}
    else
        return Error (NotFound "User not found")
}

let fetchPermissions user = async {
    do! Async.Sleep 100
    match user.Role with
    | "Admin" -> return Ok ["read"; "write"; "delete"]
    | "User" -> return Ok ["read"]
    | _ -> return Error (Unauthorized "Invalid role")
}

let auditLog user action = async {
    do! Async.Sleep 50
    // 模擬日誌記錄，總是成功
    return Ok ()
}

// 使用 EitherT 組合
let authorizeUser userId action = monad {
    let! user = EitherT (fetchUser userId)
    
    // 使用 map 轉換 Result 內的值
    let! permissions = EitherT (fetchPermissions user)
    
    // 檢查權限
    do! if List.contains action permissions then
            EitherT.return' ()
        else
            EitherT.left (Unauthorized (sprintf "Missing permission: %s" action))
    
    // 記錄日誌（忽略結果）
    do! EitherT.lift (auditLog user action)
    
    return {| User = user; Action = action; Status = "Authorized" |}
}

// 執行
let testAuthorization = async {
    let! result1 = authorizeUser 1 "write" |> EitherT.run
    printfn "Admin write: %A" result1  // Ok { User = ...; Action = "write"; ... }
    
    let! result2 = authorizeUser 2 "delete" |> EitherT.run
    printfn "User delete: %A" result2  // Error (Unauthorized "Missing permission: delete")
    
    let! result3 = authorizeUser 3 "read" |> EitherT.run
    printfn "Not found: %A" result3    // Error (NotFound "User not found")
}

testAuthorization |> Async.RunSynchronously
```

---

## 7.6 ReaderT：為任意 Monad 添加依賴注入

### ReaderT 的定義

```fsharp
// ReaderT 包裝了一個函數：環境 -> 底層 Monad
type ReaderT<'M, 'env, 'a> = ReaderT of ('env -> 'M<'a>)

module ReaderT =
    let run (ReaderT f) env = f env
    
    // 將底層 Monad 提升為 ReaderT
    let lift m = ReaderT (fun _ -> m)
    
    // 從純值創建 ReaderT
    let return' x = ReaderT (fun _ -> pure x)
    
    // 取得環境
    let ask = ReaderT pure
    
    // 取得環境的某個部分
    let asks f = ReaderT (fun env -> pure (f env))
    
    // ReaderT 的 bind 實現
    let bind f m = ReaderT (fun env ->
        run m env >>= fun x -> run (f x) env
    )
```

### 實戰範例：依賴注入的訂單處理

```fsharp
open FSharpPlus
open FSharpPlus.Data

// 定義環境
type AppConfig = {
    DbConnection: string
    ApiKey: string
    MaxRetries: int
    TimeoutSeconds: int
}

// 定義錯誤型別
type OrderError =
    | DatabaseError of string
    | ApiError of string
    | ValidationError of string

// 模擬服務（依賴環境）
let getDbConnection = ReaderT.asks (fun (config: AppConfig) -> config.DbConnection)
let getApiKey = ReaderT.asks (fun config -> config.ApiKey)
let getMaxRetries = ReaderT.asks (fun config -> config.MaxRetries)

// 模擬資料庫操作
let queryUser userId = monad {
    let! conn = getDbConnection
    // 使用 conn 查詢資料庫
    return Ok {| Id = userId; Name = "Alice"; Balance = 1000.0 |}
}

let queryProduct productId = monad {
    let! conn = getDbConnection
    return Ok {| Id = productId; Name = "Laptop"; Price = 999.99; Stock = 10 |}
}

// 模擬 API 呼叫
let callPaymentApi amount = monad {
    let! apiKey = getApiKey
    let! maxRetries = getMaxRetries
    
    // 模擬 API 呼叫，可能失敗
    if amount <= 1000.0 then
        return Ok "Payment processed"
    else
        return Error (ApiError "Amount exceeds limit")
}

// 組合：ReaderT<Async<Result<...>>>
type ReaderAsyncResult<'a> = ReaderT<AsyncResult<'a>, AppConfig, 'a>

let placeOrder userId productId quantity = monad {
    // 獲取使用者
    let! user = queryUser userId |> ReaderT.lift
    
    // 獲取產品
    let! product = queryProduct productId |> ReaderT.lift
    
    // 驗證庫存
    do! if quantity <= product.Stock then
            ReaderT.lift (Ok ())
        else
            ReaderT.lift (Error (ValidationError "Insufficient stock"))
    
    // 計算總價
    let total = product.Price * float quantity
    
    // 處理付款
    let! paymentResult = callPaymentApi total |> ReaderT.lift
    
    // 返回結果
    return {| User = user; Product = product; Total = total; Payment = paymentResult |}
}

// 執行
let config = {
    DbConnection = "Server=localhost;Database=Shop"
    ApiKey = "secret-key-123"
    MaxRetries = 3
    TimeoutSeconds = 30
}

let result = 
    placeOrder 1 "P001" 2
    |> ReaderT.run config
    |> AsyncResult.run
    |> Async.RunSynchronously

match result with
| Ok order -> printfn "Order placed: %A" order
| Error err -> printfn "Error: %A" err
```

---

## 7.7 Transformer 堆疊：組合多種效果

### 堆疊的概念

Monad Transformer 的真正威力在於**堆疊**（stacking）。我們可以將多個 Transformer 疊在一起，形成一個包含多種效果的組合。

```fsharp
// 效果堆疊的順序很重要
// 順序決定了效果的交互方式

// 例如：OptionT (EitherT<Async, _, _>) 
// 表示：Async<Result<option<'a>, 'e>>

// 例如：EitherT (OptionT<Async, _>)
// 表示：Async<option<Result<'a, 'e>>>
```

### 實戰：三層堆疊

```fsharp
open FSharpPlus
open FSharpPlus.Data

// 定義我們的堆疊型別
// 最外層：可選值（Option）
// 中間層：錯誤處理（Either）
// 底層：非同步（Async）
type AsyncEitherOption<'a, 'e> = OptionT<EitherT<Async, 'a>, 'e>

// 為了方便，定義型別別名
type Stack<'a, 'e> = OptionT<EitherT<Async, 'a>, 'e>

// 輔助函數：提升不同層級的值
module Stack =
    let run (stack: Stack<'a, 'e>) = async {
        let! eitherResult = stack |> OptionT.run |> EitherT.run
        return eitherResult
    }
    
    // 從純值創建
    let return' x = OptionT (EitherT (async { return Ok (Some x) }))
    
    // 創建錯誤（跳過 Option 層）
    let error e = OptionT (EitherT (async { return Error e }))
    
    // 創建 None（在 Option 層失敗）
    let none = OptionT (EitherT (async { return Ok None }))
    
    // 從 Async<option<'a>> 提升
    let liftAsyncOption m = 
        OptionT (EitherT (m |> map (fun opt -> Ok opt)))
    
    // 從 Async<Result<'a, 'e>> 提升
    let liftAsyncResult m = 
        OptionT (EitherT (m |> map (fun res -> 
            match res with
            | Ok x -> Ok (Some x)
            | Error e -> Error e)))

// 使用範例：複雜的業務邏輯
let findUser id = async {
    // 模擬資料庫查詢
    if id = 1 then return Some {| Id = 1; Name = "Alice" |}
    else return None
}

let findUserOrders user = async {
    // 模擬訂單查詢
    if user.Id = 1 then return Ok [1;2;3]
    else return Error "No orders found"
}

let processOrder orderId = async {
    // 模擬訂單處理
    if orderId = 1 then return Some "Processed"
    else return None
}

// 組合所有操作
let complexWorkflow userId = monad {
    // 獲取使用者（可能不存在）
    let! user = Stack.liftAsyncOption (findUser userId)
    
    // 獲取訂單（可能失敗）
    let! orders = Stack.liftAsyncResult (findUserOrders user)
    
    // 處理第一個訂單（可能不存在）
    let! firstOrder = orders |> List.tryHead |> OptionT.lift
    let! result = Stack.liftAsyncOption (processOrder firstOrder)
    
    return {| User = user; OrderCount = List.length orders; Result = result |}
}

// 執行
let test = async {
    let! result1 = complexWorkflow 1 |> Stack.run
    printfn "User 1: %A" result1  // Ok (Some { User = ...; OrderCount = 3; Result = Some "Processed" })
    
    let! result2 = complexWorkflow 2 |> Stack.run
    printfn "User 2: %A" result2  // Ok None (user not found)
    
    let! result3 = complexWorkflow 3 |> Stack.run  // 假設 user 3 存在但沒有訂單
    printfn "User 3: %A" result3  // Error "No orders found"
}

test |> Async.RunSynchronously
```

---

## 7.8 Transformer 堆疊的順序考量

### 順序的重要性

```fsharp
// 順序 1: OptionT (EitherT<Async, _, _>)
// 語義：首先處理 Option（可能沒有值），然後處理 Error
type Stack1 = OptionT<EitherT<Async, 'a>, 'e>
// 結果型別：Async<Result<option<'a>, 'e>>

// 順序 2: EitherT (OptionT<Async, _>)
// 語義：首先處理 Error，然後處理 Option
type Stack2 = EitherT<OptionT<Async, 'a>, 'e>
// 結果型別：Async<option<Result<'a, 'e>>>
```

### 實例對比

```fsharp
open FSharpPlus
open FSharpPlus.Data

// Stack1: Option 在外層
let stack1Example = monad {
    let! x = OptionT (EitherT (async { return Ok (Some 5) }))
    let! y = OptionT (EitherT (async { return Error "error" }))
    return x + y
}
// 結果：Error "error"（Option 層被跳過，直接返回 Error）

// Stack2: Either 在外層
let stack2Example = monad {
    let! x = EitherT (OptionT (async { return Some (Ok 5) }))
    let! y = EitherT (OptionT (async { return Some (Error "error") }))
    return x + y
}
// 結果：Some (Error "error")（Either 失敗，但仍在 Option 中）

// 選擇順序的準則：
// 1. 哪個效果最可能先觸發？
// 2. 哪個效果應該優先處理？
// 3. 業務語義是什麼？
```

### 常見堆疊模式

| 堆疊順序 | 型別 | 語義 | 使用場景 |
|----------|------|------|----------|
| `OptionT<Async, 'a>` | `Async<option<'a>>` | 非同步操作可能沒有結果 | 資料查詢 |
| `EitherT<Async, 'a, 'e>` | `Async<Result<'a, 'e>>` | 非同步操作可能失敗 | API 呼叫 |
| `ReaderT<Async, 'env, 'a>` | `'env -> Async<'a>` | 依賴注入的非同步操作 | 應用程式配置 |
| `OptionT<EitherT<Async, _, _>, _>` | `Async<Result<option<'a>, 'e>>` | 可能沒有結果，也可能失敗 | 資料查詢+錯誤 |
| `EitherT<OptionT<Async, _>, _>` | `Async<option<Result<'a, 'e>>>` | 可能失敗，但失敗是可選的 | 可恢復的錯誤 |
| `StateT<ReaderT<Async, 'env>, 's, 'a>` | `'env -> 's -> Async<'a * 's>` | 依賴+狀態+非同步 | 複雜工作流程 |

---

## 7.9 實戰案例：完整的電商後端

### 場景

實作一個電商後端的訂單處理流程，需要處理：
- 非同步操作（Async）
- 可能失敗（Result）
- 依賴注入（Reader）
- 狀態管理（State - 庫存）
- 日誌記錄（Writer）

### 完整的堆疊設計

```fsharp
open FSharpPlus
open FSharpPlus.Data
open System

// 型別定義
type AppConfig = {
    DbConnection: string
    PaymentApiUrl: string
    EmailService: string
}

type InventoryState = Map<string, int>

type LogEntry = { Timestamp: DateTime; Message: string; Level: string }

type OrderError =
    | UserNotFound of int
    | ProductNotFound of string
    | InsufficientStock of string * int
    | PaymentFailed of string
    | InventoryUpdateFailed of string

// 定義我們的堆疊
// 順序：Writer（日誌）-> State（庫存）-> Reader（依賴）-> Either（錯誤）-> Async（非同步）
type LoggedStateReaderEitherAsync<'a> = 
    WriterT<StateT<ReaderT<EitherT<Async, 'a>, AppConfig>, InventoryState>, LogEntry list>

// 簡化型別別名
type App<'a> = LoggedStateReaderEitherAsync<'a>

// 輔助模組
module App =
    let run (app: App<'a>) config initialState = async {
        let! result = 
            app
            |> WriterT.run
            |> StateT.run initialState
            |> ReaderT.run config
            |> EitherT.run
        
        match result with
        | Ok (value, (finalState, logs)) -> 
            return Ok (value, finalState, logs)
        | Error e -> 
            return Error e
    }
    
    // 提升函數
    let liftAsync m = WriterT (StateT (ReaderT (EitherT (m |> map Ok))))
    let liftResult m = WriterT (StateT (ReaderT (EitherT (async { return m }))))
    let liftReader m = WriterT (StateT (ReaderT (EitherT (async { return! m }))))
    let liftState m = WriterT (StateT (ReaderT (EitherT (async { return Ok m }))))
    let liftWriter m = WriterT (StateT (ReaderT (EitherT (async { return Ok m }))))
    
    // 日誌
    let log level message = 
        WriterT (StateT (ReaderT (EitherT (async { 
            return Ok ((), [ { Timestamp = DateTime.Now; Message = message; Level = level } ])
        }))))
    
    let info = log "INFO"
    let error = log "ERROR"
    
    // 狀態操作
    let getState = StateT.get |> liftState
    let putState = StateT.put >> liftState
    let modifyState = StateT.modify >> liftState
    
    // 依賴操作
    let ask = ReaderT.ask |> liftReader
    let asks = ReaderT.asks >> liftReader
    
    // 錯誤處理
    let fail e = EitherT.left e |> liftAsync

// 業務邏輯實現
let processOrder userId productId quantity = monad {
    do! App.info (sprintf "Starting order processing for user %d" userId)
    
    // 獲取設定
    let! config = App.ask
    
    // 模擬獲取使用者
    let! user = 
        if userId = 1 then 
            App.liftResult (Ok {| Id = 1; Name = "Alice"; Balance = 1000.0 |})
        else 
            App.fail (UserNotFound userId)
    
    do! App.info (sprintf "User found: %s" user.Name)
    
    // 模擬獲取產品
    let! product = 
        if productId = "P001" then 
            App.liftResult (Ok {| Id = "P001"; Name = "Laptop"; Price = 999.99; Stock = 10 |})
        else 
            App.fail (ProductNotFound productId)
    
    // 檢查庫存（使用 State）
    let! inventory = App.getState
    let currentStock = Map.tryFind productId inventory |> Option.defaultValue 0
    
    do! if quantity <= currentStock then
            App.info (sprintf "Stock available: %d" currentStock)
        else
            App.fail (InsufficientStock (productId, currentStock))
    
    // 更新庫存（State）
    let newStock = currentStock - quantity
    do! App.modifyState (Map.add productId newStock)
    do! App.info (sprintf "Stock updated: %d -> %d" currentStock newStock)
    
    // 計算總價
    let total = product.Price * float quantity
    
    // 模擬付款
    do! App.info (sprintf "Processing payment of %.2f" total)
    let! paymentResult = 
        if total <= user.Balance then
            App.liftResult (Ok "Payment successful")
        else
            App.fail (PaymentFailed "Insufficient balance")
    
    // 建立訂單
    let order = {
        Id = Guid.NewGuid()
        UserId = userId
        ProductId = productId
        Quantity = quantity
        Total = total
        Status = "Placed"
        Timestamp = DateTime.Now
    }
    
    do! App.info (sprintf "Order created: %A" order.Id)
    
    return order
}

// 批量訂單處理
let processBulkOrder userId items = monad {
    do! App.info (sprintf "Processing bulk order for user %d with %d items" userId (List.length items))
    
    let! orders = 
        items
        |> List.map (fun (productId, quantity) -> processOrder userId productId quantity)
        |> sequence  // 將 List<App<Order>> 轉為 App<List<Order>>
    
    let totalAmount = orders |> List.sumBy (fun o -> o.Total)
    
    do! App.info (sprintf "Bulk order completed. Total: %.2f" totalAmount)
    
    return (orders, totalAmount)
}

// 測試
let test() = async {
    let config = {
        DbConnection = "Server=localhost"
        PaymentApiUrl = "https://api.payment.com"
        EmailService = "smtp.example.com"
    }
    
    let initialInventory = Map.ofList [("P001", 10); ("P002", 5)]
    
    printfn "=== 單一訂單 ==="
    let! result1 = processOrder 1 "P001" 2 |> App.run config initialInventory
    match result1 with
    | Ok (order, finalState, logs) ->
        printfn "Order placed: %A" order
        printfn "Final inventory: %A" finalState
        printfn "Logs:"
        logs |> List.iter (printfn "  %A")
    | Error e -> printfn "Error: %A" e
    
    printfn "\n=== 批量訂單 ==="
    let items = [("P001", 3); ("P002", 2)]
    let! result2 = processBulkOrder 1 items |> App.run config initialInventory
    match result2 with
    | Ok (orders, total, finalState, logs) ->
        printfn "Orders placed: %d" (List.length orders)
        printfn "Total: %.2f" total
        printfn "Final inventory: %A" finalState
    | Error e -> printfn "Error: %A" e
}

// 執行
test() |> Async.RunSynchronously
```

---

## 7.10 實作練習：購物車系統

### 目標

實作一個購物車系統，使用 Monad Transformer 堆疊處理以下效果：
1. 非同步操作（Async）
2. 錯誤處理（Either）
3. 狀態管理（State - 購物車內容）
4. 日誌記錄（Writer）

### 步驟 1：定義型別

```fsharp
open FSharpPlus
open FSharpPlus.Data

// 購物車項目
type CartItem = { ProductId: string; Name: string; Price: float; Quantity: int }

// 購物車狀態
type CartState = Map<string, CartItem>

// 日誌條目
type LogMessage = { Timestamp: System.DateTime; Message: string }

// 錯誤型別
type CartError =
    | ProductNotFound of string
    | InvalidQuantity of int
    | ItemNotInCart of string

// 定義堆疊：Writer<State<Reader<Async<Result<'a>>>>>
type CartApp<'a> = 
    WriterT<StateT<ReaderT<EitherT<Async, 'a>, CartState>, CartState>, LogMessage list>
```

### 步驟 2：實現輔助函數

```fsharp
module CartApp =
    let run (app: CartApp<'a>) initialState = async {
        let! result = 
            app
            |> WriterT.run
            |> StateT.run initialState
            |> ReaderT.run
            |> EitherT.run
        
        match result with
        | Ok (value, (finalState, logs)) -> 
            return Ok (value, finalState, logs)
        | Error e -> 
            return Error e
    }
    
    // 提升函數
    let liftAsync m = WriterT (StateT (ReaderT (EitherT (m |> map Ok))))
    let liftResult m = WriterT (StateT (ReaderT (EitherT (async { return m }))))
    
    // 日誌
    let log message = 
        WriterT (StateT (ReaderT (EitherT (async { 
            return Ok ((), [ { Timestamp = System.DateTime.Now; Message = message } ])
        }))))
    
    // 狀態操作
    let getState = StateT.get |> WriterT.lift |> StateT.lift |> ReaderT.lift |> EitherT.lift
    let putState = StateT.put >> WriterT.lift >> StateT.lift >> ReaderT.lift >> EitherT.lift
    let modifyState = StateT.modify >> WriterT.lift >> StateT.lift >> ReaderT.lift >> EitherT.lift
    
    // 錯誤處理
    let fail e = EitherT.left e |> WriterT.lift |> StateT.lift |> ReaderT.lift
```

### 步驟 3：實現業務邏輯

```fsharp
open FSharpPlus

// 模擬產品資料庫
let productDb = 
    Map.ofList [
        ("P001", { ProductId = "P001"; Name = "Laptop"; Price = 999.99; Quantity = 0 })
        ("P002", { ProductId = "P002"; Name = "Mouse"; Price = 29.99; Quantity = 0 })
        ("P003", { ProductId = "P003"; Name = "Keyboard"; Price = 79.99; Quantity = 0 })
    ]

let findProduct productId = 
    match Map.tryFind productId productDb with
    | Some p -> Ok p
    | None -> Error (ProductNotFound productId)

// 購物車操作
let addToCart productId quantity = monad {
    do! CartApp.log (sprintf "Adding %d of %s to cart" quantity productId)
    
    // 驗證數量
    do! if quantity <= 0 then 
            CartApp.fail (InvalidQuantity quantity)
        else 
            CartApp.liftResult (Ok ())
    
    // 查找產品
    let! product = findProduct productId |> CartApp.liftResult
    
    // 獲取當前購物車
    let! cart = CartApp.getState
    
    // 更新購物車
    let existingItem = Map.tryFind productId cart
    let newQuantity = 
        match existingItem with
        | Some item -> item.Quantity + quantity
        | None -> quantity
    
    let updatedItem = { product with Quantity = newQuantity }
    let newCart = Map.add productId updatedItem cart
    
    do! CartApp.putState newCart
    do! CartApp.log (sprintf "Added to cart. New quantity: %d" newQuantity)
    
    return updatedItem
}

let removeFromCart productId = monad {
    do! CartApp.log (sprintf "Removing %s from cart" productId)
    
    let! cart = CartApp.getState
    
    do! if Map.containsKey productId cart then
            CartApp.liftResult (Ok ())
        else
            CartApp.fail (ItemNotInCart productId)
    
    let newCart = Map.remove productId cart
    do! CartApp.putState newCart
    do! CartApp.log "Item removed from cart"
    
    return ()
}

let updateQuantity productId newQuantity = monad {
    do! CartApp.log (sprintf "Updating %s quantity to %d" productId newQuantity)
    
    let! cart = CartApp.getState
    
    let! existingItem = 
        match Map.tryFind productId cart with
        | Some item -> CartApp.liftResult (Ok item)
        | None -> CartApp.fail (ItemNotInCart productId)
    
    do! if newQuantity <= 0 then
            CartApp.fail (InvalidQuantity newQuantity)
        else
            CartApp.liftResult (Ok ())
    
    let updatedItem = { existingItem with Quantity = newQuantity }
    let newCart = Map.add productId updatedItem cart
    
    do! CartApp.putState newCart
    do! CartApp.log (sprintf "Quantity updated to %d" newQuantity)
    
    return updatedItem
}

let getCartTotal = monad {
    let! cart = CartApp.getState
    let total = cart |> Map.values |> Seq.sumBy (fun i -> i.Price * float i.Quantity)
    do! CartApp.log (sprintf "Cart total: %.2f" total)
    return total
}

let checkout = monad {
    do! CartApp.log "Starting checkout"
    
    let! cart = CartApp.getState
    let! total = getCartTotal
    
    do! if Map.isEmpty cart then
            CartApp.fail (ProductNotFound "Cart is empty")
        else
            CartApp.liftResult (Ok ())
    
    // 模擬付款
    do! CartApp.log (sprintf "Processing payment of %.2f" total)
    
    // 清空購物車
    do! CartApp.putState Map.empty
    do! CartApp.log "Checkout completed. Cart cleared."
    
    return total
}
```

### 步驟 4：測試

```fsharp
let test() = async {
    let initialState = Map.empty
    
    printfn "=== Shopping Cart Demo ==="
    
    // 添加商品
    let! result1 = 
        monad {
            do! addToCart "P001" 1
            do! addToCart "P002" 2
            do! addToCart "P003" 1
            let! total = getCartTotal
            return total
        }
        |> CartApp.run initialState
    
    match result1 with
    | Ok (total, finalCart, logs) ->
        printfn "Cart total: %.2f" total
        printfn "Items in cart: %d" (Map.count finalCart)
        printfn "Logs:"
        logs |> List.iter (printfn "  %s" (string))
    | Error e -> printfn "Error: %A" e
    
    printfn "\n=== Checkout ==="
    
    // 結帳（需要先有購物車）
    let! result2 = 
        monad {
            let! total = checkout
            return total
        }
        |> CartApp.run initialState  // 空購物車，應該失敗
    
    match result2 with
    | Ok (total, finalCart, logs) ->
        printfn "Checkout total: %.2f" total
        printfn "Final cart: %A" finalCart
    | Error e -> printfn "Error: %A" e
}

// 執行
test() |> Async.RunSynchronously
```

---

## 本課總結

### 你學到了什麼

1. **Monad Transformer 的概念**：在現有 Monad 上添加新效果
2. **FSharpPlus.Data 中的 Transformer**：OptionT、EitherT、ReaderT、StateT、WriterT
3. **Transformer 堆疊**：如何組合多個 Transformer 處理複雜效果
4. **堆疊順序的重要性**：順序決定效果的交互方式
5. **實戰應用**：完整的電商後端和購物車系統

### Transformer 對比

| Transformer | 添加的效果 | 底層型別 | 常用方法 |
|-------------|-----------|----------|----------|
| `OptionT` | 可選性 | `'M<option<'a>>` | `lift`, `run` |
| `EitherT` | 錯誤處理 | `'M<Result<'a, 'e>>` | `lift`, `left`, `run` |
| `ReaderT` | 依賴注入 | `'env -> 'M<'a>` | `ask`, `asks`, `run` |
| `StateT` | 狀態管理 | `'s -> 'M<'a * 's>` | `get`, `put`, `modify`, `run` |
| `WriterT` | 日誌記錄 | `'M<'a * 'w>` | `tell`, `listen`, `run` |

### 設計原則

1. **順序即語義**：Transformer 堆疊的順序決定了效果的交互方式
2. **從內到外思考**：最內層是最底層的效果（通常是 Async），最外層是最高層的效果
3. **提升函數**：使用 `lift` 在不同層級間移動值
4. **類型安全**：型別系統確保效果的正確組合

### 下一課預告

第 8 課我們將進行**實戰專案**：
- 建立一個完整的 Web API 後端
- 整合所有學過的概念
- 進階主題：自由么半群（Free Monad）、可伸縮效應
- 效能調校與最佳實踐
- 總結與未來學習方向

---

## 練習題

1. **實作 `StateT`** 的簡化版本，並用它來管理一個計數器

2. **將第 4 課的 AsyncResult 改為使用 `EitherT<Async, _, _>`**

3. **設計一個 `ReaderStateEitherAsync` 堆疊**，用於處理需要配置、狀態和錯誤的業務邏輯

4. **實作一個簡單的遊戲狀態機**，使用 `StateT` 管理遊戲狀態，`WriterT` 記錄事件

5. **分析以下堆疊順序的差異**：
   - `OptionT<EitherT<Async, _, _>, _>`
   - `EitherT<OptionT<Async, _>, _>`

6. **實作一個 Redis 客戶端**，使用 Transformer 處理連線、錯誤和重試

---

*下一課：第 8 課 - 實戰專案與進階主題*

# 第 8 課：實戰專案與進階主題

## 8.1 本課目標與回顧

在過去七課中，我們走過了完整的學習旅程：
- **第 1-2 課**：計算表達式的基礎與自定義 Builder
- **第 3 課**：進階模式（Reader、State、Validation）
- **第 4 課**：組合多種效果（AsyncResult）
- **第 5 課**：設計模式與最佳實踐
- **第 6 課**：FSharpPlus 入門與類型類
- **第 7 課**：Monad Transformer 與效果堆疊

本課將整合所有知識，建立一個**完整的實戰專案**，並探索進階主題：
1. 完整的 Web API 後端
2. 領域驅動設計（DDD）與計算表達式的結合
3. 自由么半群（Free Monad）
4. 效能調校與診斷
5. 總結與未來方向

---

## 8.2 實戰專案：電商訂單系統

### 專案概述

我們將建立一個完整的電商訂單系統，包含以下功能：
- 使用者管理
- 產品管理
- 購物車
- 訂單處理
- 支付整合
- 庫存管理
- 日誌記錄

### 技術棧
- F# 6.0
- FSharpPlus
- Giraffe（Web 框架）
- 模擬資料庫（使用記憶體儲存）

### 專案結構

```
Ecommerce/
├── Domain/
│   ├── Types.fs          # 領域型別
│   ├── Errors.fs         # 錯誤型別
│   └── Events.fs         # 領域事件
├── Application/
│   ├── Services.fs       # 應用服務
│   ├── Commands.fs       # 命令
│   └── Queries.fs        # 查詢
├── Infrastructure/
│   ├── Database.fs       # 資料存取
│   ├── Payment.fs        # 支付服務
│   └── Email.fs          # 郵件服務
├── Api/
│   ├── Handlers.fs       # HTTP 處理器
│   └── Program.fs        # 入口點
└── Tests/
    ├── UnitTests.fs
    └── IntegrationTests.fs
```

---

## 8.3 領域層實作

### Types.fs - 領域型別

```fsharp
namespace Ecommerce.Domain

open System

// 基礎型別（使用單一案例聯合型別增加型別安全）
type UserId = UserId of int
type ProductId = ProductId of string
type OrderId = OrderId of Guid
type CartId = CartId of Guid
type Email = Email of string
type Money = Money of decimal

// 使用者
type User = {
    Id: UserId
    Email: Email
    Name: string
    CreatedAt: DateTime
    IsActive: bool
}

// 產品
type Product = {
    Id: ProductId
    Name: string
    Description: string
    Price: Money
    Stock: int
    Category: string
}

// 購物車項目
type CartItem = {
    ProductId: ProductId
    ProductName: string
    Quantity: int
    UnitPrice: Money
} with
    member this.Total = 
        let (Money price) = this.UnitPrice
        Money (price * decimal this.Quantity)

// 購物車
type Cart = {
    Id: CartId
    UserId: UserId
    Items: CartItem list
    CreatedAt: DateTime
    UpdatedAt: DateTime
} with
    member this.Total = 
        this.Items |> List.sumBy (fun item -> 
            let (Money total) = item.Total
            total) |> Money
    
    member this.ItemCount = 
        this.Items |> List.sumBy (fun item -> item.Quantity)

// 訂單狀態
type OrderStatus =
    | Pending
    | Paid
    | Shipped
    | Delivered
    | Cancelled

// 訂單
type Order = {
    Id: OrderId
    UserId: UserId
    Items: CartItem list
    Total: Money
    Status: OrderStatus
    CreatedAt: DateTime
    PaidAt: DateTime option
    ShippedAt: DateTime option
}
```

### Errors.fs - 錯誤型別

```fsharp
namespace Ecommerce.Domain

type DomainError =
    | ValidationError of string
    | NotFound of string
    | Unauthorized of string
    | Conflict of string
    | BusinessRuleViolation of string

type ServiceError =
    | DomainError of DomainError
    | InfrastructureError of string
    | ExternalServiceError of string

type PaymentError =
    | InsufficientFunds
    | PaymentGatewayUnavailable
    | InvalidPaymentMethod
    | PaymentTimeout
```

### Events.fs - 領域事件

```fsharp
namespace Ecommerce.Domain

open System

type DomainEvent =
    | UserCreated of User
    | ProductAddedToCart of Cart * Product * int
    | CartCheckedOut of Cart
    | OrderPlaced of Order
    | OrderPaid of Order
    | OrderShipped of Order
    | OrderDelivered of Order
    | InventoryUpdated of ProductId * int
```

---

## 8.4 應用層實作

### Services.fs - 核心服務（使用 Transformer 堆疊）

```fsharp
namespace Ecommerce.Application

open System
open FSharpPlus
open FSharpPlus.Data
open Ecommerce.Domain

// 定義應用程式的效果堆疊
// Reader（設定）-> State（庫存）-> Writer（事件）-> Either（錯誤）-> Async（非同步）
type AppEnv = {
    Database: IDatabase
    PaymentService: IPaymentService
    EmailService: IEmailService
    Config: AppConfig
}

type AppState = {
    Inventory: Map<ProductId, int>
    Events: DomainEvent list
}

type AppError = 
    | Domain of DomainError
    | Service of ServiceError

// 應用程式 Monad
type App<'a> = 
    ReaderT<EitherT<WriterT<StateT<Async, AppState>, DomainEvent list>, AppError>, AppEnv, 'a>

module App =
    let run (app: App<'a>) env initialState = async {
        let! result = 
            app
            |> ReaderT.run env
            |> EitherT.run
            |> WriterT.run
            |> StateT.run initialState
        
        match result with
        | Ok (value, (finalState, events)) -> 
            return Ok (value, finalState, events)
        | Error e -> 
            return Error e
    }
    
    // 提升函數
    let liftAsync m = 
        ReaderT.lift (EitherT.lift (WriterT.lift (StateT.lift m)))
    
    let liftResult m = 
        ReaderT.lift (EitherT.lift (WriterT.lift (StateT.lift (async { return m }))))
    
    let liftEither m = 
        ReaderT.lift (EitherT.lift (WriterT.lift (StateT.lift (async { return m }))))
    
    // 日誌事件
    let addEvent event = 
        WriterT.tell [event] 
        |> StateT.lift 
        |> EitherT.lift 
        |> ReaderT.lift
    
    // 狀態操作
    let getState = 
        StateT.get 
        |> WriterT.lift 
        |> EitherT.lift 
        |> ReaderT.lift
    
    let putState state = 
        StateT.put state 
        |> WriterT.lift 
        |> EitherT.lift 
        |> ReaderT.lift
    
    let modifyState f = 
        StateT.modify f 
        |> WriterT.lift 
        |> EitherT.lift 
        |> ReaderT.lift
    
    // 環境操作
    let ask = ReaderT.ask
    
    // 錯誤處理
    let fail error = 
        EitherT.left error 
        |> WriterT.lift 
        |> StateT.lift 
        |> ReaderT.lift

// 購物車服務
module CartService =
    let addToCart (userId: UserId) (productId: ProductId) (quantity: int) = monad {
        do! App.addEvent (DomainEvent.ProductAddedToCart (Cart, Product, quantity))
        
        // 驗證數量
        do! if quantity <= 0 then 
                App.fail (AppError.Domain (ValidationError "Quantity must be positive"))
            else 
                App.liftResult (Ok ())
        
        // 獲取環境和狀態
        let! env = App.ask
        let! state = App.getState
        
        // 檢查產品是否存在
        let! product = 
            env.Database.GetProduct(productId) 
            |> App.liftAsync
            |> App.liftEither
        
        match product with
        | Some p -> 
            // 檢查庫存
            let currentStock = Map.tryFind productId state.Inventory |> Option.defaultValue 0
            do! if quantity > currentStock then
                    App.fail (AppError.Domain (BusinessRuleViolation "Insufficient stock"))
                else
                    App.liftResult (Ok ())
            
            // 獲取或創建購物車
            let! cart = 
                env.Database.GetCart(userId) 
                |> App.liftAsync
                |> App.liftEither
            
            let existingCart = cart |> Option.defaultValue {
                Id = CartId (Guid.NewGuid())
                UserId = userId
                Items = []
                CreatedAt = DateTime.UtcNow
                UpdatedAt = DateTime.UtcNow
            }
            
            // 更新購物車項目
            let existingItem = existingCart.Items |> List.tryFind (fun i -> i.ProductId = productId)
            let updatedItems = 
                match existingItem with
                | Some item -> 
                    existingCart.Items 
                    |> List.map (fun i -> 
                        if i.ProductId = productId then 
                            { i with Quantity = i.Quantity + quantity }
                        else i)
                | None ->
                    { ProductId = productId
                      ProductName = p.Name
                      Quantity = quantity
                      UnitPrice = p.Price } :: existingCart.Items
            
            let updatedCart = { existingCart with Items = updatedItems; UpdatedAt = DateTime.UtcNow }
            
            // 儲存購物車
            do! env.Database.SaveCart(updatedCart) |> App.liftAsync |> App.liftEither
            
            // 更新庫存（保留給結帳時使用）
            // 這裡只驗證，不實際扣減
            
            return updatedCart
        | None -> 
            return! App.fail (AppError.Domain (NotFound (sprintf "Product %A not found" productId)))
    }
    
    let removeFromCart (userId: UserId) (productId: ProductId) = monad {
        let! env = App.ask
        
        let! cart = 
            env.Database.GetCart(userId) 
            |> App.liftAsync
            |> App.liftEither
        
        match cart with
        | Some existingCart ->
            let updatedItems = existingCart.Items |> List.filter (fun i -> i.ProductId <> productId)
            let updatedCart = { existingCart with Items = updatedItems; UpdatedAt = DateTime.UtcNow }
            
            do! env.Database.SaveCart(updatedCart) |> App.liftAsync |> App.liftEither
            return updatedCart
        | None -> 
            return! App.fail (AppError.Domain (NotFound "Cart not found"))
    }
    
    let checkout (userId: UserId) = monad {
        let! env = App.ask
        let! state = App.getState
        
        // 獲取購物車
        let! cart = 
            env.Database.GetCart(userId) 
            |> App.liftAsync
            |> App.liftEither
        
        match cart with
        | Some existingCart when existingCart.Items.Length > 0 ->
            // 驗證所有項目的庫存
            let! validationResults = 
                existingCart.Items
                |> List.map (fun item -> monad {
                    let currentStock = Map.tryFind item.ProductId state.Inventory |> Option.defaultValue 0
                    if item.Quantity <= currentStock then
                        return Ok item
                    else
                        return Error (BusinessRuleViolation (sprintf "Insufficient stock for %s" item.ProductName))
                })
                |> sequence
            
            let errors = validationResults |> List.choose (function Error e -> Some e | _ -> None)
            do! if List.isEmpty errors then
                    App.liftResult (Ok ())
                else
                    App.fail (AppError.Domain (BusinessRuleViolation (sprintf "Stock validation failed: %A" errors)))
            
            // 創建訂單
            let order = {
                Id = OrderId (Guid.NewGuid())
                UserId = userId
                Items = existingCart.Items
                Total = existingCart.Total
                Status = Pending
                CreatedAt = DateTime.UtcNow
                PaidAt = None
                ShippedAt = None
            }
            
            // 儲存訂單
            do! env.Database.SaveOrder(order) |> App.liftAsync |> App.liftEither
            
            // 清空購物車
            do! env.Database.DeleteCart(userId) |> App.liftAsync |> App.liftEither
            
            // 更新庫存（預訂）
            let newInventory = 
                existingCart.Items 
                |> List.fold (fun inv item -> 
                    let current = Map.tryFind item.ProductId inv |> Option.defaultValue 0
                    Map.add item.ProductId (current - item.Quantity) inv) state.Inventory
            
            do! App.modifyState (fun s -> { s with Inventory = newInventory })
            
            do! App.addEvent (DomainEvent.CartCheckedOut existingCart)
            do! App.addEvent (DomainEvent.OrderPlaced order)
            
            return order
        | _ -> 
            return! App.fail (AppError.Domain (NotFound "Cart is empty"))
    }
```

---

## 8.5 基礎設施層實作

### Database.fs - 模擬資料庫

```fsharp
namespace Ecommerce.Infrastructure

open System
open System.Collections.Concurrent
open FSharpPlus
open Ecommerce.Domain

// 資料庫介面
type IDatabase =
    abstract GetUser: UserId -> Async<User option>
    abstract SaveUser: User -> Async<Result<unit, string>>
    abstract GetProduct: ProductId -> Async<Product option>
    abstract GetCart: UserId -> Async<Cart option>
    abstract SaveCart: Cart -> Async<Result<unit, string>>
    abstract DeleteCart: UserId -> Async<Result<unit, string>>
    abstract GetOrder: OrderId -> Async<Order option>
    abstract SaveOrder: Order -> Async<Result<unit, string>>
    abstract GetOrdersByUser: UserId -> Async<Order list>

// 記憶體資料庫實作
type InMemoryDatabase() =
    let users = ConcurrentDictionary<UserId, User>()
    let products = ConcurrentDictionary<ProductId, Product>()
    let carts = ConcurrentDictionary<UserId, Cart>()
    let orders = ConcurrentDictionary<OrderId, Order>()
    
    do
        // 初始化測試資料
        let testUser = {
            Id = UserId 1
            Email = Email "alice@example.com"
            Name = "Alice"
            CreatedAt = DateTime.UtcNow
            IsActive = true
        }
        users[UserId 1] <- testUser
        
        let testProducts = [
            { Id = ProductId "P001"; Name = "Laptop"; Description = "High-performance laptop"
              Price = Money 999.99m; Stock = 10; Category = "Electronics" }
            { Id = ProductId "P002"; Name = "Mouse"; Description = "Wireless mouse"
              Price = Money 29.99m; Stock = 50; Category = "Electronics" }
            { Id = ProductId "P003"; Name = "Keyboard"; Description = "Mechanical keyboard"
              Price = Money 79.99m; Stock = 30; Category = "Electronics" }
        ]
        
        testProducts |> List.iter (fun p -> products[p.Id] <- p)
    
    interface IDatabase with
        member _.GetUser(id) = 
            async { return users.TryGetValue id |> function true, u -> Some u | _ -> None }
        
        member _.SaveUser(user) = 
            async { 
                users[user.Id] <- user
                return Ok ()
            }
        
        member _.GetProduct(id) = 
            async { return products.TryGetValue id |> function true, p -> Some p | _ -> None }
        
        member _.GetCart(userId) = 
            async { return carts.TryGetValue userId |> function true, c -> Some c | _ -> None }
        
        member _.SaveCart(cart) = 
            async {
                carts[cart.UserId] <- cart
                return Ok ()
            }
        
        member _.DeleteCart(userId) = 
            async {
                carts.TryRemove userId |> ignore
                return Ok ()
            }
        
        member _.GetOrder(id) = 
            async { return orders.TryGetValue id |> function true, o -> Some o | _ -> None }
        
        member _.SaveOrder(order) = 
            async {
                orders[order.Id] <- order
                return Ok ()
            }
        
        member _.GetOrdersByUser(userId) = 
            async {
                return orders.Values |> Seq.filter (fun o -> o.UserId = userId) |> Seq.toList
            }
```

### Payment.fs - 支付服務

```fsharp
namespace Ecommerce.Infrastructure

open System
open FSharpPlus
open Ecommerce.Domain

type IPaymentService =
    abstract ProcessPayment: userId: UserId * amount: Money -> Async<Result<unit, PaymentError>>

type MockPaymentService() =
    interface IPaymentService with
        member _.ProcessPayment(userId, amount) = async {
            let (Money amt) = amount
            // 模擬支付處理
            do! Async.Sleep 100
            
            if amt <= 10000m then
                return Ok ()
            else
                return Error InsufficientFunds
        }

type EmailService = IEmailService

type IEmailService =
    abstract SendEmail: toEmail: Email * subject: string * body: string -> Async<Result<unit, string>>
```

---

## 8.6 API 層實作

### Handlers.fs - HTTP 處理器

```fsharp
namespace Ecommerce.Api

open System
open Microsoft.AspNetCore.Http
open Giraffe
open FSharpPlus
open FSharpPlus.Data
open Ecommerce.Domain
open Ecommerce.Application
open Ecommerce.Infrastructure

module Handlers =
    // 依賴注入的處理器
    let checkoutHandler (userId: int) : HttpHandler =
        fun (next: HttpFunc) (ctx: HttpContext) ->
            task {
                let env = ctx.GetService<AppEnv>()
                let initialState = { Inventory = Map.empty; Events = [] }
                
                let! result = 
                    CartService.checkout (UserId userId)
                    |> App.run env initialState
                
                match result with
                | Ok (order, finalState, events) ->
                    return! json order next ctx
                | Error (AppError.Domain (NotFound msg)) ->
                    ctx.Response.StatusCode <- 404
                    return! text msg next ctx
                | Error (AppError.Domain (BusinessRuleViolation msg)) ->
                    ctx.Response.StatusCode <- 400
                    return! text msg next ctx
                | Error e ->
                    ctx.Response.StatusCode <- 500
                    return! text (sprintf "Internal error: %A" e) next ctx
            }
    
    let addToCartHandler (userId: int) (productId: string) (quantity: int) : HttpHandler =
        fun next ctx ->
            task {
                let env = ctx.GetService<AppEnv>()
                let initialState = { Inventory = Map.empty; Events = [] }
                
                let! result = 
                    CartService.addToCart (UserId userId) (ProductId productId) quantity
                    |> App.run env initialState
                
                match result with
                | Ok (cart, _, _) ->
                    return! json cart next ctx
                | Error (AppError.Domain (NotFound msg)) ->
                    ctx.Response.StatusCode <- 404
                    return! text msg next ctx
                | Error (AppError.Domain (ValidationError msg)) ->
                    ctx.Response.StatusCode <- 400
                    return! text msg next ctx
                | Error e ->
                    ctx.Response.StatusCode <- 500
                    return! text (sprintf "Internal error: %A" e) next ctx
            }
    
    let getCartHandler (userId: int) : HttpHandler =
        fun next ctx ->
            task {
                let env = ctx.GetService<AppEnv>()
                let! cart = env.Database.GetCart(UserId userId)
                
                match cart with
                | Some c -> return! json c next ctx
                | None -> 
                    ctx.Response.StatusCode <- 404
                    return! text "Cart not found" next ctx
            }
```

### Program.fs - 應用程式入口

```fsharp
namespace Ecommerce.Api

open System
open Microsoft.AspNetCore.Builder
open Microsoft.Extensions.DependencyInjection
open Microsoft.Extensions.Hosting
open Giraffe
open Ecommerce.Infrastructure
open Ecommerce.Application

module Program =
    let configureServices (services: IServiceCollection) =
        // 註冊基礎設施服務
        services.AddSingleton<IDatabase, InMemoryDatabase>() |> ignore
        services.AddSingleton<IPaymentService, MockPaymentService>() |> ignore
        
        // 註冊應用程式環境
        services.AddSingleton<AppEnv>(fun sp ->
            let db = sp.GetService<IDatabase>()
            let payment = sp.GetService<IPaymentService>()
            {
                Database = db
                PaymentService = payment
                EmailService = Unchecked.defaultof<_>  // 簡化
                Config = {
                    DbConnection = "localhost"
                    PaymentApiUrl = "https://api.payment.com"
                    EmailService = "smtp.example.com"
                }
            }) |> ignore
    
    let webApp =
        choose [
            GET >=> route "/health" >=> text "OK"
            GET >=> routef "/cart/%d" Handlers.getCartHandler
            POST >=> routef "/cart/%d/add/%s/%d" Handlers.addToCartHandler
            POST >=> routef "/cart/%d/checkout" Handlers.checkoutHandler
            setStatusCode 404 >=> text "Not Found"
        ]
    
    [<EntryPoint>]
    let main args =
        let builder = WebApplication.CreateBuilder(args)
        configureServices builder.Services
        
        let app = builder.Build()
        
        if app.Environment.IsDevelopment() then
            app.UseDeveloperExceptionPage() |> ignore
        
        app.UseGiraffe webApp
        
        app.Run()
        0
```

---

## 8.7 進階主題：自由么半群（Free Monad）

### 什麼是 Free Monad？

Free Monad 是一種**將計算描述與執行分離**的模式。它允許你定義 DSL（領域特定語言），然後以純函數式的方式組合操作，最後再提供解釋器來實際執行。

### Free Monad 的結構

```fsharp
open FSharpPlus

// Free Monad 的定義
type Free<'F, 'a> =
    | Pure of 'a
    | Free of 'F<Free<'F, 'a>>

// 用於建立 Free Monad 的輔助函數
let liftF (command: 'F<'a>) : Free<'F, 'a> = Free (map Pure command)

// Free Monad 的 Functor 和 Monad 實例
type Free<'F, 'a> with
    static member inline Map (x, f) =
        match x with
        | Pure a -> Pure (f a)
        | Free cmd -> Free (map (fun k -> map f k) cmd)
    
    static member inline Return x = Pure x
    
    static member inline Bind (x, f) =
        match x with
        | Pure a -> f a
        | Free cmd -> Free (map (fun k -> k >>= f) cmd)
```

### 實戰：定義一個購物車 DSL

```fsharp
// 定義操作
type CartCommand<'a> =
    | AddItem of productId: string * quantity: int * (unit -> 'a)
    | RemoveItem of productId: string * (unit -> 'a)
    | UpdateQuantity of productId: string * quantity: int * (unit -> 'a)
    | GetCart of (Cart -> 'a)
    | Checkout of (Order -> 'a)

// 實現 Functor
module CartCommand =
    let map f = function
        | AddItem (id, qty, next) -> AddItem (id, qty, f << next)
        | RemoveItem (id, next) -> RemoveItem (id, f << next)
        | UpdateQuantity (id, qty, next) -> UpdateQuantity (id, qty, f << next)
        | GetCart next -> GetCart (f << next)
        | Checkout next -> Checkout (f << next)

// 定義 DSL 的 Smart Constructors
let addItem productId quantity = 
    liftF (AddItem (productId, quantity, id))

let removeItem productId = 
    liftF (RemoveItem (productId, id))

let updateQuantity productId quantity = 
    liftF (UpdateQuantity (productId, quantity, id))

let getCart = 
    liftF (GetCart id)

let checkout = 
    liftF (Checkout id)

// 使用 DSL 撰寫業務邏輯
let addMultipleItems items = monad {
    let! cart = getCart
    do! items |> List.iterM (fun (id, qty) -> addItem id qty)
    let! updatedCart = getCart
    return updatedCart
}

let complexWorkflow = monad {
    do! addItem "P001" 2
    do! addItem "P002" 1
    let! cart = getCart
    printfn "Cart after adding: %A" cart
    do! updateQuantity "P001" 3
    do! removeItem "P002"
    let! order = checkout
    return order
}
```

### 解釋器：執行 DSL

```fsharp
// 定義解釋器型別
type CartInterpreter<'a> = 
    CartCommand<'a> -> 'a

// 純函數式解釋器（狀態）
let interpretPure initialState = 
    let rec interpret state = function
        | Pure x -> (x, state)
        | Free cmd ->
            match cmd with
            | AddItem (id, qty, next) ->
                let newState = Map.add id qty state
                interpret newState (next ())
            | RemoveItem (id, next) ->
                let newState = Map.remove id state
                interpret newState (next ())
            | UpdateQuantity (id, qty, next) ->
                let newState = Map.add id qty state
                interpret newState (next ())
            | GetCart next ->
                interpret state (next state)
            | Checkout next ->
                let order = { Id = Guid.NewGuid(); Items = state |> Map.toList; Total = 0.0 }
                interpret state (next order)
    
    fun program -> interpret initialState program

// 非同步解釋器（Async）
let interpretAsync (db: IDatabase) = 
    let rec interpret = function
        | Pure x -> async { return x }
        | Free cmd ->
            match cmd with
            | AddItem (id, qty, next) -> async {
                do! db.AddToCart(id, qty)
                return! interpret (next ())
            }
            | RemoveItem (id, next) -> async {
                do! db.RemoveFromCart(id)
                return! interpret (next ())
            }
            | UpdateQuantity (id, qty, next) -> async {
                do! db.UpdateQuantity(id, qty)
                return! interpret (next ())
            }
            | GetCart next -> async {
                let! cart = db.GetCart()
                return! interpret (next cart)
            }
            | Checkout next -> async {
                let! order = db.Checkout()
                return! interpret (next order)
            }
    
    interpret

// 使用
let program = complexWorkflow

// 使用純解釋器測試
let initialState = Map.empty
let result, finalState = interpretPure initialState program
printfn "Result: %A" result
printfn "Final state: %A" finalState

// 使用非同步解釋器執行
let asyncResult = interpretAsync realDb program |> Async.RunSynchronously
```

### Free Monad 的優勢

1. **測試性**：可以用純解釋器測試業務邏輯，不需 mock
2. **關注點分離**：業務邏輯（What）與執行（How）分離
3. **可組合性**：DSL 操作可以自由組合
4. **多種解釋器**：可以為同一 DSL 提供多種執行方式（測試、生產、模擬）

---

## 8.8 效能調校與診斷

### 常見效能瓶頸

1. **過度使用計算表達式**
```fsharp
// 不推薦：在迴圈中使用計算表達式
for i in 1..1000000 do
    let! result = asyncResult { return i * 2 }

// 推薦：批量處理
let! results = 
    [1..1000000] 
    |> List.map (fun i -> async { return i * 2 })
    |> Async.Parallel
    |> AsyncResult.liftAsync
```

2. **不必要的 Transformer 堆疊**
```fsharp
// 如果只需要 Async<Result<...>>，不需要完整的 ReaderT+StateT
type SimpleApp<'a> = EitherT<Async, 'a, Error>

// 只在需要時才添加更多 Transformer
```

3. **大型資料結構的頻繁複製**
```fsharp
// StateT 每次修改都會複製整個狀態
// 對於大型狀態，考慮使用可變引用（在受控範圍內）
type AppState = { mutable Inventory: Map<string, int> }
```

### 效能診斷工具

```fsharp
// 測量執行時間
let measureTime operation = monad {
    let sw = System.Diagnostics.Stopwatch()
    sw.Start()
    let! result = operation
    sw.Stop()
    printfn "Operation took %d ms" sw.ElapsedMilliseconds
    return result
}

// 使用
let result = measureTime (complexOperation)

// 使用 MiniProfiler 或其他工具
let profile name operation = monad {
    use! _ = MiniProfiler.Current.Step(name)
    return! operation
}
```

### 記憶體優化

```fsharp
// 使用結構化資料而非類別
[<Struct>]
type CartItem = {
    ProductId: string
    Quantity: int
}

// 使用陣列而非列表（效能關鍵路徑）
let processItems (items: CartItem[]) = ...

// 避免大型不可變資料結構的頻繁複製
// 考慮使用 FSharp.Collections.HashSet 或 System.Collections.Immutable
```

---

## 8.9 總結與未來方向

### 學習旅程回顧

| 課數 | 主題 | 核心收穫 |
|------|------|----------|
| 1 | 基礎 | 理解計算表達式的直覺 |
| 2 | 自定義 Builder | 實作 Option 和 Result |
| 3 | 進階模式 | Reader、State、Validation |
| 4 | 效果組合 | AsyncResult 組合 Builder |
| 5 | 設計模式 | 最佳實踐和測試 |
| 6 | FSharpPlus | 類型類和通用抽象 |
| 7 | Transformer | 優雅的效果堆疊 |
| 8 | 實戰 | 完整應用和進階主題 |

### 關鍵原則

1. **漸進式採用**：從簡單的計算表達式開始，需要時再引入複雜抽象
2. **型別優先**：讓型別指導設計，用型別編譯時捕捉錯誤
3. **可組合性**：設計小的、可組合的抽象
4. **效能意識**：理解抽象的開銷，在關鍵路徑做出權衡

### 進階學習資源

1. **書籍**
   - "Domain Modeling Made Functional" by Scott Wlaschin
   - "F# for Fun and Profit" (線上)
   - "Category Theory for Programmers" by Bartosz Milewski

2. **函式庫**
   - FSharpPlus - 類型類和 Transformer
   - FsToolkit.ErrorHandling - 實用的組合 Builder
   - Giraffe - Web 框架
   - Saturn - 另一種 Web 框架選擇

3. **社群**
   - F# 軟體基金會 (fsharp.org)
   - F# Slack 頻道
   - /r/fsharp Reddit

### 最後的建議

```fsharp
// 記住：優雅不等於複雜
// 簡單的程式碼往往比"聰明"的程式碼更好

// 好：清晰的業務邏輯
let processOrder order = asyncResult {
    let! validOrder = validateOrder order
    let! payment = processPayment validOrder
    let! inventory = updateInventory validOrder
    return createOrder validOrder payment inventory
}

// 不好：過度抽象的程式碼
let processOrder order = 
    Kleisli(validateOrder) 
    >=> Kleisli(processPayment) 
    >=> Kleisli(updateInventory) 
    >=> Kleisli(createOrder)
    <*> order

// 找到適合你團隊的平衡點
```

### 結語

計算表達式和 Monad Transformer 是強大的工具，但它們只是工具。**真正的價值在於它們如何幫助你編寫更正確、更可維護、更可組合的程式碼**。

無論你選擇使用內建計算表達式、自定義 Builder，還是完整的 FSharpPlus 生態系，重要的是理解每種抽象的成本和收益，並在適當的場景做出明智的選擇。

現在，你已經準備好在真實世界中應用這些知識了！

---

*課程結束*

## 附錄：練習題解答

（此處可包含各課練習題的參考解答）

## 附錄：術語表

| 術語 | 說明 |
|------|------|
| 計算表達式 | F# 的語法糖，用於簡化 Monad 操作 |
| Monad | 一種抽象，允許串接帶有上下文的計算 |
| Functor | 支援 map 操作的型別 |
| Applicative | 支援 apply 操作的型別 |
| Monad Transformer | 組合 Monad 的工具 |
| 類型類 | 一種臨床多態機制 |
| SRTP | 靜態解析型別參數 |

---

*感謝你完成這份教科書！希望你在 F# 函數式編程的旅程中獲得樂趣和成長。*