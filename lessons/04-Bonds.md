 Week 4: Bonds

[Back to contents](../README.md)

## Summary

A **bond** is essentially a loan you can trade. The issuer pays a **coupon** (coupon rate × face value, often split into two payments a year) and repays the **face value** $F$ at maturity. A gilt is a UK government bond. So a bond is just a list of known cash flows, and we can use what we learned on interest rates and present Value to value it.

The key argument that bonds center on is **no-arbitrage**: you cannot make risk-free money from nothing. Suppose someone sells a bond below the PV of its cash flows. You borrow the price, buy the bond, and then at maturity repay the loan with money left over. That is a riskless profit, so the price can't stay there. This is the **law of one price**: two things with the same cash flows must cost the same. So the fair price of a bond is its present value:

$$P=\sum_{k} CF_k\,D(t_k)$$

Here $D(t)$ is the price today of £1 paid at time $t$, which is exactly a **zero-coupon bond** with face value £1. If one rate $y$ applies at every date, compounded $m$ times a year, then

$$P = \sum_{k=1}^{n}\frac{CF_k}{(1+y/m)^{k}} = c\,\frac{1-(1+y/m)^{-n}}{y/m} + \frac{F}{(1+y/m)^{n}},$$

where $c$ is the coupon per period. That $y$ is the **yield to maturity**: given the price, it is the bond's IRR. Price and yield move in opposite directions and a bond sells exactly at its face value when coupon = yield, above when coupon > yield, and below when coupon < yield.

In reality the rate depends on the horizon. **Spot rates** $s_t$ price a single payment at $t$, so $D(t) = (1+s_t)^{-t}$. **Forward rates** $f_{t_1,t_2}$ are the rates you can lock in today for borrowing between two future dates. Again, our core idea of no-arbitrage ties them together:

$$(1+s_{t_2})^{t_2}=(1+s_{t_1})^{t_1}(1+f_{t_1,t_2})^{t_2-t_1}$$

## My example

*An 8-year bond pays a 4.5% coupon once a year and has £100 face value. The interest rate is 5%. What's it worth? Someone offers it to me for £95: what yield would I get, and should I buy it?*

1. Cash flows: $C = \text{£}4.50$ at the end of years 1 to 7, and $4.50 + 100 = \text{£}104.50$ at year 8.
2. Price:

   $$P = 4.5\,\frac{1-1.05^{-8}}{0.05} + \frac{100}{1.05^{8}} = 29.08 + 67.68 = \text{£}96.77$$

3. It's worth less than £100 because the coupon (4.5%) is lower than the interest rate (5%). Excel's `PV` gives the same number.
4. Yield at £95: there's no formula, so I let Goal Seek change the rate until $P = 95$ That gives a yield of 5.28%. A lower price gives a higher yield, like it should.
5. The yield of 5.28% is above the 5% interest rate, so at £95 the bond is a good buy. 

## Solved exercises

**Exercise 5**

**Question.** Suppose that the 1, 2 and 3-year LIBOR rates are 3.5%, 4% and 4.7%, and that the forward rates $f_{3,5}$ and $f_{4,5}$ are 5% and 4.9%. Calculate:

(a) the spot rates $s_1$, $s_2$, $s_3$ and the forward rate $f_{3,4}$;

(b) the spot rate $s_4$;

(c) the present value of two payments of £100 after 3 and 4 years.

**Solution.** LIBOR rates are simple rates, so $1 + t\,r_t = (1+s_t)^t$. That gives $s_1 = 3.5\%$, $s_2 = 1.08^{1/2}-1 = 3.92\%$ and $s_3 = 1.141^{1/3}-1 = 4.50\%$. For $f_{3,4}$, borrowing from 3 to 4 and then from 4 to 5 has to match borrowing from 3 to 5:

$$(1+f_{3,4})(1+f_{4,5}) = (1+f_{3,5})^2 \quad\Rightarrow\quad f_{3,4} = \frac{1.05^2}{1.049}-1 = 5.10\%$$

Then $(1+s_4)^4 = (1+s_3)^3(1+f_{3,4}) = 1.141 \times 1.051$, so $s_4 = 4.65\%$. Two payments of £100 at years 3 and 4 are worth

$$\frac{100}{1.141} + \frac{100}{1.141 \times 1.051} = 87.64 + 83.39 = \text{£}171.$$

**Exercise 6**

**Question.** The no-arbitrage price of 1,000 zero-coupon bonds with maturity 1 year is £931, and of 1,000 zero-coupon bonds with maturity 3 years is £785. Calculate (a) the spot rates $s_1$ and $s_3$, (b) the 2-year forward rate $f_{1,3}$.

**Solution.** 1,000 one-year zeros cost £931, so one unit costs $D(1) = 0.931$ and $s_1 = \frac{1}{0.931}-1 = 7.4\%$. In the same way $D(3) = 0.785$, so $s_3 = 0.785^{-1/3}-1 = 8.4\%$. The two-year forward rate from year 1 to year 3 satisfies

$$(1+f_{1,3})^2 = \frac{D(1)}{D(3)} = \frac{0.931}{0.785} = 1.186 \quad\Rightarrow\quad f_{1,3} = 8.9\%.$$

It's higher than both spot rates, which is what you'd expect when spot rates go up with maturity.


## Spreadsheet

[04-Bonds.xlsx](../spreadsheets/04-Bonds.xlsx) has two sheets: *Instructions* and *Pricer*, for a bond with yearly coupons. It lists every coupon and the redemption payment, discounts each one and adds them up. A chart shows the price for interest rates from 0% to 10%. The starting numbers are my example.
