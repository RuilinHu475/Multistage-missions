## Controller and Identification Parameters

All vehicle model parameters follow Hu *et al.* [5] (USV) and Ma *et al.* [42] (AUV). The outer- and inner-loop sampling periods are $T_o = 0.1\text{ s}$ and $T_i = 0.01\text{ s}$, with prediction and control horizons $N_p = N_{u,u} = N_{u,a} = 20$.

### 1. ANMPCM Parameters
| Parameter | USV ($i = u$) | AUV ($i = a$) |
| :--- | :--- | :--- |
| Velocity reference lower bound $\xi_i^{\min}$ | $[0,\ -1]^T$ | $[-2,\ -0.5,\ -0.5]^T$ |
| Velocity reference upper bound $\xi_i^{\max}$ | $[2,\ 1]^T$ | $[2,\ 0.5,\ 0.5]^T$ |
| Reference increment lower bound $\Delta\xi_i^{\min}$ | $[-0.10,\ -0.05]^T$ | $[-0.05,\ -0.05,\ -0.05]^T$ |
| Reference increment upper bound $\Delta\xi_i^{\max}$ | $[0.10,\ 0.05]^T$ | $[0.05,\ 0.05,\ 0.05]^T$ |
| Stage & terminal tracking weight $Q_i$ | $\mathrm{diag}\{2,\ 8,\ 1\}$ | $\mathrm{diag}\{8,\ 8,\ 4,\ 1,\ 1.25\}$ |
| Reference increment weight $R_i$ | $\mathrm{diag}\{1,\ 1\}$ | $\mathrm{diag}\{0.01,\ 0.01,\ 0.01\}$ |
| Regularization factor $\epsilon_\xi$ | $10^{-6}$ | $10^{-6}$ |
| Identified inner-response time constant $T_{\xi,i}$ (s) | $\mathrm{diag}\{0.1283,\ 0.1056\}$ | $\mathrm{diag}\{0.1253,\ 0.1105,\ 0.1058\}$ |

### 2. RCIS and NDO Parameters
| Parameter | USV ($i = u$) | AUV ($i = a$) |
| :--- | :--- | :--- |
| Normalization matrix $E_i$ | $\mathrm{diag}\{0.10,\ 0.04\}$ | $\mathrm{diag}\{0.10,\ 0.03,\ 0.04\}$ |
| Integral sliding-surface gain $\Lambda_i$ | $5I_2$ | $5I_3$ |
| Adaptive reset lower bound $\omega_i^{\min}$ | $0$ | $0$ |
| Tracking-error decay weight $a_{e,i}$ | $1$ | $1$ |
| Reference-step decay weight $a_{\Delta,i}$ | $[1,\ 2.5]^T$ | $[1,\ 2.5,\ 2.5]^T$ |
| Reference-step scaling vector $\delta_{\xi,i}$ | $[0.05,\ 0.05]^T$ | $[0.05,\ 0.05,\ 0.05]^T$ |
| Reaching-law linear gain $K_{1,i}$ | $I_2$ | $I_3$ |
| Reaching-law nonlinear gain $K_{2,i}$ | $\mathrm{diag}\{1.5,\ 3\}$ | $\mathrm{diag}\{1.5,\ 3,\ 3\}$ |
| Fractional exponent $\gamma_{ij}$ | $0.6$ (all actuated channels) | $0.6$ (all actuated channels) |
| NDO gain matrix $K_{o,i}$ | $\mathrm{diag}\{2,\ 20,\ 2\}$ | $\mathrm{diag}\{2,\ 20,\ 20,\ 2,\ 2\}$ |

### 3. TECG Parameters (AUV Only)
| Parameter | Value |
| :--- | :--- |
| Envelope slack weight $w_s$ | $10^4$ |
| Nominal deviation weight $w_c$ | $1$ |
| Activation tolerance $\delta_a$ | $10^{-8}$ |
| Nondegradation tolerance $\epsilon_P$ | $10^{-5}$ |
| Deviation normalizer $D_{\Delta\nu}$ | $\mathrm{diag}\{0.05,\ 0.05,\ 0.05\}$ |
