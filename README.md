# 组会 LaTeX 幻灯片模板

基于 ManiSparse 的 Beamer 幻灯片整理，保留原有 16:10 画幅、紫色主题、页眉页脚，以及封面的作者、单位和清华大学、自动化系徽章。`slide.pdf` 是英文示例的编译效果，可以先打开查看。正文仍支持中文。

## 快速开始

### Overleaf

1. 将整个模板文件夹打包上传到 Overleaf，新建项目后保留文件结构。
2. 在项目设置中选择 **XeLaTeX** 编译器，主文件选择 `slide.tex`。
3. 修改 `slide.tex` 开头的标题、作者、单位和日期，然后替换正文示例。Overleaf 会自动处理参考文献及多次编译。

### 本地编译

安装包含中文支持的 TeX Live 或 MacTeX（建议完整安装），在本文件夹中运行：

```bash
xelatex -interaction=nonstopmode -halt-on-error slide.tex
bibtex slide
xelatex -interaction=nonstopmode -halt-on-error slide.tex
xelatex -interaction=nonstopmode -halt-on-error slide.tex
```

也可以在安装 `latexmk` 后运行 `latexmk -xelatex slide.tex`。模板通过 `ctex` 的 Fandol 字体集显示中文；使用精简版 TeX 时请确保安装 `ctex`、Fandol 字体和 Beamer 等宏包。请使用 XeLaTeX，而非 pdfLaTeX。

## 文件说明

```text
slide.tex       主文件：填写报告信息、编写幻灯片
slide.pdf       示例效果
Tsinghua.sty    ManiSparse 的 Beamer 主题
references.bib  BibTeX 参考文献示例
pic/            封面两枚徽章
figures/        正文图片；example.pdf 是示例方法图
```

## 常用修改

- **封面和页脚：** `slide.tex` 开头的 `\title`、`\author`、`\institute` 和 `\date`。方括号是页脚短版本，花括号是封面完整版本；作者和单位初始值与 ManiSparse 保持一致，请按需替换。
- **页眉和目录：** 使用 `\section{...}` 创建章节，页眉与目录自动更新。默认每个章节前插入当前目录页；关闭方法写在 `slide.tex` 中。
- **增加幻灯片：** 复制一个 `\begin{frame}{标题}` 到 `\end{frame}` 之间的示例，再修改内容。正文提供文本框、列表、公式、左右分栏、图片、表格和参考文献示例。
- **插入图片：** 把 PDF、PNG 或 JPG 放入 `figures/`，将 `\includegraphics` 中的路径换成新文件名。复制或分享项目时记得带上图片文件。
- **参考文献：** 在 `references.bib` 添加条目，用 `\cite{条目键}` 引用。若不需要参考文献，可删除参考文献页以及该文件。
- **编译中间文件：** `.aux`、`.log`、`.nav`、`.out`、`.snm`、`.toc`、`.bbl` 和 `.blg` 等均可删除；下一次编译会重新生成。

本模板按原项目保留校徽和系徽；更换单位时可同时替换或删除 `pic/` 中的图片及封面对应代码。
