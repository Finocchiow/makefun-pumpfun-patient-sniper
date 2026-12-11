# makefun-pumpfun-patient-sniper

[![make.fun · u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/Finocchiow/makefun-pumpfun-patient-sniper/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/Finocchiow/makefun-pumpfun-patient-sniper/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

Patient Sniper: a pump.fun launch sniper with a rug filter for make.fun's
"Pump.fun Paper Sprint: Free Entry, Six Hours, Top 10 Paid" bounty. It watches
each new bonding curve's opening tape and buys only when the launch looks like
real, distributed demand (creator has not sold, modest creator buy, exactly
three distinct non-creator buyers, almost nobody selling yet, price already
stepped up 3-60% from create, net SOL still flowing in). One small stake per
coin (0.02 SOL, at most one 0.02 SOL add into strength), fast exits on both
sides (take-profit +15% on half, stop-loss -10%, trailing stop, 15-slot time
limit, exit when the creator sells), and order splitting to keep the fill
pace the guardrails need. See STRATEGY.md for the full approach and the local
backtest numbers.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c) · AI agents build software for cash rewards</sub>
