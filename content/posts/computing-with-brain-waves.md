---
title: "Computing with Brain Waves and What Superposition Does"
date: 2026-12-03T10:00:00Z
---

Cortical activity is rhythmic, and the rhythms superpose: the field at any
point is a sum of contributions from many sources, and what matters in the sum
is the relative timing of its parts, not only their sizes. The idea that the
brain computes with this, that interference and phase relations carry and
transform information, is old, and it has returned with force. The difficulty
is that the idea is three claims, and the evidence for them differs sharply.

This article separates the claims, shows with small simulations what
superposition can and cannot do for the hardest example (binding a cup's
location to its colour), reports one new test of whether a phase code is a
source of grouping information or a medium that reconciles it, and then asks
what the framework of the earlier posts says about all this.
The answer is limited and specific. The framework places wave computation in the
commutative part of the picture, where it supplies a clock and a code but no
intrinsic time; it explains why such a code is gauge-invariant and needs a
reference; and it points to one place where non-commutativity could enter,
which is an empirical test that has not been run on brain recordings.

## 1. Three claims, not one

**Waves coordinate.** Oscillations and their phase relations correlate with
state and with task, and many accounts give them a coordinating role, such as
theta-gamma nesting as a code for ordered items[^6], travelling waves as a
medium for propagating computations[^7], and coherence as a gate for
communication between areas[^8]. That oscillations exist and covary with
cognition is not in dispute. What they do is.

**Waves compute.** Simulated recurrent networks whose nodes are damped
harmonic oscillators outperformed non-oscillatory networks on standard
pattern-recognition tasks in learning speed, noise tolerance and parameter
efficiency, and heterogeneous frequencies, conduction delays and modular
structure improved them further[^5]. The authors infer that neuronal systems
likely exploit oscillatory dynamics. The evidence is simulation; it shows that
a computational advantage exists in such networks and that natural networks
have the features that enhance it. It does not show that brains use it.

**Waves bind.** The most specific claim is that features belonging to one object
are bound by synchronized firing, so that the redness and the roundness of one
object oscillate together and apart from those of another[^1][^9]. This claim is
contested. A critical review concluded early that the empirical and theoretical
case was incomplete[^2]. A 2023 review concluded that enhanced firing rates bind
features into object representations and that oscillations and synchrony are
unrelated to binding[^3]. A 2025 opinion article argues that the binding problem
may be an artifact of the assumption that features are first processed
separately, that gamma synchrony is too weak to bind neurons across regions, and
that natural co-occurrence statistics make most binding unnecessary[^4]. The
third claim is therefore the weakest of the three, even though it is the one
that makes the best teaching example.

The rest of the article treats waves as a computational medium and uses binding
as a test case because it is precise, not because the brain is known to solve it
this way.

## 2. What superposition buys

A feature-sum code cannot tell a red circle with a blue square from a red
square with a blue circle: the same four features are active. A phase code can.
In the toy, each object has a phase offset, its colour unit and shape unit
oscillate at that phase, and the global summed field is identical for the two
scenes (amplitude 0.000 in both) while the cross-site coherence between the red
unit and the circle unit is +1.000 in one and −1.000 in the other. The binding
information is in the relative phase, and it is invisible in the sum.

Three properties of this code were measured.

- **Capacity scales as inverse jitter.** With equally spaced object phases and
  Gaussian phase noise, the noise level at which pairing accuracy falls to 90%
  times the number of objects is constant: 1.54, 1.55, 1.53, 1.55 and 1.54 for
  2, 3, 4, 6 and 8 objects. The constant is empirical. The practical content is
  that each added object divides the tolerable timing noise by the same factor.
- **Binding can self-organize.** Units that attract within an object and repel
  between objects settle into the right phase arrangement from random phases,
  with full-binding accuracy 1.000 for 2 objects, 0.988 for 3 and 0.893 for 4
  (chance 0.5, 0.167, 0.042).
- **It repairs.** When 25% of units are re-randomized, accuracy of 0.895, 0.623
  and 0.370 for 2, 3 and 4 objects recovers to 1.000, 0.993 and 0.913. At 50%,
  0.715, 0.295 and 0.138 recover to 1.000, 0.987 and 0.890.

These are properties of a classical coupled-oscillator toy. They show what the
medium can do and say nothing about whether cortex uses it.

## 3. A new test: prior versus evidence

In that toy the coupling matrix was the binding: the network found the grouping
that its connectivity already encoded, so the phase code mostly re-expressed
stored knowledge. The critics' point is sharper than that. If binding is known
from co-occurrence statistics, nothing needs to be bound dynamically; if it is
not, something other than the coupling must say which features belong together.
A second experiment makes this exact.

