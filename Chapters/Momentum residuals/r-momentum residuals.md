Important bit is the approximations 4.66 – 4.80: [[Galerkin approximations]]
[[r-momentum Jacobian terms]]
Summary:


$$\mathcal{M}_i^r = -\frac{2\Delta_t}{3}\frac{\sigma^1(r_{J^1}, z_{J^1})\phi_i(r_{J^1}, z_{J^1})m_r^{1,n}(r_{J^1}, z_{J^1})}{Ca} + \frac{2\Delta_t}{3}\frac{\sigma^1(r_a, z_a)\phi_i(r_a, z_a)m_r^1(r_a, z_a)}{Ca}$$

$$+ \sum_{\substack{e=1 \ i=l(e,ii)}}^{\bar{n}_\text{el}} \mathcal{M}_{e,ii}^{r,0a} + \sum_{\substack{e=1 \ i=l(e,ii)}}^{\bar{n}_\text{el}} \mathcal{M}_{e,ii}^{r,0b} + \sum_{\substack{e=1 \ i=l(e,ii)}}^{\bar{n}_\text{el}} \mathcal{M}_{e,ii}^{r,0c} + \sum_{\substack{e=1 \ i=l(e,ii)}}^{\bar{n}_\text{el}} \mathcal{M}_{e,ii}^{r,0d}$$

$$+ \sum_{\substack{e_1=1 \ i=l_1(e,ii)}}^{\bar{n}_\text{el}^1} \mathcal{M}_{e_1,ii}^{r,1} + \sum_{\substack{e_2=1 \ i=l_2(e,ii)}}^{\bar{n}_\text{el}^2} \mathcal{M}_{e,ii}^{r,2} + \sum_{\substack{e_3=1 \ i=l_3(e,ii)}}^{\bar{n}_\text{el}^3} \mathcal{M}_{e_3,ii}^{r,3} + \sum_{\substack{e_4=1 \ i=l_4(e,ii)}}^{\bar{n}_\text{el}^4} \mathcal{M}_{e_4,ii}^{r,4}$$

where

$$\mathcal{M}_{e,ii}^{r,0a} = -\frac{2\Delta_t St}{3} a_{ii,g_r}(e),$$

$$\mathcal{M}_{e,ii}^{r,0b} = \sum_{jj=1}^{n_v^e} \left( \frac{2\Delta_t}{3} \left\{ w_{l(e,jj)} a_{ii,jj}^{z,r}(e) + u_{l(e,jj)} \left[ 2a_{ii,jj}^{r,r}(e) + a_{ii,jj}^{z,z}(e) \right] \right\} \right.$$

$$\left. + Re, a_{ii,jj}(e) \left[ a_n u_{l(e,jj)} - a_{n-1} u_{l(e,jj)}(t_{n-1}) + a_{n-2} u_{l(e,jj)}(t_{n-2}) \right] \right),$$

$$\mathcal{M}_{e,ii}^{r,0c} = \sum_{jj=1}^{n_v^e} Re, u_{l(e,jj)} \left\{ \frac{2\Delta_t}{3} \sum_{kk=1}^{n_v^e} \underbrace{\left[ u_{l(e,kk)} a_{ii,kk,jj}^r(e) + w_{l(e,kk)} a_{ii,kk,jj}^z(e) \right]}_{A_{ii,jj}(e)} \right.$$

$$- \underbrace{\sum_{kk=1}^{n_v^e} a_{ii,kk,jj}^r(e) \left[ a_n r_{l(e,kk)}^c - a_{n-1} r_{l(e,kk)}^c(t_{n-1}) + a_{n-2} r_{l(e,kk)}^c(t_{n-2}) \right]}_{B_{ii,jj}(e)}$$

$$\left. - \underbrace{\sum_{kk=1}^{n_v^e} a_{ii,kk,jj}^z(e) \left[ a_n z_{l(e,kk)}^c - a_{n-1} z_{l(e,kk)}^c(t_{n-1}) + a_{n-2} z_{l(e,kk)}^c(t_{n-2}) \right]}_{C_{ii,jj}(e)} \right\},$$

