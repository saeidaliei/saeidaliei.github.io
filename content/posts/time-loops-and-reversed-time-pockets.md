---
title: "Could a City-Sized Pocket Have Its Time Reversed?"
date: 2026-12-07T00:02:00
---

Can a small region of the universe, say the size of a city, have a time loop
or run its time backwards? The question sounds like science fiction, but it
can be asked precisely. The answer depends on what "time" is taken to mean,
and the price differs wildly between the readings.

This post separates four things that are often blurred together:

1. **Time loops**: closed timelike curves (CTCs).
2. **Time dilation**: clocks ticking at different rates. This one is real.
3. **A reversed thermodynamic arrow**: entropy decreasing relative to the
   outside.
4. **A flipped time orientation** of spacetime itself.

## 1. Time loops are a question about causal structure

In general relativity, spacetime is a smooth manifold with a Lorentzian
metric \$g_{\mu\nu}\$ of signature \$(-,+,+,+)\$. A tangent vector \$u\$ is
*timelike* if \$g_{\mu\nu}u^\mu u^\nu < 0\$. A **closed timelike curve** is a
timelike curve that returns to its starting event. A traveller following it
meets their own past.

Whether CTCs exist is a *global* property of the geometry. Every small patch
of a spacetime can look like ordinary flat spacetime while the way the
patches are glued together permits loops. That is why a small region is a
sensible thing to ask about: the field equations

$$
G_{\mu\nu} = \frac{8\pi G}{c^4}\, T_{\mu\nu}
$$

contain no preferred length scale. The constraint comes from what stress-
energy \$T_{\mu\nu}\$ the geometry demands, not from size.

### A worked example: the Gödel universe

Gödel's 1949 solution describes a rotating, dust-filled universe.[^1] In
cylindrical coordinates its metric is

$$
ds^2 = 4a^2\left[-dt^2 + dr^2 + dz^2 + \left(\sinh^2 r - \sinh^4 r\right) d\phi^2\right],
$$

where \$a\$ is a constant length. Consider a circle at fixed \$t\$, \$r\$ and
\$z\$, with only \$\phi\$ varying. Along it,

$$
ds^2 = 4a^2\sinh^2 r\,\left(1 - \sinh^2 r\right) d\phi^2 .
$$

This is negative, so the circle is timelike, exactly when \$\sinh r > 1\$,
that is for \$r > r_c = \operatorname{arcsinh}(1)\$. Every point outside the
critical radius lies on a closed timelike curve. The loop is real, but the
solution is cosmic in scale and not a model of a localized object.

Rotating "time machines" built from smaller pieces fare no better. The
van Stockum solution has infinite length, and Tipler's finite-cylinder
proposal needs very special conditions that Hawking later showed cannot be
met under reasonable energy conditions.[^2][^3]

### A localized model: the wormhole time machine

The best-known small-scale construction is due to Morris, Thorne and
Yurtsever.[^4] Take a traversable wormhole with mouths \$A\$ and \$B\$, and
keep \$A\$ at rest. Move \$B\$ away at speed \$v\$ and bring it back. By
special-relativistic time dilation, the clock at \$B\$ lags. After a lab
time \$T\$, the offset between the mouths is

$$
\Delta = T\left(1 - \sqrt{1 - \frac{v^2}{c^2}}\right).
$$

Time spent inside the throat is identified between the mouths, so the two
mouths differ in time by \$\Delta\$ while sitting at an external distance
\$L\$. A signal can leave \$A\$, go outside to \$B\$ in time \$L/c\$, and
enter \$B\$. If it then travels through the throat it arrives at \$A\$
earlier by \$\Delta\$. A CTC forms when

$$
\Delta > \frac{L}{c}.
$$

The numbers are not the hard part. For a city-sized separation
\$L = 10\ \text{km}\$ and \$v = 0.6c\$, we get
\$\Delta = 0.2\,T\$, so \$T > 5 L/c \approx 170\ \mu\text{s}\$. A very short
trip suffices. The difficulty is the throat.

Holding a traversable throat open requires matter that violates the
*averaged null energy condition* along a null geodesic \$\gamma\$ through it:

$$
\int_\gamma T_{\mu\nu}\, k^\mu k^\nu \, d\lambda < 0 .
$$

Quantum fields can produce negative energy density (the Casimir effect is an
example), but quantum inequalities bound how much and for how long. For
throats of macroscopic size, the required amounts appear far out of reach.[^5]

### Compact cores and chronology protection

Ori's 2005 construction is the closest thing in the literature to a
"pocket".[^6] It exhibits a spacetime with a compact, torus-shaped core
containing CTCs, surrounded by a region without them, and satisfying certain
energy conditions. It is a mathematical construction rather than a process
that could start from ordinary matter, and its stability is an open
question. Check the paper itself for exactly which conditions hold before
citing it in detail.

