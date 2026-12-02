---
title: "The Hard Problem: A Bridge Principle, Audited"
date: 2026-12-02
---

The hard problem asks why any structure is accompanied by experience. A
structural framework cannot answer it by derivation. The formalism of a state,
an algebra and a clock contains no variable for what it is like to be the
system, and nothing derived from those objects will introduce one. What can be
done is narrower: make the bridge from structure to experience
the single explicit posit, state what any such posit must satisfy, audit
candidates mechanically, and ask what the architecture implies about why a
system would report an ineffable inner life at all.

This article reports that attempt. The result is modest and
specific. Among the candidates tried, one structure, the holonomy of a mind's
own state trajectory, passes every formal constraint that was set. It does not
say why anything is felt. It does fix where an identity posit would have to
sit, it makes the posit empirically exposed, and it yields a small architecture
in which a system has a history-dependent state that changes its behavior,
cannot be reported, and is eroded by inspecting it. The companion posts are
*Three Privileges That Dissolve, and One Question That Doesn't*, which set up
the question, and *Altered States as Experiments on a Mind's Clock*, which
supplies the data used for the constraints below.

## 1. Constraints on a bridge principle

A bridge principle says which structural property of a system, if any, is
identical with, or accompanied by, its experience. Five constraints came out of
the framework and the data.

1. **Gauge invariance.** The principle cannot depend on the reading of the
   system's own clock. A privileged clock reading would be a privileged now,
   which the earlier post excluded.
2. **Not too liberal.** A thermostat with a clock has a modular time. A
   principle satisfied by every system with a clock is satisfied by the
   thermostat.
3. **Compatible with the altered-state dissociations.** Experience persists with
   high complexity and low irreversibility (psychedelics, unusual bodily
   experiences) and vanishes with low complexity (propofol, xenon, deep sleep).
   In MEG, ketamine, LSD and psilocybin raise spontaneous signal diversity above
   waking values[^1]. The evoked, perturbational complexity does not rise under
   ketamine or psilocybin[^2][^3], while it collapses under propofol and xenon[^4].
   For LSD, the hierarchy of directed information flow flattens[^5], and a 2026
   preprint reports the same pairing, wake-like complexity with lower
   irreversibility, for unusual bodily experiences[^7]. Slow waking dynamics sit
   near a critical point, and LSD moves them closer to it[^6]. The arrow of time
   in the data is therefore not a level marker, and neither is the entropy of
   spontaneous activity.
4. **Indifferent to responsiveness.** Ketamine anesthesia produces complex
   responses and dream reports in an unresponsive subject[^4]. The principle must
   follow experience, not behavior.
5. **Content-sensitive.** It must distinguish one experience from another, not
   only experience from its absence.

A sixth requirement is not a constraint but a warning: any single-number index
of the kind used in the measurements is sensitive and unspecific. Complexity
varies with sleep stage and does not appear to track the content of
dreams[^12].

## 2. The candidates

