# Simulation settings for multistage USV–AUV missions

Supplementary settings for **Augmented Predictive and Sliding-Mode Control for Cooperative Trajectory Tracking of Underactuated USV–AUV Systems in Multistage Missions**. The trajectory and disturbance profiles and the controller and identification parameters supplement Section IV-A of the manuscript.

[Trajectory and disturbance profiles (PDF)](https://github.com/RuilinHu475/Multistage-missions/blob/main/simulation_setup.pdf)

## Reference trajectories

### USV horizontal reference

The USV follows a counterclockwise circle with periodically varying tangential speed.

$$
\begin{aligned}
\boldsymbol p_{d,u}(t)
&=R\left[\cos\vartheta_d(t),\ 1+\sin\vartheta_d(t)\right]^{\mathrm T},\\
\dot{\vartheta}_d(t)
&=\frac{2\pi}{300}\left[
1+0.454\sin\left(\frac{\pi t}{25}\right)
-0.09\cos\left(\frac{2\pi t}{25}\right)
\right].
\end{aligned}
$$

The radius is $R=26.26\,\mathrm{m}$, and the initial angle is $\vartheta_d(0)=-\pi/2$.

### AUV horizontal and depth references

The AUV uses the transmitted USV position as its horizontal reference and the prescribed profile $z_d(t)$ as its depth reference.

$$
\boldsymbol p_{d,a}(t_k)
=\left[x_u(t_k),\ y_u(t_k),\ z_d(t_k)\right]^{\mathrm T}.
$$

The search, operation, and return stages occupy $0$–$100\,\mathrm{s}$, $100$–$200\,\mathrm{s}$, and $200$–$300\,\mathrm{s}$, respectively. The prescribed working depth is $18\,\mathrm{m}$ below the surface.

$$
z_d(t)=
\begin{cases}
-\zeta(t), & 0\leq t<100,\\
-18, & 100\leq t<200,\\
-18+\zeta(t-200), & 200\leq t\leq 300.
\end{cases}
$$

The depth transition is defined by

$$
\zeta(\tau)=0.25\int_0^\tau c\left(\frac{s}{28}\right)
c\left(\frac{100-s}{28}\right)\,\mathrm{d}s,\qquad
c(r)=
\begin{cases}
0, & r<0,\\
\dfrac{1-\cos(\pi r)}{2}, & 0\leq r\leq 1,\\
1, & r>1.
\end{cases}
$$

## Environmental disturbances

The USV disturbance is

$$
\boldsymbol d_u(t)=
\begin{bmatrix}
1.3+2\sin(0.02t)+1.5\sin(0.1t)\\
0.6\sin(0.3t+\pi/6)\\
-\sin(0.09t+\pi/3)-4\sin(0.01t)
\end{bmatrix}.
$$

The AUV disturbance is

$$
\boldsymbol d_a(t)
=0.05\,d(t)\left[m_{a11},\ m_{a22},\ m_{a33},\ m_{a55},\ m_{a66}\right]^{\mathrm T},
\qquad d(t)=\sin(0.02t+\pi/3).
$$

The coefficients $m_{a11}$, $m_{a22}$, $m_{a33}$, $m_{a55}$, and $m_{a66}$ are the corresponding diagonal entries of the AUV inertia matrix. Time is in seconds, positions are in metres, forces are in newtons, and moments are in newton-metres.

## Controller and identification parameters

The vehicle models use the parameters from Hu *et al.* [5] for the USV and Ma *et al.* [42] for the AUV, following the reference numbering in the manuscript.

### ANMPCM and identified inner-response time constants
| Parameter | USV ($i = u$) | AUV ($i = a$) |
| :--- | :--- | :--- |
| Velocity reference lower bound $\boldsymbol{\xi}_{r,i}^{\min}$ | $[0,\ -1]^T$ | $[-2,\ -0.5,\ -0.5]^T$ |
| Velocity reference upper bound $\boldsymbol{\xi}_{r,i}^{\max}$ | $[2,\ 1]^T$ | $[2,\ 0.5,\ 0.5]^T$ |
| Reference increment lower bound $\Delta\boldsymbol{\xi}_{r,i}^{\min}$ | $[-0.10,\ -0.05]^T$ | $[-0.05,\ -0.05,\ -0.05]^T$ |
| Reference increment upper bound $\Delta\boldsymbol{\xi}_{r,i}^{\max}$ | $[0.10,\ 0.05]^T$ | $[0.05,\ 0.05,\ 0.05]^T$ |
| Stage and terminal tracking weight $Q_i$ | $\mathrm{diag}\{2,\ 8,\ 1\}$ | $\mathrm{diag}\{8,\ 8,\ 4,\ 1,\ 1.25\}$ |
| Reference increment weight $R_i$ | $\mathrm{diag}\{1,\ 1\}$ | $\mathrm{diag}\{0.01,\ 0.01,\ 0.01\}$ |
| Regularization factor $\epsilon_\xi$ | $10^{-6}$ | $10^{-6}$ |
| Identified inner-response time constant $T_{\xi,i}$ (s) | $\mathrm{diag}\{0.1283,\ 0.1056\}$ | $\mathrm{diag}\{0.1253,\ 0.1105,\ 0.1058\}$ |

### RCIS and NDO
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

### TECG (AUV only)
| Parameter | Value |
| :--- | :--- |
| Envelope slack weight $w_s$ | $10^4$ |
| Nominal deviation weight $w_c$ | $1$ |
| Activation tolerance $\delta_a$ | $10^{-8}$ |
| Nondegradation tolerance $\varepsilon_P$ | $10^{-5}$ |
| Deviation normalizer $D_{\Delta\nu}$ | $\mathrm{diag}\{0.05,\ 0.05,\ 0.05\}$ |
