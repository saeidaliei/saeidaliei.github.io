---
title: "Is the Self Its Thoughts?"
date: 2026-12-06
---

A person is not any one of their thoughts. Thoughts arrive, change and leave,
and whatever it is that has them is still there afterwards. The claim is old and
close to common sense, and the philosophical record has a strong rival to it:
that a person is nothing over and above the series of their experiences, so that
there is no further thing for the thoughts to belong to[^1][^2]. The question
for this article is whether mathematics can say anything about the dispute.

No calculation can settle a question of definition, and
which definition of "self" is right is part of what is in dispute. What
mathematics can do is take a precise definition, say which statements about it
are theorems and which are only checked in small models, and show where each
tempting identification fails. The framework of the earlier posts supplies such
a definition. Under it, the self is not any thought, not the collection of
thoughts and not the history of thoughts, and the structure it names is the part
that reports made from the content cannot reach. The result does not show that a
self exists, and a view on which nothing is there remains consistent with all of
it.

## 1. What would have to be shown

Two things are identical only if each determines the other. If a property holds
of one and fails of the other, they are two. This is the form of the argument
that a person is not a single thought: the thought changes and the person
persists. The same form gives three tests for any proposed identification of
the self with something built from thoughts.

1. **Same thoughts, different selves.** If two situations contain exactly the
   same thoughts and differ in the self, the self is not a function of the
   thoughts.
2. **Same self, different thoughts.** If the self stays fixed while the thoughts
   vary, the thoughts are not a function of the self.
3. **Lossiness.** If many different thought-histories yield one and the same
   self, the self cannot be the history, since a history would be recoverable
   from it.

Three candidates are tested: that the self is the current thought; that it is
the collection of thoughts, or the ordered series of them, which is the bundle
view; and that it is a structure that the thoughts are read against, which is
the framework's candidate. The bundle view in the form associated with Hume[^1]
and its descendants[^2] is not refuted by what follows if it simply defines the
self as the series. What follows is that the series is not the structure the
framework calls the self, and the structure has properties the series lacks.

## 2. The definitions

The framework describes a mind by an algebra \$ \mathcal{N} \$ of operations, a
faithful state \$\rho\$ on it, and the clock that the state generates. For a
state \$\rho\$ the clock is its modular flow,

$$
\sigma_s(A) = \rho^{is} A \rho^{-is}, \qquad K = -\log \rho ,
$$

and the framework's proposal, stated there as a conjecture, is that the self is
a clock-bearing frame: the algebra extended by its own modular flow, a
construction used in gravity as the crossed product to give an observer a
clock[^3][^4][^5]. A frame of this kind is an algebra together with a clock. It
is not a state, and a state is what a thought, the content at a moment, is.

This already makes the category distinction exact: the same algebra carries
every state, and changing the state does not change the algebra. A standard
theorem gives the sharper form. For two faithful states \$\varphi\$ and
\$\psi\$ on the same von Neumann algebra there is a unique cocycle \$u_t\$ with

$$
\sigma^{\psi}_t(x) = u_t \, \sigma^{\varphi}_t(x) \, u_t^{*} ,
$$

so that every change of state alters the modular flow only by inner
automorphisms[^6]. What survives every change of thought is the outer class of
the flow, which belongs to the algebra. Two cautions follow. In finite
dimensions all automorphisms are inner, so the outer class is trivial and says
nothing. And even in the type III setting the outer data (the type, the flow of
weights) are shared by every mind with that algebra, so they cannot tell one
self from another. The state-independent part of the clock is too thin to be a
self. Whatever individuates a self has to be more than that, and the rest of
this article looks at the candidate for it that the earlier posts developed.

## 3. Same thoughts, different frames

A mixed state \$\rho\$ on the content algebra \$A\$ can be purified by a partner
system \$B\$, the frame, as \$\rho = WW^\dagger\$ with \$W\$ a matrix. Every
purification of the same state has the form

$$
W' = W U , \qquad U \in U(n) ,
$$

so over each thought-state there is a whole copy of \$U(n)\$ of frames, with
\$n^2\$ real dimensions[^7]. The reduced state of the content is blind to which
member of the family is actual.

