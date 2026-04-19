# I2 Residual — Impermeability on Liquid-Solid Interface

Source: dimensionless IC (2.51): $(v^{s2}-u^s)\cdot n^2=0$

## Final form

$$\mathcal{I}_i = \sum_{e_2}\mathcal{I}_{e_2,ii}$$

$$\mathcal{I}_{e_2,ii} = \sum_{jj}\left[d_{ii,jj,n_r}(e_2)\left(u^{s2}_{l_2(jj)}-u^s_{l_2(jj)}\right) + d_{ii,jj,n_z}(e_2)\left(w^{s2}_{l_2(jj)}-w^s_{l_2(jj)}\right)\right]$$

## Jacobian entries

| Derivative | Result |
|------------|--------|
| $\partial_{u_q^{s2}}\mathcal{I}_i$ | $\sum_{e_2} d_{ii,jj,n_r}(e_2)\big\|_{q=l_2(jj)}$ |
| $\partial_{w_q^{s2}}\mathcal{I}_i$ | $\sum_{e_2} d_{ii,jj,n_z}(e_2)\big\|_{q=l_2(jj)}$ |
| $\partial_{h_q}\mathcal{I}_{e_2,ii}$ | $\sum_{jj}\left[\partial_{h_{S_2(qq)}}d_{ii,jj,n_r}(u^{s2}_{l_2}-u^s_{l_2}) + \partial_{h_{S_2(qq)}}d_{ii,jj,n_z}(w^{s2}_{l_2}-w^s_{l_2})\right]$ |

Note: $\mathcal{I}_i$ depends only on $u_q^{s2}$, $w_q^{s2}$, and $h_q$ (solid velocity $u^s$ is given, not an unknown).

See [[Element integrals]], [[Boundary conditions at the liquid-solid interface]], [[System Jacobian]]