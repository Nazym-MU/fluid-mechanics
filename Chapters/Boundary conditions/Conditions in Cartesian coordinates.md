bulk fluid velocity, the mesh velocity, and gravity: $u = (u, w), c = (u^c, w^c), \hat g = (\hat g_r, \hat g_z)$

r-momentum equation (radial coordinate – horizontal distance from the center axis):
$$Re\ \partial_t u + Re \ u\partial_r u + Re\ w\partial_z u - Re\ u^c\partial_r u - Re\ w^c\partial_z u - St\ \hat{g}_r - \boldsymbol{e}_r\cdot\nabla\cdot\boldsymbol{P} = 0$$
the $z$-momentum equation (axial coordinate – like y-axis):
$$Re\ \partial_t w + Re\ u\partial_r w + Re\ w\partial_z w - Re\ u^c\partial_r w - Re\ w^c\partial_z w - St\ \hat{g}_z - \boldsymbol{e}_z\cdot\nabla\cdot\boldsymbol{P} = 0$$
and the continuity equation (fluid is incompressible, e.g., if it squeezes horizontally, it must expand vertically by the same amount):
$$\partial_r u + \partial_z w = 0$$
which are subject to the KBC:
$$(u - u^c)n_r^1 + (w - w^c)n_z^1 = 0$$
on the free surface, where $\boldsymbol{n}^1 = (n_r^1, n_z^1)$, and to the IC
$$(u - u^s)n_r^2 + (w - w^s)n_z^2 = 0$$ on the solid surface, $\boldsymbol{n}^2 = (n_r^2, n_z^2)$. 

---
$e_r$ and $e_z$ are horizontal and vertical components of the stress tensor/pressure.