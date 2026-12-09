---
title: "From AdS to dS Through the Observer"
date: 2026-12-09T00:06:00
---

Is there a map from anti-de Sitter space to de Sitter space that matters for
observables? A continuous one, in the sense of a family of observer algebras
connecting the two, does not exist in the settings examined here. A discrete
one does, and it is more informative: it flips the sign of the observer's
energy in the trace. This post works out what happens to the observer under
these maps. It computes the horizon thermodynamics of Schwarzschild-(A)dS
across \$\Lambda=0\$, the exact trace normalization of an observer algebra
with a massive observer, and a two-dimensional JT laboratory, and then asks
what any of this can say about the cosmological constant.

The short version: there is no continuous family of type II\$_1\$ observer
algebras through \$\Lambda=0\$. What is continuous is the thermodynamics of a
black-hole horizon. What jumps is whether the observer sits behind a horizon
at all, and with it whether the trace of the identity is finite. The discrete
map between the two sides is a sign flip of the observer energy. As for the
cosmological constant, the framework explains why \$\Lambda>0\$ is singled out
and why it is pushed toward zero, but it does not select its size. An initial
conjecture, that the sign of the entropy slope flips smoothly, is refuted
below, and what replaces it is more specific.

The central idea of this post is:

> **The observer is what is not continuous between AdS and dS. In AdS the
> inertial observer has no horizon and the clock lives at the boundary. In dS
> the inertial observer necessarily has a horizon, and its algebra has a
> finite trace. At \$\Lambda=0\$ the horizon runs off to infinity, and the
> trace of the identity diverges. The map between the two sides is not a
> continuation of \$\Lambda\$ but a flip of the sign of the energy in the
> trace, and what it can say about the cosmological constant is its sign, not
> its size.**

The computations are thermodynamic or classical (dilaton gravity), done with
small scripts, and the algebraic statements are inferred from them, not
derived. The trace formulas for the dS observer and the AdS black hole were
checked against the original constructions [^4][^11]. Claims that are
conjectures are marked (C). A systematic literature check has not been done,
so some of this may already be known.

## 1. Several meanings of "map"

The phrase can mean different things, and they have different answers.

**Geometry.** Einstein's equations are analytic in \$\Lambda\$. Sending the
AdS radius to an imaginary value turns hyperbolic space into a sphere, and
this is the sense in which the Euclidean AdS partition function continues to
the dS sphere partition function. It maps saddles, not Hilbert spaces or
algebras, and it has to pass through \$\Lambda=0\$, where the dS horizon
entropy \$3\pi/(G\Lambda)\$ diverges.

**Cutoff flows.** The closest thing to an actual interpolation in the
literature is the \$T\bar T+\Lambda_2\$ flow. Gorbenko, Silverstein and
Torroba deform a two-dimensional CFT by \$T\bar T\$ together with a
two-dimensional cosmological constant, and the trajectory builds up a patch
of dS\$_3\$ instead of cutoff AdS\$_3\$ [^1]. A later paper on AdS\$_2\$ to
dS\$_2\$ describes a family in which a flow in a parameter \$\eta\$ from
\$+1\$ to \$-1\$ takes the bulk from \$\Lambda<0\$ to \$\Lambda>0\$,
smoothly joining an AdS patch to a dS patch that contains the cosmological
horizon [^2]. A reported signature of the transition is a change of sign of
the boundary heat capacity [^2]. The caveat is that the dual lives on a
finite-radius timelike boundary. This is a flow of a cutoff theory, not a map
between the full dual descriptions. It is also, notably, a boundary at finite
position, that is, a finite clock.

**Algebras.** A third meaning is a family of observer algebras indexed by a
parameter. Kolchmeyer and Liu show that dS observers with finite mass have
algebras that fail to commute and are type I non-factors, which become
commuting type II\$_1\$ factors in the infinite-mass limit [^3]. On the AdS
side the single-trace algebra at large \$N\$ is type III\$_1\$ above the
Hawking-Page temperature and type I below it [^3]. So algebra type already
changes as a control parameter is tuned, and a continuous map between algebras
can at best be a family in which the type jumps at special points.

