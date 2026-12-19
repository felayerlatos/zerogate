# zerogate
Human-AI Co-evolution，一个人和ai协商运行的角色卡维护模板

## 成果展示 · Math Workbench

这是我们做广义棋盘残局证明时用的研究档案。它把棋局、证明思路和复核证据放在一起：读者可以先看如何把无限多个棋盘缩成有限的局部检查，再选择跑一盘小棋局，或用 Lean 从源码核对定理。王后 A225551 是完整定理；王车 A225552 在这里展示的是 H1，不是整题结论。

A reproducible record of our endgame research on variable-size boards. Start with the diagrams and proof outline to see how local checks extend to arbitrary board sizes, then replay a small board or rebuild the theorem in Lean. A225551 is the full queen theorem; A225552 is rook H1 only.

**下载 / Download:** [数学工作台公开版 ZIP / Math Workbench ZIP](https://github.com/felayerlatos/zerogate/releases/download/math-workbench-v1.1.0/MathWorkbench-Public.zip) · [SHA-256](https://github.com/felayerlatos/zerogate/releases/download/math-workbench-v1.1.0/MathWorkbench-Public.zip.sha256)

解压打开 **index.html**：中英工作台快照、可交互的回合数计算、证明思路简述、A225551 Lean 复核包和 LineBook 小盘求解器。只想读证明，也可直接看 [A225551 源码与证明导读](https://github.com/felayerlatos/kqk-a225551/blob/main/README.md)。

Extract and open **index.html** for the bilingual snapshots, interactive calculator, proof outline, Lean verification package and LineBook solver. This offline edition does not include ZeroGate code, the local scheduler or private records.

纪念王后残局 **A225551** 通式完成。下面是工作台的英文展示视图，保留棋盘、公式、公开的运行数字和核验记录。王车 **A225552** 的 H1 单独列出，不把它当成整题完成。

A snapshot to mark the completed queen endgame proof. The rook H1 is shown separately, without claiming the full rook conjecture.

[![A225551 王后残局图解读本首页](./showcase/workbench/A225551-reader-zh.png)](./showcase/workbench/A225551-reader.en.md)

[直接阅读英文图解 / Read the illustrated English edition](./showcase/workbench/A225551-reader.en.md) · 中英读本都在新版 ZIP 里。 / Both editions are included in the ZIP.

**自动化案例 / Automated case study:** [A290268 子题证明札记 / Proof note](./showcase/workbench/A290268-automated-proof.zh-CN.md) · 数学工作台流水线纯自动化产物，耗时 1 小时 6 分 29 秒 / Fully automated, 1 h 6 min 29 s · [Left to Solve PR #314164](https://github.com/lefttosolve2/open-math-agents/pull/314164)（自动检查通过，尚未合并 / checks passed, not yet merged）。

**第二批 / Batch 2:** [三道子题证明札记 / Three subproblem proofs](./showcase/workbench/left-to-solve-round-2.zh-CN.md) · 整轮 1 小时 54 分 23 秒 / 1 h 54 min 23 s · [Left to Solve PR #314716](https://github.com/lefttosolve2/open-math-agents/pull/314716)（本机 Lean 通过，待上游批次验收 / locally checked, upstream batch review pending）。

**自动化研究 / Automated research:** [有限精度下的二次答案 / Quadratic Answers at Finite Precision](./showcase/workbench/finite-precision-automated-research.zh-CN.md) · 约 8 小时，8 篇工作稿 / About 8 hours, 8 working papers.

**English**

[![Math Workbench: English showcase](./showcase/images/Math-Workbench-EN.png)](./showcase/images/Math-Workbench-EN.png)

**中文**

[![中文](./showcase/images/Math-Workbench-ZH.png)](./showcase/images/Math-Workbench-ZH.png)

**Français**

[![Français](./showcase/images/Math-Workbench-FR.png)](./showcase/images/Math-Workbench-FR.png)

**日本語**

[![日本語](./showcase/images/Math-Workbench-JA.png)](./showcase/images/Math-Workbench-JA.png)

[ZeroGate 中文介绍](./showcase/README.zh-CN.md) · [English design notes](./showcase/README.en.md) · [Proof story / 证明小记](https://github.com/felayerlatos/zerocat-math-problem)

ZeroGate 在此仅展示概念与界面；数学工作台为独立下载，不包含 ZeroGate 实现代码。
