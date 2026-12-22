---
name: 團隊請假／出差登記 LIFF
version: 2.0 (2026-12-23，對應表單 v0.6.0)
colors:
  neutral: 冷石墨灰（帶一點藍），全站只用這一組
  light:
    bg: "#f6f7f9"
    surface: "#ffffff"
    raise: "#eef1f5"      # 分段按鈕底、步進按鈕
    line: "#dde2e8"
    line-strong: "#c5ccd6"
    ink: "#0f1419"
    muted: "#5b6574"      # 對 bg 5.5:1
    faint: "#9aa3b0"      # 只用在停用、裝飾
    primary: "#1f6feb"    # 唯一強調色；白字 4.6:1
    primary-soft: "#e3edff"
  dark:
    bg: "#0b0d10"         # 近黑石墨，和圖文選單同色系
    surface: "#12151a"
    raise: "#181c22"
    line: "#232831"
    line-strong: "#333a45"
    ink: "#e6e9ee"
    muted: "#8b94a3"      # 對 bg 6.4:1
    primary: "#4d94ff"    # 文字、線條、刻度用
    primary-btn: "#2a6ff0" # 實心按鈕、選取日期底色；白字 4.5:1
    primary-soft: "#16294a"
  semantic: { danger: "#c62828 / #f87171", warning: "#9a5b00 / #f5b544", ok: "#12805c / #34d399" }
  category:   # 只用在小色塊、清單左側色條
    特休: primary
    未住院病假: "#c2185b / #f472b6"
    補休: warning
    有薪事假: "#00796b / #2dd4bf"
    國內出差: "#6d28d9 / #a78bfa"
typography:
  text: "Noto Sans TC" 400/500/600
  numbers: "JetBrains Mono" 500/600 — 月曆日期、天數讀數、期間、版本號，一律 tabular-nums
  size: { body: 15px, label: 13px, title: 20px, readout: 36px }
spacing: [4, 8, 12, 16, 20, 24, 32]
rounded: { control: 8px, card: 12px, chip: 6px }
elevation: { light: "card 1px 陰影；浮層 12px/32px", dark: "不用陰影，改用 1px 線框" }
---

## 方向：儀表面板
延續 12/14 圖文選單定下的「簡約、成熟穩重、科技」：石墨底、細線分隔、整頁只有一種電光藍。
科技感來自結構，不靠發光和漸層：等寬數字、刻度、四角標記、細線。在 LINE 裡一隻手幾秒鐘填完，可讀性優先。

## 規則
- 強調色只有藍色一種。藍色出現的地方：送出按鈕、選取中的日期、目前分頁底線、欄位標題前的刻度、選取中的選項外框、今天的四角框、天數讀數的角標。
- 數字一律用等寬字：月曆、天數、期間、清單裡的天數。
- 四角標記只用在兩處：月曆的「今天」、天數讀數。不要加到卡片上。
- 背景格線只在頁首 360px 內，往下淡出到 0，透明度 ≤ 5%。內容區不鋪格線。
- 清單卡片左側 3px 色條分類別：請假＝藍、國內出差＝紫。只有清單卡片有色條。
- 選取狀態：外框 1px 藍＋內側 1px 藍（等於 2px 邊），底色換成 primary-soft；不換成整塊實心，避免和送出按鈕搶。
- 分頁用底線指示，不用膠囊。分段選項（類別、地區、時段）用凹槽＋選中浮起。
- 送出狀態：結果卡頂端一條線，送出中是藍色掃描線，完成變綠色＋狀態燈。
- 每個畫面只有一顆實心主按鈕（送出／確認綁定）。
- 不用：紫藍漸層、漸層文字、外發光、毛玻璃卡片（只有底部送出列用模糊底，為了蓋住捲動內容）。
- 深色：近黑分三層（bg / surface / raise），用線框代替陰影。
- 觸控 ≥ 44px；動畫 ≤ 220ms、只動 transform/opacity，尊重 reduced-motion。

## 與通用規範的差異
頁面放在 GitHub Pages、沒有建置流程，所以是單一 HTML + CSS 變數，沒有 React / Tailwind / shadcn；圖示是內嵌的 Lucide 線條 SVG。

## 品味紀錄
- 2026-12-14 圖文選單：「有點普通」→ 改簡約、穩重、科技；「圖示大一點，字少一點」。
- 2026-12-22 專案管理工具：只換底色不算改版，要有一套規範。
