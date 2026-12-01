---
permalink: /blog/superconducting-length-scales-gl/
title: Superconducting Length Scales and Critical Fields
excerpt: A compact derivation of coherence length, penetration depth, GL critical fields, and depairing current, with a link to finite-momentum SCDFT.
author_profile: true
---

# Superconducting length scales and critical fields

A compact derivation of the coherence length, London penetration depth, GL parameter, critical fields, and intrinsic depairing current, with a connection to finite-momentum superconducting DFT (SCDFT).

## 1. Starting point: Ginzburg–Landau free energy

In SI units, for an isotropic, single-component superconductor,

<div class="math-display">
$$
f_s-f_n=\alpha|\psi|^2+\frac{\beta}{2}|\psi|^4
+\frac{1}{2M}|(-i\hbar\nabla-q\mathbf A)\psi|^2
+\frac{|\mathbf B|^2}{2\mu_0}.
$$
</div>

Here $f_n$ is the zero-field normal-state reference, $\alpha<0$ below $T_c$, $\beta>0$, $M$ is the effective pair mass, $q=-2e$ is the signed pair charge, and $\mathbf B=\nabla\times\mathbf A$. Write $q_0=\lvert q\rvert=2e$ and $\Phi_0=h/q_0$. Choose the normalization in which $\lvert\psi\rvert^2$ is the effective pair density.

For a uniform zero-current state, minimization gives

<div class="math-display">
$$
\frac{\partial f}{\partial \psi^*}=(\alpha+\beta|\psi|^2)\psi=0,
\qquad |\psi_0|^2=\frac{|\alpha|}{\beta}.
$$
</div>

Substitution yields the condensation energy density:

<div class="math-display">
$$
f_s(0)-f_n(0)=-\frac{\alpha^2}{2\beta}.
$$
</div>

All subsequent results follow from this free energy. GL theory is controlled near $T_c$; its use far below $T_c$ is generally an effective approximation.

## 2. Coherence length: recovery of superconductivity

Variation with respect to $\psi^*$ gives

<div class="math-display">
$$
\frac{1}{2M}(-i\hbar\nabla-q\mathbf A)^2\psi+\alpha\psi+\beta|\psi|^2\psi=0.
$$
</div>

Set $\mathbf A=0$, $\psi=\psi_0u$, and consider a real order parameter varying along $x$. Then

<div class="math-display">
$$
-\frac{\hbar^2}{2M|\alpha|}u''-u+u^3=0.
$$
</div>

The coefficient of the gradient term defines

<div class="math-display">
$$
\boxed{\xi=\sqrt{\frac{\hbar^2}{2M|\alpha|}}}.
$$
</div>

For a fully suppressing planar boundary at $x=0$, the solution is

<div class="math-display">
$$
u(x)=\tanh\left(\frac{x}{\sqrt{2}\xi}\right).
$$
</div>

Thus $\xi$ controls order-parameter recovery and the approximate size of a vortex core. Strictly, the asymptotic amplitude relaxation length around the uniform state is $\xi/\sqrt{2}$.

In weak-coupling clean isotropic BCS theory, the microscopic Pippard coherence length is

<div class="math-display">
$$
\xi_0=\frac{\hbar v_F}{\pi\Delta_0}.
$$
</div>

It characterizes Cooper-pair size. It is not identical to the temperature-dependent GL coherence length. A large gap or small Fermi velocity reduces this microscopic length.

## 3. London penetration depth: magnetic screening

Write $\psi=\sqrt{n_p}e^{i\theta}$. The gauge-invariant momentum and current follow by varying the GL energy with respect to $\mathbf A$:

<div class="math-display">
$$
\mathbf p_s=\hbar\nabla\theta-q\mathbf A,
\qquad \mathbf J_s=\frac{q n_p}{M}\mathbf p_s.
$$
</div>

For uniform density and no vortices, $\nabla\times\nabla\theta=0$, so

<div class="math-display">
$$
\nabla\times\mathbf J_s=-\frac{q_0^2 n_p}{M}\mathbf B.
$$
</div>

Using $\nabla\times\mathbf B=\mu_0\mathbf J_s$ and $\nabla\cdot\mathbf B=0$,

<div class="math-display">
$$
\nabla^2\mathbf B=\frac{\mu_0q_0^2 n_p}{M}\mathbf B=\frac{\mathbf B}{\lambda_L^2}.
$$
</div>