**Discrete relations.** Other relations are discrete: continuation of the
radius to an imaginary value, brane-slicing dualities, and proposals relating
double-scaled SYK to the dS static patch. These are not examined here. The
discrete relation that is examined, in section 5, acts on the trace of the
observer algebra itself.

## 2. What the observer is in each case

An earlier post argued that the observer is what separates AdS from dS: in
AdS the boundary supplies a clock for free, and in dS the observer has to be
written into the theory, at which point the static-patch algebra becomes
type II and entropy appears [^4][^5][^6]. That is a statement about the
algebra. There is a simpler statement about the geometry.

Take the family of two-dimensional metrics

$$
ds^2 = -f(r)\,dt^2 + \frac{dr^2}{f(r)}, \qquad f(r) = 1 - \kappa r^2,
$$

with \$\kappa>0\$ for dS\$_2\$, \$\kappa=0\$ for flat space and \$\kappa<0\$ for
global AdS\$_2\$. The inertial observer at \$r=0\$ follows \$\partial_t\$.

- For \$\kappa>0\$, \$f\$ vanishes at \$r=\pm 1/\sqrt\kappa\$. The inertial
  observer's flow has horizons, with temperature \$T=\sqrt\kappa/2\pi\$.
- For \$\kappa<0\$, \$f=1+|\kappa|r^2\$ never vanishes. The inertial observer
  has no horizon. A horizon appears only for the boost flow, which describes
  an accelerated (Rindler-AdS) observer.
- For \$\kappa\to0\$ the horizons recede to \$r_h=1/\sqrt\kappa\to\infty\$ and
  the temperature goes to zero.

So the observer changes in what it is bound to. In dS the clock and the
horizon are tied together. In AdS they come apart, and the clock is pushed to
the boundary. In the language of the earlier post, this is the sense in which
the boundary is an ideal observer: a limit, not a feature of the theory (C).
This remains a conjecture because no finite-clock correction to a
boundary-dressed AdS algebra has been computed.

## 3. Horizon thermodynamics across \$\Lambda=0\$

Consider the four-dimensional Schwarzschild-(A)dS metric with \$G=1\$,

$$
f(r) = 1 - \frac{2M}{r} - \frac{\Lambda r^2}{3}.
$$

At a horizon \$r_h\$,

$$
S = \pi r_h^2, \qquad
M(r_h) = \frac{r_h}{2}\Big(1 - \frac{\Lambda r_h^2}{3}\Big), \qquad
T(r_h) = \frac{1-\Lambda r_h^2}{4\pi r_h},
$$

and the first law gives \$dS/dM = 1/T\$, where \$T\$ is signed: positive for a
black-hole horizon and negative for a cosmological horizon (in magnitude
\$|T|\$ is the usual temperature).

A natural conjecture is that the sign of \$dS/dM\$ for the observer's horizon
flips smoothly as \$\Lambda\$ passes through zero. It is false. Here are the
numbers at fixed \$M=1\$, where the Nariai value is
\$\Lambda_N = 1/9M^2 = 0.111\$:

| \$\Lambda\$ | black-hole horizon \$dS/dM\$ | cosmological horizon \$dS/dM\$ |
| ----------- | ---------------------------- | ------------------------------ |
| \$-0.10\$   | \$+17.1\$                    | none                           |
| \$-0.001\$  | \$+25.0\$                    | none                           |
| \$10^{-9}\$ | \$+25.13\ (=8\pi)\$          | \$-3.4\times10^{5}\$           |
| \$+0.001\$  | \$+25.3\$                    | \$-358\$                       |
| \$+0.01\$   | \$+26.6\$                    | \$-125\$                       |
| \$+0.10\$   | \$+93\$                      | \$-120\$                       |

The black-hole horizon is smooth across \$\Lambda=0\$, with a positive slope
that approaches \$8\pi M\$ from both sides. The cosmological horizon exists
only for \$\Lambda>0\$. It enters from infinity, with
\$r_c\simeq\sqrt{3/\Lambda}\$ and \$\beta_c\simeq 2\pi R\$ diverging as
\$\Lambda\to0^{+}\$. There is no single quantity whose derivative passes
through zero. The sign that matters for a dS observer, \$dS/dM<0\$, belongs
to a horizon that has no continuation to \$\Lambda\le0\$.

