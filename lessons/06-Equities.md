# Week 6: Equities and derivatives

[Back to contents](../README.md)

## Summary

A **share** is a slice of a company: its price $S(t)$ is random. A **derivative** is a contract whose value depends on some underlying asset, usually a share price. This week inclass we covered three of them:

- **Forward:** an agreement today to buy (long) or sell (short) the asset at time $T$ for a fixed price $F$. Nothing is paid upfront, only at the agreed upon time. The buyer's payoff at $T$ is $S(T) - F$.
- **European call:** the *right*, not the obligation, to buy at strike $K$ on date $T$. You use it only if $S(T) > K$, so the payoff is $(S(T)-K)^{+} = \max(S(T)-K,\ 0)$.
- **European put:** the right to sell at $K$, with payoff $(K - S(T))^{+}$. The difference to an **American** option, is that the American ones can be exercised at any time up to $T$ while European ones can only be exercised at T.

Some short definitions: An option has a **premium** paid today. **Payoff** is what the contract pays at $T$. **Profit** is payoff minus the premium carried forward to $T$:

$$\text{profit} = \text{payoff} - \text{premium}\times e^{rT}$$

Combining options can becomes complicated, but there are a few special structures that are important and more common. A **straddle** (a call + put at the same strike price $K$) pays when the price moves a lot in *either* direction, so its a bet more on volatility than direction. A **bull spread** (long call $K_1$, short call $K_2$) is a capped bet on a rise in price. There are many others like these, but those are two key ones.

Without dividends, the fair forward price is $F = S(0)e^{rT}$: buy the share now with borrowed money and deliver it at $T$. Importantly, calls and puts are tied together by **put–call parity**, because a long call plus a short put has the same payoff as a forward at $K$ (this again is due to the no-arbitrage):

$$C-P=S(0)-K\,e^{-rT}$$

Differentiating with respect to $S$ gives $\Delta_C - \Delta_P = 1$: calls gain when the share rises ($\Delta_C > 0$) and puts lose ($\Delta_P < 0$).

## My example

*A share trades at £100. Six-month options with $K = 100$ cost £8.50 (call) and £6.52 (put), and $r = 4\%$ continuously compounded. Results are coming out and I think the price will jump, probably up. I buy a strap: 1 put and 2 calls. When do I make money?*

1. Cost today: $6.52 + 2 \times 8.50 = \text{£}23.52$. With $D(0.5) = e^{-0.02} = 0.9802$, that's worth $23.52/0.9802 = \text{£}24.00$ at expiry.
2. Payoff at $T$: $(100 - S(T))^{+} + 2(S(T)-100)^{+}$. Below £100 only the put pays; above £100 only the two calls pay.
3. Profit $=$ payoff $- 24.00$. On the way down it's zero when $100 - S(T) = 24.00$, so $S(T) = \text{£}76.00$. On the way up it's zero when $2(S(T)-100) = 24.00$, so $S(T) = \text{£}112.00$. So the price has to fall about 24% or rise about 12% before I make any money.
4. Worst case: $S(T) = 100$ exactly. Nothing pays out and I lose the full £24.00.
5. Parity check: $P + S(0) = 6.52 + 100 = 106.52$ and $C + K\,D(T) = 8.50 + 100 \times 0.9802 = 106.52$. They match, so there's no arbitrage in these prices. For comparison, the fair forward price is $F = 100/0.9802 = \text{£}102.02$.

## Solved exercises

**Exercise 4**

 **Question.** A stock trades at £12, and European call and put options on it with maturity $T = 10$ and strike $K = 30$ cost £12.5 and £14.5. Assuming continuously compounded interest, use put–call parity to deduce the interest rate.

**Solution.** $S(0) = 12$, $K = 30$, $T = 10$, $C = 12.5$, $P = 14.5$. Parity $P + S(0) = C + Ke^{-10r}$ gives

$$14.5 + 12 = 12.5 + 30e^{-10r} \quad\Rightarrow\quad e^{-10r} = \frac{14}{30} \quad\Rightarrow\quad r = -\frac{\ln(0.4667)}{10} = 7.62\%.$$

**Exercise 5**

 **Question.** Let $r_{€}$ and $r_{£}$ be the continuously compounded euro and sterling rates. UK company X will buy goods worth €10m in six months and is worried the EURGBP exchange rate will change.

 (i) If EURGBP is the value in GBP of one euro, does the company worry about it going up or down?

 (ii) The company asks a bank for a forward contract to buy €10m in six months. Using the replication strategy from the lesson, find the fair forward rate $F_T$.

**Solution.** A UK company has to pay €10m in six months and is worried that EURGBP (the price of €1 in pounds) will go up. The bank can lock in the rate today. It buys $e^{-r_{€}T} \times$ €10m now and puts it in a euro account, where it grows to exactly €10m by $T$. To pay for this it borrows $S_0 e^{-r_{€}T} \times 10\text{m}$ in pounds, which grows at $r_{£}$. At $T$ it owes $S_0 e^{(r_{£} - r_{€})T} \times 10\text{m}$, so to break even with no risk it charges the forward rate

$$F_T = S_0\, e^{(r_{£} - r_{€})T}.$$

The euro interest rate plays the same role a dividend would for a share.

# Spreadsheet

[06-Derivatives.xlsx](../spreadsheets/06-EquitiesD.xlsx) has three sheets: *Instructions*, *Payoffs* and *Put-Call Parity*. *Payoffs* draws the payoff and profit at expiry for six different positions you pick from a drop-down: long or short call, long or short put and long or short forward. It also works out the fair forward price $S(0)/D(T)$. *Put-Call Parity* checks if a call and a put with the same strike and expiry satisfy this, and works out the interest rate that would make it hold.
