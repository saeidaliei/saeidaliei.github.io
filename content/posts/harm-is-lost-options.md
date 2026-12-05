---
title: "Harm Is Lost Options and Freedon is What Survives a Change of Values"
date: 2026-12-05
---

The last post argued that bad is an existential and good is a universal: one
failure suffices for the first, and the second needs everyone, always. That left
an obvious question unanswered. What is the failure? What counts as harm, and
what counts as suffering?

Morphix is the research project behind these posts, and it is aimed at becoming
an ethics engine. The first finding is that the framework as built could not
even state the question. This note covers what changed when the missing pieces
were added, and how much of "harm" turns out to be computable.

The claim is:

> **Harm can be split into layers that behave differently. One layer is exact
> and needs no values, one depends on whose values, and the gap between them
> is where the interesting questions live.**

A word on status. This is a conceptual note with small numerical checks on
first-stage test worlds. It does not settle what to value, and nothing in it
involves or decides whether any system feels anything.

## 1. What the framework could not say

Morphix aggregates the welfare of several people with a power mean, a family of
averages that runs from "look only at the worst-off" to "look only at the
best-off" (see the previous post). It has a hidden requirement: every welfare
number must be strictly positive. The geometric and harmonic means need
logarithms and reciprocals.

So net suffering, a state worse than the zero point, cannot even be entered. The
nearest thing is the worst-off end of the dial, which cares about the lowest
position but cannot tell "a bit low" from "agony".

The second gap is freedom. Outcomes in the framework are vectors of numbers.
There is nothing about what a person could have done, only what they got. And
much of what we call harm is not a low number but a closed door.

## 2. Three layers

To add both, the test world is the smallest one that has them: a few dozen
states, and from each state a handful of moves. A *value system* is a score for
each state, and a negative score marks a suffering state. An agent that knows
its value system picks the best route, and its *value* at a state is the total
score along that route, with later scores counted a little less (by a factor of
0.9 per step) so the total stays finite. Every state also keeps a *stay* option,
so "confining" an agent means taking away every move except staying.

An act then changes what an agent can do, and harm splits into three layers.

**Structural harm** needs no values at all. It is the number of futures lost:
how many states the agent could reach in exactly four steps before the act,
minus after, on a logarithmic scale. In a world with no randomness this count is
the agent's *empowerment*, a standard measure of how much control it has over
where it ends up[^4].

**Valued harm** is for a particular value system: the agent's value before the
act, minus its value after.

**Forced suffering** is the least suffering that any route must pass through.
Take only the negative scores, flipped to positive numbers, and add them up
along a route; the forced suffering of a state is the smallest such total over
all routes starting there. If some route avoids every suffering state it is
zero, and if every route must cross one it is positive. An agent can walk around
a suffering state, so what matters is the suffering it cannot choose away.

## 3. The exact part

The first result is a theorem-sized fact, and it was checked numerically as well
as argued. If an act only takes options away, then for every possible value
system the agent's value can only stay the same or fall. Forced suffering can
only stay the same or rise. The reason is plain: the best route chosen from a
smaller set of routes cannot beat the best route chosen from the larger one, and
a least-suffering route likewise.

On random worlds, with 500 random value systems each, there were no exceptions
in 185,000 comparisons for removing a single option, and none in 185,000 for
confining an agent.

This is the closest thing to a value-free notion of harm found so far: **an act
harms if no value system could gain from it and some lose.** It is a dominance
statement, in the family of Pettit's idea that freedom means not being at the
mercy of someone else's will[^1], and of the older literature on ranking sets of
options by the freedom they give[^2].

It is also narrow, and it breaks quickly outside its scope. If an act *moves* an
agent instead of restricting it, the statement fails. In the same worlds, moving
an agent from one state to another made it better off for 46% of the value
systems and worse off for 52%. A relocation is a gain or a loss depending on who
is asked, and nothing value-free can say which. Harm in the exact sense is about
options lost, not about being displaced.

## 4. The measured part

Now the question that the exact part leaves open: how often does losing options
actually hurt a given agent? Over 10 random worlds of 60 states, with 500 value
systems drawn at random and 40 candidate acts each:

| act                          | value systems harmed | unharmed |
| ---------------------------- | -------------------- | -------- |
| remove one option            | 48%                  | 52%      |
| confine to the stay option   | 94.5%                | 5.5%     |

Removing a single option leaves most agents indifferent half the time, since the
option was not on their best route. Confinement almost always hurts.

Structural harm tracks the *average* valued harm well. Across acts, the rank
correlation between futures lost and mean harm was 0.98 for removed options and
0.87 for confinement. So a value-free count of closed doors is a decent proxy
for harm on average.

It is not a proxy for any one agent. There is an exact counterexample: if the
place where an agent is confined happens to be the best state of its value
system, then confinement costs it nothing, exactly zero, while the structure
removed is the same as for anyone else. This is the contented prisoner. Both
statements hold at once. The act removed options, which is harm by the exact
layer. And the agent, by its own values, has lost nothing.

