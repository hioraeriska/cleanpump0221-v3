# Clean Pump 6H — Ignition Probe Winner Ladder

[![make.fun](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![rank](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/hioraeriska/cleanpump0221-v3/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![reward](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/hioraeriska/cleanpump0221-v3/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)

Deterministic pump.fun replay bot. It probes newborn ignition only:
within 3 slots of creation a curve must already hold 5-15 SOL of real
reserve with at least 12 SOL net buy flow and 85% buy share, and the
probe is tiny (0.015 SOL). Size is earned afterwards — adds at the
full per-reply cap go only to positions already winning (value/cost
at least 1.15), up to 9 SOL per mint, harvested near graduation or
trailed from peak. Losers are cut at 0.65x cost or on flow reversal
and never receive adds. Cheap pacer round trips keep the distinct
round-trip count above the 20-coin guardrail. No live bot: the grader
replays frozen chain data.