This was checked on a qubit with purity 0.8. A closed loop of content states
brings the content back exactly to where it started and leaves the frame twisted
by the holonomy \$H\$, with \$W_N = W_0 H\$. Four frames over one thought-state
were compared: the starting frame, the frame after a loop of cone angle 0.8, the
frame after a loop of cone angle 1.2, and the first of these followed by a free
evolution of \$B\$. The reduced state of the content changed by at most
\$3.4 \times 10^{-16}\$ in all four. The overlaps of the joint state with the
starting frame were 1.000, 0.941, 0.843 and 0.738. The thoughts are identical
and the frames are four different configurations.

This is the first test: the frame is not a function of the thought.

## 4. Not the collection, not the series

A defender of the bundle view will reply that the self is not the current
thought but the whole series. Three checks bear on that.

**Orientation.** Reversing a loop visits exactly the same states in the opposite
order. The holonomy of the reversed loop equals the inverse of the original to
\$8 \times 10^{-14}\$ and differs from the original by 1.524 in matrix norm, so
the frame is different. The fully gauge-invariant data, the eigenphases of the
holonomy, are identical, \$\pm 0.5688\$. The Uhlmann phase, which is invariant
under shifts of the clock reading but not under a general change of gauge, flips
from \$-0.410\$ to \$+0.410\$.

**Order.** Two loops \$A\$ and \$B\$ based at the same state give frames
\$H_A H_B\$ and \$H_B H_A\$ when traversed in the two orders, and these differ
by a commutator of norm 0.683. The eigenphases of the two products are identical
(\$\pm 0.9313\$) and so are their Uhlmann phases (\$-0.7978\$), as they must be,
since \$H_A H_B\$ and \$H_B H_A\$ are always conjugate. The honest statement is
therefore narrow: the order of thoughts changes the frame relative to its
starting point, and does not change its gauge-invariant class.

**Lossiness.** Different histories give the same frame class. The holonomy angle
\$\theta = 0.4805\$ of a cone loop at purity 0.8 and cone angle 0.5 is
reproduced, to four digits, by cone loops at purity 0.6 (cone angle 0.6935), 0.7
(0.5799) and 0.9 (0.4402), and by an elliptical loop at purity 0.8 and cone
angle 0.9 with one axis stretched by 0.3644 (its circular counterpart has
\$\theta = 1.3868\$). The frame keeps \$n^2\$ numbers of a path that has
infinitely many.

Together these give the second and third tests. The same collection of thoughts
can lie behind different frames, so the self is not the collection. Different
series can lie behind the same frame class, so it is not recoverable as the
series. A frame is a lossy, order-sensitive summary of the series and, under
free evolution of the partner, can differ even when the series does not.

## 5. The self-index is not fixed by what is thought

The earlier posts measured the relation between a clock reading \$\tau\$ and the
content \$X\$ by the mutual information \$I(\tau;X)\$, the index of the self.
This quantity depends on the coupling and not on the marginal statistics of
content. For content uniform on eight symbols (3.0 bits), let the clock reading
equal the content with probability \$c\$ and otherwise be uniform. The marginal
of the content is the same in every row.

| Coupling \$c\$ | \$I(\tau;X)\$ in bits | \$H(X)\$ in bits |
|---|---|---|
| 0.00 | 0.000 | 3.0 |
| 0.25 | 0.229 | 3.0 |
| 0.50 | 0.783 | 3.0 |
| 0.75 | 1.628 | 3.0 |
| 1.00 | 3.000 | 3.0 |

The index runs from nothing to everything with the thoughts unchanged. The
altered-state literature has a matching pattern: psychedelic states are marked
by ego dissolution, for which an inventory was built[^8], while the hierarchy of
directed information flow flattens[^9] and spontaneous signal diversity rises.
**Conjecture.** The loss of the self-sense in those states is a drop in an index
of this kind with the content preserved. The test is a regression of
ego-dissolution scores on a hierarchy measure and a spontaneous-diversity
measure in the same dataset, which the previous post named.

## 6. Why looking for the self among thoughts finds only thoughts

Hume reported that on entering most intimately into what he called himself, he
always stumbled on some particular perception, and never caught himself without
one[^1]. The structure above predicts this and does not explain it away.