$$\mathcal{M}_{e,ii}^{0,d} = \sum_{jj=1}^{n_p^e} -\frac{2\Delta_t}{3} p_{l^p(e,jj)} b_{jj,ii}^r(e).$$

For boundary 1 we have

$$\mathcal{M}_{e,ii}^{r,1} = \sum_{jj=1}^{n_v^{1,e_1}} \frac{2\Delta_t}{3} \left\{ \frac{2\Delta_t}{3Ca} \sum_{j=1}^{n_v} \tilde{\sigma}_j^1 c_{jj,ii,t_r}^s(e_1) - p_{l_1^1(e_1,jj)}^g c_{ii,jj,n_r}(e_1) - u_j c_{ii,jj,n_r}^r - w_j c_{ii,jj,n_z}^r \right\};$$

for boundary 2

$$\mathcal{M}_{e,ii}^{r,2} = \sum_{jj=1}^{n_v^{2,e_2}} \left\{ \frac{2\Delta_t}{3} \lambda_{l_2^2(e_2,jj)}^2 d_{ii,jj,n_r}(e_2) \right\}$$

$$+ \left(\frac{1+4Be,Ca,Es}{6Ca,Es}\right) \Delta_t \left[ u_{l_2(e_2,jj)} d_{ii,jj,t_r,t_r}(e_2) + w_{l_2(e_2,jj)} d_{ii,jj,t_r,t_z}(e_2) \right]$$

$$+ \left(\frac{1-4Be,Ca,Es}{6Ca,Es}\right) \Delta_t \left[ u_{l_2^s(e_2,jj)}^s d_{ii,jj,t_r,t_r}(e_2) + w_{l_2^s(e_2,jj)}^s d_{ii,jj,t_r,t_z}(e_2) \right]$$

$$- \frac{\Delta_t}{3Ca,Es} \left[ u_{l_2^s(e_2,jj)}^{s2} d_{ii,jj,t_r,t_r}(e_2) + w_{l_2^s(e_2,jj)}^{s2} d_{ii,jj,t_r,t_z}(e_2) \right]$$

$$\left. - \frac{2\Delta_t}{3} \sum_{j=1}^{n_v} u_j d_{ii,jj,n_r}^r - \frac{2\Delta_t}{3} \sum_{j=1}^{n_v} w_j d_{ii,jj,n_z}^r \right\};$$

for boundary 3

$$\mathcal{M}_{e,ii}^{r,3} = \sum_{jj=1}^{n_v^{3,e_3}} \frac{2\Delta_t}{3} \left[ \lambda_{l_3^3(e_3,jj)}^3 f_{ii,jj,n_r}(e_3) + \gamma_{l_3^3(e_3,jj)}^3 f_{ii,jj,t_r}(e_3) - \frac{2\Delta_t}{3} \sum_{j=1}^{n_v} u_j f_{ii,jj,n_r}^r - \frac{2\Delta_t}{3} \sum_{j=1}^{n_v} w_j f_{ii,jj,n_z}^r \right].$$

and for boundary 5

$$\mathcal{M}_{e,ii}^{r,5} = \sum_{jj=1}^{n_v^{5,e_5}} \frac{2\Delta_t}{3} \left[ \lambda_{l_5^5(e_3,jj)}^5 e_{ii,jj,n_r}(e_5) + \gamma_{l_5^5(e_5,jj)}^5 e_{ii,jj,t_r}(e_5) - \frac{2\Delta_t}{3} \sum_{j=1}^{n_v} u_j e_{ii,jj,n_r}^r - \frac{2\Delta_t}{3} \sum_{j=1}^{n_v} w_j e_{ii,jj,n_z}^r \right].$$