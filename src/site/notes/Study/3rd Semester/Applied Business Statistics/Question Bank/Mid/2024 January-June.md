---
{"dg-publish":true,"permalink":"/study/3rd-semester/applied-business-statistics/question-bank/mid/2024-january-june/","title":"Mid Term 2024 (January-June)","tags":["study","applied-business-statistics","question-bank","mid-term"],"created":"2026-12-02T22:51:35.605+06:00","updated":"2026-12-02T22:51:35.606+06:00","dg-note-properties":{"title":"Mid Term 2024 (January-June)","course":"Applied Business Statistics","semester":3,"tags":["study","applied-business-statistics","question-bank","mid-term"]}}
---


![attachments/IMG_20261202_223931.jpg](/img/user/Study/3rd%20Semester/Applied%20Business%20Statistics/attachments/IMG_20261202_223931.jpg)

> [!info] About this note
> Worked solutions for the BBA 3rd Semester (L-2, S-I) Mid Term 2024, Applied Business Statistics (05421202). Theory follows [[Study/3rd Semester/Applied Business Statistics/Test of hypothesis\|Test of hypothesis]] and [[Study/3rd Semester/Applied Business Statistics/1 RV PMF CDF PDF CDF\|1 RV PMF CDF PDF CDF]]. Study notes may contain mistakes, so double-check before relying on them.

---
#### **Question 1 (a): Define random variable, probability density function and cumulative distribution function for a continuous random variable.**

**Random variable:** A real-valued function $X$ on the sample space that assigns a number to each outcome of an experiment.

**Continuous random variable:** $X$ can take any value in an interval, so its values are uncountable (for example height, weight, time).

**Probability density function (p.d.f.):** A function $f(x)$ such that

1. $f(x)\ge0$ for all $x$,
2. $\displaystyle\int_{-\infty}^{\infty}f(x)\,dx=1$,
3. $\displaystyle P(a\le X\le b)=\int_a^b f(x)\,dx$.

For a continuous variable $P(X=c)=0$, so $P(a\le X\le b)=P(a<X<b)$.

**Cumulative distribution function (c.d.f.):**

$$F(x)=P(X\le x)=\int_{-\infty}^{x}f(t)\,dt$$

Properties: $F$ is non-decreasing, $F(-\infty)=0$, $F(\infty)=1$, $f(x)=F'(x)$ and $P(a<X<b)=F(b)-F(a)$.

---
#### **Question 1 (b): $f(x)=C(2x-x^2)$ for $0\le x\le2$ and $0$ otherwise.**

**(iv) Find $C$.**

$$\int_0^2 C(2x-x^2)\,dx=C\left[x^2-\frac{x^3}{3}\right]_0^2=C\left(4-\frac83\right)=\frac{4C}{3}=1\ \Rightarrow\ \mathbf{C=\frac34}$$

**(v) Find $P(0\le X\le1)$.**

$$P(0\le X\le1)=\frac34\left[x^2-\frac{x^3}{3}\right]_0^1=\frac34\left(1-\frac13\right)=\frac34\cdot\frac23=\mathbf{\frac12}$$

**(vi) Find $P(X>1)$.**

$$P(X>1)=\frac34\left[x^2-\frac{x^3}{3}\right]_1^2=\frac34\left(\frac43-\frac23\right)=\mathbf{\frac12}$$

Check using the complement: $P(X>1)=1-P(X\le1)=1-\tfrac12=\tfrac12$. The density is symmetric about $x=1$, so the two halves are equal.

---
#### **Question 2 (a): Define with example simple hypothesis, level of significance, two-tailed test, standard error and statistic.**

| Term | Definition | Example |
|---|---|---|
| **Simple hypothesis** | A hypothesis that specifies the population completely (all parameters of the distribution are given) | $X\sim N(\mu,\sigma^2)$ with $\sigma^2=4$ known and $H_0:\mu=50$ |
| **Level of significance** ($\alpha$) | The probability of rejecting $H_0$ when it is true (Type I error), fixed in advance, usually 5% or 1% | $\alpha=0.05$ means we accept a 5% risk of wrongly rejecting a true $H_0$ |
| **Two-tailed test** | A test where $H_1$ is $\theta\ne\theta_0$, so the rejection region is split into both tails, $\alpha/2$ in each | $H_0:\mu=5$ against $H_1:\mu\ne5$; with $z$ at 5% reject if $\lvert z\rvert>1.96$ |
| **Standard error** (SE) | The standard deviation of the sampling distribution of a statistic | $SE(\bar x)=\dfrac{\sigma}{\sqrt n}$; with $\sigma=10,\ n=25$, $SE=2$ |
| **Statistic** | A value computed from sample observations (used to estimate or test a parameter) | Sample mean $\bar x$ or sample variance $s^2$; for the sample $4,6,8$, $\bar x=6$ |

