# SC2 Residual — Slip Condition on Liquid-Solid Interface

Source: dimensionless SC2 (2.52): $\left(v^{s2}-\frac{1}{2}(u+u^s)\right)\cdot(I-n^2n^2) = E_s
abla^s\sigma^2$

## Final form

$$\mathcal{S}_i^2 = E_s\phi_i^2(r_c)\,\sigma^2(r_c) - E_s\phi_i^2(r_o)\,\sigma^2(r_o) + \sum_{\substack{e_2 \\ i=l_2(e_2,ii)}}\mathcal{S}_{e_2,ii}^2$$

$$\mathcal{S}_{e_2,ii}^2 = \sum_{jj}\left[d_{ii,jj,t_r}\!\left(u_{l_2(jj)}^{s2}-	frac{1}{2}u_{l_2(jj)}-	frac{1}{2}u_{l_2(jj)}^s\right) + d_{ii,jj,t_z}\!\left(w_{l_2(jj)}^{s2}-	frac{1}{2}w_{l_2(jj)}-	frac{1}{2}w_{l_2(jj)}^s\right) + E_s\,\sigma^2_{l_2(jj)}\,d_{jj,ii}^s\right]$$

## Jacobian entries

| Derivative | Result |
|------------|--------|
| $\partial_{u_q}\mathcal{S}_{e_2,ii}^2$ | $-	frac{1}{2}d_{ii,jj,t_r}\big\|_{q=l_2(jj)}$ |
| $\partial_{w_q}\mathcal{S}_{e_2,ii}^2$ | $-	frac{1}{2}d_{ii,jj,t_z}\big\|_{q=l_2(jj)}$ |
| $\partial_{u_q^{s2}}\mathcal{S}_{e_2,ii}^2$ | $d_{ii,jj,t_r}\big\|_{q=l_2^2(jj)}$ |
| $\partial_{w_q^{s2}}\mathcal{S}_{e_2,ii}^2$ | $d_{ii,jj,t_z}\big\|_{q=l_2^2(jj)}$ |
| $\partial_{\sigma_q^2}\mathcal{S}_{e_2,ii}^2$ | $E_s\,d_{jj,ii}^s\big\|_{q=l_2^2(jj)}$ |
| $\partial_{h_q}\mathcal{S}_{e_2,ii}^2$ | derivatives of $d_{ii,jj,t_r}$, $d_{ii,jj,t_z}$, $d_{jj,ii}^s$ w.r.t. $h_q$ |

See [[Element integrals]], [[Boundary conditions at the liquid-solid interface]], [[System Jacobian]]