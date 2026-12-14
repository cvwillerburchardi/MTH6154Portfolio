# Week 5: Stochastic interest rates

[Back to contents](../README.md)

## Summary

This week, we complicated our understanding of interest rates from the course thus far, by making the rate for each future year a **random variable** $R$. This obviously makes the money we end up with random too, as such we can't say what we the final result will be, only describe its distribution: its mean, its spread, and the probability of falling short.

While your first thought may be to use the average rate, with continuous compounding a deposit grows by $e^{R}$, and

$$E\left[e^{R}\right] \neq e^{E[R]}.$$

In fact, the expected growth is slightly *higher* than $e^{E[R]}$, because good years boost the balance more than bad years hurt it. In the model from class, each year's continuously compounded rate is independent with $R_i \sim N(\mu, \sigma^2)$. After $n$ years the deposit grows by $e^{R_1+\dots+R_n}$, and since a sum of independent normals is normal, $R_1+\dots+R_n \sim N(n\mu, n\sigma^2)$. So the growth factor is lognormal:

$$S_n \sim \text{LogNormal}(n\mu,\ n\sigma^2).$$

Its median is $e^{n\mu}$ and its mean is a bit higher, $e^{n\mu + n\sigma^2/2}$. For probabilities, use $P(S_n \le x) = \Phi\left(\frac{\ln x - n\mu}{\sigma\sqrt{n}}\right)$.

# My example

*I invest £1,000 for 10 years. Each year $1+R_i \sim \text{LogNormal}(0.05,\ 0.02^2)$, independent across years. What should I expect to have, what range is likely, and how likely am I to reach £1,700?*

1. Total growth: $S_{10} \sim \text{LogNormal}(10 \times 0.05,\ 10 \times 0.02^2) = \text{LogNormal}(0.5,\ 0.004)$, so the log has standard deviation $\sigma\sqrt{n} = \sqrt{0.004} = 0.0632$.
2. Expected value: $E[A] = 1000\,e^{0.5 + 0.004/2} = \text{£}1{,}652.02$.
3. Median: $1000\,e^{0.5} = \text{£}1{,}648.72$, slightly below the mean.
4. Spread: $\text{sd}(A) = 1652.02\sqrt{e^{0.004}-1} = \text{£}104.59$.
5. Quartiles, using $\Phi(0.6745) = 0.75$ like in the notes: $1000\,e^{0.5 \pm 0.6745 \times 0.0632}$, which gives £1,580 and £1,721. So half the time I'd end up somewhere between those two.
6. Chance of reaching £1,700:

   $$P(A > 1700) = 1 - \Phi\left(\frac{\ln 1.7 - 0.5}{0.0632}\right) = 1 - \Phi(0.48) = 31.4\%.$$

   My spreadsheet gives exactly these numbers, and its chart shows how the median and quartiles spread out year by year.

## Solved exercises

**Exercise 2 (is $E[e^R] = e^{E[R]}$?)**

 **Question.** The interest rate $R$ is 3% with probability 0.3 and 3.5% with probability 0.7. Treat it as a continuously compounded annual rate, so a deposit grows by $e^{R}$ over the year.

 (a) Find $E(R)$. (b) Find $e^{E(R)}$. (c) Find $E(e^{R})$. (d) Shouldn't $E(e^{R})$ be the same as $e^{E(R)}$?

**Solution.** $R$ is 3% with probability 0.3 and 3.5% with probability 0.7. Then $E[R] = 0.3(0.03) + 0.7(0.035) = 0.0335$, so $e^{E[R]} = 1.034067$. But

$$E[e^{R}] = 0.3\,e^{0.03} + 0.7\,e^{0.035} = 0.3(1.030455) + 0.7(1.035620) = 1.034070.$$

They're not equal, and the expected growth factor is the bigger one, just like the summary says.

**Exercise 4 (two models, one answer)**

 **Question.** You invest £1,000 for one year at a random rate $R$.

 (a) Suppose $R$ is the effective rate, so the deposit grows to $(1+R) \times 1000$, with $1+R \sim \text{LogNormal}(0.03, 0.01^2)$. What will the deposit contain at the end, and what is the expected amount?

 (b) Suppose instead $R$ is the continuously compounded rate, so the deposit grows to $e^{R} \times 1000$, with $R \sim N(0.03, 0.01^2)$. Answer the same questions.

**Solution.** With $1 + R \sim \text{LogNormal}(0.03, 0.01^2)$, £1,000 grows to an expected $1000\,e^{0.03 + 0.01^2/2} = \text{£}1{,}030.51$. If instead the continuously compounded rate is $R \sim N(0.03, 0.01^2)$, the growth factor $e^{R}$ is *the same* lognormal, so you get the same answer. It's one model written two ways.

## Spreadsheet

[05-StochasticRates.xlsx](../spreadsheets/05-StochasticRates.xlsx) has two sheets: *Instructions* and *Model*. It uses the formulas from the lesson directly: after $n$ years the deposit is $P \cdot S_n$ with $S_n \sim \text{LogNormal}(n\mu, n\sigma^2)$. A chart shows the median and the two quartiles year by year, so you can see the range of outcomes spreading out over time. 