---
#### **Question 2 (b): Mention different forms of the $t$ test. Test (iii) the significance of the difference of a single population mean from a random sample mean, and (iv) the significance of the difference of means taken from two correlated populations.**

**Forms of the $t$ test:**

1. $t$ test for a **single mean** (one sample).
2. $t$ test for the **difference of two independent means** (equal variances, pooled; or unequal variances).
3. **Paired $t$ test** for two correlated (dependent) samples.
4. $t$ test for a **correlation coefficient**, $t=\dfrac{r\sqrt{n-2}}{\sqrt{1-r^2}}$ with $n-2$ d.f.
5. $t$ test for a **regression coefficient**.

**(iii) Single population mean (small sample, $\sigma$ unknown)**

- $H_0:\mu=\mu_0$ against $H_1:\mu\ne\mu_0$ (or a one-sided alternative).
- Assumption: the sample is random and comes from a normal population.
- Test statistic:

$$t=\frac{\bar x-\mu_0}{s/\sqrt n},\qquad s^2=\frac{1}{n-1}\left\{\sum x_i^2-\frac{(\sum x_i)^2}{n}\right\},\qquad (n-1)\text{ d.f.}$$

- Decision: reject $H_0$ if $\lvert t\rvert>t_{\alpha/2,\,n-1}$; otherwise do not reject.

**(iv) Means of two correlated populations (paired $t$ test)**

The same $n$ units are measured twice (for example before and after), so the observations come in pairs $(x_i,y_i)$. Let $d_i=x_i-y_i$.

- $H_0:\mu_d=0$ (no difference) against $H_1:\mu_d\ne0$.
- Test statistic:

$$t=\frac{\bar d}{s_d/\sqrt n},\qquad \bar d=\frac{\sum d_i}{n},\qquad s_d^2=\frac{1}{n-1}\left\{\sum d_i^2-\frac{(\sum d_i)^2}{n}\right\},\qquad (n-1)\text{ d.f.}$$

- Decision: reject $H_0$ if $\lvert t\rvert>t_{\alpha/2,\,n-1}$.

---
#### **Question 2 (c): A machine fills 5 gm of drug in each phial. A random sample of 10 phials has mean 5.02 gm and SD 0.002 gm. Test whether the adjustment of the machine is in order. (Given $t_{0.05}=1.833$ for 9 d.f.)**

**Given:** $n=10,\ \bar x=5.02,\ \mu_0=5,\ s=0.002$, d.f. $=9$.

**Step 1: Hypotheses.**

- $H_0:\mu=5$ (the machine fills 5 gm on average, so the adjustment is in order).
- $H_1:\mu\ne5$ (the machine needs adjustment).

**Step 2: Test statistic** (one-sample $t$, $\sigma$ unknown, small sample):

$$t=\frac{\bar x-\mu_0}{s/\sqrt n}=\frac{5.02-5}{0.002/\sqrt{10}}=\frac{0.02}{0.000632}=\mathbf{31.62}$$

**Step 3: Table value.** The question gives $t_{0.05}=1.833$ for 9 d.f.

**Step 4: Decision.** $\lvert t\rvert=31.62>1.833$, so $H_0$ is **rejected**.

**Conclusion:** The difference between the sample mean (5.02 gm) and 5 gm is highly significant. The machine is not filling 5 gm on average, so an adjustment of the machine is needed.

> [!note] Table value and SD convention
> 1.833 is the one-tailed 5% value. For a two-tailed test at 5% with 9 d.f. the table value is 2.262, and $31.62>2.262$ gives the same decision. If the SD is taken with divisor $n$ (so $s/\sqrt{n-1}$ is used), $t=30$, which also leads to rejection.
