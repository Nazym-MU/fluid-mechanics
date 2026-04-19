> **Session date:** 2026-04-05 (third session)
> **Related notes:** [[r-momentum residual (final form)]], [[Stress tensor]], [[ALE and FEM/Galerkin method and weak form]], [[Study Sessions/2026-04-05b – a and b integrals, isoparametric mapping, and the three approximations|Previous session today]]

## The five terms of the r-momentum residual

The r-momentum residual $\hat{\mathcal{M}}^r$ (and by analogy $\hat{\mathcal{M}}^z$) is built from five physically distinct contributions. These map directly onto the terms of the Navier-Stokes momentum equation after Galerkin discretisation.

### 1. Gravity term — $a_{ii,g_r}$

$$\mathcal{M}^{r,0a}_{e,ii} = -\frac{2\Delta t\, St}{3}\, a_{ii,g_r}(e)$$

The gravity vector is expanded as a linear combination of $\phi$ basis functions. Integrating $\phi_{ii}$ against this expansion picks out the gravitational body force acting at node $ii$. Two integrals in general (radial and vertical components); if gravity is purely vertical only one survives. The Stokes number $St$ sets the non-dimensional weight.

### 2. Temporal term — mass matrix via BDF2

$$Re\, a_{ii,jj}(e)\bigl[a_n u_{l(e,jj)} - a_{n-1} u_{l(e,jj)}(t_{n-1}) + a_{n-2} u_{l(e,jj)}(t_{n-2})\bigr]$$

The time derivative $\partial_t u$ is not integrated — it is approximated directly by the **BDF2** (second-order Backward Differentiation Formula), a weighted combination of the velocity at the current and two previous time levels with coefficients $a_n, a_{n-1}, a_{n-2}$. The spatial part is the **mass matrix** integral $a_{ii,jj} = \int \phi_{ii}\phi_{jj}\,dA$, which arises because velocity is approximated as $u \approx \sum_{jj} u_{jj}\phi_{jj}$ — plugging this into $\int\phi_{ii}\,\partial_t u\,dA$ pulls the nodal time derivatives outside the integral, leaving the product of two basis functions inside.

### 3. Convective (non-linear) term — $a^r_{ii,kk,jj}$, $a^z_{ii,kk,jj}$

$$Re\, u_{l(e,jj)}\frac{2\Delta t}{3}\sum_{kk}\bigl[u_{l(e,kk)}\,a^r_{ii,kk,jj}(e) + w_{l(e,kk)}\,a^z_{ii,kk,jj}(e)\bigr]$$

This is the non-linear $(\mathbf{u}\cdot
abla)\mathbf{u}$ term. In the **ALE formulation** the convecting velocity is replaced by $\mathbf{u} - \mathbf{u}^	ext{mesh}$: the fluid velocity minus the mesh velocity. This correction accounts for the fact that the mesh itself is moving — momentum is carried relative to the moving frame. The index roles are: $ii$ = test function, $kk$ = the "wind" (velocity component providing the transport direction), $jj$ = trial function being differentiated to give the velocity gradient. Two integrals, one per coordinate direction.

### 4. Pressure term — $b^r_{jj,ii}$

$$\mathcal{M}^{r,0d}_{e,ii} = \sum_{jj} -\frac{2\Delta t}{3}\, p_{l^p(e,jj)}\, b^r_{jj,ii}(e)$$

This is $-
abla p$, the pressure gradient driving the flow. The $b$-integrals couple the pressure basis functions $\psi_{jj}$ to the derivatives of the velocity test functions $\partial_r\phi_{ii}$. The same $b$-integrals appear in the continuity residual with opposite sign, where they enforce incompressibility — they are the discrete divergence operator (see [[Study Sessions/2026-04-05b – a and b integrals, isoparametric mapping, and the three approximations]]).

### 5. Viscous term — $a^{r,r}_{ii,jj}$, $a^{z,z}_{ii,jj}$, $a^{z,r}_{ii,jj}$

$$\frac{2\Delta t}{3}\Bigl\{u_{l(e,jj)}\bigl[2a^{r,r}_{ii,jj}(e) + a^{z,z}_{ii,jj}(e)\bigr] + w_{l(e,jj)}\,a^{z,r}_{ii,jj}(e)\Bigr\}$$

This comes from $
abla\cdot(
abla\mathbf{u} + 
abla\mathbf{u}^T)$, the divergence of the viscous stress tensor. The stress tensor splits as $\mathbf{P} = -p\mathbf{I} + \rho
u(
abla\mathbf{u}+
abla\mathbf{u}^T)$: the diagonal $-p\mathbf{I}$ part gives the pressure term above; the remaining deviatoric (viscous) part gives this term. After integration by parts of the stress divergence, it becomes integrals of products of derivatives of test and trial functions — four combinations of $(r,z)$ derivatives. The diagonal integrals ($a^{r,r}$, $a^{z,z}$) capture normal viscous stresses; the cross integrals ($a^{z,r}$, $a^{r,z}$) capture shear. The factor of 2 in front of $a^{r,r}$ reflects the doubled diagonal contribution of $
abla\mathbf{u}+
abla\mathbf{u}^T$.
