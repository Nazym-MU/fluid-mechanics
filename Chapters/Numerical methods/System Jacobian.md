**The goal of the entire FEM framework.** Newton's method solves $\mathcal{R}(\mathbf{x})=0$ using the update $\mathbf{x}\leftarrow\mathbf{x} - J^{-1}\mathcal{R}$, where $J = \partial\mathcal{R}/\partial\mathbf{x}$.
## Residual vector
$$\mathcal{R} = \left(\hat{\mathcal{M}}^r,\; \hat{\mathcal{M}}^z,\; \hat{\mathcal{C}},\; \hat{\mathcal{K}},\; \hat{\mathcal{I}}\right)^T$$
Sources: [[r-momentum residual (final form)]], [[z-momentum residual (final form)]], [[Continuity residual]], [[KBC residual]], [[I2 residual]]
(Full system also includes [[SC1 residual]], [[SC2 residual]] and surface transport equations, but the core Jacobian block is as below.)
## Block structure
$$J = \begin{bmatrix} \partial_u\hat{\mathcal{M}}^r & \partial_w\hat{\mathcal{M}}^r & \partial_p\hat{\mathcal{M}}^r & \partial_{\lambda^2}\hat{\mathcal{M}}^r & \partial_{\lambda^3}\hat{\mathcal{M}}^r & \partial_{\gamma^3}\hat{\mathcal{M}}^r & \partial_h\hat{\mathcal{M}}^r \\ \partial_u\hat{\mathcal{M}}^z & \partial_w\hat{\mathcal{M}}^z & \partial_p\hat{\mathcal{M}}^z & \partial_{\lambda^2}\hat{\mathcal{M}}^z & \partial_{\lambda^3}\hat{\mathcal{M}}^z & \partial_{\gamma^3}\hat{\mathcal{M}}^z & \partial_h\hat{\mathcal{M}}^z \\ \partial_u\hat{\mathcal{C}} & \partial_w\hat{\mathcal{C}} & 0 & 0 & 0 & 0 & \partial_h\hat{\mathcal{C}} \\ \partial_u\hat{\mathcal{K}} & \partial_w\hat{\mathcal{K}} & 0 & 0 & 0 & 0 & \partial_h\hat{\mathcal{K}} \\ \partial_u\hat{\mathcal{I}} & \partial_w\hat{\mathcal{I}} & 0 & 0 & 0 & 0 & \partial_h\hat{\mathcal{I}} \end{bmatrix}$$
Many blocks are zero: continuity, KBC, and impermeability do not depend on $p$, $\lambda$, or $\gamma$.
## Key non-zero block entries

### Row 1 ($\hat{\mathcal{M}}^r$)

$$(\partial_u\hat{\mathcal{M}}^r)_{i,q} = \sum_e\sum_{\substack{i=l(e,ii)\\q=l(e,kk)}}\left\{Re\sum_{jj}u_{l(jj)}a_{ii,kk,jj}^r + \sum_{jj}\left[ReA_{ii,jj}+2a_{ii,jj}^{r,r}+a_{ii,jj}^{z,z}\right]\right\} + \sum_{e_2}Be\,d_{t_r,t_r,ii,jj}$$

$$(\partial_w\hat{\mathcal{M}}^r)_{i,q} = \sum_e Re\,u_{l(jj)}a_{ii,kk,jj}^z + \sum_e a_{ii,jj}^{z,r} + \sum_{e_2}Be\,d_{t_r,t_z,ii,jj}$$

$$(\partial_p\hat{\mathcal{M}}^r)_{i,q} = -b_{jj,ii}^r(e)\big|_{q=l^p(e,jj)}$$

$$(\partial_{\lambda^2}\hat{\mathcal{M}}^r)_{i,q} = d_{ii,jj,n_r}(e_2)$$

