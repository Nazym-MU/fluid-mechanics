
At the free surface: tension $\tau$ acts **along** the surface. What is the **normal force** due to curvature?
The inward components of the tension tensor add up → **normal force**.
## FBD derivation (1D)
For a small segment of free surface length $L$ with contact angle $\theta$:
$$\rho L a_{cm} = \rho L g_n + \tau \frac{\sin(\theta(L)) - \sin(\theta(0))}{L}$$

Take limit $L \to 0$:
$$\rho a_{cm} = \rho g_n + \tau \frac{\partial \sin(\theta(L))}{\partial L}\bigg|_{L=0}$$
Since $\cos(\theta(0)) \approx 1$ near $L=0$: $\frac{\partial \sin \theta}{\partial L} = \theta'(L)$
## Curvature formula
For a curve $\eta(x)$:
$$\theta = \arctan(\eta') \implies \frac{\partial \theta}{\partial L} = \frac{\eta''}{(1+(\eta')^2)^{3/2}}$$
This is the **curvature** $\kappa$ of the curve:
- Take the tangent to the curve at every point
- Measure the angle relative to a reference
- Derivative of that angle with respect to arc length = curvature
The derivative is with respect to **arc length** → independent of reference frame (invariant).
## Key result

$$\boxed{\frac{\partial	\theta}{\partial L} = \frac{\eta''}{(1+(\eta')^2)^{3/2}} = \kappa}$$
The normal pressure jump across the interface is $	au \kappa$ (Laplace pressure).
## Related notes
- [[Boundary conditions at the free surface]]
- [[Kinematic boundary condition]]
- [[Governing equations]]