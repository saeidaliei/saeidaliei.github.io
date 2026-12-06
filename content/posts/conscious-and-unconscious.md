---
title: "Conscious and Unconscious: Two Kinds of What Cannot Be Reported"
date: 2026-12-06T13:00:00
---

Much of what a brain does never reaches report. Stimuli too brief or too weak to
be seen can still bias a choice, skills run without commentary, and a person
can be right about something while insisting that they are guessing. Any
account of the mind has to say what separates the part that can be reported from
the part that cannot, and a formal framework can be asked whether it has
anything concrete to offer.

It has two things. The first is a definition that makes the boundary a
parameter and not a metaphysical line, and that measures what lies outside it
in bits. The second, which this article develops, is that information can be
outside the boundary for two different reasons, and that the two behave
differently under every test that can be run on them. One is a limit of
capacity, and is classical. The other is a limit of structure, in which the
information is not in the accessible part of the system at all. The difference
yields a prediction that separates the two cases in data, and a cost for
trying to look.

"Conscious" is used here in the access sense, as available to report and
self-inspection. Nothing in what follows is about why anything is felt. The
earlier posts on the hard problem and on the self set that question aside, and
this one does too.

## 1. The definition

Let \$\mathcal{A}_{\mathrm{acc}}\$ be the subalgebra of operations that the
system's report and self-inspection channels can reach, with a conditional
expectation \$E\$ onto it. A state \$\omega\$ of the whole system has a part
that survives restriction to what is accessible, which is \$\omega \circ E\$.
The information that does not survive is

$$
U = D\big(\omega \,\big\|\, \omega \circ E\big).
$$

For a split into an accessible part \$A\$ and an inaccessible part \$B\$ this
becomes

$$
U = I(A{:}B) + \big(\ln d_B - S(B)\big),
$$

so the unconscious content is the correlations between what is accessible and
what is not, plus whatever structure the inaccessible part has beyond being
maximally uncertain. For the pure joint states used below it reduces to
\$U = S(A) + \ln d_B\$, which was checked numerically at purities 0.5, 0.8 and
0.95 (1.255482, 1.018230 and 0.810054 nats, matching to six places).

Two features of this definition are worth stating, since the rest depends on
them. The boundary is set by the access channel and is therefore a parameter of
the system, not a fact about the content: a different channel gives a different
split. And the definition covers a cognitive unconscious, meaning processing
that shapes behavior without access. It has nothing to say about why a
particular content would be kept out of access for motivated reasons, so it
makes no contact with the dynamic unconscious of the psychoanalytic tradition.

## 2. First kind: capacity

The familiar reason that information is inaccessible is that the channel is
narrow. Human behavior runs at an information rate of about 10 bits per second,
while the senses gather data at about \$10^9\$ bits per second, a ratio near
\$10^8\$ that the authors who assembled the estimates call largely
unexplained[^1]. The figure is for behavioral throughput, which is not the same
as reportability, but it makes the point that a narrow channel alone leaves most
of what the system processes outside what can be said.

This kind of inaccessibility is classical, and its signature is simple. If a
label with \$H\$ bits of entropy sits in the accessible part of the system and
the report channel carries \$c\$ bits, the reportable information is
\$\min(c, H)\$. In the control used here, a history label of 3 bits stored
inside the accessible algebra gives accessible information of 0, 1, 2, 3 and 3
bits at capacities 0, 1, 2, 3 and 5. More capacity, more training, or more time
to report all help, and the inaccessible part shrinks to zero once the channel
is wide enough.

## 3. Second kind: structure

The architecture of the earlier posts gives a different reason. The system is an
accessible algebra \$A\$ together with a clock-bearing frame \$B\$ that purifies
its state, so that \$\rho_A = WW^\dagger\$ for a matrix \$W\$. A closed loop of
content states returns the reduced state exactly to where it started, and by the
Uhlmann construction[^2] the purification returns to itself only up to a unitary
on the frame,

$$
W_N = W_0 H ,
$$

with \$H\$ the holonomy. The history of the loop is stored in \$H\$, which acts
on \$B\$ and leaves \$\rho_A\$ untouched. Any report made from \$A\$ is a
function of \$\rho_A\$ and therefore cannot depend on \$H\$, however wide the
channel. Eight random histories in dimensions 2, 3, 4 and 6 were run. The
reduced states of the content differed between histories by at most
\$8.5 \times 10^{-16}\$, so the information about which history occurred
available to any measurement on \$A\$ is exactly zero, including a full
tomography of \$A\$.

