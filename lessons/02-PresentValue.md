# Week 2: Present value

[Back to contents](../README.md)

## Summary

The **present value** of £$C$ paid at time $t$ is $C \cdot D(t)$, where $D(t)$ is the **discount factor**. With a yearly compounded rate,

$$D(t) = (1+r)^{-t} = \beta^{t}, \qquad \beta = \frac{1}{1+r}.$$

Once every cash flow has been converted into "pounds of today", they can be added. That single move answers most questions in this course.

The **net present value** of a project is the sum of all its discounted cash flows, with outflows counted as negative:

$$\text{NPV}(r)=\sum_{i}\frac{C_{i}}{(1+r)^{t_{i}}}$$

If $\text{NPV} > 0$, the project beats leaving the money in the bank at rate $r$. The **internal rate of return** (IRR) is the rate that makes NPV exactly zero: the project's own built-in interest rate. For the usual shape, one payment out followed by money coming in (or the reverse), $\text{NPV}(r)$ is monotonic. It runs from $-\infty$ as $r \to -1$ up to $C_0$ as $r \to \infty$, so it crosses zero exactly once and the IRR is well defined. With signs that flip more than once, you can get two IRRs or none, and then the IRR stops meaning anything.

Equal payments give geometric series, which have tidy formulas:

- **Annuity / loan:** a loan $L$ repaid by $n$ equal instalments $P$ at rate $i$ per period satisfies

  $$L = P\,\frac{1-(1+i)^{-n}}{i}.$$

  Excel's `PMT` solves this for $P$.
- **Perpetuity:** $C$ forever, starting in one period, is worth $\dfrac{C}{r}$. This only works for $r > 0$; for $r \le 0$ the sum diverges.

**The idea to remember:** convert everything to today's money first, then compare.

## My example

*A friend wants to sell me a coffee cart for £25,000. I expect profits of £6,000, £7,500, £8,000, £8,000 and £7,000 over five years. In year 6 I take £5,000 profit and sell the cart for £4,000, so £9,000 in total. My money could earn 8% elsewhere. Should I buy?*

1. Discount factors at 8%: $1/1.08^{t} = 0.9259,\ 0.8573,\ 0.7938,\ 0.7350,\ 0.6806,\ 0.6302$ for $t = 1,\dots,6$.
2. Present values: £5,555.56, £6,430.04, £6,350.66, £5,880.24, £4,764.08, £5,671.53. Together they come to £34,652.10.
3. NPV:

   $$\text{NPV}(8\%) = -25000 + \sum_{t=1}^{6}\frac{C_t}{1.08^{t}} = -25000 + 34652.10 = \text{£}9{,}652.10$$

   It is positive, so buy.
4. Running total of PVs: $-25000,\ -19444,\ -13014,\ -6664,\ -784$, then $+3981$ in year 5. The discounted payback is **year 5**.
5. IRR: I tried rates until NPV hit zero (Excel's `IRR` does the same). It comes out at $r = 19.27\%$, well above my 8%, which agrees with step 3.

