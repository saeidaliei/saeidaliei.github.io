---
title: "Altered States as Experiments on a Mind's Clock"
date: 2026-12-01
---

Ordinary waking consciousness bundles together properties that rarely vary
alone: how awake a system is, what it represents, whether it can report, whether
there is a self that owns the experience, how time flows, and whether the field
feels unified. Altered states pull these apart. Dreaming keeps rich content
while severing contact with the environment. Psychedelics keep awareness while
loosening the boundary of the self. Deep anesthesia removes the experience
altogether. Each is a natural experiment in which a few coordinates move and the
rest stay put.

This article asks what one specific framework, in which a mind is an algebra of
operations with a state and its own clock, predicts about these experiments, and
which of those predictions the data of the last decade support. The framework is
still under development, and the claims that go beyond the data are marked as
conjectures. The earlier post, *Three Privileges That Dissolve, and One Question
That Doesn't*, argued that the present, the self and the point of view lose
their special status once described structurally. Altered states are where that
claim meets measurement: the present, the self and unity can each be disturbed
separately, which is what a bundle of structural properties would allow.

## 1. The framework in four coordinates

A mind, in this account, is described by an algebra of operations (what it can
ask or do), a faithful state (its expectations), and instruments that connect it
to input, to action and to itself. The state generates a clock. For a state
\$\rho\$ the modular flow and its generator are

$$
\sigma_s(A) = \rho^{is} A \rho^{-is}, \qquad K = -\log \rho .
$$

The flow is trivial when the state is tracial, in particular for every classical
(commutative) model, and it does not exist for a pure state. A clock therefore
needs a mixed state of intermediate entropy on a non-commuting algebra.

Four coordinates are used below.

- **Level** is the entropy \$(\rho)\$, how spread out the state is.
- **Clock richness** is the varentropy \$ V = \mathrm{Var}(K)\$, how unevenly the
  clock ticks. For a Gibbs state \$V = C_v / k_B\$, the heat capacity.
- **Arrow** is the mismatch between the state's own clock and the clock of the
  dynamics that actually drive it. The modular flow is reversible, so the arrow
  is a property of the driving, not of the flow.
- **Self** is a clock-bearing frame, with an index given by the mutual
  information between the clock reading and the content.

In a finite-dimensional example, the two-dimensional Ising model on small
periodic lattices, entropy falls monotonically with temperature while the
varentropy is unimodal. It peaks near \$T^* \approx 2.45\$ in units of the
coupling, where the normalized entropy is about 0.5. Level and clock richness
therefore dissociate, and the richest clock sits near the critical region, not
at maximal disorder. A classical Gibbs state is commutative, so here the
varentropy measures a capacity for a rich clock and not a clock that runs.

## 2. What the experiments measure

Three families of measurements recur in the altered-state literature.

1. **Spontaneous diversity.** The Lempel–Ziv complexity of ongoing EEG or MEG
   activity counts how many distinct patterns the signal contains.
2. **Perturbational complexity.** The brain is stimulated, usually by
   transcranial magnetic stimulation, and the compressibility of the evoked
   response gives the Perturbational Complexity Index (PCI)[^5]. It probes
   causal interactions, not mere statistical dependence.
3. **Irreversibility and hierarchy.** The time-shifted correlations of the
   forward signal are compared with those of the time-reversed signal. The
   difference measures the arrow of time in the data, and its spread across
   regions is read as a hierarchy[^9].

**Conjecture.** A natural dictionary is: spontaneous diversity tracks level
(entropy-like richness of ongoing activity); perturbational complexity tracks
whether a structured, order-sensitive response exists, which is the
precondition for a clock that runs; irreversibility tracks the arrow, the
degree to which the state is driven. These are classical proxies, and none is
the entropy of a cognitive density matrix. The dictionary is a hypothesis to be
tested against the table below.

## 3. What has been measured

| State | Spontaneous diversity | Perturbational complexity | Irreversibility |
|---|---|---|---|
| Connected wakefulness | high | high | high |
| NREM sleep, propofol, xenon | low [^7][^8] | low [^4] | low [^10][^11] |
| Subanesthetic ketamine | high [^1][^2] | unchanged [^2] | not located |
| Psilocybin, LSD | high [^1][^3] | unchanged (psilocybin) [^3] | lower (LSD) [^12][^13] |
| REM dreaming | not located | high [^4][^6] | unresolved [^15][^16] |
| Unusual bodily and out-of-body experiences | wake-like [^15] | not measured | lower [^15] |

Some details matter for what follows.

