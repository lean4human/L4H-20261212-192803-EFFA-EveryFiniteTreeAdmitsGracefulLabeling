# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Graceful Tree Conjecture

## Original statement

    Show that every finite tree $T$ admits an injective vertex labeling $f\colon V(T)\to\{0,1,\ldots,m\}$ for which the absolute edge differences $|f(u)-f(v)|$, taken over the edges $\{u,v\}\in E(T)$, take each value in $\{1,\ldots,m\}$ exactly once.

## Source or original work

    Alexander Rosa, On certain valuations of the vertices of a graph (1967), p. 352, unnumbered conjecture before Theorem 3. The definition is on pp. 349–350.

## Definitions and assumptions

    The graph $T$ is finite, simple, undirected, connected, and acyclic. Let $m=|E(T)|$ be the number of edges. For the one-vertex tree, $m=0$ and the set of edge differences is empty.

## Source attribution

Authors: Alexander Rosa

Location: Rosa, p. 352, second paragraph before Theorem 3. The injective valuation is defined on p. 349 and beta-valuations by conditions (a) and (c) on p. 350.

Alexander Rosa recorded the conjecture and defined beta-valuations in the 1967 proceedings. The conjecture sentence leaves its proposer unnamed. Rosa proved the case of paths and caterpillars in Theorem 2. Solomon W. Golomb introduced the term graceful labeling.

Previous manuscript commit: `5525608e897cff7b7a73a1ecd97a59b49b8fd597`

## 中文题名

优美树猜想

## 中文题面

证明每棵有限树 $T$ 都存在一个单射顶点标号 $f\colon V(T)\to\{0,1,\ldots,m\}$，使各边 $\{u,v\}\in E(T)$ 两端标号差的绝对值 $|f(u)-f(v)|$ 将 $\{1,\ldots,m\}$ 中的每个整数恰好取一次。

## 中文假设

图 $T$ 是有限、简单、无向、连通且无环的图。令 $m=|E(T)|$ 为其边数。单顶点树满足 $m=0$，其边差值集合为空。

## 中文来源说明

亚历山大·罗萨，《关于图的顶点的某些标号》（1967 年），第 352 页定理 3 前的未编号猜想。定义见第 349–350 页。