The heat capacity does change sign, but in a different place. For the dS
cosmological horizon \$C=dM/dT\$ is negative throughout, from zero at Nariai
to \$-3\pi\$ for empty dS in units \$\Lambda=1\$. For the AdS black hole the
temperature has a minimum at \$r_h=\ell/\sqrt3\$ (with
\$T_{\min}=\sqrt3/2\pi\ell\$), so \$C\$ is negative for small holes and
positive for large ones. This is the same kind of sign change reported in the
\$T\bar T\$ flow literature [^2].

One limitation of this setup: in Schwarzschild-dS the mass at the center is
the observer itself, so the model is faithful only for observers too light to
have a horizon of their own. For small observers in AdS there is no horizon at
all, which is the point of section 2.

## 4. The trace normalization

In the construction of Chandrasekaran, Longo, Penington and Witten (CLPW) [^4]
the observer algebra has a trace whose normalization is a weight over the
clock energy \$q\ge0\$. At linear order in the observer's energy \$E\$ this
weight is exactly \$e^{S}\$ of the horizon: CLPW show that an object of energy
\$E\$ at the center reduces the horizon entropy by \$\beta_{\rm dS}E\$, and
the trace weight is \$e^{-\beta_{\rm dS}E}\$ [^4]. Beyond linear order, taking
the weight to be \$e^{S_c(M)}\$ is an extrapolation (C). For the cosmological
horizon it gives

$$
\mathrm{Tr}(1) = \int_0^{M_N} dM\, e^{S_c(M)}
= e^{S_{\rm dS}} \int_{1/\sqrt\Lambda}^{R} dr\,
\tfrac12(\Lambda r^2-1)\, e^{\pi(r^2-R^2)},
\qquad R=\sqrt{3/\Lambda},
$$

where the change of variables from \$M\$ to \$r_c\$ uses the exact mass
formula, so that the Nariai bound \$M\le M_N\$ is built in. To leading order,
\$S_c(M) = S_{\rm dS} - 2\pi R\,M\$, and

$$
\mathrm{Tr}(1) \simeq \frac{e^{S_{\rm dS}}}{2\pi R}.
$$

Numerically, the ratio of the exact integral to \$1/2\pi R\$ is

| \$R\$ | exact \$\times\,2\pi R\$ |
| ----- | ------------------------ |
| 2     | 0.9147                   |
| 5     | 0.9871                   |
| 10    | 0.9968                   |
| 30    | 0.99965                  |

so the correction is \$1 - c/R^2\$ with \$c\simeq0.32\$, close to
\$1/\pi\$ (a numerical fit, not derived).

Three consequences follow, all inside this thermodynamic model.

1. For every \$\Lambda>0\$, \$\mathrm{Tr}(1)\$ is finite, which is the type
   II\$_1\$ case.
2. As \$\Lambda\to0^{+}\$, \$\mathrm{Tr}(1)\sim e^{3\pi/(G\Lambda)}\$ diverges
   as an essential singularity. The maximum-entropy state disappears.
3. For \$\Lambda\le0\$ the weight of the black-hole horizon grows as
   \$e^{\pi r_h^2}\$ (AdS) or \$e^{4\pi M^2}\$ (flat space), and the integral
   diverges, provided the observer's energy is unbounded. With a cutoff
   \$r_{\max}\$ the base-10 logarithm of the AdS integral grows from about 5
   to 49 as \$r_{\max}\$ goes from 2 to 6, in units \$\ell=1\$. This is the
   type II\$_\infty\$ case.

So within this model the transition is a point transition at \$\Lambda=0\$:
II\$_1\$ for \$\Lambda>0\$ and II\$_\infty\$ for \$\Lambda\le0\$ (C). The type
assignments are inferred from the trace and not derived from an algebra. The
result fits what the update post found: the observer algebra does not depend
on \$\Lambda\$, and \$\Lambda\$ enters only through the trace normalization
and the state [^7].

