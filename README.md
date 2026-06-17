# broken-wordle

https://hackmd.io/7Y2BVnB0SwuREwvQ7qJncg

2026 資訊營・算法大地的關卡一


簡報在 `slides/`：

- `slides/說明.pdf` — 關卡規則說明
- `slides/題解.pdf` — 解法題解
- 兩份都用 XeLaTeX 編譯，主題前導檔為 `slides/coconut-theme.tex`



## 關卡資訊

請先看上面連結的關卡介紹投影片（或 `slides/` 內的 PDF），和關卡 google sheet

關主分成關主A 和 關主B ，分別在兩個房間裡面，記得把答案表給小隊員

關主流程：

1. 清空各自的 google sheet  頁面
2. 關主 A 用 broken-wordle.py 生成一個謎底，寫到 google sheet 的空白處
3. 關主 B 請小隊員猜題，用 broken-wordle 確認是合法的單字（或是如果很明顯就不用確認） 將題目寫在自己的頁面上
4. 關主 A 看到關主 B 的頁面有猜題後，將單字寫到自己的頁面上，讓小隊員塗色
5. 塗完色後關主 A 問要不要使用改顏色的機會，並（不）改顏色
6. 關主A 將塗完的顏色填到關主 B 的頁面
7. 重複直到結束


## 重新編譯簡報

```sh
cd slides
xelatex 說明.tex
xelatex 題解.tex
```

需要 XeLaTeX、`beamer`、`xeCJK`、`tcolorbox`，以及中文字型 `Microsoft JhengHei`
（沒有的話可改 `coconut-theme.tex` 裡的 `\setCJKmainfont`）。
