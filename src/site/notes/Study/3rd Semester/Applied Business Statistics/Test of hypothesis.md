---
{"dg-publish":true,"permalink":"/study/3rd-semester/applied-business-statistics/test-of-hypothesis/","title":"Test of Hypothesis","tags":["study","applied-business-statistics","hypothesis-testing","t-test","chi-square","f-test"],"created":"2026-12-03T13:25:40.409+06:00","updated":"2026-12-03T13:25:40.000+06:00","dg-note-properties":{"title":"Test of Hypothesis","course":"Applied Business Statistics","semester":3,"source":"[[Test of hypothesis.pptx]]","tags":["study","applied-business-statistics","hypothesis-testing","t-test","chi-square","f-test"]}}
---


> [!info] How to read this note
> Plain text is from the slides, reworded for studying. Callouts titled **Added** are not on the slides. Callouts titled **Slide error** mark mistakes I found in the slides. I re-did every numeric example; where my number differs from the slide you will see a warning.
> Related: [[Study/3rd Semester/Applied Business Statistics/5 Normal Distribution\|5 Normal Distribution]], [[Study/3rd Semester/Applied Business Statistics/6. Analysis of Variance BBA\|6. Analysis of Variance BBA]], [[Study/3rd Semester/Applied Business Statistics/7. Nonparametric Methods 06052021\|7. Nonparametric Methods 06052021]]

