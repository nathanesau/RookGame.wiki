The related code can be found in ``src/cpu.h`` and ``src/cpu.cpp``.

# Choosing maximum amount computer is willing to bid

Function is ``Cpu::getBid()``.

Rank the computer's hand with the following criteria in mind:

> How good are the computer's cards relative to a normal hand? To evaluate "good", consider how high the CPU's cards are, i.e. more 12's, 13's, 14's will be considered a better hand.

Define ``totalValue`` as the sum of the card values and define ``averageValue`` as the average of the card values. After performing simulations, it turns out that ``averageValue ~ N(mu = 7.54, sigma = 0.987)``.

* For hand between 0th and 10th percentile, CPU is willing to bid 55.
* For hand between 10th and 20th percentile, CPU is willing to bid 60.
* For hand between 80th and 90th percentile, CPU is willing to bid 95.
* For hand between 90th and 100th percentile, CPU is willing to bid 100.

CPU will try to win the bid for as low as possible. For example, suppose current bid is 75 and CPU's maximum bid is 90. Then CPU will try to win bid for 80. They will stop bidding if the current bid gets to 90 (since they are not willing to bid 95).

* An "aggressive" CPU will bid 5 more than the normal CPU.
* A "passive" CPU will bid 5 less than the normal CPU.

# Choosing cards from the middle


# Choosing a trump


# Choosing a partner


# Choosing which card to play