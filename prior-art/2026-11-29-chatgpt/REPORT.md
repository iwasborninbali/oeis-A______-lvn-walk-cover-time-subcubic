> **Unverified report of a ChatGPT agent** (thread `prior-art-lvn`, sent 2026-11-29T10:18:15Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll identify the walk under its established names, then search for the numerical fingerprints, exact extremal results, and recent work. I’ll distinguish verified full-text findings from indirect references and flag any mismatch in counting conventions.

The key match is Node Counting (also LFV-v), and I found a 2010 published open problem that specifies exactly the lab’s worst-case quantifiers. I’m checking subsequent work for a resolution and separating vertex-counter results from superficially similar edge-counter results.

Tested network access to OEIS

Refined the proof

Validated Physics 22 bound and references

Checked references carefully

I found a published quadratic lower-bound claim for degree-three graphs, but its proof warrants a qualification about whether it counts total moves or visits to one vertex. The OEIS search endpoint is not returning usable results, so I cannot certify absence from the OEIS itself. I’ll record that limitation separately from the literature findings.

Finalized rigorously

Completed literature review and consolidated findings

Prepared report and clarified path behavior bounds

Assessed the evidence

# **Independent prior-art search: worst-case Node Counting on graphs**

****Prepared for:**** Athanor Lab ****Search date:**** 29 November 2026 ****Scope:**** All four candidate OEIS sequences, their underlying graph traversal rule, previously published extremal results, and associated open problems.

The search identifies an established research problem matching the lab's walk, with literature dating back to the 1990s and a particularly relevant open problem published in 2010. The distinction between prior knowledge of the algorithm and prior publication of the four numerical sequences is essential here.

## **1. Vocabulary**

The two principal established names for the walk are ****Node Counting**** and ****Least Frequently Visited vertex (LFV-v)****. Both occur in research literature and refer to the same underlying selection rule as the claim sheet.

| Term or notation | Field / significance |
| --- | --- |
| Node Counting (NC) | Artificial intelligence; established name |
| Least Frequently Visited vertex (LFV-v) | Graph exploration and robotics; established name |
| Least-frequently-visited node | Spelling and terminology variant |
| Least-visited neighbour / neighbor | Descriptive terminology |
| Visit frequency / visitation counter | State variable |
| Uninformed real-time search | AI classification |
| Agent-centered search | Alternative AI terminology |
| Count-based exploration | Reinforcement learning; broader family |
| Ant robot coverage | Robotics; directly relevant literature |
| Ant robotics / ANT model | Distributed exploration and patrolling |
| Local greedy exploration policy | Graph algorithms |
| First coverage / first-cover time | Stopping criterion |
| Worst-case hitting time | Closely related equivalent extremal problem |
| Largest exploration frequency | Directly relevant to candidate 2 |
| Adversarial tie-breaking | Essential worst-case quantifier |
| Subcubic graphs | Graphs of maximum degree at most three |
| Subcubic trees / chemical trees | Candidate 3 graph class |
| Connected cubic graphs / trivalent graphs | Candidate 4 graph class |
| Self-repelling walk / negative reinforcement | Related stochastic models; definitions require checking |
| LFV-e / Edge Counting / Least-Used-First | Different algorithm using edge counters |
| LRV-v / LRV-e | Different algorithms using visit recency |

The older literature also connects Node Counting with **Avoiding the Past**, reactive navigation, pheromone-based exploration, and learning real-time search. These are useful citation-chasing terms, but should not automatically be treated as exact synonyms.

### **Definition matching**

Let $c_t(v)$ denote the number of visits to vertex $v$ after $t$ moves. The lab's rule is

$$
x_{t+1}\in\operatorname*{arg\,min}_{v\sim x_t}c_t(v),
$$

$$
c_{t+1}(v)=c_t(v)+\mathbf1_{\{v=x_{t+1}\}}.
$$

With $c_0(x_0)=1$, the stopping time is

$$
T=\min\{t:\min_{v\in V}c_t(v)\ge1\}.
$$

The corresponding literature sometimes increments the counter of the current vertex immediately before departing, rather than immediately upon arriving. For simple graphs without loops, this produces the same permitted sequence of moves: the current vertex is not one of its own neighbours. Counter values at a stopping instant must nevertheless be compared carefully.

A convention difference is therefore potentially significant for candidate 2, but not for the first-cover times in candidates 1, 3 and 4.

An additional term discovered through backward citation chasing is ****zero-temperature self-repelling walk****. This connects the problem to statistical physics literature predating much of the AI literature. At zero temperature, the probabilistic preference for less-visited sites becomes a strict minimum-counter selection rule.

The additional language variants searched were French (**marche auto-répulsive**, **sommet moins visité**), German (**am seltensten besuchten Knoten**) and Russian (**наименее посещённая вершина**).

## **2. Search log**

### **Recording conventions**

- ****NR:**** The search interface did not supply a reliable total number of records, or an exact per-query count was not retained.
- ****S:**** Search-result titles, snippets or abstracts screened.
- ****FT:**** At least the relevant definition, theorem or passage was examined in the full text.
- ****Blocked:**** Retrieval failed; this must not be interpreted as a zero-result search.

Queries grouped within a row were executed separately. Counts from overlapping searches are not additive. This is a partially reconstructed search log rather than a complete machine-exported record of every retrieval request.

### **Numerical and OEIS searches**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | Plain web | `"0, 1, 3, 7, 11, 17, 27, 34, 45, 57, 74, 90"` | NR | S | No exact match |
| 2 | Plain web | `"0, 1, 2, 3, 5, 7, 8, 8, 14, 16, 22, 22"` | NR | S | No exact match |
| 3 | Plain web | `"0, 1, 3, 7, 11, 17, 27, 31, 43, 57, 63, 83"` | NR | S | No exact match |
| 4 | Plain web | `"3, 8, 15, 26, 42"` | NR | S | Numerical coincidences only |
| 5 | OEIS native search | `0,1,3,7,11,17,27,34,45,57,74,90` | Blocked | 0 | Unknown |
| 6 | OEIS native search | `0,1,2,3,5,7,8,8,14,16,22,22` | Blocked | 0 | Unknown |
| 7 | OEIS native search | `0,1,3,7,11,17,27,31,43,57,63,83` | Blocked | 0 | Unknown |
| 8 | OEIS native search | `3,8,15,26,42` | Blocked | 0 | Unknown |
| 9 | OEIS native search | `"node counting"`; `"least frequently visited"` | Blocked | 0 | Unknown |
| 10 | Indexed OEIS | `site:oeis.org "least frequently visited" OR "node counting" OR "least visited neighbor" OR "least visited neighbour"` | NR | S | None |
| 11 | Indexed OEIS | `site:oeis.org "27, 34, 45, 57, 74, 90" OR "27, 31, 43, 57, 63, 83" OR "8, 8, 14, 16, 22, 22"` | NR | S | None |
| 12 | Indexed OEIS | `site:oeis.org "3, 8, 15, 26, 42"` | NR | S | No confirmed match |
| 13 | Indexed OEIS, differences | `site:oeis.org "1, 2, 4, 4, 6, 10, 7, 11, 12, 17, 16" OR "1, 1, 1, 2, 2, 1, 0, 6, 2, 6, 0"` | NR | S | No confirmed match |
| 14 | Indexed OEIS, differences | `site:oeis.org "1, 2, 4, 4, 6, 10, 4, 12, 14, 6, 20" OR "5, 7, 11, 16"` | NR | S | No confirmed match |
| 15 | Indexed OEIS, value shifts | `site:oeis.org "1, 2, 4, 8, 12, 18, 28, 35, 46, 58, 75, 91" OR "1, 2, 3, 4, 6, 8, 9, 9, 15, 17, 23, 23"` | NR | S | No confirmed match |
| 16 | Indexed OEIS, value shifts | `site:oeis.org "1, 2, 4, 8, 12, 18, 28, 32, 44, 58, 64, 84" OR "4, 9, 16, 27, 43"` | NR | S | Numerical coincidences only |
| 17 | Indexed OEIS, middle runs | `site:oeis.org "17, 27, 34, 45, 57, 74" OR "17, 27, 31, 43, 57, 63" OR "7, 8, 8, 14, 16, 22"` | NR | S | None |
| 18 | Indexed OEIS, alternative names | `site:oeis.org "self-repelling walk" OR "ant robot" OR "LFV-v" OR "least-visited"` | NR | S | None |
| 19 | OEIS alternative retrieval | Native search in JSON and text formats; alternate host; `https://oeis.org/stripped.gz` | Blocked | 0 | Unknown |

The difference sequences used in rows 13–14 were computed from the four supplied fingerprints. The value shifts in rows 15–16 address counting conventions in which the initial position contributes one unit to the traversal length or a counter.

****OEIS limitation:**** No relevant A-number could be confirmed. Consequently, it was not possible to examine a relevant entry's edit history, pending revisions, cross-references, or works citing that entry by A-number. The indexed searches are useful negative evidence, but do not replace the OEIS native sequence search.

### **Mathematical and computer-science literature**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 20 | Web literature discovery | `graph exploration least frequently visited vertex LFV vertex cover time graph bounded degree cubic trees worst case` | NR | S, FT | F5–F8 |
| 21 | Web literature discovery | `graph walk least visited neighbor vertex counters cover time graph exploration visit counts LRV LFV real time search` | NR | S, FT | F3–F8 |
| 22 | Web | `"least frequently visited" "node count" graph exploration cover time` | NR | S, FT | F7, F8 |
| 23 | Web | `"node counting" graph exploration real time search exponential cover time` | NR | S, FT | F3–F5 |
| 24 | Web | `"least frequently visited" graph exploration "cover time" vertex` | NR | S, FT | F7, F8 |
| 25 | Web | `"node counting" "bounded degree" graph exploration` | NR | S, FT | F5, F6 |
| 26 | Web | `"node counting" "maximum degree" Koenig graph` | NR | S, FT | F3–F6 |
| 27 | Web | `"node counting" "cover time" bounded degree Koenig open problem solution` | NR | S, FT | F6 |
| 28 | Web | `"node counting" "bounded degree" cover time ant robots polynomial` | NR | S, FT | F5, F6 |
| 29 | Web | `"node counting" "subcubic" OR "cubic graphs" OR "degree 3"` | NR | S, FT | F8 |
| 30 | Web | `"least frequently visited" vertex graph exploration worst case exponential` | NR | S, FT | F7, F8 |
| 31 | Web | `"least visited" graph walk vertex "cover time" deterministic` | NR | S | Related work |
| 32 | zbMATH Open, native | `Lower Bounds for Graph Exploration Using Local Policies` | Blocked | 0 | Unknown |
| 33 | zbMATH, indexed | `site:zbmath.org "Lower Bounds for Graph Exploration Using Local Policies" OR "Efficient and inefficient ant coverage methods" OR "Node Counting"` | NR | S | No usable record |
| 34 | Google Scholar | Title searches for the principal works and citing-paper links | Blocked | 0 | Unknown |
| 35 | Semantic Scholar, indexed | `site:semanticscholar.org "Analyzing Ant Robot Coverage" OR "Lower Bounds for Graph Exploration Using Local Policies" OR "Efficient and inefficient ant coverage methods"` | NR | S | Citation leads |
| 36 | OpenAlex, indexed | `site:openalex.org "Analyzing Ant Robot Coverage" OR "Lower Bounds for Graph Exploration Using Local Policies"` | NR | S | No usable record |
| 37 | Citation indices, native | OpenAlex, Crossref and Semantic Scholar title/citation retrieval attempts | Blocked | 0 | Unknown |
| 38 | DBLP | `site:dblp.org "Analyzing Ant Robot Coverage" OR "Lower Bounds for Graph Exploration Using Local Policies"` | NR | S | Bibliographic leads |
| 39 | arXiv, all dates | `"least frequently visited" OR "node counting"` | 109 | Partial first page | F7, F8 |
| 40 | arXiv, all dates | `"least frequently visited"` | 2 | 2 | F7, F8 |
| 41 | arXiv, all dates | `"node counting" AND graph exploration` | 2 | Partial | No new relevant work identified |
| 42 | arXiv, all dates | `"self-repelling random walk"` | 19 | Partial | F11 and related models |
| 43 | arXiv, last 24 months | `"node counting"` | 64 | Partial first page | No exact result found |
| 44 | arXiv, last 24 months | `"least frequently visited"` | 0 | 0 | None |
| 45 | arXiv, last 24 months | `"self-repelling random walk"` | 6 | 6 abstracts | F16, related models |
| 46 | Indexed arXiv | `site:arxiv.org "node counting" "cover time" OR "least frequently visited" graph exploration` | NR | S, FT | F7, F8 |
| 47 | Indexed arXiv | `site:arxiv.org "node counting" "bounded degree"` | NR | S | No new result |

The native date-limited arXiv searches used the range 2024-11-29 to 2026-11-29, across all subject categories, filtering on submission date. In particular, rows 40 and 44 returned two papers over all years and zero in the specified recent interval, respectively. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv e-print repository+2

### **Backward and forward citation chasing**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 48 | Backward, AI | `"node counting" Thrun 1992 exploration reinforcement learning pdf` | NR | S | F1 |
| 49 | Backward, AI | `"The role of exploration in learning control with neural networks" Thrun` | NR | S | F1 |
| 50 | Backward, robotics | `"Avoiding the Past" Balch Arkin 1993 pdf` | NR | S | Related historical work |
| 51 | Backward, robotics | `"Distributed covering by ant-robots using evaporating traces" Wagner PDF` | NR | S | Related historical work |
| 52 | Backward, AI | `"Easy and hard testbeds for real-time search algorithms" Koenig Simmons pdf` | NR | S, 1 FT | F2 |
| 53 | Forward, AI | `"Efficient and inefficient ant coverage methods" citations node counting` | NR | S, FT | F6 |
| 54 | Forward, COLT | `"Analyzing Ant Robot Coverage" -site:idm-lab.org -site:learningtheory.org -site:cs-conference-ranking.org` | NR | S | No verified resolution |
| 55 | Forward, JGAA | `"Lower Bounds for Graph Exploration Using Local Policies" "LFV" -site:ibr.cs.tu-bs.de -site:arxiv.org -site:adityakumarakash.github.io -site:jgaa.info` | NR | S | No later exact table |
| 56 | Forward, COLT | `"Analyzing Ant Robot Coverage" solved OR solution OR proof` | NR | S | No verified resolution |
| 57 | Forward, COLT | `"node counting" "cover time" "open problem" solution graph ant robot 2025 2026` | NR | S | No verified resolution |
| 58 | Physics discovery | `"self-repelling" "walk" "least visited" graph` | NR | S, FT | F9–F12 |
| 59 | Physics/networking | `"self-repelling random walk" "least visited" cover time graph worst case` | NR | S, FT | F11, F12 |
| 60 | Backward, physics | `"On self-repelling random walks" "Byrnes" Guttmann` | NR | S, 1 FT | F9 |
| 61 | Backward, physics | `"How uniformly a random walker covers a finite lattice" Freund Grassberger` | NR | S, 1 FT | F10 |
| 62 | Physics discovery | `"zero temperature" "self-repelling" "cover time" graph` | NR | S | Related work |
| 63 | Networking | `"self-repelling random walk" "cover time" graph "least" visited` | NR | S, FT | F12 |
| 64 | Recent physics/networking | `"self-repelling random walk" "cover time" graph` — 730-day filter | NR | S | No exact result |
| 65 | Recent LFV | `"least frequently visited" "graph" "cover time" 2025 2026` — 730-day filter | NR | S | No exact result |
| 66 | Recent alternative name | `"self-repelling" "walk" "least visited" "graph" 2025 2026` — 730-day filter | NR | S | No exact result |

Backward chasing included examination of the introductions and reference sections of the principal Node Counting and LFV papers. Forward chasing used exact-title searches and the available indexed results. The blocked citation indices prevented a complete forward citation closure.

### **Mathematical forums, repositories and other sources**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 67 | MathOverflow | `site:mathoverflow.net ("least visited" OR "node counting" OR "least frequently visited") graph walk` | NR | S | None |
| 68 | Mathematics Stack Exchange | `site:math.stackexchange.com ("least visited" OR "node counting" OR "least frequently visited") graph walk` | NR | S | None |
| 69 | Both mathematical forums | `"node counting" "cover time" site:mathoverflow.net OR site:math.stackexchange.com` | NR | S | None |
| 70 | Theoretical CS Stack Exchange, via general search | `"least visited" "neighbor" "graph" "walk" "cover time" -site:researchgate.net` | NR | S, 1 FT | F14 |
| 71 | SeqFan | `site:list.seqfan.eu "node counting" OR "least visited" OR "least frequently visited"` | NR | S | None |
| 72 | OEIS Wiki | `site:wiki.oeis.org "least visited" OR "node counting" graph` | NR | S | None |
| 73 | Wikipedia | `site:en.wikipedia.org "node counting" "ant" OR "least frequently visited" graph` | NR | S | None |
| 74 | MathWorld | `site:mathworld.wolfram.com "least visited" OR "node counting" graph` | NR | S | None |
| 75 | Erdős Problems | `site:erdosproblems.com "node counting" OR "ant robot" OR "least frequently visited"` | Restricted | S | No confirmed entry |
| 76 | GitHub | `site:github.com ("least frequently visited" OR "node counting") graph exploration -iwasborninbali` | NR | S | No matching enumeration |
| 77 | GitHub | `"node counting" "bounded degree" site:github.com` | NR | S | None |
| 78 | Zenodo | `site:zenodo.org ("least frequently visited" OR "node counting") graph exploration` | NR | S | None |
| 79 | AI/open-problem collections | `"node counting" "ant" site:vaclavrozhon.github.io` | NR | S; benchmark page opened | No confirmed match; full dataset retrieval failed |
| 80 | French web | `"marche auto-répulsive" "sommet" "moins visité" graphe` | NR | S | None |
| 81 | German web | `"am seltensten besuchten" Graph Knoten Exploration` | NR | S | None |
| 82 | Russian web | `"наименее посещённую" вершину граф обход OR "наименее посещенную"` | NR | S | None |

No result attributed to Athanor Lab, Aleksei Kudriashov or the excluded GitHub account is counted as independent prior art.

Final supplementary retrievals:

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 83 | Bibliographic verification | `"Derandomizing Random Walks in Undirected Graphs Using Locally Fair Exploration Strategies" "2011" "2012" Cooper pages` | NR | S, author bibliography | F13 |
| 84 | Bibliographic verification | `"Value-Update Rules for Real-Time Search" Koenig Szymanski 1999 pages` | NR | S, author bibliography | F4 |
| 85 | arXiv, recent candidates | Direct retrieval of `2505.18300` and `2511.23453` | 2 | 2 abstracts | F16, F17 |

## **3. Findings**

### **F1 — Historical attribution of Node Counting**

****Bibliographic record:**** Sebastian Thrun. “The Role of Exploration in Learning Control with Neural Networks.” In D. A. White and D. A. Sofge, eds., **Handbook of Intelligent Control: Neural, Fuzzy and Adaptive Approaches**. Van Nostrand Reinhold, pp. 527–559, 1992.

****Source inspected:**** [Szymanski and Koenig's 1998 technical report](https://www.cs.rpi.edu/research/pdf/98-2.pdf), §1 and references.

****Exact place and quotation:**** Introduction of the 1998 report:

> To the best of our knowledge, the term “Node Counting” was first used in [Thrun, 1992].

****Found through:**** Rows 48–49 and backward chasing from F3.

****Status:**** `known from a citation`; original chapter `not opened`.

****Relationship:**** Related historical prior art. Establishes the attribution of the name in the AI literature, but not that Thrun's particular update rule was identical in every respect.

****First public date:**** 1992, according to the bibliographic citation. ![](https://www.google.com/s2/favicons?domain=https://www.cs.rpi.edu&sz=32)cs.rpi.edu

Other early references identified through the same citation trail include A. Pirzadeh and W. Snyder (1990), T. Balch and R. Arkin (1993), and I. Wagner, M. Lindenbaum and A. Bruckstein (1997). Their original statements were not sufficiently inspected to count as verified mathematical findings.

### **F2 — Explicit Node Counting algorithm and worst-case quantifiers, 1996**

****Bibliographic record:**** Sven Koenig and Reid G. Simmons. “Easy and Hard Testbeds for Real-Time Search Algorithms.” **Proceedings of the Thirteenth National Conference on Artificial Intelligence (AAAI-96)**, pp. 279–285, 1996.

****URL:**** [Full proceedings paper](https://publications.ri.cmu.edu/storage/publications/pub_files/pub1/koenig_sven_1996_2/koenig_sven_1996_2.pdf).

****Exact place:**** Section “Node Counting,” immediately preceding the conclusion; definition of search complexity near the beginning of the paper.

****Quotation:****

> The action selection step always executes the action that leads to the successor state that has been visited the least number of times.

****Found through:**** Row 52; cited by F3 and F4.

****Status:**** `read in full text`.

****Relationship:**** Same algorithm. The complexity definition already takes worst cases over graph topologies, starting and goal states, and tie-breaking rules. The authors establish exponential behavior for general directed state spaces, but leave the undirected case unresolved.

Their empirical comparisons include random tie-breaking on gridworlds. These are not exhaustive extremal enumerations.

****First public date:**** 1996. ![](https://www.google.com/s2/favicons?domain=https://publications.ri.cmu.edu&sz=32)publications.ri.cmu.edu+1

### **F3 — Superpolynomial lower bounds on undirected trees, 1998**

****Bibliographic record:**** Boleslaw Szymanski and Sven Koenig. **The Complexity of Node Counting on Undirected Graphs**. Technical Report 98-2, Department of Computer Science, Rensselaer Polytechnic Institute, 1998.

****URL:**** [Technical report, full PDF](https://www.cs.rpi.edu/research/pdf/98-2.pdf).

****Exact place:**** Figure 1; end of the principal construction in §2; §3, printed page 12.

****Quotation:****

> Determining a tight bound on the performance of Node Counting in undirected domains is still an open problem.

****Results:****

The main construction forces at least

$$
\Omega\left(n^{\sqrt{(1/6-\varepsilon)n}}\right),
\qquad 0<\varepsilon<1/6,
$$

moves before the goal is visited.

The concluding section sketches generalizations giving still larger lower bounds, ultimately claiming

$$
\Omega\left(n^{\sqrt n}\right).
$$

The final generalization is presented in substantially less detail than the principal construction; I have not independently verified it.

****Definition comparison:**** The goal is a particular vertex in an undirected tree. The first-cover time is at least the first hitting time of that vertex. Thus, the hitting-time lower bound also gives a first-cover lower bound.

The trees used in this construction have degrees growing with graph size. They are not subcubic trees.

****Found through:**** Rows 21, 23 and 26; backward references from F4.

****Status:**** `read in full text`.

****Relationship:**** Same walk; strong asymptotic result for a larger graph class. Does not determine the four candidate sequences.

****First public date:**** 1998. ![](https://www.google.com/s2/favicons?domain=https://www.cs.rpi.edu&sz=32)cs.rpi.edu+1

### **F4 — Refereed publication of the undirected-tree construction, 1999**

****Bibliographic record:**** Sven Koenig and Boleslaw Szymanski. “Value-Update Rules for Real-Time Search.” **Proceedings of AAAI-99**, pp. 718–724, 1999.

****URLs:**** [Full proceedings paper](https://cdn.aaai.org/AAAI/1999/AAAI99-102.pdf); [author's bibliographic page](https://idm-lab.org/bib/abstracts/Koen99a.html).

****Exact place:**** Table 1, p. 723; Conclusion, p. 724.

****Quotation:****

> Node Counting, a real-time search method that always moves to the neighboring state that it has visited the least number of times.

****Numerical evidence:**** Table 1 contains simulation results for a particular constructed family of trees, including:

| Number of vertices | Visits to designated vertex | Moves until goal |
| --- | --- | --- |
| 18 | 35 | 190 |
| 30 | 247 | 1,380 |
| 45 | 2,373 | 12,330 |
| 63 | 30,256 | 142,318 |
| 84 | 481,471 | 2,063,734 |
| 108 | 9,127,581 | 36,135,760 |
| 135 | 199,957,001 | 740,474,450 |

These are genuine previously published numerical values for the same walk. They are ****not maxima over all graphs of a given order****, and are not restricted to degree three.

The paper also identifies a particular graph-subdivision construction for which Node Counting reduces to Edge Counting and therefore has polynomial performance.

****Found through:**** Rows 23, 26, 84 and the earlier AI citation chain.

****Status:**** `read in full text`.

****Relationship:**** Same algorithm; general lower bounds and explicit numerical examples. No duplication of the supplied extremal sequences.

****First public date:**** The underlying result appeared in the 1998 report; this proceedings version appeared in 1999. ![](https://www.google.com/s2/favicons?domain=https://cdn.aaai.org&sz=32)cdn.aaai.org+2

### **F5 — First coverage explicitly studied, 2001**

****Bibliographic record:**** Sven Koenig, Boleslaw Szymanski and Yaxin Liu. “Efficient and Inefficient Ant Coverage Methods.” **Annals of Mathematics and Artificial Intelligence**, 31, pp. 41–76, 2001.

****URL:**** [Full author-hosted paper](https://www.cs.rpi.edu/~szymansk/papers/amai.00.pdf).

****Exact place:**** §4.1, Theorem 6 and Corollary 13; experimental section §4.2; final discussion.

****Quotation from the final discussion:****

> no worst-case results are known for graphs with these properties.

The properties in question are undirected graphs of bounded degree, including grids.

****Results:****

- For strongly connected directed graphs, Node Counting can require exponentially many moves, even on planar graphs.
- Corollary 13 establishes superpolynomial cover times for undirected trees.
- The paper expressly identifies bounded-degree undirected graphs as a class requiring further theoretical investigation.
- Grid simulations investigate practical coverage performance with random tie-breaking.

****Found through:**** Rows 20–26, 53.

****Status:**** `read in full text`.

****Relationship:**** Same walk and first-coverage objective. Supplies earlier general lower bounds and identifies the bounded-degree problem that motivates candidates 1 and 3.

No table of exact worst-case values for all small subcubic graphs, subcubic trees or connected cubic graphs was located in this paper.

****First public date:**** 2001 for the journal publication; portions of the underlying complexity results appeared in 1998–1999. ![](https://www.google.com/s2/favicons?domain=https://www.cs.rpi.edu&sz=32)cs.rpi.edu+2

### **F6 — The most important finding: Koenig's explicit open problem, 2010**

## **Open Problem: Analyzing Ant Robot Coverage**

Sven Koenig · COLT 2010 · pp. 312–313

[Read the original two-page open-problem paper](https://idm-lab.org/bib/abstracts/papers/colt10.pdf)

****Bibliographic record:**** Sven Koenig. “Open Problem: Analyzing Ant Robot Coverage.” **Proceedings of the 23rd Annual Conference on Learning Theory (COLT 2010)**, pp. 312–313, 2010.

****Exact place:**** Figure 3 and the open-problem paragraph immediately following it.

****Quotation:****

> Prove whether the cover times of Node Counting are polynomial in the number of vertices a) for undirected graphs with bounded degree vertices

The following lines explicitly specify that the worst case is over all graphs of a given order, all starting vertices, and all choices among minimum-counter neighbours. The author also asks the corresponding questions for grids and for random rather than worst-case tie-breaking.

****Definition comparison:****

| Feature | Koenig, 2010 | Athanor claim |
| --- | --- | --- |
| Graph | Undirected, connected | Same |
| Counters | Attached to vertices | Same |
| Update | Increment by one | Same |
| Move | Minimum-counter neighbour | Same |
| Start | Arbitrary | Same |
| Ties | Arbitrary, worst case | Same |
| Objective | Worst-case coverage | First cover |
| Degree restriction | Bounded degree | At most three |

The first candidate is a particularly natural concrete specialization of Koenig's problem.

****Found through:**** Rows 25, 27, 28, 54, 56, 57.

****Status:**** `read in full text`.

****Relationship:**** Exactly the same underlying extremal problem, previously posed. The numerical sequences themselves are not supplied.

****First public date:**** 2010; a precursor to the question is already present in F5, published in 2001. ![](https://www.google.com/s2/favicons?domain=https://idm-lab.org&sz=32)idm-lab.org+1

****Assessment:**** Any publication of the new sequences should cite this paper. It provides a much stronger mathematical motivation than introducing the walk as an apparently new recreational graph process.

I did not find a subsequent work conclusively resolving its bounded-degree polynomial-versus-superpolynomial question. That is a search result, not a proof that the question remains open today.

### **F7 — LFV-v terminology and subcubic constructions, 2014**

****Bibliographic record:**** Daniela Maftuleac, Seoung Kyou Lee, Sándor P. Fekete, Aditya Kumar Akash, Alejandro López-Ortiz and James McLurkin. “Local Policies for Efficiently Patrolling a Triangulated Region by a Robot Swarm.” arXiv:1410.2295, 2014.

****URL:**** [Full text, arXiv:1410.2295](https://arxiv.org/html/1410.2295).

****Exact place:**** §III-D, Theorems 3.5–3.7, Figures 9–12.

****Quotation from Theorem 3.7:****

> There exist graphs with $n$ vertices of maximum degree 3, in which the largest refresh frequency for a node is $\Theta(n^2)$.

The paper also presents an upper bound on vertex frequency in terms of graph diameter and maximum degree. Its degree-three construction is a chain of four-cycles.

This is an important precursor to F8. The wording of the quadratic-frequency theorem and the argument supporting it require care, discussed below.

****Found through:**** Rows 20, 22, 24, 39, 40, 46.

****Status:**** `read in full text`.

****Relationship:**** Same vertex-counter algorithm, directly relevant graph class, and an asymptotic result stated for a quantity related to candidate 2.

****First public date:**** 8 October 2014, arXiv submission. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

### **F8 — Closest prior work to candidates 1 and 2, 2016–2017**

## **Lower Bounds for Graph Exploration Using Local Policies**

Akash, Fekete, Lee, López-Ortiz, Maftuleac and McLurkin · JGAA 21(3), 371–387

[Journal publication](https://www.jgaa.info/index.php/jgaa/article/view/paper421) · [Full PDF](https://www.ibr.cs.tu-bs.de/users/fekete/hp/publications/PDF/2017-Lower_bounds_for_graph_exploration.pdf) · [arXiv:1603.05944](https://arxiv.org/abs/1603.05944)

****Bibliographic record:**** Aditya Kumar Akash, Sándor P. Fekete, Seoung Kyou Lee, Alejandro López-Ortiz, Daniela Maftuleac and James McLurkin. “Lower Bounds for Graph Exploration Using Local Policies.” **Journal of Graph Algorithms and Applications**, 21(3), pp. 371–387, 2017. Earlier conference version: WALCOM 2016.

****Exact places:****

- §3, Lemma 1 and Theorem 4, pp. 379–380.
- §3, Theorem 5 and Figure 12, p. 380.
- §4, Theorem 10 and its proof, pp. 381–384.

****Quotation from Theorem 5:****

> the largest exploration frequency for a node, using LFV-v, is $\Theta(n^2)$.

****Published results and comparison:****

| Result | Statement | Relevance |
| --- | --- | --- |
| Theorem 4 | Peak frequency bounded by $\Delta^D$, where $D$ is diameter | Upper-bound context for C2 |
| Theorem 5 | Degree-three examples with quadratic largest vertex frequency | Directly relevant to C2, subject to proof qualification |
| Theorem 10 | General lower bound $\Omega(n^{\sqrt n/2})$ | Superpolynomial behavior outside fixed-degree restrictions |

Theorem 5 is existential. Even accepting its statement without qualification, it is not a universal quadratic upper bound.

****Important proof qualification.**** The proof of Theorem 5 uses a chain of four-cycle components. Reaching successive components requires traversing previously visited components again. The final counting argument appears to establish quadratic cumulative traversal work, rather than quadratic visits to a single vertex.

The earlier arXiv version, F7, uses substantially the same reasoning.

Consequently, I would distinguish:

- A quadratic first-exploration-time construction in degree-three graphs.
- The stronger published assertion of quadratic peak vertex frequency, whose justification merits independent scrutiny.

I have not found a published correction to this theorem, and do not claim to have disproved it. However, I would not use it as an unquestioned rigorous lower bound for candidate 2 without checking the construction.

A separate minor asymptotic issue occurs near the end of the proof of Theorem 10, where dropping a factor of $n^{-1}$ is expressed using $\Theta$-notation. This does not invalidate the earlier independently published superpolynomial lower bounds in F3–F5.

****Numerical tables:**** The tables in §4 track the construction and the evolution of degrees of frequency polynomials. They are not exhaustive tables of exact extremal cover times by graph order.

****Found through:**** Rows 20, 22, 24, 29, 30, 39, 40, 46, 55.

****Status:**** `read in full text`.

****Relationship:**** Closely related asymptotic results for the same walk and degree restriction. No exact small-order maxima found.

****First public date:**** The precursor F7 appeared in October 2014; this paper's arXiv version appeared on 18 March 2016, and the journal version on 1 February 2017. ![](https://www.google.com/s2/favicons?domain=https://www.ibr.cs.tu-bs.de&sz=32)ibr.cs.tu-bs.de+4

### **F9 — Statistical-physics antecedent, 1984**

****Bibliographic record:**** C. Byrnes and A. J. Guttmann. “On Self-Repelling Walks.” **Journal of Physics A: Mathematical and General**, 17(17), pp. 3335–3342, 1984.

****URL:**** [Author-uploaded full paper](https://www.researchgate.net/publication/230997901_On_self-repelling_walks).

****Exact place:**** Abstract and opening discussion of the repulsion parameter.

****Quotation:****

> self-repelling walks—otherwise known as ‘true’ self-avoiding walks

****Definition comparison:**** This work investigates repulsion of finite strength, principally on one- and two-dimensional lattices, and studies displacement statistics. It is not in general the strict minimum-counter rule with adversarial tie-breaking.

****Found through:**** Row 60; backward references in F11 and F12.

****Status:**** `read in full text`.

****Relationship:**** Related historical model, not an exact result for the four candidates.

****First public date:**** 1984. ![](https://www.google.com/s2/favicons?domain=https://www.researchgate.net&sz=32)researchgate.net

### **F10 — The exact greedy rule in a zero-temperature physics model, 1993**

****Bibliographic record:**** Harald Freund and Peter Grassberger. “How Uniformly a Random Walker Covers a Finite Lattice.” **Physica A: Statistical Mechanics and its Applications**, 192, pp. 465–470, 1993.

****URL:**** [Full-text reproduction](https://www.academia.edu/16867080/How_uniformly_a_random_walker_covers_a_finite_lattice).

****Exact place:**** Final discussion, pp. 469–470, and Figure 3.

****Quotation:****

> the walker looks for the lowest neighbor and fills it up.

The authors use probabilities proportional to a Boltzmann factor of the form

$$
\exp[-\beta c(v)].
$$

In the limit $\beta\to\infty$, probability concentrates on minimum-counter neighbours. Uniform selection among tied minima gives the stochastic counterpart of Athanor's walk.

The paper investigates long-time fluctuations of site visit counts, rather than worst-case first-cover times. Its numerical simulations include large square lattices.

****Found through:**** Row 61; backward citation from F11 and F12.

****Status:**** `read in full text`.

****Relationship:**** Same local move rule in the zero-temperature limit, but a different graph class, quantifier and measured quantity.

****First public date:**** 1993; the manuscript records receipt in August 1992. ![](https://www.google.com/s2/favicons?domain=https://www.academia.edu&sz=32)academia.edu

This finding establishes that the strict greedy rule was independently investigated outside robotics and AI by the early 1990s.

### **F11 — First-cover measurements under the networking name, 2017**

****Bibliographic record:**** Vinod Kulathumani, Masahiro Nakagawa and Anish Arora. “Coverage Characteristics of Self-Repelling Random Walks in Mobile Ad-Hoc Networks.” arXiv:1708.07049, 2017.

****URL:**** [Full text](https://arxiv.org/html/1708.07049); [arXiv record](https://arxiv.org/abs/1708.07049).

****Exact place:**** §1, Introduction; sections reporting coverage and exploration overhead.

****Quotation:****

> the walk moves towards one of the neighbors that has been least visited

The paper measures vertex visitation from initialization through first coverage, with random tie-breaking, on mobile networks containing hundreds of vertices. Reported practical exploration overhead is relatively small.

****Definition comparison:**** The local selection rule agrees with Node Counting. The network may evolve over time, and the experiments are stochastic rather than adversarial.

****Found through:**** Rows 42, 58, 59, 63.

****Status:**** `read in full text`.

****Relationship:**** Same basic algorithm and first-cover objective. No exact static-graph extremal values.

****First public date:**** 23 August 2017. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

### **F12 — Distributed data aggregation using self-repelling walks, 2018**

****Bibliographic record:**** Vinod Kulathumani, Masahiro Nakagawa and Anish Arora. “EZ-AG: Structure-Free Data Aggregation in MANETs Using Push-Assisted Self-Repelling Random Walks.” **Journal of Internet Services and Applications**, 9, article 5, 2018.

****URL:**** [Open-access journal article](https://link.springer.com/article/10.1186/s13174-018-0077-4).

****Exact place:**** Definition in the introductory material; §5, analysis; §7.1–7.2, coverage uniformity and convergence.

****Quotation:****

> (with ties broken randomly)

The underlying self-repelling random walk uses vertex visit counters and chooses a least-visited neighbour.

The proposed EZ-AG algorithm additionally employs a communication phase that aggregates information from adjacent nodes. Its linear aggregation-time result concerns this modified protocol, not the unassisted worst-case first-cover time.

****Found through:**** Rows 58, 59, 63, 64.

****Status:**** `read in full text`.

****Relationship:**** Same unassisted move rule; modified algorithm and average/empirical performance analysis. No duplication of the candidates.

****First public date:**** Journal publication on 15 March 2018; related preprint work was circulating in 2017. ![](https://www.google.com/s2/favicons?domain=https://link.springer.com&sz=32)link.springer.com+1

### **F13 — The important edge-counter result that must not be conflated with Node Counting**

****Bibliographic record:**** Colin Cooper, David Ilcinkas, Ralf Klasing and Adrian Kosowski. “Derandomizing Random Walks in Undirected Graphs Using Locally Fair Exploration Strategies.” **Distributed Computing**, 24(2), pp. 91–99, 2011. Earlier version: ICALP 2009, LNCS 5556, pp. 411–422.

****URL:**** [Full author-hosted paper](https://www.labri.fr/perso/ilcinkas/publications/DisComp-ICALP09.pdf).

****Exact place:**** Theorems 3 and 4.

****Quotation from Theorem 4:****

> For any graph, the cover time achieved by any LUF exploration is at most $2m(D+1)$.

Here $m$ denotes the edge count and $D$ the diameter.

For subcubic graphs, the resulting bound is $O(n^2)$. The paper also supplies matching worst-case examples for its edge-based exploration policy.

However, LUF selects the least-used ****incident edge****, not the neighbour having the smallest total vertex count.

****Found through:**** Backward references from F7 and F8; row 83.

****Status:**** `read in full text`.

****Relationship:**** Related only. Its polynomial upper bound is not an upper bound for the lab's walk.

****First public date:**** 2009 for the conference version; 2011 for the journal version. ![](https://www.google.com/s2/favicons?domain=https://www.labri.fr&sz=32)labri.fr+1

This distinction matters particularly because the literature sometimes places LFV-v, LFV-e, LRV-v and LRV-e together in the same tables. Their worst-case behaviors are substantially different.

### **F14 — Independent rediscovery and a disputed upper bound, 2017**

****Bibliographic record:**** Yonathan B. “A Random Walk That Moves to Less-Visited Nodes.” Theoretical Computer Science Stack Exchange, 24 August 2017. Answer by Subramaniyan Neelagandan, 25 August 2017.

****URL:**** [Question, answer and comments](https://cstheory.stackexchange.com/questions/38903/a-random-walk-that-moves-to-less-visited-nodes).

****Exact place:**** Original question; answer's opening paragraph and conclusion; comments by Andrew Morgan and Sasho Nikolov.

****Quotation from the answer:****

> Each node would have a visited count any where from 1 to N and no more than N without all nodes being visited.

The question proposes a quadratic lower bound using stars or subdivided stars. The answer claims a quadratic upper bound on the largest hitting time.

The justification of the counter bound was challenged in the comments.

****Assessment:**** As a universal pathwise assertion for Node Counting on undirected graphs, the stated upper bound conflicts with the earlier superpolynomial constructions in F3–F5. It would also conflict with candidate 2 if the latter's values exceeding $n$ are correct.

The original question involves random tie-breaking; a statement concerning expected hitting times must be distinguished from the worst-case pathwise statement. The answer does not provide a convincing resolution of that distinction.

****Found through:**** Row 70.

****Status:**** `read in full text`.

****Relationship:**** Same underlying exploration mechanism; disputed claims about its complexity. Not a reliable contradiction of the four supplied numerical sequences.

****First public date:**** 24–25 August 2017. ![](https://www.google.com/s2/favicons?domain=https://cstheory.stackexchange.com&sz=32)Theoretical Computer Science Stack Exchange+1

### **F15 — Recent-looking cover-time theorem for a different counting rule, 2023**

****Bibliographic record:**** Guanhua Fang, Gennady Samorodnitsky and Zhiqiang Xu. “A Cover Time Study of a non-Markovian Algorithm.” arXiv:2306.04902, 2023.

****URL:**** [Full text](https://arxiv.org/html/2306.04902).

****Exact place:**** §1, Introduction; §2, cover-time formulation.

****Quotation:****

> those nodes which are least visited from state $i$ up to time $n$.

The qualifying words “from state $i$” are essential.

The paper's negative-feedback algorithm maintains transition counts from each current vertex to its neighbours. These are not global vertex visitation counters.

The authors study expected cover-time improvements, including results for trees and cliques.

****Found through:**** Broader searches for history-dependent and count-based graph exploration.

****Status:**** `read in full text`.

****Relationship:**** Related only. Does not establish or contradict the proposed extremal sequences.

****First public date:**** 8 June 2023; revised 11 August 2023. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **F16 — Current research on self-repellent graph sampling, 2025**

****Bibliographic record:**** Jie Hu, Yi-Ting Ma and Do Young Eun. “Beyond Self-Repellent Kernels: History-Driven Target Towards Efficient Nonlinear MCMC on General Graphs.” arXiv:2505.18300, 2025.

****URL:**** [arXiv record](https://arxiv.org/abs/2505.18300).

****Exact place:**** Abstract.

****Quotation:****

> prioritizing under-sampled states through transition kernel modifications based on past visit frequencies.

The stated problem is efficient sampling from a target distribution. It is not the adversarial minimum-counter first-cover extremum.

****Found through:**** Rows 45, 85.

****Status:**** `abstract only`.

****Relationship:**** Related only; evidence of continuing activity in history-dependent graph walks, not a competing enumeration.

****First public date:**** 23 May 2025. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

### **F17 — Current research on self-repellent local-time processes, 2025**

****Bibliographic record:**** Andreas Eberle and Francis Lörler. “Convergence Rates of Self-Repellent Random Walks, Their Local Time and Event Chain Monte Carlo.” arXiv:2511.23453, 2025.

****URL:**** [arXiv record](https://arxiv.org/abs/2511.23453).

****Exact place:**** Abstract.

****Quotation:****

> We study the rate of convergence to equilibrium of the self-repellent random walk and its local time process

The paper studies a stochastic local-time process on a discrete circle and relaxation-time bounds. It does not purport to enumerate adversarial first-cover maxima.

****Found through:**** Rows 45, 85.

****Status:**** `abstract only`.

****Relationship:**** Related only.

****First public date:**** 28 November 2025. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

## **4. Mathematical synthesis**

### **4.1. Known bounds and their applicability**

Let $T_\Delta(n)$ be the largest first-cover time on connected simple $n$-vertex graphs of maximum degree at most $\Delta$, and let $M_\Delta(n)$ be the largest vertex counter before first coverage.

The literature search supports the following distinctions.

| Graph class or parameter | Result located | Source |
| --- | --- | --- |
| Strongly connected directed graphs | Exponential lower bounds | F2, F5 |
| General undirected graphs | Superpolynomial lower bounds | F3–F5, F8 |
| General undirected trees | Superpolynomial lower bounds | F3–F5 |
| Undirected graphs, maximum degree $\Delta$, diameter $D$ | Exponential-in-diameter peak-frequency upper bound | F7, F8 |
| Subcubic graphs | Quadratic traversal construction; stronger quadratic peak-frequency theorem stated, with proof qualification | F7, F8 |
| Subcubic trees | No class-specific sharp asymptotic result located | — |
| Connected cubic graphs | No class-specific sharp asymptotic result located | — |
| Edge-counting variant | Tight $O(mD)$ cover-time bound | F13 |

In particular, the results for unrestricted trees cannot simply be transferred to subcubic trees. Replacing a high-degree vertex by a binary-tree gadget changes the local counter dynamics and requires a separate proof.

### **4.2. A convention-safe upper bound**

The following is an elementary deduction made for this report, rather than a claim of newly located prior art. It also avoids ambiguities in applying the diameter bound from F8 to arrival-increment counters.

Consider a time $t$ before coverage and adjacent vertices $v,w$.

Whenever the walker leaves $v$ for a neighbour $u$, the counter of $u$, immediately before that move, cannot exceed the contemporaneous counter of $w$. Since counters never decrease, that value is at most $c_t(w)$.

For each neighbour other than $w$, at most $c_t(w)+1$ such departures are possible. For $w$ itself, their number is at most $c_t(w)$. Accounting for a possible unfinished visit to $v$ gives

$$
c_t(v)\leq \deg(v)(c_t(w)+1).
$$

Now start at an unvisited vertex, whose counter is zero, and follow a shortest path to a vertex attaining the maximum counter. For maximum degree $\Delta\ge2$ and diameter $D$, iteration gives

$$
M\leq \sum_{j=1}^{D}\Delta^j
=\frac{\Delta^{D+1}-\Delta}{\Delta-1}.
$$

Since $D\le n-1$, this supplies a finite exponential upper bound for every fixed-degree class in the claim sheet.

For subcubic graphs, in particular,

$$
M_3(n)\leq \frac{3^n-3}{2}.
$$

Consequently,

$$
T_3(n)\leq
(n-1)\frac{3^n-3}{2}.
$$

These bounds are very loose. Their significance is that they establish finiteness under arbitrary tie-breaking, not that they settle Koenig's polynomial-bound question.

### **4.3. Relationship between candidates 1 and 2**

Immediately before the final covering move, exactly one vertex remains unvisited.

The total of all the counters at this instant equals the number of moves in the complete covering walk, since the initial position contributes one visit.

Thus, for $n\ge2$,

$$
\boxed{
M_3(n)+n-2
\leq T_3(n)
\leq (n-1)M_3(n)
}
$$

The lower inequality follows by taking a walk attaining the largest possible peak counter; the upper follows by bounding each of the $n-1$ positive counters in a longest covering walk.

An immediate consequence is:

****Polynomial boundedness of candidate 1 is equivalent to polynomial boundedness of candidate 2.****

Therefore, candidate 2 addresses the same qualitative complexity problem as candidate 1, through a different extremal statistic.

The supplied values satisfy these inequalities at every order from 2 through 12.

### **4.4. The four supplied sequences in context**

### **Reported exact maxima in the claim sheet**

Data supplied by Athanor; not independently verified enumerations.Subcubic graphs: cover timeSubcubic trees: cover timeCubic graphs: cover timeSubcubic graphs: peak counter![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20350%20220%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2230%22%20x2%3D%22336%22%20y1%3D%22184%22%20y2%3D%22184%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2223%22%20y%3D%22188%22%20font-size%3D%229%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E0%3C%2Ftext%3E%3Cline%20x1%3D%2230%22%20x2%3D%22336%22%20y1%3D%22151%22%20y2%3D%22151%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2223%22%20y%3D%22155%22%20font-size%3D%229%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E20%3C%2Ftext%3E%3Cline%20x1%3D%2230%22%20x2%3D%22336%22%20y1%3D%22118%22%20y2%3D%22118%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2223%22%20y%3D%22122%22%20font-size%3D%229%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E40%3C%2Ftext%3E%3Cline%20x1%3D%2230%22%20x2%3D%22336%22%20y1%3D%2285%22%20y2%3D%2285%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2223%22%20y%3D%2289%22%20font-size%3D%229%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E60%3C%2Ftext%3E%3Cline%20x1%3D%2230%22%20x2%3D%22336%22%20y1%3D%2252%22%20y2%3D%2252%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2223%22%20y%3D%2256%22%20font-size%3D%229%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E80%3C%2Ftext%3E%3Cline%20x1%3D%2230%22%20x2%3D%22336%22%20y1%3D%2219%22%20y2%3D%2219%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2223%22%20y%3D%2223%22%20font-size%3D%229%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E100%3C%2Ftext%3E%3Ctext%20x%3D%2230%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E1%3C%2Ftext%3E%3Ctext%20x%3D%2257.8%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E2%3C%2Ftext%3E%3Ctext%20x%3D%2285.6%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E3%3C%2Ftext%3E%3Ctext%20x%3D%22113.4%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E4%3C%2Ftext%3E%3Ctext%20x%3D%22141.2%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E5%3C%2Ftext%3E%3Ctext%20x%3D%22169%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E6%3C%2Ftext%3E%3Ctext%20x%3D%22196.8%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E7%3C%2Ftext%3E%3Ctext%20x%3D%22224.6%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E8%3C%2Ftext%3E%3Ctext%20x%3D%22252.4%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E9%3C%2Ftext%3E%3Ctext%20x%3D%22280.20000000000005%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E10%3C%2Ftext%3E%3Ctext%20x%3D%22308%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E11%3C%2Ftext%3E%3Ctext%20x%3D%22335.8%22%20y%3D%22200%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E12%3C%2Ftext%3E%3Cpolyline%20points%3D%2230%2C184%2057.8%2C182.35%2085.6%2C179.05%20113.4%2C172.45%20141.2%2C165.85%20169%2C155.95%20196.8%2C139.45%20224.6%2C127.9%20252.4%2C109.75%20280.20000000000005%2C89.95%20308%2C61.900000000000006%20335.8%2C35.5%22%20fill%3D%22none%22%20stroke%3D%22%232563eb%22%20stroke-width%3D%222%22%20stroke-linejoin%3D%22round%22%2F%3E%3Ccircle%20cx%3D%2230%22%20cy%3D%22184%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%2257.8%22%20cy%3D%22182.35%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%2285.6%22%20cy%3D%22179.05%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22113.4%22%20cy%3D%22172.45%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22141.2%22%20cy%3D%22165.85%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22169%22%20cy%3D%22155.95%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22196.8%22%20cy%3D%22139.45%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22224.6%22%20cy%3D%22127.9%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22252.4%22%20cy%3D%22109.75%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22280.20000000000005%22%20cy%3D%2289.95%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22308%22%20cy%3D%2261.900000000000006%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Ccircle%20cx%3D%22335.8%22%20cy%3D%2235.5%22%20r%3D%222.6%22%20fill%3D%22%232563eb%22%2F%3E%3Cpolyline%20points%3D%2230%2C184%2057.8%2C182.35%2085.6%2C179.05%20113.4%2C172.45%20141.2%2C165.85%20169%2C155.95%20196.8%2C139.45%20224.6%2C132.85%20252.4%2C113.05%20280.20000000000005%2C89.95%20308%2C80.05000000000001%20335.8%2C47.05000000000001%22%20fill%3D%22none%22%20stroke%3D%22%2316a34a%22%20stroke-width%3D%222%22%20stroke-linejoin%3D%22round%22%2F%3E%3Ccircle%20cx%3D%2230%22%20cy%3D%22184%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%2257.8%22%20cy%3D%22182.35%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%2285.6%22%20cy%3D%22179.05%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22113.4%22%20cy%3D%22172.45%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22141.2%22%20cy%3D%22165.85%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22169%22%20cy%3D%22155.95%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22196.8%22%20cy%3D%22139.45%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22224.6%22%20cy%3D%22132.85%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22252.4%22%20cy%3D%22113.05%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22280.20000000000005%22%20cy%3D%2289.95%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22308%22%20cy%3D%2280.05000000000001%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Ccircle%20cx%3D%22335.8%22%20cy%3D%2247.05000000000001%22%20r%3D%222.6%22%20fill%3D%22%2316a34a%22%2F%3E%3Cpolyline%20points%3D%22113.4%2C179.05%20169%2C170.8%20224.6%2C159.25%20280.20000000000005%2C141.1%20335.8%2C114.7%22%20fill%3D%22none%22%20stroke%3D%22%23a855f7%22%20stroke-width%3D%222%22%20stroke-linejoin%3D%22round%22%2F%3E%3Ccircle%20cx%3D%22113.4%22%20cy%3D%22179.05%22%20r%3D%222.6%22%20fill%3D%22%23a855f7%22%2F%3E%3Ccircle%20cx%3D%22169%22%20cy%3D%22170.8%22%20r%3D%222.6%22%20fill%3D%22%23a855f7%22%2F%3E%3Ccircle%20cx%3D%22224.6%22%20cy%3D%22159.25%22%20r%3D%222.6%22%20fill%3D%22%23a855f7%22%2F%3E%3Ccircle%20cx%3D%22280.20000000000005%22%20cy%3D%22141.1%22%20r%3D%222.6%22%20fill%3D%22%23a855f7%22%2F%3E%3Ccircle%20cx%3D%22335.8%22%20cy%3D%22114.7%22%20r%3D%222.6%22%20fill%3D%22%23a855f7%22%2F%3E%3Cpolyline%20points%3D%2230%2C184%2057.8%2C182.35%2085.6%2C180.7%20113.4%2C179.05%20141.2%2C175.75%20169%2C172.45%20196.8%2C170.8%20224.6%2C170.8%20252.4%2C160.9%20280.20000000000005%2C157.6%20308%2C147.7%20335.8%2C147.7%22%20fill%3D%22none%22%20stroke%3D%22%23ea580c%22%20stroke-width%3D%222%22%20stroke-linejoin%3D%22round%22%2F%3E%3Ccircle%20cx%3D%2230%22%20cy%3D%22184%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%2257.8%22%20cy%3D%22182.35%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%2285.6%22%20cy%3D%22180.7%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22113.4%22%20cy%3D%22179.05%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22141.2%22%20cy%3D%22175.75%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22169%22%20cy%3D%22172.45%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22196.8%22%20cy%3D%22170.8%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22224.6%22%20cy%3D%22170.8%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22252.4%22%20cy%3D%22160.9%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22280.20000000000005%22%20cy%3D%22157.6%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22308%22%20cy%3D%22147.7%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ccircle%20cx%3D%22335.8%22%20cy%3D%22147.7%22%20r%3D%222.6%22%20fill%3D%22%23ea580c%22%2F%3E%3Ctext%20x%3D%22183%22%20y%3D%22216%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ENumber%20of%20vertices%3C%2Ftext%3E%3C%2Fsvg%3E)

The correct comparison for candidate 4 uses graph order $2n$, rather than the sequence index $n$. The cubic and tree maxima must each be bounded above by the subcubic-graph maximum at the corresponding graph order. The supplied values satisfy these restrictions.

Two observations follow from the proposed data, conditional on their correctness:

- The extremum among subcubic graphs cannot always be attained by a tree: the first difference between candidates 1 and 3 occurs at graph order 8.
- Restriction to connected cubic graphs produces substantially different extrema from the class of graphs merely having maximum degree at most three.

Neither observation was located as an exact small-order result in the searched literature.

The observed growth is compatible with several possible asymptotic behaviors. Twelve terms are insufficient to resolve polynomial versus superpolynomial growth.

### **4.5. Definition issue with candidate 2 at** $n=1$

There is one issue in the claim sheet itself that should be resolved before OEIS submission.

The sole vertex of the one-vertex graph has counter 1 at initialization, and the first-cover time is zero.

If the maximum is taken strictly before first coverage, there are no eligible time instants. The ordinary maximum over that empty set is undefined.

If the initial and terminal configurations are included, the maximum is 1.

The supplied value of 0 is defensible if explicitly declared as a convention:

> For $n=1$, define $a(1)=0$, since there is no configuration strictly preceding first coverage.

Alternatively, set the offset to 2.

For $n\ge2$, including or excluding the final covering configuration does not alter the maximum counter: the last move increments a previously unvisited vertex to 1, while some vertex already has counter at least 1.

## **5. Answers to Q1–Q5**

### **Q1. Is the statement, or a stronger one, already established?**

****The exact numerical claims were not found. The underlying algorithm, extremal question and some asymptotic results are established prior art.****

| Candidate | Closest prior art | Exact values located? |
| --- | --- | --- |
| C1: Subcubic cover time | F5, F6, F7, F8 | No |
| C2: Subcubic peak counter | F7, F8 | No |
| C3: Subcubic-tree cover time | F3–F6, with different degree restrictions | No |
| C4: Connected cubic cover time | General LFV-v literature | No |

Candidate 1 is directly connected to Koenig's 2010 published open problem. Candidate 2 is exceptionally close to the frequency quantity explicitly investigated by Maftuleac and coauthors in 2014 and Akash and coauthors in 2017.

Candidates 3 and 4 appear less directly represented in the identified literature.

****Confidence:**** High for identification of the algorithm and mathematical problem; medium for the negative finding concerning exact enumerations.

****Findings:**** F2–F8.

### **Q2. Is it already in the OEIS?**

****Undetermined.****

No indexed OEIS result was confirmed as an equivalent sequence. This includes searches on the full fingerprints, internal runs, differences, value shifts, and alternative algorithm names.

However, native OEIS search and data retrieval failed. No conclusion can be drawn about pending drafts or unindexed revisions.

| Candidate | Indexed searches | Native OEIS verification |
| --- | --- | --- |
| C1 | No match confirmed | Not completed |
| C2 | No match confirmed | Not completed |
| C3 | No match confirmed | Not completed |
| C4 | No match confirmed | Not completed |

The short fingerprint of candidate 4 is especially vulnerable to accidental numerical matches with unrelated integer sequences.

****Confidence:**** Low concerning actual absence from the OEIS.

****Evidence:**** Search log rows 1–19, 71–72.

### **Q3. Is it contradicted anywhere?**

****No direct numerical contradiction was found.****

There is a disputed 2017 online answer asserting a universal linear upper bound on the largest counter and a quadratic hitting-time upper bound. As a pathwise result, it conflicts with earlier established superpolynomial examples and cannot be accepted as a valid refutation of candidate 2.

There is also a proof qualification concerning the published quadratic peak-frequency claim of F7–F8. This does not contradict any supplied finite value.

The initial value of candidate 2 requires the explicit convention discussed in §4.5.

****Confidence:**** Medium for absence of a located numerical contradiction; high for the one-vertex definition issue.

****Findings:**** F3–F5, F7, F8, F14.

### **Q4. Is the object known under another name or in another field?**

****Yes. This is conclusively established.****

| Field | Name |
| --- | --- |
| Artificial intelligence and real-time search | Node Counting |
| Robotics and local graph exploration | Least Frequently Visited vertex (LFV-v) |
| Ant robotics | Node Counting coverage strategy |
| Mobile ad-hoc networks | Self-repelling random walk |
| Statistical physics | Zero-temperature self-repelling walk |

The oldest verified full-text source located for the strict greedy rule in statistical physics is Freund and Grassberger, 1993. The earlier finite-temperature family dates back at least to the 1980s.

Repeating the prior-art questions under these names revealed earlier algorithm descriptions, empirical cover-time experiments and asymptotic constructions, but no matching tables of the four exact extrema.

****Confidence:**** High.

****Findings:**** F1–F12, F14.

### **Q5. Is someone working on it now?**

****No direct competing computation or resolution was identified in the last 24 months.****

The focused native arXiv search for “least frequently visited” returned no recent records. Searches using the physics and stochastic vocabulary did identify contemporary research on self-repellent sampling, polymer models, local-time processes and MCMC.

These recent works do not appear, from the inspected material, to be addressing the four exact enumerations.

No matching independent GitHub repository, Zenodo deposit, recent contest problem or AI-generated result was confirmed.

The TCS500 open-problem benchmark was inspected, but its complete underlying dataset could not be retrieved. It therefore cannot be ruled out as an additional source.

****Confidence:**** Medium-low. The principal weakness is incomplete forward citation chasing and incomplete coverage of recent repositories and full-text indices.

****Findings:**** F16, F17; search log rows 43–45, 54–57, 64–66, 76–79. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv e-print repository+2

## **6. Verdict**

partly-known

****Established mathematical problem; exact enumerations not located****

The walk is established prior art under the names Node Counting, LFV-v and, with random tie-breaking, self-repelling random walk. The worst-case bounded-degree coverage question was explicitly posed by Koenig in 2010, and degree-three frequency and exploration bounds were subsequently investigated in 2014–2017. Nevertheless, none of the four proposed finite extremal sequences was located in the accessible literature or indexed OEIS results. Their potential novelty lies in the exact exhaustive enumeration of the extrema, not in the traversal rule or the broad mathematical question. Publication with appropriate attribution appears justified on the literature evidence obtained, provided the numerical computations are independently validated and the outstanding native OEIS checks are completed. This report does not constitute unconditional OEIS novelty clearance.

### **Recommended references for the proposed OEIS entries**

The three most important references are:

1. ****S. Koenig (2010),**** [Open Problem: Analyzing Ant Robot Coverage](https://idm-lab.org/bib/abstracts/papers/colt10.pdf). Direct motivation for the bounded-degree extremal problem.
2. ****A. K. Akash et al. (2017),**** [Lower Bounds for Graph Exploration Using Local Policies](https://www.jgaa.info/index.php/jgaa/article/view/paper421). Closest prior theoretical work on LFV-v in degree-three graphs.
3. ****S. Koenig, B. Szymanski and Y. Liu (2001),**** [Efficient and Inefficient Ant Coverage Methods](https://www.cs.rpi.edu/~szymansk/papers/amai.00.pdf). Foundational complexity and coverage analysis.

For the peak-counter sequence, the 2014 precursor, [arXiv:1410.2295](https://arxiv.org/abs/1410.2295), is also directly relevant.

A suitable common introductory comment for the new entries would be:

Writing

The underlying graph traversal algorithm is known as Node Counting in the real-time search and ant-robot coverage literature, and as LFV-v (Least Frequently Visited vertex) in the graph-exploration literature. The question of whether its worst-case cover time is polynomial on undirected graphs of bounded maximum degree was explicitly posed by Sven Koenig in 2010. This sequence records exact finite-order extrema for a specified graph class under arbitrary tie-breaking.

This wording does not assert that the open problem remains unresolved as of the submission date, or that these are the first computations ever performed.

## **7. Not covered**

The following limitations prevent this report from satisfying every requirement of the lab's literature-search protocol.

| Required area | Outstanding limitation |
| --- | --- |
| OEIS native database | Direct search, alternative formats and bulk sequence data could not be retrieved. |
| OEIS entry history | No confirmed entry was identified; revision histories and pending drafts were not examined. |
| OEIS cross-references | No relevant A-number was established from which to begin systematic chasing. |
| Papers citing an A-number | Not performed because no relevant A-number was identified. |
| zbMATH Open | Native retrieval unsuccessful; indexed searching was performed. |
| Google Scholar | Direct access unsuccessful. |
| Citation indices | OpenAlex, Crossref and Semantic Scholar retrieval attempts did not produce a complete citation graph. |
| Citation closure | Important backward branches were followed, but forward and backward closure until saturation was not achieved. |
| Broad arXiv searches | Not all 109 broad all-date records and 64 broad recent records were individually inspected. |
| Early historical sources | The original Thrun chapter and several early robotics publications were not read sufficiently to verify their precise update rules. |
| Repositories | Publicly indexed GitHub and Zenodo results searched; no exhaustive native repository/code search. |
| AI-result collections | Partial indexed search; TCS500 underlying dataset retrieval failed. |
| Mathematical forums | Indexed searches rather than exhaustive native archive inspection. |
| Field databases | DBLP consulted; no systematic search of every robotics proceedings database or graph repository. |
| Languages | English, French, German and Russian searched; Chinese, Japanese, Polish and other potentially relevant languages not systematically searched. |
| Paywalled literature | No registration, login or circumvention of access restrictions attempted. |
| Computational verification | The supplied extrema were not independently recomputed by exhaustive graph and walk enumeration. |
| Search-log completeness | Exact result counts were not retained for many general web queries; these are marked NR rather than invented. |

All external activity was read-only. No submission, edit, registration, correspondence or publication was made.

****Final assessment for Athanor Lab:**** The strongest outcome of this search is the connection between candidates 1 and 2 and a published mathematical open problem dating to 2010, with substantial earlier and later theoretical literature. The proposed sequences have a credible research context and potentially useful new numerical content. The remaining priority before submission is native OEIS duplicate detection, followed by verification of the extremal computations and a careful examination of the quadratic-frequency construction in Theorem 5 of Akash et al.
