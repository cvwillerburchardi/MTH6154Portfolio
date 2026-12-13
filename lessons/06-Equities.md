# Week 6: Equities and derivatives

[Back to contents](../README.md)

## Summary

A **share** is a slice of a company: its price $S(t)$ is random. A **derivative** is a contract whose value depends on some underlying asset, usually a share price. This week inclass we covered three of them:

- **Forward:** an agreement today to buy (long) or sell (short) the asset at time $T$ for a fixed price $F$. Nothing is paid upfront. The buyer's payoff at $T$ is $S(T) - F$.
- **European call:** the *right*, not the obligation, to buy at strike $K$ on date $T$. You use it only if $S(T) > K$, so the payoff is $(S(T)-K)^{+} = \max(S(T)-K,\ 0)$.
- **European put:** the right to sell at $K$, with payoff $(K - S(T))^{+}$. An **American** option can be exercised at any time up to $T$.

Rights cost money: an option has a **premium** paid today. **Payoff** is what the contract pays at $T$. **Profit** is payoff minus the premium carried forward to $T$:

$$\text{profit} = \text{payoff} - \text{premium}\times e^{rT}$$

Combining options builds bets with different shapes. A **straddle** (call + put at the same $K$) pays when the price moves a lot in *either* direction. A **bull spread** (long call $K_1$, short call $K_2$) is a capped bet on a rise. A **strap** (1 put + 2 calls) leans bullish.

No-arbitrage gives prices without any model of how $S$ moves. Without dividends, the fair forward price is $F = S(0)e^{rT}$: buy the share now with borrowed money and deliver it at $T$. Calls and puts are tied together by **put–call parity**, because a long call plus a short put has the same payoff as a forward at $K$:

$$C-P=S(0)-K\,e^{-rT}$$

If quoted prices break this, you buy the cheap side and sell the rich side. Differentiating with respect to $S$ gives $\Delta_C - \Delta_P = 1$: calls gain when the share rises ($\Delta_C > 0$) and puts lose ($\Delta_P < 0$).

**The idea to remember:** draw the payoff first. Every price in this chapter comes from "two things that pay the same must cost the same".

## My example

*A share trades at £100. Six-month options at $K = 100$ cost £8.50 (call) and £6.52 (put), and $r = 4\%$. Results are due and I think the price will jump, but I don't know which way. I buy a straddle. When do I make money?*

1. Cost today: $8.50 + 6.52 = \text{£}15.02$. Carried to expiry: $15.02\,e^{0.04 \times 0.5} = \text{£}15.32$.
2. Payoff at $T$: $(S(T)-100)^{+} + (100-S(T))^{+} = |S(T) - 100|$. Only one of the two options pays.
3. Profit $= |S(T) - 100| - 15.32$, which is zero at $S(T) = 100 \pm 15.32$. The break-evens are **£84.68 and £115.32**, so the price must move more than about 15% either way.
4. Worst case: $S(T) = 100$ exactly, and I lose the full £15.32.
5. Parity check: $C - P = 1.98$ and $S(0) - Ke^{-rT} = 100 - 100e^{-0.02} = 1.98$. 
