6-node curved triangle, 3 pressure nodes + 3 velocity-only nodes.
## Pressure basis $\psi$ (linear)
$$\psi_1=\frac{1+\eta}{2},\quad \psi_2=-\frac{\xi+\eta}{2},\quad \psi_3=\frac{1+\xi}{2}$$
## Velocity basis $\phi$ (quadratic, $\phi_k=\psi_k(2\psi_k-1)$ for corners, $\phi_k=4\psi_j\psi_l$ for midpoints)

$$\phi_1=\frac{\eta^2+\eta}{2},\quad \phi_2=\frac{\xi^2+\eta^2+2\xi\eta+\xi+\eta}{2},\quad \phi_3=\frac{\xi^2+\xi}{2}$$

$$\phi_4=(\xi+1)(\eta+1),\quad \phi_5=-(\xi+\eta)(\eta+1),\quad \phi_6=-(\xi+\eta)(\xi+1)$$

## Isoparametric map

$$r_e=\sum_{jj=1}^6 r_{e,jj}\phi_{jj}(\xi,\eta),\qquad z_e=\sum_{jj=1}^6 z_{e,jj}\phi_{jj}(\xi,\eta)$$

Element Jacobian of map:
$$J_e=\begin{bmatrix}\partial_\xi r_e & \partial_\eta r_e \\ \partial_\xi z_e & \partial_\eta z_e\end{bmatrix}$$

Physical-coordinate gradients via inverse Jacobian:
$$\partial_r\phi=\frac{(\partial_\eta z_e)\partial_\xi\phi - (\partial_\xi z_e)\partial_\eta\phi}{\det J_e},\quad \partial_z\phi=\frac{(\partial_\xi r_e)\partial_\eta\phi - (\partial_\eta r_e)\partial_\xi\phi}{\det J_e}$$

## $\partial_\xi\phi$ values

$\partial_\xi\phi_1=0$, $\partial_\xi\phi_2=\xi+\eta+\frac{1}{2}$, $\partial_\xi\phi_3=\xi+\frac{1}{2}$, $\partial_\xi\phi_4=\eta+1$, $\partial_\xi\phi_5=-\eta-1$, $\partial_\xi\phi_6=-2\xi-\eta-1$

## $\partial_\eta\phi$ values

$\partial_\eta\phi_1=\eta+\frac{1}{2}$, $\partial_\eta\phi_2=\xi+\eta+\frac{1}{2}$, $\partial_\eta\phi_3=0$, $\partial_\eta\phi_4=\xi+1$, $\partial_\eta\phi_5=-2\eta-\xi-1$, $\partial_\eta\phi_6=-\xi-1$

See [[Element integrals]], [[System Jacobian]]