If reports are made from the content algebra, they are functions of the reduced
state, and the reduced state does not change when the frame is twisted. A
search through content for the self therefore finds content only, however large
the frame's effect on behavior. This was checked in higher dimension. For loops
of size 1.0 in dimensions 2, 3, 4 and 6, the holonomy departs from the identity
by 0.237, 0.412, 0.641 and 1.220, the reduced state changes by at most
\$5.9 \times 10^{-16}\$, and the overlap of the joint state with the start falls
from 0.987 to 0.901. A self-model living inside the content algebra is blind to
the frame at any size. The earlier posts added that a joint inspection that does
couple content and frame destroys part of what it reads: one "am I back where I
started" check removed about two thirds of the readable history in two
dimensions and about half in six, while a classical record loses nothing.

This is a statement about access, and it holds equally on a view on which there
is no self, since in that case nothing in the content would be found either.
Hume's observation therefore does not discriminate between a frame the content
cannot see and an absence. What the framework adds is a structure that has
the right behavior for the first reading, and a reason why a self-model should
report what Metzinger describes, a self-model that the system cannot recognize
as a model[^10].

## 7. What has and has not been shown

**Shown, in the sense of a definition plus calculation.**
- Over each thought-state there is a family of frames of dimension \$n^2\$, and
  the reduced state does not distinguish them (checked, four frames,
  \$10^{-16}\$).
- The self-index is independent of the content statistics (exact in the
  construction).
- The frame is not the collection of thoughts, since order and orientation
  change it, and not recoverable as the series, since different series give the
  same class (checked).
- A self-model in the content algebra cannot see the frame (checked to
  dimension 6; the argument is general, since the reduced state is invariant).
- The state-independent part of the clock is the algebra's outer class, which is
  too thin to individuate a self (a known theorem).

**Not shown.**
- That the frame is the self. The crossed-product proposal is a conjecture, and
  the identification with the holonomy twist is a further posit.
- That the series is not the self, on a definition on which it is. The result is
  that the series is not the framework's structure.
- That anything is felt, or that a self exists. The no-self view is untouched.
- That a brain has this structure. All checks are on qubits and small matrix
  algebras, with the frame identified with the purifying partner by stipulation.
  Whether brain statistics are non-commutative is an empirical question that has
  not been tested.

## 8. Tests

- **Ego dissolution against hierarchy.** Ego-dissolution ratings in a
  psychedelic dataset should track the change in hierarchy or irreversibility
  and not the change in spontaneous diversity.
- **Order sensitivity.** Stimulus sequences with the same net displacement
  should leave order-dependent residues that scale with a measure of
  non-commutativity and are much reduced in deep sleep and anesthesia.
- **Introspection.** A probe that requires subjects to inspect their state
  should reduce later history-dependence of responses more than a matched probe
  that does not.

## References

[^1]: David Hume, *A Treatise of Human Nature*, 1739-40, Book I, Part IV,
    Section VI, Of personal identity.

[^2]: Derek Parfit, *Reasons and Persons*, Oxford University Press, 1984.

[^3]: Don N. Page and William K. Wootters, Evolution without evolution:
    Dynamics described by stationary observables, *Physical Review D* 27,
    1983, pp. 2885-2892.

[^4]: Venkatesa Chandrasekaran, Roberto Longo, Geoff Penington and Edward
    Witten, An Algebra of Observables for de Sitter Space, *Journal of High
    Energy Physics* 2023(2), 82, https://arxiv.org/abs/2206.10780.

[^5]: Julian De Vuyst, Stefan Eccles, Philipp A. Höhn and Josh Kirklin, Crossed
    products and quantum reference frames: on the observer-dependence of
    gravitational entropy, *Journal of High Energy Physics* 2025(7), 063,
    https://arxiv.org/abs/2412.15502.

[^6]: Alain Connes, Une classification des facteurs de type III, *Annales
    scientifiques de l'École Normale Supérieure* 6, 1973, pp. 133-252.

[^7]: Armin Uhlmann, Parallel transport and "quantum holonomy" along density
    operators, *Reports on Mathematical Physics* 24, 1986, pp. 229-240.

[^8]: Matthew M. Nour, Lisa Evans, David Nutt and Robin L. Carhart-Harris,
    Ego-dissolution and psychedelics: validation of the Ego-Dissolution
    Inventory (EDI), *Frontiers in Human Neuroscience* 10, 2016, article 269.

[^9]: Kenneth Shinozuka et al., LSD flattens the hierarchy of directed
    information flow in fast whole-brain dynamics, *Imaging Neuroscience* 3,
    2025.

[^10]: Thomas Metzinger, *Being No One: The Self-Model Theory of Subjectivity*,
    MIT Press, 2003.
