> **Session date:** 2026-04-05 (fourth session)
> **Related notes:** [[Study Sessions/2026-04-05 – Jacobian coordinate mapping and master elements|Session 1 – Jacobian and master elements]], [[Study Sessions/2026-04-05c – Five terms of the momentum residual|Session 3 – Momentum residual terms]]

## Why we differentiate det $J_e$

All physical integrals are computed on the fixed **master element** $E$ rather than the deforming physical element $\Omega_e$. The isoparametric map between the two requires a scaling factor — the Jacobian determinant — to account for the difference in area:

$$\int_{\Omega_e} f(r,z)\,d\Omega_e = \int_E f(\xi,\eta)\,|\det J_e|\,d\xi\,d\eta$$

Because the free surface moves, the physical mesh elements stretch and contract (governed by the spine heights $h_q$). This means $\det J_e$ is not constant — it changes with the mesh shape. To find the sensitivity of any physical law (e.g. conservation of momentum) to a change in mesh shape, the chain rule must be applied to this scaling factor. If $\det J_e$ were not differentiated, the solver would ignore the fact that stretching an element changes the amount of fluid — and thus momentum and mass — contained within it. This is why $\partial_{h_q}(\det J_e)$ terms appear throughout the $\partial_h$ columns of the [[System Jacobian]].
