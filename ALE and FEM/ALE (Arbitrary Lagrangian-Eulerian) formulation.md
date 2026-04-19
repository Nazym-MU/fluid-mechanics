
|                | Eulerian                           | Lagrangian                                 |
| -------------- | ---------------------------------- | ------------------------------------------ |
| What is fixed? | Spatial coordinate $x$             | Reference coordinate $X$                   |
| You observe    | Flow past a fixed point            | A fluid particle moving with the flow      |
| Good for       | Fixed domains                      | Tracking interfaces                        |
| Problem        | Can't track moving boundaries well | Mesh distorts badly for large deformations |
## ALE
**Fix the reference coordinate** (computational domain $\Omega_0$), but allow the mesh to move **arbitrarily**
Define a mapping $\Phi: \Omega_0 	\times [0,T] \to \mathbb{R}^d$, $(X, t) \mapsto x(\mathcal{X}, t)$
**Mesh velocity**: $w = \frac{\partial \Phi}{\partial t}$

## The key formula (material derivative in ALE)
When riding a moving mesh node $x(t)$, the time derivative of a quantity $u$ is:
$$\frac{\partial u}{\partial t}\bigg|_X = \frac{\partial u}{\partial t}\bigg|_x + w \cdot \nabla_x u$$
- First term: change at a **fixed spatial point**
- Second term: change due to the **mesh moving** into new territory

In the 1D membrane problem: $f'(t) = \frac{\partial \eta}{\partial t}$ is what you have access to, but you need to subtract the transport due to mesh motion.

## Application: 1D elastic membrane
Goal: solve for height $\eta(x,t)$ of a membrane deformed by a pressing sphere. The PDE is:
$$\rho \partial_{tt} \eta = -\rho g + \frac{\tau}{\rho} \partial_{xx} \eta - P(x)$$

In **ALE formulation** (with mesh velocity $V$), using $u = \partial_t \eta$:

$$\boxed{\partial_t \eta = V\eta_x - u}$$
$$\boxed{\partial_t u = Vu_x + \frac{\tau}{\rho}\eta_{xx} - \frac{P}{\rho} - g}$$

The transport terms $V\partial_x(\cdot)$ appear because the mesh is moving.

## Non-dimensionalization
Before solving, introduce dimensionless variables (label dimensional ones with prime $'$):
- **Fr** — Froude number (dimensionless gravity)
- **We** — Weber number (surface tension)
- **$A_P$** — pressure coefficient

This keeps variables near 1 → avoids truncation errors, and a single solution applies to a whole family of problems with different scales but identical ratios.
## Time discretization: Implicit Euler

$$\frac{\eta^{k+1} - \eta^k}{\delta t} \approx -V\partial_x \eta^{k+1} + u^{k+1}$$
Sample the **future** point $(k+1)$ that's not yet known. More stable than explicit Euler.
## Related notes

- [[Galerkin method and weak form]]
- [[Conservation of momentum]]
- [[r-momentum residuals]]