That case does not dissolve the first statement. It shows what each layer is
for. The structural layer says what an act does to everyone who might be there.
The valued layer says what it does to someone in particular, and it cannot be
computed without asking.

## 5. Freedom as what survives a change of values

The exact result in section 3 is freedom in disguise: more options are weakly
better under every value system. What it leaves open is how much of an agent's
valuation of a situation is shared across value systems. A second set of checks,
on 10 random worlds of 60 states with three inescapable trap states each, speaks
to that.

Averaging an agent's optimal value over many randomly drawn value systems gives
a measure called POWER[^4]. Ordering the states by it gives nearly the same
ranking whether the value systems are drawn uniformly, exponentially, from a
Gaussian that includes suffering states, sparsely, or as a single goal: rank
correlations between 0.94 and 0.99. A single value system, by contrast, orders
the states quite differently. One value system's ranking agrees with the POWER
ranking at a correlation of about 0.40, and with another single value system's
ranking at only 0.18, which is close to what a shared component would predict
(0.40 squared is 0.16). Roughly, what two value systems have in common is
optionality.

That shared component tracks something concrete. POWER correlates at 0.80 to
0.92 with the log count of futures reachable in a given number of steps, the
empowerment of section 2, and the trap states, from which nothing can be undone,
sit near the bottom of the ordering, at the 3rd percentile.

This is also why the structural layer of harm works as an average proxy in
section 4. It measures the part of an agent's situation that most value systems
agree on.

But freedom is not valued above everything. Among pairs of states with the
largest gap in POWER, about one value system in five still prefers the state
with fewer options. And the logic cuts both ways: protecting other minds'
options is something most value systems can endorse, while a system maximizing
its own options is exactly the behavior to worry about. Freedom here is
instrumentally convergent, not terminal. These checks use 10 random worlds and
optimal agents, with no confidence intervals.

## 6. Neither layer is enough alone

Suppose we took forced suffering as the whole story, the minimization of
suffering the agent cannot avoid. The contented prisoner scores perfectly: no
suffering, forced or otherwise. A criterion built only on suffering approves of
the cell.

Suppose instead we took only options. Then an agent with every door open and an
agonizing life scores perfectly. That second case was not tested; it is
reasoning from the definitions, but it follows directly.

The two also fail in a deeper way when pushed to the limit. A rule that gives
suffering strict priority is satisfied most easily by removing the capacity to
suffer, a trap negative utilitarians have long been criticized for[^3]. A rule
that gives freedom strict priority has to decide whose freedom wins when two
collide, and complete freedom includes the freedom to modify oneself away from
valuing anything.

What the framework can host instead is a combination: aggregate welfare with a
power mean, subject to a floor on everyone's options and a ceiling on forced
suffering. How hard each constraint binds is then a parameter, and in principle
it could be inferred from choices that trade suffering against benefit, the way
the dial of the average was inferred earlier.

That combination has since been built: the score is the log of the power mean of
welfare, minus a price on forced suffering, minus a price on option loss.
Simulated agents with known prices chose between acts in random worlds, and the
prices were fitted back. Two predictions failed. With natural pairs of acts,
welfare, suffering and option loss move together (correlations near -0.85), so
about 1,000 choices were needed before both prices were within 50% of the truth
for two thirds to three quarters of the agents. Pairs chosen to force a
trade-off lifted that to 93-95%. The suffering price was not the hardest
parameter, the power-mean exponent was, and the two prices were confounded with
each other (error correlation 0.69). The agents were simulated and followed the
model exactly.

## 7. Back to the quantifier

Here the previous post returns. "Somebody was harmed" is an existential: one
case is a witness. "Nobody was harmed" is a universal, and it has to hold for
everyone.

The measured numbers make this concrete. Under confinement, one agent in 18 is
unharmed, 5.5%. If agents' values are independent of one another, the chance
that *nobody* among \$k\$ agents is harmed is \$(0.055)^k\$: about 0.3% for two
agents, and effectively never for four. This is arithmetic on the measured rate,
not a separate simulation, and independence is an assumption. But it shows the
same asymmetry in a new place. The more minds an act touches, the harder it is
for the act to be harmless to all of them, and the easier it is to find a
victim.

This suggests a candidate definition of *good*, which is stated here without
having been tested: a situation is good if for every agent, at every time, its
options have not been cut and its forced suffering is zero. Both "every" are the
universals of the last post, so everything difficult about certifying good
applies again. It is hard to find, expensive to check, and uncertifiable in the
open case.

## 8. One failure is the end of a line

