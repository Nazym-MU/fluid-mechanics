The unknowns solved for at each Newton iteration. The system vector $\mathbf{x}$ collects:

| Symbol                    | Description                                                             | Location      |
| ------------------------- | ----------------------------------------------------------------------- | ------------- |
| $u_q$                     | $r$-velocity at node $q$                                                | bulk          |
| $w_q$                     | $z$-velocity at node $q$                                                | bulk          |
| $p_q$                     | pressure at node $q$                                                    | bulk          |
| $\sigma_q^1$              | surface tension on $\partial\Omega^1$                                   | free surface  |
| $\rho_q^{s1}$             | surface density on $\partial\Omega^1$                                   | free surface  |
| $v_q^{s1}$                | surface velocity on $\partial\Omega^1$                                  | free surface  |
| $\sigma_q^2$              | surface tension on $\partial\Omega^2$                                   | solid surface |
| $\rho_q^{s2}$             | surface density on $\partial\Omega^2$                                   | solid surface |
| $v_q^{s2}$                | surface velocity on $\partial\Omega^2$                                  | solid surface |
| $\lambda_q^3, \gamma_q^3$ | normal/tangential stress multipliers on $\partial\Omega^3$ (axis)       | axis          |
| $\lambda_q^4, \gamma_q^4$ | normal/tangential stress multipliers on $\partial\Omega^4$ (separatrix) | separatrix    |
| $h_q$                     | spine lengths (free surface shape DOFs)                                 | mesh          |


Velocity nodes use quadratic basis $\phi$; pressure nodes use linear basis $\psi$.

See [[Governing equations]], [[Non-dimensionalization]]