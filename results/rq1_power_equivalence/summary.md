# Power / equivalence summary (generated from power_long.csv by power.py; no hand-typed numbers)

OOF population, paired problem bootstrap within benchmark, B = 10000. diff = a - b (positive = a better). UB = one-sided 95% upper bound (largest gain not excluded at alpha = .05). MDE = 2.487 x bootstrap SE (alpha = .05 one-sided, power .80). SESOI-crash = what the crash bit adds over the prior on the same metric/benchmark; SESOI-conv = 0.02 AUROC (0.04 on the Somers' D scale, = 2 x 0.02). NS = non-superiority (UB < SESOI); EQ = equivalence (UB < SESOI and 5th pct > -SESOI).

## Sample size

| benchmark | problems | solutions | label-untied problem pairs |
|---|---|---|---|
| HE+ | 164 | 492 | 8,309 |
| MBPP+ | 374 | 1122 | 47,504 |
| BCB | 1132 | 3396 | 455,691 |
| pooled-within | 1670 | 5010 | 511,504 |

## Somers' D (primary)

### seed set: primary

| comparison | bench | seeds | a / b | diff | 95% CI | UB (1-sided 95%) | SE | MDE | SESOI-crash | NS/EQ crash | NS/EQ conv |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ICT-Eval - Crash detector | HE+ | 42,43,44 | 0.160 / 0.195 | -0.035 | [-0.177, +0.098] | +0.078 | 0.071 | 0.176 | 0.195 | yes/yes | no/no |
| ICT-Eval - Crash detector | MBPP+ | 42,43,44 | 0.337 / 0.342 | -0.005 | [-0.087, +0.076] | +0.064 | 0.042 | 0.104 | 0.342 | yes/yes | no/no |
| ICT-Eval - Crash detector | BCB | 42,43,44 | 0.358 / 0.379 | -0.020 | [-0.063, +0.021] | +0.014 | 0.021 | 0.053 | 0.379 | yes/yes | yes/no |
| ICT-Eval - Crash detector | pooled-within | 42,43,44 | 0.353 / 0.372 | -0.019 | [-0.058, +0.019] | +0.012 | 0.019 | 0.048 | 0.372 | yes/yes | yes/no |
| ICT-Eval - No-trace | HE+ | 42,43,44 | 0.160 / 0.041 | +0.119 | [-0.050, +0.287] | +0.260 | 0.086 | 0.213 | 0.195 | no/no | no/no |
| ICT-Eval - No-trace | MBPP+ | 42,43,44 | 0.337 / 0.185 | +0.152 | [+0.077, +0.227] | +0.215 | 0.038 | 0.095 | 0.342 | yes/yes | no/no |
| ICT-Eval - No-trace | BCB | 42,43,44 | 0.358 / 0.218 | +0.140 | [+0.101, +0.179] | +0.172 | 0.020 | 0.049 | 0.379 | yes/yes | no/no |
| ICT-Eval - No-trace | pooled-within | 42,43,44 | 0.353 / 0.212 | +0.141 | [+0.105, +0.177] | +0.170 | 0.018 | 0.045 | 0.372 | yes/yes | no/no |
| gated ICT-Eval - gated No-trace | HE+ | 42,43,44 | 0.262 / 0.264 | -0.002 | [-0.129, +0.125] | +0.104 | 0.065 | 0.161 | 0.195 | yes/yes | no/no |
| gated ICT-Eval - gated No-trace | MBPP+ | 42,43,44 | 0.451 / 0.428 | +0.023 | [-0.023, +0.069] | +0.062 | 0.024 | 0.059 | 0.342 | yes/yes | no/no |
| gated ICT-Eval - gated No-trace | BCB | 42,43,44 | 0.458 / 0.455 | +0.003 | [-0.013, +0.020] | +0.017 | 0.008 | 0.021 | 0.379 | yes/yes | yes/yes |
| gated ICT-Eval - gated No-trace | pooled-within | 42,43,44 | 0.454 / 0.449 | +0.005 | [-0.010, +0.020] | +0.018 | 0.008 | 0.019 | 0.372 | yes/yes | yes/yes |
| All-tests - No-trace | HE+ | 42,43,44 | 0.162 / 0.041 | +0.121 | [-0.028, +0.269] | +0.246 | 0.076 | 0.188 | 0.195 | no/no | no/no |
| All-tests - No-trace | MBPP+ | 42,43,44 | 0.367 / 0.185 | +0.183 | [+0.099, +0.267] | +0.252 | 0.043 | 0.106 | 0.342 | yes/yes | no/no |
| All-tests - No-trace | BCB | 42,43,44 | 0.379 / 0.218 | +0.161 | [+0.117, +0.204] | +0.197 | 0.022 | 0.055 | 0.379 | yes/yes | no/no |
| All-tests - No-trace | pooled-within | 42,43,44 | 0.375 / 0.212 | +0.163 | [+0.123, +0.202] | +0.196 | 0.020 | 0.050 | 0.372 | yes/yes | no/no |
| gated All-tests - gated No-trace | HE+ | 42,43,44 | 0.242 / 0.264 | -0.022 | [-0.131, +0.083] | +0.066 | 0.054 | 0.135 | 0.195 | yes/yes | no/no |
| gated All-tests - gated No-trace | MBPP+ | 42,43,44 | 0.432 / 0.428 | +0.004 | [-0.044, +0.051] | +0.044 | 0.024 | 0.061 | 0.342 | yes/yes | no/no |
| gated All-tests - gated No-trace | BCB | 42,43,44 | 0.467 / 0.455 | +0.012 | [-0.008, +0.032] | +0.029 | 0.010 | 0.025 | 0.379 | yes/yes | yes/yes |
| gated All-tests - gated No-trace | pooled-within | 42,43,44 | 0.460 / 0.449 | +0.011 | [-0.007, +0.029] | +0.026 | 0.009 | 0.023 | 0.372 | yes/yes | yes/yes |
| gated ICT-Eval - Crash detector | HE+ | 42,43,44 | 0.262 / 0.195 | +0.067 | [-0.037, +0.166] | +0.152 | 0.052 | 0.130 | 0.195 | yes/yes | no/no |
| gated ICT-Eval - Crash detector | MBPP+ | 42,43,44 | 0.451 / 0.342 | +0.109 | [+0.058, +0.163] | +0.154 | 0.027 | 0.067 | 0.342 | yes/yes | no/no |
| gated ICT-Eval - Crash detector | BCB | 42,43,44 | 0.458 / 0.379 | +0.079 | [+0.058, +0.100] | +0.097 | 0.011 | 0.027 | 0.379 | yes/yes | no/no |
| gated ICT-Eval - Crash detector | pooled-within | 42,43,44 | 0.454 / 0.372 | +0.082 | [+0.062, +0.101] | +0.098 | 0.010 | 0.025 | 0.372 | yes/yes | no/no |
| Crash detector - Prior (bench x gen pass rate) | HE+ | - | 0.195 / 0.000 | +0.195 | [+0.115, +0.285] | +0.269 | 0.043 | 0.108 | 0.195 | no/no | no/no |
| Crash detector - Prior (bench x gen pass rate) | MBPP+ | - | 0.342 / 0.000 | +0.342 | [+0.274, +0.411] | +0.399 | 0.035 | 0.086 | 0.342 | no/no | no/no |
| Crash detector - Prior (bench x gen pass rate) | BCB | - | 0.379 / 0.000 | +0.379 | [+0.341, +0.415] | +0.409 | 0.019 | 0.047 | 0.379 | no/no | no/no |
| Crash detector - Prior (bench x gen pass rate) | pooled-within | - | 0.372 / 0.000 | +0.372 | [+0.338, +0.405] | +0.400 | 0.017 | 0.043 | 0.372 | no/no | no/no |

## within-cell AUROC (secondary)

### seed set: primary

| comparison | bench | seeds | a / b | diff | 95% CI | UB (1-sided 95%) | SE | MDE | SESOI-crash | NS/EQ crash | NS/EQ conv |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ICT-Eval - Crash detector | HE+ | 42,43,44 | 0.594 / 0.574 | +0.020 | [-0.074, +0.108] | +0.094 | 0.046 | 0.115 | 0.074 | no/no | no/no |
| ICT-Eval - Crash detector | MBPP+ | 42,43,44 | 0.693 / 0.659 | +0.034 | [-0.009, +0.075] | +0.069 | 0.021 | 0.053 | 0.159 | yes/yes | no/no |
| ICT-Eval - Crash detector | BCB | 42,43,44 | 0.719 / 0.684 | +0.035 | [+0.016, +0.053] | +0.050 | 0.010 | 0.024 | 0.184 | yes/yes | no/no |
| ICT-Eval - Crash detector | pooled (9 cells) | 42,43,44 | 0.701 / 0.668 | +0.033 | [+0.014, +0.051] | +0.048 | 0.009 | 0.023 | 0.168 | yes/yes | no/no |
| ICT-Eval - No-trace | HE+ | 42,43,44 | 0.594 / 0.507 | +0.087 | [-0.013, +0.189] | +0.173 | 0.052 | 0.128 | 0.074 | no/no | no/no |
| ICT-Eval - No-trace | MBPP+ | 42,43,44 | 0.693 / 0.609 | +0.084 | [+0.043, +0.123] | +0.117 | 0.020 | 0.050 | 0.159 | yes/yes | no/no |
| ICT-Eval - No-trace | BCB | 42,43,44 | 0.719 / 0.620 | +0.099 | [+0.079, +0.119] | +0.116 | 0.010 | 0.025 | 0.184 | yes/yes | no/no |
| ICT-Eval - No-trace | pooled (9 cells) | 42,43,44 | 0.701 / 0.607 | +0.094 | [+0.076, +0.113] | +0.110 | 0.010 | 0.024 | 0.168 | yes/yes | no/no |
| gated ICT-Eval - gated No-trace | HE+ | 42,43,44 | 0.648 / 0.590 | +0.058 | [-0.033, +0.153] | +0.137 | 0.047 | 0.117 | 0.074 | no/no | no/no |
| gated ICT-Eval - gated No-trace | MBPP+ | 42,43,44 | 0.745 / 0.732 | +0.013 | [-0.015, +0.042] | +0.037 | 0.015 | 0.037 | 0.159 | yes/yes | no/no |
| gated ICT-Eval - gated No-trace | BCB | 42,43,44 | 0.752 / 0.749 | +0.003 | [-0.010, +0.015] | +0.013 | 0.006 | 0.016 | 0.184 | yes/yes | yes/yes |
| gated ICT-Eval - gated No-trace | pooled (9 cells) | 42,43,44 | 0.740 / 0.729 | +0.011 | [-0.003, +0.025] | +0.023 | 0.007 | 0.018 | 0.168 | yes/yes | no/no |
| All-tests - No-trace | HE+ | 42,43,44 | 0.582 / 0.507 | +0.075 | [-0.019, +0.167] | +0.151 | 0.047 | 0.117 | 0.074 | no/no | no/no |
| All-tests - No-trace | MBPP+ | 42,43,44 | 0.714 / 0.609 | +0.104 | [+0.058, +0.151] | +0.143 | 0.024 | 0.060 | 0.159 | yes/yes | no/no |
| All-tests - No-trace | BCB | 42,43,44 | 0.728 / 0.620 | +0.108 | [+0.086, +0.130] | +0.127 | 0.011 | 0.028 | 0.184 | yes/yes | no/no |
| All-tests - No-trace | pooled (9 cells) | 42,43,44 | 0.711 / 0.607 | +0.104 | [+0.084, +0.124] | +0.121 | 0.010 | 0.026 | 0.168 | yes/yes | no/no |
| gated All-tests - gated No-trace | HE+ | 42,43,44 | 0.601 / 0.590 | +0.011 | [-0.070, +0.092] | +0.078 | 0.041 | 0.103 | 0.074 | no/no | no/no |
| gated All-tests - gated No-trace | MBPP+ | 42,43,44 | 0.727 / 0.732 | -0.004 | [-0.036, +0.027] | +0.022 | 0.016 | 0.040 | 0.159 | yes/yes | no/no |
| gated All-tests - gated No-trace | BCB | 42,43,44 | 0.756 / 0.749 | +0.007 | [-0.007, +0.022] | +0.019 | 0.007 | 0.019 | 0.184 | yes/yes | yes/yes |
| gated All-tests - gated No-trace | pooled (9 cells) | 42,43,44 | 0.734 / 0.729 | +0.005 | [-0.010, +0.020] | +0.017 | 0.007 | 0.018 | 0.168 | yes/yes | yes/yes |
| gated ICT-Eval - Crash detector | HE+ | 42,43,44 | 0.648 / 0.574 | +0.074 | [+0.002, +0.142] | +0.132 | 0.035 | 0.088 | 0.074 | no/no | no/no |
| gated ICT-Eval - Crash detector | MBPP+ | 42,43,44 | 0.745 / 0.659 | +0.086 | [+0.053, +0.118] | +0.113 | 0.017 | 0.041 | 0.159 | yes/yes | no/no |
| gated ICT-Eval - Crash detector | BCB | 42,43,44 | 0.752 / 0.684 | +0.068 | [+0.052, +0.083] | +0.081 | 0.008 | 0.020 | 0.184 | yes/yes | no/no |
| gated ICT-Eval - Crash detector | pooled (9 cells) | 42,43,44 | 0.740 / 0.668 | +0.072 | [+0.058, +0.087] | +0.085 | 0.007 | 0.019 | 0.168 | yes/yes | no/no |
| Crash detector - Prior (bench x gen pass rate) | HE+ | - | 0.574 / 0.500 | +0.074 | [+0.038, +0.118] | +0.110 | 0.021 | 0.051 | 0.074 | no/no | no/no |
| Crash detector - Prior (bench x gen pass rate) | MBPP+ | - | 0.659 / 0.500 | +0.159 | [+0.129, +0.190] | +0.185 | 0.016 | 0.039 | 0.159 | no/no | no/no |
| Crash detector - Prior (bench x gen pass rate) | BCB | - | 0.684 / 0.500 | +0.184 | [+0.171, +0.198] | +0.196 | 0.007 | 0.017 | 0.184 | no/no | no/no |
| Crash detector - Prior (bench x gen pass rate) | pooled (9 cells) | - | 0.668 / 0.500 | +0.168 | [+0.156, +0.180] | +0.178 | 0.006 | 0.015 | 0.168 | no/no | no/no |

## Plain-language statements (primary seed set)

**ICT-Eval - Crash detector** (H0-1; seeds 42,43,44)

- HE+, Somers' D: observed -0.035 [-0.177, +0.098]; the data rule out a gain larger than +0.078; the MDE is 0.176 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- MBPP+, Somers' D: observed -0.005 [-0.087, +0.076]; the data rule out a gain larger than +0.064; the MDE is 0.104 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- BCB, Somers' D: observed -0.020 [-0.063, +0.021]; the data rule out a gain larger than +0.014; the MDE is 0.053 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): yes.
- pooled-within, Somers' D: observed -0.019 [-0.058, +0.019]; the data rule out a gain larger than +0.012; the MDE is 0.048 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): yes.
- HE+, AUROC: observed +0.020 [-0.074, +0.108]; the data rule out a gain larger than +0.094; the MDE is 0.115 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- MBPP+, AUROC: observed +0.034 [-0.009, +0.075]; the data rule out a gain larger than +0.069; the MDE is 0.053 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- BCB, AUROC: observed +0.035 [+0.016, +0.053]; the data rule out a gain larger than +0.050; the MDE is 0.024 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- pooled (9 cells), AUROC: observed +0.033 [+0.014, +0.051]; the data rule out a gain larger than +0.048; the MDE is 0.023 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.

**ICT-Eval - No-trace** (RQ2; seeds 42,43,44)

- HE+, Somers' D: observed +0.119 [-0.050, +0.287]; the data rule out a gain larger than +0.260; the MDE is 0.213 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- MBPP+, Somers' D: observed +0.152 [+0.077, +0.227]; the data rule out a gain larger than +0.215; the MDE is 0.095 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- BCB, Somers' D: observed +0.140 [+0.101, +0.179]; the data rule out a gain larger than +0.172; the MDE is 0.049 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- pooled-within, Somers' D: observed +0.141 [+0.105, +0.177]; the data rule out a gain larger than +0.170; the MDE is 0.045 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- HE+, AUROC: observed +0.087 [-0.013, +0.189]; the data rule out a gain larger than +0.173; the MDE is 0.128 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- MBPP+, AUROC: observed +0.084 [+0.043, +0.123]; the data rule out a gain larger than +0.117; the MDE is 0.050 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- BCB, AUROC: observed +0.099 [+0.079, +0.119]; the data rule out a gain larger than +0.116; the MDE is 0.025 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- pooled (9 cells), AUROC: observed +0.094 [+0.076, +0.113]; the data rule out a gain larger than +0.110; the MDE is 0.024 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.

**gated ICT-Eval - gated No-trace** (RQ2; seeds 42,43,44)

- HE+, Somers' D: observed -0.002 [-0.129, +0.125]; the data rule out a gain larger than +0.104; the MDE is 0.161 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- MBPP+, Somers' D: observed +0.023 [-0.023, +0.069]; the data rule out a gain larger than +0.062; the MDE is 0.059 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- BCB, Somers' D: observed +0.003 [-0.013, +0.020]; the data rule out a gain larger than +0.017; the MDE is 0.021 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.04): yes (equivalence).
- pooled-within, Somers' D: observed +0.005 [-0.010, +0.020]; the data rule out a gain larger than +0.018; the MDE is 0.019 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.04): yes (equivalence).
- HE+, AUROC: observed +0.058 [-0.033, +0.153]; the data rule out a gain larger than +0.137; the MDE is 0.117 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- MBPP+, AUROC: observed +0.013 [-0.015, +0.042]; the data rule out a gain larger than +0.037; the MDE is 0.037 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- BCB, AUROC: observed +0.003 [-0.010, +0.015]; the data rule out a gain larger than +0.013; the MDE is 0.016 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.02): yes (equivalence).
- pooled (9 cells), AUROC: observed +0.011 [-0.003, +0.025]; the data rule out a gain larger than +0.023; the MDE is 0.018 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.02): no.