## 5. A discrete map: the sign of the observer's energy

The trace of the crossed-product algebra has the same form on both sides, and
this is where a precise map between AdS and dS can be stated. For the dS
observer algebra, CLPW give [^4]

$$
\mathrm{Tr}\,\hat a = \int_{-\infty}^{\infty} \beta_{\rm dS}\,dx\;
e^{\beta_{\rm dS}x}\,\langle\Psi_{\rm dS}|\,a(x)\,|\Psi_{\rm dS}\rangle,
\qquad x=-q,
$$

where \$q\$ is the observer's energy. Imposing \$q\ge0\$ restricts the
integral to \$x\le0\$, and the trace of the identity is

$$
\mathrm{Tr}(1) = \int_{-\infty}^{0}\beta_{\rm dS}\,dx\,e^{\beta_{\rm dS}x} = 1,
$$

which is type II\$_1\$. For the black hole, the trace has the same form, as
CLPW note in a footnote, with \$\beta\$ the Hawking inverse temperature
[^4][^11]. The constraint is the same as in dS with the observer energy
replaced by minus the subtracted ADM energy [^4], so the variable \$x\$ is
\$+h_R\$ instead of \$-q\$. In the semiclassical limit \$h_R\$ can take any
real value, the integral \$\int dx\,e^{\beta x}\$ diverges, and the algebra is
type II\$_\infty\$.

So the discrete map between the two cases is

$$
x=-q \quad\longleftrightarrow\quad x=+h_R,
\qquad
e^{-\beta q}\ (\text{suppression}) \quad\longleftrightarrow\quad
e^{+\beta h}\ (\text{growth}),
$$

a flip of the sign of the energy. It is the same statement as the sign of
\$dS/dM\$ in section 3, now at the level of the trace.

The sign alone does not decide the type, however. The range does. CLPW remark
that the black-hole analog of the positivity of the observer energy in dS
would be a finite upper bound on the subtracted ADM energies [^4], which would
make the trace finite. Conversely, a dS observer whose energy is not bounded
below gives type II\$_\infty\$ [^4]. This sharpens the earlier picture: what
distinguishes the two sides is a combination of the sign of the weight and
whether the observer's energy range is bounded in the direction in which the
weight grows.

**A massive observer.** CLPW note that giving the observer a mass \$m\gg
T_{\rm dS}\$ replaces \$q\ge0\$ by \$q\ge m\$, and the algebra is still
type II\$_1\$ [^4]. The same integral then gives

$$
\mathrm{Tr}(1) = \int_{m}^{\infty}\beta_{\rm dS}\,dq\,e^{-\beta_{\rm dS}q}
= e^{-\beta_{\rm dS}\,m},
$$

relative to the \$m=0\$ normalization. This is the Boltzmann cost of having an
observer of mass \$m\$ in the maximum-entropy state. Beyond linear order, the
exact Schwarzschild-dS mass formula gives

$$
S_c(M) = S_{\rm dS} - \beta M - 2\pi G M^2 + O(M^3/R),
$$

so the linear formula is accurate for \$Gm^2\ll1\$ and the leading correction
is a \$\Lambda\$-independent factor \$e^{-2\pi G m^2}\$. Numerically, with
\$G=1\$, the ratio of the exact integral
\$\int_m^{M_N}dM\,e^{S_c(M)-S_{\rm dS}}\$ to the linear result
\$e^{-\beta m}/\beta\$ is

| \$R\$ | \$m\$ | \$m/M_N\$ | exact / linear |
| ----- | ----- | --------- | -------------- |
| 20    | 0.2   | 0.052     | 0.756          |
| 20    | 0.5   | 0.130     | 0.177          |
| 10    | 0.2   | 0.104     | 0.733          |
| 5     | 0.2   | 0.208     | 0.680          |

in agreement with \$e^{-2\pi G m^2}\$ up to cubic corrections.

## 6. A two-dimensional laboratory

JT gravity with curvature \$R=2\kappa\$ allows the same exercise to be done
exactly, because the metric does not backreact. The dilaton equation is

