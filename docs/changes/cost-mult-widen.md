# Widen cost multiplier in daily QP (ladder)

Raise COST_MULT from 0.11 (head) to 0.22 in strategy/index.js. This is the
ladder step beyond the earlier 0.16 submission: in synthetic paired backtests,
cutting turnover via a wider cost-aware no-trade band was the single largest
Sharpe lever, with the optimum near 0.20 at 12bp and wider bands still better
at double cost (24bp). The daily QP re-solve is where turnover is generated;
pricing trades more conservatively there should reduce fee/slippage drag net
of the alpha forgone on marginal rebalances. No other behaviour changes.