**All-tests - No-trace** (RQ2; seeds 42,43,44)

- HE+, Somers' D: observed +0.121 [-0.028, +0.269]; the data rule out a gain larger than +0.246; the MDE is 0.188 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- MBPP+, Somers' D: observed +0.183 [+0.099, +0.267]; the data rule out a gain larger than +0.252; the MDE is 0.106 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- BCB, Somers' D: observed +0.161 [+0.117, +0.204]; the data rule out a gain larger than +0.197; the MDE is 0.055 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- pooled-within, Somers' D: observed +0.163 [+0.123, +0.202]; the data rule out a gain larger than +0.196; the MDE is 0.050 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- HE+, AUROC: observed +0.075 [-0.019, +0.167]; the data rule out a gain larger than +0.151; the MDE is 0.117 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- MBPP+, AUROC: observed +0.104 [+0.058, +0.151]; the data rule out a gain larger than +0.143; the MDE is 0.060 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- BCB, AUROC: observed +0.108 [+0.086, +0.130]; the data rule out a gain larger than +0.127; the MDE is 0.028 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- pooled (9 cells), AUROC: observed +0.104 [+0.084, +0.124]; the data rule out a gain larger than +0.121; the MDE is 0.026 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.

**gated All-tests - gated No-trace** (RQ2; seeds 42,43,44)

