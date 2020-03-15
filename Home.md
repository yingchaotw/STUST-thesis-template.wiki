[本樣版範例](https://github.com/yingchao-chen/STUST-thesis-template/blob/master/build/main.pdf)

# 南臺科技大學 Latex 論文版型

- 南臺科技大學 (南台科技大學)
- Southern Taiwan University of Science of Technology

[Latex 筆記 - Hackmd](https://hackmd.io/@YingChao/LaTeX/)

### 工具
- Visual Studio Code
    - [Latex Support](https://marketplace.visualstudio.com/items?itemName=torn4dom4n.latex-support)
    - [Latex Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
        - Version 8.7.2 <BR>
**關於 Latex-Workshop 套件設定 請參見[設定檔](https://github.com/yingchao-chen/STUST-thesis-template/blob/master/.vscode/settings.json)**
- 文獻管理 [Zotero](https://www.zotero.org/)

### 編譯環境
Linux 環境
```
Linux 4.19.0-8-amd64 #1 SMP Debian 4.19.98-1 (2020-01-26) x86_64 GNU/Linux
```

Latex版本為 
```
XeTeX 3.14159265-2.6-0.999991 (TeX Live 2019)
kpathsea version 6.3.1
Copyright 2019 SIL International, Jonathan Kew and Khaled Hosny.
There is NO warranty.  Redistribution of this software is
covered by the terms of both the XeTeX copyright and
the Lesser GNU General Public License.
For more information about these matters, see the file
named COPYING and the XeTeX source.
Primary author of XeTeX: Jonathan Kew.
Compiled with ICU version 63.1; using 63.1
Compiled with zlib version 1.2.11; using 1.2.11
Compiled with FreeType2 version 2.9.1; using 2.9.1
Compiled with Graphite2 version 1.3.13; using 1.3.13
Compiled with HarfBuzz version 2.3.1; using 2.3.1
Compiled with libpng version 1.6.36; using 1.6.36
Compiled with poppler version 0.68.0
Compiled with fontconfig version 2.11.0; using 2.13.1
```
biber 版本
```
biber version: 2.12
```
Visual Studio Code 
```
版本: 1.43.0 (user setup)
認可: 78a4c91400152c0f27ba4d363eb56d2835f9903a
日期: 2020-03-09T19:47:57.235Z
Electron: 7.1.11
Chrome: 78.0.3904.130
Node.js: 12.8.1
V8: 7.8.279.23-electron.0
OS: Windows_NT x64 10.0.18363
```
Latex Workshop Plugin 版本
```
[8.7.2] - 2020-02-12
```
### 服用方式
如電腦有支援 make 功能可直接 `make all` 編譯 latex 產出論文
也可直接 `xelatex main.tex` 編譯此樣本
`windows` 底下編譯參考文獻若有問題，請先確認系統中有無 `biber` 執行檔。
開啟 cmd (命令提示字元) 輸入 `biber -v` 若無出現版本，則為系統抓不到此編譯器。
如有問題請提出 **Issus** 將會盡快改善並修正問題

#### 字體
為能夠在任何環境下邊寫論文，故將此範本中用到的字體都放在 fonts 目錄底下。
本範本使用[中華民國教育部標準字體字形檔-楷書](https://language.moe.gov.tw/result.aspx?classify_sn=23&subclassify_sn=436&content_sn=47)，因為在 windows 內建標楷 (ukai.ttf) 的字體編碼問題編譯之後無法顯示<span style="background-color: #FFFF99"><font color=#00AA00>**〇**</font></span>字形，所以採用中華民國教育部標準字體-楷書。

### 變數宣告
[config.tex](Configurations/config.tex) <br>
如有共同指導教授請將變數 `CoAdvisor` 變數設為 **true** 其語法為
```latex=.
\CoAdvisortrue  % 有共同指導教授，此行能夠印出共同指導教授資訊
\CoAdvisorfalse % 沒有共同指導教授，將隱藏共同指導教授資訊
```
如完稿請將 `draft` 變數設為
```latex=.
\drafttrue     %已完稿
\draftfalse    %未完稿
```
如變數設為**已完稿** 則會印出空白頁，初稿字樣也不會顯示出來。


[南臺科大教務處論文範例][1]

[![](https://github.com/yingchao-chen/STUST-thesis-template/blob/master/Figures/Logos/stustlargelogo.png "研究生學位考試專區")](https://academic.stust.edu.tw/tc/node/DegreeExam)

[1]: https://academic.stust.edu.tw/Sysid/academic/files/DegreeExamination/THESIS_example.pdf