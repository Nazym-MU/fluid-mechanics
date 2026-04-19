# KBC Residual — Kinematic Boundary Condition on Free Surface

Source: dimensionless KBC (2.44): $(v^{s1}-c)\cdot n^1 = 0$, scaled by $2\Delta t/3$ after BDF2 substitution for $c$.

## Final form

$$\mathcal{K}_i = \sum_{\substack{e_1 \\ i=l_1(e_1,ii)}}\mathcal{K}_{e_1,ii}$$

$$\mathcal{K}_{e_1,ii} = \sum_{jj}\left[c_{ii,jj,n_r}(e_1)\left(\frac{2\Delta t}{3}u^{s1}_{l_1(jj)} - r^c_{l_1(jj)} + \frac{4}{3}r^c_{l_1(jj)}(t_{n-1}) - \frac{1}{3}r^c_{l_1(jj)}(t_{n-2})\right) + c_{ii,jj,n_z}(e_1)(\ldots z	ext{ version}\ldots)\right]$$

The ALE mesh velocity $c$ is expressed via BDF2 on the nodal positions $r^c$, $z^c$.

## Jacobian entries

| Derivative | Result |
|------------|--------|
| $\partial_{u_q^{s1}}\mathcal{K}_i$ | $\sum_{e_1}\frac{2\Delta t}{3}c_{ii,jj,n_r}(e_1)\big\|_{q=l_1(jj)}$ |
| $\partial_{w_q^{s1}}\mathcal{K}_i$ | $\sum_{e_1}\frac{2\Delta t}{3}c_{ii,jj,n_z}(e_1)\big\|_{q=l_1(jj)}$ |
| $\partial_{h_q}\mathcal{K}_{e_1,ii}$ | involves $\partial_{h_q}c_{ii,jj,n_r}$, $\partial_{h_q}c_{ii,jj,n_z}$, and $\partial_{h_q}r^c_{l_1(jj)}$, $\partial_{h_q}z^c_{l_1(jj)}$ (spine geometry derivatives) |

Note: $\mathcal{K}_i$ depends only on $u_q^{s1}$, $w_q^{s1}$, and $h_q$.

See [[Element integrals]], [[Boundary conditions at the free surface]], [[System Jacobian]]