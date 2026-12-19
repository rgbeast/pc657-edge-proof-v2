---
title: Strong spatial mixing for five-colorings of the square lattice in Lean
author: |
  Grigory I. Rubtsov\
  \small Institute for Nuclear Research of the Russian Academy of Sciences\
  \small ORCID 0000-0002-6106-2673
date: ""
abstract: |
  We prove strong spatial mixing for proper five-colorings of the square lattice on arbitrary finite regions. If two admissible exterior colorings differ at one vertex, the total variation distance between their joint marginals on any nonempty set at distance $d$ from that vertex is at most $4(124/125)^{\lfloor(d-1)/2\rfloor}$. The bound is independent of the size of the observation set. We follow a disagreement through two generations and retain the local coloring counts in a common convex mixture. A quadratic estimate controls products of their means. We formalize the strong spatial mixing theorem in Lean 4, including the finite inequalities that establish contraction. For several boundary defects we obtain a sum of contributions controlled by walks inside the region.
---

We address Physics Commons PC-657 [\[1\]](https://openrsi.foundation/openrsi-physics/#commons/p/PC-657). We give a formal proof in Lean 4. Sections 2–4 develop the two-generation estimate. Section 5 explains the local case analysis, and Section 6 gives the extension to several defects.

**Context.** Recursive edge comparisons go back to Goldberg, Martin and Paterson [\[2\]](https://www.cs.ox.ac.uk/people/leslieann.goldberg/papers/spatial.pdf) and are developed for the square lattice by Goldberg et al. [\[3\]](https://arxiv.org/abs/math-ph/0507067). The six-color result also follows from the block method of Achlioptas et al. [\[4\]](https://arxiv.org/abs/cond-mat/0508737). The free-rectangle sampling result of Platnick and Randall [\[5\]](https://arxiv.org/abs/2611.35288) leaves the five-color strong mixing question open. Hernandez [\[6\]](https://github.com/OpenRSI-Foundation/physics-commons/issues/563) gives weak mixing under a strip input and strong bounds for restricted geometries. Our two-generation certificate directly treats the distance to the changed site, with no restriction on common boundary sites. None of these previous estimates is needed in the proof.

**Relation to the first paper.** We retain the coupling and convexity arguments of Rubtsov [\[7\]](https://github.com/rgbeast/pc657-edge-proof/blob/23f0580f189630b682d9464da7961266f0c11048/edge_proof.pdf). The proof of the local bound here combines analytic estimates with a decomposition of the weights at the two outer children. Lean checks the geometric reduction, each finite inequality and the final inference.

## 1. Statement

Let $\Lambda$ be any finite vertex set in the square lattice. Give every edge from $\Lambda$ to its complement its own forbidden color at the interior endpoint. Use the uniform distribution on proper five-colorings respecting these restrictions. Write $d$ for ambient Manhattan distance, and set $\rho=124/125$.

**Theorem.** Change one edge restriction at $v$. For every nonempty $U\subseteq\Lambda$ the total variation distance of the two **joint** laws on $U$ is at most
$$
\rho^{\lfloor d(v,U)/2\rfloor}.
$$
Consequently the answer to PC-657 is affirmative. With one changed exterior vertex $y$ and $\ell=d(y,U)$ the bound is
$$
\min\{1,4\rho^{\lfloor(\ell-1)/2\rfloor}\}
\le (4/\rho)\exp(-c\ell),\qquad c=\tfrac12\log(125/124)>0.
$$
This also implies the requested inequality with a factor $|U|$.

Indeed the nonempty extension hypotheses imply propriety of both exterior assignments on exterior edges. Thus each endpoint law is exactly the edge-restriction law. Change up to four edge restrictions in succession and use the triangle inequality and $d(v,U)\ge\ell-1$. Intermediate edge restrictions need not agree on edges meeting the same exterior vertex. They always give a nonempty sample space. Greedy completion works from any compatible partial assignment since each vertex sees at most four constraints.

## 2. Propagating one disagreement

Release the changed restriction at $v$ to form the cavity distribution. The other active neighbors of $v$ are its $k\le3$ children. The remaining $3-k$ fixed restrictions leave a list $L$ at $v$ of size at least $k+2$. Every color in $L$ has positive probability by greedy completion. Write $p_i$ for the cavity probabilities. Label the two competing forbidden colors 0 and 1, interchanging the two laws if necessary so that $a=p_0\ge b=p_1$. If $a=0$ the laws coincide. Otherwise $0\in L$. Put
$$
I=L\setminus\{0,1\},\qquad r=(a-b)/(1-b)\in[0,1].
$$
If $k=0$, deleting $v$ leaves identical laws on the remaining vertices. Henceforth $k>0$, so $I$ is nonempty.

Couple the root laws conditioned to avoid 0 and to avoid 1. Match the minimum mass for each color. The only excess on the second side is at 0. On the first side the excess at $j$ pairs with 0 with mass
$$
\pi_1=b/(1-a),\qquad
\pi_j=r p_j/(1-a)\quad(j\in I).
$$
These follow by subtracting the probabilities $p_j/(1-b)$ from $p_j/(1-a)$ for $j\in I$. The total discrepancy is $a/(1-b)$. A matched pair admits an identical completion. When $1\notin L$, omit the zero-mass branch.

In a mismatched branch $(j,0)$ delete $v$. Its children now have one pin each, initially forbidding $j$. Switch them one at a time to forbidding 0. Average the triangle inequality over all orders. At a step switching child $i$, let $S$ be the children already switched. Write $X,Y$ for the numbers of residual colorings before and after this step, and $m$ for the number satisfying both conditions. Then the total variation distance between the two **color laws at the child** is exactly
$$
\alpha_{j,S,i}=1-\frac{m}{\max(X,Y)}.
$$
Indeed each common color has the same count in both systems, and all other colors occur on at most one side. Both denominators are positive. Couple the child maximally. For equal colors use the same completion. For unequal colors delete $i$ and interpolate changes at its $d_i$ remaining active neighbors one edge at a time. Each new edge comparison has a root at distance two from $v$. This argument uses only conditional uniformity and the triangle inequality. Shared vertices can receive a charge in both comparisons.

Let $\mathrm{Av}$ denote the uniform average over orders, with $S_i$ the set preceding $i$. Define
$$
B_j=\mathrm{Av}\sum_i d_i\alpha_{j,S_i,i},\qquad
F=\frac{b B_1+r\sum_{j\in I}p_jB_j}{1-a},
$$
taking $B_1=0$ in the omitted branch. For $k=0$ or $\sum d_i=0$ take $F=0$.

**Two-step lemma.** The switch orders can be chosen so that the total charge is at most $\rho$. Bounding $F$ suffices, since for each branch some order has cost at most its average. The formal statement `CountBound` allows the proof to supply a route of switches for each branch directly. In the induction below $F$ can also denote the resulting weighted charge.

To deduce the theorem, induct on the number of active vertices. At distance zero or one use TV at most one. At distance $s\ge2$, neither the root nor any child belongs to $U$. The TV of the joint law on $U$ is bounded by the average of the conditional TVs under any coupling of the exposed colors, by the triangle inequality applied to the mixture. Apply this observation twice as above. Each last comparison contributes at most $\rho^{\lfloor s/2\rfloor-1}$ by induction on the smaller region, since its distance to $U$ is at least $s-2$. Multiplying by $F$ proves the assertion, including when no comparison remains.

**Why take two steps?** Consider the origin with its north, east and south neighbors active. The west pin switches from 0 to 1. Give the northwest and southwest pins color 4, northeast 0, southeast 1, and the axial pins at distance two to the north, east and south colors 1, 4 and 0 respectively. Both exterior assignments are proper. The three children each have list $\{2,3\}$ before seeing the root. Cavity counts at the root are $(8,8,1,1,8)$. Its mismatch probability is $4/9$, so counting three outgoing changes gives $4/3$. The second-generation charge is zero. This disproves the corresponding one-step unweighted contraction, even for physical exteriors.

## 3. A convex set of count vectors

Call all active neighbors of children other than $v$ grandchildren. Freeze everything outside the root, children and grandchildren. There are no edges within either generation, and no grandchild touches the root. A grandchild touches $t=1$ or $2$ children. Its list after freezing has size at least $1+t$, since at most $4-t$ constraints are fixed. In sums over its color replace that list by all sublists of size $1+t$, weighting each by the reciprocal of the number of such sublists containing a specified member. That number is $\binom{|L'|-1}{t}$ for a list $L'$. The identity holds for every choice of child colors simultaneously.

Call each resulting system a row. A private grandchild contributes $|A\setminus\{x\}|$ to the weight of child color $x$, with $|A|=2$. A pin contributes the same factor with a singleton $A$. A shared grandchild contributes $|A\setminus\{x,y\}|$ for the two colors with $|A|=3$. Multiply these factors to obtain the weight of each child tuple. Let $Z_i$ be its summed weight over tuples avoiding $i$ at all children for $i\in L$, and zero otherwise. Write $Z=\sum_i Z_i$. The counts $X,Y,m$ are sums of the same weights with their corresponding bans. Each $Z_i$ for $i\in L$ is positive. Each child can avoid its pins and the root color, and each grandchild can then avoid its incident child colors.

The vector of **all** unnormalized counts in the original problem is a positive linear combination of row vectors. This includes the comparisons after deleting the root because the frozen restrictions and the sublist expansion do not use its color. Divide every coordinate by the cavity total. This yields one common convex combination of the normalized row vectors, with weights proportional to the previous coefficients times the row totals $Z$. Denote this expectation by $E$. In particular the root probabilities are $E(Z_i/Z)$. No hypothesis on independence in this mixture is made.

For normalized counts $x=X/Z,y=Y/Z,q=m/Z$, any $u\ge0$ gives
$$
1-\frac q{\max(x,y)}
\le 1-2u\sqrt q+u^2\max(x,y).
$$
The difference is $(\sqrt q-u\max(x,y))^2$ divided by $\max(x,y)$. The right side is convex in the normalized counts. Thus each $B_j$ is bounded above by $E C_j$, where $C_j$ is the row average over orders of the sum of the right sides weighted by $d_i$, or any certified upper bound on this average. In each application of convexity, fix $u$ across the rows being mixed. It may depend on the switch and its position in the order. Put $C_1=0$ if $1\notin L$. All $C_j$ are nonnegative.

## 4. A quadratic bound valid on the entire mixture

In this section lower-case $a,b,p_j$ inside expectations denote row coordinates $Z_0/Z,Z_1/Z,Z_j/Z$. The orientation $Ea\ge Eb$ applies only to the mixture. Keep $r=(Ea-Eb)/(1-Eb)$ fixed. For a certificate interval $[r_0,R]$ containing $r$, put
$$
w=|I|,\quad c=C_1,\quad d=w^{-1}\sum_{j\in I}C_j,\quad
P_j=p_j-w^{-1}\sum_{i\in I}p_i,\quad D_j=C_j-d.
$$
Define
$$
h=a-r-(1-r)b,\quad
g=(1-r)(Rd-1),\quad z=1-r+c-R(2-r)d.
$$
We have $Eh=0$ and $\sum_{j\in I}Ep_j=1-r-(2-r)Eb$. By Section 3 and $r\le R$,
$$
\begin{aligned}
(1-Ea)(F-1)
&\le Ea-1+(Eb)(Ec)+R\sum_{j\in I}(Ep_j)(EC_j)\\
&=Eg+(Eb)(Ez)+R\sum_{j\in I}(EP_j)(ED_j).
\end{aligned}
$$
In the last equality, expand the centered product and use $Ea=r+(1-r)Eb$.

For $m_0,n>0$ and arbitrary $v,t,l$ it suffices that **every row** satisfy
$$
g+vb+lh+
\frac{(m_0 b+z+th-v)^2}{4m_0}
+\frac{R}{4n}\sum_{j\in I}(nP_j+D_j)^2
\ \le -1/125. \tag{1}
$$
Indeed $xy\le vx+(m_0x+y-v)^2/(4m_0)$ by completing the square. Apply it to $x=Eb,y=E(z+th)$, and its $v=0$ version to each centered product with $n$ replacing $m_0$. The square of a mean is bounded by the mean square. Adding $lEh=0$ gives the expectation of (1) as an upper bound. Since $0<1-Ea\le1$, this proves the two-step lemma. For fixed parameters and fixed upper endpoint $R$ the left side of (1) is convex in $r$, being affine plus squares of affine functions with nonnegative coefficients. It suffices to check both endpoints with the same parameters.

## 5. Closing the local bound in Lean

**From a neighborhood to a case.** Order the children around $v$. With three children, write $A,B,C$ for their positions, with $A$ and $C$ opposite. A vertex other than $v$ can be adjacent to both $A$ and $B$ only at their common diagonal, and likewise for $B,C$. Let $e,f$ indicate whether these two sites are active. The outgoing degrees are $d_A,d_B,d_C$. For example, $d_A$ lies between $e$ and $2+e$ because an absent diagonal leaves a fixed pin. The corresponding ranges are $[e+f,1+e+f]$ at $B$ and $[f,2+f]$ at $C$.

The formal case key records the number of children, the missing root colors, the two diagonal indicators and the three degrees. Absent positions contribute zeros. Relabeling colors and reflecting the geometry reduce the active cases to 83 keys. The proof of coverage starts from a region and its pins. It supplies a matching key and an ordering of the actual children. A neighborhood with no outgoing edge needs no key. The theorem `counts_dense` in [\[8\]](lean/EdgeRefined.lean) combines this reduction with bounds for the individual cases.

\clearpage

**The last seven keys.** For three children the root has no remaining pins. We abbreviate the key by $ef d_A d_B d_C$. After the earlier cases are discharged, five propositions suffice for the seven keys below. Each proposition asserts that a finite list of tests returns true. The corresponding soundness proofs turn that equality into the required inequalities for every compatible neighborhood.

| Keys | Reduction | Lean module |
|:---|:---|:---|
| 11232, 11223, 11133 | Common bound for two diagonals | `EdgeSharedAll` |
| 10322 | One active diagonal | `EdgeSingleAll` |
| 11233 | Retain the central private factor | `EdgeCenterAll` |
| 11323 | Decompose both outer weights | `EdgeLayerAll` |
| 11333 | Combine decomposed and original weights | `EdgeHybridAll` |

**Decomposing the outer weights.** In the last two cases each outer child has two private grandchildren with two-element lists $P,Q$. For child color $i$ the private weight is
$$
w_i=|P\setminus\{i\}|\,|Q\setminus\{i\}|\in\{1,2,4\}.
$$
For a set $S$ of two or three colors put $L_S(i)=1+3\mathbf 1_{i\in S}$. We can choose three such sets, allowing repetitions, so that
$$
3w_i=L_{S_1}(i)+L_{S_2}(i)+L_{S_3}(i).
$$
Indeed include each color of weight four in all three sets, each of weight two in one, and each of weight one in none. When $|P\cap Q|$ is zero, one or two, the respective numbers of colors of weight four are one, two and three. The numbers of colors of weight two are four, two and zero. Distribute these last colors in groups of sizes $(1,1,2)$, $(1,1,0)$ and $(0,0,0)$, respectively. This proves the identity and the size restriction [\[9\]](lean/EdgeWingLayers.lean).

Every unnormalized count is linear in each outer weight separately. Substitution on both sides therefore expresses the entire count vector as the mean of nine vectors. For totals $Z_h$ of these nine vectors, the normalized mixture has weights $Z_h/\sum_j Z_j$. Using equal weights after normalization would generally give an incorrect bound. The convexity arguments in Sections 3 and 4 transfer the inequalities from the nine components to the original vector [\[10\]](lean/EdgeLayerMix.lean).

For key 11333 the proof uses a disjunction [\[11\]](lean/EdgeHybridBound.lean). For a pair of sets in the decomposition, either the component passes the test or every original pair compatible with these sets passes directly. Compatibility requires every color of weight four to lie in the corresponding set and every color of weight one to lie outside it. Fix an original pair and one interval. If the original test fails, the second alternative is impossible for each of its nine components. All nine then satisfy the first alternative, so convexity still gives the desired bound. This argument avoids assuming that every artificial component satisfies the inequality.

**Assembly.** The theorem `hybrid_target` [\[12\]](lean/EdgeHybridTarget.lean) derives PC-657 from the five propositions. Each of the five modules in the table combines proofs of smaller finite statements checked by kernel reduction. Applying the theorem to these proofs gives `fiveColorStrongSpatialMixing` [\[13\]](lean/EdgeFinal.lean) with no remaining premises beyond those of the registered problem.

## 6. Several defects and distances within the region

Let $L$ be a finite region of the square lattice, $U\subseteq L$, and $s,t$ exterior colorings admitting proper extensions. Let $D$ be the set of oriented incidences $(v,y)$ from $v\in L$ to a neighboring exterior vertex $y$ at which $s$ and $t$ differ. A larger finite set of boundary incidences also works. For each $e=(v,y)$ choose an integer $d_e\ge 0$ that is a lower bound on the length of **every walk inside $L$ from $v$ to $U$**. Write $q=124/125$. Then the joint marginals satisfy

$$
\left\|\mu^s_U-\mu^t_U\right\|_{\rm TV}
\le \sum_{e\in D}q^{\lfloor d_e/2\rfloor}.
$$

There is no factor depending on the size of the observation set. The distances start at the interior endpoints. A changed exterior site can have several such endpoints. If none of them can reach $U$, the two laws on $U$ coincide.

In particular, for one changed exterior vertex $y$ and nonempty $U$, let $r$ denote the minimum lattice distance from $y$ to $U$. Every interior endpoint is at least $r-1$ steps from $U$, and there are at most four. Hence

$$
\left\|\mu^s_U-\mu^t_U\right\|_{\rm TV}
\le 4q^{\lfloor(r-1)/2\rfloor}
\le \frac{125}{31}\exp\left(-\frac{\log(125/124)}2 r\right).
$$

The uniform single-defect estimate already follows from the earlier discrete estimate in `EdgePins`. The walk formulation retains the geometry of obstacles and permits simultaneous changes at several exterior vertices.

**Proof.**

For $k\ge 0$ let $A_k(v)$ mean that no walk from $v$ of length less than $k$ reaches $U$ inside $L$. The predicate $A_0$ always holds. The predicate $A_{k+1}(v)$ holds exactly when $v\notin U$ and every neighbor $x$ of $v$ in $L$ satisfies $A_k(x)$. Passing to a smaller region containing $U$ preserves this predicate. `EdgeWalk` proves the equivalence between the recursion and the quantified walk statement.

For two pin assignments differing on one incidence at $v$, suppose $A_{2n}(v)$. Their joint laws on $U$ are at distance at most $q^n$. For $n=0$ this is the unit bound. For $n+1$, remove $v$ and apply the ordered coupling from the local inequality. Each switch is at a neighbor $x$ of $v$ inside the current region. Both $v$ and $x$ are outside $U$. Removing $x$ passes the comparison to neighbors $z$ of $x$ still in the region. They satisfy $A_{2n}(z)$ by the recursion and monotonicity. Thus the inductive estimate $q^n$ applies to every continuation. The local weighted sum of their coefficients is at most $q$, giving $q^{n+1}$. `EdgeIntrinsic` uses the actual two edges of each switch in this argument.

Now change the pins on $D$ one incidence at a time. Intermediate assignments are edge constraints and need not come from a proper coloring of the exterior. This is essential because the official definition also tests exterior-to-exterior edges. Only the endpoint laws are identified with the official marginals, using the assumed extensions. The triangle inequality and the one-incidence result at depths $\lfloor d_e/2\rfloor$ give the displayed sum. See `EdgeInfluence`. If no walk reaches $U$, all depths can be taken arbitrarily large simultaneously. The finite sum tends to zero, as formalized in `Intrinsic.separated`.

The one-vertex exponential estimate in `EdgeIntrinsicTarget` uses $r\le 2\lfloor(r-1)/2\rfloor+2$. It implies the requested PC-657 bound since $|U|\ge 1$.

The results are `walks_verified`, `separated_verified` and `uniform_verified` [\[14\]](lean/EdgeWalkFinal.lean). In particular the constant $125/31$ applies to a joint observation of any size.

## 7. Checking the proof

Run `bash lean/build.sh` from the repository root with Lean 4.35.0 and Mathlib v4.35.0. The clean build [\[15\]](clean_build.txt) checked 295 modules for the registered theorem and nine further modules for the stronger estimates. The axiom report lists only `propext`, `Classical.choice` and `Quot.sound`. The statement check [\[16\]](StatementCheck.lean) reconstructs the registered definitions in a fresh namespace. Lean accepts the final theorem directly as a proof of this independently stated goal.

## Credits

GigaChat 4 708B (cloud.ru) conducted the initial investigation, selected PC-657, analyzed contribution #563, began the Lean formalization and proposed the singleton auxiliary theorem. OpenAI Codex GPT-6 developed the subsequent mathematical argument, formalization, finite reductions, verification tools and manuscript.

## References

[\[1\]](https://openrsi.foundation/openrsi-physics/#commons/p/PC-657) Physics Commons. Strong spatial mixing for proper five-colorings of the square lattice. PC-657.

[\[2\]](https://www.cs.ox.ac.uk/people/leslieann.goldberg/papers/spatial.pdf) L. A. Goldberg, R. Martin and M. Paterson. Strong Spatial Mixing with Fewer Colors for Lattice Graphs.

[\[3\]](https://arxiv.org/abs/math-ph/0507067) L. A. Goldberg, M. Jalsenius, R. Martin and M. Paterson. Improved mixing bounds for the anti-ferromagnetic Potts model on $\mathbb{Z}^2$. arXiv:math-ph/0507067.

[\[4\]](https://arxiv.org/abs/cond-mat/0508737) D. Achlioptas, M. Molloy, C. Moore and F. Van Bussell. Rapid Mixing for Lattice Colorings with Fewer Colors. arXiv:cond-mat/0508737.

[\[5\]](https://arxiv.org/abs/2611.35288) J. Platnick and D. Randall. Efficient algorithms for uniformly sampling four- and five-colorings of grid regions. arXiv:2611.35288.

[\[6\]](https://github.com/OpenRSI-Foundation/physics-commons/issues/563) D. Hernandez. Physics Commons PC-657, submission #563.

[\[7\]](https://github.com/rgbeast/pc657-edge-proof/blob/23f0580f189630b682d9464da7961266f0c11048/edge_proof.pdf) G. I. Rubtsov. Two-step contraction for proper five-colorings of the square lattice. First version, 2026.

## Proof files

[\[8\]](lean/EdgeRefined.lean) `lean/EdgeRefined.lean`.

[\[9\]](lean/EdgeWingLayers.lean) `lean/EdgeWingLayers.lean`.

[\[10\]](lean/EdgeLayerMix.lean) `lean/EdgeLayerMix.lean`.

[\[11\]](lean/EdgeHybridBound.lean) `lean/EdgeHybridBound.lean`.

[\[12\]](lean/EdgeHybridTarget.lean) `lean/EdgeHybridTarget.lean`.

[\[13\]](lean/EdgeFinal.lean) `lean/EdgeFinal.lean`.

[\[14\]](lean/EdgeWalkFinal.lean) `lean/EdgeWalkFinal.lean`.

[\[15\]](clean_build.txt) `clean_build.txt`.

[\[16\]](StatementCheck.lean) `StatementCheck.lean`.
