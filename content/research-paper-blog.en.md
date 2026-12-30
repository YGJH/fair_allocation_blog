# Can we ever divide things fairly?

_When a thing cannot be cut, how do we decide who gets which piece?_

---

Two children are fighting over a cake. An adult says what adults always say: “One of you cuts, the other chooses first.” The one holding the knife has every reason to be careful. The one choosing first need not be.

The trick works because the cake can be cut. A house cannot. Neither can a laptop, or a seat in a seminar room. That is where fair division gets hard — not in the people, but in the things.

## I. When the cake can be cut

In 1948, Hugo Steinhaus put cake-cutting on a mathematical footing in _The Problem of Fair Division_ — one of the starting points of the modern field.[^1]

Divide-and-choose assumes nothing about what either person likes. They may want completely different halves, and each still walks away with at least half the cake by their own reckoning. Scale the idea up and it becomes a Fisher market, where budgets and prices sort out who gets what. The Eisenberg–Gale formulation of that equilibrium became a standard tool for studying it.[^2]

But an indivisible good has to go, whole, to one person. And with that single requirement, most of the elegant machinery built for divisible goods stops applying.

## II. When the cake cannot be cut

Try to split what cannot be split, and exact envy-freeness may be out of reach. Exact envy-freeness asks that every person $i$, looking at any other person $j$, should feel

$$
v_i(A_i)\geq v_i(A_j),
$$

With indivisible goods, no such allocation need exist.

### EF1 and EFX

In 2004, Lipton, Markakis, Mossel, and Saberi introduced the approximate notion that is now tied closely to EF1. Budish gave envy-free up to one good its name and wider currency in 2011.[^3][^4]

EF1 says: suppose $i$ does envy $j$. Then somewhere in $j$’s bundle there is one good $g$ such that

$$
v_i(A_i)\geq v_i(A_j\setminus\{g\}).
$$

Nothing is actually taken away. The question is only whether the envy hangs on a single indivisible item. When valuations are additive and nonnegative, an EF1 allocation always exists — and it can be found efficiently.

EFX goes further. Removing one particular good is not enough; envy has to vanish no matter which good the envier values is taken out of the envied bundle. Existence is settled for three agents. For four agents with general additive valuations, whether an EFX allocation always exists is still open.[^5]

### NSW: one number for efficiency and balance

Nash social welfare, or NSW, goes back to Nash’s 1950 paper on bargaining.[^6] For an allocation $A$, it is usually written as

$$
\operatorname{NSW}(A)
=\left(\prod_{i=1}^{n}v_i(A_i)\right)^{1/n}.
$$

Give Alice 12 and Bob 3, and their NSW is 6. Split the same total of 15 as 8 and 7 instead, and NSW climbs to about 7.48. Multiplication leaves nowhere for a high score to hide a low one.

In a 2016 conference paper, Caragiannis and coauthors showed that with indivisible goods and additive valuations, a maximum-NSW allocation is both EF1 and Pareto optimal. The full journal version followed in 2019.[^7]

> The site sometimes shows the Nash product $\prod_i v_i(A_i)$ directly. With the number of agents fixed, maximizing the product and maximizing the geometric mean pick out the same allocations; only the scale changes.

## III. Why is NSW difficult to maximize?

Give $m$ goods to $n$ agents and there are $n^m$ ways to do it. Move one indivisible item and you can change both who envies whom and the NSW that goes with it.

For general additive valuations, maximizing NSW is NP-hard. Euiwoong Lee showed in 2017 that it is APX-hard.[^8] The trouble is not only finding the exact optimum. Even getting arbitrarily close runs into a theoretical wall.

Our paper narrows the field to **identical additive valuations**: everyone values each good the same way, so the only question left is how to split one commonly agreed pool of value evenly. Even here, deciding whether there is an EF1 allocation with

$$
\operatorname{NSW}(A)\geq T
$$

is strongly NP-complete.[^9]

And a maximum-NSW allocation is already EF1. Fairness is not what stands in the way of the best answer. The best balance is simply hard to find.

## IV. What our paper does

_EF1-Constrained Nash Social Welfare with Identical Additive Valuations: Complexity, Guarantees, and Experiments_ asks a plain question: if an allocation is EF1, what NSW can it promise?

### The smaller the goods, the closer EF1 comes to optimal NSW

When valuations are identical and additive, and the optimal NSW is positive, every EF1 allocation is already known to reach at least

$$
e^{-1/e}\approx0.6922
$$

of the optimum. That is a worst-case floor, not a forecast for the typical instance.

The paper proves two sharper things:

- If every good is worth the same, every EF1 allocation is NSW-optimal
- If the largest single value $\Delta$ is small next to the average share $\mu$ — that is, $\Delta\leq\varepsilon\mu$ — then every EF1 allocation lands close to optimal NSW

With the number of agents fixed, as $\varepsilon$ approaches zero, the approximation ratio behaves like

$$
\rho_n(\varepsilon)=1-O(\varepsilon^2).
$$

The intuition is not subtle. One very expensive item can open a wide gap all by itself. The smaller the items, the harder EF1 has to work to keep everyone’s total close.

### Fair at every step, not just at the end

Work and supplies tend to arrive one piece at a time. An allocation can be EF1 at the finish line and still have been lopsided for most of the race. So the paper studies **prefix-wise EF1**: after every single assignment, the allocation so far must already be EF1.

PriorityNet trains its policy with Proximal Policy Optimization (PPO), behind a prospective EF1 action mask. The system rules out any next step that would break EF1, then lets the model pick a high-NSW move from the fair ones that remain.

Fairness is not something the model learns to imitate. It is written into the moves the model is allowed to make. Learning only chooses among the fair options.