The previous post treated "one failure suffices" as a property of an existential
quantifier. It is better seen as the endpoint of a line, in the way that "look
only at the worst-off" is the endpoint of the power means for welfare. Give each
of \$n\$ agents a harm between 0 and 1, where 1 is total failure, and score the
situation by the power mean of the harms with exponent \$q\$. At infinity this
is the maximum: a single total failure makes the whole situation fully bad. At
\$q=1\$ it is mean harm. In between, the other agents dilute the failure, and
the dilution has an exact form: one total failure among \$n\$ agents, everyone
else unharmed, scores \$n^{-1/q}\$. With twenty agents that is 0.05 at \$q=1\$,
0.55 at \$q=5\$, 0.86 at \$q=20\$ and exactly 1 at infinity.

The exponent also has an operational reading. Someone who is indifferent between
one total failure and a uniform mild harm \$m\$ on everyone holds
\$q = \ln n / \ln(1/m)\$, and someone for whom no mild harm balances a failure
holds that one failure suffices. Aggregating survival instead of harm gives a
dual family that agrees with this one only at the endpoints; in between it
ranked 2-3% of random profile pairs differently, small but real.

On simulated choosers, \$q\$ is recovered well from designed pairs of the form
one failure against a uniform mild harm: the error in log \$q\$ was 0.02 to 0.15
after 200 choices for \$q\$ up to 5. Near the extreme it is nearly
unidentifiable. At \$q=20\$ the error was still 0.24 after 800 choices, against
0.02 at \$q=1\$, because telling a very high \$q\$ from the maximum needs
choices in a thin band of harm levels. The stance is easy to state and hard to
confirm from behaviour.

The three harm layers can supply the per-agent harm. Each becomes a fraction
between 0 and 1: the share of an agent's futures removed, the share of its own
value range lost, and the share of avoidable suffering made unavoidable. Over
1,200 acts and six agents, harm was sparse, and which layer defines failure
mattered more than the exponent. Rankings of acts by structural and by valued
harm agreed at 0.78 at every \$q\$ tested. Of the acts that removed at least
half of some agent's futures, 17% left every agent's valued harm under 0.1:
failures that exist in the structure of the world and are invisible to the
person. So "one failure suffices" depends on a decision made before the
exponent: whose judgment of failure counts, the world's structure or the
person's own values. One of four predictions failed, and the acts mostly harmed
a single agent, which means the exponent itself was barely tested.

## 9. What this does and does not claim

It does **not** claim:

- that harm *is* lost options. It is one layer, the one that needs no one's
  values, and it misses harm done to someone who wanted to be confined, or whose
  options were fine and whose life was not.
- that forced suffering measures suffering. It is a functional stand-in: a
  signal the agent acts to avoid and cannot escape. Whether anything feels it is
  a separate question that no formalism here answers.
- anything about learned agents, uncertain worlds, or minds that interact. The
  agents were optimal, the worlds were small and deterministic, and the values
  were drawn from one distribution. The measured rates depend on that
  distribution. These are one run with no confidence intervals.
- that people aggregate harm along this line. The choosers were simulated and
  the harm profiles synthetic or toy-scale.
- that the reference point "before the act" is right. Harm by omission, and harm
  relative to what someone was owed, need a baseline that this setup does not
  have.

It does claim something narrower:

> **A usable core of harm, option loss, is exact and value-free but silent
> about individuals. Everything that distinguishes one agent from another sits
> in the part that needs their values.**

## 10. What to build next

The most useful change to the experiments is acts that harm several agents
unevenly, since the current ones mostly harm one and so hardly test the
exponent. After that comes measuring harm in real choices, where the same
questions can be asked of people: whether they treat one failure as outweighing
mild harm to everyone, and which layer they mean by failure. The harder test is
the one the current worlds cannot run: learned agents, in worlds where other
agents are present, where "someone's options" and "someone else's options" can
collide.

Bad is cheap to demonstrate. What this exercise adds is a partial answer to
*what* is being demonstrated: the part that holds for everyone is lost doors,
and the part that holds for someone is lost life.

## References

[^1]: Philip Pettit, *Republicanism: A Theory of Freedom and Government*, Oxford
      University Press, 1997.

[^2]: Prasanta K. Pattanaik and Yongsheng Xu, On Ranking Opportunity Sets in
      Terms of Freedom of Choice, *Recherches Économiques de Louvain* 56(3-4),
      1990, pp. 383-390. See also David M. Kreps, A Representation Theorem for
      "Preference for Flexibility", *Econometrica* 47(3), 1979, pp. 565-577.

[^3]: R. N. Smart, Negative Utilitarianism, *Mind* 67(268), 1958, pp. 542-543.

[^4]: Alexander S. Klyubin, Daniel Polani and Chrystopher L. Nehaniv,
      Empowerment: A Universal Agent-Centric Measure of Control, *IEEE Congress
      on Evolutionary Computation*, 2005. For the link between option-rich
      states and optimal behaviour across many value systems, see Alexander Matt
      Turner, Logan Smith, Rohin Shah, Andrew Critch and Prasad Tadepalli,
      Optimal Policies Tend to Seek Power, *NeurIPS* 34, 2021,
      [arXiv:1912.01683](https://arxiv.org/abs/1912.01683).