$$
\nabla_\mu\nabla_\nu\phi - g_{\mu\nu}\Box\phi - \kappa\, g_{\mu\nu}\phi
= -T_{\mu\nu}.
$$

On the metric of section 2, a symbolic computation shows that the only static
solution without a source is \$\phi = c\,r\$, for every \$\kappa\$. A constant
dilaton fails, and so does \$\phi=\sqrt f\$.

**dS\$_2\$ with a clock.** Put a clock of mass \$m\$ at \$r=0\$. It makes
\$\phi'\$ jump by \$-m\$, so that \$\phi=c_+r\$ for \$r>0\$ and
\$\phi=c_-r\$ for \$r<0\$, with \$c_+-c_-=-m\$. The source normalization is
chosen so that the first law holds, so the content of the check below is that
the geometry's own \$\beta\$ comes out right. The two horizon points at
\$r=\pm1/\sqrt\kappa\$ have dilaton values \$c_+/\sqrt\kappa\$ and
\$-c_-/\sqrt\kappa\$, and the total horizon entropy
\$S=2S_0+2\pi(\phi_R+\phi_L)\$ changes by

$$
\Delta S = -\frac{2\pi m}{\sqrt\kappa} = -\beta\, m,
\qquad \beta=\frac{2\pi}{\sqrt\kappa}.
$$

This was checked numerically for \$\kappa=1,\,0.25,\,0.01\$. Because there is
no backreaction, the relation is exactly linear, and the trace is exactly

$$
\mathrm{Tr}(1) = e^{2S_0}\int_0^\infty dm\, e^{-\beta m}
= e^{2S_0}\,\frac{\sqrt\kappa}{2\pi},
$$

with none of the Nariai correction of section 4. This was verified down to
\$\kappa=10^{-4}\$.

**AdS\$_2\$ boundary.** The standard Schwarzian density of states is
\$\rho(E)\propto e^{S_0}\sinh\!\big(2\pi\sqrt{2\phi_r E}\big)\$, and its
integral diverges, so \$\mathrm{Tr}(1)=\infty\$. For AdS black holes in
general the type II\$_\infty\$ algebra is the crossed-product result of
Witten [^11]. For JT gravity with matter the corresponding statement is in
[^8], though that comparison has not been rechecked against the paper. The AdS
side here uses the boundary Schwarzian clock. A bulk clock in global AdS\$_2\$
has no static solution with positive boundary dilaton, so the two sides are
not yet a like-for-like comparison, and this is the first open problem
(section 10).

**What differs from four dimensions.** In dS\$_2\$ the horizon entropy of the
empty patch is \$2S_0\$, independent of \$\kappa\$. So \$\mathrm{Tr}(1)\$ goes
to zero as \$\kappa\to0^{+}\$ at fixed \$S_0\$, and the divergence of section 4
does not appear. In JT, \$\Lambda\$ enters only through \$S_0\$, which is a
topological coupling and an input [^9][^10]. Embedding JT as the near-Nariai
limit of Schwarzschild-dS\$_4\$ gives \$S_0\simeq\pi/(G\Lambda)\$ (a heuristic
identification), and the four-dimensional divergence returns, but only
because it was put in by hand. In terms of the three trace conventions of the
update post [^7], convention (c) gives a weight \$e^{2S_0}\$ with no
\$\kappa\$ dependence, and convention (a), with \$S_0\$ fixed, weights sectors
by \$\sqrt\kappa\$ and so favors larger \$\kappa\$.

This is the useful lesson of the laboratory. The II\$_1\$ to II\$_\infty\$
transition at \$\Lambda=0\$ is controlled by the area law. In four dimensions
the dependence of the horizon entropy on the curvature radius is derived. In
two dimensions it is an input.

## 7. What this says about the cosmological constant

The observer-algebra framework can be asked a pointed question: if the weight
on \$\Lambda\$ is the trace of the identity of the observer algebra, does the
presence of a physical observer change which \$\Lambda\$ is preferred? In
convention (c) of the update post [^7] the unnormalized weight is the number of
microstates with the observer present, which by section 5 is

