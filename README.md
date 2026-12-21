<div align="center">

# SABR Model

**A C++ implementation of the SABR stochastic volatility model, in closed form and by Monte Carlo**

![Language](https://img.shields.io/badge/C%2B%2B14-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Plots](https://img.shields.io/badge/plots-matplotlib--cpp-11557c?style=flat-square)

[Model](#the-model) · [Methods](#the-methods) · [Results](#results) · [Layout](#repository-layout) · [Build](#build-and-run)

</div>

---

SABR is the market-standard model for the volatility smile in rates and FX. This project prices options under SABR in two ways: with **Hagan's closed-form implied volatility approximation**, and with a **Monte Carlo simulation** of the forward and its volatility, whose prices are turned back into Black implied volatilities so the two can be compared on the same scale.

## The model

The forward $`F_t`$ and its volatility $`\alpha_t`$ follow

```math
\begin{aligned}
dF_t &= \alpha_t\,F_t^{\beta}\,dW^1_t \\
d\alpha_t &= \nu\,\alpha_t\,dW^2_t
\end{aligned}
```

with $`d\langle W^1, W^2 \rangle_t = \rho\,dt`$.

| Parameter | Role |
|---|---|
| $`\alpha`$ | initial volatility level |
| $`\beta \in [0, 1]`$ | backbone: $`\beta = 0`$ is normal, $`\beta = 1`$ is lognormal |
| $`\rho \in (-1, 1)`$ | correlation between the forward and its volatility (skew) |
| $`\nu`$ | volatility of volatility (curvature of the smile) |

## The methods

### 1. Hagan's implied volatility formula

For strike $`K`$ and expiry $`\tau`$, the Black implied volatility is approximated by

```math
\sigma_B(K, F) = \frac{\alpha}{(FK)^{\frac{1-\beta}{2}}\left[1 + \frac{(1-\beta)^2}{24}\ln^2\frac{F}{K} + \frac{(1-\beta)^4}{1920}\ln^4\frac{F}{K}\right]}\cdot\frac{z}{x(z)}\cdot\left[1 + \left(\frac{(1-\beta)^2}{24}\frac{\alpha^2}{F^{2-2\beta}} + \frac{\rho\beta\nu\alpha}{4F^{1-\beta}} + \frac{2-3\rho^2}{24}\nu^2\right)\tau\right]
```

```math
z = \frac{\nu}{\alpha}(FK)^{\frac{1-\beta}{2}}\ln\frac{F}{K}, \qquad x(z) = \ln\frac{\sqrt{1 - 2\rho z + z^2} + z - \rho}{1 - \rho}
```

At the money ($`K = F`$) the ratio $`z/x(z)`$ tends to 1 and a separate ATM formula is used. Inputs that make the formula undefined return `NaN` rather than a wrong number.

### 2. Monte Carlo under SABR

Paths are simulated on a time grid of step $`\Delta t`$:

| Factor | Scheme |
|---|---|
| Forward $`F`$ | Euler: $`F \leftarrow F + \alpha F^{\beta}\sqrt{\Delta t}\,Z_1`$ |
| Volatility $`\alpha`$ | exact lognormal step: $`\alpha \leftarrow \alpha\,\exp\left(-\tfrac12\nu^2\Delta t + \nu\sqrt{\Delta t}\,Z_2\right)`$ |
| Correlation | $`Z_2 = \rho Z_1 + \sqrt{1 - \rho^2}\,Z_\perp`$ |

The average payoff is then inverted to a Black implied volatility by **Newton's method**, with vega computed by central differences.

### 3. Benchmarks and Greeks

- **Black–Scholes Monte Carlo** for calls, puts and forwards, checked against the closed-form Black price
- **Delta and vega** by central finite differences on the Black price

## Results

<table>
<tr>
<td width="33%"><img src="results/sabr_beta.png" alt="SABR implied volatility against strike for three values of beta"></td>
<td width="33%"><img src="results/delta_vs_spot.png" alt="Black delta against spot"></td>
<td width="33%"><img src="results/vega_vs_spot.png" alt="Black vega against spot"></td>
</tr>
<tr>
<td align="center"><sub>Hagan smile for β = 0.1, 0.5, 0.9</sub></td>
<td align="center"><sub>Delta against spot</sub></td>
<td align="center"><sub>Vega against spot</sub></td>
</tr>
</table>

The smile plot uses $`F = 100`$, $`\tau = 1`$, $`\alpha = 0.2`$, $`\rho = 0`$, $`\nu = 0.3`$ over strikes 80 to 120. Because $`\alpha`$ is held fixed, the level of the smile moves with $`\beta`$ through the $`F^{1-\beta}`$ scaling.

## Repository layout

| Path | Contents |
|---|---|
| [`main.cpp`](main.cpp) | example run: Monte Carlo and Black prices, smile and Greek plots |
| [`include/payoff.hpp`](include/payoff.hpp) · [`src/payoff.cpp`](src/payoff.cpp) | call, put and forward payoffs |
| [`include/pricer.hpp`](include/pricer.hpp) · [`src/pricer.cpp`](src/pricer.cpp) | Black price, Hagan formula, SABR and Black–Scholes Monte Carlo, implied vol solver, Greeks, plots |
| [`include/maths.hpp`](include/maths.hpp) · [`src/maths.cpp`](src/maths.cpp) | normal CDF |
| [`results/`](results) | generated plots |
| [`matplotlib-cpp/`](matplotlib-cpp) | plotting library |

## Build and run

The plots use [matplotlib-cpp](https://github.com/lava/matplotlib-cpp), which needs Python 3 with `matplotlib` and `numpy`.

```bash
clang++ -std=c++14 -Iinclude \
  -I$(python3 -c "import sysconfig; print(sysconfig.get_paths()['include'])") \
  -I$(python3 -c "import numpy; print(numpy.get_include())") \
  main.cpp src/pricer.cpp src/maths.cpp src/payoff.cpp \
  $(python3-config --ldflags --embed) -o pricer
./pricer
```

Plots are written to `results/`.

## Next steps

- Compare the Monte Carlo smile with Hagan's formula strike by strike, and show where the approximation breaks down (long expiries, low strikes)
- Calibrate $`(\alpha, \rho, \nu)`$ to a market smile for a fixed $`\beta`$
- SABR Greeks, including the backbone-adjusted delta

## References

1. Hagan, Kumar, Lesniewski and Woodward (2002). *Managing smile risk.* Wilmott Magazine, September, 84–108.
2. Obłój (2008). *Fine-tune your smile: correction to Hagan et al.* Wilmott Magazine.
3. Glasserman (2003). *Monte Carlo Methods in Financial Engineering.* Springer.

---

<sub>All parameters here are synthetic. No proprietary data, models or code from any current or former employer are used. This software is for research only.</sub>