In a half-space, $B(x)=B(0)e^{-x/\lambda_L}$, with

<div class="math-display">
$$
\boxed{\lambda_L=\sqrt{\frac{M}{\mu_0q_0^2|\psi_0|^2}}=\sqrt{\frac{M\beta}{\mu_0q_0^2|\alpha|}}}.
$$
</div>

For electron density $n_s=2n_p$ and $M=2m^{\ast}$, this becomes $\lambda_L=\sqrt{m^{\ast}/(\mu_0n_se^2)}$. In a real crystal the superfluid stiffness can be tensorial and need not admit a simple density/mass decomposition.

## 4. GL parameter and type-I/type-II classification

Rescale distances by $\xi$ in the order-parameter equation. The magnetic screening equation then involves the ratio

<div class="math-display">
$$
\boxed{\kappa=\frac{\lambda_L}{\xi}=\sqrt{\frac{2M^2\beta}{\mu_0q_0^2\hbar^2}}}.
$$
</div>

This is the dimensionless parameter comparing magnetic screening to order-parameter variation:

- $\kappa<1/\sqrt2$: type I; positive interface energy, macroscopic phase separation favored.
- $\kappa>1/\sqrt2$: type II; negative interface energy at the thermodynamic critical field, stable vortices in a mixed-state field interval.

The threshold also follows from the equality $B_{c2}=B_c$ derived below, though comparing fields alone is not the full interface-energy proof.

## 5. Upper critical field $B_{c2}$

Near the upper critical field the order parameter is infinitesimal, so drop the cubic term in the GL equation:

<div class="math-display">
$$
\frac{1}{2M}(-i\hbar\nabla-q\mathbf A)^2\psi=|\alpha|\psi.
$$
</div>

This is the Schrödinger equation for a charged particle in a uniform magnetic field. For $\mathbf B=B\hat z$, its eigenvalues are Landau levels:

<div class="math-display">
$$
\varepsilon_{n,k_z}=\hbar\frac{q_0B}{M}(n+\tfrac12)+\frac{\hbar^2 k_z^2}{2M}.
$$
</div>

The lowest possible eigenvalue occurs at $n=0,k_z=0$. Superconductivity disappears when

<div class="math-display">
$$
|\alpha|=\frac{\hbar q_0 B_{c2}}{2M}.
$$
</div>

Using $\lvert\alpha\rvert=\hbar^2/(2M\xi^2)$,

<div class="math-display">
$$
\boxed{B_{c2}=\frac{\hbar}{q_0\xi^2}=\frac{\Phi_0}{2\pi\xi^2}}.
$$
</div>

This is the orbital bulk upper critical field of GL theory. Zeeman pair breaking may lower the actual field. In type I this linear instability field is not the equilibrium destruction field. We use $B_{ci}=\mu_0H_{ci}$ for the applied-field scale in tesla.

## 6. Thermodynamic critical field $B_c$

The zero-field condensation energy density must equal the magnetic energy density at the thermodynamic critical field:

<div class="math-display">
$$
\frac{B_c^2}{2\mu_0}=f_n(0)-f_s(0)=\frac{\alpha^2}{2\beta}.
$$
</div>

This follows by comparing Gibbs energies at fixed applied field: the uniform Meissner state has $B=0$, whereas the normal state has $B=\mu_0H$ (neglecting normal-state susceptibility and demagnetization).

Therefore

<div class="math-display">
$$
B_c=|\alpha|\sqrt{\frac{\mu_0}{\beta}}.
$$
</div>

From the length definitions,

<div class="math-display">
$$
\lambda_L^2\xi^2=\frac{\hbar^2\beta}{2\mu_0q_0^2|\alpha|^2}.
$$
</div>

Substitution gives

<div class="math-display">
$$
\boxed{B_c=\frac{\Phi_0}{2\sqrt{2}\pi\lambda_L\xi}}.
$$
</div>

Combining this with the upper critical field,

<div class="math-display">
$$
\boxed{\frac{B_{c2}}{B_c}=\sqrt2\kappa}.
$$
</div>

For type II, $B_c$ is a condensation-energy scale, not the actual field at which the mixed state becomes normal.

## 7. Intrinsic depairing current density $J_{\rm dp}$

Consider a uniform current-carrying state with $\psi(x)=\psi_Q e^{iQx}$, neglecting self-field and taking $A=0$. More generally, $Q$ is the gauge-invariant phase gradient. The GL energy becomes

