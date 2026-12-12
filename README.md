# MatrixMania

Author - **Mohammad Hasan Bin Abedin**

A single-file, dark-mode browser tool for linear algebra computations on two interactive matrices (**A** and **B**), built with vanilla HTML, CSS, and JavaScript without external libraries or backend dependencies[cite: 8].

## Features

* **Interactive Matrix Grids (1×1 up to 6×6)**
  * Adjust row and column counts independently for matrices **A** and **B** while preserving overlapping cell values[cite: 8].
  * Navigate cells using arrow keys, `Enter` to move down (`Ctrl/Cmd + Enter` to add a row), and `Backspace` on empty cells to move left[cite: 8].
  * Quick-fill presets for **Identity** (square matrices), **Random** (integers from -9 to 9), and **Zeros**[cite: 8].
  * Preloaded defaults on startup: a 3×3 tridiagonal matrix for **A** and a 3×3 identity matrix for **B**[cite: 8].
* **Linear Algebra Operations**
  * **Binary (A & B):** Addition (`A + B`), Subtraction (`A − B`), and Multiplication (`A · B`) with dimension validation[cite: 8].
  * **Unary (A):** Determinant (`det(A)`), Inverse (`A⁻¹`) via Gauss-Jordan elimination with partial pivoting, Transpose (`Aᵀ`), Rank (`rank(A)`) via row echelon reduction, Trace (`tr(A)`), Square (`A²`), and Real Eigenvalues (`λ`) using Le Verrier's characteristic polynomial and Durand-Kerner root finding[cite: 8].
* **Result Actions & Session History**
  * Displays matrices in bracketed grid notation along with scalar and eigenvalue outputs[cite: 8].
  * **Copy** exports matrix rows tab-separated (`\t`) with newline-separated rows (`\n`), scalars as formatted values, and vectors comma-separated[cite: 8].
  * **Push to A** / **Push to B** loads matrix results directly back into either input matrix and updates its dimensions[cite: 8].
  * Keeps up to 30 recent operations in a clickable session history list (with a **Clear** button)[cite: 8].

## Usage

1. Save the file as `matrix calc.html`[cite: 8].
2. Open `matrix calc.html` directly in any modern web browser (no build step or server required)[cite: 8].
3. Edit values in **A** and/or **B**, select an operation, and use the result actions or history list as needed[cite: 8].

## Limitations & Notes

* **Real eigenvalues only:** Complex eigenvalues or non-square matrices for square-only operations throw a validation error[cite: 8].
* **In-memory session state:** Dimensions, matrix inputs, and operation history are kept in memory for the current page session rather than persisted across reloads[cite: 8].
