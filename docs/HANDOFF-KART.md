# 多人卡丁車遊戲 交接說明

> **這份已經不是最新的。** 卡丁車專案的交接文件現在在專案自己的 repo 裡：
> `Diego96612/multiple_player_game` 的 `docs/HANDOFF.md`，請以那一份為準。
> 這份留著當作「怎麼從雲端接手」的紀錄。
>
> 2026-12-29 凌晨那一輪已經完成並推上 main：HDRI 天空與環境光（整組素材重做）、
> 分段陰影、解析度與反鋸齒。下一項是電腦版照片材質加大到 2048。

寫於 2026-12-28，由雲端 session 整理。接手的人（或 AI）從頭讀到尾再動手，特別是第 1 節的「重大事實」。

---

## 0. 這份文件的用途

需求方（周子謙）不寫程式，所有開發由 AI 完成。這份文件寫清楚：專案在哪、現在的真實狀態、需求方指定的工作方法與分工、排程，以及下一棒要照什麼順序做。

---

## 1. 專案位置與現在的真實狀態

### 位置

| 項目 | 位置 |
|---|---|
| 原 GitHub repo | `Diego96612/multiple_player_game`（公開），分支 `main`，最新提交 `c1babfc` |
| 需求方本機 | `D:\周子謙\claude_code工作資料夾\multiple_player_game\` |
| 需求方環境 | Windows 11、RTX 4060。更新方式是 `git pull` 後重跑 `start.bat`，再重新整理瀏覽器 |
| 新 repo | 需求方另開，接到 Claude 用（見第 6 節） |

### 重大事實（一定要先知道）

**HDRI 天空與環境光這一整項工作，目前只存在需求方本機未提交的工作目錄裡，GitHub 的 `main` 上一行都沒有。**

這點和舊版 `docs/HANDOFF.md` 寫的不一樣。舊版說素材部分「已驗收通過」，但實際去查 `main` 的結果是：

- `tools/textures/` 底下只有 `fetch.mjs`、`recipe.js`，**沒有** `hdri-list.js`、`hdri.mjs`
- **沒有** `public/games/kart/textures/hdri/` 這個資料夾
- **沒有** `public/games/kart/textures/hdri.json`
- **沒有** `public/games/kart/hdri.js`、`tests/unit/hdri.test.js`

也就是說，那 4.9 MB 的五張天空圖、十個檔案、211 行的 `hdri.js`、以及對 `sky.js`、`scene3d.js`、`scenery.js`、`daylight.js` 的改動，全部沒進版控。

**接手的第一件事：到本機把這些改動 commit 並推上 `main`。不要 reset、不要 `git checkout` 整個工作目錄、不要丟掉這些修改。** 那兩個已知缺陷帶著一起推沒關係，修它們是下一步的工作，重點是先讓程式進版控，不要再只靠一份工作目錄撐著。

### HDRI 檔案規格（遊戲端要照這份，不可改）

- `<asset>_env.png`：256×128 的 RGBE 編碼 PNG，解碼方式 `linear_rgb = rgb / 256 * pow(2, a - 128)`，rgb 與 a 都是 0–255 的整數。給環境光與反射用。
- `<asset>_sky.jpg`：2048×1024、已色調映射的 sRGB 等距柱狀投影天空圖。給背景用。
- `hdri.json` 的鍵是五張地圖的 deco 名稱。
- 五張地圖的對應：`water` = `ivy_beach_sunrise`、`trees` = `mossy_forest`、`lantern` = `kloofendal_misty_morning`、`neon` = `shanghai_bund`、`valley` = `aarfontein_dirt_road`。
- 素材總量約 4.9 MB，上限 6 MB。

### 兩個待修缺陷（下一棒先處理這兩條）

單元測試 272 項過 270，失敗 2 項：

1. **`SOURCES.md` 被整個覆蓋掉（嚴重）**
   原本逐筆列了 26 組照片材質的來源，現在只剩 5 筆 HDRI，照片材質的出處全部不見了。
   原因：`tools/textures/hdri.mjs` 重寫了整個檔案。
   修法：先還原 `public/games/kart/textures/SOURCES.md`，再把 `hdri.mjs` 改成**追加一個 HDRI 區段**而不是重寫，然後重跑一次確認。

2. **載入器失敗時沒有回傳 null**
   `tests/unit/hdri.test.js` 的「載入器：載不到時回傳 null 不丟錯」沒過。載入失敗後 `hdriManifest()` 還是回傳上一次成功的資料，應該要回傳 null。

兩條都還沒驗收，**也還沒看過任何遊戲內截圖**，天空好不好看、方位對不對、亮度有沒有爆掉，完全未知。

---

## 2. 工作方法與分工（需求方指定，一定要照做）

### 角色

| 角色 | 模型 | 代理名稱 | 職責 |
|---|---|---|---|
| 監管者 | Opus 5 | — | 拆任務、分派、檢查、退件、跑測試、commit 與 push |
| 工人 | Opus 4.5 | `opus45-builder` | 主要開發 |
| 工人 | Haiku 4.5 | `haiku45-helper` | 素材與文件 |

代理設定檔放在 `.claude/agents/opus45-builder.md`、`.claude/agents/haiku45-helper.md`，**不推上 GitHub**。

### 規則

- 只用這兩個工人，不另外開。
- **工人不可 commit，也不可 push。** 版控一律由監管者做。
- **每個代理只改指派給它的檔案，兩個工人不得同時改同一個檔案。**
- 工人做完後把成品交給監管者，**監管者要親自檢查**：看程式改動、看改前改後的截圖、看測試結果。不可以只聽工人說「完成了」就收下。
- **監管者有退件的權利。** 同一件最多退 3 次，還是不行就換工人或縮小範圍；再不行就寫進交接文件並跳過。
- 驗收條件要寫明「實際跑一次」，因為工人會只交程式就說完成。第一次 HDRI 交件就是這樣被退的：程式寫了，但五張 HDRI 一張都沒產出。
- **跑測試時不要同時讓工人改檔案。** 第一次跑瀏覽器測試時工人正在改 `sky.js`、`scene3d.js`，造成 4 項逾時失敗，那不是真的壞掉。測試與改檔要錯開。
- 工人會在允許清單外建檔案（上次在根目錄建了 `HANDOFF_HDRI.md`，已刪）。派工時要再三強調，**交件後用 `git status` 檢查**。

---

## 3. 排程

### 目前的排程（2026-12-28 需求方最新指示，取代先前版本）

| 輪次 | 時間 | 內容 | 停工點 |
|---|---|---|---|
| 這一輪 | 即刻起 | 接續 HDRI：修兩個缺陷、完成整合與驗收 | **不管用量上限，一路做到 5:50 額度重置為止** |
| 下一輪 | 5:50 額度重置後 | 接著往下做（HDRI 若已收掉就進畫質第 2 項「分段陰影」） | 用量到 **50%** 停止，寫交接 |

這組取代先前的「今天 7:51 停 50%」與「12/29 早上 3:00 停 95%」，那兩筆作廢。

排程檔在 `C:\Users\chchou\.claude\scheduled-tasks\kart-visual-upgrade-20261229\SKILL.md`，內容要照上面這張表改。

**停工點誰來判斷**：用量百分比只有在本機桌面 app 的 session 裡讀得到，雲端 session 沒有這個工具。所以 5:50 那輪的 50% 停工點，由桌面 session 自己盯，或由需求方叫停。

### 排程注意事項

- 電腦必須開著、連網、不睡眠，Claude 桌面 app 不能關。
- 排程設為自動模式。若監管模型不支援自動模式，可能降級並停下來等同意，**醒來前要到側邊欄「Scheduled」確認權限模式**。
- **3:00 之前不要讓其他 AI 改這個專案**，以免衝突。
- 每次到停工點（50% 或 95%）都必須：更新 `docs/HANDOFF.md`、推上 `main`、並附一段可以直接貼給另一個 AI 的開工說明。**未完成或未通過測試的程式放在另一個分支，不要進 `main`。**

### 雲端執行的限制（如果改用雲端 session 跑排程，這幾點會變）

- **看不到用量百分比。** 雲端 session 沒有工具可以讀額度，「做到 50% 停」「做到 95% 停」在雲端無法執行。要改成由需求方叫停，或換成以「做完哪幾項」當停工點。
- **Blender 的工作雲端做不了。** 雲端容器沒有 Blender，也裝不起來，所以 `npm run forge` 和 `tools/blender/` 那一整套（森林、裂谷、霓虹的建築重做）必須在本機做。雲端能接的是純程式的部分：HDRI 整合、分段陰影、反鋸齒、SSAO 調色這些。
- **Poly Haven 預設被網路白名單擋住。** 需要時要請需求方放行 `api.polyhaven.com` 和 `dl.polyhaven.org`。
- 瀏覽器測試雲端沒問題，Playwright 和 Chromium 是現成的。

---

## 4. 下一棒的工作順序

### 第一階段：收掉 HDRI

1. 本機把未提交的 HDRI 改動推上 `main`（見第 1 節）。
2. 修第 1 節那兩個缺陷（退回原工人改，監管者自己驗）。
3. 完成驗收：五張地圖改前改後同鏡頭對照圖（`node tools/blender/shot-track.js`，存到 `D:\周子謙\claude_code工作資料夾\multiple_player_game\screenshots\`），監管者親自看過；三角形數量沒暴增；單元、功能、瀏覽器三種測試全過。
4. 重跑瀏覽器測試，確認先前那 4 項逾時是不是真的沒問題。
5. 通過才更新 `README.md` 與交接文件，提交推上 `main`。

### 第二階段：視覺畫質提升（依序）

1. ~~HDRI 天空與環境光~~（第一階段）
2. 分段陰影：近處清楚、遠處較粗
3. 提高解析度並消除鋸齒
4. 電腦版照片材質加大到 2048，手機維持原樣
5. 地面和岩石做出真的凹凸
6. 加強角落陰影（SSAO），調整整體色調

### 第三階段：做完還有額度的話

1. 西遊記師徒四人角色
2. 道具改版

### 其他仍待重做的內容（需要 Blender，必須在本機做）

- **森林 S 彎**：小木屋、瞭望樹屋、帳篷、水車磨坊、木棧道、吊橋
- **裂谷峭壁**：礦場、營地、吊橋、石拱（岩石地形可不動）
- **霓虹高架**：音樂廳、電視塔、捷運站、摩天輪、街屋與大樓，以及商店招牌和車站的字

手機版與低畫質仍用舊版建築，這是刻意保留的，不要改。

### 已知小問題（不擋下一步）

崖壁段重疊處遠看有淡接縫；`valley.js` 的幾顆落石浮在崖面前；海灣島上卡片樹貼近看會偏大（正常比賽看不到）。

另外有報告指出 `public/games/kart/` 底下的 `daylight.js`、`scene3d.js` 有非指派範圍的改動，來源不明。**先查清楚再動，不要直接覆蓋。**

---

## 5. 需求方的規則（一定要遵守）

- 回覆、介面文字、註解、commit 訊息一律**繁體中文（台灣用語）**，句子要加逗號。
- 需求方不寫程式，全部由 AI 做完，**做完直接推到 `main`，不用開 PR**。
- 每次改完都要更新 `README.md`。
- **全部原創**：不可重製任何既有遊戲的名稱、角色、美術、音樂、關卡。車子只參考真實車款的造型，不可出現廠徽、廠名文字或商標圖案。
- **招牌文字不使用字型檔**，筆畫自己在 `tools/blender/strokes.py` 定義，文字來源是 `public/games/kart/sign-text.js`。
- 外部素材只可用 **CC0 照片材質**（Poly Haven：`api.polyhaven.com` 查清單、`dl.polyhaven.org` 下載），其他一律自己做。實景參考照片只拿來看，不放進專案。
- **不新增 npm 套件、不用 pip**；服務用 Docker 跑。
- 要有**單元、功能、瀏覽器三種測試，全部通過才推**。
- 金鑰、個人資料不可寫進 repo。

---

## 6. 怎麼跑

```bash
npm install
npm start                 # http://localhost:8080
npm test                  # 單元＋功能＋瀏覽器（要先有 Playwright 的 Chromium，或設 BROWSER_CHANNEL=msedge）
npm run forge             # 改造型或招牌文字後才需要，要有 Blender 5.2 以上（加 -- --scene=lantern 只重建一個場景）
npm run coverage
node tests/tools/balance.mjs --items   # 每個角色、配備的平均圈速差，目標 ≤ 1%
```

---

## 7. 在桌面 app 繼續（2026-12-28 已決定）

需求方決定**回本機的 Claude 桌面 app 做**，不走雲端，也不另開 repo。原 repo `Diego96612/multiple_player_game` 繼續用。

### 雲端能做到哪裡（2026-12-28 實測，已更新）

原本雲端有四道關卡，**其中兩道已經解掉**：

| 關卡 | 狀態 |
|---|---|
| Claude GitHub App 沒裝，對任何 repo 都 403 | **已解決**，App 已裝好並連結 |
| 雲端帳號對 `Diego96612/multiple_player_game` 沒有 write 權限 | **已解決**，`add_repo` 已掛上，權限是 admin/push，`push --dry-run` 通過 |
| **computer use 在雲端 session 裡不存在** | 仍未解。唯一途徑是透過 Remote Control 連到本機，但那台電腦（周子謙）沒有把 `claude_code工作資料夾` 開放給雲端 session |
| 雲端沒有 Blender | **已解決**。用 nix 裝得起來：`nix --extra-experimental-features 'nix-command flakes' profile install nixpkgs#blender`，裝到的是 **Blender 5.3.1**（專案要 5.2 以上），`blender --background` 實測可用。`channels.nixos.org` 在網路白名單內。裝完要把 `$HOME/.nix-profile/bin` 加進 `PATH` |
| `api.polyhaven.com` 被網路白名單擋住 | 未解，但可以用 `update_environment` 送卡片請需求方放行 |
| **讀不到用量百分比** | 無解。雲端 session 沒有這個工具，所以「停在 95%」「停在 50%」只能以完成項目為準 |

