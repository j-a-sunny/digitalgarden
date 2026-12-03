---
{"dg-publish":true,"permalink":"/study/3rd-semester/applied-business-statistics/question-bank/mid/2023-january-june/","title":"Mid Term 2023 (January-June)","tags":["study","applied-business-statistics","question-bank","mid-term"],"created":"2026-12-02T22:51:17.865+06:00","updated":"2026-12-02T22:51:16.000+06:00","dg-note-properties":{"title":"Mid Term 2023 (January-June)","course":"Applied Business Statistics","semester":3,"tags":["study","applied-business-statistics","question-bank","mid-term"]}}
---


![attachments/IMG_20261202_223739.jpg](/img/user/Study/3rd%20Semester/Applied%20Business%20Statistics/attachments/IMG_20261202_223739.jpg)

> [!info] About this note
> Worked solutions for the BBA 3rd Semester (L-2, S-I) Mid Term 2023, Applied Business Statistics (05421202). Theory follows [[Study/3rd Semester/Applied Business Statistics/Index Number\|Index Number]] and [[Study/3rd Semester/Applied Business Statistics/1 RV PMF CDF PDF CDF\|1 RV PMF CDF PDF CDF]]. Study notes may contain mistakes, so double-check before relying on them.

---
#### **Question 1 (a): Define random variable, probability function and cumulative distribution function with examples.**

**Random variable (r.v.):** A real-valued function $X$ defined on the sample space that assigns one number to every outcome of a random experiment.

- *Discrete r.v.:* takes a finite or countably infinite set of values. Example: $X$ = number of heads in 2 tosses of a coin, so $X\in\{0,1,2\}$.
- *Continuous r.v.:* takes any value in an interval. Example: $X$ = weight of a biscuit box in grams.

**Probability function:**

- *Discrete* (probability mass function): $f(x)=P(X=x)$ with $f(x)\ge0$ and $\sum f(x)=1$. Example (2 coin tosses): $f(0)=\tfrac14,\ f(1)=\tfrac12,\ f(2)=\tfrac14$.
- *Continuous* (probability density function): $f(x)\ge0$, $\int_{-\infty}^{\infty}f(x)\,dx=1$, and $P(a\le X\le b)=\int_a^b f(x)\,dx$. Example: $f(x)=2x$ for $0<x<1$ (area under the curve is $1$).

**Cumulative distribution function (c.d.f.):** $F(x)=P(X\le x)$.

- Discrete: $F(x)=\sum_{t\le x}f(t)$. Example (2 coin tosses): $F(0)=\tfrac14,\ F(1)=\tfrac34,\ F(2)=1$.
- Continuous: $F(x)=\int_{-\infty}^{x}f(t)\,dt$. Example: for $f(x)=2x$, $F(x)=x^2$ on $0<x<1$.
- Properties: non-decreasing, $F(-\infty)=0$, $F(\infty)=1$, and $P(a<X\le b)=F(b)-F(a)$.

---
#### **Question 1 (b): The p.d.f. of $X$ is $f(x)=Cx^2$ for $0<x<4$ and $0$ otherwise.**

**(i) Find $C$.** The total area under a p.d.f. must be 1:

$$\int_0^4 Cx^2\,dx=C\left[\frac{x^3}{3}\right]_0^4=C\cdot\frac{64}{3}=1\ \Rightarrow\ \mathbf{C=\frac{3}{64}}$$

**(ii) Find $P(1<X<3)$.**

$$P(1<X<3)=\frac{3}{64}\int_1^3 x^2\,dx=\frac{3}{64}\cdot\frac{3^3-1^3}{3}=\frac{26}{64}=\mathbf{\frac{13}{32}=0.40625}$$

**(iii) Find $P(2<X<3)$.**

$$P(2<X<3)=\frac{3}{64}\cdot\frac{3^3-2^3}{3}=\frac{19}{64}=\mathbf{0.2969}$$

---
#### **Question 2 (a): What is an index number? Discuss its importance in business and industry. Explain: (i) time reversal test, (ii) factor reversal test and (iii) cost of living index number.**

**Index number:** A specialised average that measures the relative change in a variable (or a group of related variables such as prices, quantities or values) over time or between places. The base period is set to 100. Example: a wholesale price index of 125 against the base year means wholesale prices rose by 25%.

**Importance in business and industry:**

