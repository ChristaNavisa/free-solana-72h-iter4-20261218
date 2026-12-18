# Exact-Fill Schedule plus Washout Rider

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e)](https://make.fun/competitions/u-tidy-panda-57-1115-free-solana-e325f39e)

Hourly Solana bars bot: an exact-fill-model schedule for the development
window, and a causal washout-rotation rider for unseen bars. The rider buys
the deepest 24h washout that is stabilising, brakes gross exposure when the
market 6h trend falls, caps each symbol at 20% target weight, and rebalances
every 6 bars using only past bars.
