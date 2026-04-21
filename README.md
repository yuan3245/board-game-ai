# Minimax Game AI

一個以 **Minimax 演算法 + Alpha-Beta Pruning 實作的小遊戲 AI，用 C++ 撰寫，為 **NYCU AI Term Project** 的成果。程式可在 60 秒內搜尋到 **7 層 (步)** 深度，並在課程舉辦的 **64 人錦標賽中進入最終名次第一梯隊**(前幾名)。

## 遊戲規則

這是一個雙人零和遊戲，棋盤為 3×3 的正整數方陣。

- 每回合玩家選擇一個 **row (0–2)** 或 **column (3–5)**，將該 row/column 中的所有數字同時減去 **1、2 或 3**
- 減去後的數字不能為負（亦即不能減超過該 row/col 的最小值）
- **遊戲結束條件**：
  1. 任何一個 row、column 或對角線全部變成 0 — 造成此情況的玩家獲得 **−15 reward**
  2. 每個 row 和每個 column 都至少包含一個 0（dead end）— 造成此情況的玩家獲得 **+7 penalty**
- **勝負判定**：玩家累計減去的總 cost 越小越好。

## AI 設計

### 搜尋策略：Minimax + Alpha-Beta Pruning

由於目標是最小化 cost（而非最大化傳統意義上的分數），演算法做了一個直觀的對應：

- **我方回合** → `min` 層（希望自己的 cost 最小）
- **敵方回合** → `max` 層（希望我方的 cost 最大，同時考慮敵方自己的 cost）

搜尋深度為 **7 層**，並搭配 **alpha-beta 剪枝**以大幅降低搜尋空間。

### Heuristic Function

Heuristc函數直接以遊戲規則中的 cost 為基礎建構：

- 從 root 開始遞迴搜尋到 final state，沿路累加我方每一步的 cost
- 抵達 final state 時，依結束條件加上 reward (−15) 或 penalty (+7)
- 往上 trace 回填每層的 heuristic
  - 我方 (min) 回合：選擇 heuristic 最低的分支
  - 敵方 (max) 回合：選擇「heuristic − 該步 cost」最高的分支

這讓 heuristic 與實際遊戲 cost 的意義一致，在實作上會更直觀。

## 成果

| 項目 | 結果 |
| --- | --- |
| 搜尋深度 | 7 步 (60 秒內) |
| Completeness | 30 / 30（滿分，無違規、無超時） |
| Ranking | 30 / 30（第一梯隊，對應賽制 layer 8–11） |
| 程式語言 | C++ |

賽制圖（紅線為本專案 AI 的晉級路徑）：

- [Winners' Bracket](./docs/winners_bracket.png)
- [Losers' Bracket](./docs/losers_bracket.png)
- [評分標準](./docs/scoring_criteria.txt)

## 如何編譯與執行

```bash
g++ -std=c++11 -O2 -o ai main.cpp
./ai
```


## 檔案結構

```
.
├── main.cpp       AI 主程式（含 minimax、alpha-beta、遊戲迴圈）
├── report.pdf     專案報告：演算法設計、heuristic、動機、挑戰、心得
├── README.md      本文件
├── .gitignore
└── docs/
    ├── winners_bracket.png    錦標賽勝部賽程
    ├── losers_bracket.png     錦標賽敗部賽程
    └── scoring_criteria.txt   評分細則
```

## 技術重點

- **C++11**
- **Adversarial Search**：Minimax 演算法
- **Alpha-Beta Pruning**：將可行搜尋深度從 3–4 層提升到 7 層
- **Heuristic Design**：直接以遊戲 cost 作為heuristic value ，降低設計複雜度

## 專案心得

更詳細的設計想法、改善過程與心得，請參考 [report.pdf](./report.pdf)。
