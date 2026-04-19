# $r$-Momentum Residual — Final Form

See [[Residuals]] for derivation steps. All variables in [[System variables]]. Integrals defined in [[Element integrals]].

## Full decomposition

$$\mathcal{M}_i^r = \sum_{\substack{e \\ i=l(e,ii)}} \left(\mathcal{M}_{e,ii}^{r,0a}+\mathcal{M}_{e,ii}^{r,0b}+\mathcal{M}_{e,ii}^{r,0c}+\mathcal{M}_{e,ii}^{r,0d}\right) + \mathcal{M}_i^{r,1} + \sum_{\substack{e_2 \\ i=l_2}} \mathcal{M}_{e_2,ii}^{r,2} + \sum_{\substack{e_3 \\ i=l_3}} \mathcal{M}_{e_3,ii}^{r,3} + \sum_{\substack{e_4 \\ i=l_4}} \mathcal{M}_{e_4,ii}^{r,4}$$

## Bulk sub-residuals

**Gravity:**
$$\mathcal{M}_{e,ii}^{r,0a} = -\frac{2\Delta t\, St}{3}\, a_{ii,g_r}(e)$$

**Linear diffusion + time derivative (BDF2):**
$$\mathcal{M}_{e,ii}^{r,0b} = \sum_{jj}\left[\frac{2\Delta t}{3}(a_{ii,jj}^r+a_{ii,jj}^z) + a_n Re\, a_{ii,jj}\right]u_{l(e,jj)} - a_{n-1}Re\sum_{jj}a_{ii,jj}\,u_{l(e,jj)}(t_{n-1}) + a_{n-2}Re\sum_{jj}a_{ii,jj}\,u_{l(e,jj)}(t_{n-2})$$

**Nonlinear convection (ALE):**
$$\mathcal{M}_{e,ii}^{r,0c} = \frac{2\Delta t\, Re}{3}\sum_{jj}u_{l(e,jj)}\sum_{kk}\left[u_{l(e,kk)}a_{ii,kk,jj}^r + w_{l(e,kk)}a_{ii,kk,jj}^z\right] - Re\sum_{jj}u_{l(e,jj)}\sum_{kk}a_{ii,kk,jj}^r\left(r_{kk}^c - 	frac{4}{3}r_{kk}^c(t_{n-1})+	frac{1}{3}r_{kk}^c(t_{n-2})\right) - (	ext{same with }z)$$

**Pressure:**
$$\mathcal{M}_{e,ii}^{r,0d} = -\frac{2\Delta t}{3}\sum_{jj}p_{l^p(e,jj)}\,b_{jj,ii}^r(e)$$

## Free surface boundary term ($\partial\Omega^1$)

$$\mathcal{M}_i^{r,1} = -\frac{2\Delta t\,\sigma^1(r_{J1})}{3Ca}\phi_i(r_{J1})m_r^{1,n} + \frac{2\Delta t\,\sigma^1(r_a)}{3Ca}\phi_i(r_a)m_r^1 + \sum_{e_1}\mathcal{M}_{e_1,ii}^{r,1}$$

$$\mathcal{M}_{e_1,ii}^{r,1} = \frac{2\Delta t}{3Ca}\sum_{jj}\sigma^1_{l_1(jj)}\,c_{jj,ii,t_r} - \frac{2\Delta t}{3}\sum_{jj}p^g_{l_1(jj)}\,c_{ii,jj,n_r} - \frac{2\Delta t}{3}\sum_{jj}u_{l_1(jj)}\,c_{ii,jj,n_r}^r - \frac{2\Delta t}{3}\sum_{jj}w_{l_1(jj)}\,c_{ii,jj,n_z}^r$$

## Solid surface boundary term ($\partial\Omega^2$) — GNSC

$$\mathcal{M}_{e_2,ii}^{r,2} = \frac{2\Delta t}{3}\sum_{jj}\lambda_{l_2(jj)}^2 d_{ii,jj,n_r} + \left(\frac{1+4BeCaE_s}{6CaE_s}\right)\Delta t\sum_{jj}u_{l_2(jj)}\,d_{ii,jj,t_r,t_r} + \left(\frac{1+4BeCaE_s}{6CaE_s}\right)\Delta t\sum_{jj}w_{l_2(jj)}\,d_{ii,jj,t_r,t_z} + \ldots$$

(solid velocity and surface-velocity terms analogous, with prefactor $\frac{1-4BeCaE_s}{6CaE_s}$)

## Axis boundary term ($\partial\Omega^3$)

$$\mathcal{M}_{e_3,ii}^{r,3} = \frac{2\Delta t}{3}\sum_{jj}\lambda_{l_3(jj)}^3 f_{ii,jj,n_r} + \frac{2\Delta t}{3}\sum_{jj}\gamma_{l_3(jj)}^3 f_{ii,jj,t_r} - \frac{2\Delta t}{3}\sum_{jj}u_{l_3(jj)}\,f_{ii,jj,n_r}^r - \frac{2\Delta t}{3}\sum_{jj}w_{l_3(jj)}\,f_{ii,jj,n_z}^r$$

## Separatrix boundary term ($\partial\Omega^4$)

Same structure as $\partial\Omega^3$ with $e_{ii,jj,*}$ integrals and $\lambda^4$, $\gamma^4$ multipliers.