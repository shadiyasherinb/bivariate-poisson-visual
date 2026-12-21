# Bivariate Poisson Distribution — Two Variables, One Picture

An interactive visual and Python implementation exploring the **Bivariate Poisson distribution** $\text{BP}(\lambda_1, \lambda_2, \lambda_3)$ constructed via trivariate reduction ($X = Z_1 + Z_3$, $Y = Z_2 + Z_3$), created for **ST2CT0324 Multivariate Distributions** at the Department of Statistics, Rajagiri College of Social Sciences (RCSS), Cochin.

**Live Interactive Visual:** [https://shadiyasherinb.github.io/bivariate-poisson-visual/](https://shadiyasherinb.github.io/bivariate-poisson-visual/)

---

## Mathematical Summary

For mutually independent $Z_1 \sim \text{Pois}(\lambda_1)$, $Z_2 \sim \text{Pois}(\lambda_2)$, and $Z_3 \sim \text{Pois}(\lambda_3)$ ($\lambda_1, \lambda_2 > 0$, $\lambda_3 \ge 0$):

* **Joint PMF:**
  $$P(X = x, Y = y) = e^{-(\lambda_1 + \lambda_2 + \lambda_3)} \sum_{k=0}^{\min(x,y)} \frac{\lambda_1^{x-k}\lambda_2^{y-k}\lambda_3^k}{(x-k)!(y-k)!k!}$$
* **Joint CDF:**
  $$F(x, y) = \sum_{u=0}^{\lfloor x \rfloor}\sum_{v=0}^{\lfloor y \rfloor} P(X = u, Y = v)$$
* **MGF:**
  $$M(t_1, t_2) = \exp\Big(\lambda_1(e^{t_1} - 1) + \lambda_2(e^{t_2} - 1) + \lambda_3(e^{t_1 + t_2} - 1)\Big)$$
* **Characteristic Function:**
  $$\varphi(t_1, t_2) = \exp\Big(\lambda_1(e^{it_1} - 1) + \lambda_2(e^{it_2} - 1) + \lambda_3(e^{i(t_1 + t_2)} - 1)\Big)$$
* **Marginals:** $X \sim \text{Poisson}(\lambda_1 + \lambda_3)$ and $Y \sim \text{Poisson}(\lambda_2 + \lambda_3)$
* **Conditionals:** $Y \mid X = x$ is the convolution of $\text{Poisson}(\lambda_2)$ and $\text{Binomial}\left(x, \frac{\lambda_3}{\lambda_1+\lambda_3}\right)$, with linear regression $E(Y \mid X = x) = \lambda_2 + \frac{\lambda_3}{\lambda_1+\lambda_3}x$.
* **Moments & Correlation:** $E(X) = \text{Var}(X) = \lambda_1 + \lambda_3$, $E(Y) = \text{Var}(Y) = \lambda_2 + \lambda_3$, $\text{Cov}(X, Y) = \lambda_3 \ge 0$, and $\rho = \frac{\lambda_3}{\sqrt{(\lambda_1+\lambda_3)(\lambda_2+\lambda_3)}}$.

---

## Repository Contents

* `index.html` — Self-contained interactive 3D/2D visual (Plotly.js + MathJax) hosted on GitHub Pages.
* `bivariate_poisson.ipynb` — Python notebook (Google Colab) for exact PMF/CDF/MGF/CF computation, simulation verification, and plotting.
* **Figures** — Static high-resolution PNG plots generated from the notebook (`joint_pmf_3d.png`, `joint_pmf_contour.png`, `joint_cdf.png`, `marginals_conditionals.png`, and `parameter_effect_lambda3.png`).

## References

1. Kocherlakota, S., & Kocherlakota, K. (1992). *Bivariate Discrete Distributions*. Marcel Dekker.
2. Johnson, N. L., Kotz, S., & Balakrishnan, N. (1997). *Discrete Multivariate Distributions*. Wiley.
3. Holgate, P. (1964). Estimation for the bivariate Poisson distribution. *Biometrika*, 51(1/2), 241–245.
4. Karlis, D., & Ntzoufras, I. (2003). Analysis of sports data by using bivariate Poisson models. *JRSS Series D (The Statistician)*, 52(3), 381–393.