- HE+, Somers' D: observed -0.022 [-0.131, +0.083]; the data rule out a gain larger than +0.066; the MDE is 0.135 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- MBPP+, Somers' D: observed +0.004 [-0.044, +0.051]; the data rule out a gain larger than +0.044; the MDE is 0.061 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- BCB, Somers' D: observed +0.012 [-0.008, +0.032]; the data rule out a gain larger than +0.029; the MDE is 0.025 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.04): yes (equivalence).
- pooled-within, Somers' D: observed +0.011 [-0.007, +0.029]; the data rule out a gain larger than +0.026; the MDE is 0.023 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.04): yes (equivalence).
- HE+, AUROC: observed +0.011 [-0.070, +0.092]; the data rule out a gain larger than +0.078; the MDE is 0.103 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- MBPP+, AUROC: observed -0.004 [-0.036, +0.027]; the data rule out a gain larger than +0.022; the MDE is 0.040 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- BCB, AUROC: observed +0.007 [-0.007, +0.022]; the data rule out a gain larger than +0.019; the MDE is 0.019 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.02): yes (equivalence).
- pooled (9 cells), AUROC: observed +0.005 [-0.010, +0.020]; the data rule out a gain larger than +0.017; the MDE is 0.018 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.02): yes (equivalence).

**gated ICT-Eval - Crash detector** (context; seeds 42,43,44)

