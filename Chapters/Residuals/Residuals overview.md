The FEM framework enforces the governing equations **weakly** (in integral form). Each equation becomes a residual $\mathcal{R} = 0$ that must vanish at convergence.
## Steps to build a residual

1. Multiply the PDE by test functions $\phi_i$ and integrate over the domain $\Omega_f$
2. Apply tensor identity and divergence theorem to move derivatives off the solution
3. Apply multi-variable integration by parts on viscous terms → **weak form** (only first derivatives needed, suitable for piecewise polynomials)
4. Approximate time derivatives with **BDF2** (Second-order Backward Differentiation Formula)
5. Multiply by $\frac{2\Delta t}{3}$ to normalise BDF2 coefficients
6. Replace every continuous variable with its **discrete approximation**: sum of nodal values × basis functions $\phi_j$ or $\psi_j$
7. Decompose global integrals into sums over individual triangular elements and line elements on boundaries
## Residual vector
$$\mathcal{R} = \left(\hat{\mathcal{M}}^r,\; \hat{\mathcal{M}}^z,\; \hat{\mathcal{C}},\; \hat{\mathcal{K}},\; \hat{\mathcal{I}},\; \mathcal{S}^1,\; \mathcal{S}^2,\; \ldots\right)^T$$
## Individual residuals

| Note                                 | Equation enforced                        | Boundary                         |
| ------------------------------------ | ---------------------------------------- | -------------------------------- |
| [[r-momentum residuals]]             | r-momentum (radial)                      | bulk + all boundaries            |
| [[z-momentum residual (final form)]] | z-momentum (axial)                       | bulk + all boundaries            |
| [[Continuity residual]]              | $\nabla \cdot u = 0$                     | bulk                             |
| [[KBC residual]]                     | Kinematic BC $(v^{s1}-c)\cdot n^1=0$     | free surface $\partial\Omega^1$  |
| [[I2 residual]]                      | Impermeability $(v^{s2}-u^s)\cdot n^2=0$ | solid surface $\partial\Omega^2$ |
| [[SC1 residual]]                     | Slip condition on free surface           | $\partial\Omega^1$               |
| [[SC2 residual]]                     | Slip condition on solid surface          | $\partial\Omega^2$               |
## Related
- [[System Jacobian]] — derivatives of all residuals w.r.t. all unknowns (needed for Newton's method)
- [[Galerkin approximations]]
- [[Element integrals]] — the pre-computed integral shorthands used in every residual