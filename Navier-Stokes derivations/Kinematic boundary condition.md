Particles that **start on the free surface stay on the free surface**.
## Derivation
Define $F(x,y,z) = z - \eta(x,y,t)$ as the signed distance from the surface ($F=0$ on the surface).

For a particle $p$ that starts on the surface:
$$h_p(t) = F(x_p(t), y_p(t), z_p(t)) = 0 \quad \forall t$$

Take the time derivative using the chain rule:
$$\dot{h}_p(t) = \partial_x F \cdot \dot{x}_p + \partial_y F \cdot \dot{y}_p + \partial_z F \cdot \dot{z}_p + \partial_t F = 0$$

Since $F = z - \eta$: $\partial_x F = -\partial_x \eta$, $\partial_y F = -\partial_y \eta$, $\partial_z F = 1$, $\partial_t F = -\eta_t$

$$-\partial_x \eta \cdot u^1 - \partial_y \eta \cdot u^2 + u^3 - \eta_t = 0$$

$$\boxed{\eta_t = -u^1 \partial_x \eta - u^2 \partial_y \eta + u^3}$$

This is a **differential equation** that must hold for all particles starting at the surface.

Equivalently: $\eta_t = \vec{u} \cdot \nabla(z - \eta)$
## From the FEM notes
Kinematic condition: $\eta_t + \mathbf{u} \cdot \nabla(\eta - z) = 0$, evaluated at $z = \eta(x,y,t)$
## Related notes
- [[Conservation of momentum]]
- [[Boundary conditions at the free surface]]