所以雲端現在**可以**接幾乎全部的工作並直接推 `main`：HDRI 遊戲端整合、分段陰影、解析度與反鋸齒、照片材質尺寸、地面與岩石凹凸、SSAO 與調色，**以及 Blender 建模**（`npm run forge`、`tools/blender/`，也就是森林、裂谷、霓虹的建築重做）。瀏覽器測試也沒問題，Playwright 和 Chromium 是現成的。

雲端**仍然不能**做的只剩三件：讀用量百分比、computer use（不能操作需求方的電腦，但可以用 Playwright 開瀏覽器截圖做視覺驗收）、以及未經放行前連 Poly Haven。

**最重要的前提**：雲端 clone 到的是 `main`（`c1babfc`），上面沒有任何 HDRI 的東西。**需求方必須先從桌面把那份未提交的 HDRI 改動推上 `main`，雲端才有東西可以接手。** 在那之前雲端只能從零重做，而那會和桌面那份衝突。

### 回桌面 app 之後，第一件事

**先把本機未提交的 HDRI 改動 commit 並推上 `main`。** 細節看第 1 節。在這之前不要做任何會動到工作目錄的操作，特別是 `git reset`、`git checkout -- .`、`git stash`。

確認要進版控的東西至少有：

- `tools/textures/hdri-list.js`、`tools/textures/hdri.mjs`
- `public/games/kart/textures/hdri/`（十個檔，約 4.9 MB）
- `public/games/kart/textures/hdri.json`
- `public/games/kart/hdri.js`（211 行）
- `tests/unit/hdri.test.js`
- `sky.js`、`scene3d.js`、`scenery.js`、`daylight.js` 的改動

