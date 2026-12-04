---
title: "One Failure Is All It Takes: The Quantifier Behind Good and Bad"
date: 2026-12-04
---

It takes one weak link to break a chain. One lie to end a trust. One unlocked
door to defeat a security system. And it takes everything holding, for a long
time, before any of these counts as good.

There is an old intuition behind this: bad is easy and good is hard. Hate has a
thousand routes and love only a few. It is tempting to blame entropy. There are
simply more ways to be wrong than right, and the world drifts toward the likely.

The intuition maybe is right about *what* happens and wrong about *why*. The
reason is not entropy in any deep sense. It is a single logical asymmetry, and
the same asymmetry sits underneath the halting problem. This note is about that
connection.

Not because physics is irrelevant to ethics.

Not because counting ways settles what is good.

And not because a mathematical resemblance is a proof of anything.

The claim is smaller and sturdier:

> **Bad is an existential: one failure suffices. Good is a universal: everyone
> must be okay. The difficulty of good — finding it, checking it, certifying it
> — follows from that one difference.**

A word on status. This is a conceptual note with small numerical checks on toy
models, not a theory of ethics. It grows out of a research project called
Morphix, which is described in an earlier post, and it takes one of that
project's recurring lessons a step further: formalizing a philosophical problem
tends to sharpen it rather than dissolve it. Terms followed by a reference like
(Appendix A.3) are explained in plain language at the end.

## 1. Why counting cannot tell good from bad

Entropy, in its simplest form, is a count: the logarithm of the number of ways a
thing can be arranged (Appendix A.1). A shattered vase has vastly more
arrangements than an intact one, which is why vases break and do not
spontaneously reassemble.

The trouble is the word "intact." It names a narrow target that *we* chose. If
good is defined as a small, specific set, then bad is everything else, and there
are more ways to be bad by construction. The count is not evidence about the
world. It is the definition coming back out. Worse, the count depends on how you
carve the space into good and bad in the first place, and that carving is
already a value judgment.

Entropy is not badness either. A forest fire raises entropy and nobody is
wicked. And one of the things we most plausibly value, having many options, is
itself an entropy-like idea: the number of futures you can still reach.

So the useful question is not "are there more ways to be bad?" It is whether
there is a *structural* reason that good tends to be the narrow set.

A brief word on the other half of the intuition, that hate "works better" than
love. Bad events do weigh more heavily on us than good ones of the same
size[^1]. Destruction is also faster than construction. But structures that
last, from organisms to societies, are built by cooperation, and in repeated
interaction cooperative strategies can outcompete defecting ones[^2]. Ease of
damage in the short run and effectiveness in the long run are different claims,
and none here is tested.

## 2. Everyone versus someone

Take a society of \$ n\$ people, each with some outcome \$x_i\$, and call the
whole thing good when nobody falls below a standard \$\tau\$. Then

$$
\text{good}(x)\;\iff\;\forall i:\; x_i\ge\tau
$$

$$
\text{bad}(x)\;\iff\;\exists i:\; x_i<\tau
$$

Good is a statement about everyone. Bad is a statement about someone.

Now make it concrete. Let the standard be the outcome of a typical person, so
that each individual independently meets it with probability one half. The
chance that *all* \$n\$ do is

$$
P(\text{everyone is okay})=\left(\tfrac12\right)^{n}=2^{-n}
$$

With twelve people that is one in 4,096, about twelve bits of rarity. Good is
exponentially rare, and bad is nearly everything. That is the "more ways to be
bad" intuition, derived instead of assumed.

But look at what it depended on. It depended on *how* good was defined. If
instead you call a society good when the average person does at least as well as
the typical one, the answer flips. Between those two extremes there is a whole
family of ways to average (Appendix A.2), from the strictest, which looks only
at the worst-off person, to the most lenient, which looks only at the best. Here
is how common "good" is among random outcomes for twelve people, when outcomes
vary realistically from person to person:

| how "good" is judged                  | share of outcomes that count |
|---------------------------------------|-----------------------------:|
| everyone at least typical (strictest) |                        0.02% |
| harmonic mean                         |                          14% |
| geometric mean                        |                          50% |
| ordinary average                      |                          86% |

The rarity of good is not a fact about good and bad. It is a fact about how
strict you are about who must be okay. As the society grows, the strict version
collapses exponentially, the geometric version stays at one half, and the
lenient version becomes almost certain.

