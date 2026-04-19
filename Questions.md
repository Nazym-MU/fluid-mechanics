Actually, here's the link: https://docs.google.com/document/d/1iwnme582YqA0g2uE0v8tTesyRRyR1QMgDWvK0VLB7I8/edit?usp=sharing

---
- Confirm the difference between the r-momentum and z-momentum equations
- What should I skip?
- Are slip condition and no slip condition the same thing?
	- No-slip condition – fluid sticks to the solid
	- Slip condition – 
	- If they are not the same, then where do we implement the no-slip condition? If it is not implemented, is it because the droplet spreads and it doesn't stick to the surface or what?
- General workflow:
	- Define the conservation laws, boundary conditions, non-dimensionalize
	- Goal: derive the System Jacobian
		- Mr (r-momentum) – r-component of the Navier-Stokes
		- Mz (z-momentum) – z-component of the Navier-Stokes
		- C (continuity) – conservation of mass ($\nabla \cdot u = 0$)
		- K (kinematic boundary condition) – fluid doesn't cross the surface
		- I (impermeability) – fluid doesn't cross the boundary
	- Use Galerkin method to define as sums, split surface into triangles with 6 velocity nodes and 3 pressure nodes, using the V6P3 Taylor-Hood master element.
	- Use Gaussian quadrature