The information is stored, though, in the correlations between \$A\$ and \$B\$.
A reader that couples the two can use it. The most that any joint measurement
can extract is bounded by the Holevo quantity[^3], which for these pure joint
states is the entropy of their average. Of the 3 bits of history, the best
joint access can reach between 0.94 and 1.49 bits, and one self-inspection that
tests whether the system is back where it started, the only joint test that
uses the frame, cuts this to between 0.34 and 0.76.

| Dimension | Reports from \$A\$ | Best joint access | After one inspection |
|---|---|---|---|
| 2 | 0.000 | 0.943 | 0.341 |
| 3 | 0.000 | 1.049 | 0.506 |
| 4 | 0.000 | 1.023 | 0.484 |
| 6 | 0.000 | 1.494 | 0.762 |

Bits of information about which of eight equiprobable histories occurred, loop
size 1.0. The inspection is applied without reading its outcome.

The budget has three tiers, and they are not the same kind of quantity. Zero is
what can be reported. The second column is what is stored and could be read by a
reader with the right coupling. The gap between the second column and 3 bits is
not hidden: it is lost, because the stored states overlap and no measurement
can separate them. The third column shows that the act of reading, even by the
one joint test available, removes between about half and two thirds of what
there was to read (64%, 52%, 53% and 49% in the four dimensions). A classical
record has none of these features. It is read completely and is not disturbed.

## 4. A prediction that separates the two

The two kinds differ in what happens as the signal gets stronger. For a
capacity-limited label, reportability follows the channel: it improves when the
channel is widened or the label is made easier to read. For the structural
kind, increasing the size of the history raises the information available to a
reader that couples \$A\$ and \$B\$, and leaves the information available to
report where it was, at zero.

The case of two alternatives shows this most plainly. Take a history that is
either absent or a loop of cone angle \$\alpha\$ (purity 0.8), and compare three
readers. A joint reader can discriminate the two cases with the Helstrom
accuracy[^4],
\$\tfrac{1}{2}\big(1 + \sqrt{1 - |\langle\psi_0|\psi_\alpha\rangle|^2}\big)\$. A
reader of \$A\$ alone is at chance, because the reduced states are equal. A
standard signal-detection observer[^5] is given the same forced-choice accuracy
and a report criterion of 1.0, so that it reports "seen" only when its evidence
exceeds the criterion, and its report sensitivity is the hit rate minus the
false-alarm rate.

| Cone angle \$\alpha\$ | Holonomy angle | Forced choice | Report from \$A\$ | Criterion model, report |
|---|---|---|---|---|
| 0.1 | 0.020 | 0.5030 | 0.5000 | 0.0037 |
| 0.4 | 0.313 | 0.5476 | 0.5000 | 0.0648 |
| 0.8 | 1.138 | 0.6699 | 0.5000 | 0.2934 |
| 1.2 | 2.096 | 0.7693 | 0.5000 | 0.5232 |
| 1.4 | 2.418 | 0.7835 | 0.5000 | 0.5564 |

Forced-choice accuracy rises from 0.503 to 0.784 as the history grows, while
report from \$A\$ stays at exactly 0.5. In the criterion model, which explains
good forced choice without awareness by a high report threshold, report
sensitivity rises with the signal from 0.004 to 0.556. The two accounts agree at
weak signals, where both show good forced choice without report. They disagree
about what happens as the signal is increased. The structural account predicts
a report that stays at floor for stimuli of any strength, provided that what
carries the information is stored in the correlations with the frame. A
criterion account predicts that report catches up.

The criterion column is a standard model with its sensitivity set by matching
accuracy. It is a contrast to make the prediction concrete, not data. The
literature on forced-choice performance without awareness, including blindsight,
has long admitted criterion explanations, and whether report stays at floor
for arbitrarily strong stimuli in any of those paradigms was not searched.

## 5. The cost of looking

The third feature, that reading destroys part of what is read, has no analogue
for a classical record, and it has a reading in the framework's terms. A joint
test that asks whether the system is back where it started projects the joint
state onto the starting state. When the answer is yes, which is the likely
outcome for small loops, the post-test state is the same for every history, and
the history has been erased by the question.

