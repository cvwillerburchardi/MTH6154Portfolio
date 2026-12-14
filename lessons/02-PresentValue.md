# Week 2: Present value

[Back to contents](../README.md)

## Summary

The **present value** of £$C$ paid at time $t$ is $C \cdot D(t)$, where $D(t)$ is the **discount factor**. With a yearly compounded rate,

$$D(t) = (1+r)^{-t} = \beta^{t}, \qquad \beta = \frac{1}{1+r}.$$

Once every cash flow has been converted into what can be thought of as "pounds of today", they can be added.

The **net present value** of a project is the sum of all its discounted cash flows.

$$\text{NPV}(r)=\sum_{i}\frac{C_{i}}{(1+r)^{t_{i}}}$$

If $\text{NPV} > 0$, the investment is better than leaving the money in the bank at rate $r$, so it is a good investment to make. The **internal rate of return** (IRR) is the rate that makes NPV exactly zero: essentially the project's own built-in interest rate. For the usual shape, one payment out followed by money coming in (or the reverse), $\text{NPV}(r)$ is monotonic. It runs from $-\infty$ as $r \to -1$ up to $C_0$ as $r \to \infty$, so it crosses zero exactly once and the IRR is well defined. With signs that flip more than once, you can get two IRRs or none, and then the IRR stops meaning anything.

Equal payments give geometric series, which is useful for their clean formulas:

- **Annuity / loan:** a loan $L$ repaid by $n$ equal instalments $P$ at rate $i$ per period satisfies

  $$L = P\,\frac{1-(1+i)^{-n}}{i}.$$

- **Perpetuity:** $C$ forever, starting in one period, is worth $\dfrac{C}{r}$. This only works for $r > 0$; for $r \le 0$ the sum diverges.

## My example

*A friend wants to sell me a coffee cart for £25,000. I expect profits of £6,000, £7,500, £8,000, £8,000 and £7,000 over five years. In year 6 I make £5,000 profit and sell the cart for £4,000, so £9,000 in total. My money could earn 8% somewhere else. Should I buy it?*

1. Discount factors at 8%: $1/1.08^{t} = 0.9259,\ 0.8573,\ 0.7938,\ 0.7350,\ 0.6806,\ 0.6302$ for $t = 1,\dots,6$.
2. Present values: £5,555.56, £6,430.04, £6,350.66, £5,880.24, £4,764.08, £5,671.53. Together that's £34,652.10.
3. NPV:

```math
\text{NPV}(8\%) = -25000 + \sum_{t=1}^{6}\frac{C_t}{1.08^{t}} = -25000 + 34652.10 = 9652.10
```

   That's £9,652.10. It's positive, so the cart is worth buying.
## Solved exercises

**Exercise 3**

**Question.** You buy a car with a loan of £12,000, to be repaid in 36 equal monthly instalments, the first one in a month's time. The interest rate is 6%, compounded monthly. Calculate the monthly instalment.

**Solution.** £12,000 is paid back over 36 months at 6% compounded monthly, so $i = 0.005$ per month and $\beta = 1/1.005$. The loan has to equal the PV of the instalments:

$$12000 = P(\beta + \beta^2 + \dots + \beta^{36}) = P\,\frac{1-1.005^{-36}}{0.005} \quad\Rightarrow\quad P = \text{£}365.06.$$

If rates go up, $P$ goes up too: a bigger $i$ makes the fraction smaller, so you need a bigger $P$ to cover the £12,000.

**Exercise 4**

**Question.** A perpetuity pays £2,500 every year. The effective annual interest rate is 4%. Calculate its present value if (a) the first payment is in one year's time, (b) the first payment is today, (c) the first payment is in 10 years' time.

**Solution**
(a) The first payment is in one year: $\text{PV} = \frac{2500}{0.04} = \text{£}62{,}500$.
(b) The first payment is today: that's the perpetuity in (a) plus one extra payment that doesn't need discounting, so $2500 + 62500 = \text{£}65{,}000$, or equivalently $1.04 \times 62500$.
(c) The first payment is in 10 years: at year 9 this looks exactly like case (a), so

$$\text{PV} = \frac{62500}{1.04^{9}} = \text{£}43{,}911.67$$

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx) has three sheets: *Instructions*, *Project* and *Loan*. *Project* it discounts each cash flow, adds them up, works out the IRR and tells you if it's a good investment. *Loan* works out the equal installment on a loan using the geometric sum I showed above.


