---
title: "Transverse Ising model"
date: 2026-02-17
# icon: "/images/dodecahedron.gif"
draft: false
---


## Trotterization

Furthermore, since spins can flip as a function of (imaginary) time, they also need to be added.

This is easily seen from the trotterization of the Hamiltonian,

$$
\begin{aligned}
H &= -J \sum_i \sigma^z_i \sigma^z_{i+1} - h \sum_i \sigma_i^x \\
  &= H_z + H_x,
\end{aligned}
$$

and then the partition function

$$
\begin{aligned}
Z &= \mathrm{Tr}\; e^{-\beta H}, \\
  &= \mathrm{Tr}\; e^{-\beta (H_z + H_x)}, \\
  &= \lim_{M \rightarrow \infty}
     \left(e^{\beta H_z/M} e^{\beta H_x/M}\right)^M,
\end{aligned}
$$

where $\beta = \Delta \tau M$ evolves in imaginary time. In QMC, the 1D **quantum** Ising model is mapped to a 2D **classical** Ising model that evolves in time. The action is written as

$$
S = -K_s \sum_{i,n} \sigma_{i,n} \sigma_{i+1,n} - K_t.
$$

We use the Swendsen-Wang cluster algorithm to sample configurations. During each update, bonds are added between neighboring spins that are aligned, with a probability $p_{s,t} = 1 - e^{-2K_{s,t}}$ in both space and time directions. This process divides the lattice into clusters of connected spins. Each cluster, even if it contains just a single spin, is then flipped independently with a 50% chance. This method respects detailed balance with respect to the weight $e^{-S}$. Because entire regions of correlated spins are flipped at once, the problem of critical slowing down is greatly reduced. As a result, we can generate statistically independent configurations in fewer steps compared to single-spin flip techniques. 

The magnetization's absolute value, ⟨|m|⟩, helps us tell apart the ferromagnetic (FM) phase from the paramagnetic (PM) phase. We need the absolute value because, on a finite lattice, the average magnetization ⟨m⟩ is zero due to symmetry. To locate the phase transition more accurately, we look at the Binder cumulant, 
$$U_L = 1 - \frac{⟨m^4⟩}{3 ⟨m^2⟩^2},$$ 
which approaches 2/3 in the FM phase and zero in the PM phase as the lattice size L becomes very large. When plotting curves for different L, they cross near the critical point, although finite-size effects can cause slight deviations.

For a system size of $N=2^4$, we observe a behaviour close to what mean-field predicts (white lines).

![Binder parameter](qmc_2_4.svg)

As we incrase size, we get a better agreement with analytics, in the sense that $m=0$ for most of the phase diagram, but we see some finite size effects are still present in the lower corner that give rise to artificial order.

![Binder parameter](qmc_2_8.svg)

Despite this, QMC is surprisingly close to what the transfer matrix method would give (for a finite lattice). In fact, the transfer matrix method in the thermodynamic limit gives the correct results where $m=0$ for all $T>0$ (no long range order).