- HE+, Somers' D: observed +0.067 [-0.037, +0.166]; the data rule out a gain larger than +0.152; the MDE is 0.130 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- MBPP+, Somers' D: observed +0.109 [+0.058, +0.163]; the data rule out a gain larger than +0.154; the MDE is 0.067 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- BCB, Somers' D: observed +0.079 [+0.058, +0.100]; the data rule out a gain larger than +0.097; the MDE is 0.027 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.04): no.
- pooled-within, Somers' D: observed +0.082 [+0.062, +0.101]; the data rule out a gain larger than +0.098; the MDE is 0.025 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.04): no.
- HE+, AUROC: observed +0.074 [+0.002, +0.142]; the data rule out a gain larger than +0.132; the MDE is 0.088 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- MBPP+, AUROC: observed +0.086 [+0.053, +0.118]; the data rule out a gain larger than +0.113; the MDE is 0.041 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- BCB, AUROC: observed +0.068 [+0.052, +0.083]; the data rule out a gain larger than +0.081; the MDE is 0.020 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.02): no.
- pooled (9 cells), AUROC: observed +0.072 [+0.058, +0.087]; the data rule out a gain larger than +0.085; the MDE is 0.019 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.02): no.

**Crash detector - Prior (bench x gen pass rate)** (SESOI-ref; seeds -)