Unresponsive states split in two. Propofol and xenon gave low-complexity
responses and no experience reports, while ketamine anesthesia gave complex,
wakefulness-like responses and vivid dream reports[^4]. Complexity tracks
experience and not responsiveness.

Irreversibility is highest in wakefulness and lowest under deep anesthesia in
rodent recordings, with slow-wave sleep close to the low end[^10]. A lack of
temporal asymmetry has been reported as a signature of impaired consciousness
in patients[^11].

The psychedelic rows show the dissociation. In MEG, ketamine, LSD and psilocybin
all raised spontaneous diversity above waking values, even when controlling for
spectral changes[^1]. For ketamine and for psilocybin, the evoked response to
stimulation was no more complex than in the placebo condition, although it was
altered in other ways[^2][^3]. The authors of the psilocybin study read this as
more chaotic ongoing activity with unchanged complexity of the underlying
causal interactions, and they note that part of the spontaneous increase may
follow from reduced alpha and theta power[^3]. For LSD, the hierarchy of
directed information flow is flattened[^12], directed functional connectivity is
decreased[13], and a preprint on several classical psychedelics reports
hierarchical flattening together with increased complexity[^14].

The last row comes from a 2026 preprint on high-density EEG recorded across
wakefulness, meditation and sleep. Episodes of unusual bodily experience,
including out-of-body experiences, showed lower irreversibility and hierarchy
than matched episodes without such experiences, and Lempel–Ziv complexity that
stayed at waking levels[^15]. The sample is small (36 episodes from 20
participants), and the preprint has not been peer reviewed.

## 4. Four readings

**Level and structure come apart.** Psychedelics raise the entropy-like measure
and leave the causal-structure measure where it was. In the framework's terms
this is the Ising lesson in a brain: level and clock richness are different
coordinates, and the data move one without the other. A naive account in which
a psychedelic state is simply "more entropy" gets the first coordinate and
misses the second.

**The arrow is not a level marker.** The simplest story is that more
consciousness means more irreversibility. The data break it. Irreversibility is
high in waking and low in deep sleep and anesthesia, but it is also lowered in
psychedelic states and in unusual bodily experiences, where awareness is present
and often vivid. Ketamine anesthesia, with complex responses and dream
reports[^4], had already suggested that complexity and driving are separable. The
framework offers a reading: the arrow measures how strongly the state is driven
by something outside its own clock, so a conscious state can have a rich clock
and little driving. Complexity is about whether a clock exists, and the arrow is
about what is pushing on it. This reading is the ketamine
hypothesis of the working notes, now extended from one drug to a class of
states.

**Criticality sharpens the picture.** Recordings from several brain states
indicate that slow waking cortical dynamics sit near an edge-of-chaos critical
point, possibly on its chaotic side, that anesthesia, seizures and coma move
them away from it, and that LSD moves them closer to it[^17]. In the Ising
example the varentropy peaks near the critical region. **Conjecture.** If the
slow cortical dynamics are the carrier of the clock, a drug that moves them
toward criticality should enrich the clock and not flatten it. An earlier
reading in the working notes held that higher entropy flattens the clock, in
line with the entropic brain hypothesis[^18] and with the account of relaxed
high-level priors[^19]. The data do not support that wording. Spontaneous
entropy rises, evoked complexity does not fall, and the critical-point evidence
points the other way. The revised reading is that the entropy coordinate and
the clock coordinate move separately, with no flattening of the clock implied.

**Complexity measures are sensitive and unspecific.** Lempel–Ziv complexity
varies with sleep stage but does not appear to track the content of dreams[^24],
and perturbational complexity indicates which states are accompanied by
awareness but not which phenomenology they carry[^3]. Experience is
multidimensional[^25], and one-number indices cannot separate its dimensions.
The framework agrees: it assigns separate coordinates to level, content,
access, self and unity, and a single scalar cannot stand in for the set.

## 5. The self under ego dissolution

Ego dissolution, the loss of the boundary between self and world, is a
standard feature of strong psychedelic states, and an inventory exists to
measure it[^22]. Its neural correlates include increased global functional
connectivity under LSD[^20] and reorganized connectivity under psilocybin[^21].
A review of drug-induced ego dissolution lists what the phenomenon does and
does not show about the self[^23].

**Conjecture.** In the framework the self is a frame that reads its own clock,
and its index is
the mutual information between clock reading and content. The index can vary
while content stays rich, because the two are separable coordinates. A flatter
hierarchy means that no region or level dominates the driving, which weakens
any privileged reference against which content is read.

