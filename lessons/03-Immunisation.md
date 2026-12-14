# Week 3: Immunisation

[Back to contents](../README.md)

## Summary

Immunisation is a way to arrange assets to protect yourself against rate changes. A concrete example of this is if a fund has fixed payments in the future (its **liabilities**) and has investments to pay for them (its **assets**). If interest rates move, both present values change. However, they can change by different amounts. **Immunisation** means arranging the assets so that a small rate move cannot leave your portfolio vunerable, so that your assets can always "cover" your liabilities.

Three numbers describe how a stream of cash flows $C_i$ at times $t_i$ reacts to the rate. With continuous compounding at rate $r$ and present value $V = \sum_i C_i e^{-rt_i}$:

$$\tau = \frac{\sum_i t_i\, C_i e^{-rt_i}}{V}, \qquad \nu = -\frac{V'(r)}{V(r)}, \qquad c = \frac{\sum_i t_i^{2}\, C_i e^{-rt_i}}{V}$$

- **Effective duration** $\nu$ is how fast the value drops when $r$ goes up, as a fraction of the value
- **Duration** $\tau$ is the PV-weighted average time of the payments, so roughly *when* the money arrives on average. With continuous compounding, $D(t) = e^{-rt}$, the two are the same: $\nu = \tau$. With yearly compounding, $\nu = \beta\tau$ with $\beta = 1/(1+r)$.
- **Convexity** $c$ measures how spread out the cash flows are around their duration. With continuous compounding it's $c = \sum_i t_i^2 C_i e^{-rt_i} / V$.
- A zero-coupon bond has duration equal to its maturity, and cash in the bank has duration 0.

**Redington immunisation**:

This is true, aka a portfolio is "Redington Immune", if all three conditions are met:
$$V_A = V_L,\qquad \tau_A=\tau_L,\qquad c_A \ge c_L$$

## My example

*A small pension scheme has to pay £2m in 6 years, £3m in 9 years and £4m in 14 years. Rates are 5% continuously compounded, and it can buy 5-year and 20-year zero-coupon bonds. How much of each should it buy*

1. PVs of the liabilities: $2e^{-0.30} = 1.4816$, $3e^{-0.45} = 1.9129$, $4e^{-0.70} = 1.9863$, so $V_L = \text{£}5.381\text{m}$.
2. Duration and convexity:
   $$\tau_L = \frac{6(1.4816) + 9(1.9129) + 14(1.9863)}{5.381} = 10.02 \text{ years}, \qquad c_L = \frac{36(1.4816) + 81(1.9129) + 196(1.9863)}{5.381} = 111.1$$

3. Say the fund buys bonds paying $P$ at year 5 and $Q$ at year 20. Matching PV and duration gives
   $$Pe^{-0.25} + Qe^{-1.00} = 5.381, \qquad 5Pe^{-0.25} + 20Qe^{-1.00} = 10.02 \times 5.381 = 53.92.$$
   Taking 5 times the first equation away from the second leaves $15Qe^{-1.00} = 27.01$, so $Qe^{-1.00} = \text{£}1.801\text{m}$ and $Pe^{-0.25} = \text{£}3.580\text{m}$. These are the amounts to invest today.
4. Face values to buy: $P = 3.580e^{0.25} = \text{£}4.597\text{m}$ due in year 5 and $Q = 1.801e^{1.00} = \text{£}4.895\text{m}$ due in year 20.
5. Asset convexity: $c_A = \frac{25(3.580) + 400(1.801)}{5.381} = 150.5 > 111.1$, so the fund is Redington immune. To double-check, I repriced everything at new rates. At 8% the assets are worth £4.070m and the liabilities £4.003m, a surplus of £0.067m. At 2% the surplus is £0.138m. So either way the fund ends up slightly ahead.
4. Face values to buy: $3.580e^{0.25} = \text{£}4.597\text{m}$ due in year 5 and $1.801e^{1.00} = \text{£}4.895\text{m}$ due in year 20.
5. Asset convexity: $c_A = \frac{3.580(25) + 1.801(400)}{5.381} = 150.5 > 111.1$, so Redington holds. Check: if rates jump to 8%, assets are worth £4.070m and liabilities £4.003m, a surplus of £0.067m. If rates fall to 2%, the surplus is £0.138m. The fund comes out ahead either way.

## Solved exercises

**Exercise 1**

**Question.** Find the duration of a perpetuity. Before any calculation, try to guess what happens to the duration if the interest rate is very large or very small.

**Solution.** With $\beta = 1/(1+r)$ the PV weights are $C\beta^i$, and the PV of the perpetuity is $C/r$, so $\tau = r\sum_{i\ge1} i\beta^{i}$. Differentiating the geometric series $\sum_{i \ge 0} x^i = \frac{1}{1-x}$ and multiplying by $x$ gives $\sum_{i\ge1} i x^{i} = \frac{x}{(1-x)^2}$, so

$$\tau = \frac{r\beta}{(1-\beta)^2} = \frac{1+r}{r}.$$

So $\tau \to 1$ as $r \to \infty$ and $\tau \to \infty$ as $r \to 0$, which is exactly what the intuition said.

**Exercise 2**

**Question.** Suppose the nominal interest rate is 4% and is continuously compounded. Compute the present value, duration, effective duration and convexity of:
(a) an investment that pays you £1,000 at the end of year 2 and £500 at the end of year 3;
(b) a liability that requires you to pay £1,500 at the end of years 3 and 4.

**Solution.**
(a) £1,000 at year 2 and £500 at year 3:

$$V = 1000e^{-0.08} + 500e^{-0.12} = \text{£}1{,}370, \quad \tau = \frac{2(923.1) + 3(443.5)}{1370} = 2.32 \text{ yrs}, \quad c = \frac{4(923.1) + 9(443.5)}{1370} = 5.62$$

(b) £1,500 at years 3 and 4: $V = \text{£}2{,}610$, $\tau = 3.49$ years, $c = 12.4$. Since compounding is continuous, $\nu = \tau$ in both cases.

# Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx) has two sheets: *Instructions* and *Immunise*. You put in up to four liabilities and it works out their PV, duration and convexity. Then it finds how much to put in each of two zero-coupon bonds so that the PV and duration match, checks convexity, and shows the surplus for rate moves from −3% to +3%. The starting numbers are from my example above!
