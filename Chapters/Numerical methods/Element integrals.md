# Element Integrals (Shorthand)

All residuals and Jacobian entries are expressed in terms of these pre-computed integrals. The naming convention: **a, b** = triangular bulk elements; **c** = free surface $\partial\Omega^1$; **d** = solid surface $\partial\Omega^2$; **e** = separatrix $\partial\Omega^4$; **f** = axis $\partial\Omega^3$.

## Bulk triangular integrals

$$a_{ii,jj}(e) = \int_{\Omega_e} \phi_{l(e,ii)}\phi_{l(e,jj)}$$

$$a_{ii,jj}^r(e) = \int_{\Omega_e} \partial_r\phi_{l(e,ii)}\partial_r\phi_{l(e,jj)}, \quad a_{ii,jj}^z(e) = \int_{\Omega_e} \partial_z\phi_{l(e,ii)}\partial_z\phi_{l(e,jj)}$$

$$a_{ii,kk,jj}^r(e) = \int_{\Omega_e} \phi_{l(e,ii)}\phi_{l(e,kk)}\partial_r\phi_{l(e,jj)}, \quad a_{ii,kk,jj}^z(e) = \int_{\Omega_e} \phi_{l(e,ii)}\phi_{l(e,kk)}\partial_z\phi_{l(e,jj)}$$

$$b_{jj,ii}^r(e) = \int_{\Omega_e} \psi_{l^p(e,jj)}\partial_r\phi_{l(e,ii)}, \quad b_{jj,ii}^z(e) = \int_{\Omega_e} \psi_{l^p(e,jj)}\partial_z\phi_{l(e,ii)}$$

## Free surface line integrals ($\partial\Omega^1$, parameterized by $\xi$)

$$c_{jj,ii,t_r}(e_1) = \int_{\partial\Omega_{e_1}^1} t_r^1 \phi_{l_1(e_1,jj)}^1 \partial_s\phi_{l_1(e_1,ii)}^1$$

$$c_{ii,jj,n_r}(e_1) = \int_{\partial\Omega_{e_1}^1} \phi_{l_1(e_1,ii)}^1\phi_{l_1(e_1,jj)}^1 n_r^1$$

Numerically:
$$c_{jj,ii,t_r}(e_1) \approx \sum_p W_\ell(p)\frac{\partial_\xi r_{e_1}^1(p)}{J_{e_1}^1(p)}\phi_{jj}^1(p)\partial_\xi\phi_{ii}^1(p)$$

$$c_{ii,jj,n_r}(e_1) \approx \sum_p W_\ell(p)\frac{\partial_\xi z_{e_1}^1(p)}{J_{e_1}^1(p)}\phi_{ii}^1(p)\phi_{jj}^1(p)$$

## Solid surface line integrals ($\partial\Omega^2$, parameterized by $\eta$)

$$d_{ii,jj,t_r,t_r}(e_2) \approx \sum_p W_\ell(p)\frac{(\partial_\eta r_{e_2}^2)^2}{J_{e_2}^2}\phi_{ii}^2\phi_{jj}^2$$

$$d_{ii,jj,t_r,t_z}(e_2) \approx \sum_p W_\ell(p)\frac{(\partial_\eta r_{e_2}^2)(\partial_\eta z_{e_2}^2)}{J_{e_2}^2}\phi_{ii}^2\phi_{jj}^2$$

$$d_{ii,jj,n_r}(e_2) \approx \sum_p W_\ell(p)\frac{\partial_\eta z_{e_2}^2}{J_{e_2}^2}\phi_{ii}\phi_{jj}, \quad d_{ii,jj,n_z}(e_2) \approx -\sum_p W_\ell(p)\frac{\partial_\eta r_{e_2}^2}{J_{e_2}^2}\phi_{ii}\phi_{jj}$$

## Axis line integrals ($\partial\Omega^3$, parameterized by $\xi$)

$$f_{ii,jj,n_r}(e_3)\approx\sum_p \partial_\xi z_{e_3}^3\,\phi_{ii}\phi_{jj}, \quad f_{ii,jj,n_z}(e_3)\approx -\sum_p \partial_\xi r_{e_3}^3\,\phi_{ii}\phi_{jj}$$

## Jacobian of line element

$$J_{e_i}^i(p) = \sqrt{(\partial_{\xi_i}r_{e_i}^i)^2 + (\partial_{\xi_i}z_{e_i}^i)^2}$$

where $\xi_i = \xi$ for $i=1,3$ and $\xi_i=\eta$ for $i=2$.

See [[r-momentum residuals]], [[System Jacobian]]