<div class="math-display">
$$
f(Q)=\left(\alpha+\frac{\hbar^2Q^2}{2M}\right)|\psi_Q|^2+\frac{\beta}{2}|\psi_Q|^4.
$$
</div>

Minimization over the amplitude yields

<div class="math-display">
$$
|\psi_Q|^2=|\psi_0|^2(1-\xi^2Q^2),\qquad |Q|\le 1/\xi.
$$
</div>

The magnitude of the current for positive $Q$ is

<div class="math-display">
$$
J(Q)=\frac{q_0\hbar}{M}|\psi_Q|^2Q
=\frac{\hbar}{\mu_0q_0\lambda_L^2}Q(1-\xi^2Q^2).
$$
</div>

The current initially rises with phase gradient, but pairing is suppressed at large gradient. Maximize the current:

<div class="math-display">
$$
\frac{dJ}{dQ}=\frac{\hbar}{\mu_0q_0\lambda_L^2}(1-3\xi^2Q^2)=0,
\qquad Q_{\rm dp}=\frac{1}{\sqrt3\xi}.
$$
</div>

At this point the pair density is $2\lvert\psi_0\rvert^2/3$. Hence

<div class="math-display">
$$
\boxed{J_{\rm dp}=\frac{\Phi_0}{3\sqrt3\pi\mu_0\lambda_L^2\xi}
=\frac{2\sqrt2}{3\sqrt3}\frac{B_c}{\mu_0\lambda_L}}.
$$
</div>

This is the homogeneous intrinsic GL depairing limit, not the practical transport critical current $J_c$, which is often limited by vortex motion, weak links, geometry, heating, or other instabilities. Note that the current peaks before the order parameter vanishes at $Q=1/\xi$.

## 8. Connection to finite-momentum SCDFT

