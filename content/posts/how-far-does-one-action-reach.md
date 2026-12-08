---
title: "How Far Does One Action Reach? Timelines, Chaos and Scrambling"
date: 2026-12-08
---

The previous post asked whether a small pocket of spacetime could loop
back on itself or run backwards. This post asks a milder, more answerable
question about the same theme: if one thing changes, how different does the
future become?

Imagine many "timelines": possible histories of some system. In one of them an
agent acts, and in another it doesn't. One can ask how fast the two histories
drift apart, whether they ever merge again, and how many distinguishable
futures exist. These are questions about *sensitivity to a perturbation*, and
physics has real tools for them. A set of small simulations, classical and
quantum, is used here, and the text reports what they show and where they
are weak.

## 1. What "timeline" means here

A timeline is a trajectory \$\tau = (s_0, s_1, s_2, \dots)\$ through a state
space. If the dynamics are stochastic, the set of timelines carries a
probability measure

$$
P(\tau) = \prod_t \pi(a_t \mid s_t)\; T(s_{t+1} \mid s_t, a_t),
$$

where \$T\$ is the world's transition rule and \$\pi\$ is an agent's choice
rule. "An action changes the future" then has a precise meaning: replace one
choice \$a_t\$ by another (Pearl's \$do(a_t)\$ intervention[^1]) and compare
the two trajectory distributions.

The simplest quantity is the distance \$d(t)\$ between two timelines that
differed by one small change at \$t = 0\$:

- \$d(t) \sim d_0\, e^{\lambda t}\$ with \$\lambda > 0\$: *chaotic*. Small
  changes grow, and prediction fails beyond a horizon of order \$1/\lambda\$.
- \$d(t) \to 0\$: *frozen* (or self-healing). The change is forgotten.
- Something in between, where changes spread but do not explode: *critical*.

A trick makes the comparison clean. Drive both timelines with the **same
noise**: the same random numbers, the same environment, differing only in the
one intervention. Then any difference that develops is caused by the
intervention, not by luck.

## 2. Classical timelines: damage spreading in Boolean networks

The standard laboratory for this is the random Boolean network of
Kauffman.[^2] There are \$N\$ binary nodes. Each node reads \$K\$ randomly
chosen nodes and applies a fixed random truth table, which outputs 1 with
probability \$p\$. Two copies of the same network start from states that
differ at one node, and the Hamming distance \$h(t)\$ between them is
tracked.
This is called *damage spreading*.[^3]

### The annealed prediction

If the wiring is re-randomized at each step (the annealed approximation), the
normalized distance \$h\$ obeys

$$
h_{t+1} = 2p(1-p)\left[\,1-(1-h_t)^K\,\right].
$$

A node differs only if at least one of its inputs differs, and then the
output differs with probability \$2p(1-p)\$. For small \$h\$ the slope is the
*sensitivity*

$$
s = 2Kp(1-p),
$$

so damage dies for \$s < 1\$, spreads for \$s > 1\$, and \$s = 1\$ is
critical.[^3]

### What the simulation shows

The runs use \$K = 3\$ and \$N = 4000\$, varying \$p\$ to scan \$s\$, with 60
runs per point.

- **Frozen** (\$s<1\$): the flip always dies.
- **Chaotic** (\$s>1\$): when damage survives it saturates at a fixed
  fraction of the network. The annealed map predicts the fraction. At
  \$K=3\$, \$p=0.5\$ the fixed point solves \$h^2 - 3h + 1 = 0\$, so
  \$h^* = (3-\sqrt{5})/2 \approx 0.382\$. The measured value is \$0.384\$. At
  \$s \approx 1.21\$ and \$1.29\$ the map predicts \$0.186\$ and \$0.244\$, and
  the measured values are \$0.187\$ and \$0.242\$.
- **Most single actions do nothing, even in the chaotic phase.** A single
  flipped node produces \$\approx\$ Poisson\$(s)\$ affected nodes in the next
  step, so it can go extinct immediately. The extinction probability \$q\$
  solves \$q = e^{-s(1-q)}\$ (branching-process theory[^4]). For \$s = 1.5\$
  that gives a survival probability of \$1-q \approx 0.58\$, and the measured
  values are \$0.57\$ to \$0.70\$ over the top three points (noisy at 60
  runs). For \$s \approx 1.21\$ the prediction is \$0.32\$ and the measured
  value is \$0.32\$.

So the picture of heavy-tailed reach is quantitative: a single action either
vanishes or changes a finite fraction of the system, and the probability of
each is set by one number, \$s\$.

The table compares measurement with the annealed predictions (the survival
probability from the branching-process equation above, and the damage
fraction from the fixed point of the map). Both are for \$K=3\$,
\$N=4000\$, 60 runs per row, so the survival column carries a statistical
error of roughly 0.06.

| \$s\$ | survival (measured) | survival (theory) | damage (measured) | damage (theory) |
|------|------|------|-------|-------|
| 1.50 | 0.57 | 0.58 | 0.384 | 0.382 |
| 1.48 | 0.70 | 0.57 | 0.368 | 0.368 |
| 1.41 | 0.53 | 0.52 | 0.320 | 0.324 |
| 1.35 | 0.47 | 0.47 | 0.287 | 0.289 |
| 1.29 | 0.47 | 0.41 | 0.242 | 0.243 |
| 1.21 | 0.32 | 0.33 | 0.187 | 0.186 |
| 1.12 | 0.15 | 0.21 | 0.105 | 0.114 |
| 1.02 | 0.08 | 0.04 | 0.042 | 0.023 |

The agreement is good away from the critical point. Very close to
\$s = 1\$ (the last row) the measured damage is larger than the theory, which
is expected because the damage there grows slowly and finite-time and
finite-size effects matter.

### The critical case

At \$K=2\$, \$p=0.5\$ (so \$s=1\$), 4000 avalanches were run in a network of
\$N = 10^4\$ and compared with a critical branching process with
Poisson\$(1)\$ offspring.

- **Mean-field regime.** The probability that damage is still alive at time
  \$t\$ tracks the branching process closely out to \$t \approx 30\$ and is
  close to \$2/t\$. The avalanche size distribution has log-binned slope
  \$-1.6\$ for the network and \$-1.5\$ for the branching process (theory
  \$-3/2\$). The duration slopes are \$-1.8\$ and \$-1.9\$ (theory \$-2\$).
  These slopes come from simple log-binned fits, not careful maximum
  likelihood, so treat the second digit loosely.
- **A plateau the branching process doesn't have.** After \$t \approx 30\$
  about 3.5% of runs *never die*, where the branching process keeps decaying.
  The quenched wiring creates a non-frozen core that damage can fall into and
  stay in. The size dependence was checked: the persistent fraction fell from
  0.076 (\$N=500\$) to 0.055, 0.037 and 0.035 (\$N=1500, 5000, 15000\$), and
  the damage size when alive grew from 26 to 324. A rough fit gives
  \$P \sim N^{-1/3}\$ and size \$\sim N^{0.7}\$, which is *consistent with*
  known results that the non-frozen part of a critical network scales as
  \$N^{2/3}\$.[^5] The last point is noisy, so the exponents should
  not be quoted as measured.

The lesson is that even in a classical system where the average behaviour is
mean-field, fixed structure can make some actions permanent while most are
forgotten.

## 3. A physical lattice with shared noise: the Ising model

A second classical system is the 2D Ising model with heat-bath (Glauber-type)
updates on an \$L = 48\$ lattice. Both timelines use the same random numbers
at each update, so they differ only in the initial spin flips. This is the
setting of the classic damage-spreading studies.[^6]

The result at this size and run length was simple: **damage always healed**,
for single flips and for flipping 2% or 20% of all spins, at every
temperature from \$T=1.5\$ to \$T=6\$ (6 runs per point, 400 sweeps). What
varies is the healing time. For 20% initial damage the mean healing time rose
from about 14 sweeps at \$T=1.5\$ to about 108 at the critical temperature
\$T_c \approx 2.27\$, peaked at about 227 near \$T=2.4\$, and fell to about 6 at
\$T=6\$. A forgotten difference takes longest to forget near the critical
point: critical slowing down. The peak is slightly above \$T_c\$, which may be
a finite-size shift.

| \$T\$ | 2% initial damage | 20% initial damage |
|-----|-------------|--------------|
| 1.5 | 2.5 | 13.5 |
| 2.0 | 5.2 | 25.3 |
| 2.2 | 18.0 | 57.5 |
| 2.269 | 24.2 | 107.8 |
| 2.4 | 51.5 | 227.0 |
| 2.6 | 26.2 | 129.2 |
| 3.0 | 17.0 | 36.0 |
| 4.0 | 9.0 | 10.8 |
| 6.0 | 4.7 | 6.0 |

Mean healing time in sweeps (6 runs per entry, \$L=48\$).

This does not show that damage can never persist in the infinite Ising
system. It only shows that nothing persisted at \$L=48\$ over these runs, and
that a larger lattice and longer runs would be needed to say more.

## 4. Quantum timelines: the distance cannot grow

Now the same question for qubits. A timeline is a state vector
\$|\psi(t)\rangle\$. Take two timelines that differ by a small rotation of one
qubit and then evolve under the *same* unitary circuit \$U\$:

$$
\left|\langle\psi_A|U^\dagger U|\psi_B\rangle\right|^2
= \left|\langle\psi_A|\psi_B\rangle\right|^2 .
$$

The fidelity is exactly constant. In the simulations (brickwork circuits of
\$N=14\$ qubits) it stayed at \$0.848\$ for 24 layers in all three circuit
types. There is no Lyapunov divergence in Hilbert space.

So where is the butterfly effect? It is in what *local* measurements can see.
After a few layers the difference between the two states is no longer visible
in any single-qubit observable, because it has moved into many-body
correlations. That is **scrambling**. In the Haar-random circuit the
single-site expectation \$\langle Z_i\rangle\$ differs between the timelines
only near the perturbed qubit and only for a few layers, then drops toward
zero.

### The OTOC

The standard probe of scrambling is the out-of-time-order correlator,[^7]

$$
C(t) = \frac{1}{2}\left(1 - \frac{1}{2^N}\,
\mathrm{Re}\,\mathrm{Tr}\,[\,W(t)\,V\,W(t)\,V\,]\right),
$$

with \$W(t)\$ a Heisenberg-evolved operator and \$V\$ a fixed one. For Pauli
operators it equals 1 when they anticommute and 0 when they commute. If
\$W(t) = U^\dagger Z_0 U\$ has grown to cover site \$j\$, then \$V = X_j\$ can
detect it. For a fully scrambled operator, \$C\$ saturates at \$1/2\$.

It was computed exactly for \$N=9\$ qubits with three circuit types: Haar-random
gates, a fixed generic gate, and a fixed free-fermion (XX) gate. The Haar
circuit rises at the front and saturates at \$0.5\$. The other two show a
sharp pulse at the front and then fall. The free-fermion one revives around
layer 13, presumably the front reflecting from the far end of the chain.
That explanation was not verified, and the generic gate was picked by hand
without testing that it is ergodic.

## 5. Monte Carlo for the quantum butterfly velocity

Exact simulation is limited to about ten qubits. But for random two-qubit
gates the *average* OTOC reduces to a classical stochastic process that can be
simulated on very long chains.[^8]

Write \$W(t)\$ as a sum of Pauli strings and track only which sites are
non-identity. A random two-qubit Clifford (or Haar) gate sends any non-identity
pair to a uniformly random one of the 15 non-identity two-qubit Paulis, since
the Clifford group reproduces Haar averages at this order.[^9] Of those 15,
\$12\$ have a non-identity right site, so the right edge of the operator moves
right with probability \$4/5\$ and left with probability \$1/5\$ per layer.
That gives

$$
v_B = \frac{q^2-1}{q^2+1} = \frac{3}{5}
\qquad (q = 2),
$$

and the front broadens diffusively with variance \$(1-v_B^2)\,t = 0.64\,t\$.

Simulating this process directly gives:

- On a chain of \$800\$ sites with 4000 runs, the fitted front speed is
  \$0.600\$ and the variance grows as \$0.68\,t\$ (theory \$0.64\,t\$).
- Compared with the exact Haar OTOC on 8 qubits (16 random circuits), the
  Monte Carlo agrees to within \$0.06\$ at worst and \$0.007\$ on average, over
  all sites and layers.

One caution from doing this. The first comparison seemed to fail, because the
exact result was constant over pairs of layers while the Monte Carlo
alternated. The cause was ordering: in \$U^\dagger Z U\$ the *last* layer acts
on \$W\$ first, and the *first* layer sits next to \$V\$. Once the Monte Carlo
used the same ordering the discrepancy disappeared. The physics was right
from the start and the bookkeeping was wrong, and this was only detectable
because the exact calculation was available to check against.

For one site (site 5 of the 8-qubit chain, with \$W\$ starting at site 0)
the two agree layer by layer:

| layer | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|-------|---|---|---|---|---|----|----|----|----|----|
| exact | 0.22 | 0.22 | 0.37 | 0.37 | 0.43 | 0.43 | 0.46 | 0.46 | 0.48 | 0.48 |
| Monte Carlo | 0.22 | 0.22 | 0.35 | 0.35 | 0.42 | 0.42 | 0.46 | 0.46 | 0.48 | 0.48 |

The exact values repeat in pairs of layers, and the Monte Carlo reproduces
this once the ordering is fixed.

## 6. Measurements make timelines branch

Unitary evolution never separates two timelines. Measurement can, because
different outcomes are different histories. This can be tested with *coupled*
trajectories.

**Setup.** Brickwork Haar circuit of \$N\$ qubits. After each layer, every
qubit is measured in the \$Z\$ basis with probability \$p\$. The two timelines
get the same circuit, the same set of measured qubits, and the same uniform
random number \$u\$ per measurement: both choose outcome 0 if
\$u < p_0\$, using their own \$p_0\$. A single trajectory first runs \$2N\$
layers to reach a typical state, then timeline B gets a small rotation
\$R_x(0.6)\$ on the middle qubit (initial infidelity \$\approx 0.087\$).

**Results** (\$N = 8, 10, 12\$; 60 samples per point; 24 layers):

- At \$p=0\$ the infidelity stays at 0.087, as it must.
- For \$p\approx 0.1\$ to \$0.3\$ the mean infidelity grows to about
  \$0.35\$ to \$0.4\$ at \$N=12\$ (standard errors about 0.03 to 0.07). The
  perturbation is *amplified*: slightly different probabilities lead to
  different outcomes, which drive the two states apart.
- For \$p=0.5\$ the infidelity rises briefly and then decays, ending near
  0.1, and for \$p=0.8\$ it is zero. When almost everything is measured, both
  timelines collapse onto the same product state and the difference is
  erased.
- The Shannon entropy of the measurement record, computed as the average of
  \$-\log_2\$ of the probability of each sampled outcome, is about 0.98 bits
  per measurement at \$p=0.03\$ and falls to about 0.75 at \$p=0.8\$.

The full numbers (mean infidelity at layer 24 with its standard error, and
bits of record entropy per measurement) are:

| \$p\$ | \$N=8\$ | \$N=10\$ | \$N=12\$ | bits/meas. (\$N=12\$) |
|-----|----------|----------|----------|------|
| 0.00 | 0.087 | 0.087 | 0.087 | - |
| 0.03 | 0.111 ± 0.021 | 0.129 ± 0.026 | 0.176 ± 0.035 | 0.99 |
| 0.07 | 0.297 ± 0.051 | 0.171 ± 0.036 | 0.144 ± 0.033 | 0.96 |
| 0.12 | 0.347 ± 0.054 | 0.361 ± 0.057 | 0.391 ± 0.057 | 0.95 |
| 0.20 | 0.243 ± 0.052 | 0.304 ± 0.054 | 0.379 ± 0.057 | 0.92 |
| 0.30 | 0.236 ± 0.050 | 0.318 ± 0.057 | 0.394 ± 0.058 | 0.87 |
| 0.50 | 0.066 ± 0.032 | 0.040 ± 0.023 | 0.095 ± 0.035 | 0.81 |
| 0.80 | 0.000 | 0.000 | 0.000 | 0.75 |

The peak height grows with \$N\$ over the range \$p \approx 0.12\$ to \$0.3\$
(0.35 to 0.39 at \$p=0.12\$, 0.24 to 0.39 at \$p=0.3\$), but the error bars
are comparable to the differences, and the low-\$p\$ points are not
monotonic in \$N\$.

So there is a window in which measurement *amplifies* a small action, and a
window where it *erases* it. This is the regime where measurement-induced
entanglement transitions are studied in related models.[^10] Whether the
maximum here is connected to such a transition has not been tested, and
\$N \le 12\$ with 60 samples is far too small to locate a critical point. What
can be said is that the effect exists and has the non-monotonic shape.

## 7. What this says about "timelines"

Putting the results together:

1. **Reach is a distribution, not a number.** In the classical networks one
   action either dies almost immediately or reaches a finite fraction of the
   system. Averages hide this.
2. **The control parameter is the sensitivity.** A single number, \$s\$ in
   the Boolean network, decided the phase, the survival probability and the
   final damage, and the annealed theory predicted these well away from
   the critical point.
3. **Forgetting has a time scale that diverges near criticality.** The Ising
   healing time peaked near \$T_c\$.
4. **In quantum mechanics the question splits in two.** The global distance
   between timelines is frozen by unitarity, while the *accessible* distance
   changes as information is scrambled into correlations. The butterfly
   velocity \$v_B = 3/5\$ for random two-qubit gates is a statement about how
   fast that happens.
5. **Observation changes the answer.** Measurements can both amplify and
   erase differences, depending on how often they happen.

This also connects back to the previous post. If a closed timelike curve
existed, the timelines through it would have to be self-consistent, which
Deutsch's model enforces as a fixed point of the evolution.[^11] The question
of how far a perturbation reaches becomes the question of which fixed points
exist.

## 8. Limitations and next steps

- All system sizes are small. Quantum runs use \$N \le 14\$ and 3 to 60
  random circuits per point, the Ising run is a single size with 6 runs per
  temperature, and the critical-network exponents come from log-binned fits.
- The measurement result is qualitative. A proper study would use more
  samples, larger \$N\$, and a finite-size scaling collapse.
- The Ising result is negative at \$L=48\$, so larger lattices are needed to
  say anything about a damage-spreading temperature.
- The Monte Carlo operator-spreading model is exact only for the averaged
  OTOC of random gates, not for any specific circuit.

Next steps that would make this a result rather than an exploration: finite
size scaling for the measurement problem, a maximum-likelihood fit of the
avalanche exponents, and a proper study of how the persistent fraction in
critical Boolean networks scales with \$N\$.

All code is in the accompanying files (Python with NumPy and SciPy).

## References

[^1]: J. Pearl, *Causality: Models, Reasoning, and Inference*, 2nd ed.
    (Cambridge University Press, 2009).

[^2]: S. A. Kauffman, "Metabolic stability and epigenesis in randomly
    constructed genetic nets," *J. Theor. Biol.* **22**, 437 (1969).

[^3]: B. Derrida and G. Weisbuch, "Evolution of overlaps between
    configurations in random Boolean networks," *J. Physique* **47**, 1297
    (1986). See also B. Derrida and Y. Pomeau, "Random networks of automata:
    a simple annealed approximation," *Europhys. Lett.* **1**, 45 (1986).

[^4]: T. E. Harris, *The Theory of Branching Processes* (Springer, 1963).

[^5]: H. Flyvbjerg, "Order parameters for networks of automata,"
    *J. Phys. A* **21**, L955 (1988). See also U. Bastolla and G. Parisi,
    "The modular structure of Kauffman networks," *Physica D* **115**, 219
    (1998).

[^6]: H. E. Stanley, D. Stauffer, J. Kertész and H. J. Herrmann, "Dynamics of
    spreading phenomena in two-dimensional Ising models," *Phys. Rev. Lett.*
    **59**, 2326 (1987).

[^7]: A. I. Larkin and Yu. N. Ovchinnikov, "Quasiclassical method in the
    theory of superconductivity," *Sov. Phys. JETP* **28**, 1200 (1969);
    S. H. Shenker and D. Stanford, "Black holes and the butterfly effect,"
    *J. High Energy Phys.* **03**, 067 (2014).

[^8]: A. Nahum, S. Vijay and J. Haah, "Operator spreading in random unitary
    circuits," *Phys. Rev. X* **8**, 021014 (2018); C. W. von Keyserlingk,
    T. Rakovszky, F. Pollmann and S. L. Sondhi, "Operator hydrodynamics,
    OTOCs, and entanglement growth in systems without conservation laws,"
    *Phys. Rev. X* **8**, 021013 (2018).

[^9]: C. Dankert, R. Cleve, J. Emerson and E. Livine, "Exact and approximate
    unitary 2-designs and their application to fidelity estimation,"
    *Phys. Rev. A* **80**, 012304 (2009).

[^10]: B. Skinner, J. Ruhman and A. Nahum, "Measurement-induced phase
    transitions in the dynamics of entanglement," *Phys. Rev. X* **9**, 031009
    (2019); Y. Li, X. Chen and M. P. A. Fisher, "Quantum Zeno effect and the
    many-body entanglement transition," *Phys. Rev. B* **98**, 205136 (2018).

[^11]: D. Deutsch, "Quantum mechanics near closed timelike lines,"
    *Phys. Rev. D* **44**, 3197 (1991).
