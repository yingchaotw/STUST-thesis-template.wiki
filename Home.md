[本樣版範例](https://github.com/yingchao-chen/STUST-thesis-template/blob/master/build/main.pdf)

# 南臺科技大學 Latex 論文版型

- 南臺科技大學 (南台科技大學)
- Southern Taiwan University of Science of Technology

[Latex 環境建置](https://hackmd.io/@YingChao/LaTeX_Setup)

## 前言
<span style="background-color: #FFFF99">目前只有在 `linux` 系統下撰寫。</span>

如果您發現這個板型有問題，請提交 Issus，也非常歡迎您提交 PR 協助修正問題。
若有期望加入其他功能改善論文撰寫環境，也歡迎提交 Issus 許願！ 

### 工具
- Visual Studio Code
    - [Latex Support](https://marketplace.visualstudio.com/items?itemName=torn4dom4n.latex-support)
    - [Latex Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
        - Version 8.7.2 <BR>
**關於 Latex-Workshop 套件設定 請參見[設定檔](.vscode/settings.json)**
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
## 說明
依照[南臺科技大學學位論文格式規範](https://academic.stust.edu.tw/tc/node/DegreeExam)之內容，
論文裝訂之內容及順序應依下列順序辦理：
- [X] 1. 封面
- [ ] 2. 博碩士論文延後公開申請書（視需要）
- [X] 3. 空白頁（封面與書名頁間加一空白頁）
- [X] 4. 書名頁
- [ ] 5. 論文口試委員審定書
- [X] 6. 摘要（中文及英文)
- [X] 7. 誌謝（視需要）
- [X] 8. 目次
- [X] 9. 表目錄
- [X] 10. 圖目錄
- [X] 11. 論文主體
- [X] 12. 參考文獻
- [ ] 13. 附錄及符號(公式)彙編（視需要）
- [X] 14. 作者簡介（視需要）

未勾選部分的第二項及第五項為論文提交時，[學校才會提供文檔](https://aura.stust.edu.tw/DegreeApp/PagesStudent/RptScoringSheet.aspx)，屆時再自行匯入論文中合併。

[南臺科大教務處論文範例][1]

[![](https://github.com/yingchao-chen/STUST-thesis-template/blob/master/Figures/Logos/stustlargelogo.png "研究生學位考試專區")](https://academic.stust.edu.tw/tc/node/DegreeExam)

[1]: https://academic.stust.edu.tw/Sysid/academic/files/DegreeExamination/THESIS_example.pdf