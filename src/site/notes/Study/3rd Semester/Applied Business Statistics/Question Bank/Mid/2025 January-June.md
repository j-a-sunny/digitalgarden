---
{"dg-publish":true,"permalink":"/study/3rd-semester/applied-business-statistics/question-bank/mid/2025-january-june/","title":"Mid Term 2025 (January-June)","tags":["study","applied-business-statistics","question-bank","mid-term"],"created":"2026-12-02T22:51:53.026+06:00","updated":"2026-12-02T22:51:52.000+06:00","dg-note-properties":{"title":"Mid Term 2025 (January-June)","course":"Applied Business Statistics","semester":3,"tags":["study","applied-business-statistics","question-bank","mid-term"]}}
---


![attachments/IMG_20261202_223545.jpg](/img/user/Study/3rd%20Semester/Applied%20Business%20Statistics/attachments/IMG_20261202_223545.jpg)

> [!info] About this note
> Worked solutions for the BBA 3rd Semester (L-2, S-I) Mid Term 2025, Applied Business Statistics (05421202). Theory follows [[Study/3rd Semester/Applied Business Statistics/Test of hypothesis\|Test of hypothesis]] and [[Study/3rd Semester/Applied Business Statistics/1 RV PMF CDF PDF CDF\|1 RV PMF CDF PDF CDF]]. Study notes may contain mistakes, so double-check before relying on them.
>
> The photo is partly cut off on the left, so the wording of Question 1 is read from what is visible.

---
#### **Question 1 (a): Define random variable, probability function and cumulative distribution function for a discrete random variable.**

**Random variable:** A real-valued function $X$ defined on the sample space that assigns a number to each outcome of an experiment.

**Discrete random variable:** $X$ takes a finite or countably infinite set of values. Example: $X$ = number of heads in 2 tosses of a fair coin, so $X\in\{0,1,2\}$.

**Probability function (probability mass function):**

$$f(x)=P(X=x),\qquad f(x)\ge0,\qquad \sum_x f(x)=1$$

Example: $f(0)=\tfrac14,\ f(1)=\tfrac12,\ f(2)=\tfrac14$.

**Cumulative distribution function (c.d.f.):**

$$F(x)=P(X\le x)=\sum_{t\le x}f(t)$$

Example: $F(0)=\tfrac14,\ F(1)=\tfrac34,\ F(2)=1$. Properties: $F$ is non-decreasing, $F(-\infty)=0$, $F(\infty)=1$ and $P(a<X\le b)=F(b)-F(a)$.

---
#### **Question 1 (b): $P(X=x)=K(x+2)$ for $x=1,2$ and $P(X=x)=Kx$ for $x=3,4$. Find $K$ and construct the probability distribution table.**

**Find $K$.** The probabilities must add up to 1:

$$K(1+2)+K(2+2)+K(3)+K(4)=3K+4K+3K+4K=14K=1\ \Rightarrow\ \mathbf{K=\frac1{14}}$$

**Probability distribution table:**

| $x$ | 1 | 2 | 3 | 4 | Total |
|---|---|---|---|---|---|
| $P(X=x)$ | $\dfrac{3}{14}$ | $\dfrac{4}{14}$ | $\dfrac{3}{14}$ | $\dfrac{4}{14}$ | $1$ |
| $F(x)=P(X\le x)$ | $\dfrac{3}{14}$ | $\dfrac{7}{14}$ | $\dfrac{10}{14}$ | $1$ | |

Decimal values: $0.2143,\ 0.2857,\ 0.2143,\ 0.2857$.

---
#### **Question 2 (a): Illustrate with examples statistical hypothesis, alternative hypothesis, one-tailed test, power of a test and type-error.**