Reference discussed: [Kawamura *et al.*, PRL 137, 196001 (2026)](https://doi.org/10.1103/lrhl-j9bt); [open manuscript and supplement](https://arxiv.org/html/2603.05123).

There are two different momenta here. $\mathbf k$ labels the relative motion and band structure of a pair, whereas $\mathbf Q$ is its **center-of-mass wavevector**: the paired electrons have momenta $\mathbf k+\mathbf Q/2$ and $-\mathbf k+\mathbf Q/2$. A finite $\mathbf Q$ makes the pair amplitude acquire a phase $e^{i\mathbf Q\cdot\mathbf R}$ under a joint translation by $\mathbf R$. The calculation solves for a new, self-consistent gap $\Delta_{n\mathbf k}^{(\mathbf Q)}$ at each $\mathbf Q$; the ordinary $\mathbf k$-dependence of $\Delta_{n\mathbf k}^{(\mathbf 0)}$ alone does not determine either length.

Why does changing $\mathbf Q$ suppress pairing? In the finite-$\mathbf Q$ Bogoliubov–de Gennes problem, the two diagonal band energies are $\xi_{n,\mathbf k+\mathbf Q/2}$ and $-\xi_{n,\mathbf k-\mathbf Q/2}$, measured from the Fermi level. Their mismatch is

<div class="math-display">
$$
d_{n\mathbf k}^{(\mathbf Q)}
=\frac{\xi_{n,\mathbf k+\mathbf Q/2}-\xi_{n,\mathbf k-\mathbf Q/2}}{2}
\simeq\frac{\hbar}{2}\mathbf v_{n\mathbf k}\cdot\mathbf Q,
\qquad \mathbf v_{n\mathbf k}=\frac{1}{\hbar}\nabla_{\mathbf k}\xi_{n\mathbf k}.
$$
</div>

The mismatch shifts quasiparticle occupations and weakens the self-consistent gap. Because the relevant $Q$ is small compared with crystal momentum scales, the paper expands the shifted band energies and approximates the pairing kernel as $Q$-independent.

**Coherence length from the gap curve.** Section 7 already gives the GL free energy at finite $Q$: its gradient cost changes the quadratic coefficient from $\alpha$ to $\alpha+\hbar^2Q^2/(2M)$. Minimizing over the amplitude yields $\lvert\psi_Q\rvert^2/\lvert\psi_0\rvert^2=1-\xi^2Q^2$. The paper takes a Fermi-surface average $\mathcal D(Q)=\langle\Delta_{n\mathbf k}^{(\mathbf Q)}\rangle_{\rm FS}$ as a proxy for the GL amplitude. If that average tracks $\lvert\psi_Q\rvert$, then

<div class="math-display">
$$
\frac{\mathcal D(Q)}{\mathcal D(0)}\approx\sqrt{1-\xi^2Q^2}.
$$
</div>

Define $Q_2$ by $\mathcal D(Q_2)/\mathcal D(0)=1/\sqrt2$. Squaring the last equation gives $1/2=1-\xi^2Q_2^2$, hence

<div class="math-display">
$$
\boxed{\xi\approx\frac{1}{\sqrt2 Q_2}}.
$$
</div>

This relation is controlled by GL theory near $T_c$. The paper also applies the $Q_2$ criterion at lower temperature as an effective estimate (called $\xi_0$ there); it need not equal the microscopic Pippard pair size $\hbar v_F/(\pi\Delta_0)$.

**Penetration depth from the current curve.** A phase gradient and vector potential enter the GL energy through the same gauge-invariant combination $\hbar\mathbf Q-q\mathbf A$. Thus the response to small $Q$ at $\mathbf A=0$ measures the stiffness that also screens a weak magnetic field. For positive $Q$, write $J(Q)$ for the magnitude of the superconducting charge-current density. Sections 3 and 7 give

<div class="math-display">
$$
J(Q)=\frac{q_0\hbar}{M}|\psi_0|^2Q+O(Q^3)
=\frac{\hbar}{\mu_0q_0\lambda_L^2}Q+O(Q^3).
$$
</div>

The coefficient of $Q$ therefore determines the London depth:

<div class="math-display">
$$
\boxed{\lambda_L^{-2}=\frac{2e\mu_0}{\hbar}\left.\frac{dJ}{dQ}\right|_{Q=0}}.
$$
</div>

The paper computes this current from the finite-$Q$ quasiparticle states and band velocities, subtracting the corresponding normal-state current. **The gap curve supplies $\xi$; it does not by itself supply $\lambda_L$.** The current slope supplies $\lambda_L$, and the peak of the full current curve gives a microscopic depairing current. Here $Q$ is a wavevector in inverse metres, not mechanical momentum; the displayed stiffness formula uses SI units. In a crystal, the slope and $\lambda_L$ can depend on direction. The paper also estimates $\lambda_L$ from the current peak and $\xi$ using the GL depairing formula, but that second route relies on the GL shape of the entire current curve.

## 9. Summary and materials-design implications

| Quantity | GL expression | Preferred trend |
|---|---|---|
| Coherence length | $\xi=\hbar/\sqrt{2M\lvert\alpha\rvert}$ | Small for high orbital critical field |
| Penetration depth | $\lambda_L=\sqrt{M\beta/(\mu_0q_0^2\lvert\alpha\rvert)}$ | Small for strong stiffness and screening |
| GL parameter | $\kappa=\lambda_L/\xi$ | Large for pronounced type-II behavior |
| Upper critical field | $B_{c2}=\Phi_0/(2\pi\xi^2)$ | Large |
| Thermodynamic critical field | $B_c=\Phi_0/(2\sqrt2\pi\lambda_L\xi)$ | Large condensation energy |
| Depairing current | $J_{\rm dp}=\Phi_0/(3\sqrt3\pi\mu_0\lambda_L^2\xi)$ | Large |

For example, with $\xi=2$ nm and $\lambda_L=100$ nm, using $\Phi_0=2.06783\times10^{-15}$ Wb:

- $\kappa=50$: strongly type II.
- $B_{c2}\approx82.3$ T (orbital GL estimate).
- $B_c\approx1.16$ T.
- $J_{\rm dp}\approx5.04\times10^{12}$ A/m² = 504 MA/cm².

Halving $\xi$ at fixed $\lambda_L$ quadruples $B_{c2}$ and doubles $J_{\rm dp}$. Halving $\lambda_L$ at fixed $\xi$ leaves $B_{c2}$ unchanged, doubles $B_c$, and quadruples $J_{\rm dp}$.

For high-field, high-current applications, the desired combination is a very short coherence length, a relatively short penetration depth, and $\lambda_L/\xi\gg1$, together with high $T_c$ and effective vortex pinning. These are not independent knobs in an actual material. Short coherence length alone does not guarantee high practical $J_c$, and large penetration depth alone is not advantageous.

For reference: M. Tinkham, *Introduction to Superconductivity*, 2nd ed., chapters on London and Ginzburg–Landau theory; P. G. de Gennes, *Superconductivity of Metals and Alloys*.