**Conjecture.** If some history-dependent state in a brain is structural in
this sense, then procedures that require subjects to inspect it, by explicit
report, commentary or monitoring, should reduce its later effect on behavior
more than matched procedures that do not require inspection, and the reduction
should not be recoverable by training the report channel. Analogues are
familiar in the psychology of skill and implicit learning, but the relevant
literature was not searched, and a capacity account that attributes the
reduction to interference with a narrow channel would predict part of the same
pattern. The discriminating prediction is the second half: training the channel
helps a capacity-limited content, and does not help a structural one.

## 6. States and contents

A common distinction in the field separates the global state of being conscious
from its contents, and whether the state is adequately described by a single
level is itself debated[^6]. The
quantities used in the earlier posts for altered states, spontaneous diversity,
perturbational complexity and irreversibility, concern the state: propofol and
xenon removed complex responses, while ketamine anesthesia kept them in an
unresponsive subject with dream-like reports[^7]. The accessible algebra of this
article concerns contents, meaning which part of a state can be reached by
report. A system can be at one level and have different contents accessible, and
the framework gives each its own coordinate.

This division also explains why a major recent test did not touch the question.
An adversarial collaboration comparing the global workspace and integrated
information theories used suprathreshold stimuli, measured the neural
information about conscious content and its time course, and found results
aligned with some predictions of each theory while challenging key tenets of
both[^8]. That design asks where conscious content is carried, not what keeps
other content out of reach, so it neither supports nor counts against the
split described here.

## 7. What this does and does not show

**Shown, as definition plus calculation.**
- The unconscious content of a state relative to an access channel has a
  definition in bits, and for pure joint states a closed form (checked).
- Capacity limits and structural limits are different: widening the channel
  raises the reportable information in the first case and leaves it at zero in
  the second (checked, dimensions 2 to 6; the structural case is exact, since
  the reduced state is invariant).
- Of the information stored in the correlations, a joint test can read at most
  the Holevo bound, and the one available test removes about half or more of it
  (checked).
- A criterion model and the structural model make the same prediction at weak
  signals and different ones at strong signals.

**Not shown.**
- That any brain has a frame of this kind. The frame is the purifying partner by
  stipulation, and whether brain statistics are non-commutative has not been
  tested.
- That reportability and phenomenal experience coincide. The word "conscious" is
  used in the access sense, and the question of whether the structural
  unconscious is felt is open.
- That the dynamic unconscious has any place in the account.
- Anything about the empirical blindsight and priming literatures, which was not
  searched for the strength-dependence prediction.

## 8. Tests

- **Report at floor.** In a forced-choice paradigm with graded stimulus strength
  and a measure of awareness, does report stay at floor as accuracy keeps
  rising, or does it catch up? The first pattern favors the structural kind.
- **Training the channel.** Training that widens the report channel should raise
  reportability of capacity-limited content and leave a structural content at
  floor.
- **Cost of inspection.** Procedures that require inspection should reduce
  history-dependent behavior more than matched procedures that do not, and the
  reduction should not shrink with practice.
- **Non-commutativity.** The contextuality test named in the earlier posts, on
  paired recordings under probing, remains the one test that would show whether
  the structural kind can exist in a brain at all.

## References

[^1]: Jieyu Zheng and Markus Meister, The unbearable slowness of being: why do
we live at 10 bits/s?, *Neuron* 113(2), 2025, pp. 192-204.

[^2]: Armin Uhlmann, Parallel transport and "quantum holonomy" along density
    operators, *Reports on Mathematical Physics* 24, 1986, pp. 229-240.

[^3]: Alexander S. Holevo, Bounds for the quantity of information transmitted by
    a quantum communication channel, *Problems of Information Transmission* 9,
    1973, pp. 177-183.

[^4]: Carl W. Helstrom, *Quantum Detection and Estimation Theory*, Academic
    Press, 1976.

[^5]: David M. Green and John A. Swets, *Signal Detection Theory and
    Psychophysics*, Wiley, 1966.

[^6]: Tim Bayne, Jakob Hohwy and Adrian M. Owen, Are there levels of
    consciousness?, *Trends in Cognitive Sciences* 20(6), 2016, pp. 405-413.

[^7]: Simone Sarasso et al., Consciousness and complexity during
    unresponsiveness induced by propofol, xenon, and ketamine, *Current
    Biology* 25, 2015, pp. 3099-3105.

[^8]: Cogitate Consortium, Adversarial testing of global neuronal workspace and
    integrated information theories of consciousness, *Nature* 642(8066), 2025,
    pp. 133-142, https://doi.org/10.1038/s41586-025-08888-1.
