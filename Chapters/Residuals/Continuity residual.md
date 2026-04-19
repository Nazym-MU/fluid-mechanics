# Continuity Residual

Source: governing equation $\partial_r u + \partial_z w = 0$, tested with pressure basis $\psi_i$.

## Final form

$$\mathcal{C}_i = \sum_{e}\mathcal{C}_{e,ii}, \qquad \mathcal{C}_{e,ii} = \sum_{jj=1}^{n_v^e}\left[u_{l(e,jj)}\,b_{ii,jj}^r(e) + w_{l(e,jj)}\,b_{ii,jj}^z(e)\right]$$

where $b_{ii,jj}^r(e)=\int_{\Omega_e}\psi_{l^p(e,ii)}\partial_r\phi_{l(e,jj)}$ and analogously for $z$.

## Jacobian entries

$$\partial_{u_q}\mathcal{C}_{e,ii} = b_{ii,jj}^r(e)\big|_{q=l(e,jj)}$$

$$\partial_{w_q}\mathcal{C}_{e,ii} = b_{ii,jj}^z(e)\big|_{q=l(e,jj)}$$

$$\partial_{h_q}\mathcal{C}_{e,ii} = \sum_{jj}\left[u_{l(e,jj)}\partial_{h_{S(e,qq)}}b_{ii,jj}^r + w_{l(e,jj)}\partial_{h_{S(e,qq)}}b_{ii,jj}^z\right]$$

Note: $\mathcal{C}_i$ depends only on $u_q$, $w_q$, and $h_q$.

See [[Element integrals]], [[System Jacobian]]