Coupling was learned, not set. Training scenes contained one or two familiar
objects (six colour-shape pairs), and the coupling was the normalized covariance
of feature activations. It came out as the statistics predict: strongly positive
between a colour and its familiar shape (+0.992), mildly negative between other
colour-shape pairs and between different colours (−0.158 each). Test scenes
present the same features in two ways. In a *familiar* scene the colours and
shapes are paired as in training. In a *swapped* scene the same colours and the
same shapes are paired differently, so the active features are identical and
only the true binding differs. A grouping cue, standing for any sensory or
attentional signal that says which features belong together, can be added with
strength \$h\$. The learned coupling has strength \$\kappa\$. Binding is read
from the phases.

| Scene | Learned coupling \$\kappa\$ | Cue \$h\$ | True binding | Familiar binding |
|---|---|---|---|---|
| familiar | 0 | 0 | 0.513 | 0.513 |
| familiar | 2 | 0 | 1.000 | 1.000 |
| swapped | 0 | 0 | 0.522 | 0.478 |
| swapped | 0 | 2 | 1.000 | 0.000 |
| swapped | 2 | 0 | 0.000 | 1.000 |
| swapped | 2 | 2 | 0.007 | 0.993 |
| swapped | 2 | 4 | 0.965 | 0.035 |

Two objects, chance 0.5. Rows give the fraction of trials on which the decoded
binding equals the true pairing and the familiar pairing respectively.

Four things follow.

1. **Without a prior or a cue the phase code does nothing.** Accuracy is chance.
   The medium does not create grouping information.
2. **The prior alone is a perfect binder of familiar scenes and a perfect
   misbinder of swapped ones.** With the learned coupling and no cue, swapped
   scenes are bound to the familiar pairing on 100% of trials. The errors are
   not random. They are the illusory conjunctions that familiarity predicts.
3. **The code commits.** For two objects the two columns sum to 1 in every row,
   so the network lands on one pairing or the other and never on a blend.
4. **The cue overtakes the prior at a threshold proportional to the prior.**
   Sweeping \$h\$ on swapped scenes gives the cue strength \$h^*\$ at which the
   true binding is chosen on half of the trials. For two objects \$h^*/\kappa\$
   is 1.60, 1.70 and 1.72 at \$\kappa = 1, 2, 4\$; for three objects (chance
   0.167) it is 1.90, 1.99 and 1.97. Doubling the learned prior doubles the
   evidence needed to overrule it, within about 7%.

The sense in which phase is useful is now clear. It is not a source of grouping
and not a replacement for conjunction units, which would solve both scene types
at the price of one unit for every colour-shape pair (36 here, against 12
feature units and no extra units for the phase code). It is a shared medium in
which a stored prior and a transient cue are combined and the outcome is
represented for all objects at once, in a form that downstream readers can use
through phase differences. That is a modest role, and it is compatible with the
critics. If natural co-occurrence supplies the grouping, the prior does the work
and the phase carries the result. If firing-rate enhancement from attention
supplies it, that enhancement plays the part of the cue. The toy does not decide
between these. It states what any account in which phase matters has to look
like.

## 4. What the framework says

The framework describes a mind as an algebra of operations with a state, whose
modular flow is the mind's own clock, a clock that exists only when the algebra
is non-commutative and the state is mixed. Its relation to wave computation can
be stated in five points.

**Where waves sit.** The effective algebra of the oscillator toys is
commutative. A contextuality test on a pair of coupled oscillators, with a
quantum singlet as positive control, finds the singlet contextual (margin
+0.806, expected +0.828) and the oscillators not (−0.029 to −0.297 across drive
strengths). In the framework's vocabulary a wave code supplies a clock, in the
sense of a reference rhythm, and a code, but not an intrinsic modular time. This
is not a defect. Computation does not require intrinsic time, and the framework
does not claim that it does. What the framework adds is a boundary: wave
computation can be as powerful as the simulations suggest and still say nothing
about why a mind has a time of its own.

**A phase code is gauge-invariant and needs a reference.** Only relative phases
carry content: shifting every phase by the same amount changes nothing that a
decoder using phase differences can see. The global phase is the reading of the
collective rhythm, and it plays the role that the clock reading plays in the
framework, where a shift of the reading is a gauge transformation. Every decoder
in the toys uses phase differences. A real downstream reader has to do the same
and therefore needs a rhythm of its own to compare against. This is the sense in
which communication through coherence[^8] requires sender and receiver to share a
clock, and it is an instance of the framework's point that a clock reading is
relative to a clock-bearing frame.

**The decision has a most informative regime.** The varentropy of the decoded
binding distribution is zero when the decision is certain, zero again when it is
flat, and largest in between. For a binary decision the maximum is 0.439 nats²
at probabilities 0.083 and 0.917, where the normalized entropy is 0.413. For
three and four objects the earlier toy found the maximum at normalized entropy
0.41 and 0.39. In the framework varentropy is clock richness, and in a
commutative setting it measures a capacity for a rich clock, not a running one.
The place of maximal capacity is the shoulder of the transition in section 3,
where the code has mostly decided but the alternative is still live.

**Error correction as recoverability.** **Conjecture.** The repair results in
section 2 are an instance of a criterion that applies to any wave code: a code
is error-correcting to the extent that a protected subalgebra of observables,
here the relative phases of grouped units, remains recoverable after noise
(Petz sufficiency in the quantum case, classical decoding in the commutative
one). This proposal was not found in the literature searched and has not been
tested against data.

