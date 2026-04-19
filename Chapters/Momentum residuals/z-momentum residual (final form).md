# $z$-Momentum Residual — Final Form

Analogous to [[r-momentum residual (final form)]]. All integrals in [[Element integrals]].

## Full decomposition

$$\mathcal{M}_i^z = \sum_{\substack{e \\ i=l(e,ii)}}\left(\mathcal{M}_{e,ii}^{z,0a}+\mathcal{M}_{e,ii}^{z,0b}+\mathcal{M}_{e,ii}^{z,0c}+\mathcal{M}_{e,ii}^{z,0d}\right) + \mathcal{M}_i^{z,1} + \sum_{e_2}\mathcal{M}_{e_2,ii}^{z,2} + \sum_{e_3}\mathcal{M}_{e_3,ii}^{z,3} + \sum_{e_4}\mathcal{M}_{e_4,ii}^{z,4}$$

## Bulk sub-residuals

**Gravity:**
$$\mathcal{M}_{e,ii}^{z,0a} = -\frac{2\Delta t\,St}{3}\,a_{ii,g_z}(e)$$

**Linear diffusion + time derivative:**
$$\mathcal{M}_{e,ii}^{z,0b} = \sum_{jj}\frac{2\Delta t}{3}\left[u_{l(jj)}a_{ii,jj}^{r,z} + w_{l(jj)}\left(a_{ii,jj}^{r,r}+2a_{ii,jj}^{z,z}\right)\right] + Re\sum_{jj}a_{ii,jj}\left[w_{l(jj)}-	frac{4}{3}w_{l(jj)}(t_{n-1})+	frac{1}{3}w_{l(jj)}(t_{n-2})\right]$$

**Nonlinear convection (ALE):** same structure as $r$-momentum with $w_{l(jj)}$ in place of $u_{l(jj)}$

**Pressure:**
$$\mathcal{M}_{e,ii}^{z,0d} = -\frac{2\Delta t}{3}\sum_{jj}p_{l^p(jj)}\,b_{jj,ii}^z(e)$$

## Free surface term ($\partial\Omega^1$)

$$\mathcal{M}_i^{z,1} = +\frac{2\Delta t\,\sigma^1(r_{J1})}{3Ca}\phi_i(r_{J1})m_z^{1,n} + \frac{2\Delta t\,\sigma^1(r_a)}{3Ca}\phi_i(r_a)m_z^1 + \sum_{e_1}\mathcal{M}_{e_1,ii}^{z,1}$$

$$\mathcal{M}_{e_1,ii}^{z,1} = \frac{2\Delta t}{3Ca}\sum_{jj}\sigma^1_{l_1(jj)}\,c_{jj,ii,t_z} - \frac{2\Delta t}{3}\sum_{jj}p^g_{l_1(jj)}\,c_{ii,jj,n_z}$$

*(no cross-derivative boundary terms unlike the $r$ case)*

## Solid surface term ($\partial\Omega^2$)

$$\mathcal{M}_{e_2,ii}^{z,2} = \sum_{jj}\frac{2\Delta t}{3}\left[Be\left(d_{ii,jj,t_r,t_z}\{u_{l_2(jj)}-u^s_{l_2(jj)}\}+d_{ii,jj,t_z,t_z}\{w_{l_2(jj)}-w^s_{l_2(jj)}\}\right) - \frac{\sigma^2_{l_2(jj)}}{2Ca}\,d_{ii,jj,t_z} + \lambda^2_{l_2(jj)}\,d_{ii,jj,n_z}\right]$$

## Axis ($\partial\Omega^3$) and separatrix ($\partial\Omega^4$) terms

$$\mathcal{M}_{e_3,ii}^{z,3} = \sum_{jj}\frac{2\Delta t}{3}\left(\lambda^3_{l_3(jj)}f_{ii,jj,n_z}+\gamma^3_{l_3(jj)}f_{ii,jj,t_z}\right)$$

$$\mathcal{M}_{e_4,ii}^{z,4} = \sum_{jj}\frac{2\Delta t}{3}\left(\lambda^4_{l_4(jj)}e_{ii,jj,n_z}+\gamma^4_{l_4(jj)}e_{ii,jj,t_z}\right)$$