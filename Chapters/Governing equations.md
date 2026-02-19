All variables used: [[Variables]]
Navier-Stokes with ALE frame of reference:
- Equation for conservation of momentum: $$\partial_tu' + (u'-c')\cdot \nabla'u'=\frac{\partial'\cdot \boldsymbol{P}'}{\rho} + g\boldsymbol{\hat{g}}$$ Non-dimensionalized version: $$\frac{U^2}{L}\partial_tu + \frac{U^2}{L}u(u-c)\cdot \nabla u=\frac{\nu U\nabla\cdot \boldsymbol{P}}{L^2} + g\boldsymbol{\hat{g}}$$
	- u' - velocity of the fluid
	- c' - velocity of the ALE coordinates
	- P' is the stress tensor defined by $$\boldsymbol{P}' =\{ -p'\boldsymbol{I} + \rho\nu\left[ \nabla'u' + (\nabla'u')^T\right]\}$$Non-dimensionalized version: $$\boldsymbol{P} =\{ -p\boldsymbol{I} + \left[ \nabla u + (\nabla u)^T\right]\}$$
		- $\nu$ – the kinematic viscosity
- Equation for conservation of mass $$\nabla'\cdot u'=0$$
' for dimensional variables
Non-dimensional additions: $U$ – characteristic velocity, $L$ – characteristic length, $\rho \nu U/L$ – characteristic stress
[[Boundary conditions at the axis of symmetry]]
[[Boundary conditions at the free surface]]
[[Boundary conditions at the liquid-solid interface]]
[[Boundary conditions at contact line]]
[[Boundary conditions at the separatrix]]
[[Non-dimensionalization]]

