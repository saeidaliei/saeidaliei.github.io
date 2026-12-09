---
title: "Records and Content: Hybrid Operators and Mind"
date: 2026-12-09
---

The [first post](https://saeidaliei.github.io/posts/ncg-cognition/) in this
series proposed modelling a mind as an algebra of operations with a state. The
[second](https://saeidaliei.github.io/posts/a-minds-own-clock/) tested that and
had to give some of it up. Both leave a choice between two pictures: a
commutative mind, with no time of its own, or a fully non-commutative one, where
everything the mind holds is on the same footing. This post is about the obvious
thing in between.

> **A mind has records and it has content. Records are classical. Content may not
> be. Only the content has a time of its own.**

These are small models, not measurements. Conjectures are marked *(C)* and
should not be read as established.

## 1. The object

A *hybrid* (classical-quantum) algebra is a list of matrix algebras, one for each
value \$ x \$ of a classical variable:

$$
\mathcal A=\bigoplus_x M_{n_x},
\qquad
\rho=\bigoplus_x p_x\,\rho_x .
$$

Here \$x\$ is the record, \$p_x\$ is how likely the agent takes that record to be,
and \$\rho_x\$ is the state of the content given the record. If every block has
size one, this is ordinary probability. If there is only one block, it is the
matrix algebra of the earlier post. Nothing here is new mathematics. Using it as
the model of a finite agent is a choice *(C)*.

## 2. A record has no inner time

The modular flow acts on block \$x\$ as

$$
\sigma_s(A_x)=\rho_x^{\,is}\,A_x\,\rho_x^{-is}.
$$

The weight \$p_x\$ cancels. Being nearly sure or very unsure about
*which* record you hold makes no difference to the flow.

It does make a difference to the varentropy:

$$
\mathrm{Var}(K)=\sum_x p_x\,\mathrm{Var}_x(K_x)
\;+\;\mathrm{Var}_x\!\big(-\ln p_x+S(\rho_x)\big).
$$

Only the first term has anything to do with rates of the flow. In a random
example with blocks of size 2, 3 and 2, the total was 0.663, of which 0.180 was
of the second kind. The second post described the varentropy as how
unevenly the clock ticks. That needs a qualification: uncertainty about records
is spread that no clock ticks to.

This holds only if the agent has no operation connecting one record to another.
Admit such operations and the \$p_x\$ return to the flow. So where the line
between record and content falls is part of the model, and it matters.

A second consequence: no reversible operation inside \$\mathcal A\$ changes the
\$p_x\$. Records change only through measurement or through
interaction with something outside.

## 3. Questions, memory and order

Survey answers show two things that are awkward together. The order of two
questions changes the answers. Yet if you answer A, then B, then are asked A
again, you normally repeat your first answer. Textbook quantum measurement can
give the first, but non-commuting projective questions then spoil the second.
Ozawa and Khrennikov showed that more general quantum *instruments* can give
both, together with the QQ equality, and in their construction the order effect
does not require the two questions to be non-commuting observables[^1][^2].

A hybrid algebra suggests a blunt version. The first time a question is asked,
measure the content and write the answer into the record. After that, read the record. The table compares 2000 random instances with four-level content
against the same number with classical content in its place:

| Model | mean order effect | mean QQ violation | answer to A changes in A-B-A |
|---|---|---|---|
| quantum content + record | 0.079 | 0 (to \$4\times10^{-16}\$) | never |
| classical content + record | 0.082 | 0.033 | never |

Read this carefully. The last column is true by construction, in both rows:
anything that looks up its earlier answer repeats it. The QQ equality in the
first row is the known property of projective questions, which the record leaves
intact. The classical rival is not ruled out, since particular classical models
can satisfy QQ. It just does not get it for free.

So the division of labour is this: the record accounts for consistency, and the
content is where a non-classical signature could still show. A test that only
measures consistency says nothing about the content. No claim of novelty is made for this simple construction.

## 4. What a record costs

The second post conjectured a trade-off: a sharper internal clock disturbs
the content more. Hybrid language makes the toy version exact. The clock's
position is a record of the content, blurred by the width \$\sigma\$. The two
contents shift it by \$\pm\kappa\$. The coherence that survives is

$$
\gamma=\int\sqrt{p_+(x)\,p_-(x)}\,dx=e^{-\kappa^2/2\sigma^2},
$$

where \$p_\pm\$ are the two distributions of clock readings. Coherence kept equals the overlap of what the record
could show. A record that tells the contents apart perfectly leaves none.

This is one instance of something general. Markovian dynamics that couples a
classical system to a quantum one has been worked out in detail[^3][^4], and
it is equivalent to the theory of continuous monitoring[^3]. Oppenheim and
collaborators proved that such coupling forces a trade-off: long coherence
requires a noisy classical side[^5]. They study it because
gravity might be classical[^6], which is an open and disputed proposal. Only the mathematics of the coupling
is borrowed here, and nothing about gravity. That a mind's records
obey such a trade-off in any measurable way is a conjecture *(C)*.

## 5. The clock toy, reread

Hybrid thinking also takes something away. In the self-inspection toy of the
second post, every operation is diagonal in the clock's momentum. So the content
cannot tell a quantum clock from a classical random number, drawn once and fed
to both operations. Against a clock simulated in position space, the content states agree to machine precision, with the same order effects,
0.042, 0.141 and 0.310.

The content in that model is still coherent. But its order effects are not
evidence that the *clock* is quantum. Joint statistics of content and clock
readings are a different matter, and are where a test of the clock would have to
look.

## 6. What can be copied

Section 10.4 of the second post said that only the commuting part of a state can
be copied. Koashi and Imoto give the sharp form. For a given family of possible
states, the system splits into a classical part, a non-classical part and a part
carrying no information. Operations that leave every state in the family
undisturbed can read the classical part and cannot access the non-classical
one[^7].

If records and content were really of these two kinds, a copy could take the
whole history of what you answered and not what you would answer to something
new. This is a weak thread to lean on. For a warm brain the likelier case is that the
non-commutativity is an economical description of classical machinery, and then
the machinery can in principle be copied *(C)*. A hybrid algebra does not settle which
case holds.

## 7. What changes and what does not

The revised position:

- A finite mind is better modelled with records and content kept apart *(C)*.
- Its inner time belongs to the content, conditional on the record *(C)*.
- Consistency of answers is cheap. The evidence for anything non-classical has
  to come from the content.

What this does not do:

- It does not show that any content needs more than classical probability.
  The root postulate is as exposed as before. Block size does turn it into a
  graded question, but a classical model with more hidden states can often
  mimic a larger block, so the comparison is about economy.
- It does not justify denying the mind an external clock.
- It does not reach the type II algebra of the second post. A finite hybrid
  algebra is still type I.
- Making the clock itself classical would remove the time-energy
  non-commutativity that the construction of the self relies on.

The next step is a fit to real data: question-order experiments with repeats,
hybrid models of increasing block size against classical hidden-state models,
with the comparison fixed in advance. If size one is always enough, the content
is classical as far as anyone can tell, and the mind in this picture has records
but no time of its own.

## References

[^1]: Masanao Ozawa and Andrei Khrennikov, Application of Theory of Quantum
    Instruments to Psychology: Combination of Question Order Effect with Response
    Replicability Effect, *Entropy* 22(1), 2020, 37.
[^2]: Masanao Ozawa and Andrei Khrennikov, Modeling combination of question order
    effect, response replicability effect, and QQ-equality with quantum
    instruments, *Journal of Mathematical Psychology* 100, 2021, 102491.
[^3]: Lajos Diósi, Hybrid completely positive Markovian quantum-classical
    dynamics, *Physical Review A* 107, 2023, 062206 (erratum 108, 059902),
    <https://arxiv.org/abs/2302.13418>.
[^4]: Alberto Barchielli, Markovian master equations for quantum-classical hybrid
    systems, <https://arxiv.org/abs/2310.02006>.
[^5]: Jonathan Oppenheim, Carlo Sparaciari, Barbara Šoda and Zachary
    Weller-Davies, Gravitationally induced decoherence vs space-time diffusion:
    testing the quantum nature of gravity, *Nature Communications* 14, 2023, 7910.
[^6]: Jonathan Oppenheim, A Postquantum Theory of Classical Gravity?, *Physical
    Review X* 13, 2023, 041040.
[^7]: Masato Koashi and Nobuyuki Imoto, Operations that do not disturb partially
    known quantum states, *Physical Review A* 66, 2002, 022318,
    <https://arxiv.org/abs/quant-ph/0101144>.
