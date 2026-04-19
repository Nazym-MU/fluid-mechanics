## Definition
$$\text{stress} = \frac{F}{A}, \quad F = \frac{\int \vec{\sigma} \, dA}{A} \quad \text{(mean force)}$$
A stress vector on a face with normal $\hat{n}$ has **3 components** (one per direction). Since there are 3 faces, we need **9 components** total → a 3×3 **stress tensor** $\mathbf{P}$.

$$\mathbf{P} = \begin{pmatrix} \tau_{xx} & \tau_{yx} & \tau_{zx} \\ 	\tau_{xy} & 	\tau_{yy} & 	\tau_{zy} \\ \tau_{xz} & 	\tau_{yz} & 	\tau_{zz} \end{pmatrix}$$

The stress vector on a surface with outward normal $\hat{n}$ is: $\vec{\tau}_{\hat{n}} = \mathbf{P} \cdot \hat{n}$
## Symmetry of the stress tensor
Consider the cube shrinking to a thin slab ($\Delta y \to 0$). Torque balance requires:

$$\tau_{yx} \Delta z \Delta x + \tau_{-yx} \Delta z \Delta x = 0 \implies \tau_{yx} = \tau_{xy}$$
More generally, from the **angular momentum equation** (taking limit as cube size → 0, inertia → 0 faster than torques):
$$t_1 + t_2 = I\alpha \xrightarrow[\Delta \to 0]{} 0 \implies \mathbf{P} \text{ is symmetric}$$

So only 6 independent components out of 9.
## Pyramid case
For an arbitrary surface with unit normal $\hat{n} = (\cos	\theta_x, \cos	\theta_y, \cos	\theta_z)$:
$$\begin{pmatrix} \tau_{\hat{n}x} \\ \tau_{\hat{n}y} \\ \tau_{\hat{n}z} \end{pmatrix} = \begin{bmatrix} \tau_{xx} & \tau_{yx} & \tau_{zx} \\ \tau_{xy} & \tau_{yy} & \tau_{zy} \\ \tau_{xz} & \tau_{yz} & \tau_{zz} \end{bmatrix} \begin{pmatrix} \cos \theta_x \\ \cos \theta_y \\ \cos	\theta_z \end{pmatrix}$$

Taking limit $d \to 0$ (pyramid height → 0), inertia term vanishes: **with the stress tensor you can compute the stress vector for any surface orientation**.

## Decomposition: Pressure + Deviatoric

**Pressure** = average of normal stresses (trace of $\mathbf{P}$ divided by 3):

$$P = \frac{\tau_{xx} + \tau_{yy} + \tau_{zz}}{3}$$

- Invariant under basis changes (scalar quantity) → Pascal's Law: pushes equally in all directions
- Does not depend on fluid motion

**Stress tensor split:**

$$\mathbf{P} = \underbrace{-P\mathbf{I}}_{\text{isotropic (static)}} + \underbrace{\rho \nu \begin{bmatrix} 2\partial_x v^x & \partial_x v^y + \partial_y v^x & \cdots \\ \cdots & 2\partial_y v^y & \cdots \\ \cdots & \cdots & 2\partial_z v^z \end{bmatrix}}_{\text{deviatoric (viscous)}}$$

where:
- $\nu = \mu/\rho$ — **kinematic viscosity** (how fluid flows under gravity/momentum)
- $\mu$ — **dynamic viscosity** (force needed to make layers slide past each other) = shear stress / shear rate

## Off-diagonal elements: shear stress

For a board dragged in the $+y$ direction:

$$\frac{F}{A} = \mu \frac{\partial v_x}{\partial y} \implies \tau_{y(-x)} \propto \frac{V}{h}$$

The profile of velocity is **linear** (applying more force → steeper gradient, still linear).  
Shear force acts **parallel** to the surface; shear force is max at 45°.

For a **Newtonian, incompressible, isothermal** fluid:

$$\tau_{xy} = 2\mu \partial_n v^\eta \quad \text{(where } \eta 	\text{ is any direction)}$$

$$\tau_{\hat{n}\hat{n}} = 2\mu \partial_n v^\eta \quad \text{(diagonal element in rotated frame = off-diagonal in original frame)}$$

## Key insight

If you know **how the fluid is moving**, you know **what the stresses are**: $\mathbb{P} \cdot \hat{n} = [\tau_x, \tau_y, \tau_z]^T$ — stresses applied on a chunk of fluid by a neighboring chunk.

## Related notes

- [[Conservation of mass]]
- [[Conservation of momentum]]
- [[Governing equations]]