**Conjecture.** Ego dissolution should scale with the loss of
clock–content correlation and with the flattening of the hierarchy, not with
spontaneous entropy. The test is direct: within a psychedelic dataset,
regress inventory scores on the change in hierarchy and on the change in
spontaneous diversity, and see which carries the variance. The published
analyses correlate ego dissolution with connectivity changes[^20][^21], and the
specific comparison with hierarchy measures was not located in this survey.

## 6. Time

The framework ties experienced time to information, not to ticks.
**Conjecture.** Perceived duration follows the accumulated information gain of
the state relative to its own expectations. Altered states are where this can be
tested, because the sense of time is reported to change together with the sense
of space and body in mindfulness-trained subjects[^26]. The prediction is that
estimates of duration should track a measure of the rate of state change, such
as the rate of surprisal, and should not track spectral power or arousal. If
duration tracks arousal and not information, the claim fails.

The same states mark a limit of the framework. Some meditative and
psychedelic reports describe atemporal experience. A thesis that identifies
consciousness with intrinsic time would have to say these are not experience or
that they retain some time structure, and neither answer is obviously right.
The framework treats time as one component of the bundle, not as the whole of
it.

## 7. The REM prediction

The working notes predicted that REM dreaming would show high complexity and
weak irreversibility, like ketamine. Perturbational complexity is high in
dreaming, as reviewed in the literature[^6]. The irreversibility half of the
prediction has no direct test that could be located, and the indirect evidence
leans against it. A study in ferret cortex is reported to find irreversibility
in REM approaching waking levels[^16], and in the human dataset above, REM
episodes without unusual experience did not differ from wakefulness in
irreversibility, on small samples[^15]. A fair update is that the prediction is
less likely than before, and that a direct test on human REM recordings with the
same method would settle it. A failure would not damage the framework's core,
but it would remove one of its two distinctive empirical claims about states.

## 8. What would count against the reading

- Evoked complexity falls, not stays flat, at higher psychedelic doses or in
  other drugs that produce vivid experience.
- Ego-dissolution scores track spontaneous diversity and not hierarchy.
- Duration estimates track arousal or spectral power and not information gain.
- Slow cortical dynamics move away from the critical point under drugs that
  enrich the experience.
- Probe-order experiments show that the effective algebra of responses
  commutes in every state, in which case the modular clock is trivial
  everywhere and the framework's clock has no empirical footing in the brain.

The last item deserves emphasis. All the measurements above are classical
proxies. They show that the coordinates dissociate in the data, which fits the
bundle picture, but none shows non-commutativity. Whether the statistics of
cognitive probes are contextual in these states is an empirical question that
remains open.

## 9. What is and is not explained

The framework gives a map. It says which coordinates exist, which are exact
consequences of the structure and which are free, and it predicts that
level, clock richness, arrow and self can be moved separately. The altered-state
data are consistent with that, and they pose a clear problem for any account
that treats consciousness as one dial.

It does not say why any of these states is felt. The formalism contains no
variable for phenomenality, and a thermostat with a counter has a clock, so a
clock cannot be what separates experiencers from non-experiencers. Altered
states add difficulty for the same reason they add data: they show that the
structural coordinates move while experience persists, and they cannot show
what makes any one of them an experience. The question of the earlier post
remains where it was, and the states reviewed here narrow the structural
questions around it.

## References

[^1]: Schartner, M. M., Carhart-Harris, R. L., Barrett, A. B., Seth, A. K. and Muthukumaraswamy, S. D. Increased spontaneous MEG signal diversity for psychoactive doses of ketamine, LSD and psilocybin. *Scientific Reports* 7, 46421 (2017).

[^2]: Farnes, N., Juel, B. E., Nilsen, A. S., Romundstad, L. G. and Storm, J. F.
   Increased signal diversity/complexity of spontaneous EEG, but not evoked EEG
   responses, in ketamine-induced psychedelic state in humans. *PLoS One* 15,
   e0242056 (2020).
[^3]: Ort, A., Smallridge, J. W., Sarasso, S., Casarotto, S., von Rotz, R.,
   Casanova, A., Seifritz, E., Preller, K. H., Tononi, G. and Vollenweider,
   F. X. TMS-EEG and resting-state EEG applied to altered states of
   consciousness: oscillations, complexity, and phenomenology. *iScience* 26,
   106589 (2023).
[^4]: Sarasso, S. et al. Consciousness and complexity during unresponsiveness
   induced by propofol, xenon, and ketamine. *Current Biology* 25, 3099–3105
   (2015).
[^5]: Casali, A. G. et al. A theoretically based index of consciousness
   independent of sensory processing and behavior. *Science Translational
   Medicine* 5, 198ra105 (2013).