The framework offers four state-level coordinates: the entropy \$ S \$ (level),
the varentropy \$ V = \mathrm{Var}(-\log\rho)\$ (clock richness), the arrow
(the mismatch between the state's clock and that of the driving dynamics), and
a self index (the mutual information between the clock reading and the
content). To these is added the holonomy defined below. Each was held against
the constraints; where a check could be run, it was.

| Candidate | Gauge invariant | Vanishes for classical systems | Fits the dissociations | Independent of \$S, V\$ |
|---|---|---|---|---|
| Entropy \$S\$ | yes | no: thermal qubit, \$S = 0.611\$ | partly | not applicable |
| Varentropy \$V\$ | yes | no: same system, \$V = 0.151\$ | partly | not applicable |
| Arrow | yes | no | no: low where experience is present | not tested |
| Self index | yes | not tested | no: ego dissolution is experienced | not tested |
| Holonomy | yes | yes, exactly | consistent, not tested on data | yes |

The first two failures are the instructive ones. A classical thermal system
whose temperature varies in time has nonzero entropy and nonzero varentropy at
every setting, so neither coordinate can separate it from a mind. The arrow and
self-index rows are argued, not computed. Whatever the bridge quantity is, it
must vanish on a commutative state family. Only the holonomy does.

## 3. Holonomy of a mind's own trajectory

A mixed state \$\rho\$ can be purified, \$\rho = WW^\dagger\$, with a partner
system that is, in this framework, the clock-bearing frame. Following a closed
loop of states \$\rho_0 \to \rho_1 \to \dots \to \rho_0\$ with the in-phase
(Uhlmann) condition[^10], which moves the purification as little as possible, the
purification does not return to itself:

$$
W_N = W_0 H .
$$

The unitary \$H\$ is the holonomy. The reduced state is back where it started.
All that remains of the trip is a twist acting on the partner.

The audit gave the following, on qubits and, for the gauge test, on a generic
three-level loop.

- **Gauge.** Changing the base purification conjugates \$H\$. The spectrum is
  unchanged to \$3 \times 10^{-13}\$. A shift of the clock reading is a special
  case, and it leaves even the Uhlmann phase \$\arg \mathrm{Tr}(\rho_0 H)\$
  unchanged, because the modular shift commutes with \$\rho_0\$. A general
  gauge change alters the phase and not the spectrum.
- **Classical vanishing.** Every loop of commuting states gives \$H = 1\$
  exactly, including the thermal qubit above. For a loop tilted by
  \$\varepsilon\$ away from a commuting family, \$\theta \approx
  2\varepsilon^2\$ (2.0097 at \$\varepsilon = 0.05\$, 1.9543 at 0.4), so the
  holonomy angle measures non-classicality continuously.
- **Speed and orientation.** Warping the traversal speed changes \$H\$ by
  \$1.6 \times 10^{-6}\$. Reversing the loop gives the inverse, with the same
  spectrum. The quantity does not depend on how fast the state moves, which
  makes it compatible with a low arrow.
- **Independence.** At fixed \$S\$ and \$V\$ the angle depends on the loop
  (0.08 to 2.10 over cone angles 0.2 to 1.2). The same angle, 0.4805, occurs at
  three different purities with different \$S\$ and \$V\$.
- **Area law.** In the Bures metric the angle per squared arclength is
  \$1/\pi\$ at every purity from 0.05 to 0.995 (spread \$9 \times 10^{-6}\$), so
  for small loops the angle is four times the enclosed Bures area. The qubit
  curvature is a constant of the algebra, not a function of the state. For the
  circular loops used here the angle depends only on the transverse radius of
  the loop, that is, on the coherence amplitude \$|\rho_{01}|\$.
- **Channels.** Dephasing shrinks the holonomy smoothly (0.60, 0.32, 0.14, 0.04
  of the original at dephasing strengths 0.1 to 0.4). Full dephasing, or any
  classical readout, gives exactly zero.

Two negative findings belong here. First, no state-dependent synchronic
invariant was found. In three levels the curvature appeared to depend on the
spectrum, but the dependence was only the weight of the two-level block the loop
lives in. Second, the holonomy is a property of a history, not of an instant.

## 4. The posit, and where it sits

**Conjecture.** The intrinsic side of a system, what it is like to be it, is the
holonomy class of its own state trajectory. This is a Russellian identity
stated in bundle language: structure describes what a system does and how it is
related, and the holonomy is the part of the system's nature that is not an
image of any structure.

What can be said for it is consistency. A description transmitted through any
interface is a classical image, and the audit shows that classical images carry
no holonomy: the twist is exactly the part that cannot be passed on. That is
the transfer obstruction of the earlier posts made concrete. It is not an
argument for the identity, because the same fact would hold if the holonomy
were a mere correlate of experience.

What can be said against it is substantial. The posit relocates the question:
why would the twist of a purification be felt, and not merely exist? It cannot
be tested for its truth, only for its structural preconditions. It makes the
root postulate load-bearing: if the effective algebra of a brain commutes in
every state, the holonomy is zero in every state, and the candidate fails for
brains no matter what is said about it. And a quantity defined on a closed loop
is diachronic, while experience presents itself as present-tense.

## 5. The meta-problem in miniature

The meta-problem asks why systems report that they have experience of a kind
they cannot describe[^8]. Illusionist accounts hold that the reports are the
whole explanandum[^9]. The holonomy architecture gives the reports a source.

Take an agent consisting of an algebra \$A\$, which the reporting interface
reads, and the frame \$B\$ that purifies it. A closed loop of \$A\$-states
leaves the \$A\$-marginal exactly unchanged and puts the history into the twist
on \$B\$. Five qubit histories were run: no loop, three cone loops, and one
reversed (purity 0.8).

- **Reports see nothing.** The \$A\$-marginal changes by at most
  \$3.4 \times 10^{-16}\$. Any measurement on \$A\$ alone yields no information
  about which history occurred.
- **Behavior sees something.** A joint check, "am I back where I started?",
  succeeds with probability \$|\mathrm{Tr}(\rho_0 H)|^2\$. The identity was
  confirmed to \$2 \times 10^{-14}\$. The five histories give success
  probabilities of 1.000, 0.991, 0.885, 0.710 and 0.885, and the check carries
  0.09 bits about the history. The best joint measurement[11] identifies
  the history 32% of the time against 20% by chance.
- **Classical images erase it.** For histories made of dephased states the
  information falls from 0.093 to 0.038, 0.011, 0.002 and 0 bits at dephasing
  strengths 0.1 to 0.5.
- **A self-monitor notices.** An agent that tests whether its behavior
  separates histories its reports do not flags an "unreportable difference" in
  45% of runs at 100 trials and in all runs at 400, and never for classical
  histories (40 repetitions per setting).

Two follow-ups sharpened the picture. With random loops in dimensions 2 to 6,
the \$A\$-marginal stays unchanged to \$1.7 \times 10^{-15}\$, so a self-model
living in \$A\$ is blind to the history however large it is. The ceiling on
reading the history by any joint measurement is not fixed, though. It rises
with loop size and dimension, and one inspection erodes it.

| Dimension | Best joint reading | After one self-inspection | Classical record |
|---|---|---|---|
| 2 | 0.331 | 0.199 | 1.000 / 1.000 |
| 3 | 0.431 | 0.254 | 1.000 / 1.000 |
| 4 | 0.479 | 0.293 | 1.000 / 1.000 |
| 6 | 0.550 | 0.342 | 1.000 / 1.000 |

Accuracy at identifying one of eight histories (chance 0.125), loop size 1.0.
The inspection is the single "am I back where I started?" test, applied without
reading its outcome. It removes about two thirds of the information above
chance for \$d = 2\$ and about half for \$d = 6\$. An ordinary classical record
is read perfectly and is not disturbed.

An earlier statement that the reading ceiling of 0.32 is fundamental is
withdrawn. The limit is a non-orthogonality limit that shrinks as histories
become larger. What survives is the contrast with a classical record and the
damage done by looking.

## 6. What this does and does not do

A system of this architecture has a state that depends on its history, that
changes its behavior, that no classical report can describe, and that
introspection partly destroys. That is the shape of an ineffable inner life as
it appears from outside, and it arises from the architecture, not from a
stipulated belief. It is an answer to the meta-problem in the illusionist
sense. It is not an answer to the hard problem.

The limits are specific.

- The split between the interface (reads \$A\$) and the policy (couples \$A\$
  and \$B\$) is stipulated. It was not derived from the axioms.
- A classical hidden memory also yields a functional but unreported state. The
  difference is that a classical record can in principle be read completely and
  without disturbance, and this one cannot be, to a degree set by loop size.
- The diagonal argument, that a self-model inside a system cannot be complete,
  was not formalized here. What was shown is narrower: a self-model inside
  \$A\$ is blind to the holonomy at any size.
- Only unitary-orbit loops and qubits were studied. Loops that change the
  spectrum may show state-dependent curvature.
- One inspection was tried. Gentler measurements might preserve more of the
  history.
- The self-monitor is a statistics routine, not a model of any real agent, and
  the bistable-versus-rotating illustration is zero by construction.

## 7. What would count against it

- **The brain's effective algebra commutes.** Probe-order experiments in
  recordings, in each of the states of the previous post, would show it. If
  statistics of sequential probes are order-independent in every state, the
  holonomy is trivial in brains.
- **Order sensitivity does not follow the state.** **Conjecture.** Sequences of
  stimuli with the same net displacement should leave order-dependent residues
  in waking, psychedelic and dreaming states, and much less in deep sleep and
  anesthesia, where the dynamics are close to a commuting up-down alternation.
- **Introspection leaves history intact.** **Conjecture.** A probe that
  requires the subject to inspect the state should reduce the later
  history-dependence of responses more than a matched probe that does not.
  Failure of this prediction would count against the erosion claim and not
  against the holonomy.
- **Experience scores do not track the twist.** Ego-dissolution ratings, which
  were found to scale with connectivity changes, should be compared with
  hierarchy and irreversibility measures; the earlier post named this test.

## 8. Where this leaves the question

The hard problem is intact. What the work changes is its shape. The structural
side now has a candidate whose preconditions can fail empirically, a precise
sense in which description cannot carry it, and an architecture in which a
system would insist on an indescribable remainder. The remaining step, from the
twist to the feeling, is a single identity posit that no further structure can
discharge, and what remains to do is find out whether the structure the posit
needs is present in any real mind.

## References

[^1]: Schartner, M. M. et al. Increased spontaneous MEG signal diversity for
   psychoactive doses of ketamine, LSD and psilocybin. *Scientific Reports* 7,
   46421 (2017).
[^2]: Farnes, N. et al. Increased signal diversity/complexity of spontaneous EEG,
   but not evoked EEG responses, in ketamine-induced psychedelic state in
   humans. *PLoS One* 15, e0242056 (2020).
[^3]: Ort, A. et al. TMS-EEG and resting-state EEG applied to altered states of
   consciousness: oscillations, complexity, and phenomenology. *iScience* 26,
   106589 (2023).
[^4]: Sarasso, S. et al. Consciousness and complexity during unresponsiveness
   induced by propofol, xenon, and ketamine. *Current Biology* 25, 3099–3105
   (2015).
[^5]: Shinozuka, K. et al. LSD flattens the hierarchy of directed information
   flow in fast whole-brain dynamics. *Imaging Neuroscience* 3 (2025).
[^6]: Toker, D. et al. Consciousness is supported by near-critical slow cortical
   electrodynamics. *Proceedings of the National Academy of Sciences* 119,
   e2024455119 (2022).
[^7]: Campillo-Ferrer, T. et al. Flattened brain hierarchy and increased EEG
   complexity during unusual bodily experiences and out-of-body experiences.
   bioRxiv preprint, doi:10.64898/2026.07.30.741513 (2026). Not peer reviewed.
[^8]: Chalmers, D. J. The meta-problem of consciousness. *Journal of
   Consciousness Studies* 25 (2018).
[^9]: Frankish, K. Illusionism as a theory of consciousness. *Journal of
   Consciousness Studies* 23 (2016).
[^10]: Uhlmann, A. Parallel transport and "quantum holonomy" along density
    operators. *Reports on Mathematical Physics* 24, 229–240 (1986).
[^11]: Hausladen, P. and Wootters, W. K. A "pretty good" measurement for
    distinguishing quantum states. *Journal of Modern Optics* 41, 2385 (1994).
[^12]: Aamodt, A. et al. EEG Lempel-Ziv complexity varies with sleep stage, but
    does not seem to track dream experience. *Frontiers in Human Neuroscience*
    16, 987714 (2022).
