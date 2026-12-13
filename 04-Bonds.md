 Week 4: Bonds

## Summary

A **bond** is a loan you can trade. The issuer pays a **coupon** (coupon rate × face value, often split into two payments a year) and repays the **face value** $F$ at maturity. A gilt is a UK government bond. So a bond is just a list of known cash flows, and Weeks 1 and 2 already tell us how to value it.

The key argument is **no-arbitrage**: you cannot make risk-free money from nothing. Suppose someone sells a bond below the PV of its cash flows. You borrow the price, buy the bond, bank every coupon, and at maturity repay the loan with money left over. That is a riskless profit, so the price can't stay there. If the bond is overpriced, you do the reverse. Therefore:

$$P=\sum_{k} CF_k\,D(t_k)$$

Here $D(t)$ is the price today of £1 paid at time $t$, which is exactly a **zero-coupon bond** with face value £1. If one rate $y$ applies at every date, compounded $m$ times a year, then

$$P = \sum_{k=1}^{n}\frac{CF_k}{(1+y/m)^{k}} = c\,\frac{1-(1+y/m)^{-n}}{y/m} + \frac{F}{(1+y/m)^{n}},$$

where $c$ is the coupon per period. That $y$ is the **yield to maturity**: given the price, it is the bond's IRR. Two consequences show up everywhere. Price and yield move in opposite directions. And a bond trades at par when coupon = yield, above par (premium) when coupon > yield, and below par (discount) when coupon < yield.

In reality the rate depends on the horizon. **Spot rates** $s_t$ price a single payment at $t$, so $D(t) = (1+s_t)^{-t}$. **Forward rates** $f_{t_1,t_2}$ are the rates you can lock in today for borrowing between two future dates. No-arbitrage ties them together:

$$(1+s_{t_2})^{t_2}=(1+s_{t_1})^{t_1}(1+f_{t_1,t_2})^{t_2-t_1}$$

**The idea to remember:** a bond's fair price is its cash flows discounted by the market's discount factors, anything else is free money for somebody.

## My example

*An 8-year bond has a 4.5% coupon paid semi-annually and £100 face value. The market yield is 5%. What's it worth? If it actually trades at £95, what yield is the market asking for?*

1. Cash flows: $n = 16$ coupons of $c = \text{£}2.25$ every six months, plus £100 at the end. The rate per half-year is $y/m = 0.025$.
2. Price:

   $$P = 2.25\,\frac{1-1.025^{-16}}{0.025} + \frac{100}{1.025^{16}} = 29.37 + 67.36 = \text{£}96.74$$

3. It is below par because the coupon (4.5%) is below the yield (5%).