[^6]: Sarasso, S., Casali, A. G., Casarotto, S., Rosanova, M., Sinigaglia, C. and
   Massimini, M. Consciousness and complexity: a consilience of evidence.
   *Neuroscience of Consciousness* 2021, niab023 (2021).
[^7]: Schartner, M. et al. Complexity of multi-dimensional spontaneous EEG
   decreases during propofol induced general anaesthesia. *PLoS One* 10,
   e0133532 (2015).
[^8]: Schartner, M. M. et al. Global and local complexity of intracranial EEG
   decreases during NREM sleep. *Neuroscience of Consciousness* 2017, niw022
   (2017).
[^9]: Deco, G., Sanz Perl, Y., Bocaccio, H., Tagliazucchi, E. and Kringelbach,
   M. L. The INSIDEOUT framework provides precise signatures of the balance of
   intrinsic and extrinsic dynamics in brain states. *Communications Biology* 5,
   572 (2022).
[^10]: Camassa, A., Torao-Angosto, M., Manasanch, A., Kringelbach, M. L., Deco, G.
    and Sanchez-Vives, M. V. The temporal asymmetry of cortical dynamics as a
    signature of brain states. *Scientific Reports* 14, 24271 (2024).
[^11]: G-Guzmán, E. et al. The lack of temporal brain dynamics asymmetry as a
    signature of impaired consciousness states. *Interface Focus* 13,
    20220086 (2023).
[^12]: Shinozuka, K. et al. LSD flattens the hierarchy of directed information
    flow in fast whole-brain dynamics. *Imaging Neuroscience* 3 (2025).
[^13]: Barnett, L., Muthukumaraswamy, S. D., Carhart-Harris, R. L. and Seth, A. K.
    Decreased directed functional connectivity in the psychedelic state.
    *NeuroImage* 209, 116462 (2020).
[^14]: Vohryzek, J. et al. Brain dynamics of classical psychedelics show
    paradoxical hierarchical flattening with increased complexity. bioRxiv
    preprint, doi:10.1101/2024.12.21.629922 (2025).
[^15]: Campillo-Ferrer, T. et al. Flattened brain hierarchy and increased EEG
    complexity during unusual bodily experiences and out-of-body experiences.
    bioRxiv preprint, doi:10.64898/2026.07.30.741513 (2026).
[^16]: Idesis, S. et al. Functional hierarchies in brain dynamics characterized by
    signal reversibility in ferret cortex. *PLoS Computational Biology* 20,
    e1011818 (2024). Cited here as reported in reference 15.
[^17]: Toker, D. et al. Consciousness is supported by near-critical slow cortical
    electrodynamics. *Proceedings of the National Academy of Sciences* 119,
    e2024455119 (2022).
[^18]: Carhart-Harris, R. L. et al. The entropic brain: a theory of conscious
    states informed by neuroimaging research with psychedelic drugs. *Frontiers
    in Human Neuroscience* 8 (2014).
[^19]: Carhart-Harris, R. L. and Friston, K. J. REBUS and the anarchic brain:
    toward a unified model of the brain action of psychedelics.
    *Pharmacological Reviews* 71, 316–344 (2019).
[^20]: Tagliazucchi, E. et al. Increased global functional connectivity correlates
    with LSD-induced ego dissolution. *Current Biology* 26, 1043–1050 (2016).
[^21]: Lebedev, A. V. et al. Finding the self by losing the self: neural
    correlates of ego-dissolution under psilocybin. *Human Brain Mapping* 36,
    3137–3153 (2015).
[^22]: Nour, M. M., Evans, L., Nutt, D. and Carhart-Harris, R. L.
    Ego-dissolution and psychedelics: validation of the Ego-Dissolution
    Inventory (EDI). *Frontiers in Human Neuroscience* 10, 269 (2016).
[^23]: Millière, R. Looking for the self: phenomenology, neurophysiology and
    philosophical significance of drug-induced ego dissolution. *Frontiers in
    Human Neuroscience* 11, 245 (2017).
[^24]: Aamodt, A. et al. EEG Lempel-Ziv complexity varies with sleep stage, but
    does not seem to track dream experience. *Frontiers in Human Neuroscience*
    16, 987714 (2022).
[^25]: Bayne, T. and Carter, O. Dimensions of consciousness and the psychedelic
    state. *Neuroscience of Consciousness* 2018, niy008 (2018).
[^26]: Berkovich-Ohana, A., Dor-Ziderman, Y., Glicksohn, J. and Goldstein, A.
    Alterations in the sense of time, space, and body in the mindfulness-trained
    brain: a neurophenomenologically-guided MEG study. *Frontiers in
    Psychology* 4, 912 (2013).