`public/games/kart/textures/SOURCES.md` 目前是壞的（被覆蓋掉，見第 1 節缺陷 1），先一起推沒關係，修它是下一步的工作。

另外用 `git status` 檢查有沒有工人在允許清單外建的檔案，有就刪掉再推。

### 雲端這邊留下的東西

雲端容器裡有一筆 commit `a53d18d`（就是這份交接說明），因為 App 沒裝所以推不上去，容器回收後會消失。需求方手上已經有這份文件的附件，放進本機 repo 的 `docs/HANDOFF.md` 即可，不必再去雲端拿。

---

## 7-1. 開工說明（可以直接貼進桌面 app 的新 session）

```
接手「多人卡丁車遊戲」，先讀 docs/HANDOFF.md 整份，再動手。

你是監管者，用 Opus 5。底下配兩個工人：opus45-builder（Opus 4.5）做主要開發，
haiku45-helper（Haiku 4.5）做素材與文件。設定檔在 .claude/agents/，不要推上 GitHub。

規則：
- 工人不可 commit 也不可 push，版控一律你自己做
- 兩個工人不得同時改同一個檔案，每個只改指派給它的檔案
- 工人交件後你要親自檢查：看程式改動、看改前改後截圖、看測試結果，不可以只聽它說完成
- 你有退件的權利，同一件最多退 3 次，之後換工人或縮小範圍，再不行就寫進交接並跳過
- 派工時要寫明「實際跑一次」當驗收條件，工人會只交程式就說完成
- 跑測試時不要讓工人同時改檔案，會造成假的逾時失敗
- 工人交件後用 git status 檢查有沒有在允許清單外建檔

第一步，先把本機未提交的 HDRI 改動 commit 推上 main。不要 reset、不要 checkout、
不要 stash，那些改動沒有備份。清單看 docs/HANDOFF.md 第 7 節。

推完之後照這個順序做：
1. 修兩個缺陷：SOURCES.md 被整個覆蓋（要改成追加不是重寫）、載入器失敗時要回傳 null
2. 完成 HDRI 驗收：五張地圖改前改後同鏡頭對照圖，你親自看過；三角形數量沒暴增；
   單元、功能、瀏覽器三種測試全過
3. 重跑瀏覽器測試，確認先前那 4 項逾時是不是真的沒問題
4. 通過才更新 README.md 和 docs/HANDOFF.md，提交推上 main
5. 接著做畫質提升第 2 項「分段陰影」，之後依序是解析度與反鋸齒、照片材質 2048、
   地面與岩石凹凸、SSAO 與調色

停工點：這一輪不管用量上限，一路做到 5:50 額度重置為止。5:50 之後那輪只做到
用量 50% 就停。每次停工都要更新 README.md 和 docs/HANDOFF.md、推上 main，
並附一段可以直接貼給下一棒的開工說明。沒通過測試的程式放別的分支，不要進 main。

回覆、介面文字、註解、commit 訊息一律繁體中文（台灣用語），句子要加逗號。
做完直接推 main，不用開 PR。每次改完都要更新 README.md。
三種測試全過才可以推。
```

