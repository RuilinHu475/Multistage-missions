# Controller Parameters

This file lists the numerical controller settings omitted from Section IV-A of the manuscript. Parameter symbols follow the notation in the manuscript.

## Augmented Nonlinear Model Predictive Control (ANMPCM)

| Parameter | USV | AUV |
| --- | --- | --- |
| Lower velocity-reference bound $\boldsymbol{\xi}_i^{\min}$ | $[0,-1]^{\mathrm T}$ | $[-2,-0.5,-0.5]^{\mathrm T}$ |
| Upper velocity-reference bound $\boldsymbol{\xi}_i^{\max}$ | $[2,1]^{\mathrm T}$ | $[2,0.5,0.5]^{\mathrm T}$ |
| Lower reference-increment bound $\Delta\boldsymbol{\xi}_i^{\min}$ | $[-0.10,-0.05]^{\mathrm T}$ | $[-0.05,-0.05,-0.05]^{\mathrm T}$ |
| Upper reference-increment bound $\Delta\boldsymbol{\xi}_i^{\max}$ | $[0.10,0.05]^{\mathrm T}$ | $[0.05,0.05,0.05]^{\mathrm T}$ |
| Tracking-error weight $\boldsymbol Q_i$ | $\operatorname{diag}(2,8,1)$ | $\operatorname{diag}(8,8,4,1,1.25)$ |
| Reference-increment weight $\boldsymbol R_i$ | $\operatorname{diag}(1,1)$ | $\operatorname{diag}(0.01,0.01,0.01)$ |
| Terminal tracking-error weight | $\boldsymbol Q_u$ | $\boldsymbol Q_a$ |
| Reference regularization weight $\epsilon_\xi$ | $10^{-6}$ | $10^{-6}$ |
| Identified inner-response time constants $\boldsymbol T_{\xi,i}$ (s) | $\operatorname{diag}(0.1283,0.1056)$ | $\operatorname{diag}(0.1253,0.1105,0.1058)$ |

## Reference-Compensated Integral Sliding-Mode Control (RCIS)

| Parameter | USV | AUV |
| --- | --- | --- |
| Velocity-error normalization matrix $\boldsymbol E_i$ | $\operatorname{diag}(0.10,0.04)$ | $\operatorname{diag}(0.10,0.03,0.04)$ |
| Integral gain $\boldsymbol\Lambda_i$ | $5\boldsymbol I_2$ | $5\boldsymbol I_3$ |
| Minimum compensation ratio $\boldsymbol\omega_i^{\min}$ | $[0,0]^{\mathrm T}$ | $[0,0,0]^{\mathrm T}$ |
| Error weight $\boldsymbol a_{e,i}$ | $[1,1]^{\mathrm T}$ | $[1,1,1]^{\mathrm T}$ |
| Reference-increment weight $\boldsymbol a_{\Delta,i}$ | $[1,2.5]^{\mathrm T}$ | $[1,2.5,2.5]^{\mathrm T}$ |
| Reference-increment scale $\boldsymbol\delta_{\xi,i}$ | $[0.05,0.05]^{\mathrm T}$ | $[0.05,0.05,0.05]^{\mathrm T}$ |
| Linear reaching-law gain $\boldsymbol K_{1,i}$ | $\boldsymbol I_2$ | $\boldsymbol I_3$ |
| Nonlinear reaching-law gain $\boldsymbol K_{2,i}$ | $\operatorname{diag}(1.5,3)$ | $\operatorname{diag}(1.5,3,3)$ |
| Reaching-law exponent $\gamma_{ij}$ | $0.6$ for every actuated channel | $0.6$ for every actuated channel |

## Nonlinear Disturbance Observer (NDO)

| Parameter | USV | AUV |
| --- | --- | --- |
| Observer gain $\boldsymbol K_{o,i}$ | $\operatorname{diag}(2,20,2)$ | $\operatorname{diag}(2,20,20,2,2)$ |

## Task Envelope Command Governor (TECG)

| Parameter | Value |
| --- | --- |
| Envelope slack penalty $w_s$ | $10^4$ |
| Deviation penalty $w_c$ | $1$ |
| Activation tolerance $\delta_a$ | $10^{-8}$ |
| Task-error nondegradation tolerance $\varepsilon_P$ | $10^{-5}\,\mathrm{m}$ |
| Reference-adjustment normalization matrix $\boldsymbol D_{\Delta\nu}$ | $\operatorname{diag}(0.05,0.05,0.05)$ |