- HE+, Somers' D: observed +0.195 [+0.115, +0.285]; the data rule out a gain larger than +0.269; the MDE is 0.108 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- MBPP+, Somers' D: observed +0.342 [+0.274, +0.411]; the data rule out a gain larger than +0.399; the MDE is 0.086 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- BCB, Somers' D: observed +0.379 [+0.341, +0.415]; the data rule out a gain larger than +0.409; the MDE is 0.047 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- pooled-within, Somers' D: observed +0.372 [+0.338, +0.405]; the data rule out a gain larger than +0.400; the MDE is 0.043 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.04): no.
- HE+, AUROC: observed +0.074 [+0.038, +0.118]; the data rule out a gain larger than +0.110; the MDE is 0.051 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- MBPP+, AUROC: observed +0.159 [+0.129, +0.190]; the data rule out a gain larger than +0.185; the MDE is 0.039 (NOT well powered for the conventional SESOI (MDE > SESOI)). Gain excluded beyond the conventional SESOI (0.02): no.
- BCB, AUROC: observed +0.184 [+0.171, +0.198]; the data rule out a gain larger than +0.196; the MDE is 0.017 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.02): no.
- pooled (9 cells), AUROC: observed +0.168 [+0.156, +0.180]; the data rule out a gain larger than +0.178; the MDE is 0.015 (well powered for the conventional SESOI). Gain excluded beyond the conventional SESOI (0.02): no.

