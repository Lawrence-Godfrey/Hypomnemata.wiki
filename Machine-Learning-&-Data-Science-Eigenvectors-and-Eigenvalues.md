	`143wefsdzxc An **eigenvalue** represents how much a specific "characteristic vector" (eigenvector) is **stretched** or **shrunk** when transformed by a matrix. The direction of the vector doesn't change, only its length.
### The Problem: $Av = \lambda v$
For a square matrix $A$ , a vector $v$ , and a scalar number $\lambda$ (the eigenvalue):
*   **$A v$**: The matrix $A$ transforming the vector $v$ (rotating, shearing, scaling it).
*   **$\lambda v$**: The vector $v$ simply scaled by the number $\lambda$.

If $A$ acts on $v$ exactly like a simple scalar multiplication, then $v$ is an **eigenvector** and $\lambda$ is its **eigenvalue**.
## Eigenvectors
Most vectors change direction when you multiply them by a matrix (they get rotated or sheared). Eigenvectors are the specific directions where the matrix acting purely as a scalar. They do not rotate.

Think of eigenvectors as the "skeleton" or the "natural coordinate system" of the matrix. They show you the independent directions in which the matrix operates.
## Eigenvalues
The Eigenvalue tells you exactly what happens along that specific eigenvector's direction:
*   **$\lambda > 1$**: Expands/Stretches space in this direction.
*   **$0 < \lambda < 1$**: Compresses/Shrinks space in this direction.
*   **$\lambda < 0$**: Flips the direction (and then stretches/shrinks).