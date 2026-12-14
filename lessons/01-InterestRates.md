# 1. Interest rates

[Back to contents](../README.md)

## Summary

The module started by addressing the time value of money. Think about if someone was offered $1,000 today or $1,000 ten years down the line. Most rational people would take the $1,000 imemdiately because the money can be invested by putting it in a bank and then earning interest, which I will get to. Additionally, inflation causes prices to raise over time, so the $1,000 in ten years becomes worth less than in the present as you can buy less with it. In order to compare the $1,000 at different dates we use interest rates. 

Simple and Compounded Interest:

When an amount P, the principal, is borrowed at a nominal annual rate r, the borrower owes P(1 + r) after one year. Interest is usually compunded, charged several times a year, with each charge applying ot the built up interset and prinicpal. COmpunded n times a year, each period charges r/n, so after one year the ammount owed is $P\left(1 + \frac{r}{n}\right)^n$.

Effective rate:

As compounding frequency changes the cost of a loan, nominal rates cannot be compared directly. Thus, the effective rate measures the interest paid over one year as a proportion of the principal: $r_{\text{eff}} = \left(1 + \frac{r}{n}\right)^n - 1$ This rate is published by UK lenders.  

Continuous Compounding:
As compunding becomes more and more frequent, the amount owed after one year approaches a limit. As $n \to \infty$, $P\left(1 + \frac{r}{n}\right)^n \to Pe^{r}$. So under continuous compounding, a principal $P$ grows to $Pe^{rT}$ after $T$ years, and the effective rate is $e^{r} - 1$. Setting $Pe^{rT} = 2P$ gives the doubling time $T = \frac{\ln 2}{r}$.

## My example

I’ve got £2,500 saved from a summer job. A savings account offers 4.5% nominal, compounded monthly, and inflation is 3%. How much will I have after 5 years, what am I really earning, and when do I hit £3,500?

1. **Monthly rate:** $0.045/12 = 0.00375$. **Number of months:** $5 \times 12 = 60$.
2. **Balance:** $2500 \times 1.00375^{60} = \text{£}3{,}129.49$. With simple interest it would only be $2500 \times (1 + 0.045 \times 5) = \text{£}3{,}062.50$, so compounding gets me about £67 extra.
3. **Effective rate:** $1.00375^{12} - 1 = 4.594\%$. This is the number to compare with other accounts.
4. **Real rate:** $\frac{0.04594 - 0.03}{1.03} = 1.55\%$ a year. So my spending power grows way more slowly than the balance does.
5. **Time to £3,500:** solve $2500 \times 1.00375^{12T} = 3500$ by taking logs of both sides:
$$T = \frac{\ln 1.4}{12 \ln 1.00375} = 7.49 \text{ years},$$
so about seven and a half years.

## Solved exercises

**Exercise 5**

**Question.** Consider an asset that, for an initial investment of £1,000, gives you a payment of £1,200 in two years' time (the £1,000 is not returned to you).

 (a) What is (i) the return, (ii) the profit, (iii) the rate of return, (iv) the annualised rate of return, (v) the IRR, (vi) the IRR if the payment is taxed at 5%?

 (b) Suppose the prevailing interest rate is 7%. Would you consider this a good investment (i) if there is no tax, (ii) if the payment is taxed at 5%?

**Solution.** The return is £1,200 and the profit is £200, so the rate of return is $R = 200/1000 = 20\%$. The annualised rate of return is $R/T = 10\%$ a year. The IRR solves

$$1000 = \frac{1200}{(1+r)^2} \quad\Rightarrow\quad r = \sqrt{1.2}-1 = 9.54\%.$$

It's lower than 10% because just dividing by $T$ ignores compounding. If the payment is taxed at 5%, then $1000 = \frac{1200 \times 0.95}{(1+r)^2}$, which gives $r = \sqrt{1.14}-1 = 6.77\%$. With a 7% market rate, the untaxed deal is worth it (9.54% > 7%) but the taxed one isn't (6.77% < 7%).

**Exercise 6**

**Question.** Credit card company A charges a 23.4% nominal rate compounded daily, company B charges a 23.5% nominal rate compounded monthly, and company C charges a 24.2% nominal rate compounded annually. Which company offers the best deal?

**Solution.** For a borrower, the cheapest card is the one with the lowest *effective* rate:

A: $\left(1+\frac{0.234}{365}\right)^{365}-1 = 26.4\%$
B: $\left(1+\frac{0.235}{12}\right)^{12}-1 = 26.2\%$
C: $(1 + 0.242) - 1 = 24.2\%$, since it compounds once a year

So C has the highest headline rate but is actually the cheapest, because its interest only gets added once a year.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): has three sheets: *Instructions*, *Growth* and *Effective Rates*. *Growth* shows £1,000 (or any amount) growing under simple, compound and continuous interest on one chart. The default rate is the Bank of England's Bank Rate (4%, November 2026).
