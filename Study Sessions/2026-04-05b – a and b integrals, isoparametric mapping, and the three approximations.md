> **Session date:** 2026-04-05 (second session)
> **Related notes:** [[Element integrals]], [[Basis functions]], [[Residuals overview]], [[Study Sessions/2026-04-05 – Jacobian coordinate mapping and master elements|Previous session today]]

## The a and b integrals

All residuals and Jacobian entries are assembled from pre-computed element integrals in two families:

**$a$-integrals** — velocity basis functions $\phi$ and their derivatives. There are **8 distinct integrals** (7 if only the vertical gravity component is present):

| Count | Type | Physical meaning |
|-------|------|-----------------|
| 2 (or 1) | $\int \phi_{ii}\,g_{\{r,z\}}$ | Gravity components — the gravity vector is expanded as $g_r \approx \sum_{jj} g_{r,l(jj)}\,\phi_{l(jj)}$, so the integral picks out the contribution at local node $jj$ via the basis function associated with that node |
| 1 | $\int \phi_{ii}\,\phi_{jj}$ | Mass matrix — arises from the temporal derivative: $\partial_t u \approx \sum_{jj}\dot{u}_{jj}\phi_{jj}$, so $\int \phi_{ii}\,\partial_t u\,dA$ becomes $\sum_{jj}\dot{u}_{jj}\int\phi_{ii}\phi_{jj}\,dA$ |
| 2 | $\int \phi_{ii}\,\phi_{kk}\,\partial_{\{r,z\}}\phi_{jj}$ | Convective terms — $ii$ is the test function, $kk$ weights the "wind" velocity, $jj$ is the trial function being differentiated to give the velocity gradient; one integral per coordinate direction |
| 4 | $\int \partial_{\{r,z\}}\phi_{ii}\,\partial_{\{r,z\}}\phi_{jj}$ | Viscous stress — four combinations of $(r,z)$ derivatives of test and trial functions: the diagonal terms capture normal stresses, the cross terms capture shear; these come from integration by parts of the stress tensor divergence |

**$b$-integrals** — coupling between pressure basis functions $\psi$ and velocity derivatives $\partial\phi$. There are **2 integrals**, one per coordinate:

$$b^r_{jj,ii} = \int \psi_{jj}\,\partial_r\phi_{ii}, \qquad b^z_{jj,ii} = \int \psi_{jj}\,\partial_z\phi_{ii}$$

In the momentum residuals they represent the pressure gradient driving the flow; in the continuity residual they enforce incompressibility. Together they are the discrete divergence operator.

## Isoparametric mapping

The integrals are over the physical deforming element $\Omega_e$ in $(r,z)$. The **isoparametric assumption** uses the same $\phi$ functions to describe both fluid variables and mesh geometry:

$$r(\xi,\eta) = \sum_{jj} r_{l(jj)}\,\phi_{l(jj)}(\xi,\eta), \qquad z(\xi,\eta) = \sum_{jj} z_{l(jj)}\,\phi_{l(jj)}(\xi,\eta)$$

This lets every integral be pulled back to the fixed master triangle via $dA = \det J\,d\xi\,d\eta$, with $J^{-1}$ converting physical derivatives to master-element derivatives (see [[Study Sessions/2026-04-05 – Jacobian coordinate mapping and master elements]]). It is also consistent with ALE: the same quadratic $\phi$ that represents velocity tracks the deforming nodal positions exactly.

## Three stacked approximations

1. **BDF2 (temporal).** $\partial_t(\cdot)$ replaced by a second-order finite-difference stencil over the current and two previous time levels.
2. **Galerkin/FEM (spatial).** Continuous fields replaced by linear combinations of basis functions; the weighted-residual form converts the PDE into the discrete system $\mathcal{R}(\mathbf{x})=0$.
3. **Gaussian quadrature (integration).** Master-element integrals evaluated at a finite set of quadrature points with weights $W_p$ rather than analytically. Each $a$, $b$, $c$, $d$, $e$, $f$ integral in [[Element integrals]] is ultimately a weighted sum over Gauss points.

Each error can be controlled independently (time-step size, mesh refinement, quadrature order). In practice the quadrature order is chosen to integrate basis-function products exactly, so it is rarely the dominant source of error.
