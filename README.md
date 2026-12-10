# Eigenvalue methods

Numerical methods for finding eigenvalues and eigenvectors, applied to the vibration modes of a drum.

- **Power iteration** on the 1D discrete Laplacian, with a study of its geometric convergence rate (error curves, fitted rate vs. theoretical ratio λ₂/λ₁)
- **Sound of a drum**: eigenvalues and eigenmodes of the 2D discrete Laplacian
- **Inverse power iteration** and **deflation** to get the smallest eigenvalues and several eigenpairs

Everything is in [`eigenvalues.ipynb`](eigenvalues.ipynb) (written in French).

## Run
```bash
pip install numpy scipy matplotlib jupyter
jupyter notebook eigenvalues.ipynb
```
