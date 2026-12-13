 Week 4: Bonds

[Back to contents](../README.md)

## Summary

A **bond** is a loan you can trade. The issuer pays a **coupon** (coupon rate × face value, often split into two payments a year) and repays the **face value** $F$ at maturity. A gilt is a UK government bond. So a bond is just a list of known cash flows, and Weeks 1 and 2 already tell us how to value it.

The key argument is **no-arbitrage**: you cannot make risk-free money from nothing. Suppose someone sells a bond below the PV of its cash flows. You borrow the price, buy the bond, bank every coupon, and at maturity repay the loan with money left over. That is a riskless profit, so the price can't stay there. If the bond is overpriced, you do the reverse. Therefore:

$$P=\sum_{k} CF_k\,D(t_k)$$

Here $D(t)$ is the price today of £1 paid at time $t$, which is exactly a **zero-coupon bond** with face value £1. If one rate $y$ applies at every date, compounded $m$ times a year, then

$$P = \sum_{k=1}^{n}\frac{CF_k}{(1+y/m)^{k}} = c\,\frac{1-(1+y/m)^{-n}}{y/m} + \frac{F}{(1+y/m)^{n}},$$

where $c$ is the coupon per period. That $y$ is the **yield to maturity**: given the price, it is the bond's IRR. Price and yield move in opposite directions and a bond trades at par when coupon = yield, above par (premium) when coupon > yield, and below par (discount) when coupon < yield.

In reality the rate depends on the horizon. **Spot rates** $s_t$ price a single payment at $t$, so $D(t) = (1+s_t)^{-t}$. **Forward rates** $f_{t_1,t_2}$ are the rates you can lock in today for borrowing between two future dates. No-arbitrage ties them together:

$$(1+s_{t_2})^{t_2}=(1+s_{t_1})^{t_1}(1+f_{t_1,t_2})^{t_2-t_1}$$

**The idea to remember from the lectures:** a bond's fair price is its cash flows discounted by the market's discount factors, anything else is free money for somebody.

## My example

*An 8-year bond has a 4.5% coupon paid semi-annually and £100 face value. The market yield is 5%. What's it worth? If it actually trades at £95, what yield is the market asking for?*

1. Cash flows: $n = 16$ coupons of $c = \text{£}2.25$ every six months, plus £100 at the end. The rate per half-year is $y/m = 0.025$.
2. Price:

   $$P = 2.25\,\frac{1-1.025^{-16}}{0.025} + \frac{100}{1.025^{16}} = 29.37 + 67.36 = \text{£}96.74$$

3. It is below par because the coupon (4.5%) is below the yield (5%).


## Solved exercises

**Exercise 5 (spot and forward rates).** LIBOR rates are simple rates, so $1 + t\,r_t = (1+s_t)^t$. That gives $s_1 = 3.5\%$, $s_2 = 1.08^{1/2}-1 = 3.92\%$ and $s_3 = 1.141^{1/3}-1 = 4.50\%$. For $f_{3,4}$, borrowing from 3 to 4 and then from 4 to 5 must match borrowing from 3 to 5:

$$(1+f_{3,4})(1+f_{4,5}) = (1+f_{3,5})^2 \quad\Rightarrow\quad f_{3,4} = \frac{1.05^2}{1.049}-1 = 5.10\%$$

Then $(1+s_4)^4 = (1+s_3)^3(1+f_{3,4}) = 1.141 \times 1.051$, so $s_4 = 4.65\%$. Two payments of £100 at years 3 and 4 are worth

$$\frac{100}{1.141} + \frac{100}{1.141 \times 1.051} = 87.64 + 83.39 = \text{£}171.$$

**Exercise 6 (zeros to rates).** One unit of the 1-year zero costs $D(1) = 0.931$, so $s_1 = \frac{1}{0.931}-1 = 7.4\%$. Similarly $D(3) = 0.785$, so $s_3 = 0.785^{-1/3}-1 = 8.4\%$. The two-year forward from year 1 to 3 satisfies

$$(1+f_{1,3})^2 = \frac{D(1)}{D(3)} = \frac{0.931}{0.785} = 1.186 \quad\Rightarrow\quad f_{1,3} = 8.9\%.$$

This is higher than both spot rates, which is what an upward-sloping curve looks like.

**Exercise 7 (price from zero-coupon prices).** Unit zero-coupon prices are the discount factors $D(t)$. The bond pays four coupons of $\frac{0.04 \times 500000}{2} = \text{£}10{,}000$ and nothing else, so

$$P = 10000\,(0.95 + 0.92 + 0.86 + 0.84) = \text{£}35{,}700.$$


