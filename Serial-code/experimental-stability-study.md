# Stability Analysis of the 2D FDTD Scheme: Proof of the CFL Condition




## The 2D FDTD Scheme

The FDTD update equations are:

$$
H_x^{n+1/2}[i,j+1/2] = H_x^{n-1/2}[i,j+1/2] - \frac{\Delta t}{\mu \Delta y}\left(E_z^n[i,j+1] - E_z^n[i,j]\right)
$$

$$
H_y^{n+1/2}[i+1/2,j] = H_y^{n-1/2}[i+1/2,j] + \frac{\Delta t}{\mu \Delta x}\left(E_z^n[i+1,j] - E_z^n[i,j]\right)
$$

$$
E_z^{n+1}[i,j] = E_z^n[i,j] + \frac{\Delta t}{\varepsilon \Delta x}\left(H_y^{n+1/2}[i+1/2,j] - H_y^{n+1/2}[i-1/2,j]\right) - \frac{\Delta t}{\varepsilon \Delta y}\left(H_x^{n+1/2}[i,j+1/2] - H_x^{n+1/2}[i,j-1/2]\right)
$$

where $n$ indexes time steps, $i,j$ index spatial positions, and $\varepsilon, \mu$ are the permittivity and permeability.


## Von Neumann Stability Analysis

### Fourier Mode Decomposition

We analyze stability using von Neumann analysis by decomposing the field into plane wave modes:

$$
E_z^n[i,j] = \hat{E}_z^n e^{i(k_x i \Delta x + k_y j \Delta y)}
$$

$$
H_x^{n+1/2}[i,j+1/2] = \hat{H}_x^{n+1/2} e^{i(k_x i \Delta x + k_y (j+1/2) \Delta y)}
$$

$$
H_y^{n+1/2}[i+1/2,j] = \hat{H}_y^{n+1/2} e^{i(k_x (i+1/2) \Delta x + k_y j \Delta y)}
$$

where $k_x, k_y$ are wavenumbers and $\hat{E}_z^n, \hat{H}_x^{n+1/2}, \hat{H}_y^{n+1/2}$ are the Fourier amplitudes.



### Substitution into Update Equations

Substituting $H_x$:

$$
\hat{H}_x^{n+1/2} = \hat{H}_x^{n-1/2} - \frac{\Delta t}{\mu \Delta y} \hat{E}_z^n \left(e^{i k_y \Delta y} - 1\right)
$$

Using the identity $e^{i\theta} - 1 = 2i \sin(\theta/2) e^{i\theta/2}$:

$$
\hat{H}_x^{n+1/2} = \hat{H}_x^{n-1/2} - \frac{2 i \Delta t}{\mu \Delta y} \sin\left(\frac{k_y \Delta y}{2}\right) e^{i k_y \Delta y/2} \hat{E}_z^n
$$

Similarly for $H_y$:

$$
\hat{H}_y^{n+1/2} = \hat{H}_y^{n-1/2} + \frac{2 i \Delta t}{\mu \Delta x} \sin\left(\frac{k_x \Delta x}{2}\right) e^{i k_x \Delta x/2} \hat{E}_z^n
$$

For $E_z$:

$$
\hat{E}_z^{n+1} = \hat{E}_z^n + \frac{2 i \Delta t}{\varepsilon \Delta x} \sin\left(\frac{k_x \Delta x}{2}\right) e^{-i k_x \Delta x/2} \hat{H}_y^{n+1/2} - \frac{2 i \Delta t}{\varepsilon \Delta y} \sin\left(\frac{k_y \Delta y}{2}\right) e^{-i k_y \Delta y/2} \hat{H}_x^{n+1/2}
$$



### Simplified Notation

Define:

$$
\alpha_x = \frac{\Delta t}{\mu \Delta x}\sin\left(\frac{k_x \Delta x}{2}\right), \quad
\alpha_y = \frac{\Delta t}{\mu \Delta y}\sin\left(\frac{k_y \Delta y}{2}\right)
$$

$$
\beta_x = \frac{\Delta t}{\varepsilon \Delta x}\sin\left(\frac{k_x \Delta x}{2}\right), \quad
\beta_y = \frac{\Delta t}{\varepsilon \Delta y}\sin\left(\frac{k_y \Delta y}{2}\right)
$$

Ignoring phase factors, the system becomes:

$$
\hat{H}_x^{n+1/2} = \hat{H}_x^{n-1/2} - 2 i \alpha_y \hat{E}_z^n
$$

$$
\hat{H}_y^{n+1/2} = \hat{H}_y^{n-1/2} + 2 i \alpha_x \hat{E}_z^n
$$

$$
\hat{E}_z^{n+1} = \hat{E}_z^n + 2 i \beta_x \hat{H}_y^{n+1/2} - 2 i \beta_y \hat{H}_x^{n+1/2}
$$

---

### Eigenvalue Problem and CFL Condition

Let $\lambda = \hat{E}_z^{n+1}/\hat{E}_z^n$ be the amplification factor. For stability, $|\lambda| \le 1$ for all $k_x, k_y$.

The quadratic equation for $\lambda$ is:

$$
\lambda^2 - 2\left[1 - 4 c^2 \Delta t^2 \left( \frac{\sin^2(k_x \Delta x/2)}{\Delta x^2} + \frac{\sin^2(k_y \Delta y/2)}{\Delta y^2} \right) \right] \lambda + 1 = 0
$$

where $c = 1/\sqrt{\mu \varepsilon}$.

---

### CFL Condition (2D)

The 2D FDTD scheme is stable if and only if:

$$
\Delta t \le \frac{1}{c \sqrt{\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2}}}
$$

- **With Courant safety factor $S_c \approx 0.5$:**

$$
\Delta t = \frac{S_c}{c \sqrt{\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2}}}
$$




# Experimental Verification

With a small multi-process script (`BUILD=stability`), running simulations with $\Delta t = S_c \cdot \frac{1}{c \sqrt{\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2}}}$ for $S_C \in [0.1, 2]$. 

![mse ](MSE_plot.svg)

We observe:  
   - $S_c < 1$: stable, bounded oscillations  
   - $S_c = 1$: marginally stable  
   - $S_c > 1$: unstable, exponential growth

This script uses precompiler routines to silent the reference code with a `ifdef STABILITY` and allow to pass a second parameter, $S_c$.