### Results

The paper tests 3,000 instances in an offline full-information setting and another 3,000 in a random-order online setting, with 2–20 agents and 5–100 goods.[^9]

| Setting | Mean normalized NSW | Baseline | Win-minus-loss |
| --- | ---: | --- | ---: |
| Offline, full information | 0.9911 | Offline LPT | +27.10% |
| Online, random order | 0.9701 | Least-valued-bundle rule | +17.87% |

Normalized NSW is measured against the ideal upper bound you would get if the goods could be split perfectly evenly. Win-minus-loss is the share of instances won minus the share lost, not a percentage gain in NSW.

Offline, PriorityNet’s overall welfare matches LPT to four decimal places. Online, it edges normalized NSW from 0.9694 up to 0.9701. The honest summary is modest: PriorityNet guarantees EF1 at every step and, across the tested range, stays close to the ideal upper bound.

## V. The same question, in the world

The same structure repeats in a lot of places:

- **Course seats.** Students want different classes, and every room is finite
- **Jobs and machine time.** Tasks arrive one by one; the process cannot keep favoring the same person or the same machine
- **Public supplies.** Medical equipment, shared space, and relief goods rarely come in divisible form

A model cannot tell a society who deserves more. It can tell it, precisely, what a rule protects, what the rule gives up, and which criterion a disagreement is really about.

## VI. Does mathematical fairness match our gut sense of fairness?

Suppose two people agree on the numbers: the mansion is worth 100, the bucket is worth 1. Alice gets the mansion. Bob gets the bucket.

Bob plainly envies Alice. Now run the EF1 check: take away Alice’s mansion — her only item — and her bundle is worth 0. Bob’s bucket is worth 1. The gap could hardly be wider, and the allocation still passes EF1.

EF1 says envy can be blamed on one indivisible good. It does not say the two of them are equally well off.

Pareto optimality is generous in much the same way. If Alice takes everything and values every item positively, handing any one of them to Bob makes Alice worse off. “Alice takes all” can be Pareto optimal — which says nothing about whether it is equal, or acceptable.

None of this makes the definitions useless. It means each one lights up only a corner of fairness. People also care about need, about who owned what first, about whether the process was transparent, and about whether inequality compounds over time.

That is why this site asks you to answer by instinct before it shows you EF1, EFX, and NSW. A formula is not the final verdict. It is a mirror — and it shows you what your own sense of fairness is really looking at.

## Conclusion

A cake that cuts cleanly teaches us to design elegant procedures. Goods that do not cut force us to settle for approximate fairness. NSW gives efficiency and balance a common measure. PriorityNet asks every step of the allocation to keep EF1 intact.

Our paper draws a few lines: optimal NSW is still hard to find; every EF1 allocation comes with a baseline welfare guarantee; that guarantee closes in on the optimum as the goods get smaller; and a fairness constraint can live directly inside a learning system’s feasible actions.

There is no single formula for fair allocation. What matters is being honest about what a rule protects — and what we agree to pay for it.

## Read the full paper

_EF1-Constrained Nash Social Welfare with Identical Additive Valuations: Complexity, Guarantees, and Experiments_

By Zih-Sian Yang, Yi-Hao Chen, Yu-Te Kuan, Cheng-Jui Wu, Chuang-Chieh Lin, and Po-An Chen

- [Read the abstract and download the paper on arXiv](https://arxiv.org/abs/2609.03846v4)
- [Read the arXiv HTML version](https://arxiv.org/html/2609.03846v4)

## References

[^1]: Steinhaus, H. (1948). “The Problem of Fair Division.” _Econometrica_, 16(1), 101–104. https://www.jstor.org/stable/1914289

[^2]: Eisenberg, E., & Gale, D. (1959). “Consensus of Subjective Probabilities: The Pari-Mutuel Method.” _The Annals of Mathematical Statistics_, 30(1), 165–168. https://doi.org/10.1214/aoms/1177706369

[^3]: Lipton, R. J., Markakis, E., Mossel, E., & Saberi, A. (2004). “On Approximately Fair Allocations of Indivisible Goods.” _EC ’04_, 125–131. https://doi.org/10.1145/988772.988792

[^4]: Budish, E. (2011). “The Combinatorial Assignment Problem: Approximate Competitive Equilibrium from Equal Incomes.” _Journal of Political Economy_, 119(6), 1061–1103. https://doi.org/10.1086/664613

[^5]: Ashuri, A., Gkatzelis, V., & Sgouritsa, A. (2025). “EF2X Exists For Four Agents.” _arXiv:2412.00254v2_. https://arxiv.org/abs/2412.00254v2

[^6]: Nash, J. F. (1950). “The Bargaining Problem.” _Econometrica_, 18(2), 155–162. https://doi.org/10.2307/1907266

[^7]: Caragiannis, I., Kurokawa, D., Moulin, H., Procaccia, A. D., Shah, N., & Wang, J. (2019). “The Unreasonable Fairness of Maximum Nash Welfare.” _ACM Transactions on Economics and Computation_, 7(3), Article 12. https://doi.org/10.1145/3355902

[^8]: Lee, E. (2017). “APX-Hardness of Maximizing Nash Social Welfare with Indivisible Items.” _Information Processing Letters_, 122, 17–20. https://doi.org/10.1016/j.ipl.2017.01.012

[^9]: Yang, Z.-S., Chen, Y.-H., Kuan, Y.-T., Wu, C.-J., Lin, C.-C., & Chen, P.-A. (2026). “EF1-Constrained Nash Social Welfare with Identical Additive Valuations: Complexity, Guarantees, and Experiments.” _arXiv:2609.03846v4_. https://arxiv.org/abs/2609.03846v4