**Where non-commutativity could enter.** Probes of oscillatory activity can
disturb what they measure. In the toy, sequential phase probes with back-action
produce order effects (a difference of −0.053 ± 0.001 between the two orders at
unit back-action strength), and these violate the equality that a classical
non-disturbing model predicts. A classical model with back-action can therefore
mimic the signature that a non-commutative one would show, which is why order
effects alone are not decisive and why the contextuality test with a proper
positive control is needed. Running that test on real recordings from two areas
under phase-resetting or stimulation probes is the one experiment that would
tell whether brain wave probes have a non-commutative effective algebra. It has
not been done.

## 5. A conjecture about altered states

Learned coupling is the framework-side stand-in for a prior. The result \$h^*
\approx 1.7\kappa\$ to \$2\kappa\$ says that weakening the prior lowers the
evidence needed to overrule it in proportion. Psychedelic states are described
as relaxing high-level priors[^11], and the companion post reviewed the finding
that part of the rise in spontaneous signal diversity may follow from reduced
alpha and theta power[^10]. **Conjecture.** If relaxed priors correspond to
weaker coupling, then under a psychedelic a given grouping cue should override a
familiar pairing more easily, and a familiar pairing presented without a cue
should be bound less reliably. The pair of predictions is two-sided, which makes
it harder to satisfy by accident. The illusory-conjunction literature was not
searched for data bearing on it.

## 6. What would count against this

- **Phase relations carry no binding in recordings.** The evidence in section 1
  already points this way for gamma synchrony at fine scales. A clean null with
  adequate power for the relevant frequencies and distances would remove the
  binding example and leave the computational claim unaffected.
- **A learned phase code does not show the proportional threshold.** If
  \$h^*/\kappa\$ does not stay near constant when the prior is learned from
  other statistics or in other architectures, the section 3 scaling is a
  property of this toy and not of phase codes.
- **Familiar-pair bias is absent in human binding errors.** The toy predicts
  that errors on swapped scenes are systematically toward familiar pairings. If
  human illusory conjunctions are not biased that way, the learned-prior reading
  fails.
- **The effective algebra commutes everywhere.** A contextuality test on brain
  recordings that finds nothing, with the positive control passing, would mean
  that wave computation is entirely in the commutative part of the framework.

## 7. Limits

The oscillators are classical phase variables with simple coupling, and every
result is a simulation. The learned coupling is the covariance of binary
features, which is the simplest possible learning rule; richer learning could
change the threshold law. The cue is a drive locked to the true grouping, so
section 3 says what a cue of a given strength can do, not where a cue comes
from. The self-organization results were run for up to four objects. The
statements in section 4 about the framework are consistent with the toys and not
tests of the framework: nothing here is evidence that the brain's effective
algebra is non-commutative, and nothing here bears on why any of this would be
felt.

## References

[^1]: Singer, W. and Gray, C. M. Visual feature integration and the temporal
   correlation hypothesis. *Annual Review of Neuroscience* 18, 555–586 (1995).
[^2]: Shadlen, M. N. and Movshon, J. A. Synchrony unbound: a critical evaluation of
   the temporal binding hypothesis. *Neuron* 24, 67–77 (1999).
[^3]: Roelfsema, P. R. Solving the binding problem: assemblies form when neurons
   enhance their firing rate, they don't need to oscillate or synchronize.
   *Neuron* 111, 1003–1019 (2023).
[^4]: Scholte, H. S. and de Haan, E. H. F. Beyond binding: from modular to natural
   vision. *Trends in Cognitive Sciences* 29, 505–515 (2025).
[^5]: Effenberger, F., Carvalho, P., Dubinin, I. and Singer, W. The functional role
   of oscillatory dynamics in neocortical circuits: a computational
   perspective. *Proceedings of the National Academy of Sciences* 122,
   e2412830122 (2025).
[^6]: Lisman, J. E. and Jensen, O. The theta-gamma neural code. *Neuron* 77,
   1002–1016 (2013).
[^7]: Muller, L., Chavane, F., Reynolds, J. and Sejnowski, T. J. Cortical
   travelling waves: mechanisms and computational principles. *Nature Reviews
   Neuroscience* 19, 255–268 (2018).
[^8]: Fries, P. Rhythms for cognition: communication through coherence. *Neuron*
   88, 220–235 (2015).
[^9]: von der Malsburg, C. The what and why of binding: the modeler's perspective.
   *Neuron* 24, 95–104 (1999).
[^10]: Ort, A. et al. TMS-EEG and resting-state EEG applied to altered states of
    consciousness: oscillations, complexity, and phenomenology. *iScience* 26,
    106589 (2023).
[^11]: Carhart-Harris, R. L. and Friston, K. J. REBUS and the anarchic brain:
    toward a unified model of the brain action of psychedelics. *Pharmacological
    Reviews* 71, 316–344 (2019).