Against all such constructions stands Hawking's **chronology protection**
result.[^3] If a region with CTCs forms from a compact region that had none,
there must be a *chronology horizon*, and generic assumptions force a
violation of the weak energy condition. Calculations for free quantum
fields show the stress-energy diverging at that horizon, which suggests,
but does not prove, that physics protects itself.[^7] Whether a theory of
quantum gravity changes this is open.

### What would a loop mean for consistency?

If CTCs exist, the physics must still make sense. Two main proposals:

- **Novikov self-consistency.** Only globally consistent histories occur.
  Analyses of billiard balls entering a time machine find consistent
  solutions, sometimes many.[^8]
- **Deutsch's model** of quantum CTCs uses a density matrix fixed point,
  avoiding paradoxes at the price of nonlinear evolution.[^9] A rival,
  post-selected model has also been proposed.[^10]

## 2. Time dilation: the real small-scale effect

Clocks at different gravitational potentials \$\Phi\$ tick at different
rates. In the weak-field limit,

$$
d\tau \approx \left(1 + \frac{\Phi}{c^2}\right) dt ,
$$

so a height difference \$h\$ near Earth's surface gives a fractional rate
difference of about

$$
\frac{g h}{c^2} \approx \frac{9.8 \times 10^{-2}}{9 \times 10^{16}}
\approx 10^{-18}\ \text{per cm}.
$$

Optical lattice clocks have resolved this at the millimetre scale.[^11] It is
a genuine "time anomaly" on small scales, but it is neither a loop nor a
reversal: both clocks run forward. To get large offsets across a city, you
would need potential differences of order \$c^2\$, which means neutron-star
or black-hole conditions.

## 3. Reversing the thermodynamic arrow of a pocket

Here "time reversed" means that, relative to the outside, entropy in the
pocket decreases: broken eggs reassemble, heat flows from cold to hot.

The microscopic laws do not forbid this. They are symmetric under the
combined operation CPT, and almost symmetric under T alone (the weak
interaction violates CP, and hence T, slightly).[^12] A pocket evolving
"backwards" is a legitimate solution of the dynamics. The obstacle is the
**boundary condition**, not the law.

### How improbable is it?

Boltzmann's relation says that the probability of a fluctuation that lowers
entropy by \$|\Delta S|\$ is

$$
P \sim e^{-|\Delta S|/k_B}.
$$

Estimate for a cubic kilometre of air. The volume is \$10^9\ \text{m}^3\$ and
the number density at room conditions is about
\$2.5 \times 10^{25}\ \text{m}^{-3}\$, so

$$
N \approx 2.5 \times 10^{34}\ \text{molecules}.
$$

At roughly \$20\,k_B\$ of entropy per molecule,

$$
\frac{S}{k_B} \sim 5 \times 10^{35}.
$$

A process that spontaneously un-mixes or un-relaxes such a volume has
\$|\Delta S| \sim S\$, and so

$$
P \sim e^{-10^{35}}.
$$

This is not "unlikely" in any everyday sense. If a new trial were run every
Planck time for the age of the universe, there would be only about
\$10^{61}\$ trials, which changes the exponent by a negligible amount. A
real city, with rock, steel, water and life, has an entropy exponent many
orders of magnitude larger.

This is the same puzzle as the Past Hypothesis, the requirement that the
early universe had very low entropy,[^13] but demanded again in a small
region and in the present.

### Isolation and observers

Two further costs:

- **Perfect isolation.** Photons, neutrinos, gravity and the cosmic microwave
  background all couple the pocket to the outside. Schulman's analysis
  suggests that two systems with opposite thermodynamic arrows cannot
  interact stably.[^14] The boundary would have to be a place where nothing
  can store a record.
- **Observers.** An observer inside lays down memories in the direction their
  own entropy increases. From the inside, time feels normal. "Reversed" only
  has meaning relative to the outside, so no one inside watches the world
  run backwards.

The cosmological bounce models of Hartle and Hertog are different in
character: the two arrows live on *opposite sides* of a low-entropy
boundary, not as a pocket within one region.[^15]

A refrigerator lowers entropy locally, but exports more entropy elsewhere.
That is not time reversal.

## 4. Flipping the time orientation of spacetime

The geometric version asks for a region where "future-pointing" is flipped
relative to its neighbours. In a Lorentzian manifold the future light cone
is chosen continuously, so a flip must occur by one of two routes.

### Route A: signature change

The light cones close up and reopen, so the metric becomes degenerate on a
hypersurface, with \$g_{tt} \to 0\$. Something like this appears in the
Hartle-Hawking no-boundary proposal, where a Euclidean region
\$(+,+,+,+)\$ joins onto the Lorentzian one.[^16] It is a statement about the
origin of the universe, not about a pocket one could stand next to, and
whether such a change is allowed at all is controversial.

### Route B: non-time-orientable topology