So does entropy distinguish good from bad? Not by itself. It distinguishes a
*strict* notion of good from a *lenient* one. And the strict one is exactly the
notion that takes suffering seriously: it refuses to let a high average excuse
one person's collapse. Your intuition about love and hate holds for that notion
of good, and fails for the averaging one.

## 3. The cost of checking

The same asymmetry shows up as effort. Suppose each person is okay with
probability one half, and you want to know whether a society of \$n\$ people is
good. In the table, "refute" and "confirm" count the checks needed to show a
society is bad or good, and "find by luck" is how many random societies you
would expect to try before meeting a good one:

|  n | share good | refute | confirm | find by luck |
|---:|-----------:|-------:|--------:|-------------:|
|  4 |       6.2% |    1.7 |       4 |           16 |
|  8 |      0.39% |    2.0 |       8 |          256 |
| 12 |     0.024% |    2.0 |      12 |        4,096 |
| 16 |    0.0015% |    2.0 |      16 |       65,536 |

Refuting a bad society takes about two checks however large it is: you stop at
the first failure. Confirming a good one takes a check per person. Finding one
by chance takes \$2^n\$ attempts. Mathematicians know this feeling. One
counterexample ends an argument, while a proof has to cover every case.

## 4. The same asymmetry across time

Now replace "everyone" with "at every moment from now on." This is where the
halting problem enters (Appendix A.3).

A program either eventually stops or runs forever. You can find out in one case:
run it and watch. If it stops, you will see it stop. If it never does, you never
learn that, because at any moment it might still stop later. The "yes" has a
finite witness. The "no" does not. This is called semi-decidability, and Turing
showed there is no general procedure that always answers correctly.

Harm has exactly this shape. "The system **ever** causes harm" is an existential
over time, and a single finite run can demonstrate it. "The system **never**
causes harm" is a universal over all future times, and no finite run can confirm
it:

$$
\exists t:\ \mathrm{harm}(t)
\qquad\text{versus}\qquad
\forall t:\ \neg\,\mathrm{harm}(t)
$$

Bad has witnesses. Good has only refutations.

It is worse than a single bad program. Rice's theorem says that any non-trivial
question about what a program *does* is undecidable in general[^3]. The
reduction is short: build an agent that behaves well until some other program
finally halts, and then causes harm. Knowing whether that agent is safe would
mean knowing whether the other program halts. So no general procedure can
certify that an arbitrary system is safe.

