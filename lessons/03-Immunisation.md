# Week 3: Immunisation

[Back to contents](../README.md)

## Summary

A pension fund has promised fixed payments in the future (its **liabilities**) and holds investments to pay for them (its **assets**). If interest rates move, both present values change. The danger is that they change by different amounts. **Immunisation** means arranging the assets so that a small rate move cannot leave you short.

Three numbers describe how a stream of cash flows $C_i$ at times $t_i$ reacts to the rate. With continuous compounding at rate $r$ and present value $V = \sum_i C_i e^{-rt_i}$:

$$\tau = \frac{\sum_i t_i\, C_i e^{-rt_i}}{V}, \qquad \nu = -\frac{V'(r)}{V(r)}, \qquad c = \frac{\sum_i t_i^{2}\, C_i e^{-rt_i}}{V}$$

- **Duration** $\tau$ is the PV-weighted average time of the cash flows: *when*, on average, the money arrives. With continuous compounding it equals the **effective duration** $\nu$, the percentage drop in value per unit rise in $r$.
- **Convexity** $c$ measures how much the value curve bends.
- A zero-coupon bond has duration equal to its maturity, and cash in the bank has duration 0.

The recipe (**Redington immunisation**):

$$V_A = V_L,\qquad \tau_A=\tau_L,\qquad c_A \ge c_L$$

The first two conditions make the surplus $V_A - V_L$ zero and flat at today's rate: **first-order immunisation**. The third makes the surplus curve bend upwards, so any small move either way leaves you with a little extra. With two zero-coupon bonds of maturities $T_A < \tau_L < T_B$, the first two conditions are two linear equations in the two amounts. If both bonds are shorter than $\tau_L$, durations can never match.

Duration also explains intuition: a perpetuity has duration $\tau = \frac{1+r}{r}$. At high rates only the first payments matter, so $\tau \to 1$. At low rates the cash is spread out forever, so $\tau \to \infty$.

**The idea to remember:** match the size, match the timing, and make your assets more spread out than your liabilities.

## My example

*A small pension scheme must pay £2m in 6 years, £3m in 9 years and £4m in 14 years. Rates are 5% continuously compounded. It can buy 5-year and 20-year zero-coupon bonds. How much of each?*

1. PVs of the liabilities: $2e^{-0.30} = 1.4816$, $3e^{-0.45} = 1.9129$, $4e^{-0.70} = 1.9863$, so $V_L = \text{£}5.381\text{m}$.
2. Duration and convexity:

   $$\tau_L = \frac{6(1.4816) + 9(1.9129) + 14(1.9863)}{5.381} = 10.02 \text{ years}, \qquad c_L = \frac{36(1.4816) + 81(1.9129) + 196(1.9863)}{5.381} = 111.1$$

3. Let $x_A$ and $x_B$ be the amounts invested today. Then $x_A + x_B = 5.381$ and $5x_A + 20x_B = 5.381 \times 10.02$, so

   $$x_B = V_L\,\frac{\tau_L - T_A}{T_B - T_A} = 5.381 \times \frac{10.02-5}{20-5} = \text{£}1.801\text{m}, \qquad x_A = \text{£}3.580\text{m}$$

4. Face values to buy: $3.580e^{0.25} = \text{£}4.597\text{m}$ due in year 5 and $1.801e^{1.00} = \text{£}4.895\text{m}$ due in year 20.
5. Asset convexity: $c_A = \frac{3.580(25) + 1.801(400)}{5.381} = 150.5 > 111.1$, so Redington holds. Check: if rates jump to 8%, assets are worth £4.070m and liabilities £4.003m, a surplus of £0.067m. If rates fall to 2%, the surplus is £0.138m. The fund comes out ahead either way.
