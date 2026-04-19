Total momentum of a fluid volume: $\rho \iiint v^1 \, dx\,dy\,dz$
Momentum can change due to:
1. **Forces** pushing on the fluid ($F/\Delta t$)
2. **Momentum flux**: incoming fluid has higher velocity than outgoing fluid
$$\frac{\partial}{\partial t}\!\left(\rho \iiint v^1 \, dx\,dy\,dz\right) = 	ext{pressure forces} + 	ext{viscous forces} + 	ext{momentum flux}$$
We can pass the time derivative inside the integral because the domain is fixed.
## Derivation (x-component)
**Pressure contribution** (from left face, ignoring gravity):

$$\iint \begin{pmatrix}1\\0\\0\end{pmatrix} \cdot P\begin{pmatrix}-1\\0\\0\end{pmatrix} dy\,dz \implies \iiint -P_x + 2\rho
u \partial_{xx} v^1 \, dx\,dy\,dz$$
**Momentum flux** (x-component carried across each face):
- x-face: $-\rho \iiint \partial_x (v^1)^2 \, dx\,dy\,dz$
- y-face: $-\rho \iiint (\partial_y v^1 v^2 + v^1 \partial_y v^2) \, dy\,dx\,dz$
- z-face: $-\rho \iiint (\partial_z v^1 v^3 + v^1 \partial_z v^3) \, dz\,dx\,dy$
After combining all triple integrals:
$$\iiint \left[-P_x + \rho\nu(\partial_{xx}v^1 + \partial_{yy}v^1 + \partial_{zz}v^1) + \rho\nu\partial_x(\underbrace{\partial_x v^1 + \partial_y v^2 + \partial_z v^3}_{=0 \text{ by continuity}})\right] dx\,dy\,dz$$
The divergence term vanishes! Therefore:

$$\boxed{\rho \iiint \partial_t v^1 \, dx\,dy\,dz = \iiint \left(-P_x + \rho
u \Delta v^1\right) dx\,dy\,dz}$$

## Final form (Navier-Stokes)

$$\boxed{\vec{u}_t + \vec{u} \cdot \nabla\vec{u} = \nabla\!\left(-\frac{p}{\rho}\right) + \nu \Delta \vec{u} + \vec{g}, \quad z \leq \eta(x,y,t)}$$
$$\nabla \cdot \vec{u} = 0$$
where $\nabla\vec{u}$ is the **Jacobian** of $\vec{u}$ (each row is a gradient).
- **$\vec{u}_t$**: local acceleration (rate of change at a fixed point)  
- **$\vec{u} \cdot \nabla\vec{u}$**: convective acceleration (due to moving to a new position)  
- **$-\nabla p/\rho$**: pressure gradient force  
- **$\nu \Delta \vec{u}$**: viscous diffusion (Laplacian of velocity)
## Matrix form
$$\begin{pmatrix}u^1_t \\ u^2_t \\ u^3_t\end{pmatrix} + \underbrace{\begin{bmatrix}u^1_x & u^1_y & u^1_z \\ u^2_x & u^2_y & u^2_z \\ u^3_x & u^3_y & u^3_z\end{bmatrix}}_{\text{Jacobian}} \begin{pmatrix}u^1\\u^2\\u^3\end{pmatrix} = \cdots$$
## No-slip boundary condition
Molecules very close to a solid wall are attached to it → $\vec{u} = 0$ at the wall. Requires a lot of force to remove a particle attached to a solid.
## Flux of mass vs flux of momentum
- **Flux of mass** = density $\times$ velocity
- **Flux of momentum** = density $\times$ velocity $\times$ velocity component
## Related notes
- [[Stress tensor]]
- [[Conservation of mass]]
- [[Kinematic boundary condition]]
- [[Governing equations]]