> [!summary] Summary
> A **hypothesis test** uses sample data to decide whether to reject a claim ($H_0$) about a population. You choose a test statistic ($t$, $z$, $F$ or $\chi^2$), compare the calculated value with the table value at a chosen significance level $\alpha$ (usually 5% or 1%), and **reject $H_0$ if calculated > table**. The slides cover: one-sample $t$, two-sample $t$, paired $t$, $t$ for correlation, $F$ for two variances, and $\chi^2$ for independence, goodness of fit and $2\times2$ tables (with Yates' correction).

## Key terms

| Term | Meaning |
|---|---|
| Statistical hypothesis | A statement about a population (or its distribution) to be verified from sample data |
| Null hypothesis $H_0$ | The hypothesis tested for possible rejection, assumed true, e.g. $\mu=\mu_0$ |
| Alternative $H_1$ (or $H_A$) | Any other possibility, e.g. $\mu<\mu_0$, $\mu>\mu_0$ or $\mu\ne\mu_0$ |
| Simple hypothesis | Specifies the population completely (both $\mu$ and $\sigma^2$ given) |
| Composite hypothesis | Does not specify the population completely |
| Type I error | Rejecting $H_0$ when it is true |
| Type II error | Accepting $H_0$ when it is false |
| Level of significance $\alpha$ | $P(\text{Type I error})=P(\text{reject }H_0\mid H_0\text{ true})$. Usually 5% or 1% |
| $\beta$ | $P(\text{Type II error})=P(\text{accept }H_0\mid H_0\text{ false})$ |
| Power of test | $1-\beta$ = probability of rejecting $H_0$ when it is false |
| Parameter | Unknown population characteristic ($\mu$, $\sigma^2$) |
| Statistic | Value computed from the sample ($\bar x$, $s^2$) |
| Degrees of freedom (d.f.) | Number of independent observations |
| Standard error (SE) | Standard deviation of a statistic's sampling distribution, e.g. $SE(\bar x)=\sigma/\sqrt n$. The slides also give $SE(s^2)$, printed as $\sigma^2\sqrt2/n$ (read it as $\sigma^2\sqrt{2/n}$, a large-sample approximation) |
| Critical (rejection) region | Values of the test statistic that lead to rejecting $H_0$; separated from the acceptance region by the critical value |
| One-tailed test | $H_1$ points one way ($\theta>\theta_0$ or $\theta<\theta_0$) |
| Two-tailed test | $H_1$: $\theta\ne\theta_0$ |

## Steps to test a hypothesis
1. Know the population distribution and the parameter you are testing.
2. Set up $H_0$ and $H_1$ in terms of the parameter.
3. Choose a suitable test statistic.
4. Split the possible values of the statistic into a rejection region and an acceptance region. Reject $H_0$ if the statistic falls in the rejection region.

Tests named on the slides: $t$ test, normal (d) test, $z$ test, $F$ test and $\chi^2$ test.

> [!tip] Added: test picker
> | Question | Test |
> |---|---|
> | One mean vs a given value, $\sigma$ unknown, small sample | One-sample $t$ |
> | Two independent means, equal unknown variances | Two-sample (pooled) $t$ |
> | Same subjects before and after | Paired $t$ |
> | Is a correlation real? | $t=r\sqrt{n-2}/\sqrt{1-r^2}$ |
> | Two variances equal? | $F$ |
> | Two categorical attributes related? | $\chi^2$ independence |
> | Does data follow a given distribution? | $\chi^2$ goodness of fit |

> [!tip] Added: decision rule in one line
> **Calculated value > table value, reject $H_0$ (significant). Calculated < table value, do not reject.** For a two-tailed $t$ test at 5%, use the $\alpha/2=0.025$ column.

## The $t$ tests

Uses of $t$: tests on means, correlation coefficients and regression coefficients. The slides list five kinds: single mean (Student's $t$), difference of two means (equal variances, unequal variances, paired), correlation coefficient, regression coefficient, rank correlation.

### 1. One-sample $t$ (small sample $n<30$, $\sigma$ unknown)
$H_0:\mu=\mu_0$, $H_1:\mu\ne\mu_0$.
$$t=\frac{\bar x-\mu_0}{s/\sqrt n},\quad (n-1)\text{ d.f.},\qquad s=\sqrt{\tfrac{1}{n-1}\left\{\sum x_i^2-\tfrac{(\sum x_i)^2}{n}\right\}}$$

### 2. Two-sample $t$ (independent samples, $n_1,n_2<30$, equal unknown variances)
$H_0:\mu_1=\mu_2$.
$$t=\frac{\bar x_1-\bar x_2}{s\sqrt{\tfrac1{n_1}+\tfrac1{n_2}}},\quad (n_1+n_2-2)\text{ d.f.},\qquad s=\sqrt{\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}}$$

### 3. Paired $t$ (same units measured twice)
Let $d_i=x_i-y_i$. $H_0:\mu_d=0$.
$$t=\frac{\bar d}{s_d/\sqrt n},\quad (n-1)\text{ d.f.}$$

> [!warning] Slide error
> The slide prints $s_d=\sqrt{\sum d_i^2-(\sum d_i)^2/n}$ without dividing by $(n-1)$. The correct sample SD is $s_d=\sqrt{\dfrac{\sum d_i^2-(\sum d_i)^2/n}{n-1}}$. The worked problems below do use $n-1$.

### 4. $t$ for a correlation coefficient
$H_0:\rho=0$.
$$t=\frac{r\sqrt{n-2}}{\sqrt{1-r^2}},\quad (n-2)\text{ d.f.}$$

> [!note] Slide naming
> The slides call the pooled two-sample test "Fisher's $t$". Many textbooks call it the pooled (Student's) two-sample $t$ test. The slides list both the equal-variance and the unequal-variance case under "Fisher's $t$" but give a formula only for the equal-variance case.

## $F$ test for two variances
$H_0:\sigma_1^2=\sigma_2^2$. Put the **larger** sample variance on top:
$$F=\frac{s_1^2}{s_2^2}\ (s_1^2>s_2^2),\qquad (n_1-1,\ n_2-1)\text{ d.f.}$$

## $\chi^2$ tests
Formula: $\chi^2=\sum\dfrac{(O-E)^2}{E}$. A value of 0 means observed = expected. The bigger it is, the bigger the gap between theory and data. It is a nonparametric test (see [[Study/3rd Semester/Applied Business Statistics/7. Nonparametric Methods 06052021\|7. Nonparametric Methods 06052021]]) and makes no assumption about the population distribution.

**Conditions:** observations independent; random sample; data in original counts (not percentages or ratios); no cell with fewer than 5 observations.

### Test of independence (contingency table)
$H_0$: no association between the attributes. $H_1$: there is association.
- Expected count: $E_{ij}=\dfrac{R_i\times C_j}{N}$. This comes from independence: if the two criteria are independent, the joint probability equals the product of the two marginal probabilities.
- d.f. $=(r-1)(c-1)$.
- A **contingency table** classifies individuals by two attributes in a 2-way table (qualitative variables). A correlation table has the same layout but with quantitative variables. In both, the cells hold frequencies.

### Goodness of fit
$H_0$: the sample comes from the stated theoretical distribution (binomial, Poisson, normal, ...). $H_1$: it does not.

### Shortcut for a $2\times2$ table
| | A1 | A2 | Total |
|---|---|---|---|
| B1 | $a$ | $b$ | $a+b$ |
| B2 | $c$ | $d$ | $c+d$ |
| Total | $a+c$ | $b+d$ | $N$ |

$$\chi^2=\frac{N(ad-bc)^2}{(a+b)(a+c)(b+d)(c+d)},\quad 1\text{ d.f.}$$

The slides derive this by writing each $\frac{(O-E)^2}{E}$ term with $E(a)=\frac{(a+b)(a+c)}{N}$ etc.; every term has the numerator $\frac{(ad-bc)^2}{N^2}$ times a reciprocal, and adding them gives the shortcut.

### Yates' correction (small cell, below 5)
If $ad>bc$: subtract $\tfrac12$ from $a$ and $d$, add $\tfrac12$ to $b$ and $c$ (reverse if $ad<bc$). The statistic becomes
$$\chi^2=\frac{N\left(\lvert ad-bc\rvert-\tfrac N2\right)^2}{(a+b)(a+c)(b+d)(c+d)}$$

> [!warning] Slide error
> The slide prints this as $N\{ad-bc-N/2\}^2$ with no absolute value. If $ad<bc$ that gives the wrong sign inside the bracket, so use $\lvert ad-bc\rvert$.

## Worked problems

Quick reference (full questions and step-by-step solutions follow below):

| # | Test | Calculated | Table value | Decision |
|---|---|---|---|---|
| 1 | One-sample $t$ | $-3.51$ | 2.26 (9 d.f.) | Reject $H_0$ |
| 2 | One-sample $t$ | $-2.68$ | 2.09 (19 d.f.) | Reject $H_0$ |
| 3 | One-sample $t$ | 2.82 | 2.262 (9 d.f.) | Reject $H_0$ |
| 4 | Two-sample $t$ | 2.80 | 2.086 (20 d.f.) | **Reject $H_0$** (slide says accept, see warning) |
| 5 | Two-sample $t$ | 0.50 | 2.228 (10 d.f.) | Do not reject |
| 6 | Paired $t$ | 0.62 | 2.365 (7 d.f.) | Do not reject |
| 7 | Paired $t$ | 0.74 | 2.262 (9 d.f.) | Do not reject |
| 8 | $t$ for $r$ | 7.16 | 2.306 (8 d.f.) | Reject $H_0$ |
| F | $F$ test | 2.14 | 3.11 (11, 9 d.f.) | Do not reject |
| 9 | $\chi^2$ 3×3 | 90.52 (91.43 unrounded) | 9.49 (4 d.f.) | Reject $H_0$ |
| 10 | $\chi^2$ 2×2 | 9.48 | 3.84 (1 d.f.) | Reject $H_0$ |
| 11 | $\chi^2$ 2×2 + Yates | 40.79 | 6.635 (1 d.f., 1%) | Reject $H_0$ |

### $t$ tests

#### Problem 1: biscuit boxes (one-sample $t$)
> [!question] Question
> The following results are obtained from a sample of 10 boxes of biscuits. Mean weight content = 490 gms and SD of the weight = 9 gms. Could the sample come from a population having a mean of 500 gms? [Given that $t_{0.05}=2.26$ for 9 d.f.]

**Solution**
1. **Hypotheses:** $H_0:\mu=500$ g, $H_1:\mu\ne500$ g (two-tailed).
2. **Test:** one-sample $t$, because the sample is small ($n=10$) and $\sigma$ is unknown.
3. **Data:** $n=10$, $\bar x=490$, $s=9$, $\mu_0=500$.
4. **Standard error:** $s/\sqrt n=9/\sqrt{10}=9/3.162=2.846$.
5. **Statistic:** $t=\dfrac{490-500}{2.846}=-3.51$ with $n-1=9$ d.f. Only the size matters for a two-tailed test, so $\lvert t\rvert=3.51$.
6. **Table value:** $t_{0.05}=2.26$ for 9 d.f.
7. **Decision:** $3.51>2.26$, so $t$ is significant and we **reject $H_0$**. The sample does not come from a population with mean 500 g.

#### Problem 2: sample of 20 items (one-sample $t$)
> [!question] Question
> A sample of 20 items has mean 42 units and standard deviation 5 units. Test the assumption that it is a random sample from a normal population with mean 45 units. [Given that $t_{0.05}=2.09$ for 19 d.f.]

**Solution**
1. **Hypotheses:** $H_0:\mu=45$, $H_1:\mu\ne45$.
2. **Data:** $n=20$, $\bar x=42$, $s=5$, $\mu_0=45$.
3. **Standard error:** $5/\sqrt{20}=5/4.472=1.118$.
4. **Statistic:** $t=\dfrac{42-45}{1.118}=-2.68$ with $20-1=19$ d.f.
5. **Table value:** 2.09 (two-tailed 5%, 19 d.f.).
6. **Decision:** $2.68>2.09$, so **reject $H_0$**. The sample is unlikely to come from a population with mean 45.

#### Problem 3: share prices (one-sample $t$)
> [!question] Question
> Prices of shares of a company on different days in a month were found to be: 66, 65, 69, 70, 69, 71, 70, 63, 64 and 68. Discuss whether the mean price of the shares in the month is 65.

**Solution**
1. **Hypotheses:** $H_0:\mu=65$ tk, $H_1:\mu\ne65$ tk.
2. **Working table:**

| $x_i$ | 66 | 65 | 69 | 70 | 69 | 71 | 70 | 63 | 64 | 68 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $x_i^2$ | 4356 | 4225 | 4761 | 4900 | 4761 | 5041 | 4900 | 3969 | 4096 | 4624 | 45633 |

   $\sum x_i=675$, $\sum x_i^2=45633$, $n=10$.
3. **Mean:** $\bar x=675/10=67.5$.
4. **Sum of squares about the mean:** $\sum x_i^2-\dfrac{(\sum x_i)^2}{n}=45633-\dfrac{675^2}{10}=45633-45562.5=70.5$.
5. **Standard deviation:** $s=\sqrt{70.5/9}=\sqrt{7.833}=2.80$.
6. **Statistic:** $t=\dfrac{67.5-65}{2.80/\sqrt{10}}=\dfrac{2.5}{0.885}=2.82$ with 9 d.f.
7. **Table value:** 2.262 (two-tailed 5%, 9 d.f.).
8. **Decision:** $2.82>2.262$, so **reject $H_0$**. The mean price is not 65.

> [!warning] Slide errors
> - The slide's table shows $\sum x_i^2=40622$. The squares add to **45633**. The working line also uses $(604)^2/9$ where it should be $(675)^2/10$. The slide still reaches $s=2.80$.
> - The slide compares with 1.833, the **one-tailed** 5% value for 9 d.f. This test is two-tailed, so use 2.262. The decision is the same.

#### Problem 4: two samples of 10 and 12 (two-sample $t$)
> [!question] Question
> Two independent random samples of size 10 and 12 obtained from normal populations give means 22 and 25 respectively and variances 9 and 4 respectively. Test the equality of population means. [Given that $t_{0.05}=2.806$ with 20 d.f.]

**Solution**
1. **Hypotheses:** $H_0:\mu_1=\mu_2$, $H_1:\mu_1\ne\mu_2$.
2. **Data:** $n_1=10$, $\bar x_1=22$, $s_1^2=9$; $n_2=12$, $\bar x_2=25$, $s_2^2=4$. Population variances are unknown but assumed equal, so use the pooled $t$.
3. **Pooled SD:** $s=\sqrt{\dfrac{(10-1)(9)+(12-1)(4)}{10+12-2}}=\sqrt{\dfrac{81+44}{20}}=\sqrt{6.25}=2.5$.
4. **Standard error of the difference:** $s\sqrt{\tfrac1{10}+\tfrac1{12}}=2.5\times\sqrt{0.1833}=2.5\times0.4282=1.070$.
5. **Statistic:** $t=\dfrac{22-25}{1.070}=-2.80$ with $10+12-2=20$ d.f.
6. **Table value:** two-tailed 5% for 20 d.f. is **2.086**.
7. **Decision:** $2.80>2.086$, so **reject $H_0$** at 5%: the population means differ.

> [!warning] Slide error
> The slide uses 2.806 as "$t_{0.05}$ for 20 d.f." and **accepts** $H_0$. The two-tailed 5% value is 2.086 (2.845 is the 1% value), so at 5% the conclusion is the opposite of the slide. The slide gets 2.79 by rounding $\sqrt{1/10+1/12}$ to 0.43; the exact $t$ is 2.80. At the 1% level (2.845) you would not reject. Check with your teacher which level and table value they want.

#### Problem 5: drugs A and B (two-sample $t$)
> [!question] Question
> Two different drugs A and B were tried on certain patients for increasing weight. 5 persons were given drug A and 7 persons were given drug B. The increase in weight (in lb) is given below. Do the two drugs differ significantly with regard to their effect in increasing weight?
>
> | Drug A | 8 | 12 | 13 | 9 | 3 | | |
> |---|---|---|---|---|---|---|---|
> | Drug B | 10 | 8 | 12 | 15 | 6 | 8 | 11 |

**Solution**
1. **Hypotheses:** $H_0:\mu_1=\mu_2$, $H_1:\mu_1\ne\mu_2$.
2. **Working table:**

| Drug A $x_{1i}$ | $x_{1i}^2$ | Drug B $x_{2j}$ | $x_{2j}^2$ |
|---|---|---|---|
| 8 | 64 | 10 | 100 |
| 12 | 144 | 8 | 64 |
| 13 | 169 | 12 | 144 |
| 9 | 81 | 15 | 225 |
| 3 | 9 | 6 | 36 |
| | | 8 | 64 |
| | | 11 | 121 |
| $\sum=45$ | $\sum=467$ | $\sum=70$ | $\sum=754$ |

3. **Drug A:** $\bar x_1=45/5=9$. $s_1^2=\dfrac{467-45^2/5}{5-1}=\dfrac{467-405}{4}=15.5$.
4. **Drug B:** $\bar x_2=70/7=10$. $s_2^2=\dfrac{754-70^2/7}{7-1}=\dfrac{754-700}{6}=9$.
5. **Pooled variance:** $s^2=\dfrac{(5-1)(15.5)+(7-1)(9)}{5+7-2}=\dfrac{62+54}{10}=11.6$, so $s=3.41$.
6. **Statistic:** $t=\dfrac{9-10}{3.41\sqrt{1/5+1/7}}=\dfrac{-1}{3.41\times0.5855}=-0.50$ with $5+7-2=10$ d.f.
7. **Table value:** 2.228 (two-tailed 5%, 10 d.f.).
8. **Decision:** $0.50<2.228$, so **do not reject $H_0$**. The two drugs do not differ significantly in their effect on weight gain.

> [!warning] Slide error
> The slide says "10 d.f." in one place and "18 d.f." in another. It is $5+7-2=10$ d.f. The 1.812 it quotes is a one-tailed value. Same decision.

#### Problem 6: coaching and test marks (paired $t$)
> [!question] Question
> 8 students were given a test in statistics and after 1 month's coaching they were given another test of similar nature. The increase in their marks in the 2nd test over the 1st are: 4, −2, 6, −8, 12, 5, −7 and 2. Do the marks indicate that the students gained from coaching? [Given that $t_{0.05}=2.37$ with 7 d.f.]

**Solution**
1. **Hypotheses:** $H_0:\mu_d=0$ (no gain), $H_1:\mu_d\ne0$. The same students are tested twice, so use the paired $t$ on the differences $d_i$ (already given).
2. **Sums:** $\sum d_i=4-2+6-8+12+5-7+2=12$. $\sum d_i^2=16+4+36+64+144+25+49+4=342$. $n=8$.
3. **Mean difference:** $\bar d=12/8=1.5$.
4. **Variance of differences:** $s_d^2=\dfrac{342-12^2/8}{8-1}=\dfrac{342-18}{7}=46.29$, so $s_d=6.80$.
5. **Statistic:** $t=\dfrac{1.5}{6.80/\sqrt8}=\dfrac{1.5}{2.405}=0.62$ with $8-1=7$ d.f. (the slide rounds to 0.63).
6. **Table value:** 2.365, written 2.37 on the slide (two-tailed 5%, 7 d.f.).
7. **Decision:** $0.62<2.365$, so **do not reject $H_0$**. There is no evidence that the students gained from coaching.

#### Problem 7: clerks before and after training (paired $t$)
> [!question] Question
> 10 persons were appointed in a clerical position in an office. Their performance was noted by giving a test and the marks were recorded out of 50. They were given 6 months' training and then a test, and marks were recorded out of 50. Have the employees benefited by the training?
>
> | Before training | 25 | 20 | 35 | 15 | 42 | 28 | 26 | 44 | 35 | 48 |
> |---|---|---|---|---|---|---|---|---|---|---|
> | After training | 26 | 20 | 34 | 13 | 43 | 40 | 29 | 41 | 36 | 46 |

**Solution**
1. **Assumptions:** the data come from a bivariate normal population; the population variance is unknown.
2. **Hypotheses:** $H_0:\mu_d=0$, $H_1:\mu_d\ne0$.
3. **Working table** with $d_i=y_i-x_i$ (after minus before):

| Before | 25 | 20 | 35 | 15 | 42 | 28 | 26 | 44 | 35 | 48 | |
|---|---|---|---|---|---|---|---|---|---|---|---|
| After | 26 | 20 | 34 | 13 | 43 | 40 | 29 | 41 | 36 | 46 | |
| $d_i$ | 1 | 0 | −1 | −2 | 1 | 12 | 3 | −3 | 1 | −2 | $\sum=10$ |
| $d_i^2$ | 1 | 0 | 1 | 4 | 1 | 144 | 9 | 9 | 1 | 4 | $\sum=174$ |

4. **Mean difference:** $\bar d=10/10=1.0$.
5. **SD of differences:** $s_d=\sqrt{\dfrac{174-10^2/10}{10-1}}=\sqrt{\dfrac{164}{9}}=\sqrt{18.22}=4.27$.
6. **Statistic:** $t=\dfrac{1.0}{4.27/\sqrt{10}}=\dfrac{1.0}{1.350}=0.74$ with $10-1=9$ d.f.
7. **Table value:** 2.262 (two-tailed 5%, 9 d.f.).
8. **Decision:** $0.74<2.262$, so **do not reject $H_0$**. There is no evidence that the training helped.

> [!warning] Slide errors
> The slide says "5 d.f." in its comment. The correct d.f. is $n-1=9$, and the 2.262 it quotes is for 9 d.f. It also prints $s_d=4.29$ once and 4.269 in the $t$ line; the correct value is 4.27.

#### Problem 8: expenditure and sales (t for correlation)
> [!question] Question
> In a study of the relationship between expenditure ($X$) and annual sales volume ($Y$), a random sample of 10 firms yielded the correlation coefficient $r=0.93$. Can we conclude on the basis of this data that $X$ and $Y$ are linearly related? [Given that $t_{0.05}=2.306$ with 8 d.f.]

**Solution**
1. **Hypotheses:** $H_0:\rho=0$ (no linear relationship), $H_1:\rho\ne0$.
2. **Data:** $n=10$, $r=0.93$.
3. **Numerator:** $r\sqrt{n-2}=0.93\times\sqrt8=0.93\times2.828=2.63$.
4. **Denominator:** $\sqrt{1-r^2}=\sqrt{1-0.8649}=\sqrt{0.1351}=0.3675$ (the slide rounds to 0.37).
5. **Statistic:** $t=2.63/0.3675=7.16$ with $n-2=8$ d.f.
6. **Table value:** 2.306 (two-tailed 5%, 8 d.f.).
7. **Decision:** $7.16>2.306$, so **reject $H_0$**. $X$ and $Y$ are linearly related.

### $F$ test (variances of two samples)

> [!question] Question
> Two random samples drawn from two normal populations are:
>
> | Sample-I | 20 | 16 | 26 | 27 | 23 | 22 | 18 | 24 | 25 | 19 | | |
> |---|---|---|---|---|---|---|---|---|---|---|---|---|
> | Sample-II | 27 | 33 | 42 | 35 | 32 | 34 | 38 | 28 | 41 | 43 | 30 | 37 |
>
> Obtain estimates of the variance of the population and test whether the two populations have the same variances.

**Solution**
1. **Assumptions:** the samples come from normal populations, are independent, and the population variances are unknown.
2. **Hypotheses:** $H_0:\sigma_1^2=\sigma_2^2$, $H_1:\sigma_1^2\ne\sigma_2^2$.
3. **Sample I** ($n_1=10$): $\sum x=220$, $\sum x^2=4960$. $s_1^2=\dfrac{4960-220^2/10}{9}=\dfrac{4960-4840}{9}=\dfrac{120}{9}=13.33$.
4. **Sample II** ($n_2=12$): $\sum x=420$, $\sum x^2=15014$. $s_2^2=\dfrac{15014-420^2/12}{11}=\dfrac{15014-14700}{11}=\dfrac{314}{11}=28.55$.
5. **Statistic:** put the larger variance on top: $F=\dfrac{28.55}{13.33}=2.14$ with $(12-1,\ 10-1)=(11,\ 9)$ d.f.
6. **Table value:** $F_{0.05}(11,9)=3.11$ (exact 3.10).
7. **Decision:** $2.14<3.11$, so **do not reject $H_0$**. The two population variances are not significantly different.

> [!warning] Slide error
> In the working table the ninth value of Sample II is printed as 45, but the problem statement and the totals ($\sum x=420$, $\sum x^2=15014$) use **41**.

### $\chi^2$ problems

#### Problem 9: 3×3 independence (PSTU graduates)
> [!question] Question
> A sample survey of PSTU graduates employed in various organizations gave the following results. Is there any relationship between utilization of education and type of organization?
>
> | Types of organisation | Fully utilized | Partially utilized | Very little/not at all |
> |---|---|---|---|
> | Research & Education | 112 | 19 | 6 |
> | Banking | 88 | 27 | 1 |
> | Others | 27 | 40 | 26 |

**Solution**
1. **Hypotheses:** $H_0$: there is no relationship between utilization of education and type of organization. $H_1$: there is a relationship.
2. **Totals:** rows 137, 116, 93; columns 227, 86, 33; $N=346$.
3. **Expected counts** $E_{ij}=R_iC_j/N$, for example $E_{11}=137\times227/346=90$ and $E_{12}=137\times86/346=34$. The table below shows observed (expected).

| Organisation | Fully | Partly | Very little/not at all | Total |
|---|---|---|---|---|
| Education & research | 112 (90) | 19 (34) | 6 (13) | 137 |
| Banking | 88 (76) | 27 (29) | 1 (11) | 116 |
| Others | 27 (61) | 40 (23) | 26 (9) | 93 |
| Total | 227 | 86 | 33 | 346 |

4. **Contribution $(O-E)^2/E$ of each cell:**

| Organisation | Fully | Partly | Very little/not at all |
|---|---|---|---|
| Education & research | 5.38 | 6.62 | 3.77 |
| Banking | 1.89 | 0.14 | 9.09 |
| Others | 18.95 | 12.57 | 32.11 |

5. **Statistic:** $\chi^2=\sum\dfrac{(O-E)^2}{E}=90.52$ with $(3-1)(3-1)=4$ d.f.
6. **Table value:** 9.49 (5%, 4 d.f.).
7. **Decision:** $90.52>9.49$, so **reject $H_0$**. The use of education depends on the type of organization. The biggest contributions come from "Others" (26 observed vs 9 expected in the last column) and "Others" fully utilized (27 vs 61).

> [!note] Rounding
> With unrounded expected counts the statistic is **91.43**. The slide rounds the expected counts to whole numbers and gets 90.52. The decision is identical.

#### Problem 10: 2×2 vaccine
> [!question] Question
> The following are the results of an investigation to examine the effectiveness of a certain vaccine used to prevent a specific disease of domestic animals. Is there any relationship between application of the vaccine and the situation of the animals?
>
> | Situation | Vaccinated | Not vaccinated |
> |---|---|---|
> | Diseased | 12 | 16 |
> | Non-diseased | 26 | 6 |

**Solution**
1. **Hypotheses:** $H_0$: no relationship between vaccine and situation. $H_1$: there is a relationship.
2. **Add the totals.** This is a $2\times2$ table, so use the shortcut formula with $a=12$, $b=16$, $c=26$, $d=6$.

| Situation | Vaccinated | Not vaccinated | Total |
|---|---|---|---|
| Diseased | 12 | 16 | 28 |
| Non-diseased | 26 | 6 | 32 |
| Total | 38 | 22 | $N=60$ |

3. **Cross products:** $ad=12\times6=72$, $bc=16\times26=416$, $ad-bc=-344$, and $(ad-bc)^2=118336$.
4. **Numerator:** $N(ad-bc)^2=60\times118336=7100160$.
5. **Denominator:** $(a+b)(a+c)(b+d)(c+d)=28\times38\times22\times32=749056$.
6. **Statistic:** $\chi^2=7100160/749056=9.48$ with 1 d.f.
7. **Table value:** 3.84 (5%, 1 d.f.).
8. **Decision:** $9.48>3.84$, so **reject $H_0$**. The vaccine and disease status are related.

#### Problem 11: 2×2 with Yates' correction
> [!question] Question
> Preventives were applied for Ranikhet disease in a small poultry farm and after one month the following situation was found. Is there any relationship between preventive and situation? [Given that $\chi^2_{0.01}=6.635$ with 1 d.f.]
>
> | Situation | Preventive applied | Not applied |
> |---|---|---|
> | Number died | 3 | 35 |
> | Number alive | 47 | 15 |

**Solution**
1. **Hypotheses:** $H_0$: no relationship between preventive and situation. $H_1$: there is a relationship.
2. **Totals:** died 38, alive 62; applied 50, not applied 50; $N=100$.
3. **Check cell sizes:** one cell (the 3) is below 5, so Yates' correction is needed.
4. **Cross products:** with $a=3$, $b=35$, $c=47$, $d=15$: $ad=45$, $bc=1645$, so $\lvert ad-bc\rvert=1600$.
5. **Correct for continuity:** $\lvert ad-bc\rvert-N/2=1600-50=1550$, and $1550^2=2402500$.
6. **Numerator:** $100\times2402500=240250000$.
7. **Denominator:** $(a+b)(a+c)(b+d)(c+d)=38\times50\times50\times62=5890000$.
8. **Statistic:** $\chi^2=240250000/5890000=40.79$ with 1 d.f.
9. **Table value:** 6.635 (1%, 1 d.f.).
10. **Decision:** $40.79>6.635$, so the result is highly significant and we **reject $H_0$**. The preventive and the animals' situation are related.

> [!warning] Slide notation
> Problem 11 labels the 6.635 as "$t_{0.01}$". It is the $\chi^2$ table value at 1% with 1 d.f.

> [!tip] Added: memory aids
> - **Type I = "false alarm"** (reject a true $H_0$, probability $\alpha$). **Type II = "missed detection"** (keep a false $H_0$, probability $\beta$).
> - Degrees of freedom: one-sample $t$: $n-1$. Two-sample $t$: $n_1+n_2-2$. Paired: $n-1$. Correlation: $n-2$. $\chi^2$ table: $(r-1)(c-1)$.
> - Small $p$ (calculated beyond the table value) means **reject**.

## Self-test questions

> [!question]- Self-test 1: What is a Type I error and how is its probability written?
> Rejecting $H_0$ when it is true. Its probability is the level of significance $\alpha$.

> [!question]- Self-test 2: How many d.f. for a $\chi^2$ test on a 3×4 table?
> $(3-1)(4-1)=6$.

> [!question]- Self-test 3: When do you apply Yates' correction?
> For a $2\times2$ table when a cell frequency is small (below 5). Move each cell $\tfrac12$ toward the expected counts, which gives $N(\lvert ad-bc\rvert-N/2)^2/\dots$.

> [!question]- Self-test 4: In the $F$ test, which variance goes on top?
> The larger one, so $F\ge1$.

> [!question]- Self-test 5: A paired design has 12 pairs. How many d.f.?
> $12-1=11$.
