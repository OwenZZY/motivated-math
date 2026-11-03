# 优化与概率：一套重推导的讲义

> 两份正在写的讲义：**线性规划/多面体几何**（从 Farkas 引理推对偶，直到单纯形法）与**概率论**（从 Markov kernel 讲条件概率）。目标不是列定义，而是把"为什么非得这么造"讲清楚。

## 从哪开始

| 讲义 | 入口 | 状态 |
|---|---|---|
| 线性优化与多面体几何 | [`LP/LP-main.pdf`](LP/LP-main.pdf) | 第一章可读，后续在写 |
| 概率与统计 | [`prob-and-stats/csi-main.pdf`](prob-and-stats/csi-main.pdf) | 前几章可读，条件概率一章正在重写 |

源码分别是 `LP/LP-main.tex` 与 `prob-and-stats/csi-main.tex`；共享宏包在 `preamble/`。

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

## 编写初衷

现代框架和求解器让算法变成了"黑盒调用"。但不少经典教材讲单纯形法时，直接给主元消去的步骤，跳过对偶变量**为什么长那样**、几何**为什么是这套**。

这套讲义走的是"补断层"的路线：

- **完整推导**：把主流教材里"显然""易证"的地方补出来；
- **几何直观**：多面体、凸锥、极点刻画，先把形状看清，再写算法；
- **不靠比喻**：定义只在"不得不用"时出现，宁可慢一点，也不拿类比糊过去。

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

# Selected Notes on Optimization and Probability

> Two sets of lecture notes in progress: **linear programming / polyhedral geometry** (duality from Farkas' lemma up to the simplex method) and **probability** (conditional probability through Markov kernels).

## Start here

- Linear optimization: [`LP/LP-main.pdf`](LP/LP-main.pdf)
- Probability: [`prob-and-stats/csi-main.pdf`](prob-and-stats/csi-main.pdf)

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
