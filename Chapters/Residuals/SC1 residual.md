# SC1 Residual — Slip Condition on Free Surface

Source: dimensionless SC1 (2.47): $(v^{s1}-u)\cdot(I-n^1n^1)=\frac{1+4E_gB_g}{4B_g}
abla^s\sigma^1$

Let $\alpha_g = \frac{1+4E_gB_g}{4B_g}$.

## Final form (after IBP on surface gradient term)

$$\mathcal{S}_i^1 = \alpha_g\phi_i^1(r_c)\sigma^1(r_c) - \alpha_g\phi_i^1(r_a)\sigma^1(r_a) + \sum_{\substack{e_1 \\ i=l_1(e_1,ii)}}\mathcal{S}_{e_1,ii}^1$$

$$\mathcal{S}_{e_1,ii}^1 = \sum_{jj}\left[c_{ii,jj,t_r}\left(u^{s1}_{l_1(jj)}-u_{l_1(jj)}\right) + c_{ii,jj,t_z}\left(w^{s1}_{l_1(jj)}-w_{l_1(jj)}\right) + \alpha_g\,\sigma^1_{l_1(jj)}\,c^s_{jj,ii}\right]$$

where $c^s_{jj,ii}(e_1) = \int_{\partial\Omega_{e_1}^1}\phi^1_{l_1(jj)}\partial_s\phi^1_{l_1(ii)}$ and the boundary evaluation enforces the contact-line value.

## Jacobian entries

| Derivative | Result |
|------------|--------|
| $\partial_{u_q}\mathcal{S}_{e_1,ii}^1$ | $-c_{ii,jj,t_r}(e_1)\big\|_{q=l_1(jj)}$ |
| $\partial_{w_q}\mathcal{S}_{e_1,ii}^1$ | $-c_{ii,jj,t_z}(e_1)\big\|_{q=l_1(jj)}$ |
| $\partial_{u_q^{s1}}\mathcal{S}_{e_1,ii}^1$ | $c_{ii,jj,t_r}(e_1)\big\|_{q=l_1(jj)}$ |
| $\partial_{w_q^{s1}}\mathcal{S}_{e_1,ii}^1$ | $c_{ii,jj,t_z}(e_1)\big\|_{q=l_1(jj)}$ |
| $\partial_{\sigma_q^1}\mathcal{S}_{e_1,ii}^1$ | $\alpha_g\,c^s_{jj,ii}(e_1)\big\|_{q=l_1(jj)}$ |
| $\partial_{h_q}\mathcal{S}_{e_1,ii}^1$ | derivatives of $c_{ii,jj,t_r}$, $c_{ii,jj,t_z}$, $c^s_{jj,ii}$ w.r.t. $h_q$ |

See [[Element integrals]], [[Boundary conditions at the free surface]], [[System Jacobian]]