Go around a closed loop and return with the time direction reversed, like a
Möbius strip for time. This needs no degenerate surface. By the
Feynman-Stückelberg interpretation, a particle that traverses the loop comes
back as its own antiparticle.

Creating such a region from an ordinary initial state means changing the
topology of space. Geroch's theorem governs that.[^17] Suppose a
*time-orientable* Lorentzian spacetime contains a compact region bounded by
two spacelike hypersurfaces with different topologies, and the region has no
CTCs. Then no such region can exist: topology change in a compact region
forces either CTCs or singularities.

A caveat on how to read this. The theorem is stated for time-orientable
spacetimes, so it does not by itself rule out a non-orientable region. But
a non-time-orientable spacetime cannot be globally hyperbolic, because
global hyperbolicity implies a global time orientation and a product
structure \$\mathbb{R}\times\Sigma\$.[^18] So the predictive structure of the
whole spacetime is lost, and the flipped pocket cannot be evolved from
ordinary initial data on a Cauchy surface. Producing it from within a
normal universe brings back the same costs as in the CTC case.

## 5. Summary

| Version | Cost | Status |
|---|---|---|
| Time dilation | Large potentials for large effects | Measured, tiny |
| Time loop (CTC) | Negative-energy matter, or toy models such as Ori's | Allowed mathematically, no evidence |
| Reversed entropy arrow | Probability \$\sim e^{-10^{35}}\$ plus perfect isolation | Allowed by the laws, unreachable |
| Flipped orientation | Signature change, or topology change leading to CTCs or singularities | Highly speculative |

What is established: the mathematics permits time loops, and clocks really do
tick at different rates across small distances. What is speculative:
everything that would let a city-sized region behave in the more dramatic
ways. The obstacles are not engineering details but deep constraints, and
they might be signs that a deeper principle protects causality.

## References

[^1]: K. Gödel, "An Example of a New Type of Cosmological Solutions of
    Einstein's Field Equations of Gravitation," *Rev. Mod. Phys.* **21**,
    447 (1949).

[^2]: F. J. Tipler, "Rotating cylinders and the possibility of global
    causality violation," *Phys. Rev. D* **9**, 2203 (1974).

[^3]: S. W. Hawking, "Chronology protection conjecture," *Phys. Rev. D*
    **46**, 603 (1992).

[^4]: M. S. Morris, K. S. Thorne and U. Yurtsever, "Wormholes, Time
    Machines, and the Weak Energy Condition," *Phys. Rev. Lett.* **61**,
    1446 (1988).

[^5]: L. H. Ford and T. A. Roman, "Quantum field theory constrains
    traversable wormhole geometries," *Phys. Rev. D* **53**, 5496 (1996).

[^6]: A. Ori, "A Class of Time-Machine Solutions with a Compact Vacuum
    Core," *Phys. Rev. Lett.* **95**, 021101 (2005).

[^7]: B. S. Kay, M. J. Radzikowski and R. M. Wald, "Quantum Field Theory on
    Spacetimes with a Compactly Generated Cauchy Horizon," *Commun. Math.
    Phys.* **183**, 533 (1997).

[^8]: F. Echeverria, G. Klinkhammer and K. S. Thorne, "Billiard balls in
    wormhole spacetimes with closed timelike curves: Classical theory,"
    *Phys. Rev. D* **44**, 1077 (1991).

[^9]: D. Deutsch, "Quantum mechanics near closed timelike lines,"
    *Phys. Rev. D* **44**, 3197 (1991).

[^10]: S. Lloyd et al., "Closed Timelike Curves via Postselection: Theory and
    Experimental Test of Consistency," *Phys. Rev. Lett.* **106**, 040403
    (2011).

[^11]: T. Bothwell et al., "Resolving the gravitational redshift across a
    millimetre-scale atomic sample," *Nature* **602**, 420 (2022).

[^12]: J. H. Christenson, J. W. Cronin, V. L. Fitch and R. Turlay, "Evidence
    for the 2π Decay of the K₂⁰ Meson," *Phys. Rev. Lett.* **13**, 138
    (1964).

[^13]: D. Z. Albert, *Time and Chance* (Harvard University Press, 2000).

[^14]: L. S. Schulman, *Time's Arrows and Quantum Measurement* (Cambridge
    University Press, 1997).

[^15]: J. B. Hartle and T. Hertog, "Arrows of time in the bouncing universes
    of the no-boundary quantum state," *Phys. Rev. D* **85**, 103524
    (2012).

[^16]: J. B. Hartle and S. W. Hawking, "Wave function of the Universe,"
    *Phys. Rev. D* **28**, 2960 (1983).

[^17]: R. P. Geroch, "Topology in general relativity," *J. Math. Phys.* **8**,
    782 (1967).

[^18]: S. W. Hawking and G. F. R. Ellis, *The Large Scale Structure of
    Space-Time* (Cambridge University Press, 1973).
