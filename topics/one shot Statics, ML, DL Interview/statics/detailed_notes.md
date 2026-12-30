# Complete Statistics for Data Science — Detailed Study & Interview Notes

**Source:** *Complete Statistics For Data Science In 6 hours By Krish Naik* (`LZzq1zSL1bs`)  
**Transcript:** [001_Complete Statistics For Data Science In 6 hours By Krish Naik_LZzq1zSL1bs.txt](file:///home/akhand/Desktop/backend_from_the_first_priciple/topics/one%20shot%20Statics,%20ML,%20DL%20Interview/statics/001_Complete%20Statistics%20For%20Data%20Science%20In%206%20hours%20By%20Krish%20Naik_LZzq1zSL1bs.txt)

---

## Table of Contents
1. [Course Roadmap & Big Picture](#1-course-roadmap--big-picture-0006)
2. [What is Statistics & Data?](#2-what-is-statistics--data-0401)
3. [Types of Statistics](#3-types-of-statistics-0654)
4. [Population vs. Sample](#4-population-vs-sample-1113)
5. [Sampling Techniques](#5-sampling-techniques-1421)
6. [Variables & Classification](#6-variables--classification-2422)
7. [Variable Measurement Scales](#7-variable-measurement-scales-3043)
8. [Frequency Distribution, Bar Graphs, Histograms & PDF](#8-frequency-distribution-bar-graphs-histograms--pdf-3448)
9. [Measures of Central Tendency](#9-measures-of-central-tendency-4228)
10. [Measures of Dispersion](#10-measures-of-dispersion-5706)
11. [Percentiles, Quartiles, Five-Number Summary & Outlier Removal (IQR)](#11-percentiles-quartiles-five-number-summary--outlier-removal-iqr-010804)
12. [Box Plots & Sample Variance (Bessel's Correction)](#12-box-plots--sample-variance-012149)
13. [Gaussian / Normal Distribution & Empirical Formula](#13-gaussian--normal-distribution--empirical-formula-012855)
14. [Z-Score & Standard Normal Distribution](#14-z-score--standard-normal-distribution-013625)
15. [Standardization vs. Normalization (Feature Scaling)](#15-standardization-vs-normalization-feature-scaling-014315)
16. [Practical Z-Score & Z-Table Interview Problems](#16-practical-z-score--z-table-interview-problems-014806)
17. [Python / Google Colab Implementations (EDA & Outlier Detection)](#17-python--google-colab-implementations-020959)
18. [Probability Fundamentals & Rules](#18-probability-fundamentals--rules-023136)
19. [Independent vs. Dependent Events & Multiplication Rule](#19-independent-vs-dependent-events--multiplication-rule-024430)
20. [Permutations and Combinations](#20-permutations-and-combinations-025121)
21. [Intuitive Understanding of p-value](#21-intuitive-understanding-of-p-value-025615)
22. [Inferential Statistics: Hypothesis Testing, $\alpha$, & Confidence Intervals](#22-inferential-statistics-hypothesis-testing-alpha--confidence-intervals-025900)
23. [Type I and Type II Errors](#23-type-i-and-type-ii-errors-031050)
24. [One-Tailed vs. Two-Tailed Tests](#24-one-tailed-vs-two-tailed-tests-031935)
25. [Point Estimate, Standard Error & Calculating Confidence Intervals](#25-point-estimate-standard-error--calculating-confidence-intervals-032542)
26. [One-Sample Z-Test](#26-one-sample-z-test-034619)
27. [One-Sample T-Test](#27-one-sample-t-test-035837)
28. [Chi-Square ($\chi^2$) Test](#28-chi-square-chi2-test-040602)
29. [Practical Hypothesis Testing in Python](#29-practical-hypothesis-testing-in-python-042050)
30. [Covariance](#30-covariance-042700)
31. [Pearson Correlation Coefficient](#31-pearson-correlation-coefficient-043307)
32. [Spearman's Rank Correlation Coefficient](#32-spearmans-rank-correlation-coefficient-043609)
33. [Deriving P-Value Manually from Z-Score](#33-deriving-p-value-manually-from-z-score-045333)
34. [Key Probability Distributions & Transformations](#34-key-probability-distributions--transformations-051323)
35. [Central Limit Theorem (CLT)](#35-central-limit-theorem-clt-052556)

---

## 1. Course Roadmap & Big Picture `[00:06]`
Statistics for Data Science, Data Analysis, and BI is broadly divided into **Descriptive Statistics** and **Inferential Statistics**:
- **Descriptive Statistics:** Summarizing/organizing data using Measures of Central Tendency (Mean, Median, Mode), Measures of Dispersion (Variance, Standard Deviation), Histograms, Box/Whisker plots, PDF, CDF, KDE, Probability & Permutations, Distributions (Gaussian/Normal, Log-Normal, Binomial, Bernoulli, Pareto/Power Law, Standard Normal), Transformations, Standardization, and Q-Q plots.
- **Inferential Statistics:** Hypothesis Testing (Null & Alternate Hypothesis, p-values), Confidence Intervals, Z-test, T-test, ANOVA (F-test, factorial ANOVA — deferred to a separate 1-hour video), Chi-square test, and reading Z / T / Chi-square tables.

---

## 2. What is Statistics & Data? `[04:01]`
- **Statistics:** The science of **collecting, organizing, and analyzing data**.
  - **Core Goal:** Better **decision-making** (improving products, achieving business goals).
- **Data:** Facts or pieces of information that **can be measured**.
  - *Examples:* IQ scores of students in a class (`55, 75, 65, ...`), ages of students (`30, 25, 24, 23, 27, 28`).

---

## 3. Types of Statistics `[06:54]`

| Type | Definition | Example |
| :--- | :--- | :--- |
| **Descriptive Statistics** | Consists of **organizing and summarizing** data. | Given marks of 20 students in one math class (`84, 86, 78, ...`), find the average marks or passing percentage of that class. |
| **Inferential Statistics** | Technique where we use measured sample data to **form conclusions** about a larger population. | Asking: *"Are the marks of students in this math classroom similar to the marks of all math classrooms in the entire college?"* |

---

## 4. Population vs. Sample `[11:13]`
- **Population ($N$):** The complete set of all individuals/items of interest (denoted by **capital $N$**).
  - *Example:* All voters in Goa/UP; all math classrooms in a college.
- **Sample ($n$):** A subset selected from the population (denoted by **small $n$**).
  - *Example:* Voters surveyed across selected regions for an exit poll; one math classroom out of five in the college.

---

## 5. Sampling Techniques `[14:21]`

1. **Simple Random Sampling `[14:35]`**
   - Every member of the population $N$ has an **equal chance** of being selected for sample $n$.
   - *Use cases:* Exit polls.
   - *Limitation:* Not suitable when domain constraints apply (e.g., clinical drug trials requiring medical history screening).

2. **Stratified Sampling `[15:48]`**
   - Population $N$ is split into **non-overlapping groups** called **strata** (layers), and samples are drawn from each group.
   - *Examples:* Gender (`Male`, `Female`), Age brackets (`0–10`, `10–20`, `20–40`, `40–100`), mutually exclusive professions (`Doctors`, `Engineers`).
   - *Interview Key Point:* Groups **must not overlap** (e.g., classifying developers by `.NET`, `PHP`, `Python` may overlap unless enforced as mutually exclusive).

3. **Systematic Sampling `[18:34]`**
   - Pick every **$k$-th / $n$-th individual** from the population $N$ in order.
   - *Example:* Outside a mall, asking every 7th or 8th person to complete a COVID survey.

4. **Convenience / Voluntary Response Sampling `[19:58]`**
   - Sample only individuals who are readily accessible, willing, or have specific domain expertise/relevance.
   - *Examples:* Surveying only Data Science practitioners/enthusiasts for a Data Science survey; RBI targeting homemakers/women for household expenditure surveys.

- **Key Takeaway `[21:54]`:** Sampling choice depends on the **use case**.

---

## 6. Variables & Classification `[24:22]`
- **Variable:** A property that can take on any value (e.g., height, weight).

### A. Quantitative Variables (Numerical) `[25:24]`
Measured numerically; arithmetic operations (`+`, `-`, `*`, `/`) are meaningful.
- **Discrete Variables `[28:09]`:** Whole/countable numbers only (no fractions).
  - *Examples:* Number of bank accounts (`2, 3, 4`), number of children in a family (`2, 3`, never `2.5`), population of a state.
- **Continuous Variables `[28:47]`:** Can take any value (including decimals) within a range.
  - *Examples:* Height (`172.5 cm`), weight (`99.75 kg`), rainfall (`1.25 inches`), river length, song length, blood pressure.

### B. Qualitative / Categorical Variables `[25:34]`
Represent categories/characteristics; arithmetic operations do not apply.
- *Examples:* Gender (`Male`, `Female`), Marital status, Blood group (`A+`, `A-`), T-shirt size (`S`, `M`, `L`, `XL`), discretized/binned labels (e.g., IQ brackets: `0–10` = Less, `10–50` = Medium, `50–100` = Good).
- *Note on Pin Code `[30:23]`*: Stored as numbers, but behaves as discrete/categorical rather than continuous quantitative data.

---

## 7. Variable Measurement Scales `[30:43]`
1. **Nominal `[31:34]`:** Categorical/qualitative labels with **no inherent order**.
   - *Examples:* Colors, gender, flower type.
   - *Interview Q:* Difference between Nominal and Ordinal data? (Nominal has no order; Ordinal has meaningful order).
2. **Ordinal `[32:07]`:** **Order matters**, exact numerical magnitude/difference does not.
   - *Example:* Student ranks (`1st, 2nd, 3rd, 4th, 5th`) assigned from marks (`100, 96, 85, 57, 44`).
3. **Interval `[33:30]`:** **Order matters, values matter, and NO natural/true zero exists**.
   - *Examples:* Temperature in Fahrenheit (`70–80°F`, `80–90°F` — `0°F` does not mean "no temperature"), distance slab packages (`0–60 km` in cab rides).
4. **Ratio `[34:44]`:** Mentioned as the 4th measurement scale (left as an exercise in this segment).

---

## 8. Frequency Distribution, Bar Graphs, Histograms & PDF `[34:48]`
- **Frequency Distribution Table:** Lists categories/intervals alongside their counts (e.g., `Rose: 3`, `Lily: 4`, `Sunflower: 2`).
- **Cumulative Frequency `[36:20]`:** Running sum of frequencies (`3`, `3+4 = 7`, `7+2 = 9`), ending at the total sample count.
- **Bar Graph vs. Histogram `[36:55]`:**
  - **Bar Graph:** For **discrete / categorical** variables (x-axis = categories, y-axis = frequency).
  - **Histogram:** For **continuous** variables (x-axis = grouped into **bins**, default bin count commonly `10`; y-axis = frequency).
- **Probability Density Function (PDF) `[41:04]`:** Obtained by **smoothening a histogram** using **Kernel Density Estimator (KDE)**.

---

## 9. Measures of Central Tendency `[42:28]`
Measures used to determine the **center** of a data distribution (`Mean`, `Median`, `Mode`).

### A. Arithmetic Mean (Average) `[42:53]`
- **Population Mean ($\mu$):** $\mu = \frac{\sum_{i=1}^{N} x_i}{N}$
- **Sample Mean ($\bar{x}$):** $\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}$
- **Weakness (Sensitivity to Outliers) `[47:00]`:** Adding a single outlier `100` to `{1, 1, 2, 2, 3, 3, 4, 5, 5, 6}` ($\mu = 3.2$) shifts the mean to $\frac{132}{11} = 12$.

### B. Median `[48:50]`
- **Steps:** Sort numbers in ascending order; pick middle element (if odd) or average of two middle elements (if even).
- **Key Takeaway:** Median is **robust to outliers** (`3.2` $\rightarrow$ `12` for Mean vs. `3` $\rightarrow$ `3.5` for Median).

### C. Mode `[53:06]`
- **Definition:** The **most frequent element** in the dataset.
- **Best Use Case:** Works very well for **categorical variables** (e.g., replacing missing flower values with the most frequent flower).

### D. Missing Value Imputation Takeaway `[55:20]`
- **Categorical features:** Use **Mode**.
- **Bounded numerical features without extreme outliers:** Use **Mean**.
- **Unbounded numerical features with outliers:** Prefer **Median**.

---

## 10. Measures of Dispersion `[57:06]`
**Dispersion = Spread** — measures how spread out data points are around the mean.
- **Why Mean Alone Isn't Enough `[58:04]`:** `{1, 1, 2, 2, 4}` and `{2, 2, 2, 2, 2}` both have mean $= 2$, yet have completely different spreads.

### A. Variance `[57:32]`
- **Population Variance ($\sigma^2$):**
  $$\sigma^2 = \frac{\sum_{i=1}^{N} (x_i - \mu)^2}{N}$$
- **Sample Variance ($s^2$):**
  $$s^2 = \frac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n - 1}$$
- **Visual Intuition `[01:02:05]`:** Higher variance produces a flatter, wider bell curve; lower variance produces a taller, narrower peak.

### B. Standard Deviation ($\sigma$ or $s$) `[01:03:27]`
- **Formula:** $\sigma = \sqrt{\sigma^2}$ (square root of variance).
- **Interpretation:** Measures how far values lie from the mean in standard deviation units.

---

## 11. Percentiles, Quartiles, Five-Number Summary & Outlier Removal (IQR) `[01:08:04]`

### A. Percentage vs. Percentile `[01:08:30]`
- **Percentage:** $\frac{\text{Favorable count}}{\text{Total count}} \times 100$.
- **Percentile:** A value **below which** a certain percentage of observations lie.

### B. Percentile Formulas `[01:11:13]`
1. **Percentile Rank of a value $x$:**
   $$\text{Percentile Rank} = \frac{\text{Number of values below } x}{n} \times 100$$
2. **Finding the Value at a Given Percentile:**
   $$\text{Index Position} = \frac{\text{Percentile}}{100} \times (n + 1)$$
   *(If fractional, e.g. `5.25`, take the average of the surrounding indexed elements.)*

### C. Five-Number Summary `[01:15:31]`
1. **Minimum**
2. **First Quartile ($Q_1$)** — 25th percentile
3. **Median ($Q_2$)** — 50th percentile
4. **Third Quartile ($Q_3$)** — 75th percentile
5. **Maximum**

### D. IQR & Outlier Detection / Removal `[01:16:14]`
- **Interquartile Range (IQR):** $\text{IQR} = Q_3 - Q_1$
- **Fences:**
  $$\text{Lower Fence} = Q_1 - 1.5 \times \text{IQR}, \qquad \text{Upper Fence} = Q_3 + 1.5 \times \text{IQR}$$
- Any value $< \text{Lower Fence}$ or $> \text{Upper Fence}$ is flagged/removed as an **outlier**.

---

## 12. Box Plots & Sample Variance `[01:21:49]`
- **Box Plot:** Box spans $Q_1$ to $Q_3$, line at median, whiskers extend to Min and Max (after removing outliers), and outliers appear as isolated dots beyond the fences.
  - *Interview Q&A:* Main application of a Box Plot? Visualizing data distribution and **detecting outliers**.
- **Bessel's Correction `[01:24:03]`:** Dividing sample variance by $n - 1$ instead of $n$ is called **Bessel's correction** (related to **degrees of freedom**).

---

## 13. Gaussian / Normal Distribution & Empirical Formula `[01:28:55]`
- **Properties:** Symmetric bell curve around the center where $\text{Mean} = \text{Median} = \text{Mode}$.
- **Empirical Formula (68–95–99.7 Rule) `[01:32:45]`:**
  - **$\pm 1\sigma$ ($\mu - \sigma$ to $\mu + \sigma$):** ~**68%** of data
  - **$\pm 2\sigma$ ($\mu - 2\sigma$ to $\mu + 2\sigma$):** ~**95%** of data
  - **$\pm 3\sigma$ ($\mu - 3\sigma$ to $\mu + 3\sigma$):** ~**99.7%** of data
- **Real-World Examples:** Height, Weight, Iris *sepal width*.

---

## 14. Z-Score & Standard Normal Distribution `[01:36:25]`
- **Z-Score Formula:** Tells how many standard deviations $x_i$ is away from $\mu$:
  $$z = \frac{x_i - \mu}{\sigma}$$
- **Standard Normal Distribution `[01:40:00]`:** Applying the Z-score formula to every value in a Normal Distribution transforms it into a Standard Normal Distribution with **$\mu = 0$ and $\sigma = 1$**.

---

## 15. Standardization vs. Normalization (Feature Scaling) `[01:43:15]`
- **Standardization:** Applies Z-score to every value in a feature so $\mu = 0, \sigma = 1$. Removes units/scale differences (e.g., Age vs. Salary vs. Weight).
- **Normalization `[01:45:39]`:** Rescales values into a bounded range like $[0, 1]$ or $[-1, 1]$ (e.g., Min-Max Scaler, or dividing CNN image pixels `0–255` by `255`).

---

## 16. Practical Z-Score & Z-Table Interview Problems `[01:48:06]`
1. **Comparing Across Distributions (Cricket Series):**
   - 2021: $\mu = 250, \sigma = 10, x = 240 \implies z = -1.0$
   - 2020: $\mu = 260, \sigma = 12, x = 245 \implies z = -1.25$
   - Z-score enables fair relative comparison across different distributions.
2. **Percentage Above a Threshold ($\mu = 4, \sigma = 1$, score $> 4.25$):**
   - $z = 0.25 \implies$ left-tail Z-table $= 0.5987 \implies$ right tail $= 1 - 0.5987 = 0.4013$ (**~40%**).
3. **IQ Population Percentage ($\mu = 100, \sigma = 15$, IQ $< 85$):**
   - $z = -1.0 \implies$ Z-table area $= 0.15866$ (**~15.87%**).

---

## 17. Python / Google Colab Implementations `[02:09:59]`
- **Descriptive Stats & Plots:** `np.mean()`, `np.median()`, `statistics.mode()`, `sns.boxplot()`, `sns.histplot(..., kde=True)`, `sns.countplot()`, `np.percentile(data, [25, 75])`.
- **Outlier Detection via Z-Score:** Flag values where `np.abs((x - mean) / std) > 3`.
- **Outlier Detection via IQR:** Sort data $\to$ `q1, q3 = np.percentile(data, [25, 75])` $\to$ `iqr = q3 - q1` $\to$ `lower_fence = q1 - 1.5 * iqr`, `higher_fence = q3 + 1.5 * iqr`.

---

## 18. Probability Fundamentals & Rules `[02:31:36]`
- **Formula:** $P(\text{Event}) = \frac{\text{Favorable outcomes}}{\text{Total outcomes}}$
- **Addition Rule ("OR" Rule):**
  - **Mutually Exclusive:** $P(A \text{ or } B) = P(A) + P(B)$
  - **Non-Mutually Exclusive:** $P(A \text{ or } B) = P(A) + P(B) - P(A \cap B)$

---

## 19. Independent vs. Dependent Events & Multiplication Rule `[02:44:30]`
- **Independent Events:** $P(A \text{ and } B) = P(A) \times P(B)$ (e.g., consecutive die rolls).
- **Dependent Events:** $P(A \text{ and } B) = P(A) \times P(B \mid A)$ (e.g., drawing cards/marbles without replacement).
- **Conditional Probability ($P(B \mid A)$):** Foundation of **Bayes' Theorem** and **Naive Bayes**.

---

## 20. Permutations and Combinations `[02:51:21]`
- **Permutation (Order matters):** ${}^nP_r = \frac{n!}{(n - r)!}$
- **Combination (Order does NOT matter):** ${}^nC_r = \frac{n!}{r!(n - r)!}$

---

## 21. Intuitive Understanding of p-value `[02:56:15]`
- **Touchpad Analogy:** Central touches have high probability ($p \approx 0.8\text{–}0.9$); corner touches lie in the extreme tails ($p \approx 0.01$). A **p-value** measures how probable/typical an observed outcome is under the null distribution.

---

## 22. Inferential Statistics: Hypothesis Testing, $\alpha$, & Confidence Intervals `[02:59:00]`
- **Null Hypothesis ($H_0$):** Default assumption / status quo.
- **Alternate Hypothesis ($H_1$):** Opposite claim we test to prove.
- **Significance Level ($\alpha$):** Rejection threshold (commonly $0.05$).
- **Confidence Level:** $1 - \alpha$ (e.g., $\alpha = 0.05 \implies 95\%$ CI).
- **4-Step Workflow:** Define $H_0$ $\to$ Define $H_1$ $\to$ Perform statistical test $\to$ Reject or fail to reject $H_0$.

---

## 23. Type I and Type II Errors `[03:10:50]`

| Reality \ Decision | Reject $H_0$ | Accept (Retain) $H_0$ |
| :--- | :--- | :--- |
| **$H_0$ is True** | **Type I Error (False Positive)** | Correct Decision |
| **$H_0$ is False** | Correct Decision | **Type II Error (False Negative)** |

- **Confusion Matrix Mapping:** Type I Error $\leftrightarrow$ **False Positive (FP)**; Type II Error $\leftrightarrow$ **False Negative (FN)**.

---

## 24. One-Tailed vs. Two-Tailed Tests `[03:19:35]`
- **Two-Tailed Test:** Directional unspecified (*"different"* $\neq$); $\alpha$ is split across both tails ($\alpha/2$ each).
- **One-Tailed Test:** Directional (*"greater than"* $>$ or *"less than"* $<$); entire $\alpha$ is placed in one tail.

---

## 25. Point Estimate, Standard Error & Calculating Confidence Intervals `[03:25:42]`
- **General Formula:** $\text{CI} = \text{Point Estimate} \pm \text{Margin of Error}$
- **Z-Interval ($\sigma$ known):** $\text{CI} = \bar{x} \pm Z_{\alpha/2} \left(\frac{\sigma}{\sqrt{n}}\right)$
- **T-Interval ($\sigma$ unknown):** $\text{CI} = \bar{x} \pm t_{\alpha/2} \left(\frac{s}{\sqrt{n}}\right)$, with $df = n - 1$.

---

## 26. One-Sample Z-Test `[03:46:19]`
- **Conditions:** $\sigma$ is **known**, $n \ge 30$.
- **Formula:**
  $$Z = \frac{\bar{x} - \mu}{\sigma / \sqrt{n}}$$

---

## 27. One-Sample T-Test `[03:58:37]`
- **Condition:** $\sigma$ is **unknown** (use sample SD $s$).
- **Formula:**
  $$t = \frac{\bar{x} - \mu}{s / \sqrt{n}}, \qquad df = n - 1$$

---

## 28. Chi-Square ($\chi^2$) Test `[04:06:02]`
- **Non-parametric test** for **categorical** data (nominal/ordinal) to test **population proportions** (Goodness-of-Fit).
- **Formula:**
  $$\chi^2 = \sum \frac{(f_o - f_e)^2}{f_e}, \qquad df = k - 1$$

---

## 29. Practical Hypothesis Testing in Python `[04:20:50]`
- **Z-Test:** `from statsmodels.stats.weightstats import ztest` $\to$ `ztest(data, value=popmean)`
- **T-Test:** `from scipy.stats import ttest_1samp` $\to$ `ttest_1samp(sample_data, popmean)`
- **P-Value Decision Rule:**
  - If $p\text{-value} \le \alpha$: **Reject $H_0$**.
  - If $p\text{-value} > \alpha$: **Fail to reject $H_0$**.

---

## 30. Covariance `[04:27:00]`
- Measures the **direction** of the linear relationship between $X$ and $Y$.
- **Population:** $\text{Cov}(X, Y) = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{n}$ (Sample: divide by $n - 1$).
- **Limitation:** No fixed bounds (scale-dependent); indicates direction only, not strength.

---

## 31. Pearson Correlation Coefficient `[04:33:07]`
- Normalizes covariance to **$[-1, +1]$**:
  $$r = \frac{\text{Cov}(X, Y)}{\sigma_X \cdot \sigma_Y}$$
- **Strength:** Captures **linear** relationships.
- **Limitation:** Underestimates **non-linear monotonic** relationships.
- **Python:** `df.corr()`, `sns.pairplot(df)`.

---

## 32. Spearman's Rank Correlation Coefficient `[04:36:09]`
- Captures **monotonic** relationships (including **non-linear** ones) by computing Pearson correlation on **ranks**:
  $$r_s = \frac{\text{Cov}(\text{rank}(X), \text{rank}(Y))}{\sigma_{\text{rank}(X)} \cdot \sigma_{\text{rank}(Y)}}$$

---

## 33. Deriving P-Value Manually from Z-Score `[04:53:33]`
1. Compute $Z = \frac{\bar{x} - \mu}{\sigma / \sqrt{n}}$.
2. Look up cumulative area in the Z-table for $|Z|$.
3. Compute tail area ($1 - \text{cumulative area}$), double for two-tailed tests, and compare $p\text{-value}$ against $\alpha$.

---

## 34. Key Probability Distributions & Transformations `[05:13:23]`
- **Log-Normal:** Right-skewed; $\ln(Y)$ is normally distributed.
- **Bernoulli:** Single trial with 2 outcomes ($0$ or $1$); uses **PMF**.
- **Binomial:** $n$ independent Bernoulli trials, $B(n, p)$.
- **Pareto / Power Law (80–20 Rule):** Heavily right-skewed; ~80% of effects come from ~20% of causes.
- **Poisson:** Non-Gaussian discrete distribution.
- **Transformations & Q-Q Plots:** Logarithmic, Reciprocal, Square Root, Exponential, and Box-Cox transformations convert skewed data toward normality; **Q-Q Plots** verify normality.

---

## 35. Central Limit Theorem (CLT) `[05:25:56]`
- Regardless of the original population distribution's shape, if you draw $m$ random samples each of size **$n \ge 30$** and compute their sample means, the **distribution of those sample means** approximates a **Normal Distribution**.
