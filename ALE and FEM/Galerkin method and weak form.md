**Strong form**: the PDE must hold **at every point**: $\rho\ddot{u} - \tau u_{xx} + \ldots = 0 \quad \forall x \in \Omega$
This requires $u$ to be twice continuously differentiable → restrictive.
## Weak (variational) formulation
Define a **residual operator** $R(u)$. Instead of enforcing $R(u) = 0$ everywhere, enforce that the residual is **orthogonal to a test space** $V$:
$$\int_\Omega \phi \cdot R(u) \, dx = 0 \quad \forall \phi \in V$$
- **Strong form** $\implies$ **Weak form**: if $R(u) = 0$ everywhere, it's certainly zero on average.
- **Weak form** $\implies$ **Strong form**: if the integral is zero for **every** test function $\phi$, then $R(u) = 0$ everywhere.
## Galerkin method
We cannot search an **infinite-dimensional** function space, so we choose a **finite-dimensional subspace** spanned by basis functions $\{\phi_1, \phi_2, \ldots, \phi_N\}$.
Approximate the solution as a linear combination:
$$\eta(x,t) = \sum_{i=1}^N a_i(t)\,\phi_i(x), \qquad u(x,t) = \sum_{i=1}^N \beta_i(t)\,\phi_i(x)$$
To find the best weights $a_j$, we test the error against each basis function. We need them to be **orthogonal**.
Analogy to quantum mechanics: $\int (\ldots)\phi_j \, dx$ is like an inner product, and $u(x) \approx \sum a_j \phi_j(x)$ is like reconstructing a state from amplitudes.
Testing against $N$ different functions, we get an $N 	\times N$ (or $2N 	\times 2N$ for two unknowns $\eta, u$) **matrix equation** for the coefficients $a$ and $\beta$.
A true solution must satisfy the integral equation for **every** test function → weighted average error must be zero over the support of each test function.
Because $\eta$ and $u$ are approximations, plugging them into the original equation leaves **residuals** — we minimize these residuals on average.
## Localized (hat) basis functions
Choose test functions that are **non-zero only in a small region** (hat functions): value is 1 at one node, 0 at all others. This makes the matrix **sparse** (most entries are zero).
$$\phi_j - \text{hat function centered at node } j$$
$$\phi_j^k - \text{coincides with } \phi_j \text{ on boundary } k, \text{ null elsewhere}$$
## Velocity vs pressure nodes
- $\phi_j$ — **velocity nodes** (evaluated at corners AND midpoints of edges → more nodes)
- $\psi_j$ — **pressure nodes** (evaluated only at corners)
- Fewer pressure nodes than velocity nodes: **pressure nodes ⊂ velocity nodes**
  - This is the **inf-sup condition** (LBB condition) for stability of mixed FEM
## Change of basis / ALE transport terms
When moving to ALE coordinates, the chain rule adds **transport terms**:
$$+V\partial_x \eta \quad \text{and} \quad +V\partial_x u$$
The Jacobian is the **transformation matrix** between the reference and physical configurations.