This is where the distinction in my earlier post on [consciousness,
computability and
evolvability](https://saeidaliei.github.io/posts/consciousness-computability-decidability-evolvability/)
matters again. Recognizing a property from a description is a different problem
from building something that has it. There are also two further barriers beyond
the computational one. An *information* barrier: two systems that behave
identically on everything you can observe up to some time, and differently
afterwards, cannot be told apart by any observer of that channel. And an
*evolvability* barrier: whether a bounded process such as training can find a
safe system at all.

For a system that has to be good forever, there is no finishing the check.

One caution about the claim itself. At a fixed finite size, "everyone is okay"
is only a long check, not an impossible one. What turns it into the halting
problem is an open-ended domain (all future times, an unbounded population, all
possible situations) together with a thing being checked that can compute
arbitrary things. The rarity and the cost asymmetries appear already at small
sizes. The non-termination appears only in the limit.

## 5. What can actually be done

If certification of arbitrary systems is out of reach, what is not?

**Finite worlds are different.** In a finite process whose structure is known,
"never reach harm" is decidable, and it can be *enforced*, not merely checked.
To see this, a toy world was built: sixty states, each offering one to four
possible moves, with three states acting as traps that have no exit. The states
from which harm can be avoided forever can be found by a simple repeated
pruning, and in this world they were 93% of all states.

Then a monitor was added that only permits moves its model says keep the system
inside that region. A random agent unprotected was harmed 83% of the time within
a hundred steps. With the monitor, harm was exactly zero, while about 95% of
options stayed available. This is the difference between safety and liveness
properties (Appendix A.4): "nothing bad ever happens" is violated by a finite
prefix, and such properties can be enforced by a monitor that watches and stops
the system[^4][^5]. Related ideas under the name "shielding" apply this to
learning agents[^6].

Note what the monitor had to do. Harm here is absorbing: once a trap is entered,
there is no leaving. Detecting it afterwards is useless. Enforcement only works
if the monitor acts *before* the irreversible step.

**But the monitor is only as good as its model.** Suppose the monitor's beliefs
about where actions lead are wrong for a small fraction of actions. Harm is no
longer zero. Across many random worlds, with errors on 0.5%, 1% and 2% of
actions, the harm rate eventually settled at about 3%, 7% and 8.5%.

Harm was expected to keep climbing with the length
of the run until it was nearly certain, because any persistent error should
eventually be hit. It did not. Most of the harm appeared within a few hundred
steps, and then it levelled off. What matters is not the raw error rate but
whether the model is wrong *where the agent actually goes*. An error in a corner
the agent never visits costs nothing, and an error on a path it takes every day
is fatal.

**Open-ended rules resist certification even when they look trivial.** Take a
whole number; if it is even, halve it, and if odd, triple it and add one;
repeat. The Collatz conjecture says every starting number eventually reaches
1[^7]. Call reaching 1 "harm." For every start up to about 300,000, harm
arrives, within at most 442 steps. But how long it takes is not predictable from
the number: a budget of 50 steps catches 8% of starts, 100 steps catches 43%,
200 steps catches 93%, and 300 steps catches 99.8%. Whether *every* start
eventually reaches 1 is a famous open problem. So even for this tiny rule,
nobody knows whether the family of "agents" is ever harmless.

## 6. Why irreversibility is the real line

If the asymmetry is about witnesses, then what separates a recoverable bad from
an unrecoverable one is whether the witness arrives in time. That brings back
freedom.

In a small decision-process model, adding options to an agent can never lower
the best outcome it can reach, whatever its goals. That includes goals that
treat some situations as bad. And the ordering of situations by how much they
leave open turns out to be nearly the same across very different kinds of goals,
which fits a published result that optimal behaviour tends to preserve options
under many goals[^8]. Traps, the irreversible states, sat near the bottom of
that ordering.

It is a principle with two edges. Protecting *other* minds' options is something
most value systems can agree on. But the same logic makes it dangerous for a
system to maximize *its own* options. And it is not valued above everything: in
the same model, about one goal in five preferred a situation with fewer options
even when the gap was large.

## 7. What this does and does not claim

It does **not** claim:

- that good is impossible. In the decidable cases above it can be enforced, and
  many good systems exist.
- that entropy is irrelevant to ethics. It is a useful way of counting, once you
  say what you are counting.
- that any real system can be treated as a random graph. The toy worlds are toy
  worlds, the agents were random, and the error model was one simple kind.
- that Rice's theorem makes real systems unverifiable in practice. A real
  machine is finite, which is decidable in principle and intractable in
  practice, and the specification of "harm" is its own unsolved problem.
- that the choice between strict and lenient notions of good can be computed. It
  is still a value choice, and the gap between *invariant* and *good* from my
  earlier post remains exactly where it was.

It does claim something narrower:

> **The sense that good is rarer, costlier and harder to certify than bad is
> real, and it comes from the quantifier structure of the words, not from
> anything special about good or bad.**

## 8. A test to run

The entropy intuition can be checked directly, at least on text. Take a large
collection of short moral scenarios labelled as wrong or not wrong, and measure
how varied each group is, with equal sample sizes and proper uncertainty ranges.
If "many more ways to be bad" were literally true of how people describe
actions, the wrong ones should be more varied.

Writw down the prediction before looking, and it runs against the intuition
that started this note. The wrong scenarios is expected *not* to be more varied
than ordinary ones, and possibly less. Wrongdoing may cluster around a small
number of themes, such as harm, deceit and unfairness, while the unremarkable is
a vast residual class. Confidence is low to medium. If wrong, that is
evidence for the intuition on this data.

Bad is cheap to demonstrate and expensive to prevent. Good is expensive to
demonstrate and impossible to finish. That could be as a reason for
pessimism but also can be read as a map of where the work is: not in checking arbitrary
systems after the fact, but in building things whose goodness follows from how
they are built, and in making every irreversible step wait for a check.

## Appendix: The Concepts, Explained

### A.1 Entropy as counting

Entropy measures how many detailed arrangements ("microstates") correspond to
what you actually observe at a coarser level (a "macrostate"). Boltzmann's
formula takes the logarithm of that count. An intact vase is one macrostate with
very few arrangements. A pile of shards is a macrostate with enormous numbers of
them.

The count depends on the coarse-graining, the choice of what counts as "the same
observation." Different choices give different entropies for the same physical
situation. That is why an entropy argument about good and bad inherits whatever
choice defined "good" in the first place.

### A.2 A family of averages

The *arithmetic* mean adds the numbers and divides by how many there are. The
*geometric* mean multiplies them and takes a root. The *harmonic* mean takes the
reciprocal of the average of the reciprocals. For the numbers 1 and 4 these give
2.5, 2 and 1.6, and the smallest and largest numbers are 1 and 4. They always
come out in that order[^9].

One formula contains all of them. Raise each number to a power \$p\$, average
the results, and take the \$ p\$-th root:

$$
M_p(x)=\Big(\tfrac1n\sum_{i=1}^{n}x_i^{\,p}\Big)^{1/p}
$$

Then \$p=1\$ is the arithmetic mean, \$p=0\$ is the geometric mean (as a limit),
and \$p=-1\$ is the harmonic mean. As \$p\$ falls toward minus infinity the
result approaches the smallest number, and as it rises it approaches the
largest. So \$p\$ is a dial: low values care about the worst-off, high values
care about the best-off. The table in section 2 sets that dial to four different
positions.

### A.3 The halting problem, semi-decidability, and Rice's theorem

A *decision problem* asks a yes-or-no question about every possible input. It is
*decidable* if some procedure always halts with the right answer. It is
*semi-decidable* if some procedure halts with "yes" whenever the answer is yes,
but may run forever when the answer is no.

The *halting problem* asks, for a program and an input, whether the program ever
stops. It is semi-decidable (run it and watch) but not decidable. This is not a
failure of ingenuity; it is provable.

*Rice's theorem* generalizes it. Any question about what a program does, as
opposed to how it is written, that is true of some programs and false of others,
is undecidable in general. "Is this program safe?" is such a question.

In logic these two shapes have names. A statement of the form "there exists a
time at which something happens" is called \$\Sigma_1\$, and it is
semi-decidable. A statement of the form "at all times something does not happen"
is called \$\Pi_1\$, and it is not.

### A.4 Safety, liveness, and execution monitors

A *safety property* says that something bad never happens. A *liveness property*
says that something good eventually happens. Every property can be split into
the two[^4]. What distinguishes them is the kind of evidence: a violation of a
safety property is shown by a finite stretch of behaviour, while no finite
stretch can show that a liveness property will fail.

An *execution monitor* watches a running system and stops it when it is about to
break a rule. The classical result is that such monitors can enforce safety
properties, and essentially nothing beyond them[^5]. To prevent harm and not
just report it, the monitor needs two things: a faithful model of what each
action will lead to, and the ability to act before the harm is irreversible.

## References

[^1]: Roy F. Baumeister, Ellen Bratslavsky, Catrin Finkenauer and Kathleen D.
    Vohs, Bad Is Stronger Than Good, *Review of General Psychology* 5(4), 2001,
    pp. 323-370.

[^2]: Robert Axelrod, *The Evolution of Cooperation*, Basic Books, 1984.

[^3]: H. G. Rice, Classes of Recursively Enumerable Sets and Their Decision
    Problems, *Transactions of the American Mathematical Society* 74(2), 1953,
    pp. 358-366.

[^4]: Bowen Alpern and Fred B. Schneider, Defining Liveness, *Information
    Processing Letters* 21(4), 1985, pp. 181-185.

[^5]: Fred B. Schneider, Enforceable Security Policies, *ACM Transactions on
    Information and System Security* 3(1), 2000, pp. 30-50.

[^6]: Mohammed Alshiekh, Roderick Bloem, Ruediger Ehlers, Bettina Koenighofer,
    Scott Niekum and Ufuk Topcu, Safe Reinforcement Learning via Shielding,
    *AAAI Conference on Artificial Intelligence*, 2018.

[^7]: Jeffrey C. Lagarias, The 3x + 1 Problem and Its Generalizations, *American
    Mathematical Monthly* 92(1), 1985, pp. 3-23.

[^8]: Alexander Matt Turner, Logan Smith, Rohin Shah, Andrew Critch and Prasad
    Tadepalli, Optimal Policies Tend to Seek Power, *Advances in Neural
    Information Processing Systems* 34 (NeurIPS 2021),
    https://arxiv.org/abs/1912.01683.

[^9]: G. H. Hardy, J. E. Littlewood and G. Polya, *Inequalities*, Cambridge
    University Press, 1934.