$$
W(\Lambda;m) \;\propto\; \frac{1}{\beta}\,
\exp\!\Big(\frac{\pi R^2}{G} - 2\pi R\,m - 2\pi G m^2\Big),
\qquad R=\sqrt{3/\Lambda}.
$$

The \$R\$-dependence has no stationary point in the allowed range:

$$
\frac{\partial \ln W}{\partial R} = 2\pi\Big(\frac{R}{G}-m\Big) > 0
\quad\text{for}\quad R\ge 3\sqrt3\,Gm,
$$

where the lower limit is the Nariai bound \$M_N\ge m\$, that is,
\$\Lambda\le 1/(9G^2m^2)\$. The weight therefore still increases without bound
as \$\Lambda\to0^{+}\$. The observer factor does not select a value of
\$\Lambda\$. It only imposes the Nariai bound as a hard cutoff, which says
that an observer cannot be heavier than the black hole that fills its horizon.

**Sizes.** With \$\Lambda_{\rm obs}\simeq1.1\times10^{-52}\,\mathrm{m}^{-2}\$
one finds \$R_{\rm dS}\simeq1.6\times10^{26}\,\mathrm{m}\$ and
\$S_{\rm dS}\simeq3.3\times10^{122}\$. The relative size of the observer term
compared with the area term is \$\beta m/S_{\rm dS}=2Gm/R\$:

| observer                | \$m/m_P\$             | \$\beta m\$            | \$\beta m/S_{\rm dS}\$ | \$\Lambda_{\max}/\Lambda_{\rm obs}\$ |
| ----------------------- | --------------------- | ---------------------- | ---------------------- | ------------------------------------ |
| human, 60 kg            | \$2.8\times10^{9}\$   | \$1.8\times10^{71}\$   | \$5\times10^{-52}\$    | \$5\times10^{101}\$                  |
| the Sun                 | \$9.1\times10^{37}\$  | \$5.9\times10^{99}\$   | \$2\times10^{-23}\$    | \$5\times10^{44}\$                   |
| Local Group, \$10^{13}M_\odot\$ | \$9.1\times10^{50}\$ | \$5.9\times10^{112}\$ | \$2\times10^{-10}\$ | \$5\times10^{18}\$                  |
| horizon mass \$R/2G\$   | \$5.1\times10^{60}\$  | \$3.3\times10^{122}\$  | \$1\$                  | \$0.15\$                             |

Here \$\Lambda_{\max}=1/(9G^2m^2)\$ is the Nariai bound. Three things stand
out.

1. For any realistic observer the correction to the area term is tiny, down
   to \$10^{-52}\$ for a human and still \$10^{-10}\$ for the Local Group.
2. The Nariai bound is many orders of magnitude above the observed value and
   reaches it only for an observer of about 0.4 times the horizon mass
   \$R/2G\$ (since \$M_N=R/3\sqrt3\,G\$). That is a statement that the observer
   fits inside the patch, and it carries no information about \$\Lambda\$.
3. The preference for small \$\Lambda\$ is not weakened: halving \$\Lambda\$
   doubles \$S_{\rm dS}\$ and multiplies the weight by
   \$e^{S_{\rm dS}}\sim e^{3\times10^{122}}\$.

**What it can help with.**

- **The sign of \$\Lambda\$.** \$\mathrm{Tr}(1)\$ is finite only for
  \$\Lambda>0\$. If observers must have positive energy and normalizable
  states, the observer-algebra framework applies in dS and singles out
  \$\Lambda>0\$ (C). This is not a veto on AdS, which has its boundary
  description, but it says why the observer picture is naturally a
  \$\Lambda>0\$ picture.
- **The tendency toward small \$\Lambda\$.** The weight is the Baum-Hawking
  weight times a mild factor, which puts the preference for small \$\Lambda\$
  on an algebraic footing [^7].
- **Where \$\Lambda\$ lives.** Since the algebra is \$\Lambda\$-independent,
  \$\Lambda\$ is a statement about the trace normalization and the state, not
  about the dynamics. This reframes the problem without solving it.

**What it cannot help with.**

