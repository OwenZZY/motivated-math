# Motivated Math

> 一套重推导的讲义。共通的规矩只有一条：**先问"为什么非得这么造"，再写定义。**

## 书目

| 书 | 入口 | 状态 |
|---|---|---|
| **From Convex Cones to the Simplex Method** | [`LP/LP-main.pdf`](LP/LP-main.pdf) | 第一章可读，后续在写 |
| **Conditional Probability and Kernels** | [`prob-and-stats/csi-main.pdf`](prob-and-stats/csi-main.pdf) | 前几章可读，条件概率一章正在重写 |

源码分别是 `LP/LP-main.tex` 与 `prob-and-stats/csi-main.tex`；共享宏包在 `preamble/`。

**引用格式**：`Motivated Math — From Convex Cones to the Simplex Method, commit <hash>, LP/LP-main.pdf`

## 宗旨

1. **补断层，不补全。** 主流教材写"显然""易证""留给读者"的地方，如果这条主线非过不可，就补出来；非过不可之外的，明确写"这里跳过，因为……"。**跳过可以，但要标出来。**
2. **先几何，后代数。** 能画出形状就先画，画完再写式子。指标追着矩阵跑（index chasing）能不用就不用——它每一步都对，但没人看得见形状。
3. **不靠比喻。** 比喻只在双方已有共同参照时才算解释，否则只是把不懂的东西换了个名字。宁可慢，也不拿类比替定义。
4. **定义按需出现。** 每本书只服务一个目标；用不到的概念不提前介绍，用到的那次再正式定义。
5. **"显然"要能当场补三行。** 补不出来，它就不是显然，是没写。

> 这套宗旨是给读者用的，不是给作者立的：**读者可以拿它反过来追问**——哪一步被跳过了、哪一步是比喻、哪一步的"显然"补不出三行。

## 预备知识

- **线性代数**：线性变换、线性无关、正交、子空间的基；
- **实分析**：欧氏空间中开集/闭集、内部/边界/闭包、Cauchy 与收敛的等价；
- 概率部分另需：随机变量与分布的基本操作（联合、边缘、条件密度）。

两条主线都尽量把测度论细节压到最低——只在"非得用它"的地方出现。

## 构建

需要 TeX Live（含 `latexmk`）。两份讲义各自独立编译：

```bash
# 线性规划
latexmk -cd -pdf -synctex=1 -interaction=nonstopmode \
        -auxdir=build -output-directory=build LP/LP-main.tex

# 概率与统计
cd prob-and-stats && latexmk -pdf -synctex=1 -interaction=nonstopmode csi-main.tex
```

根目录的 `Makefile` 目前只覆盖 LP 一份，且 `MAIN_DIR` 仍写着旧目录名（`LinearProgrammings`），直接 `make` 会找不到源文件——按上面的命令手动编译更稳。

## 为什么写

现代框架和求解器让算法变成了"黑盒调用"。但不少经典教材讲单纯形法时，直接给主元消去的步骤，跳过对偶变量**为什么长那样**、几何**为什么是这套**。

这套讲义走的是"补断层"的路线——具体规矩见上文的[宗旨](#宗旨)。

## 大纲

**线性优化与多面体几何**

- [x] 实分析与凸几何预备
- [x] 从 Farkas 引理推导对偶
- [x] 极点与多面体的代数刻画
- [x] 单纯形法背后的几何机制
- [ ] 凸优化与对偶理论（进行中）
- [ ] 机器学习算法的数学基础：SVM、核方法（计划中）

**概率与统计**

- [x] 随机变量与分布、变换、特征函数、条件期望
- [x] 极限定理：CLT、弱大数律
- [ ] **条件概率重访**（进行中：Markov kernel → 正则条件概率 → 日出问题）
- [ ] 经典统计（进行中）

## 目录结构

```
Notes/
├── LP/                     # 线性优化与多面体几何
├── prob-and-stats/         # 概率与统计
├── preamble/               # 共享宏包与记号别名
└── Makefile
```

## 致谢

这套讲义的**推导、结构、例题、叙述**由作者逐段手写、反复推敲；DeepSeek 在其中承担的是**辅助与校验**的角色：

- **学习与追问**：遇到新内容（测度论、Markov kernel 等）时，用它做"被问到答不上来"的陪练，逼自己把每一步的必要性说清楚；
- **辅助检查**：核对证明步骤的连贯性、量词与假设是否漏写、记号前后是否一致；
- **工程支持**：用 DeepSeek Harness（DSH）做文件检索、编译报错定位、术语对照与跨章节一致性检查。

换言之：**思路和文字是作者的，AI 是用来被质疑的。** 凡本文中仍然存在的错误，责任均在作者。（作者注：这句话是我的大肥鱼写的）

## 许可与反馈

- 文字与图：CC BY-NC-SA 4.0（如需其它授权，开 issue 谈）。
- 发现错误、跳步、记号不一致，欢迎开 issue——**尤其是"这一步为什么能这么走"这类**，比 typo 有用得多。
- 讲义仍在写，章节会动；引用请注明 commit。

---

# Motivated Math

> A series of lecture notes rebuilt from "why it has to be this way" rather than from definitions.

## Books

| Book | Entry | Status |
|---|---|---|
| **From Convex Cones to the Simplex Method** | [`LP/LP-main.pdf`](LP/LP-main.pdf) | Chapter 1 readable; more in progress |
| **Conditional Probability and Kernels** | [`prob-and-stats/csi-main.pdf`](prob-and-stats/csi-main.pdf) | Early chapters readable; conditional probability being rewritten |

**Cite as**: `Motivated Math — From Convex Cones to the Simplex Method, commit <hash>, LP/LP-main.pdf`

## Prerequisites

Linear algebra (linear maps, bases, orthogonality) and basic real analysis in Euclidean spaces (open/closed sets, closure, convergence). Measure-theoretic machinery is kept to a minimum and introduced only where it is unavoidable.

## Build

TeX Live with `latexmk`; see the commands above. The root `Makefile` currently covers the LP notes only.

## Why these notes

Frameworks make optimization a black box. Many textbooks present the simplex method as mechanical pivoting, skipping where dual variables come from and why the geometry looks the way it does. These notes take a pedagogical, first-principles route: complete the proofs that are usually left as exercises, and build geometric intuition before the algorithm.

## Acknowledgments

The derivations, structure, examples, and prose here were written and reworked by the author paragraph by paragraph. DeepSeek served as an **assistant and checker**: a sparring partner for learning new material (measure theory, Markov kernels), a reviewer for proof continuity, quantifiers, assumptions, and notation, and — through DeepSeek Harness — a tool for retrieval, build-error triage, and cross-chapter consistency checks. The ideas and the writing are the author's; the AI was there to be questioned. Remaining errors are the author's own.

## Status

Both sets are works in progress. Chapters will move; cite by commit.
