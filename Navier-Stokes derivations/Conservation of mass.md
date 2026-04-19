If more fluid flows **into** a cube than flows out, its density must increase. But for an **incompressible** fluid, density is constant → net flux must be zero.
## Derivation
Consider only x-components of velocity entering/leaving a cube centered at $(x_c, y_c, z_c)$:
$$\rho \iint v^1\!\left(x_c - \tfrac{\Delta}{2}, y, z\right) dy\,dz - \rho \iint v^1\!\left(x_c + \tfrac{\Delta}{2}, y, z\right) dy\,dz$$
Group into one integral and apply the **definition of derivative**:
$$= -\rho \iiint \partial_x v^1 \, dx\,dy\,dz$$
Same for $y$ and $z$ faces. Combining all three:
$$\iiint \left(\partial_x v^1 + \partial_y v^2 + \partial_z v^3\right) dx\,dy\,dz = 0$$
Since this must hold for **any** volume:
$$\boxed{\nabla \cdot \vec{v} = \partial_x v^1 + \partial_y v^2 + \partial_z v^3 = 0}$$
This is called the **divergence** of the velocity field.

## Physical meaning
- **Divergence = 0**: no net creation or destruction of mass at any point
- Constraint that must hold everywhere for an incompressible fluid

## Related notes

- [[Stress tensor]]
- [[Conservation of momentum]]