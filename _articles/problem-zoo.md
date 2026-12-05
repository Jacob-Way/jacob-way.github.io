---
title: "Global Distributed Algorithm Guide"
category: tutorials
wide: true
date: 2026-11-11
---

This article compares upper and lower bounds for various distributed graph problems. $n$ is node count, $m$ is edge count, $D$ is diameter, $\Delta$ is maximum degree. The listed problems concern weighted undirected graphs (with integer edge-weights bounded by a polynomial in $n$) unless otherwise specified.

To summarize, there are only a few remaining polynomial gaps in complexity for the listed global problems (in dense graphs of low diameter):
- **CONGEST:** DFS, exact girth (unweighted), exact SSSP, exact replacement paths, exact max flow (and min-cost flow), exact weighted all-pairs min-cut, triangle detection
- **Congested Clique:** Clique exact SSSP, Clique exact APSP, Clique exact max flow (and min-cost flow)
- **CONGEST Planar Graphs:** exact routing tables
- **Deterministic vs. Randomized CONGEST:** APSP, Exact SSSP, Exact Min-Cut

**Table of contents**

- [CONGEST Round Complexity](#congest-round-complexity)
- [Congested Clique Round Complexity](#congested-clique-round-complexity)
- [CONGEST Planar Graphs](#congest-planar-graphs)
- [Randomized vs. Deterministic Complexity](#randomized-vs-deterministic-complexity)
- [Message Complexity]

## CONGEST Round Complexity

<div class="reference-table" role="region" aria-label="General CONGEST round bounds" tabindex="0" markdown="1">

<table class="bordered-table">
<thead>
<tr>
<th scope="col" markdown="span">Problem</th>
<th scope="col" markdown="span">Upper bound </th>
<th scope="col" markdown="span">Lower bound </th>
</tr>
</thead>
<tbody>
<tr><th class="table-section" colspan="3" markdown="span">Local problems</th></tr>
<tr>
<td markdown="span">MIS</td>
<td markdown="span">$O(\log\Delta+\log^3\log n)$ [[Gha '16]](https://arxiv.org/abs/1506.05093), [[GK '21]](https://arxiv.org/abs/2011.04511)</td>
<td markdown="span">$\Omega\!\left(\frac{\log n}{\log\log n}\right)$ [[KS '26]](https://arxiv.org/abs/2610.18215)<br>$\Omega\!\left(\log^*n+\min\left\{\Delta,\frac{\log\log n}{\log\log\log n}\right\}+\min\left\{\log\Delta,\sqrt{\log n}\right\}\right)$ [[Naor '91]](https://doi.org/10.1137/0404036), [[BBHORS '19]](https://arxiv.org/abs/1901.02441), [[KS '25]](https://arxiv.org/abs/2505.15654)</td>
</tr>
<tr>
<td markdown="span">Maximal matching</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log\Delta+\log^3\log n\right\}\right)$ [[BEPS '16]](https://arxiv.org/abs/1202.1983), [[Fis '17]](https://arxiv.org/abs/1703.00900), [[BEG '18]](https://arxiv.org/abs/1712.00285)</td>
<td markdown="span">$\Omega\!\left(\log^*n+\min\left\{\Delta,\frac{\log\log n}{\log\log\log n}\right\}+\min\left\{\log\Delta,\sqrt{\log n}\right\}\right)$ [[Naor '91]](https://doi.org/10.1137/0404036), [[BBHORS '19]](https://arxiv.org/abs/1901.02441), [[KS '25]](https://arxiv.org/abs/2505.15654)</td>
</tr>
<tr>
<td markdown="span">$\Delta+1$ vertex coloring</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log^3\log n\right\}\right)$ [[BE '09]](https://www.cs.bgu.ac.il/~elkinm/fp136-barenboim.pdf), [[HNT '21]](https://arxiv.org/abs/2105.04700)<br>$O(\log^*n)$ [[HNT '21]](https://arxiv.org/abs/2105.04700)</td>
<td markdown="span">$\Omega(\log^*n)$ [[Naor '91]](https://doi.org/10.1137/0404036)</td>
</tr>
<tr>
<td markdown="span">$\Delta+1$ edge coloring</td>
<td markdown="span">$\tilde O(\operatorname{poly}(\Delta)\log^5n)$ [[BNN '26]](https://arxiv.org/abs/2608.19184)</td>
<td markdown="span">$\Omega\!\left(\frac{\log\log n}{\log\Delta}\right)$ [[CHLPU '18]](https://arxiv.org/abs/1708.04290)</td>
</tr>
<tr>
<td markdown="span">$\Delta^2$ edge coloring</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log^4\log n\right\}\right)$ [[BEG '18]](https://arxiv.org/abs/1712.00285), [[HN '21]](https://arxiv.org/abs/2102.04546)<br>$O(\log^*\Delta)$ [[HN '21]](https://arxiv.org/abs/2102.04546)</td>
<td markdown="span">$\Omega(\log^*n)$ [[Naor '91]](https://doi.org/10.1137/0404036)</td>
</tr>
<tr>
<td markdown="span">$(2+\varepsilon)$-approximation minimum vertex cover</td>
<td markdown="span">$O\!\left(\frac{\log\Delta}{\log\log\Delta}\right)$ [[BCS '16]](https://arxiv.org/abs/1602.03713)</td>
<td markdown="span">$\Omega\!\left(\min\left\{\frac{\log\Delta}{\log\log\Delta},\sqrt{\frac{\log n}{\log\log n}}\right\}\right)$ [[KMW '16]](https://arxiv.org/abs/1011.5470), [[CL '21]](https://arxiv.org/abs/2002.06005)</td>
</tr>
<tr>
<td markdown="span">$(1+\varepsilon)$-approximation maximum cardinality matching</td>
<td markdown="span">$O\!\left(\frac{\log\Delta}{\log\log\Delta}\right)$ [[BCGS '17]](https://arxiv.org/abs/1708.00276)</td>
<td markdown="span">$\Omega\!\left(\min\left\{\frac{\log\Delta}{\log\log\Delta},\sqrt{\frac{\log n}{\log\log n}}\right\}\right)$ [[KMW '16]](https://arxiv.org/abs/1011.5470), [[CL '21]](https://arxiv.org/abs/2002.06005)</td>
</tr>
<tr>
<td markdown="span">Triangle listing</td>
<td markdown="span">$\tilde O(n^{1/3})$ [[CS '19]](https://arxiv.org/abs/1904.08037)</td>
<td markdown="span">$\tilde\Omega(n^{1/3})$ [[ILG '17]](https://arxiv.org/abs/1705.09061), [[PRS '18]](https://arxiv.org/abs/1602.08481)</td>
</tr>
<tr>
<td markdown="span">Triangle detection</td>
<td markdown="span">$\tilde O(n^{1/3})$ [[CS '19]](https://arxiv.org/abs/1904.08037)</td>
<td markdown="span">$\Omega(\log \log n)$ [[AS '25]](https://arxiv.org/pdf/2504.01802)</td>
</tr>
<tr><th class="table-section" colspan="3" markdown="span">Global problems with medium congestion ($\tilde\Omega(D)\cap\tilde o(n)$ rounds)</th></tr>
<tr>
<td markdown="span">BFS</td>
<td markdown="span">$O(D)$</td>
<td markdown="span">$\Omega(D)$</td>
</tr>
<tr>
<td markdown="span">Unweighted replacement paths</td>
<td markdown="span">$O(D)$ [[MR '24]](https://arxiv.org/abs/2205.14797)</td>
<td markdown="span">$\Omega(D)$ [[MR '24]](https://arxiv.org/abs/2205.14797)</td>
</tr>
<tr>
<td markdown="span">Unweighted replacement paths (directed)</td>
<td markdown="span">$\tilde O(n^{2/3}+D)$ [[CCDMNS '25]](https://arxiv.org/abs/2502.15378)</td>
<td markdown="span">$\tilde\Omega(n^{2/3}+D)$ [[CCDMNS '25]](https://arxiv.org/abs/2502.15378)</td>
</tr>
<tr>

<td markdown="span">DFS tree</td>
<td markdown="span">$\tilde O(n^{3/4}+\sqrt{Dn})$ [[GP '17]](https://groups.csail.mit.edu/tds/papers/Parter/disc17-mohsen.pdf)<br>$\tilde O(n^{2/3}+\sqrt{Dn})$ [unpublished]</td>
<td markdown="span">$\Omega(D)$ <br>$\tilde \Omega(D+\sqrt{n})$ [unpublished]</td>
</tr>
<tr>
<td markdown="span">SSSP</td>
<td markdown="span">$\tilde O(D+\sqrt{n}+n^{2/5+o(1)}D^{2/5})$ [[CF '23]](https://nairenc.github.io/nairenc_files/parallelexactsspsqrt.pdf)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049)</td>
</tr>
<tr>
<td markdown="span">$(1+\varepsilon)$-SSSP</td>
<td markdown="span">$\tilde O(\varepsilon^{-1}(D+\sqrt{n}))$ [[BKKL '16b]](https://arxiv.org/abs/1607.05127) [[GKZ '25]](https://arxiv.org/abs/2511.06581)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049)</td>
</tr>
<tr>
<td markdown="span">MST</td>
<td markdown="span">$\tilde O(D+\sqrt{n})$ [[KP '98]](https://courses.csail.mit.edu/6.852/15/papers/KuttenPeleg.pdf)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[PR '00]](https://www.cs.bgu.ac.il/~elkinm/teaching/distr_comp/autumn16/peleg_rub.pdf)</td>
</tr>
<tr>
<td markdown="span">Minimum cut</td>
<td markdown="span">$\tilde O(D+\sqrt{n})$ [[DEMN '21]](https://arxiv.org/abs/2004.09129)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049)</td>
</tr>
<tr>
<td markdown="span">Maximum flow</td>
<td markdown="span">$n^{1/2+o(1)}(D+\sqrt{n})$ [[de Vos '23]](https://arxiv.org/abs/2304.01600)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049)</td>
</tr>
<tr>
<td markdown="span">$(1+\varepsilon)$-maximum flow</td>
<td markdown="span">$\tilde O((D+\sqrt{n})n^{o(1)}\varepsilon^{-3})$ [[GKKLP '15]](https://arxiv.org/abs/1508.04747)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049)</td>
</tr>
<tr>
<td markdown="span">Minimum-cost maximum flow</td>
<td markdown="span">$\tilde O((D+\sqrt{n})n^{1/2+o(1)})$ [[de Vos '23]](https://arxiv.org/abs/2304.01600)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049)</td>
</tr>
<tr>
<td markdown="span">$(1+\varepsilon)$-MCMF</td>
<td markdown="span">?</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049)</td>
</tr>
<tr>
<td markdown="span">$\varepsilon$-Laplacian</td>
<td markdown="span">$O((D+\sqrt{n})n^{o(1)}\log(\varepsilon^{-1}))$ [[FGLPSY '22]](https://arxiv.org/abs/2012.15675)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{n})$ [[FGLPSY '22]](https://arxiv.org/abs/2012.15675)</td>
</tr>
<tr>
<td markdown="span">Weighted replacement paths</td>
<td markdown="span">$O(T_{\mathrm{SSSP}}+h_{st})$ [[MR '24]](https://arxiv.org/abs/2205.14797), [[CF '23]](https://nairenc.github.io/nairenc_files/parallelexactsspsqrt.pdf)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt n)$ [[MR '24]](https://arxiv.org/abs/2205.14797)</td>

</tr>
<tr><th class="table-section" colspan="3" markdown="span">Global problems with either medium or high congestion</th></tr>
<tr>
<td markdown="span">Exact girth (unweighted)</td>
<td markdown="span">$O(n)$ [[HW '12]](https://tik-db.ee.ethz.ch/file/3addb87bcaf363395932dcb5773771e6/), [[CLM '26]](https://arxiv.org/abs/2603.27601)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt n)$ [[MR '24]](https://arxiv.org/abs/2205.14797), [[CLM '26]](https://arxiv.org/abs/2603.27601)</td>
</tr>
<tr><th class="table-section" colspan="3" markdown="span">Global problems with high congestion ($\Omega(n)$ rounds)</th></tr>
<tr>
<td markdown="span">Weighted replacement paths (directed)</td>
<td markdown="span">$\tilde O(n)$ [[MR '24]](https://arxiv.org/abs/2205.14797)</td>
<td markdown="span">$\Omega(n/\log n)$ [[MR '24]](https://arxiv.org/abs/2205.14797)</td>
</tr>
<tr>
<td markdown="span">Unweighted diameter</td>
<td markdown="span">$O(n)$ [[PRT '12]](https://doi.org/10.1007/978-3-642-31585-5_58), [[HW '12]](https://tik-db.ee.ethz.ch/file/3addb87bcaf363395932dcb5773771e6/)</td>
<td markdown="span">$\tilde\Omega(n)$ [[FHW '12]](https://citeseerx.ist.psu.edu/document?doi=f8086e9a4637a60405559d731500a980060c3cb7&repid=rep1&type=pdf)</td>
</tr>
<tr>
<td markdown="span">Unweighted APSP</td>
<td markdown="span">$O(D+n/\log n)$ [[HFQALSJ '16]](https://qiangshenghua.github.io/papers/spaa16.pdf)</td>
<td markdown="span">$\Omega(D+n/\log n)$ [[HW '12]](https://tik-db.ee.ethz.ch/file/3addb87bcaf363395932dcb5773771e6/)</td>
</tr>
<tr>
<td markdown="span">Weighted APSP</td>
<td markdown="span">$\tilde O(n)$ [[BN '19]](https://arxiv.org/abs/1811.03337)</td>
<td markdown="span">$\Omega(n)$ [[CKP '17]](https://arxiv.org/abs/1705.05646)</td>
</tr>
<tr>
<td markdown="span">Minimum-weight cycle (MWC)</td>
<td markdown="span">$\tilde O(n)$ [[BN '19]](https://arxiv.org/abs/1811.03337)</td>
<td markdown="span">$\tilde\Omega(D+\sqrt{m}+n^{2/3})$ [[MR '24]](https://www.cs.utexas.edu/~vlr/papers/podc2024-proc.pdf) [[CCDJMNY '26]](https://arxiv.org/abs/2603.25368) [unpublished]</td>
</tr>
<tr>
<td markdown="span">All-pairs minimum cut (APMC)</td>
<td markdown="span">$\tilde O(n^{5/4})$ [unpublished]</td>
<td markdown="span">$\tilde \Omega(n)$ [unpublished]</td>
</tr>
<tr>
<td markdown="span">Unweighted APMC</td>
<td markdown="span">$\tilde O(n)$ [unpublished]</td>
<td markdown="span">$\tilde \Omega(n)$ [unpublished]</td>
</tr>
<tr>
<td markdown="span">$(1+\varepsilon)$-APMC</td>
<td markdown="span">$\tilde O(n)$ [[KX '16]](https://arxiv.org/abs/1402.3851)</td>
<td markdown="span">$\tilde \Omega(n)$ [unpublished]</td>
</tr>
<tr><th class="table-section" colspan="3" markdown="span">Global problems with very high congestion ($\Omega(n^2)$ rounds)</th></tr>
<tr>
<td markdown="span">Min vertex cover, max independent set, min vertex coloring</td>
<td markdown="span">$\tilde O(n^2)$</td>
<td markdown="span">$\tilde\Omega(n^2)$ [[CKP '17]](https://arxiv.org/abs/1705.05646)</td>
</tr>
<tr>
<td markdown="span">Minimum dominating set</td>
<td markdown="span">$\tilde O(n^2)$ </td>
<td markdown="span">$\tilde\Omega(n^2)$ </td>
</tr>
</tbody>
</table>

</div>

**Note:** The $O(\log^*n)$ vertex-coloring bound assumes $\Delta\geq\log^{2+\varepsilon}n$. The $O(\log^*\Delta)$ edge-coloring bound assumes $\Delta\geq\log^{1+1/\log^*n}n$. $h_{st}$ is the hop lenth of the input path.

**Polynomial Gaps:** DFS, exact girth, exact SSSP, weighted undirected replacement paths, exact max flow, exact APMC.

## Congested Clique Round Complexity

The communication graph is complete, although the input graph may be arbitrary. 
- $\rho$ is the exponent of matrix multiplication in the congested clique. $\rho\leq \frac{1}{9}$ due to the recent result [[OpenAI '26]](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md) of $\omega=9/4$ and the relation $\rho\leq 1-2/\omega$. 
    - [[CKKLPS '15]](https://arxiv.org/abs/1503.04963v1) proves that any congested-clique implementation of a "Strassen-like" matrix multiplication algorithm requires $\Omega(n^{1-2/\omega})=\Omega(n^{1/9})$ rounds. Any implementation of a classical matrix multiplication algorithm requires $\Omega(n^{1/3})$ rounds.
- $\beta$ is the exponent of boolean matrix multiplication in the congested clique. So far, we only know that $0\leq \beta\leq \rho\leq 1/9$.
- $\alpha$ is the exponent of min-plus matrix multiplication. We know $0\leq \alpha\leq 1/3$.

See [[KJ '18] page 12](https://jukkasuomela.fi/doc/clique-complexity.pdf#page=12) for more information.

<div class="reference-table" role="region" aria-label="Congested clique round bounds" tabindex="0" markdown="1">

| Problem and input | Upper bound  | Lower bound  |
| --- | --- | --- |
| MST | $O(1)$ [[Nowicki '21]](https://arxiv.org/abs/1912.04239) | $\Omega(1)$ |
| Min Cut | $\operatorname{polylog}(n)$ [[GN '18]](https://dl.acm.org/doi/10.1145/3212734.3212750) <br> $O(\log \log \log n)$ [unpublished] | $\Omega(1)$ |
| $1+o(1)$ Min Cut | $O(1)$ [[GN '18]](https://dl.acm.org/doi/10.1145/3212734.3212750) | $\Omega(1)$ |
| Exact APMC | $O(\sqrt n)$ [unpublished]| $\Omega(1)$ |
| Exact SSSP | $\tilde O(n^{1/6})$ [[CDKL '19]](https://arxiv.org/abs/1903.05956) <br> $\tilde O(n^{1/29})$ [unpublished] | $\Omega(1)$ |
| $(1+\varepsilon)$-SSSP | $O(\epsilon^{-1}\log \log \log n)$ [[Chechik '26]](https://sigact-stoc.github.io/stoc2027/) | $\Omega(1)$ |
| Exact APSP (unweighted directed/undirected) | $\tilde O(n^\rho)=\tilde O(n^{1/9})$ [[CKKLPS '15]](https://arxiv.org/html/1503.04963v1#S3.SS3) | $\tilde \Omega(n^\beta)=\Omega(1)$ |
| Exact APSP (directed/undirected ) | $\tilde O(n^{\alpha})=\tilde O(n^{1/3})$ [[CKKLPS '15]](https://arxiv.org/html/1503.04963v1#S3.SS3) | $\tilde \Omega(n^\alpha)=\Omega(1)$ |
| $(1+\varepsilon)$-APSP (directed) | $\tilde O(n^\rho)=\tilde O(n^{1/9})$ [[CKKLPS '15]](https://arxiv.org/html/1503.04963v1#S3.SS3) | $\tilde \Omega(n^\beta)=\Omega(1)$ |
| $2+\epsilon$-approximate APSP | $O(\log\log\log n)$ [[BCCDL '26]](https://arxiv.org/abs/2405.02695v2), [[CDMdV '26]](https://arxiv.org/abs/2606.03674) [[Chechik '26]](https://sigact-stoc.github.io/stoc2027/) | $\Omega(1)$ |
| Triangle listing | $O(m/n^{5/3})$ [[CLT '18]](https://arxiv.org/abs/1802.04789) | $\tilde\Omega(n^{1/3})$ when $m=\Theta(n^2)$ [[PRS '21]](https://par.nsf.gov/servlets/purl/10297340) |
| Triangle detection or counting | $\tilde O(n^\rho)=\tilde O(n^{1/9})$ [[CKKLPS '15]](https://arxiv.org/abs/1503.04963) | $\Omega(1)$ |
| Exact girth | $\tilde O(n^\rho)=\tilde O(n^{1/9})$ [[CKKLPS '15]](https://arxiv.org/html/1503.04963v1#S3.SS2) | $\Omega(1)$ |
| Exact minimum-cost flow | $\tilde O(\sqrt n)$ [[FdV '22]](https://arxiv.org/abs/2205.12059) | $\Omega(1)$ |
{: .bordered-table}

</div>

**Polynomial Gaps:** exact SSSP, exact APSP, exact min-cost flow

## CONGEST Planar Graphs

**Note:** Many of the following results make use of the $\tilde O(D)$ round planar embedding algorithm of Ghaffari and Haeupler [[GH '16]](https://groups.csail.mit.edu/tds/papers/Ghaffari/podc16-planar1.pdf)
<div class="reference-table" role="region" aria-label="Planar CONGEST round bounds" tabindex="0" markdown="1">

| Problem | Upper bound  | Lower bound  |
| --- | --- | --- |
| BFS | $O(D)$ | $\Omega(D)$ |
| Planar embedding | $\tilde O(D)$ [[GH '16]](https://groups.csail.mit.edu/tds/papers/Ghaffari/podc16-planar1.pdf) | $\Omega(D)$ [[GH '16]](https://groups.csail.mit.edu/tds/papers/Ghaffari/podc16-planar1.pdf) |
| Balanced separator of size $O(D)$ | $\tilde O(D)$ [[JMR '25]](https://arxiv.org/abs/2504.21620v2), [[ADW '26]](https://arxiv.org/abs/2602.22916) | $\Omega(D)$ |
| MST| $\tilde O(D)$ [[HHW '18]](https://arxiv.org/abs/1801.05127) | $\Omega(D)$ |
| DFS| $\tilde O(D)$ [[JMR '25]](https://arxiv.org/abs/2504.21620v2) | $\Omega(D)$ |
| Minimum Cut | $\tilde O(D)$ [[GZ '22]](https://arxiv.org/abs/2205.14967) | $\Omega(D)$ |
| $(1+\varepsilon)$-SSSP| $\tilde O(\varepsilon^{-1}D)$ [[RGHZL '22]](https://arxiv.org/html/2204.05874#S1) [[GKZ '25]](https://arxiv.org/abs/2511.06581) | $\Omega(D)$ |
| $(1+\varepsilon)$-transshipment| $\tilde O(\varepsilon^{-1}D)$ [[RGHZL '22]](https://arxiv.org/html/2204.05874#S1) [[GKZ '25]](https://arxiv.org/abs/2511.06581) | $\Omega(D)$ |
| Exact SSSP | $\tilde O(\min\{D^2,n\})$ [[LP '19]](https://arxiv.org/abs/1912.11491), [[JMR '25]](https://arxiv.org/abs/2504.21620v2) <br> $\tilde O(D)$ [[Senge '26, unverified]](https://arxiv.org/html/2611.02256v1#S3.SS1) | $\Omega(D)$ |
| Exact APSP (unweighted, compact distance labels) | $\tilde O(D)$ [[LP '19]](https://arxiv.org/html/1912.11491#S4.SS3) | $\Omega(D)$ |
| Exact APSP (weighted, compact distance labels) | $\tilde O(\min\{D^2,n\})$ [[LP '19]](https://arxiv.org/html/1912.11491#S5) | $\Omega(D)$ |
| $(1+\varepsilon)$-APSP (compact distance labels) | $\tilde O(\varepsilon^{-3}D)$ [[DGGHW '23]](https://arxiv.org/abs/2305.02854) | $\Omega(D)$ |
| Unweighted replacement paths | $O(D)$ [[MR '24]](https://arxiv.org/abs/2205.14797) | $\Omega(D)$ |
| Weighted replacement paths | $\tilde O(D+h_{st})$ [[MR '24]](https://arxiv.org/abs/2205.14797) | $\Omega(D)$ |
| $(1+\varepsilon)$-SSSP (directed) | $\tilde O(D)$ [[LTY '26]](https://arxiv.org/abs/2606.31192v2) | $\Omega(D)$ |
| Exact maximum $st$-flow (directed) | $\tilde O(\min\{D^2,n\})$ [[ADPW '25]](https://arxiv.org/abs/2411.11718v4), [[JMR '25]](https://arxiv.org/abs/2504.21620v2) <br> $\tilde O(D)$ [[Senge '26, unverified]](https://arxiv.org/html/2611.02256v1#S3.SS1) | $\Omega(D)$ |
| $(1-\epsilon)$-approximate maximum $st$-flow | $\tilde O(\epsilon^{-2}D)$ [[ADW '26]](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2026.19) | $\Omega(D)$ |
| MWC | $\tilde O(D)$ [[ADPW '25]](https://arxiv.org/abs/2411.11718v4) | $\Omega(D)$ |
| Diameter | $\tilde O(\min\{D^3,n\})$ [[FMW '26]](https://arxiv.org/abs/2608.07187) <br> $\tilde O(D^2)$ [[unpublished]](/articles/tight-planar-diameter/) | $\tilde \Omega(D^2)$ [[unpublished]](/articles/tight-planar-diameter/) |
| Weighted diameter | $O(n)$ | $\Omega(n/\log n)$ [[ACK '20]](https://arxiv.org/abs/2007.02377) |
| Weighted APMC | $O(n)$ | $\Omega(n)$ |
{: .bordered-table}

</div>

$h_{st}$ is the length of the input path.

<!-- ## CONGEST vs. LOCAL Complexity

Both models communicate along the input graph. CONGEST allows $O(\log n)$ bits per edge per direction per round, while LOCAL allows arbitrarily large messages. In LOCAL, every node can learn the full weighted topology in $O(D)$ rounds and compute its part of a global solution locally. The table gives worst-case round bounds and treats $\varepsilon>0$ as fixed.

<div class="reference-table" role="region" aria-label="CONGEST and LOCAL round bounds" tabindex="0" markdown="1">

| Problem | CONGEST upper bound | CONGEST lower bound | LOCAL round bounds |
| --- | --- | --- | --- |
| MIS (worst case over $\Delta$) | $O(\log n)$ [[Luby '86]](https://doi.org/10.1137/0215074) | $\Omega(\log n/\log\log n)$ [[KS '26]](https://arxiv.org/abs/2610.18215) | Same bounds |
| Maximal matching | $O(\min\{\Delta+\log^*n,\log\Delta+\log^3\log n\})$ [[BEPS '16]](https://arxiv.org/abs/1202.1983), [[Fis '17]](https://arxiv.org/abs/1703.00900), [[BEG '18]](https://arxiv.org/abs/1712.00285) | $\Omega(\min\{\log\Delta,\sqrt{\log n}\})$ [[KS '25]](https://arxiv.org/abs/2505.15654) | Same bounds |
| $(\Delta+1)$ vertex coloring | $O(\min\{\sqrt{\Delta}+\log^*n,\log^3\log n\})$ [[FK '26]](https://arxiv.org/abs/2610.16575), [[HNT '21]](https://arxiv.org/abs/2105.04700)<br>$O(\log^*n)$ if $\Delta\ge\log^{2+\delta}n$ for fixed $\delta>0$ [[HNT '21]](https://arxiv.org/abs/2105.04700) | $\Omega(\log^*n)$ [[Naor '91]](https://doi.org/10.1137/0404036) | Same bounds |
| Triangle listing | $\tilde O(n^{1/3})$ [[CS '19]](https://arxiv.org/abs/1904.08037) | $\tilde\Omega(n^{1/3})$ [[ILG '17]](https://arxiv.org/abs/1705.09061) | $\Theta(1)$ |
| BFS | $O(D)$ | $\Omega(D)$ | $\Theta(D)$ |
| DFS tree | $\tilde O(n^{3/4}+\sqrt{Dn})$ [[GP '17, App. D]](https://groups.csail.mit.edu/tds/papers/Parter/disc17-mohsen.pdf#page=25) | $\Omega(D)$ | $\Theta(D)$ |
| MST | $\tilde O(D+\sqrt n)$ [[KP '98]](https://courses.csail.mit.edu/6.852/15/papers/KuttenPeleg.pdf) | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) | $\Theta(D)$ |
| Exact SSSP | $\tilde O(D+\sqrt n+n^{2/5+o(1)}D^{2/5})$ [[CF '23]](https://nairenc.github.io/nairenc_files/parallelexactsspsqrt.pdf) | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) | $\Theta(D)$ |
| $(1+\varepsilon)$-SSSP | $\tilde O(D+\sqrt n)$ [[RGHZL '22]](https://arxiv.org/abs/2204.05874) | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) | $\Theta(D)$ |
| Exact minimum cut | $\tilde O(D+\sqrt n)$ [[DEMN '21]](https://arxiv.org/abs/2004.09129) | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) | $\Theta(D)$ |
| Exact maximum flow | $n^{1/2+o(1)}(D+\sqrt n)$ [[de Vos '23]](https://arxiv.org/abs/2304.01600) | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) | $\Theta(D)$ |
| Unweighted APSP | $O(D+n/\log n)$ [[HFQALSJ '16]](https://qiangshenghua.github.io/papers/spaa16.pdf) | $\Omega(D+n/\log n)$ [[HW '12]](https://tik-db.ee.ethz.ch/file/3addb87bcaf363395932dcb5773771e6/) | $\Theta(D)$ |
| Unweighted diameter | $O(D+n/\log n)$ [[HFQALSJ '16]](https://qiangshenghua.github.io/papers/spaa16.pdf) | $\Omega(D+n/\log n)$ [[FHW '12]](https://doi.org/10.1137/1.9781611973099.91) | $\Theta(D)$ |
| Weighted APSP | $\tilde O(n)$ [[BN '19]](https://arxiv.org/abs/1811.03337) | $\Omega(n)$ [[CKP '17]](https://arxiv.org/abs/1705.05646) | $\Theta(D)$ |
| Exact min vertex cover, max independent set, min vertex coloring | $O(m)$  | $\tilde\Omega(n^2)$ [[CKP '17]](https://arxiv.org/abs/1705.05646) | $\Theta(D)$ |
{: .bordered-table}

</div>

For triangle listing in LOCAL, one round of neighbor-list exchanges suffices. Global problems can require $\Omega(D)$ rounds because a node's output can depend on information that starts $\Omega(D)$ hops away. -->

## Randomized vs. Deterministic Complexity


<div class="reference-table" role="region" aria-label="Randomized and deterministic CONGEST round bounds" tabindex="0" markdown="1">

| Problem | Randomized upper bound | Deterministic upper bound | Lower bound|
| --- | --- | --- | --- |
| MIS | $O(\log n)$ [[Luby '86]](https://doi.org/10.1137/0215074) | $O(\log^2\Delta\cdot\log\log\Delta\cdot\log n)$ [[FGGKR '23]](https://arxiv.org/abs/2209.11651) | $\Omega(\log n/\log\log n)$ [[KS '26]](https://arxiv.org/abs/2610.18215) |
| Maximal matching | $O(\min\{\Delta+\log^*n,\log\Delta+\log^3\log n\})$ [[BEPS '16]](https://arxiv.org/abs/1202.1983), [[Fis '17]](https://arxiv.org/abs/1703.00900), [[BEG '18]](https://arxiv.org/abs/1712.00285) | $O(\min\{\Delta+\log^*n,\log^2\Delta\cdot\log n\})$ [[BEG '18]](https://arxiv.org/abs/1712.00285), [[Fis '17]](https://arxiv.org/abs/1703.00900) | $\Omega(\min\{\log\Delta,\sqrt{\log n}\})$ [[KS '25]](https://arxiv.org/abs/2505.15654) |
| $(\Delta+1)$ vertex coloring | $O(\min\{\sqrt{\Delta}+\log^*n,\log^3\log n\})$ [[FK '26]](https://arxiv.org/abs/2610.16575), [[HNT '21]](https://arxiv.org/abs/2105.04700)<br>$O(\log^*n)$ if $\Delta\ge\log^{2+\delta}n$ for fixed $\delta>0$ [[HNT '21]](https://arxiv.org/abs/2105.04700) | $O(\min\{\sqrt{\Delta}+\log^*n,\log^2\Delta\cdot\log n\})$ [[FK '26]](https://arxiv.org/abs/2610.16575), [[GK '21]](https://arxiv.org/abs/2011.04511) | $\Omega(\log^*n)$ [[Naor '91]](https://doi.org/10.1137/0404036) |
| Triangle listing | $\tilde O(n^{1/3})$ [[CS '19]](https://arxiv.org/abs/1904.08037) | $n^{1/3+o(1)}$ [[CLV '22]](https://arxiv.org/abs/2205.09245) | $\tilde\Omega(n^{1/3})$ [[ILG '17]](https://arxiv.org/abs/1705.09061) |
| BFS | $O(D)$ | $O(D)$ | $\Omega(D)$ |
| DFS tree | $\tilde O(n^{3/4}+\sqrt{Dn})$ [[GP '17, App. D]](https://groups.csail.mit.edu/tds/papers/Parter/disc17-mohsen.pdf#page=25) | $\tilde O(n^{3/4}+\sqrt{Dn})$ [[GP '17, App. D]](https://groups.csail.mit.edu/tds/papers/Parter/disc17-mohsen.pdf#page=25) | $\Omega(D)$ |
| MST | $\tilde O(D+\sqrt n)$ [[KP '98]](https://courses.csail.mit.edu/6.852/15/papers/KuttenPeleg.pdf) | $\tilde O(D+\sqrt n)$ [[KP '98]](https://courses.csail.mit.edu/6.852/15/papers/KuttenPeleg.pdf) | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) |
| Exact SSSP | $\tilde O(D+\sqrt n+n^{2/5+o(1)}D^{2/5})$ [[CF '23]](https://nairenc.github.io/nairenc_files/parallelexactsspsqrt.pdf) | $O(n)$  | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) |
| $(1+\varepsilon)$-SSSP | $\tilde O(D+\sqrt n)$ [[BKKL '16b]](https://arxiv.org/abs/1607.05127) | $\tilde O(D+\sqrt n)$ [[RGHZL '22]](https://arxiv.org/abs/2204.05874) | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) |
| $(1+\varepsilon)$-transshipment | $\tilde O(D+\sqrt n)$ [[GKZ '25]](https://arxiv.org/abs/2511.06581) | $\tilde O(D+\sqrt n)$ [[GKZ '25]](https://arxiv.org/abs/2511.06581) | $\tilde\Omega(D+\sqrt n)$ [[BKKL '16b]](https://arxiv.org/abs/1607.05127) |
| Exact minimum cut | $\tilde O(D+\sqrt n)$ [[DEMN '21]](https://arxiv.org/abs/2004.09129) | $\tilde O(\min\{m,\lambda(D+\sqrt n)\})$ via greedy tree packing [[GZ '22, §3.4]](https://arxiv.org/pdf/2205.14967#page=15) | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) |
| Exact maximum flow and min-cost max flow | $n^{1/2+o(1)}(D+\sqrt n)$ [[de Vos '23]](https://arxiv.org/abs/2304.01600) | $O(m)$  | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) |
| $(1+\varepsilon)$-maximum flow | $(D+\sqrt n)n^{o(1)}$ [[GKKLP '15]](https://arxiv.org/abs/1508.04747) | $O(m)$  | $\tilde\Omega(D+\sqrt n)$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049) |
| Unweighted APSP and diameter | $O(D+n/\log n)$ [[HFQALSJ '16]](https://qiangshenghua.github.io/papers/spaa16.pdf) | $O(D+n/\log n)$ [[HFQALSJ '16]](https://qiangshenghua.github.io/papers/spaa16.pdf) | $\Omega(D+n/\log n)$ [[HW '12]](https://tik-db.ee.ethz.ch/file/3addb87bcaf363395932dcb5773771e6/), [[FHW '12]](https://doi.org/10.1137/1.9781611973099.91) |
| Weighted APSP | $\tilde O(n)$ [[BN '19]](https://arxiv.org/abs/1811.03337) | $\tilde O(n^{4/3})$ [[AR '20]](https://arxiv.org/abs/2005.09588) | $\Omega(n)$ [[CKP '17]](https://arxiv.org/abs/1705.05646) |
| Exact min vertex cover, max independent set, min vertex coloring | $O(m)$  | $O(m)$  | $\tilde\Omega(n^2)$ [[CKP '17]](https://arxiv.org/abs/1705.05646) |
{: .bordered-table}

</div>

Maximal matching has the stronger deterministic lower bound $\Omega(\min\{\Delta,\log n/\log\log n\})$, so at $\Delta=\Theta(\log n)$ randomization reduces the round complexity from at least $\Omega(\log n/\log\log n)$ to at most $O(\log^3\log n)$. [[BBHORS '19]](https://arxiv.org/abs/1901.02441) $\lambda$ is the minimum cut value.

## Message Complexity








<!-- ## Energy complexity: CONGEST and multi-hop RADIO

Energy is the maximum number of awake rounds per node.

| Problem | CONGEST awake complexity | Multi-hop RADIO awake complexity |
| --- | --- | --- |
| Maximal matching | - | $O(\log n\log\Delta)$ [[DGHP '23]](https://arxiv.org/abs/2104.09096) |
| Broadcast | $\Theta(\log n)$ [[CDHHLP '18]](https://arxiv.org/abs/1710.01800) [[BM '21]](https://arxiv.org/abs/2108.01963) | $\Omega(\log n)$–$O(\log n\log\Delta)$ [[CDHHLP '18]](https://arxiv.org/abs/1710.01800) |
| Leader election | $\Omega(\log n)$ - $O(\log n)$ [[BM '21]](https://arxiv.org/abs/2108.01963) | - |
| Minimum cut | $\Omega(\log n)$–$O(\log^7n)$ [unpublished] | $\tilde\Theta(n)$ [[Chang '23]](https://arxiv.org/abs/1805.04071) |
| BFS | $O(\log^7n)$ [[DH '22]](https://arxiv.org/abs/2205.12830) | $O(\log^9n)$ [[DH '22]](https://arxiv.org/abs/2205.12830) |
| SSSP | $\Omega(\log n)$ [[CDHHLP '18]](https://arxiv.org/abs/1710.01800)<br>$O(\log^{26}n)$ [[GT '24]](https://arxiv.org/abs/2409.15470) | - |
| MST | $\Theta(\log n)$ [[AMP '24]](https://arxiv.org/abs/2204.08385) | $\Omega(\log n)$–? [[AMP '24]](https://arxiv.org/abs/2204.08385) |
| Diameter | $\tilde\Theta(n)$ [[DPR '26]](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2026.13) | $\tilde\Theta(n)$ [[Chang '23]](https://arxiv.org/abs/1805.04071) |
{: .bordered-table}

## Source table 3: general, planar, and clique graphs

"General," "Planar," and "Clique" give round complexity. The two energy columns apply to general and planar graphs, respectively.

| Problem | General rounds | General energy | Planar rounds | Planar energy | Clique rounds |
| --- | --- | --- | --- | --- | --- |
| BFS | $\Theta(D)$ | $O(\log^3n)$ | $\Theta(D)$ | $O(\log^3n)$ | $O(1)$ (trivial) |
| MST | $\tilde\Theta(D+\sqrt n)$ | $\Theta(\log n)$ | $\tilde\Theta(D)$ [[GH '16]](https://groups.csail.mit.edu/tds/papers/Ghaffari/soda16-planar2.pdf) | $\Theta(\log n)$ | $\Theta(1)$ [[JN '18]](https://arxiv.org/abs/1707.08484) |
| Minimum cut | $\tilde\Theta(D+\sqrt n)$ | $O(\log^7n)$ | $\tilde\Theta(D)$ [[GZ '22]](https://arxiv.org/abs/2205.14967) | $O(\log^7n)$ | $O(\log^2n)$ [[GN '18]](https://folia.unifr.ch/global/documents/202934) |
| Approximate minimum cut | $\tilde\Theta(D+\sqrt n)$ | $O(\varepsilon^{-5}\log^4n)$ | $\tilde\Theta(D)$ | $O(\varepsilon^{-5}\log^4n)$ | $\Theta(1)$ [[GN '18]](https://folia.unifr.ch/global/documents/202934) |
| Simple minimum cut | $\tilde\Theta(D+\sqrt n)$ | $O(\log^7n)$ | $\tilde\Theta(D)$ | $O(\log^2n)$ | $O(\log^2n)$ [[GN '18]](https://folia.unifr.ch/global/documents/202934) |
| DFS | $\Omega(D)$–$O(n)$ | — | $\tilde\Theta(D)$ | — | $\Theta(1)$ (trivial) |
| Minimum-weight cycle | $\tilde\Theta(n)$ | $\tilde\Theta(n)$ | $\tilde\Theta(D)$ | — | — |
| Girth | — | — | — | — | $\tilde O(n^{0.158})$ [[CKKLPS '15]](https://arxiv.org/abs/1503.04963) |
| SSSP | $\tilde O(\sqrt n+D+n^{2/5+o(1)}D^{2/5})$ | $O(\log^{26}n)$ | — | $O(\log^{26}n)$ | $\tilde O(n^{1/6})$ [[CDKL '19]](https://arxiv.org/abs/1903.05956) |
| Approximate SSSP | $\tilde O(D+\sqrt n)$ [[BKKL '16b]](https://arxiv.org/abs/1607.05127) | $O(\log^{26}n)$ | $\tilde O(D)$ [[RGHZL '22]](https://arxiv.org/abs/2204.05874) | $O(\log^{23}n)$ | $\operatorname{polylog}(n)$ [[BFKL '16a]](https://arxiv.org/abs/1607.05127) |
| APSP | — | $\tilde\Theta(n)$ | — | — | $\tilde O(n^{0.158})$ [[CKKLPS '15]](https://arxiv.org/abs/1503.04963) |
| Approximate APSP | — | — | — | — | $\tilde O(n^{0.158})$ [[CKKLPS '15]](https://arxiv.org/abs/1503.04963) |
| $O(1)$-approximate APSP | — | — | — | — | $\Theta(1)$ [[BCCDL '24]](https://arxiv.org/abs/2405.02695) |
| Maximum flow | $m^{3/7+o(1)}(D+\sqrt n D^{1/4})$ | — | $\tilde O(D^2)$ | — | $O(\sqrt n)$ [[FdV '22]](https://arxiv.org/abs/2205.12059) |
| Approximate maximum flow | $(D+\sqrt n)n^{o(1)}$ | — | $\tilde O(D^2)$ | — | $O(\sqrt n)$ [[FdV '22]](https://arxiv.org/abs/2205.12059) |
| Approximate Laplacian | — | — | — | — | $\tilde O(\sqrt n)$ [[FdV '22]](https://arxiv.org/abs/2205.12059) |
| Minimum-cost maximum flow | — | — | — | — | $\tilde O(\sqrt n)$ [[FdV '22]](https://arxiv.org/abs/2205.12059) |
| Matrix multiplication | — | — | — | — | $\tilde O(n^{0.158})$ [[CKKLPS '15]](https://arxiv.org/abs/1503.04963) |
| Triangle counting | — | — | — | — | $\tilde O(n^{0.158})$ [[CKKLPS '15]](https://arxiv.org/abs/1503.04963) |
| Trivial upper bound | $O(m)$ | $O(m)$ | $O(n)$ | ? | $O(n)$ |
{: .bordered-table} -->

<!-- ## Local problems: randomized versus deterministic CONGEST


<table class="bordered-table">
<thead>
<tr><th rowspan="2" markdown="span">Problem</th><th colspan="2">Randomized</th><th colspan="2">Deterministic</th></tr>
<tr><th>Upper bound</th><th>Lower bound</th><th>Upper bound</th><th>Lower bound</th></tr>
</thead>
<tbody>
<tr>
<td markdown="span">MIS</td>
<td markdown="span">$O(\log\Delta+\log^3\log n)$ [[Gha '16]](https://arxiv.org/abs/1506.05093), [[GK '21]](https://arxiv.org/abs/2011.04511)</td>
<td markdown="span">$\Omega\!\left(\frac{\log n}{\log\log n}\right)$ [[KS '26]](https://arxiv.org/abs/2610.18215)<br>$\Omega\!\left(\log^*n+\min\left\{\Delta,\frac{\log\log n}{\log\log\log n}\right\}+\min\left\{\log\Delta,\sqrt{\log n}\right\}\right)$ [[Naor '91]](https://doi.org/10.1137/0404036), [[BBHORS '19]](https://arxiv.org/abs/1901.02441), [[KS '25]](https://arxiv.org/abs/2505.15654)</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log^2\Delta\,\log\log\Delta\,\log n\right\}\right)$ [[BE '09]](https://www.cs.bgu.ac.il/~elkinm/fp136-barenboim.pdf), [[FGGKR '23]](https://arxiv.org/abs/2209.11651)</td>
<td markdown="span">$\Omega\!\left(\log^*n+\min\left\{\Delta,\frac{\log n}{\log\log n}\right\}\right)$ [[Lin '92]](https://courses.csail.mit.edu/6.852/08/papers/Linial.pdf), [[BBHORS '19]](https://arxiv.org/abs/1901.02441)</td>
</tr>
<tr>
<td markdown="span">Maximal matching</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log\Delta+\log^3\log n\right\}\right)$ [[BEPS '16]](https://arxiv.org/abs/1202.1983), [[Fis '17]](https://arxiv.org/abs/1703.00900), [[BEG '18]](https://arxiv.org/abs/1712.00285)</td>
<td markdown="span">$\Omega\!\left(\log^*n+\min\left\{\Delta,\frac{\log\log n}{\log\log\log n}\right\}+\min\left\{\log\Delta,\sqrt{\log n}\right\}\right)$ [[Naor '91]](https://doi.org/10.1137/0404036), [[BBHORS '19]](https://arxiv.org/abs/1901.02441), [[KS '25]](https://arxiv.org/abs/2505.15654)</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log^2\Delta\,\log n\right\}\right)$ [[BEG '18]](https://arxiv.org/abs/1712.00285), [[Fis '17]](https://arxiv.org/abs/1703.00900)</td>
<td markdown="span">$\Omega\!\left(\log^*n+\min\left\{\Delta,\frac{\log n}{\log\log n}\right\}\right)$ [[Lin '92]](https://courses.csail.mit.edu/6.852/08/papers/Linial.pdf), [[BBHORS '19]](https://arxiv.org/abs/1901.02441)</td>
</tr>
<tr>
<td markdown="span">$\Delta+1$ vertex coloring</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log^3\log n\right\}\right)$ [[BE '09]](https://www.cs.bgu.ac.il/~elkinm/fp136-barenboim.pdf), [[HNT '21]](https://arxiv.org/abs/2105.04700)<br>$O(\log^*n)$ when $\Delta\geq\log^{2+\varepsilon}n$ [[HNT '21]](https://arxiv.org/abs/2105.04700)</td>
<td markdown="span">$\Omega(\log^*n)$ [[Naor '91]](https://doi.org/10.1137/0404036)</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log^2\Delta\,\log n\right\}\right)$ [[BE '09]](https://www.cs.bgu.ac.il/~elkinm/fp136-barenboim.pdf), [[GK '21]](https://arxiv.org/abs/2011.04511)</td>
<td markdown="span">$\Omega(\log^*n)$ [[Lin '92]](https://courses.csail.mit.edu/6.852/08/papers/Linial.pdf)</td>
</tr>
<tr>
<td markdown="span">$\Delta+1$ edge coloring</td>
<td markdown="span">$\tilde O(\operatorname{poly}(\Delta)\log^5n)$ [[BNN '26]](https://arxiv.org/abs/2608.19184)</td>
<td markdown="span">$\Omega\!\left(\frac{\log\log n}{\log\Delta}\right)$ [[CHLPU '18]](https://arxiv.org/abs/1708.04290)</td>
<td markdown="span">$\tilde O(\operatorname{poly}(\Delta)\log^5n)$ [[BNN '26]](https://arxiv.org/abs/2608.19184)</td>
<td markdown="span">$\Omega\!\left(\frac{\log n}{\log\Delta}\right)$ [[CHLPU '18]](https://arxiv.org/abs/1708.04290)</td>
</tr>
<tr>
<td markdown="span">$\Delta^2$ edge coloring</td>
<td markdown="span">$O\!\left(\min\left\{\Delta+\log^*n,\log^4\log n\right\}\right)$ [[BEG '18]](https://arxiv.org/abs/1712.00285), [[HN '21]](https://arxiv.org/abs/2102.04546)<br>$O(\log^*\Delta)$ when $\Delta\geq\log^{1+\frac{1}{\log^*n}}n$ [[HN '21]](https://arxiv.org/abs/2102.04546)</td>
<td markdown="span">$\Omega(\log^*n)$ [[Naor '91]](https://doi.org/10.1137/0404036)</td>
<td markdown="span">$O(\Delta+\log^*n)$ [[BEG '18]](https://arxiv.org/abs/1712.00285)</td>
<td markdown="span">$\Omega(\log^*n)$ [[Lin '92]](https://courses.csail.mit.edu/6.852/08/papers/Linial.pdf)</td>
</tr>
<tr>
<td markdown="span">$(2+\varepsilon)$-approximation minimum vertex cover</td>
<td markdown="span">$O\!\left(\frac{\log\Delta}{\log\log\Delta}\right)$ [[BCS '16]](https://arxiv.org/abs/1602.03713)</td>
<td markdown="span">$\Omega\!\left(\min\left\{\frac{\log\Delta}{\log\log\Delta},\sqrt{\frac{\log n}{\log\log n}}\right\}\right)$ [[KMW '16]](https://arxiv.org/abs/1011.5470), [[CL '21]](https://arxiv.org/abs/2002.06005)</td>
<td markdown="span">$O\!\left(\frac{\log\Delta}{\log\log\Delta}\right)$ [[BCS '16]](https://arxiv.org/abs/1602.03713)</td>
<td markdown="span">$\Omega\!\left(\min\left\{\frac{\log\Delta}{\log\log\Delta},\sqrt{\frac{\log n}{\log\log n}}\right\}\right)$ [[KMW '16]](https://arxiv.org/abs/1011.5470), [[CL '21]](https://arxiv.org/abs/2002.06005)</td>
</tr>
<tr>
<td markdown="span">$(1+\varepsilon)$-approximation maximum cardinality matching</td>
<td markdown="span">$O\!\left(\frac{\log\Delta}{\log\log\Delta}\right)$ [[BCGS '17]](https://arxiv.org/abs/1708.00276)</td>
<td markdown="span">$\Omega\!\left(\min\left\{\frac{\log\Delta}{\log\log\Delta},\sqrt{\frac{\log n}{\log\log n}}\right\}\right)$ [[KMW '16]](https://arxiv.org/abs/1011.5470), [[CL '21]](https://arxiv.org/abs/2002.06005)</td>
<td markdown="span">$\operatorname{polylog}(n)$ for fixed $\varepsilon$ [[FMU '22]](https://doi.org/10.1145/3519935.3520039)</td>
<td markdown="span">$\Omega\!\left(\min\left\{\frac{\log\Delta}{\log\log\Delta},\sqrt{\frac{\log n}{\log\log n}}\right\}\right)$ [[KMW '16]](https://arxiv.org/abs/1011.5470), [[CL '21]](https://arxiv.org/abs/2002.06005)</td>
</tr>
<tr>
<td markdown="span">Triangle listing</td>
<td markdown="span">$\tilde O(n^{1/3})$ [[CS '19]](https://arxiv.org/abs/1904.08037)</td>
<td markdown="span">$\tilde\Omega(n^{1/3})$ [[ILG '17]](https://arxiv.org/abs/1705.09061), [[PRS '18]](https://arxiv.org/abs/1602.08481)</td>
<td markdown="span">$n^{1/3+o(1)}$ [[CLV '22]](https://arxiv.org/abs/2205.09245)</td>
<td markdown="span">$\tilde\Omega(n^{1/3})$ [[ILG '17]](https://arxiv.org/abs/1705.09061), [[PRS '18]](https://arxiv.org/abs/1602.08481)</td>
</tr>
</tbody>
</table> -->

<!-- ### Global problems with nearly matching deterministic and randomized bounds



- **Broadcast, BFS, leader election, and basic tree aggregates:** $\Theta(D)$ rounds using flooding, BFS, and convergecast; these algorithms are deterministic.
- **MST:** $\tilde\Theta(D+\sqrt n)$; the upper bound is deterministic [[KP '98]](https://courses.csail.mit.edu/6.852/15/papers/KuttenPeleg.pdf), matching the randomized lower bound [[PR '00]](https://www.cs.bgu.ac.il/~elkinm/teaching/distr_comp/autumn16/peleg_rub.pdf).
- **$(1+\varepsilon)$-SSSP and transshipment:** deterministic $\tilde O(\varepsilon^{-1}(D+\sqrt n))$ [[GKZ '25]](https://arxiv.org/abs/2511.06581), matching the randomized round bound and the $\tilde\Omega(D+\sqrt n)$ lower bound for fixed $\varepsilon$ [[DHKKNPPW '11]](https://arxiv.org/abs/1011.3049).
- **Exact unweighted APSP and unweighted diameter:** deterministic $O(n)$ via pipelined BFS from all sources; near-linear randomized lower bounds leave at most logarithmic factors. See the independent algorithms of [[HW '12]](https://tik-db.ee.ethz.ch/file/3addb87bcaf363395932dcb5773771e6/) and [PRT '12 ?].
- **Exact minimum vertex cover, maximum independent set, and minimum vertex coloring:** deterministic topology gathering takes $O(m)\subseteq O(n^2)$ rounds, matching worst-case randomized $\tilde\Omega(n^2)$ lower bounds [[CKP '17]](https://arxiv.org/abs/1705.05646). Local computation is unrestricted. -->

<!-- ### Global problems with remaining randomized/deterministic gaps


| Problem | Randomized upper bound | Deterministic upper bound |
| --- | --- | --- |
| Exact SSSP | $\tilde O(D+\sqrt n+n^{2/5+o(1)}D^{2/5})$ [[CF '23]](https://nairenc.github.io/nairenc_files/parallelexactsspsqrt.pdf) | $O(n)$ |
| Weighted APSP | $\tilde O(n)$ [[BN '19]](https://arxiv.org/abs/1811.03337) | $\tilde O(n^{4/3})$ [[AR '20]](https://arxiv.org/abs/2005.09588) |
| Exact minimum cut | $\tilde O(D+\sqrt n)$ [[DEMN '21]](https://arxiv.org/abs/2004.09129) | $\tilde O(\lambda^4(D+\sqrt n))$ [[NS '14]](https://arxiv.org/abs/1408.0557) |
| DFS | $\tilde O(n^{3/4}+\sqrt{Dn})$ [[GP '17]](https://groups.csail.mit.edu/tds/papers/Parter/disc17-mohsen.pdf) | $O(n)$ |
| Exact maximum flow / MCMF | $n^{1/2+o(1)}(D+\sqrt n)$ [[de Vos '23]](https://arxiv.org/abs/2304.01600) | - |
| $(1+\varepsilon)$-maximum flow | $(D+\sqrt n)n^{o(1)}\varepsilon^{-3}$ [[GKKLP '15]](https://arxiv.org/abs/1508.04747) | - |
| $\varepsilon$-Laplacian solving | $(D+\sqrt n)n^{o(1)}\log(\varepsilon^{-1})$ [[FGLPSY '21]](https://arxiv.org/abs/2012.15675) | - |
{: .bordered-table} -->