- **The magnitude.** The weight rises toward \$\Lambda\to0^{+}\$ and is not
  normalizable there, as in the original Baum-Hawking argument. Anthropic
  considerations bound \$\Lambda\$ from above, not from below, so nothing here
  selects \$10^{-122}\$ over a smaller value. Whether the existence of the
  observer can act as a selection principle is the subject of an earlier post
  [^12], and the computation above shows that the clock alone does not do it.
- **The original problem.** Why the vacuum energy does not gravitate at the
  Planck scale is untouched. \$\Lambda_{\rm eff}=\Lambda_{\rm bare}+\cdots\$
  still enters only as a number in the normalization.
- **The JT laboratory.** There \$\Lambda\$ enters through \$S_0\$ by hand, so
  JT cannot test any of this.

## 8. What this does and does not claim

It does not claim a continuous family of algebras from AdS to dS. It claims
the opposite for the specific sense considered here: through \$\Lambda=0\$ the
cosmological horizon goes to infinity and the observer's trace diverges. It
claims a discrete map, the sign flip of the energy in the trace, and it claims
that this framework explains the sign of \$\Lambda\$ and not its size.

What survives:

1. **Observer and horizon.** The inertial observer has a horizon for
   \$\kappa>0\$ and none for \$\kappa<0\$ (exact, from the metric).
2. **Horizon slopes.** The black-hole horizon's entropy slope is smooth across
   \$\Lambda=0\$, and the cosmological horizon's slope diverges as
   \$-2\pi R\$ (numerical and analytic).
3. **Trace.** In Schwarzschild-dS, \$\mathrm{Tr}(1)=e^{S_{\rm dS}}/2\pi R\$
   up to a correction \$\simeq 1-0.32/R^2\$, finite for \$\Lambda>0\$ and
   infinite for \$\Lambda\le0\$ (numerical, given the \$e^{S}\$ weight, which
   is exact at linear order in the observer energy [^4]).
4. **The discrete map.** The dS and black-hole traces have the same form
   with \$x=-q\$ and \$x=+h_R\$, and the type is decided by the sign of the
   weight together with the range of the energy (from [^4][^11]).
5. **The observer factor.** \$\mathrm{Tr}(1)=e^{-\beta m}\$ for a massive
   observer, with the leading correction \$e^{-2\pi G m^2}\$, and no
   stationary point in \$\Lambda\$ (analytic, plus numerical checks).
6. **JT.** The first law \$\Delta S=-\beta m\$ is exact in dS\$_2\$, and the
   trace has no area-law divergence (exact, given the source normalization).
7. **The type claim** (II\$_1\$ for \$\Lambda>0\$, II\$_\infty\$ for
   \$\Lambda\le0\$) is a conjecture (C) built on the finiteness of the trace.

## 9. Back to the observer

Four results from the earlier posts are now sharper.

First, the claim that the AdS boundary clock is the infinite-energy limit of a
finite clock [^5] now has a geometric counterpart: a finite clock in AdS has no
horizon to be correlated with, while a finite clock in dS does. This suggests
that the finite-clock correction in AdS is of a different kind from the
mutual-information correction derived for dS in that post.

Second, the finding that \$\Lambda\$ is not in the observer algebra [^7] is
consistent with everything above. The algebra is the same object, and what
moves is the normalization of the trace and the state on the center.

Third, the conclusion that nothing in this framework selects the size of
\$\Lambda\$ survives and is now quantitative. The divergence of
\$\mathrm{Tr}(1)\$ at \$\Lambda\to0^{+}\$ is the Baum-Hawking behavior of
convention (c) seen from the algebra [^7], and a physical observer changes it
only by the relative amount \$2Gm/R\$.

Fourth, the map between the two sides is not a continuation of \$\Lambda\$ but
a change of sign of the energy that enters the trace. Which side one is on is
decided by whether the observer's energy is bounded in the direction in which
the weight grows.

## 10. What would count as evidence