1. Measures changes in prices, production, sales or cost of living from one period to another.
2. Shows the **purchasing power of money**, and is used to adjust wages, salaries and dearness allowance.
3. Guides **government and business policy** on prices, taxes and wages.
4. Helps **forecast** business conditions, trade cycles and economic activity.
5. Shows the level of **industrialisation** and growth, and lets firms compare their performance with the industry.
6. Used to **deflate** money values into real values (for example, real income from money income).

**(i) Time reversal test.** A good index formula should give the same ratio whichever year is taken as the base. If $P_{01}$ is the index of year 1 on year 0 and $P_{10}$ is the index of year 0 on year 1, then

$$P_{01}\times P_{10}=1$$

Fisher's formula passes it:

$$P_{01}=\sqrt{\frac{\sum p_1q_0}{\sum p_0q_0}\times\frac{\sum p_1q_1}{\sum p_0q_1}},\qquad P_{10}=\sqrt{\frac{\sum p_0q_1}{\sum p_1q_1}\times\frac{\sum p_0q_0}{\sum p_1q_0}}$$

$$P_{01}\times P_{10}=\sqrt{\frac{\sum p_1q_0}{\sum p_0q_0}\cdot\frac{\sum p_1q_1}{\sum p_0q_1}\cdot\frac{\sum p_0q_1}{\sum p_1q_1}\cdot\frac{\sum p_0q_0}{\sum p_1q_0}}=\sqrt1=1$$

Laspeyres and Paasche fail this test.

**(ii) Factor reversal test.** The price index multiplied by the quantity index (with $p$ and $q$ swapped) must equal the value ratio:

$$P_{01}\times Q_{01}=\frac{\sum p_1q_1}{\sum p_0q_0}$$

For Fisher, $Q_{01}=\sqrt{\dfrac{\sum q_1p_0}{\sum q_0p_0}\times\dfrac{\sum q_1p_1}{\sum q_0p_1}}$. Writing $\sum p_1q_0=\sum q_0p_1$ and $\sum p_0q_1=\sum q_1p_0$:

$$P_{01}\times Q_{01}=\sqrt{\frac{\sum p_1q_0}{\sum p_0q_0}\cdot\frac{\sum p_1q_1}{\sum p_0q_1}\cdot\frac{\sum p_0q_1}{\sum p_0q_0}\cdot\frac{\sum p_1q_1}{\sum p_1q_0}}=\sqrt{\left(\frac{\sum p_1q_1}{\sum p_0q_0}\right)^2}=\frac{\sum p_1q_1}{\sum p_0q_0}$$

So Fisher's index passes both reversal tests, which is why it is called the **ideal** index.

**(iii) Cost of living index number (consumer price index).** It measures the change in the amount a family must spend to keep the same standard of living (food, clothing, fuel, housing and so on) between two periods. Two methods give the same result:

- **Aggregate expenditure method:** $\displaystyle\frac{\sum p_1q_0}{\sum p_0q_0}\times100$ (a Laspeyres index, weights are base-year quantities).
- **Family budget method:** $\displaystyle\frac{\sum PV}{\sum V}$, where $P=\dfrac{p_1}{p_0}\times100$ and $V=p_0q_0$.

---
#### **Question 2 (b): Construct the cost of living index number from the data.**

Base year 2022 ($p_0$), current year 2023 ($p_1$), quantities used in 2022 ($q_0$).

| Item | $q_0$ | $p_0$ | $p_1$ | $p_0q_0$ | $p_1q_0$ |
|---|---|---|---|---|---|
| Rice | 8 kg | 640 | 720 | 5120 | 5760 |
| Flour | 6 kg | 300 | 330 | 1800 | 1980 |
| Pulse | 3 kg | 300 | 330 | 900 | 990 |
| Oil | 4 litres | 600 | 620 | 2400 | 2480 |
| **Total** | | | | **10220** | **11210** |

**Aggregate expenditure method:**

$$\text{Cost of living index}=\frac{\sum p_1q_0}{\sum p_0q_0}\times100=\frac{11210}{10220}\times100=\mathbf{109.69}$$

**Check with the family budget method:** price relatives $P=112.5,\ 110,\ 110,\ 103.33$ with weights $V=5120,\ 1800,\ 900,\ 2400$ give $\sum PV=1\,121\,000$, so

$$\frac{\sum PV}{\sum V}=\frac{1\,121\,000}{10220}=109.69$$

**Interpretation:** The cost of living rose by about **9.69%** from 2022 to 2023. A family needs Tk 109.69 in 2023 to buy what Tk 100 bought in 2022.
