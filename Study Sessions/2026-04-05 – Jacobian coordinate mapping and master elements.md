> **Session date:** 2026-04-05
> **Related notes:** [[System Jacobian]], [[Basis functions]], [[Element integrals]]

## Coordinate mapping and the master element

The finite element discretisation works in the physical domain described by the cylindrical coordinates $(r, z)$. But evaluating integrals element-by-element is far more convenient in a standardised, reference domain. The trick is to introduce a **master element** — a simple, fixed triangle in the $(\xi, \eta)$ coordinate system — and then map every real element in the mesh onto it.

For the V6P3 Taylor-Hood element used here, the master triangle carries **six velocity nodes** (quadratic $\phi$ basis functions) and **three pressure nodes** (linear $\psi$ basis functions). All element integrals (the $a$, $b$, $c$, $d$, $e$, $f$ building blocks in [[Element integrals]]) are ultimately evaluated on this master triangle using Gaussian quadrature, which is what makes the numerical scheme tractable.

## The Jacobian as a scaling factor

Switching from $(r, z)$ to $(\xi, \eta)$ requires the chain rule whenever a derivative with respect to the physical coordinates appears in a residual. For a generic field variable $v$:

$$\frac{\partial v}{\partial r} = \frac{\partial v}{\partial \xi}\frac{\partial \xi}{\partial r} + \frac{\partial v}{\partial \eta}\frac{\partial \eta}{\partial r}$$

The factors $\partial\xi/\partial r$, $\partial\xi/\partial z$, $\partial\eta/\partial r$, $\partial\eta/\partial z$ are the **entries of the inverse Jacobian** $J^{-1}$, where

$$J = \begin{bmatrix} \partial r/\partial\xi & \partial z/\partial\xi \\ \partial r/\partial\eta & \partial z/\partial\eta \end{bmatrix}$$

The determinant $\det J$ is the **scaling factor** that converts areas in the master domain to areas in the physical domain. It appears in every element integral as the $dA = \det J\, d\xi\, d\eta$ substitution. Geometrically, $\det J$ tells you how much a small patch of the master element is stretched or compressed when mapped to the real element — it is the local area ratio between the two coordinate systems.

## Connection to the block structure of the System Jacobian

The rows of the [[System Jacobian]] correspond to residuals: $(\hat{\mathcal{M}}^r,\, \hat{\mathcal{M}}^z,\, \hat{\mathcal{I}},\, \hat{\mathcal{K}},\, \hat{\mathcal{C}})$. The derivatives that fill each block are computed in the physical $(r,z)$ frame but, because the element integrals are assembled on the master element, the inverse Jacobian entries appear implicitly inside the $a$, $b$, $d$ integral definitions — this is why finding $J$ (and $J^{-1}$) is a prerequisite step before any Jacobian block can be evaluated numerically.