| Term | Meaning | Example |
|---|---|---|
| **Statistical hypothesis** | A statement about a population parameter or distribution that is to be verified from sample data. The one tested for rejection is the null hypothesis $H_0$ | A biscuit company claims the mean weight of a box is 500 g: $H_0:\mu=500$ |
| **Alternative hypothesis** ($H_1$) | The statement accepted when $H_0$ is rejected; any possibility other than $H_0$ | $H_1:\mu\ne500$, or $\mu<500$, or $\mu>500$ |
| **One-tailed test** | $H_1$ points in one direction only, so the whole rejection region (area $\alpha$) lies in one tail | $H_0:\mu=500$ against $H_1:\mu<500$ (are boxes underweight?). Reject if $t<-t_\alpha$ |
| **Power of a test** | $1-\beta$, the probability of rejecting $H_0$ when it is false | If $\beta=0.20$, power $=0.80$: the test detects a real drop in weight 80% of the time. Power rises with larger $n$ or larger $\alpha$ |
| **Type I error** | Rejecting $H_0$ when it is true. $P=\alpha$ (level of significance) | Concluding boxes are underweight when the mean really is 500 g |
| **Type II error** | Accepting $H_0$ when it is false. $P=\beta$ | Concluding the mean is 500 g when it is really lower |

Decision table:

| | $H_0$ true | $H_0$ false |
|---|---|---|
| **Reject $H_0$** | Type I error ($\alpha$) | Correct decision (power $1-\beta$) |
| **Accept $H_0$** | Correct decision ($1-\alpha$) | Type II error ($\beta$) |

---
#### **Question 2 (b)(i): Write down the different steps to test a statistical hypothesis.**

1. **Set up the hypotheses:** the null hypothesis $H_0$ and the alternative hypothesis $H_1$, in terms of the population parameter.
2. **Fix the level of significance** $\alpha$ (usually 5% or 1%).
3. **Choose the test statistic** that suits the problem ($z$, $t$, $F$ or $\chi^2$).
4. **Find the critical value** from the table for $\alpha$ and the d.f., and decide the rejection region (one-tailed or two-tailed).
5. **Compute** the value of the test statistic from the sample data.
6. **Decide:** if the calculated value falls in the rejection region (calculated $>$ table value), reject $H_0$; otherwise do not reject $H_0$. State the conclusion in words.

---
#### **Question 2 (b)(ii): Test the significance of the difference between two population means when the population variances are unknown but equal.**

Two **independent** random samples of sizes $n_1,n_2$ from normal populations with means $\mu_1,\mu_2$ and a common unknown variance $\sigma^2$.

- **Hypotheses:** $H_0:\mu_1=\mu_2$ against $H_1:\mu_1\ne\mu_2$ (or a one-sided alternative).
- **Pooled estimate of the common variance:**

$$s^2=\frac{\sum(x_{1}-\bar x_1)^2+\sum(x_{2}-\bar x_2)^2}{n_1+n_2-2}=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$$

- **Test statistic:**

$$t=\frac{\bar x_1-\bar x_2}{s\sqrt{\dfrac1{n_1}+\dfrac1{n_2}}}\qquad\text{with }(n_1+n_2-2)\text{ d.f.}$$

- **Decision:** reject $H_0$ if $\lvert t\rvert>t_{\alpha/2,\,n_1+n_2-2}$ (two-tailed); otherwise there is no significant difference between the means.

---
#### **Question 2 (b)(iii): Test the significance of the difference between two population variances.**

Two independent random samples of sizes $n_1,n_2$ from normal populations, with sample variances $s_1^2,s_2^2$ where $s^2=\dfrac{1}{n-1}\left\{\sum x^2-\dfrac{(\sum x)^2}{n}\right\}$.

- **Hypotheses:** $H_0:\sigma_1^2=\sigma_2^2$ against $H_1:\sigma_1^2\ne\sigma_2^2$.
- **Test statistic ($F$ test):** put the **larger** sample variance in the numerator so that $F\ge1$:

$$F=\frac{s_1^2}{s_2^2}\ \ (s_1^2>s_2^2)\qquad\text{with }(n_1-1,\ n_2-1)\text{ d.f.}$$

- **Decision:** reject $H_0$ if the calculated $F$ is greater than the table value $F_\alpha(n_1-1,\,n_2-1)$ (use $\alpha/2$ for a two-tailed test); otherwise the variances are not significantly different.