$$(\partial_h\hat{\mathcal{M}}^r)_{i,q} = \sum_e\sum_{jj,q=S(e,qq)}\left[u_{l(jj)}\left(Re\sum_{kk}(\cdots)\partial_h a + 2\partial_h a^{r,r}+\partial_h a^{z,z}\right)+w_{l(jj)}\partial_h a^{z,r}\right] + \sum_e p_{l^p(jj)}\partial_h b^r + \sum_{e_1}\frac{\sigma^1_{l_1(jj)}}{Ca}\partial_h c^s_{t_r} + \sum_{e_2}Be\,(\ldots\partial_h d\,	ext{terms}) + \sum_{e_3}(\ldots\partial_h f\,	ext{terms})$$

### Row 2 ($\hat{\mathcal{M}}^z$) — analogous

$$(\partial_u\hat{\mathcal{M}}^z)_{i,q} = \sum_e Re\,w_{l(jj)}a_{ii,kk,jj}^r + \sum_e a_{ii,jj}^{r,z} + \sum_{e_2}Be\,d_{t_r,t_z,ii,jj}$$

$$(\partial_w\hat{\mathcal{M}}^z)_{i,q} = \sum_e\left[\sum_{jj}\left(ReA_{ii,jj}+2a_{ii,jj}^{z,z}+a_{ii,jj}^{r,r}\right)+Re\,w_{l(jj)}a_{ii,kk,jj}^z\right]+\sum_{e_2}Be\,d_{t_z,t_z,ii,jj}$$

$$(\partial_p\hat{\mathcal{M}}^z)_{i,q} = -b_{jj,ii}^z(e)\big|_{q=l^p(e,jj)}$$

$$(\partial_{\lambda^2}\hat{\mathcal{M}}^z)_{i,q} = d_{ii,jj,n_z}(e_2), \quad (\partial_{\lambda^3}\hat{\mathcal{M}}^z)_{i,q} = f_{ii,jj,n_z}(e_3), \quad (\partial_{\gamma^3}\hat{\mathcal{M}}^z)_{i,q} = f_{ii,jj,t_z}(e_3)$$

### Row 3 ($\hat{\mathcal{C}}$)

$$(\partial_u\hat{\mathcal{C}})_{i,q} = b_{ii,jj}^r(e), \quad (\partial_w\hat{\mathcal{C}})_{i,q} = b_{ii,jj}^z(e), \quad (\partial_h\hat{\mathcal{C}})_{i,q} = \sum_e\sum_{jj}\left[u_{l(jj)}\partial_{h_q}b_{ii,jj}^r + w_{l(jj)}\partial_{h_q}b_{ii,jj}^z\right]$$

### Row 4 ($\hat{\mathcal{K}}$)

$$(\partial_{u^{s1}}\hat{\mathcal{K}})_{i,q} = \frac{2\Delta t}{3}c_{ii,jj,n_r}(e_1), \quad (\partial_{w^{s1}}\hat{\mathcal{K}})_{i,q} = \frac{2\Delta t}{3}c_{ii,jj,n_z}(e_1)$$

### Row 5 ($\hat{\mathcal{I}}$)

$$(\partial_{u^{s2}}\hat{\mathcal{I}})_{i,q} = d_{ii,jj,n_r}(e_2), \quad (\partial_{w^{s2}}\hat{\mathcal{I}})_{i,q} = d_{ii,jj,n_z}(e_2)$$

$$(\partial_h\hat{\mathcal{I}})_{i,q} = \sum_{jj}\left[\partial_{h_q}d_{ii,jj,n_r}(u^{s2}-u^s) + \partial_{h_q}d_{ii,jj,n_z}(w^{s2}-w^s)\right]$$

## Special cases

When $\partial\Omega^2$ is a straight horizontal line: $\partial_{\lambda^2}\hat{\mathcal{M}}^r = 0$

When $\partial\Omega^3$ is a straight vertical line: $\partial_{\gamma^3}\hat{\mathcal{M}}^r = 0$ and $\partial_{\lambda^3}\hat{\mathcal{M}}^z = 0$

See [[Element integrals]], [[System variables]], [[Residuals overview]]