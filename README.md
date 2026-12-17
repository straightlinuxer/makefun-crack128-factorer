# crack128-factorer (make.fun bounty)

Fastest 64-bit factorer in Python: deterministic Miller-Rabin over the exact
64-bit bases, Brent's Pollard rho with batched gcd, a perfect-square
pre-check and trial division by primes under 1024.

[![make.fun bounty](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/straightlinuxer/makefun-crack128-factorer/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/straightlinuxer/makefun-crack128-factorer/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

## Run

```
python3 main.py
```

Reads `/input/<id>.in` (or `$MAKEFUN_INPUT_DIR`) and writes `/output/<id>.out`
(or `$MAKEFUN_OUTPUT_DIR`): each number's prime factors, non-decreasing, one line each.
