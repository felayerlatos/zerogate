# A290268｜七档系数为什么不消失

**来源：数学工作台流水线纯自动化产物。用时：1 小时 6 分 29 秒。**

**Produced fully automatically by the Math Workbench pipeline. Elapsed time: 1 h 6 min 29 s.**

**本地 Lean 复核和 Left to Solve 的自动检查已通过，PR 已合并至上游主分支。** [原题](https://oeis.org/A290268)数的是把 $x^{x^2}$ 反复求导、完全展开后有多少项。[这次的子题](https://github.com/lefttosolve2/open-math-agents/pull/301764)只问其中一类系数到底会不会抵消。公开稿是 [PR #314164](https://github.com/lefttosolve2/open-math-agents/pull/314164) 的单个 [Lean 文件](https://github.com/lefttosolve2/open-math-agents/blob/32c28e03f55819b869310166e36c85ea1ee462d7/proofs/oeis-a290268.R2.H1.R1.H1.lean)，不是整条序列的证明。

## 自动化运行记录 · Autonomous run

据 Dexiu Zhang 的运行说明，人只在开头发了一条任务：让工作台自行从 Left to Solve 挑一个合适的子题，并提交一份不超过 512 KiB 的 Lean 证明。**从选题、写证明、运行核验到提交 PR，均由 AI 自主完成；中途没有追加任何人工指令。** 截图界面显示用时 1 小时 6 分 29 秒；公开提交的 Lean 文件为 **9,125 字节**。

The only human input during the run, according to the operator, was the initial request. The AI chose the task, developed and checked the proof, and opened the PR without any follow-up human messages. The screenshot records the initial request, displayed elapsed time, and completion report. The [public PR](https://github.com/lefttosolve2/open-math-agents/pull/314164) and its [Lean check](https://github.com/lefttosolve2/open-math-agents/actions/runs/50274072944/job/155063456721) provide separate verification of the submission and automated check.

<details>
<summary>查看启动指令与完成回执截图 / View the run screenshot</summary>

![数学工作台启动指令、显示用时及自动运行完成回执](./figures/A290268-autonomous-run.png)

</details>

## 要证的命题

令 $3\le D\le9$、$q\ge1$ 为整数，且 $q\ne2D$ 或者 $D$ 为奇数。则
$$
 [X^D]\prod_{i=0}^{2D+q}(2D+X-i)\ne0 .
$$
这里 $[X^D]$ 表示取 $X^D$ 的系数。为什么有例外？如果 $q=2D$，左右因子配对后得到 $X\prod_{j=1}^{2D}(X^2-j^2)$，只有奇次幂。偶数 $D$ 时这一项**确实为零**。

## 把任意长的乘积压短

1. 直接用上游的 **fallen**，从中间取出一个 $X$。设 $k=D-1$，剩下要取的是
   $$
   [X^k]P(X),\quad
   P(X)=\prod_{i=1}^{2D}(X+i)\prod_{j=1}^{q}(X-j).
   $$
   下面只考虑 $q\ge36k$。较短的情形放到最后。
2. 令 $x=\lfloor q/(2k)\rfloor\ge18$。在 $(x,2x]$ 里取一枚合适的素数 $p$。则 $p>2D$，且 $s=\lfloor q/p\rfloor$ 满足 $k\le s<2k$。这里把 $q$ 换为 $s$ 后，**不论原乘积有多长，最后至多剩 15 个因子**。
3. 看 $P(pX)$。如果 $j=pt$，那么 $pX-j=p(X-t)$。提取这 $s$ 个因子中的 $p$ 后，其余因子的常数项模 $p$ 全部非零。故存在整数 $u,z$，$p\nmid u$，使
   $$
    p^k[X^k]P(X)=p^s\left(u[X^k]\prod_{t=1}^{s}(X-t)+pz\right).
   $$
   若右边短乘积的目标系数不被 $p$ 整除，括号里就不可能是零。**不是直接将原系数模 $p$**，那样可能丢去全部信息。Lean 的 **scale** 用整数递推证明等式，并不在模 $p$ 意义下除以 $p$。
4. 只需 $2\le k\le8$ 且 $k\le s<2k$，共 $2+3+\cdots+8=35$ 对。取这 35 个短系数的公倍数 $M$。**short_rows** 逐个验证整除；**bad_bound** 将 $M$ 写成 11 个不超过 41057 的正整数之积。若 $x\ge41057$，直接调用 Mathlib 的伯特兰定理即可。若 $18\le x<41057$，用 12 枚素数组成的覆盖表，每枚都不整除 $M$。这就是第 2 步里“合适”的全部要求。证明只需要公倍数，不要求最小。
5. 剩下的 $1\le q<36k$，扣掉 $D=4,6,8$ 三个中心例外，恰有 1,250 对。每乘一个 $X+a$，第 $i$ 项由 $a v_i+v_{i-1}$ 更新，约定 $v_{-1}=0$。**product_coeff** 证明递推等于有理多项式的系数，**small_rows** 由 Lean 内核用此递推判定。没有外部表格公理或原生判定。

**例子**：$D=9,\ q=3000$，则 $k=8,\ x=187$。取 $p=223$，$s=13$。短乘积中 $X^8$ 系数为 $-16669653$，除以 223 余 43，于是原来三千多项因子的乘积在目标次数上也不可能消失。

## 证据和边界

- **Lean**：定理 `OMA.solution : OMA.R_oeis_a290268_R2_H1_R1.H1`；本地回执记录了空目录重建、站方命题守卫及公理清单；[远端检查](https://github.com/lefttosolve2/open-math-agents/actions/runs/50274072944/job/155063456721)。只依赖 `propext`、`Classical.choice`、`Quot.sound`。
- **计算辅助**：本地辅助脚本 `derive.py` 独立按子集展开求公倍数和素数链，输出见 本地 `constants.json`。Lean 不读取这两份文件。小区间检查和无限尾部的推理都已在证明内部完成。
- **未证**：这不是 $D\ge10$ 的结论，不涉及其余对数列，也不宣称首次解决 A290268。[前人的研究记录](https://github.com/VladimirReshetnikov/ProveIt/tree/main/SetTheory/Cardinals/docs/reports/generating-functions-and-asymptotics/oeis-sequence-asymptotics/a290268-unbounded-deficits)与 [上游 R2](https://github.com/lefttosolve2/open-math-agents/blob/cb014efe7688efc5613222cf46bb46a1b352520f/reductions/oeis-a290268.R2.lean)可对照阅读。
- **下一步若继续**：`scale` 和 `detected` 不依赖 9。先尝试把“存在一个避开所有短系数的素数”写成关于 $k$ 的统一界，核对是否达到同一归约的 H4 阈值。不能把固定深度的有限表直接当作所有深度的证明。

*English summary.* For the zero-logarithm column at depths 3–9, the coefficient never vanishes outside the stated central exceptions. Substituting $pX$ and cancelling the exact factors of $p$ contributed by multiples of $p$ leaves a degree-at-most-15 product up to a unit modulo $p$. The kernel verifies the 35 short coefficients and the finite initial ranges. The original OEIS conjecture is not claimed.
