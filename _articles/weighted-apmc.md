---
title: "Distributed All-Pairs Min-Cut"
category: results
published: true
status: soon
date: 2025-11-10
---

This article describes an $\tilde O(n^{3/2+o(1)})$-round CONGEST algorithm for the weighted exact APMC problem.

> The notes leave parts of the proof unfinished. The claimed round bound depends on the low-congestion min-cut subroutine and the tree-update procedure below; these still need justification.

## All-Pairs Min-Cut

The all-pairs max flow problem requires us to determine, for each pair of nodes $s$ and $t$, the maximum $s$-$t$ flow. This is usually done via the construction of a "cut-equivalent tree." Also known as a Gomory-Hu tree, a cut-equivalent tree is a weighted tree $T$ spanning the nodes of a graph (its edges may not be in the original graph) such that the max flow between any pair of nodes $s$ and $t$ is the minimum edge weight on the unique $s$-$t$ path in $T$.

> Add the cut-realization property: deleting a minimum-weight edge on the tree path must also give a minimum cut in the original graph. Preserving pairwise values alone does not establish this property.

The work of Abboud, Krauthgamer, and Trabelsi [AKT20] explains how to construct a Gomory-Hu tree using $O(\log n)$ phases of single-source min-cut computation (rather than $n-1$ phases of single-pair min-cut computation as in Gomory and Hu's algorithm).

The idea behind our distributed algorithm is that if the congestion of single-pair min-cut can be reduced, single-source min-cut can be solved via simultaneous scheduling, meaning that an $O(n^{3/2+o(1)})$-time APMC algorithm is feasible.

## Single-Pair and Single-Source Min-Cut

The max flow problem can be formulated in terms of iterations of Laplacian solving, which means our energy-efficient Laplacian algorithm is relevant. Specifically, Forster, Goranci, Liu, Peng, Sun, and Ye develop a max-flow algorithm using $\tilde O(m^{3/7+o(1)}U^{1/7})$ iterations of solving the Laplacian (Where $U$ is max edge weight) and De Vos develops a max-flow algorithm using $\tilde O(\sqrt{n})$ iterations. The latter is better whenever $U$ and $m$ are not small.

Our basic idea is to use our energy-efficient Laplacian algorithm as the subroutine in these algorithms. We can just focus on the latter, which should in theory yield an $\tilde O(n^{1/2+o(1)})$ energy algorithm. Using simultaneous scheduling, this will solve single-source max flow/min cut in $\tilde O(n^{3/2+o(1)})$ rounds. In fact, we can simultaneously solve *any* $n$ instances of $s$-$t$ max flow in this time.

### Laplacian Solver

The idea behind it is that the algorithm of Anagnostides, Lenzen, Haeupler, Zuzic, and Gouleakis is expressed in terms of many instances of "congested partwise aggregation." This differs from our previously defined minor aggregation in that parts are not necessarily disjoint.

**Definition.** The $\rho$-congested partwise-aggregation problem is as follows: There exists a set of parts $\{P_1,\dots,P_k\}$ which are overlapping subsets of $V$ such that for any node $v$, $v$ is in at most $\rho$ parts. We need to determine an aggregate value $x(P_k)=\oplus_{u\in P_k}x(u)$ for every part and inform every node in $P_k$ of this value.

> State that each part is connected and specify the aggregation operator and the size of each input and aggregate. Use a separate index for an arbitrary part rather than reusing $k$.

This problem cannot be solved trivially by $\rho$ instances of 1-congested partwise aggregation because although one node can only overlap with $\rho$ parts, one part may overlap with $\Omega(n)$ parts.

The way we solve this is by splitting $G$ into $O(\rho)$ layers in a more careful way. We construct a graph $\hat G_\rho$, which is just $\rho$ copies of $G$, but with each node connected to each of its copies. In a way, $\hat G_\rho$ can be thought of as a graph of $\rho$-cliques. Then we distribute the parts among those layers.

Now we need to show how to solve $\rho$-congested PA on $G$ by solving $1$-congested PA on $\hat G_\rho$. We do this by solving aggregation on a part using $O(\log n)$ aggregations on paths. Then we show how to map these overlapping paths in $G$ to node-disjoint paths in $\hat G_\rho$.

**Lemma.** The $\rho$-congested PA problem can be solved using $O(\rho^2\log n+\rho\log^2n)$ energy and $\tilde O(n\rho)$ rounds.

> Add the construction and scheduling proof for the overlapping spanning trees and heavy-light decompositions. The path embedding needs $O(\rho)$ layers, with the constant factor made explicit.

**Theorem.** There exists an algorithm for solving the Laplacian of a graph up to error $\epsilon$ using $n^{o(1)}\log(1/\epsilon)$ energy and $n^{1+o(1)}\log(1/\epsilon)$ rounds.

*Proof.* The algorithm of Anagnostides, Lenzen, Haeupler, Zuzic, and Gouleakis proves that the Laplacian can be computed using $n^{o(1)}\log(1/\epsilon)$ rounds of $n^{o(1)}$-congested partwise aggregation. We have shown that each of these partwise aggregations can be accomplished using $n^{o(1)}$ energy and $O(n^{1+o(1)})$ rounds. The theorem follows from this.

> Specify the system $Lx=b$, the error norm, the success probability, and the precision and weight assumptions. Also justify the simulation of every solver operation on the virtual minor graphs; the notes list several of these as unfinished.

### Simultaneous Scheduling

**Theorem.** There exists an algorithm for exact max flow with $\tilde O(n^{3/2+o(1)})$ rounds and $\tilde O(n^{1/2+o(1)})$ congestion (energy?)

*Proof.* The method of De Vos uses $\tilde O(\sqrt{n})$ iterations, each of which involves $\tilde O(1)$ Laplacian solves. Therefore, the algorithm uses $\tilde O(\sqrt{n})$ Laplacian solves in total.

Each iteration involves:

- $\tilde O(1)$ laplacian solves
- $\tilde O(1)$ BFS broadcasts.

This means the congestion is $\tilde O(n^{1/2+o(1)})$.

> Resolve "congestion (energy?)" by defining and bounding messages per physical edge. Account for matrix-vector multiplication, leverage scores, projection onto a ball, numerical precision, and the conversion from the computed flow to an exact minimum cut with locally known cut membership. The notes explicitly leave the first three operations to prove.

**Corollary.** There exists an algorithm for single-source max flow/min cut using $\tilde O(n^{3/2+o(1)})$ rounds.

*Proof.* This is a direct application of random-delay scheduling, as discussed in Ghaffari's 2015 paper.

> State the scheduling theorem and substitute both the individual running time and the total edge congestion for $n$ simultaneous instances. This is also where the stronger claim for arbitrary $n$ source-target pairs should be justified.

## Description

We assume all $s$-$t$ min-cuts are unique and laminar (non-crossing). This can be guaranteed using random perturbations and the isolation lemma as in [AKT20].

> This is not correct as a statement about all pairwise minimum cuts: uniqueness alone does not make all such cuts laminar. State and prove the laminarity property needed for cuts sharing a pivot, and separately prove compatibility across super-nodes and with cuts already in the partial tree. Specify how perturbations preserve exact answers for the original weights.

As in Gomory and Hu's algorithm, this algorithm maintains a partial cut-equivalent tree. That is, a tree connecting super-nodes. During each phase, each super-node is shattered, its outgoing edges are reattached to the new smaller super-nodes, and new edges are added to connect the shattered parts within each super-node.

In the Gomory-Hu algorithm, each super-node is split in two during each phase, however, there is no guarantee that the two pieces are balanced, so $O(n)$ phases may be needed. On the other hand, the AKT algorithm shatters one super-node into many parts in each phase in a way that guarantees each part is a constant fraction smaller than the original super-node. The downside is that the AKT algorithm requires us to solve single-source min-cut during each phase, whereas the GH algorithm only requires us to solve single-pair min-cut.

The main differences between our algorithm and the AKT algorithm are that

1. We solve all $s$-$t$ min-cut instances on the full graph rather than on virtual "auxiliary" graphs. This is safe due to the assumption that cuts are unique. In the distributed context, $n$ simultaneous $s$-$t$ min-cut instances have the same complexity as fewer single-source min-cut instances on virtual graphs.
2. We add all $p$-heavy cuts to the GH tree simultaneously instead of adding a subset of them one at a time. This is necessary because adding them one at a time may require $\Theta(n^2)$ rounds, and it is possible because in the distributed model we can add many new edges and re-attach many outgoing edges simultaneously without any extra cost. Doing so requires some care though.

> Add a proof that the full-graph cuts respect the contractions required by the current partial tree. Uniqueness does not by itself justify replacing auxiliary-graph queries. Prove that the simultaneous update preserves the partial cut-equivalent-tree invariant.

### Effective Pivots

**Definition.** Consider two nodes $p,u$ from the same super-node $s$ and let $(P,V\setminus P)$ be the minimum $p-u$ cut ($p\in P$). We call $u$ **$p$-heavy** if $\abs{P\cap s}\geq \abs{(V\setminus P)\cap s}$. A node from $s$ called a "pivot" is considered **effective** if more than $1/4$ of the nodes in $s$ are $p$-heavy.

**Lemma ([AKT20]).** Suppose a pivot $p$ is chosen at random from some super-node. This pivot is effective with constant probability.

> Specify $u\ne p$, restrict pivot selection to non-singleton super-nodes, and give the precise AKT lemma supporting the constant success probability.

## The Algorithm

**Theorem.** Let $T$ be the round complexity of solving $n$ simultaneous instances of $s$-$t$ min cut. There exists an algorithm solving all-pairs min cut using $\tilde O(T+n)$ rounds.

> Use different notation for the round bound and the virtual tree, which are both called $T$ below. The theorem remains conditional on the cut compatibility, aggregation, and tree-update arguments.

1. Create a global spanning tree rooted at $r$.
2. $r$ initializes a virtual tree $T$ consisting of a single super-node of all nodes.
3. While some super-node in $T$ has size $>1$:
   - Repeat:
     - $r$ chooses new pivots for all super-nodes with an ineffective pivot (uniformly at random).
     - $r$ builds a list of pairs $(p,v)$, where $p$ ranges through the new pivots and $v$ ranges through the nodes in the same super-node as $p$.
     - $r$ broadcasts this list to the entire graph.
     - The network distributedly computes min-cuts for all listed pairs.
     - Determine whether each new cut is $p$-heavy. We do this simultaneously for all cuts.
     - All nodes upcast the result and $r$ updates pivot qualities.
   - Until all pivots are effective.
   - Let $\mathcal C$ be the set of cuts defining the current super-nodes, and let $\mathcal N$ define the set of $p$-heavy cuts for the current pivots.
   - Aggregate a cut-order structure from all nodes $v$.
   - At $r$, we can now determine locally how to shatter each super-node, how to re-attach old edges, and where to add new edges.
   - Determine weights of new edges using $O(n)$ simultaneous single-pair min-cut computations.
4. Now $r$ has a sketch of the Gomory-Hu tree and broadcasts it.

> Exclude $(p,p)$ pairs and singleton super-nodes from pivot selection. Retain the locally stored cuts of successful pivots while retrying the others. Add a sum aggregation for each cut to count its far-side vertices within the relevant super-node.

> Algorithm 30 in the notes includes an unfinished step, "Use one broadcast to determine, for each...". Complete that step by specifying the information broadcast, the two partition labels collected below, and how each node learns its new super-node and pivot.

## Cut-Order Structure

We need to inform the root $r$ of the relationships between cuts in the graph, without sending all $O(n^2)$ bits of data about which node is on either side of each cut.

- Each cut is uniquely identified by the node $u$ for which it is the minimum $p-u$ cut.
- For each cut, label the sides of the cut as the $p$-side and the far side. Every node can learn which side of each cut it is on in $O(n)$ time and store this locally.
- Each node initializes a forest $\{p_i\to s_i\setminus\{p_i\}\}$, where $s_i$ are super-nodes and $p_i$ are their pivots.
- Nodes locally expand this tree, by separating one super-node $s$ into two super-nodes $a\to b$ if $u$ is on the far side of all cuts in $a$ and the $p$-side of all cuts in $b$. **Note:** These "super-nodes" are not the same as the super-nodes discussed earlier. Here, a super-node is a collection of $p$-heavy nodes whose cuts have yet to be distinguished. This does not include information about nodes that are not $p$-heavy.
- Now each node stores a different partial ordering for the cuts. These partial orders can be aggregated using $O(n)$ time, since each cut-order structure uses $O(n\log n)$ bits. Since there exists a unique cut-order structure for $G$, and since each edge of this structure is stored by at least one node in $G$, aggregating the cut-order structures of all nodes will produce the unique cut-order structure of $G$.

$a\to c$ means that the $p$-side of $a$ is a strict subset of the $p$-side of $c$. Here, the cuts of $a$ and $b$ are the same. Note that this ordering of cuts needs to take account of nodes outside of the super-node of $p$.

> The sentence about $a$ and $b$ refers to Figure 5.2 in the notes. Add that diagram here or replace the example with your own explanation of how identical cuts are grouped.

> A compact final structure does not establish a fast distributed aggregation. Define the merge operation, show that intermediate summaries remain compact, prove that the local membership observations determine the required order, and give a pipelined schedule with $\tilde O(n)$ rounds. Identify cuts by pivot, target, and phase when necessary.

## Partition Coloring

Nodes colored according to new and old cuts - this defines new super-nodes. Nodes colored according to only new cuts - this defines how old edges are re-connected.

Informing $r$ of the two partitions is not trivial, since $O(n)$ bits of data are used to determine whether two nodes are in the same part or not, meaning aggregating this information for all nodes would take $O(n^2)$ time. To fix this, we use a universal hash function with range $O(n^3)$. Since there are $\leq n$ distinct parts, with high probability no two parts will collide. Also, this hash value can be stored using $O(\log n)$ bits, so we will only need $O(n)$ rounds to upcast every node's hash to the root, and this hash can be used to determine partitions.

> Define the two membership vectors over $\mathcal C\cup\mathcal N$ and $\mathcal N$, the shared hash family, and its seed length. A range of size $\Theta(n^3)$ gives an $O(1/n)$ collision bound per collection of at most $n$ vectors; account for all phases and state the desired failure probability.

> Figure 5.3 illustrates the reattachment, but the article still needs the actual rule: for every old tree edge, specify which two new super-nodes receive its endpoints, which edges connect the new parts, and why their weights realize the required cuts. Partition labels alone do not prove this.

## Proof

First, we show that each iteration of the while loop reduces the maximum possible sub-node size by a factor of $1/4$.

This follows from the fact that $\geq 1/4$ of the cuts produced by each super-node are $p$-heavy once good pivots have been chosen. For each of these cuts, the side not including $p$ is less than half the original super-node size, and the partition including $p$ can have size at most $3/4$ of its original size, since at least $1/4$ of nodes are on the opposite side of one of the cuts.

> "By a factor of $1/4$" should say "by at least $1/4$, to at most $3/4$ of its previous size." The heavy-cut definition gives a far side of at most half, allowing equality. Count heavy target vertices rather than distinct cuts: several targets can define the same cut. Each heavy target lies outside the pivot's new part, and every other new part lies inside the far side of a selected cut.

Therefore the while loop executes $O(\log n)$ times with high probability.

By the lemma, we know that the **repeat until** loop will be executed $O(\log n)$ times with high probability.

> Give the geometric-tail bound and a union bound over all super-nodes and phases.

Finally, we need to analyze the complexity of the operations. Each broadcast and upcast of $k$ bits can be done using $O(D+k)$ rounds. Each of our broadcasts and upcasts involve $\tilde O(n)$ bits of data, so they can be done in $\tilde O(n)$ rounds.

The cut-order structure has size $O(n)$, so it can be aggregated in linear time.

> Distinguish $O(n)$ records from $O(n\log n)$ bits. The round bound requires the cut-order merge and pipelining proof above; collecting one whole structure from every node would take quadratic communication across a bottleneck.

Exact APMC can be solved using the same round complexity as single-source min-cut (up to log factors), plus $\tilde O(n)$ rounds of overhead.

> This conclusion follows only after establishing the missing invariants and communication bounds. Each phase uses at most $n$ pivot-target queries per retry and $O(n)$ final weight queries, so the stated reduction would yield $\tilde O(T+n)$ rounds and then $\tilde O(n^{3/2+o(1)})$ with the proposed simultaneous solver.

## Open Questions

- Does there exist a single-pair min-cut algorithm using $\tilde O(n)$ rounds and $\tilde O(1)$ edge congestion? If so, this would imply a near-linear time APMC algorithm. The existing papers on single-pair min-cut are trying to achieve sub-linear rounds in special circumstances, so it may be the case that there is a simpler linear-time low-congestion algorithm that has not been published.
- What are the message upper/lower bounds for APMC? Unlike APSP, the output size is $O(n)$, so an $\Omega(n^2)$ lower bound may not apply. The trivial algorithm uses $O(Dm)$ messages for exact APMC, and $\tilde O(m+Dn)$ messages for approximate APMC - both can reach $\tilde O(m)$ in graphs of low diameter.

> Add the input-encoding assumptions and dated references before making claims about existing algorithms or the state of the art.

## References

- [AKT20] Abboud, Amir; Krauthgamer, Robert; Trabelsi, Ohad. *Cut-equivalent trees are optimal for min-cut queries*. FOCS, 2020.
- Augustine, John; Moses Jr, William K; Pandurangan, Gopal. *Awake complexity of distributed minimum spanning tree*. SIROCCO, 2024.
- Anagnostides, Ioannis; Lenzen, Christoph; Haeupler, Bernhard; Zuzic, Goran; Gouleakis, Themis. *Almost universally optimal distributed Laplacian solvers via low-congestion shortcuts*. Distributed Computing, 2023.
- De Vos, Tijn. *Brief announcement: Minimum cost maximum flow in the CONGEST model*. PODC, 2023.
- Forster, Sebastian; Goranci, Gramoz; Liu, Yang P; Peng, Richard; Sun, Xiaorui; Ye, Mingquan. *Minor sparsifiers and the distributed laplacian paradigm*. FOCS, 2021.
- Ghaffari, Mohsen. *Near-optimal scheduling of distributed algorithms*. PODC, 2015.
