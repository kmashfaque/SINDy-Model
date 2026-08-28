# Sparse Identification of Nonlinear Dynamics (SINDy) - Simple Pendulum

This repository demonstrates a foundational implementation of **SINDy (Sparse Identification of Nonlinear Dynamics)** applied to a classical physical system: a non-linear simple pendulum.

The code and step-by-step walkthrough can be found in the Jupyter notebook:  
[`A_Basic_SINDy_Model.ipynb`]

---

## 📌 Project Overview

SINDy is a data-driven method designed to discover the governing non-linear differential equations of a physical system directly from observed measurement data. By combining a broad library of candidate mathematical functions with sparse regression (e.g., Sequential Thresholded Least Squares), SINDy identifies the minimum set of active terms that describe the system's dynamics while avoiding overfitting.

In this demonstration, SINDy is used to re-discover the equation of motion for a pendulum:
$$\ddot{\theta} = -\frac{g}{L} \sin(\theta)$$

---

## 🔬 Workflow & Methodology

The notebook [`A_Basic_SINDy_Model.ipynb`]


### 1. True Physics Simulation
- **System Parameters**: Gravitational acceleration $g = 9.81 \, \text{m/s}^2$, pendulum length $L = 1.0 \, \text{m}$.
- **State Vector**: $\mathbf{x}(t) = [\theta(t), \dot{\theta}(t)]^T$.
- **Integrator**: `scipy.integrate.solve_ivp` simulates the non-linear differential equation over $t \in [0, 10]$ seconds with initial conditions $[\theta(0), \dot{\theta}(0)] = [1.0, 0.0]$.

### 2. Numerical Derivative Estimation
- Estimates angular acceleration $\ddot{\theta}(t)$ numerically from the velocity trajectory $\dot{\theta}(t)$ using NumPy's `np.gradient`.

### 3. Candidate Feature Library Construction ($\mathbf{\Theta}$)
- Constructs a candidate library matrix $\mathbf{\Theta}(\mathbf{x})$ containing potential mathematical terms that could govern the acceleration:
  $$\mathbf{\Theta} = \begin{bmatrix} 1 & \theta & \theta^2 & \theta^3 & \theta^4 & \sin(\theta) & \cos(\theta) & \sin(2\theta) & \cos(2\theta) \end{bmatrix}$$

### 4. Least Squares & Sparse Thresholding (STLSQ)
- **Initial Regression**: Solves $\mathbf{\Theta} \mathbf{\Xi} = \ddot{\theta}$ using Ordinary Least Squares (`np.linalg.lstsq`).
- **Sparsity Enforcement**: Applies a hard thresholding hyperparameter ($\lambda = 0.1$) to zero out insignificant coefficients ($|\xi_i| < \lambda$), effectively solving the sparse optimization problem:
  $$\arg \min_{\mathbf{\Xi}} \|\ddot{\theta} - \mathbf{\Theta} \mathbf{\Xi}\|_2^2 + \lambda \|\mathbf{\Xi}\|_0$$

### 5. Model Validation & Visualization
- Reconstructs predicted acceleration $\ddot{\theta}_{\text{SINDy}} = \mathbf{\Theta} \mathbf{\Xi}_{\text{sparse}}$.
- Plots true vs. discovered acceleration trajectories using Matplotlib to verify accuracy.

---

<!-- ## 📁 Repository Structure

```text
Basic SINDy Model/
│
├── README.md                              # Project documentation
└── SINDy-Model/
    ├── A_Basic_SINDy_Model.ipynb          # SINDy implementation notebook
    └── README.md                          # Sub-folder documentation
``` -->

---

## 🛠️ Prerequisites & Installation

To run the notebook locally, ensure you have Python 3.8+ installed along with the following libraries:

```bash
pip install numpy scipy matplotlib jupyter
```

---

## 🚀 How to Run

1. Clone or download the repository.
2. Launch Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook
   ```
3. Open [`SINDy-Model/A_Basic_SINDy_Model.ipynb`] and run all cells sequentially.

---

## 📖 References

- Brunton, S. L., Proctor, J. L., & Kutz, J. N. (2016). *Discovering governing equations from data by sparse identification of nonlinear dynamical systems*. Proceedings of the National Academy of Sciences (PNAS), 113(15), 3932-3937.