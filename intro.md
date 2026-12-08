---
title: 'Who goes first when two levels tie? `\\[1.2ex]\large\itshape`{=latex} Introductory text to A first-order Madelung tie-break on the round four-sphere: Kelvin parity, convex order and the Thomas-Fermi field'
description: "An introduction, without needing equations, to the second half of the Madelung rule (among levels with the same n+l, the lower n fills first): what a model of the periodic table explains about that order and where the explanation stops. Version 1.0.3 corrects four statements of version 1.0.2."
author: "Michaël Perreault"
date: "2026-12-08"
format: "article"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "Who goes first when two levels tie?"
---

DOI of this text: [doi:10.5281/zenodo.24577130](https://doi.org/10.5281/zenodo.24577130)

This is an introductory text to the research paper *A first-order Madelung tie-break on the round four-sphere: Kelvin parity, convex order and the Thomas-Fermi field* [Per26], by the same author. The paper has the proofs and the full computations. This note has the idea. No equations are needed to follow it. It makes no claim the paper does not make, and it says which claims are proved and which are only computed.

One caution comes first, because the paper itself puts it first. This is about a **model**. It shows why a neat piece of mathematics in a well-known model of the periodic table puts two levels in a certain order. It does not derive real atoms.

# A rule with two halves

Electrons in an atom sit in levels. Each level has two labels: a number $n = 1, 2, 3, \dots$ for the shell, and a letter for the shape of the orbit, $s, p, d, f$, which stand for $l = 0, 1, 2, 3$. The **Madelung rule** says how the levels fill up, and it has two halves.

- **First half.** Add the two labels, $N = n + l$. Levels with a smaller $N$ fill first. So $3p$ and $4s$ (both $N = 4$) fill before $3d$ ($N = 5$).
- **Second half.** When several levels share the same $N$, the one with the smaller $n$ fills first. In the row $N = 5$ the order is $3d$, then $4p$, then $5s$.

![The rule for the rows N = 3 to 6. Each row is a group of levels with the same N. The groups fill from the top row to the bottom row, and inside a row from left to right, which is from the smaller n to the larger n.](figures/intro_fig1_rule.png){width=78%}

The first half has an explanation inside a classical model. The second half is what this paper is about.

# What the model explains, and what it leaves open

In 1971 and 1972 the physicists Demkov and Ostrovsky built a model that reproduces the first half exactly [DO71, DO72]. An electron feels the pull of a nucleus whose strength is screened at a distance, with one particular shape of screening due to Tietz. The model looks at the situation at zero energy and asks how strong the pull must be for a solution to exist. The answers come in groups, and the groups are exactly the groups of equal $N$.

An earlier paper by the same author [Per26a] showed what this model really is: the standard vibration problem of a round sphere one dimension up, the **four-sphere**, which cannot be drawn but behaves like an ordinary sphere. The nucleus is one pole of that sphere, and the far-away point at infinity is the other. Turning space inside out around a certain radius, an old operation called the **Kelvin inversion**, becomes the mirror that swaps the two poles.

All of this explains why the levels of a group sit together. In the model, every level of a group needs exactly the same pull. They are **tied**. Nothing in the model says who goes first inside a tie. The second half of the rule was put in by hand. The question is simple: why should $3d$ come before $4p$, and $4p$ before $5s$?

# The idea of a gentle push

The natural idea is old, and goes back to Goudsmit and Richards [GR]. The model's field is not the field of a real atom. A real field is a bit different, and a small difference of the right kind lifts the tie, because the levels of the group react to it in different ways. The levels are spread out over the sphere in different ways, and a change of the field that is stronger in some region moves the levels that spend more time there the most.

The paper makes this precise at first order, that is, for a push that is small. The picture is short. A level lives on the sphere with a certain **spread**: where, between the equator and the poles, the electron is likely to be found. For each level of the group the paper computes this spread exactly. A small change of the field that depends on the distance from the nucleus only then moves each level by an amount that depends only on that spread. So the tie breaks, and the order depends only on how the spreads compare.

![Left: where the three levels of the row N = 5 live on the sphere, from the exact formulas. The level 3d is concentrated near the equator, the level 5s near the poles. Right: how pole-heavy each level is, measured by the mean of the squared distance from the equator (an example of a change that is bigger at the poles). From most to least pole-heavy: 5s, 4p, 3d.](figures/intro_fig2_densities.png){width=90%}

A field that is weaker than the Tietz field near the poles needs a larger pull to hold an electron, so it raises the levels that sit near the poles the most. Inside a group, the level with the largest $l$ (so the smallest $n$) sits closest to the equator on average, and the level with the smallest $l$ sits closest to the poles on average. This is a statement about averages, and the next section says in what sense it holds. For a push of the right shape, which the tie-break theorem below spells out, the level that is on average furthest from the poles is raised least, so it is the first to be held, and that is the one with the smaller $n$. That is exactly the second half of the rule.

# Why a simple comparison is not enough

To compare two spreads, the first idea is to say that one level always sits closer to the equator than the other: within any given distance from the equator, it has at least as much weight. The paper checks this, and it **fails**. The two curves cross. It fails for at least one pair of levels in every group from $N = 4$ to $N = 16$, found by an exact computation in whole fractions, with the first failure at $N = 4$. The failures are small. At their deepest, the dips below zero are about $0.004$ for the pair of levels $5p$ and $6s$ of the row $N = 6$, and about $0.017$ for the pair $4d$ and $5p$ of the same row.

![Left: the difference of the two distribution functions (the share of each level within a given distance from the equator) for two pairs of levels of the row N = 6, zoomed in so that the small dips below zero are visible (the curves rise far above this window). The curves cross zero, so there is no simple domination. Right: a different quantity, the area under that difference from a given distance out to the pole. It stays positive. This is the order that does hold.](figures/intro_fig3_convex.png){width=90%}

What does hold is a weaker order, named the **convex order**: the order that matters when the push depends on the position in a way that grows and bends upward. The paper proves it in two steps. These are its first two results, and both are **proved**. A vibration of the four-sphere splits into pieces, and the levels of a group are every second piece. Theorem 1 proves an order of this kind for every two neighbouring pieces. Theorem 2 adds two such steps and gets the convex order for neighbouring levels inside a group. Both come with an explicit formula from Gegenbauer polynomials, a family of classical functions that describes vibrations on spheres, and the proof uses a classical inequality of Laguerre. The proofs are short in outline and take some pages in full, and an exact computer check agrees with them for every group up to $N = 30$.

# The tie-break theorem

With the convex order in hand, the main theorem follows. Take the Tietz field and change it a little, by a push that depends on the distance from the nucleus only. Only the part of the push that is the same on both poles matters: this is **Kelvin parity**: the mirror that swaps the nucleus and infinity cancels the rest. If that part makes the field weaker towards the poles, and does so in a way that increases and bends upward, then in every group the levels split, **smaller $n$ first**, at first order. This is **proved** (Theorem 3).

The theorem is honest about its reach. It is a statement for a small push, near the Tietz field. How small the push has to be depends on the group $N$, and the paper gives no number for it, and no bound that is the same for all $N$.

# The Thomas-Fermi field

A natural real field to test is the **Thomas-Fermi** field, the classical statistical picture of the electrons of a heavy atom. Close to the poles it does not have the upward-bending shape that Theorem 3 needs. There is a tiny sliver, about a ten-millionth of the range, where it bends the wrong way, and the paper says clearly that Theorem 3 is therefore **not applied** to this field.

Instead, the paper does a direct computation. For the Thomas-Fermi field, relative to the nearest Tietz field (one fitted scale), it computes the first-order shifts of the levels of a group and compares them. With **interval arithmetic**, a way of computing in which every number is carried with a rigorous error band, it certifies that the order is smaller $n$ first in every group up to $N = 17$ (Corollary 4). The smallest certified margin is $0.00685$, at $N = 17$. Every known element lies in the groups with $N \le 8$. The result is robust, by estimate, for a range of the fitted scale between $0.40$ and $0.65$ for $N \le 8$. For $N$ from 18 to 30 the estimates are positive too, but they are not certified.

![What is established for the groups N. For the Thomas-Fermi field, the first-order splitting, smaller n first, is certified up to N = 17, and checked by numbers along the whole path up to N = 12. Every known element lies in the groups up to N = 8.](figures/intro_fig4_coverage.png){width=85%}

A second check goes beyond first order. It follows the levels step by step along the whole path from the Tietz field to the Thomas-Fermi field, for the groups up to $N = 12$, and finds no crossing inside a group (Proposition 5). This is **computed** in ordinary computer arithmetic, at 68 points along the path, and it is not a proof. At the Thomas-Fermi end, the groups $N = 11$ and $N = 12$ already overlap each other, so the paper only claims the order inside a group, not between groups.

# What was checked and how

The identities and closed forms of the proofs are verified in exact arithmetic for all groups up to $N = 30$. An independent rebuild from the explicit three-dimensional states of the model agrees for ninety pairs of levels. The certified numbers come from interval arithmetic, and each plot in the paper is drawn by a script. The parts that rest on a numerical grid or on estimates are labelled so in the paper, and they are labelled so here.

# What this note does not claim

It does not derive real atoms. It does not derive the factor of two for the spin of the electron. It does not derive the order **between** groups: the paper says explicitly that only the order inside a group is claimed. Theorem 3 holds only for small pushes, near the Tietz field. The result for the Thomas-Fermi field is certified for $N \le 17$ and computed for $N \le 12$ along the path, and it is not a statement about all $N$. In the limit of very large atoms, treated with all their electrons, the way the electrons are shared among the values of $l$ is known to deviate from the Madelung rule [BFHS25]. The paper's statements concern a one-electron model at low $N$ and say nothing about that limit.

The novelty claims are all of the form "to our knowledge, in the sources we could consult". Goudsmit and Richards argued the second half of the rule from a gradual transition between two limits, which is the qualitative form of this paper's statement, without a theorem. The paper names the other works that bear on the claim, and those whose full text it could not read.

# Where to go next

- The paper itself [Per26], with the proofs, the certificates and the scripts.
- The earlier paper that shows the model is the four-sphere [Per26a].
- The original model [DO71, DO72] and the idea of a transition between two limits [GR].

# Use of AI {-}

Claude (Anthropic) was used in November and December 2026, under the author's direction, for drafting, figures and checks.

# Read the research paper {-}

```{=latex}
\raggedright
```

The full paper, with the proofs, is *A first-order Madelung tie-break on the round four-sphere: Kelvin parity, convex order and the Thomas-Fermi field*, by Michaël Perreault.

DOI: [doi:10.5281/zenodo.24533673](https://doi.org/10.5281/zenodo.24533673)

```{=latex}
\par\ifdim\dimexpr\pagegoal-\pagetotal\relax<15\baselineskip\ifdim\pagetotal>0pt\newpage\fi\fi
```

# References {-}

[BFHS25] A. Bjerg, S. Fournais, P. Hearnshaw and J. P. Solovej, *The angular momentum distribution of electrons in large atoms and its deviation from Madelung's rule*, 2025, [arXiv:2506.14227](https://arxiv.org/abs/2506.14227).

[DO71] Yu. N. Demkov and V. N. Ostrovsky, *Internal symmetry of the Maxwell "fish-eye" problem and the Fock group for the hydrogen atom*, Sov. Phys. JETP 33 (1971) 1083-1087.

[DO72] Yu. N. Demkov and V. N. Ostrovsky, *n+l filling rule in the periodic system and focusing potentials*, Sov. Phys. JETP 35 (1972) 66-69.

[GR] S. A. Goudsmit and P. I. Richards, *The order of electron shells in ionized atoms*, Proc. Natl. Acad. Sci. USA 51 (1964) 664-671, [doi:10.1073/pnas.51.4.664](https://doi.org/10.1073/pnas.51.4.664).

[Per26] M. Perreault, *A first-order Madelung tie-break on the round four-sphere: Kelvin parity, convex order and the Thomas-Fermi field*, 2026, Zenodo. [doi:10.5281/zenodo.24533673](https://doi.org/10.5281/zenodo.24533673).

[Per26a] M. Perreault, *The Demkov-Ostrovsky Madelung model as the circle-invariant conformal Laplacian of the round 4-sphere*, 2026, Zenodo. [doi:10.5281/zenodo.24522163](https://doi.org/10.5281/zenodo.24522163).

# Correction (v1.0.3) {#correction}

Version 1.0.2 made four statements that were not right, and this version corrects them. First, it said that inside a group the level with the largest $l$ has the least weight near the poles, and the level with the smallest $l$ the most. That holds only on average. The simple comparison of weights fails, as the section "Why a simple comparison is not enough" already said, and what the paper proves is a statement about averages. This text now says "on average". Second, it called Theorems 1 and 2 the main results of the paper. They are its first two results. The tie-break itself is Theorem 3, which rests on them. Third, it gave "the deepest dip" as about $0.004$ and then named a second dip of about $0.017$, which is deeper. Both numbers were right. The sentence now gives each dip at its deepest, for its own pair of levels. Fourth, it said that the Madelung rule is known to fail for very heavy atoms. The work cited there [BFHS25] is about the limit of very large atoms, treated with all their electrons. It is not a statement about the known heavy elements, and this text now says so.

This text was checked again against version 1.1.2 of the paper. That version corrects six statements of the paper about its logs, commands and scripts, and none of them was repeated here. No result reported here changes. Apart from these corrections, small edits of phrasing and the month added to the Use of AI line, nothing changed.