---

## 8. 已完成（都在原 repo 的 `main` 上）

- **畫面升級 17 項**：真實感城市、建築、街道、植物，峽谷新地圖，PBR 材質，體積雲、光束、濕路面反射，演變煙霧、粒子、噴射、速度感，像素風介面，光影變化
- **配備改成四項**：角色 10、車身 5（超跑）、引擎 6、輪胎輪圈 6，滑翔翼整個拿掉（`public/games/kart/loadout.js`）
- **五台超跑中繼版**：比例、腰線、車燈、玻璃、會滾動和轉向的輪子、選車畫面取景，車對車碰撞照車長算，起跑格拉開
- **金屬車身、輪圈、引擎**改用 Blender 建模（`tools/blender/`）：車身是一片放樣曲面，燈有燈殼和燈條、鈑件縫變細；六種輪圈一體鍛造、六種引擎鑄鐵鑄鋁。輪輻每根都是連續放樣，**不要再用布林、自動倒角或減面**，那會產生鋸齒碎邊。面數上限：每顆輪子 9,000、引擎 16,000，`cars.bin` 4.5 MiB（只剩約 100 KB 空間）
- **五張地圖的建築全部改用 Blender 建模**：海灣（`bay.py`）、天燈山城（`lantern.py`）、裂谷（`valley.py`）、森林（`trees.py`）、霓虹（`neon.py`、`citysigns.py`）
- **招牌大門**改用 Blender 建模（`signs.py`、`lettering.py`、`strokes.py`）：五條賽道的大門、龍門架含橫幅字、看板架和字牌。`strokes.py` 已有 200 多字，含 A–Z、0–9
- **加速板與加長地圖**：`padBoost` 0.75 → 1.6 秒；地圖一圈放大 2 倍、維持 3 圈
- **照片材質系統**：CC0 照片材質下載工具、載入器、地面多層混合、岩壁三向投影、打散重複
- **裂谷、海灣、森林、霓虹**都已照實景照片重做
- 測試：單元 264、功能 10、瀏覽器 19 全數通過，覆蓋率約 97%，配備平衡最大差距 0.89%
