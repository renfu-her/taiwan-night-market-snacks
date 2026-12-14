# Taiwan Night Market Snacks（臺灣夜市小吃）

[English](README.md) | 繁體中文

**臺灣夜市橫向捲軸** — 一款以臺灣夜市為背景的橫向捲軸像素遊戲。

目前版本：**v0.2.1**（2026-12-14）

在夜市裡一路跑，收集隨機產生的小吃，拿夜市武器打敵人，喝珍珠奶茶補血，
再打倒三位食物 BOSS：大雞排王、大香腸王、大牛排王。

使用 [pixelcore](https://github.com/xikhar/pixelcore) skill 建立。

直接在瀏覽器玩：https://renfu-her.github.io/taiwan-night-market-snacks/
姊妹作：[Taiwan Night Market FPS](https://github.com/renfu-her/taiwan-night-market-fps)
（DOOM 風格第一人稱版，可以直接在瀏覽器玩：
https://renfu-her.github.io/taiwan-night-market-fps/）。

## DEMO 畫面

第一關雞排街，BOSS 是大雞排王。HUD 顯示愛心、小吃、分數、
武器欄和 Auto 標示。

![DEMO：第一關雞排街](screenshots/demo-level1.png)

三關 BOSS 全打敗後的結尾畫面，總分 13350、小吃收集 30 個，
下方看得到武器欄和 Auto。

![DEMO：Thanks for Playing 結尾畫面](screenshots/demo-ending.png)

## 目前實際狀況

v0.2.1 可以玩，目前範圍的功能已經完整：

- 主選單：選擇 1P / 2P，再按「開始遊戲」
- 三個關卡，每一關都有自己的 BOSS
- 路上有會攻擊的敵人
- 小吃每次隨機產生（種類和位置都隨機）
- 補血道具
- 4 種可以選擇的夜市武器，Auto 自動攻擊（預設開啟）
- 空白鍵暫停選單：繼續、重新啟動、回主選單、Auto 開關設定
- 破關結尾：「Congratulations!」從畫面中間彈出，接著「Winner」，
  然後捲動製作人員列表
- 800×450（16:9）呈現，手機上等比例縮小
- 合成音樂和音效（Web Audio，不需要音檔）
- 手機觸控操作

v0.2.1 遊戲本體就在這個 repo 裡，是一個單一檔案 `index.html`
（從 Muse 裡開發遊戲的網頁 artifact 匯出）。遊玩方式：用瀏覽器打開
`index.html`，或是用任何靜態檔案伺服器開啟這個資料夾，例如：

```sh
python3 -m http.server 8000
# 然後打開 http://localhost:8000/
```

不需要 build，也不需要安裝任何套件。

## 關卡與 BOSS

| 關卡 | 場景 | BOSS | 需要踩／打幾下 |
| --- | --- | --- | --- |
| 第一關 | 雞排街 | 大雞排王 | 5 |
| 第二關 | 香腸巷 | 大香腸王 | 7 |
| 第三關 | 牛排廣場 | 大牛排王 | 9 |

BOSS 會衝刺、跳躍震地、散射攻擊。BOSS 戰時，畫面上方中央會顯示
BOSS 名稱和血條。

三位 BOSS 長得完全不一樣，不只是換顏色：大雞排王是寬扁金黃色炸雞排，
酥脆麵衣、椒鹽粉點點、小骨頭、歪戴王冠；大香腸王是細長彎曲的紅棕色
烤香腸，S 形身體盤在地上，有烤痕、戴廚師帽、手拿蒜頭；大牛排王是
厚重深紅色牛排，奶油色脂肪邊、白色油花、T 骨、戴王冠，手拿叉子和
牛排刀，體型最壯。碰撞範圍也跟著各自體型走。

路上的敵人會追玩家，辣椒射手會發射投射物，衝刺小怪會蓄力衝刺。
碰到敵人扣 1 顆愛心（共 5 顆，2P 共用），並且擊退、短暫無敵。

## 操作方式

| 動作 | 1P | 2P |
| --- | --- | --- |
| 移動 | A / D（1P 也可以用方向鍵） | ← / → |
| 跳躍 | W | ↑ |
| 攻擊 | F 或 J | L |
| 切換武器 | Q | . |
| 開關武器 Auto | T | / |
| 暫停 | 空白鍵 | 空白鍵 |

手機：畫面按鈕移動、跳躍、攻擊（控制 1P）；點 HUD 上的武器格選擇武器，
點 Auto 標示開關 Auto。

## 戰鬥：踩踏與武器

敵人和 BOSS 有兩種打法：

1. **踩踏** — 跳起來踩在它頭上。
2. **武器攻擊** — 撿夜市的東西當武器，角色手上會真的拿著選中的武器。

夜市裡可以撿到的武器：

| 武器 | 類型 | 說明 |
| --- | --- | --- |
| 糖葫蘆串 | 近戰揮擊 | 平衡型 |
| 烤香腸串 | 刺擊 | 範圍最長 |
| 套圈圈 | 投擲 | 遠距離攻擊 |
| 烤玉米 | 快速揮擊 | 使用次數最多 |

撿到的武器會收進武器欄，不會把舊的丟掉；同種武器次數疊加。
HUD 顯示帶著的所有武器，選中的會亮起，並顯示剩餘次數。
一把用完自動切換到下一把。沒有武器的時候，攻擊是空手揮拳。

### Auto 自動攻擊

武器**預設就是 Auto**：敵人或 BOSS 進入選中武器的攻擊範圍時，
角色會自動攻擊，一樣遵守冷卻時間和次數消耗。範圍內沒有目標時，
不會亂揮浪費次數。Auto 不會幫你移動或跳躍，走位和踩踏還是自己控制。

Auto 可以在設定裡關閉（主選單或暫停選單，2P 兩人各自開關）。
關閉後變成手動攻擊，而且會記住：換關、同一局重新啟動都維持手動；
回主選單開新局才照主選單設定，預設是開啟。HUD 會一直顯示目前是
Auto 還是手動。

## 小吃與補血

每一關每次隨機產生 10 個小吃——珍珠奶茶、香雞排、糖葫蘆、香腸、
牛排等——種類和位置隨機，只出現在跳得到的地面和平台上。

補血道具是夜市飲品，旁邊有粉紅色「+1♥」徽章，和計分小吃很好區分：
珍珠奶茶、冬瓜茶、檸檬愛玉。每一關 3 個，包含 BOSS 戰前 1 個，
打敗敵人也有機會掉落。吃到補 1 顆愛心，上限 5 顆；滿血時改給 150 分。

## 破關結尾

打贏第三關大牛排王後，播放結尾序列：

1. **Congratulations!** 從畫面正中間小到大彈出，有星星和煙火
2. **Winner** 大字加王冠在中間登場
3. 捲動製作人員列表，寫有哪些人、負責什麼：

   - Game Design / Director — Ren
   - Programming / Pixel Art / Music — 阿晶 (Muse)
   - Level Design — Ren & 阿晶
   - Boss Design — 三位 BOSS 王
   - Engine / Skill — pixelcore
   - Special Thanks — 臺灣夜市的小吃攤販們
   - Thanks for Playing!

名單捲完後顯示總分和小吃收集，並有「再逛一次」和「回主選單」選項。

## 如何建立

這個遊戲是使用 [pixelcore](https://github.com/xikhar/pixelcore) agent skill
（本機安裝版本 0.2.0）一步一步迭代建立的，pixelcore 是用來做像素遊戲、
橫向捲軸和像素動畫的 skill。

老實記錄建立過程：

1. **第一版原型（pixelcore 引擎）** — 單一關卡的夜市，6 個攤位、
   收集 10 個小吃。打包成單一 HTML 檔案時，使用 pixelcore WebGL 引擎
   透過 `data:` import map 載入，結果在預覽畫面一片黑：只有 HTML 觸控
   按鈕出現。當時程式邏輯測試有過，但沒有實際看過畫面——這才是流程上
   真正的錯誤。
2. **重做（Canvas 2D）** — 遊戲改用純 Canvas 2D 和 inline script，
   做成 Muse 的網頁 artifact，不用 WebGL、外部模組或 import map。
   之後每一次修改都用實際截圖（桌機和手機）加程式測試驗證。
3. **畫面呈現** — 改成 800×450（16:9），內部就用這個解析度渲染，
   不是用 CSS 放大，所以比較清晰；小螢幕等比例縮小。
4. **遊玩錄影** — 錄了 15.6 秒完整遊玩 MP4（全收集 10/10、總分 1100、
   有音樂和音效），並發到 Instagram 和 Threads。pixelcore skill 自己的
   `record` 錄影功能在這個環境跑不起來，因為 headless Chrome 無法啟動
   （瀏覽器啟動政策限制），所以影片是用等效的逐幀渲染完成的，畫面和
   遊戲一致。這個限制到現在還在：pixelcore 的 Chrome 截圖／錄影腳本
   在這個環境無法執行，畫面驗證改用在瀏覽器打開遊戲確認。
5. **v0.2.0 改版** — 依照製作人的要求一步一步加上：三個關卡與 BOSS、
   會攻擊的敵人、隨機小吃、1P / 2P 主選單、空白鍵暫停（繼續／重新啟動）、
   Congratulations / Winner / 製作人員列表結尾、補血道具、4 種夜市武器
   （和踩踏並存）、武器選擇與武器欄、Auto 預設開啟並可在設定關閉。
6. **v0.2.1**（2026-12-14）— 三位 BOSS 各自改成完全不同的長相
   （寬扁金黃雞排、盤身紅棕香腸、厚重油花牛排），
   用三位 BOSS 的特寫截圖逐一確認。

每一個功能都用自動化程式測試檢查（例如：踩踏和武器分別打敵人與 BOSS、
補血不超過 5 顆愛心上限、Auto 只在目標進範圍時攻擊、Auto 關閉後換關
仍維持手動），並用主選單、遊玩、暫停、結尾畫面的截圖確認。

## 技術

- Canvas 2D 渲染，內部解析度 800×450
- 純 JavaScript，遊戲本體不需要 build
- Web Audio 合成音樂和音效
- [pixelcore](https://github.com/xikhar/pixelcore) skill 像素遊戲流程
  （Node ≥ 22 和 ffmpeg 可用；Chrome headless 腳本在這個環境被擋，見上）

## 製作人員

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Level Design — Ren & 阿晶
- Boss Design — 大雞排王、大香腸王、大牛排王
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
- Special Thanks — 臺灣夜市的小吃攤販們

Thanks for Playing!
