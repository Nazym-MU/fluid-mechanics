2-dimensional flow in a droplet of an incompressible fluid as it spreads over a solid surface
- $\Omega$ – fluid domain: volume occupied by the fluid
- $\partial\Omega^1, \partial\Omega^2, \partial\Omega^3$ – free surface, solid surface, the axis of symmetry, respectively
- $\partial\Omega^4/\partial\Omega^5$ – separatrix (split-domain far/near field)

## Step-by-step to the System Jacobian

### 1. Physics (PDEs + BCs)
- [[Governing equations]] — ALE momentum + continuity, stress tensor
- [[Non-dimensionalization]] — $Re$, $Ca$, $St$, $Be$, $E_s$, $Fg$, $Tg$, ...
- [[Conditions in Cartesian coordinates]] — component form of momentum + BCs
- [[Boundary conditions at the axis of symmetry]]
- [[Boundary conditions at the free surface]]
- [[Boundary conditions at the liquid-solid interface]]
- [[Boundary conditions at contact line]]
- [[Boundary conditions at the separatrix]]

### 2. Weak form & discretization
- [[Residuals overview|Residuals]] — Galerkin weighting, IBP, divergence theorem steps
- [[ALE and FEM/Galerkin method and weak form]]
- [[ALE and FEM/ALE (Arbitrary Lagrangian-Eulerian) formulation]]
- [[Basis functions]] — V6P3 Taylor-Hood element ($\phi$ velocity, $\psi$ pressure)

### 3. System unknowns
- [[System variables]] — full list of DOFs: $u,w,p,\sigma^1,\rho^{s1},v^{s1},\sigma^2,\rho^{s2},v^{s2},\lambda^{2,3,4},\gamma^{3,4},h_q$

### 4. Element integrals (building blocks)
- [[Element integrals]] — $a$, $b$, $c$, $d$, $e$, $f$ integrals and their numerical quadrature

### 5. Residuals (final discrete forms)
- [[r-momentum residual (final form)]] — $\hat{\mathcal{M}}^r$: bulk + boundary contributions
- [[z-momentum residual (final form)]] — $\hat{\mathcal{M}}^z$
- [[Continuity residual]] — $\hat{\mathcal{C}}$
- [[KBC residual]] — $\hat{\mathcal{K}}$ (kinematic BC on free surface)
- [[I2 residual]] — $\hat{\mathcal{I}}$ (impermeability on solid)
- [[SC1 residual]] — slip condition on free surface
- [[SC2 residual]] — slip condition on solid surface

### 6. System Jacobian ← **goal**
- [[System Jacobian]] — full $J=\partial\mathcal{R}/\partial\mathbf{x}$ block matrix with all non-zero entries

### Existing derivation notes
- [[Navier-Stokes derivations/Conservation of mass]]
- [[Navier-Stokes derivations/Conservation of momentum]]
- [[Navier-Stokes derivations/Stress tensor]]
- [[Navier-Stokes derivations/Kinematic boundary condition]]
- [[Navier-Stokes derivations/Surface tension and curvature]]
- [[Chapters/Momentum residuals/r-momentum residuals]] (derivation)
- [[Chapters/Momentum residuals/r-momentum Jacobian terms]] (derivation)
- [[Chapters/Momentum residuals/Galerkin approximations]]

### Other: 
- [[Questions]]
- [[Forming thoughts]]
## Study Sessions
Scattered insights from independent review sessions.

- [[Study Sessions/2026-04-05 – Jacobian coordinate mapping and master elements|2026-04-05 — Jacobian and master element coordinate mapping]]
- [[Study Sessions/2026-04-05b – a and b integrals, isoparametric mapping, and the three approximations|2026-04-05b — a/b integrals, isoparametric mapping, and the three approximations]]
- [[Study Sessions/2026-04-05c – Five terms of the momentum residual|2026-04-05c — Five terms of the momentum residual]]
- [[Study Sessions/2026-04-05d – Why we differentiate det Je|2026-04-05d — Why we differentiate det Jₑ]]