| Test                                                                | What it settles                                | Status       |
| ------------------------------------------------------------------- | ---------------------------------------------- | ------------ |
| Bulk clock in AdS\$_2\$ with a static or slowly varying dilaton     | The AdS side of the comparison                 | not done     |
| Derive the \$e^{S}\$ weight beyond linear order from the trace      | Whether the extrapolation of section 4 holds   | proposed     |
| Add the observer's internal entropy \$S_{\rm obs}(m)\$ to the weight | Whether an \$R\$-dependent factor can appear   | not done     |
| Near-Nariai reduction of SdS\$_4\$ to JT with the correct \$S_0\$   | Whether the 4D divergence is reproduced in 2D  | not done     |
| Include the second horizon (Schwarzschild-dS, both temperatures)    | Whether a single trace is even well defined    | not done     |
| Compare with the \$T\bar T+\Lambda_2\$ flow spectra                 | Whether the flow shows the same sign structure | not done     |

The natural next step is the first: put a clock in the bulk of AdS\$_2\$ and
ask whether its algebra can be given a finite trace at all. If it cannot, the
asymmetry between the two sides is not an artifact of the model. The third
row is the only place where the size of \$\Lambda\$ could still enter through
the observer, and it is worth doing before concluding that the clock cannot
help.

## References

[^1]: Gorbenko, Silverstein and Torroba, "dS/dS and \$T\bar T\$," 2018,
    [https://arxiv.org/abs/1811.07965](https://arxiv.org/abs/1811.07965).

[^2]: "\$T\bar T\$ deformations from AdS\$_2\$ to dS\$_2\$,"
    [https://arxiv.org/abs/2410.18257](https://arxiv.org/abs/2410.18257).

[^3]: David K. Kolchmeyer and Hong Liu, "Chaos and the Emergence of the
    Cosmological Horizon," 2024,
    [https://arxiv.org/abs/2411.08090](https://arxiv.org/abs/2411.08090).

[^4]: Venkatesa Chandrasekaran, Roberto Longo, Geoff Penington and Edward
    Witten, "An Algebra of Observables for de Sitter Space," *Journal of High
    Energy Physics* 2023(2), 82,
    [https://arxiv.org/abs/2206.10780](https://arxiv.org/abs/2206.10780).

[^5]: Saeid Aliei, "The Observer, The Observer, The Observer," blog post,
    [https://saeidaliei.github.io/posts/the-observer/](https://saeidaliei.github.io/posts/the-observer/).

[^6]: Chen and Xu, "An Algebra for Covariant Observers in de Sitter Space,"
    arXiv:2511.00622, *Journal of High Energy Physics* 2026(9), 240,
    [https://arxiv.org/abs/2511.00622](https://arxiv.org/abs/2511.00622).

[^7]: Saeid Aliei, "CC Problem and ER=EPR in dS: Updates," blog post,
    [https://saeidaliei.github.io/posts/update-cc-problem-algebraic-er-epr/](https://saeidaliei.github.io/posts/update-cc-problem-algebraic-er-epr/).

[^8]: Geoff Penington and Edward Witten, "Algebras and States in JT Gravity,"
    2023, [https://arxiv.org/abs/2301.07257](https://arxiv.org/abs/2301.07257).

[^9]: Juan Maldacena, Gustavo J. Turiaci and Zhenbin Yang, "Two Dimensional
    Nearly de Sitter Gravity," arXiv:1904.01911,
    [https://arxiv.org/abs/1904.01911](https://arxiv.org/abs/1904.01911).

[^10]: Alexandre, Etkin and Rassouli, "Unimodular JT Gravity and de Sitter
    Quantum Cosmology," arXiv:2501.17213,
    [https://arxiv.org/abs/2501.17213](https://arxiv.org/abs/2501.17213).

[^11]: Edward Witten, "Gravity and the Crossed Product," *Journal of High
    Energy Physics* 2022(10), 8,
    [https://arxiv.org/abs/2112.12828](https://arxiv.org/abs/2112.12828).

[^12]: Saeid Aliei, "Can Anthropic Principle be Derived From The Observer?,"
    blog post,
    [https://saeidaliei.github.io/posts/anthropic-principle-from-the-observer/](https://saeidaliei.github.io/posts/anthropic-principle-from-the-observer/).
