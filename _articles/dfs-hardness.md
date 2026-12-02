---
title: "Hardness of Distributed DFS"

category: results
published: true
status: soon
date: 2026-11-15
---

This article introduces a lower bound of $\tilde \Omega(D+\sqrt{n})$ for the distributed DFS problem. The problem asks for a spanning tree which is a valid DFS tree, meaning that the tree can be obtained by a DFS traversal given some ordering of adjacent edges at each node.

## Lower Bound
This proof shows that distributed set disjointness on the lower bound graph of [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) reduces to DFS tree construction on the same graph. Unlike in previous examples of such a reduction, DFS tree construction only verifies disjointness of a $1-o(1)$ fraction of the bits - this is still sufficient to prove the bound.

Construct $2k$ parallel horizontal paths of length $q$, and group them into $k$ pairs. Connect every column of nodes to a single "spoke" node, and construct a complete binary "overlay" tree whose leaves are the spokes. The leftmost and rightmost spokes are Alice and Bob's nodes. Alice and Bob both have $k$-bit messages $(a_1,...,a_k)$ and $(b_1,...,b_k)$. Deciding the disjointness of these messages requires $\Omega(k)$ communication. For $k=\Theta(q\log^2n)$, [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) gives a lower bound of $\Omega(q)$ rounds.

If Alice's $i$'th bit is $0$, she adds an edge in the leftmost column connecting the $i$'th pair of rows. Bob does the same with the rightmost column. If we ignore the overlay tree, pair $i$ has two components exactly when $a_i=b_i=1$. Therefore counting the total number of components allows Alice and Bob to decide whether their strings are disjoint.

First remove all the edges from spokes to path nodes except those in columns divisible by $\lceil\log q\rceil$. Compute a DFS tree $T$ starting from the root of the overlay tree. We will show that this DFS tree can be used to efficiently count connected components of the non-overlay graph.

Consider one pair of paths. First suppose that no node from this pair of paths is the parent of a spoke node. This means that every time the DFS tree enters this pair of paths, it must not leave them. Therefore it enters once if the paths are connected and twice otherwise.

Since only $O(q/\log q)$ spokes are adjacent to non-overlay nodes, there can be at most $O(q/\log q)$ non-overlay nodes which are parents of overlay nodes in $T$. 

We can identify the at most $q$ path pairs for which some node is the parent of an overlay node and exchange their corresponding bits using $O(q/\log q+\log q)$ rounds. For any remaining path pair, it has more than one parent in the overlay graph only if Alice and Bob share a bit. Therefore if the number of remaining pairs is less than the number of DFS edges from overlay nodes to non-overlay children, this means Alice and Bob's sets must not be disjoint. Both numbers can be computed using convergecast on a global spanning tree, in $O(\log q)$ rounds.

Ultimately, if DFS can be solved in $R<q/4$ rounds, then disjointness can be decided using $O(R+q/\log q+\log q)$ rounds. Since $k=\Theta(q\log^2n)$, this takes $\Omega(q)$ rounds, so $R=\Omega(q)$.

This graph has $n=\Theta(q^2\log^2n)$ nodes, so this argument gives a lower bound of $\Omega(\sqrt{n}/\log n)$ in a sparse graph of diameter $O(\log n)$.

<!-- ## Improved Algorithm
Ghaffari and Parter [[GP '17]](https://groups.csail.mit.edu/tds/papers/Parter/disc17-mohsen.pdf) gave the first improvement over the trivial $O(n)$ bound, with an $\tilde O(n^{3/4}+\sqrt{nD})$ round distributed DFS algorithm. This is based on constructing a collection of paths that constitute a balanced separator of the graph (which was originally used by [[AA '87]](https://dl.acm.org/doi/abs/10.1145/28395.28430)).  -->

## AI Use
Both the upper and lower bounds discussed in this article were discovered by [ChatGPT-6 Astra](https://chatgpt.com/share/6af9f49f-e40c-83ea-877b-ba100dae1ddc). The write-up is my own interpretation.