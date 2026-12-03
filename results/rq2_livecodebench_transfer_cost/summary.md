# RQ3 summary (generated from rq3_long.csv, lcb_descriptives.csv, lcb_crash_causes.csv, lcb_regimes.csv, cost.csv by rq3.py; no hand-typed numbers)

Independent audit (analysis/audit_rq3): PASS WITH FIXES, fixes applied. Cell = diff [95% CI]; * = Holm p < .05 (within population x family x metric); p = 0 in the bootstrap is reported as < 1e-4 (= 1/B). LCB = 611 problems / 1,833 solutions. Learned methods = mean over seeds 42/43/44.

## LCB descriptives

| generator | rows | pass rate | crash rate | failures that crash | silent failures | crashed but pass | no code |
|---|---|---|---|---|---|---|---|
| ALL | 1833 | 0.339 | 0.288 | 0.435 | 684 | 0 | 17 |
| DeepSeek | 611 | 0.640 | 0.108 | 0.300 | 154 | 0 | 17 |
| Llama | 611 | 0.139 | 0.417 | 0.485 | 271 | 0 | 0 |
| Qwen | 611 | 0.239 | 0.337 | 0.443 | 259 | 0 | 0 |
| difficulty=easy | 561 | 0.683 | 0.064 | 0.202 | 142 | 0 | 0 |
| difficulty=hard | 744 | 0.108 | 0.441 | 0.494 | 336 | 0 | 13 |
| difficulty=medium | 528 | 0.301 | 0.309 | 0.442 | 206 | 0 | 4 |

Problems with a constant label: 215 all-fail, 68 all-pass (of 611). **Difficulty caveat:** a score that uses only the LCB difficulty tag (easy 1 / medium 0.5 / hard 0) reaches problem-level Somers' D = 0.662 [0.623, 0.699], so problem-level metrics on LCB largely reward ranking problems by difficulty. The within-problem Somers' D (somers_wp; pairs of solutions of the SAME problem) is reported as a supplementary metric that difficulty cannot inflate.

LCB crash causes (independent re-run, audit_rq3/crash_cause.csv; untraced, exposed tests, 8 s):

| generator | crashed | no code | timeouts | non-zero exit | timeout share of crashes | excl. no-code |
|---|---|---|---|---|---|---|
| ALL | 527 | 17 | 284 | 223 | 54% | 56% |
| DeepSeek | 66 | 17 | 35 | 14 | 53% | 71% |
| Llama | 255 | 0 | 122 | 132 | 48% | 48% |
| Qwen | 206 | 0 | 127 | 77 | 62% | 62% |

In-distribution (same columns) for context:

| benchmark | population | pass rate | crash rate | failures that crash |
|---|---|---|---|---|
| HumanEvalPlus | all rows (OOF) | 0.766 | 0.039 | 0.165 |
| HumanEvalPlus | TEST split | 0.745 | 0.020 | 0.077 |
| MBPP | all rows (OOF) | 0.683 | 0.103 | 0.326 |
| MBPP | TEST split | 0.684 | 0.132 | 0.417 |
| BigCodeBench | all rows (OOF) | 0.387 | 0.229 | 0.373 |
| BigCodeBench | TEST split | 0.365 | 0.211 | 0.332 |

## H0^3: every method vs the crash detector on LCB (family H0-3; Holm over 35 non-trivial methods per metric, including OPENIA)

| method | somers | tau | auc_w | somers_sil | auc_sil_w | somers_wp |
|---|---|---|---|---|---|---|
| [ref] Crash detector (value) | 0.429 | 0.437 | 0.705 | 0.000 | 0.500 | 0.399 |
| ICT-Eval [H0-3] | 0.204: -0.225 [-0.302, -0.152]* | 0.170: -0.267 [-0.333, -0.203]* | 0.660: -0.044 [-0.083, -0.007] | 0.201: +0.201 [+0.140, +0.261]* | 0.647: +0.147 [+0.109, +0.183]* | 0.126: -0.273 [-0.349, -0.200]* |
| No-trace [H0-3] | 0.148: -0.281 [-0.365, -0.196]* | 0.123: -0.313 [-0.386, -0.238]* | 0.623: -0.082 [-0.127, -0.039]* | 0.158: +0.158 [+0.094, +0.221]* | 0.627: +0.127 [+0.086, +0.165]* | -0.049: -0.448 [-0.517, -0.380]* |
| All-tests [H0-3] | 0.281: -0.148 [-0.197, -0.099]* | 0.234: -0.203 [-0.247, -0.159]* | 0.668: -0.037 [-0.065, -0.009] | 0.038: +0.038 [-0.024, +0.100] | 0.511: +0.011 [-0.026, +0.049] | 0.452: +0.052 [+0.001, +0.103] |
| LEVER [H0-3] | 0.391: -0.038 [-0.090, +0.015] | 0.325: -0.111 [-0.157, -0.065]* | 0.726: +0.021 [-0.004, +0.048] | 0.210: +0.210 [+0.155, +0.266]* | 0.628: +0.128 [+0.096, +0.159]* | 0.307: -0.092 [-0.146, -0.039]* |
| RankEF [H0-3] | 0.210: -0.219 [-0.293, -0.143]* | 0.175: -0.262 [-0.326, -0.195]* | 0.657: -0.047 [-0.085, -0.011] | 0.188: +0.188 [+0.130, +0.245]* | 0.656: +0.156 [+0.123, +0.187]* | -0.131: -0.530 [-0.603, -0.457]* |
| OPENIA [H0-3] | 0.708: +0.279 [+0.223, +0.337]* | 0.589: +0.152 [+0.101, +0.206]* | 0.855: +0.150 [+0.122, +0.177]* | 0.530: +0.530 [+0.474, +0.583]* | 0.830: +0.330 [+0.305, +0.354]* | 0.554: +0.154 [+0.076, +0.231]* |
| CODE-DiTing-7B [H0-3] | 0.762: +0.333 [+0.268, +0.398]* | 0.674: +0.237 [+0.176, +0.298]* | 0.916: +0.211 [+0.186, +0.235]* | 0.619: +0.619 [+0.559, +0.678]* | 0.902: +0.402 [+0.382, +0.422]* | 0.727: +0.328 [+0.248, +0.407]* |
| CODE-DiTing-1.5B [H0-3] | 0.676: +0.247 [+0.177, +0.314]* | 0.594: +0.157 [+0.094, +0.220]* | 0.874: +0.169 [+0.140, +0.196]* | 0.501: +0.501 [+0.438, +0.563]* | 0.863: +0.363 [+0.339, +0.386]* | 0.375: -0.024 [-0.122, +0.069] |
| Vanilla (R1-Distill-32B) [base] [H0-3] | 0.749: +0.320 [+0.259, +0.381]* | 0.733: +0.296 [+0.239, +0.354]* | 0.890: +0.185 [+0.160, +0.210]* | 0.715: +0.715 [+0.657, +0.770]* | 0.876: +0.376 [+0.354, +0.398]* | 0.863: +0.463 [+0.398, +0.527]* |
| Vanilla (R1-Distill-32B) [inputs] [H0-3] | 0.742: +0.313 [+0.253, +0.372]* | 0.733: +0.296 [+0.239, +0.352]* | 0.887: +0.182 [+0.157, +0.206]* | 0.737: +0.737 [+0.682, +0.788]* | 0.868: +0.368 [+0.345, +0.389]* | 0.857: +0.457 [+0.395, +0.518]* |
| Vanilla (R1-Distill-32B) [trace] [H0-3] | 0.738: +0.309 [+0.248, +0.369]* | 0.721: +0.284 [+0.226, +0.342]* | 0.892: +0.187 [+0.164, +0.210]* | 0.703: +0.703 [+0.646, +0.757]* | 0.863: +0.363 [+0.341, +0.384]* | 0.864: +0.465 [+0.405, +0.524]* |
| CodeJudge (R1-Distill-32B) [base] [H0-3] | 0.678: +0.249 [+0.183, +0.316]* | 0.648: +0.211 [+0.149, +0.275]* | 0.860: +0.155 [+0.129, +0.181]* | 0.679: +0.679 [+0.620, +0.735]* | 0.852: +0.352 [+0.328, +0.375]* | 0.823: +0.424 [+0.357, +0.489]* |
| CodeJudge (R1-Distill-32B) [inputs] [H0-3] | 0.729: +0.300 [+0.238, +0.362]* | 0.695: +0.259 [+0.199, +0.318]* | 0.880: +0.175 [+0.150, +0.201]* | 0.704: +0.704 [+0.648, +0.759]* | 0.876: +0.376 [+0.355, +0.398]* | 0.803: +0.404 [+0.336, +0.470]* |
| CodeJudge (R1-Distill-32B) [trace] [H0-3] | 0.689: +0.260 [+0.191, +0.329]* | 0.658: +0.221 [+0.156, +0.287]* | 0.862: +0.157 [+0.130, +0.183]* | 0.680: +0.680 [+0.622, +0.735]* | 0.853: +0.353 [+0.330, +0.376]* | 0.820: +0.421 [+0.357, +0.484]* |
| ICE-Score (R1-Distill-32B) [base] [H0-3] | 0.608: +0.179 [+0.103, +0.254]* | 0.543: +0.107 [+0.037, +0.176]* | 0.834: +0.130 [+0.099, +0.159]* | 0.571: +0.571 [+0.506, +0.635]* | 0.827: +0.327 [+0.300, +0.353]* | 0.715: +0.316 [+0.238, +0.390]* |
| ICE-Score (R1-Distill-32B) [inputs] [H0-3] | 0.610: +0.181 [+0.110, +0.254]* | 0.537: +0.100 [+0.034, +0.167]* | 0.835: +0.130 [+0.098, +0.162]* | 0.549: +0.549 [+0.481, +0.612]* | 0.824: +0.324 [+0.294, +0.351]* | 0.726: +0.326 [+0.248, +0.400]* |
| ICE-Score (R1-Distill-32B) [trace] [H0-3] | 0.603: +0.174 [+0.099, +0.249]* | 0.532: +0.095 [+0.026, +0.164] | 0.831: +0.126 [+0.095, +0.157]* | 0.576: +0.576 [+0.513, +0.637]* | 0.813: +0.313 [+0.284, +0.340]* | 0.730: +0.331 [+0.257, +0.400]* |
| Vanilla (Qwen2.5-Coder-7B) [base] [H0-3] | 0.437: +0.007 [-0.065, +0.079] | 0.443: +0.006 [-0.064, +0.076] | 0.666: -0.039 [-0.063, -0.014]* | 0.327: +0.327 [+0.267, +0.386]* | 0.654: +0.154 [+0.132, +0.177]* | 0.270: -0.130 [-0.201, -0.060]* |
| Vanilla (Qwen2.5-Coder-7B) [inputs] [H0-3] | 0.409: -0.020 [-0.093, +0.053] | 0.422: -0.015 [-0.086, +0.057] | 0.648: -0.057 [-0.081, -0.032]* | 0.310: +0.310 [+0.251, +0.368]* | 0.639: +0.139 [+0.117, +0.161]* | 0.245: -0.154 [-0.225, -0.084]* |
| Vanilla (Qwen2.5-Coder-7B) [trace] [H0-3] | 0.544: +0.115 [+0.055, +0.175]* | 0.527: +0.090 [+0.033, +0.147]* | 0.746: +0.041 [+0.019, +0.063]* | 0.330: +0.330 [+0.268, +0.392]* | 0.660: +0.160 [+0.136, +0.184]* | 0.386: -0.014 [-0.075, +0.047] |
| CodeJudge (Qwen2.5-Coder-7B) [base] [H0-3] | 0.495: +0.066 [-0.011, +0.140] | 0.477: +0.041 [-0.032, +0.112] | 0.738: +0.034 [+0.003, +0.063] | 0.376: +0.376 [+0.306, +0.441]* | 0.723: +0.223 [+0.194, +0.251]* | 0.223: -0.177 [-0.257, -0.098]* |
| CodeJudge (Qwen2.5-Coder-7B) [inputs] [H0-3] | 0.481: +0.052 [-0.022, +0.126] | 0.464: +0.027 [-0.045, +0.098] | 0.724: +0.019 [-0.010, +0.048] | 0.341: +0.341 [+0.271, +0.408]* | 0.702: +0.202 [+0.174, +0.230]* | 0.224: -0.175 [-0.252, -0.099]* |
| CodeJudge (Qwen2.5-Coder-7B) [trace] [H0-3] | 0.569: +0.140 [+0.074, +0.206]* | 0.550: +0.113 [+0.050, +0.177]* | 0.778: +0.073 [+0.046, +0.100]* | 0.395: +0.395 [+0.328, +0.462]* | 0.733: +0.233 [+0.206, +0.261]* | 0.341: -0.058 [-0.133, +0.016] |
| ICE-Score (Qwen2.5-Coder-7B) [base] [H0-3] | 0.573: +0.144 [+0.075, +0.213]* | 0.513: +0.077 [+0.013, +0.141] | 0.781: +0.077 [+0.047, +0.105]* | 0.428: +0.428 [+0.364, +0.488]* | 0.759: +0.259 [+0.231, +0.287]* | 0.335: -0.064 [-0.149, +0.021] |
| ICE-Score (Qwen2.5-Coder-7B) [inputs] [H0-3] | 0.577: +0.148 [+0.078, +0.218]* | 0.518: +0.081 [+0.016, +0.146] | 0.782: +0.077 [+0.048, +0.106]* | 0.434: +0.434 [+0.371, +0.493]* | 0.761: +0.261 [+0.233, +0.287]* | 0.314: -0.085 [-0.168, -0.003] |
| ICE-Score (Qwen2.5-Coder-7B) [trace] [H0-3] | 0.626: +0.197 [+0.139, +0.253]* | 0.552: +0.115 [+0.062, +0.167]* | 0.851: +0.146 [+0.121, +0.170]* | 0.435: +0.435 [+0.374, +0.494]* | 0.794: +0.294 [+0.268, +0.318]* | 0.489: +0.090 [+0.019, +0.159] |
| Vanilla (Llama-3-8B) [base] [H0-3] | 0.301: -0.128 [-0.201, -0.054]* | 0.344: -0.092 [-0.168, -0.016] | 0.597: -0.108 [-0.133, -0.082]* | 0.199: +0.199 [+0.146, +0.251]* | 0.593: +0.093 [+0.070, +0.116]* | 0.062: -0.337 [-0.399, -0.274]* |
| Vanilla (Llama-3-8B) [inputs] [H0-3] | 0.413: -0.016 [-0.085, +0.054] | 0.430: -0.007 [-0.075, +0.062] | 0.653: -0.052 [-0.078, -0.026]* | 0.280: +0.280 [+0.221, +0.339]* | 0.643: +0.143 [+0.117, +0.168]* | 0.093: -0.306 [-0.371, -0.240]* |
| Vanilla (Llama-3-8B) [trace] [H0-3] | 0.558: +0.129 [+0.067, +0.193]* | 0.543: +0.107 [+0.047, +0.168]* | 0.776: +0.072 [+0.045, +0.098]* | 0.373: +0.373 [+0.309, +0.437]* | 0.732: +0.232 [+0.207, +0.257]* | 0.152: -0.247 [-0.316, -0.179]* |
| CodeJudge (Llama-3-8B) [base] [H0-3] | 0.298: -0.131 [-0.210, -0.052]* | 0.313: -0.123 [-0.203, -0.044]* | 0.607: -0.098 [-0.125, -0.071]* | 0.223: +0.223 [+0.161, +0.284]* | 0.618: +0.118 [+0.093, +0.143]* | 0.014: -0.386 [-0.453, -0.319]* |
| CodeJudge (Llama-3-8B) [inputs] [H0-3] | 0.330: -0.099 [-0.177, -0.021] | 0.330: -0.106 [-0.183, -0.029] | 0.632: -0.073 [-0.101, -0.044]* | 0.293: +0.293 [+0.227, +0.356]* | 0.644: +0.144 [+0.117, +0.170]* | 0.053: -0.346 [-0.419, -0.276]* |
| CodeJudge (Llama-3-8B) [trace] [H0-3] | 0.299: -0.131 [-0.214, -0.049]* | 0.288: -0.148 [-0.228, -0.070]* | 0.650: -0.055 [-0.089, -0.023]* | 0.201: +0.201 [+0.125, +0.276]* | 0.623: +0.123 [+0.091, +0.155]* | 0.098: -0.302 [-0.379, -0.226]* |
| ICE-Score (Llama-3-8B) [base] [H0-3] | 0.254: -0.175 [-0.255, -0.093]* | 0.251: -0.186 [-0.264, -0.107]* | 0.617: -0.088 [-0.117, -0.059]* | 0.246: +0.246 [+0.183, +0.308]* | 0.625: +0.125 [+0.098, +0.152]* | 0.095: -0.305 [-0.375, -0.236]* |
| ICE-Score (Llama-3-8B) [inputs] [H0-3] | 0.351: -0.078 [-0.157, +0.002] | 0.339: -0.098 [-0.174, -0.022] | 0.650: -0.054 [-0.084, -0.025]* | 0.319: +0.319 [+0.258, +0.380]* | 0.660: +0.160 [+0.132, +0.187]* | 0.084: -0.316 [-0.384, -0.246]* |
| ICE-Score (Llama-3-8B) [trace] [H0-3] | 0.391: -0.038 [-0.113, +0.036] | 0.343: -0.093 [-0.162, -0.025] | 0.720: +0.016 [-0.017, +0.048] | 0.294: +0.294 [+0.228, +0.360]* | 0.682: +0.182 [+0.148, +0.214]* | 0.148: -0.252 [-0.330, -0.174]* |
| gated ICT-Eval [H0-3 gated] | 0.486: +0.057 [+0.031, +0.081]* | 0.404: -0.033 [-0.053, -0.013]* | 0.793: +0.088 [+0.065, +0.110]* |  |  |  |
| gated No-trace [H0-3 gated] | 0.496: +0.067 [+0.041, +0.092]* | 0.412: -0.024 [-0.045, -0.005]* | 0.782: +0.077 [+0.053, +0.100]* |  |  |  |
| gated Vanilla (R1-Distill-32B) [base] [H0-3 gated] | 0.675: +0.245 [+0.220, +0.272]* | 0.591: +0.154 [+0.133, +0.177]* | 0.928: +0.224 [+0.206, +0.243]* |  |  |  |
| gated CodeJudge (R1-Distill-32B) [base] [H0-3 gated] | 0.661: +0.232 [+0.206, +0.259]* | 0.574: +0.137 [+0.116, +0.159]* | 0.915: +0.210 [+0.193, +0.229]* |  |  |  |
| gated ICE-Score (R1-Distill-32B) [base] [H0-3 gated] | 0.631: +0.202 [+0.174, +0.229]* | 0.538: +0.101 [+0.078, +0.125]* | 0.901: +0.196 [+0.177, +0.216]* |  |  |  |
| gated Vanilla (Qwen2.5-Coder-7B) [base] [H0-3 gated] | 0.567: +0.138 [+0.115, +0.161]* | 0.503: +0.066 [+0.046, +0.087]* | 0.798: +0.093 [+0.079, +0.108]* |  |  |  |
| gated CodeJudge (Qwen2.5-Coder-7B) [base] [H0-3 gated] | 0.596: +0.167 [+0.142, +0.192]* | 0.519: +0.082 [+0.061, +0.104]* | 0.839: +0.134 [+0.115, +0.153]* |  |  |  |
| gated ICE-Score (Qwen2.5-Coder-7B) [base] [H0-3 gated] | 0.609: +0.180 [+0.155, +0.205]* | 0.520: +0.083 [+0.062, +0.106]* | 0.859: +0.155 [+0.136, +0.174]* |  |  |  |
| gated Vanilla (Llama-3-8B) [base] [H0-3 gated] | 0.515: +0.086 [+0.064, +0.107]* | 0.471: +0.034 [+0.015, +0.054]* | 0.760: +0.055 [+0.041, +0.069]* |  |  |  |
| gated CodeJudge (Llama-3-8B) [base] [H0-3 gated] | 0.539: +0.110 [+0.087, +0.134]* | 0.480: +0.044 [+0.023, +0.065]* | 0.775: +0.070 [+0.055, +0.085]* |  |  |  |
| gated ICE-Score (Llama-3-8B) [base] [H0-3 gated] | 0.523: +0.094 [+0.070, +0.118]* | 0.459: +0.022 [+0.001, +0.044]* | 0.779: +0.074 [+0.058, +0.091]* |  |  |  |
| ICT-Eval [k-fold mean] [H0-3 robustness (k-fold mean)] | 0.160: -0.269 [-0.347, -0.193]* | 0.133: -0.304 [-0.372, -0.237]* | 0.622: -0.083 [-0.123, -0.043]* | 0.140: +0.140 [+0.073, +0.205]* | 0.599: +0.099 [+0.057, +0.138]* | 0.239: -0.161 [-0.233, -0.089]* |
| No-trace [k-fold mean] [H0-3 robustness (k-fold mean)] | 0.203: -0.226 [-0.312, -0.141]* | 0.169: -0.268 [-0.343, -0.193]* | 0.646: -0.059 [-0.102, -0.018]* | 0.194: +0.194 [+0.126, +0.260]* | 0.651: +0.151 [+0.111, +0.188]* | -0.041: -0.440 [-0.508, -0.373]* |
| All-tests [k-fold mean] [H0-3 robustness (k-fold mean)] | 0.397: -0.032 [-0.081, +0.016] | 0.330: -0.107 [-0.149, -0.064]* | 0.737: +0.032 [+0.003, +0.060]* | 0.142: +0.142 [+0.074, +0.209]* | 0.601: +0.101 [+0.060, +0.141]* | 0.447: +0.047 [-0.010, +0.106] |
| Exposed-test pass rate [uses expected outputs] [reference] | 0.836: +0.407 [+0.355, +0.461]* | 0.706: +0.270 [+0.221, +0.320]* | 0.984: +0.280 [+0.263, +0.296]* | 0.810: +0.810 [+0.773, +0.845]* | 0.972: +0.472 [+0.461, +0.483]* | 0.982: +0.582 [+0.536, +0.629]* |

Cell = method value: (method - crash) [95% CI]. *_sil: crash detector is constant on non-crashing rows (Somers 0, AUROC 0.5), so the difference is the method's own silent-failure skill above chance. somers_wp = within-problem Somers' D (supplementary; Holm within its own metric family).

### Sensitivity: crash detector without timeouts (a timeout is not counted as a crash; LCB only)

Timeouts make up most LCB crashes (table above), so the crash label partly means 'too slow'. Same bootstrap, own Holm family.

| method | somers | tau | auc_w | somers_wp |
|---|---|---|---|---|
| [ref] Crash detector w/o timeouts [sensitivity] (value) | 0.239 | 0.288 | 0.594 | 0.198 |
| ICT-Eval [H0-3 sensitivity: crash w/o timeouts] | 0.204: -0.034 [-0.108, +0.036] | 0.170: -0.118 [-0.187, -0.052]* | 0.660: +0.066 [+0.030, +0.102]* | 0.126: -0.072 [-0.139, -0.007] |
| No-trace [H0-3 sensitivity: crash w/o timeouts] | 0.148: -0.090 [-0.177, -0.005] | 0.123: -0.164 [-0.245, -0.083]* | 0.623: +0.029 [-0.014, +0.070] | -0.049: -0.247 [-0.308, -0.187]* |
| All-tests [H0-3 sensitivity: crash w/o timeouts] | 0.281: +0.042 [-0.011, +0.096] | 0.234: -0.054 [-0.106, -0.001] | 0.668: +0.074 [+0.045, +0.103]* | 0.452: +0.254 [+0.193, +0.314]* |
| LEVER [H0-3 sensitivity: crash w/o timeouts] | 0.391: +0.152 [+0.101, +0.202]* | 0.325: +0.038 [-0.012, +0.087] | 0.726: +0.132 [+0.106, +0.158]* | 0.307: +0.109 [+0.049, +0.169]* |
| RankEF [H0-3 sensitivity: crash w/o timeouts] | 0.210: -0.029 [-0.105, +0.047] | 0.175: -0.113 [-0.185, -0.040]* | 0.657: +0.063 [+0.028, +0.097]* | -0.131: -0.329 [-0.396, -0.264]* |
| OPENIA [H0-3 sensitivity: crash w/o timeouts] | 0.708: +0.469 [+0.413, +0.524]* | 0.589: +0.301 [+0.243, +0.360]* | 0.855: +0.261 [+0.236, +0.284]* | 0.554: +0.356 [+0.289, +0.421]* |
| CODE-DiTing-7B [H0-3 sensitivity: crash w/o timeouts] | 0.762: +0.523 [+0.453, +0.591]* | 0.674: +0.386 [+0.314, +0.458]* | 0.916: +0.322 [+0.300, +0.342]* | 0.727: +0.529 [+0.462, +0.596]* |
| CODE-DiTing-1.5B [H0-3 sensitivity: crash w/o timeouts] | 0.676: +0.437 [+0.364, +0.506]* | 0.594: +0.306 [+0.235, +0.377]* | 0.874: +0.280 [+0.253, +0.304]* | 0.375: +0.177 [+0.091, +0.261]* |
| Vanilla (R1-Distill-32B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.749: +0.511 [+0.445, +0.573]* | 0.733: +0.446 [+0.377, +0.513]* | 0.890: +0.296 [+0.273, +0.318]* | 0.863: +0.665 [+0.609, +0.719]* |
| Vanilla (R1-Distill-32B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.742: +0.503 [+0.437, +0.567]* | 0.733: +0.445 [+0.375, +0.513]* | 0.887: +0.293 [+0.270, +0.314]* | 0.857: +0.659 [+0.605, +0.710]* |
| Vanilla (R1-Distill-32B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.738: +0.500 [+0.433, +0.565]* | 0.721: +0.433 [+0.363, +0.504]* | 0.892: +0.298 [+0.277, +0.318]* | 0.864: +0.666 [+0.616, +0.716]* |
| CodeJudge (R1-Distill-32B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.678: +0.440 [+0.368, +0.507]* | 0.648: +0.361 [+0.288, +0.433]* | 0.860: +0.266 [+0.243, +0.288]* | 0.823: +0.625 [+0.569, +0.680]* |
| CodeJudge (R1-Distill-32B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.729: +0.490 [+0.423, +0.557]* | 0.695: +0.408 [+0.337, +0.479]* | 0.880: +0.286 [+0.264, +0.308]* | 0.803: +0.605 [+0.548, +0.661]* |
| CodeJudge (R1-Distill-32B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.689: +0.450 [+0.378, +0.519]* | 0.658: +0.370 [+0.295, +0.444]* | 0.862: +0.268 [+0.245, +0.290]* | 0.820: +0.622 [+0.569, +0.674]* |
| ICE-Score (R1-Distill-32B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.608: +0.369 [+0.292, +0.445]* | 0.543: +0.256 [+0.179, +0.332]* | 0.834: +0.240 [+0.213, +0.267]* | 0.715: +0.517 [+0.450, +0.581]* |
| ICE-Score (R1-Distill-32B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.610: +0.372 [+0.300, +0.444]* | 0.537: +0.249 [+0.177, +0.323]* | 0.835: +0.241 [+0.211, +0.269]* | 0.726: +0.527 [+0.461, +0.591]* |
| ICE-Score (R1-Distill-32B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.603: +0.365 [+0.288, +0.439]* | 0.532: +0.244 [+0.167, +0.321]* | 0.831: +0.237 [+0.208, +0.265]* | 0.730: +0.532 [+0.468, +0.593]* |
| Vanilla (Qwen2.5-Coder-7B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.437: +0.198 [+0.124, +0.270]* | 0.443: +0.155 [+0.076, +0.233]* | 0.666: +0.072 [+0.050, +0.094]* | 0.270: +0.072 [+0.008, +0.134] |
| Vanilla (Qwen2.5-Coder-7B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.409: +0.170 [+0.097, +0.244]* | 0.422: +0.134 [+0.055, +0.213]* | 0.648: +0.054 [+0.033, +0.075]* | 0.245: +0.047 [-0.016, +0.109] |
| Vanilla (Qwen2.5-Coder-7B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.544: +0.305 [+0.238, +0.374]* | 0.527: +0.239 [+0.167, +0.312]* | 0.746: +0.152 [+0.130, +0.173]* | 0.386: +0.188 [+0.132, +0.242]* |
| CodeJudge (Qwen2.5-Coder-7B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.495: +0.256 [+0.177, +0.330]* | 0.477: +0.190 [+0.110, +0.267]* | 0.738: +0.144 [+0.117, +0.171]* | 0.223: +0.024 [-0.043, +0.091] |
| CodeJudge (Qwen2.5-Coder-7B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.481: +0.242 [+0.165, +0.318]* | 0.464: +0.176 [+0.096, +0.255]* | 0.724: +0.130 [+0.103, +0.157]* | 0.224: +0.026 [-0.041, +0.091] |
| CodeJudge (Qwen2.5-Coder-7B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.569: +0.330 [+0.258, +0.400]* | 0.550: +0.262 [+0.187, +0.338]* | 0.778: +0.184 [+0.158, +0.209]* | 0.341: +0.143 [+0.079, +0.205]* |
| ICE-Score (Qwen2.5-Coder-7B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.573: +0.335 [+0.262, +0.407]* | 0.513: +0.226 [+0.152, +0.300]* | 0.781: +0.187 [+0.160, +0.214]* | 0.335: +0.137 [+0.062, +0.212]* |
| ICE-Score (Qwen2.5-Coder-7B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.577: +0.338 [+0.264, +0.412]* | 0.518: +0.230 [+0.155, +0.305]* | 0.782: +0.188 [+0.161, +0.214]* | 0.314: +0.116 [+0.041, +0.190]* |
| ICE-Score (Qwen2.5-Coder-7B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.626: +0.387 [+0.319, +0.454]* | 0.552: +0.264 [+0.195, +0.333]* | 0.851: +0.257 [+0.234, +0.279]* | 0.489: +0.291 [+0.225, +0.355]* |
| Vanilla (Llama-3-8B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.301: +0.062 [-0.011, +0.135] | 0.344: +0.057 [-0.024, +0.137] | 0.597: +0.003 [-0.018, +0.025] | 0.062: -0.136 [-0.189, -0.082]* |
| Vanilla (Llama-3-8B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.413: +0.175 [+0.104, +0.244]* | 0.430: +0.142 [+0.067, +0.218]* | 0.653: +0.059 [+0.036, +0.081]* | 0.093: -0.105 [-0.161, -0.048]* |
| Vanilla (Llama-3-8B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.558: +0.319 [+0.249, +0.388]* | 0.543: +0.256 [+0.182, +0.329]* | 0.776: +0.182 [+0.158, +0.206]* | 0.152: -0.046 [-0.104, +0.012] |
| CodeJudge (Llama-3-8B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.298: +0.059 [-0.019, +0.137] | 0.313: +0.026 [-0.060, +0.109] | 0.607: +0.013 [-0.010, +0.036] | 0.014: -0.184 [-0.242, -0.127]* |
| CodeJudge (Llama-3-8B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.330: +0.091 [+0.013, +0.170] | 0.330: +0.043 [-0.040, +0.126] | 0.632: +0.038 [+0.013, +0.063]* | 0.053: -0.145 [-0.208, -0.083]* |
| CodeJudge (Llama-3-8B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.299: +0.060 [-0.025, +0.143] | 0.288: +0.001 [-0.084, +0.086] | 0.650: +0.056 [+0.025, +0.086]* | 0.098: -0.101 [-0.169, -0.032]* |
| ICE-Score (Llama-3-8B) [base] [H0-3 sensitivity: crash w/o timeouts] | 0.254: +0.015 [-0.067, +0.097] | 0.251: -0.037 [-0.123, +0.049] | 0.617: +0.023 [-0.003, +0.049] | 0.095: -0.104 [-0.166, -0.041]* |
| ICE-Score (Llama-3-8B) [inputs] [H0-3 sensitivity: crash w/o timeouts] | 0.351: +0.113 [+0.033, +0.190] | 0.339: +0.051 [-0.031, +0.132] | 0.650: +0.056 [+0.030, +0.082]* | 0.084: -0.114 [-0.176, -0.052]* |
| ICE-Score (Llama-3-8B) [trace] [H0-3 sensitivity: crash w/o timeouts] | 0.391: +0.152 [+0.073, +0.229]* | 0.343: +0.056 [-0.021, +0.132] | 0.720: +0.126 [+0.095, +0.157]* | 0.148: -0.050 [-0.125, +0.024] |

## RQ2 contrasts on LCB: seed-split and k-fold regimes side by side

**Reading: no evidence that traces help on LCB.** The sign of ICT-Eval - No-trace depends on the training regime (seed-split vs the 5-fold models' mean) and varies across single trained models, so the seed-split value is not a finding.

| comparison | metric | regime | a | b | diff [95% CI] | Holm p | 1-sided 95% UB | MDE | SESOI | EQ |
|---|---|---|---|---|---|---|---|---|---|---|
| ICT-Eval - No-trace | somers | seed-split | 0.204 | 0.148 | +0.056 [+0.006, +0.106] | 0.0528 | +0.098 | 0.063 | 0.04 | False |
| ICT-Eval - No-trace | somers | k-fold mean | 0.160 | 0.203 | -0.043 [-0.096, +0.010] | 0.104 | +0.001 | 0.066 | 0.04 | False |
| ICT-Eval - No-trace | auc_w | seed-split | 0.660 | 0.623 | +0.037 [+0.019, +0.055]* | 0.0006 | +0.052 | 0.023 | 0.02 | False |
| ICT-Eval - No-trace | auc_w | k-fold mean | 0.622 | 0.646 | -0.024 [-0.050, +0.001] | 0.0666 | -0.002 | 0.033 | 0.02 | False |
| ICT-Eval - No-trace | somers_sil | seed-split | 0.201 | 0.158 | +0.042 [+0.013, +0.072]* | 0.0174 | +0.067 | 0.037 | 0.04 | False |
| ICT-Eval - No-trace | somers_sil | k-fold mean | 0.140 | 0.194 | -0.054 [-0.092, -0.018]* | 0.0136 | -0.023 | 0.047 | 0.04 | False |
| ICT-Eval - No-trace | auc_sil_w | seed-split | 0.647 | 0.627 | +0.020 [+0.003, +0.037] | 0.0726 | +0.034 | 0.022 | 0.02 | False |
| ICT-Eval - No-trace | auc_sil_w | k-fold mean | 0.599 | 0.651 | -0.053 [-0.078, -0.028]* | < 1e-4 | -0.032 | 0.031 | 0.02 | False |
| ICT-Eval - No-trace | somers_wp | seed-split | 0.126 | -0.049 | +0.175 [+0.112, +0.240]* | < 1e-4 | +0.229 | 0.082 | - | nan |
| ICT-Eval - No-trace | somers_wp | k-fold mean | 0.239 | -0.041 | +0.279 [+0.213, +0.344]* | < 1e-4 | +0.333 | 0.083 | - | nan |
| gated ICT-Eval - gated No-trace | somers | seed-split | 0.486 | 0.496 | -0.010 [-0.025, +0.005] | 0.194 | +0.003 | 0.019 | 0.04 | True |
| gated ICT-Eval - gated No-trace | somers | k-fold mean | 0.468 | 0.508 | -0.040 [-0.057, -0.023]* | < 1e-4 | -0.026 | 0.022 | 0.04 | False |
| gated ICT-Eval - gated No-trace | auc_w | seed-split | 0.793 | 0.782 | +0.011 [+0.001, +0.021] | 0.0564 | +0.020 | 0.013 | 0.02 | True |
| gated ICT-Eval - gated No-trace | auc_w | k-fold mean | 0.764 | 0.795 | -0.031 [-0.047, -0.017]* | < 1e-4 | -0.019 | 0.019 | 0.02 | False |
| gated ICT-Eval - gated No-trace | somers_sil | seed-split | 0.201 | 0.158 | +0.042 [+0.013, +0.072]* | 0.0174 | +0.067 | 0.037 | 0.04 | False |
| gated ICT-Eval - gated No-trace | somers_sil | k-fold mean | 0.140 | 0.194 | -0.054 [-0.092, -0.018]* | 0.0136 | -0.023 | 0.047 | 0.04 | False |
| gated ICT-Eval - gated No-trace | auc_sil_w | seed-split | 0.647 | 0.627 | +0.020 [+0.003, +0.037] | 0.0726 | +0.034 | 0.022 | 0.02 | False |
| gated ICT-Eval - gated No-trace | auc_sil_w | k-fold mean | 0.599 | 0.651 | -0.053 [-0.078, -0.028]* | < 1e-4 | -0.032 | 0.031 | 0.02 | False |
| gated ICT-Eval - gated No-trace | somers_wp | seed-split | 0.397 | 0.371 | +0.026 [-0.017, +0.070] | 0.491 | +0.062 | 0.055 | - | nan |
| gated ICT-Eval - gated No-trace | somers_wp | k-fold mean | 0.447 | 0.345 | +0.102 [+0.053, +0.151]* | < 1e-4 | +0.143 | 0.062 | - | nan |
| All-tests - No-trace | somers | seed-split | 0.281 | 0.148 | +0.133 [+0.053, +0.212]* | 0.0048 | +0.199 | 0.100 | 0.04 | False |
| All-tests - No-trace | somers | k-fold mean | 0.397 | 0.203 | +0.194 [+0.122, +0.267]* | < 1e-4 | +0.255 | 0.092 | 0.04 | False |
| All-tests - No-trace | auc_w | seed-split | 0.668 | 0.623 | +0.045 [+0.004, +0.086] | 0.0564 | +0.079 | 0.052 | 0.02 | False |
| All-tests - No-trace | auc_w | k-fold mean | 0.737 | 0.646 | +0.091 [+0.057, +0.125]* | < 1e-4 | +0.120 | 0.043 | 0.02 | False |
| All-tests - No-trace | somers_sil | seed-split | 0.038 | 0.158 | -0.120 [-0.191, -0.049]* | 0.0064 | -0.059 | 0.091 | 0.04 | False |
| All-tests - No-trace | somers_sil | k-fold mean | 0.142 | 0.194 | -0.052 [-0.109, +0.002] | 0.0624 | -0.006 | 0.070 | 0.04 | False |
| All-tests - No-trace | auc_sil_w | seed-split | 0.511 | 0.627 | -0.115 [-0.159, -0.072]* | < 1e-4 | -0.079 | 0.055 | 0.02 | False |
| All-tests - No-trace | auc_sil_w | k-fold mean | 0.601 | 0.651 | -0.050 [-0.085, -0.017]* | 0.0032 | -0.022 | 0.043 | 0.02 | False |
| All-tests - No-trace | somers_wp | seed-split | 0.452 | -0.049 | +0.501 [+0.427, +0.573]* | < 1e-4 | +0.563 | 0.094 | - | nan |
| All-tests - No-trace | somers_wp | k-fold mean | 0.447 | -0.041 | +0.487 [+0.413, +0.562]* | < 1e-4 | +0.550 | 0.096 | - | nan |
| ICT-Eval - gated No-trace | somers | seed-split | 0.204 | 0.496 | -0.291 [-0.357, -0.228]* | < 1e-4 | -0.238 | 0.082 | 0.04 | False |
| ICT-Eval - gated No-trace | somers | k-fold mean | 0.160 | 0.508 | -0.348 [-0.416, -0.284]* | < 1e-4 | -0.293 | 0.084 | 0.04 | False |
| ICT-Eval - gated No-trace | auc_w | seed-split | 0.660 | 0.782 | -0.121 [-0.145, -0.098]* | < 1e-4 | -0.102 | 0.030 | 0.02 | False |
| ICT-Eval - gated No-trace | auc_w | k-fold mean | 0.622 | 0.795 | -0.174 [-0.202, -0.146]* | < 1e-4 | -0.150 | 0.036 | 0.02 | False |
| ICT-Eval - gated No-trace | somers_sil | seed-split | 0.201 | 0.158 | +0.042 [+0.013, +0.072]* | 0.0174 | +0.067 | 0.037 | 0.04 | False |
| ICT-Eval - gated No-trace | somers_sil | k-fold mean | 0.140 | 0.194 | -0.054 [-0.092, -0.018]* | 0.0136 | -0.023 | 0.047 | 0.04 | False |
| ICT-Eval - gated No-trace | auc_sil_w | seed-split | 0.647 | 0.627 | +0.020 [+0.003, +0.037] | 0.0726 | +0.034 | 0.022 | 0.02 | False |
| ICT-Eval - gated No-trace | auc_sil_w | k-fold mean | 0.599 | 0.651 | -0.053 [-0.078, -0.028]* | < 1e-4 | -0.032 | 0.031 | 0.02 | False |
| ICT-Eval - gated No-trace | somers_wp | seed-split | 0.126 | 0.371 | -0.245 [-0.317, -0.173]* | < 1e-4 | -0.185 | 0.091 | - | nan |
| ICT-Eval - gated No-trace | somers_wp | k-fold mean | 0.239 | 0.345 | -0.106 [-0.177, -0.035]* | 0.008 | -0.047 | 0.090 | - | nan |
| gated ICT-Eval - Crash detector | somers | seed-split | 0.486 | 0.429 | +0.057 [+0.031, +0.081]* | < 1e-4 | +0.078 | 0.032 | 0.04 | False |
| gated ICT-Eval - Crash detector | somers | k-fold mean | 0.468 | 0.429 | +0.039 [+0.014, +0.065]* | 0.0036 | +0.061 | 0.033 | 0.04 | False |
| gated ICT-Eval - Crash detector | auc_w | seed-split | 0.793 | 0.705 | +0.088 [+0.065, +0.110]* | < 1e-4 | +0.106 | 0.028 | 0.02 | False |
| gated ICT-Eval - Crash detector | auc_w | k-fold mean | 0.764 | 0.705 | +0.060 [+0.035, +0.083]* | < 1e-4 | +0.080 | 0.030 | 0.02 | False |
| gated ICT-Eval - Crash detector | somers_sil | seed-split | 0.201 | 0.000 | +0.201 [+0.140, +0.261]* | < 1e-4 | +0.252 | 0.078 | 0.04 | False |
| gated ICT-Eval - Crash detector | somers_sil | k-fold mean | 0.140 | 0.000 | +0.140 [+0.073, +0.205]* | < 1e-4 | +0.194 | 0.084 | 0.04 | False |
| gated ICT-Eval - Crash detector | auc_sil_w | seed-split | 0.647 | 0.500 | +0.147 [+0.109, +0.183]* | < 1e-4 | +0.177 | 0.047 | 0.02 | False |
| gated ICT-Eval - Crash detector | auc_sil_w | k-fold mean | 0.599 | 0.500 | +0.099 [+0.057, +0.138]* | < 1e-4 | +0.132 | 0.051 | 0.02 | False |
| gated ICT-Eval - Crash detector | somers_wp | seed-split | 0.397 | 0.399 | -0.002 [-0.051, +0.047] | 0.921 | +0.040 | 0.063 | - | nan |
| gated ICT-Eval - Crash detector | somers_wp | k-fold mean | 0.447 | 0.399 | +0.048 [-0.007, +0.101] | 0.0874 | +0.093 | 0.069 | - | nan |

Per trained model (point estimates, lcb_regimes.csv; Somers' D on LCB):

| comparison | regime | seed | fold | a | b | diff |
|---|---|---|---|---|---|---|
| ICT-Eval - No-trace | seed-split (1 model per seed) | 42 | - | 0.317 | 0.116 | +0.201 |
| gated ICT-Eval - gated No-trace | seed-split (1 model per seed) | 42 | - | 0.521 | 0.487 | +0.034 |
| ICT-Eval - No-trace | k-fold mean (mean of 5 fold models) | 42 | mean | 0.135 | 0.170 | -0.035 |
| gated ICT-Eval - gated No-trace | k-fold mean (mean of 5 fold models) | 42 | mean | 0.457 | 0.495 | -0.038 |
| ICT-Eval - No-trace | single fold model | 42 | 0 | 0.075 | 0.076 | -0.002 |
| gated ICT-Eval - gated No-trace | single fold model | 42 | 0 | 0.439 | 0.476 | -0.037 |
| ICT-Eval - No-trace | single fold model | 42 | 1 | 0.256 | 0.220 | +0.036 |
| gated ICT-Eval - gated No-trace | single fold model | 42 | 1 | 0.501 | 0.510 | -0.009 |
| ICT-Eval - No-trace | single fold model | 42 | 2 | 0.081 | 0.035 | +0.047 |
| gated ICT-Eval - gated No-trace | single fold model | 42 | 2 | 0.432 | 0.461 | -0.029 |
| ICT-Eval - No-trace | single fold model | 42 | 3 | 0.048 | 0.184 | -0.136 |
| gated ICT-Eval - gated No-trace | single fold model | 42 | 3 | 0.438 | 0.503 | -0.065 |
| ICT-Eval - No-trace | single fold model | 42 | 4 | 0.151 | 0.152 | -0.002 |
| gated ICT-Eval - gated No-trace | single fold model | 42 | 4 | 0.458 | 0.473 | -0.015 |
| ICT-Eval - No-trace | seed-split (1 model per seed) | 43 | - | 0.150 | 0.147 | +0.003 |
| gated ICT-Eval - gated No-trace | seed-split (1 model per seed) | 43 | - | 0.465 | 0.496 | -0.030 |
| ICT-Eval - No-trace | k-fold mean (mean of 5 fold models) | 43 | mean | 0.156 | 0.232 | -0.076 |
| gated ICT-Eval - gated No-trace | k-fold mean (mean of 5 fold models) | 43 | mean | 0.470 | 0.516 | -0.046 |
| ICT-Eval - No-trace | single fold model | 43 | 0 | 0.144 | 0.296 | -0.152 |
| gated ICT-Eval - gated No-trace | single fold model | 43 | 0 | 0.481 | 0.514 | -0.033 |
| ICT-Eval - No-trace | single fold model | 43 | 1 | -0.028 | 0.294 | -0.322 |
| gated ICT-Eval - gated No-trace | single fold model | 43 | 1 | 0.413 | 0.530 | -0.118 |
| ICT-Eval - No-trace | single fold model | 43 | 2 | 0.128 | 0.071 | +0.057 |
| gated ICT-Eval - gated No-trace | single fold model | 43 | 2 | 0.459 | 0.467 | -0.008 |
| ICT-Eval - No-trace | single fold model | 43 | 3 | 0.300 | 0.138 | +0.162 |
| gated ICT-Eval - gated No-trace | single fold model | 43 | 3 | 0.509 | 0.493 | +0.016 |
| ICT-Eval - No-trace | single fold model | 43 | 4 | 0.098 | 0.117 | -0.019 |
| gated ICT-Eval - gated No-trace | single fold model | 43 | 4 | 0.449 | 0.478 | -0.029 |
| ICT-Eval - No-trace | seed-split (1 model per seed) | 44 | - | 0.145 | 0.182 | -0.037 |
| gated ICT-Eval - gated No-trace | seed-split (1 model per seed) | 44 | - | 0.470 | 0.504 | -0.034 |
| ICT-Eval - No-trace | k-fold mean (mean of 5 fold models) | 44 | mean | 0.189 | 0.208 | -0.019 |
| gated ICT-Eval - gated No-trace | k-fold mean (mean of 5 fold models) | 44 | mean | 0.478 | 0.514 | -0.036 |
| ICT-Eval - No-trace | single fold model | 44 | 0 | 0.190 | 0.224 | -0.034 |
| gated ICT-Eval - gated No-trace | single fold model | 44 | 0 | 0.473 | 0.515 | -0.042 |
| ICT-Eval - No-trace | single fold model | 44 | 1 | 0.101 | 0.102 | -0.001 |
| gated ICT-Eval - gated No-trace | single fold model | 44 | 1 | 0.447 | 0.490 | -0.042 |
| ICT-Eval - No-trace | single fold model | 44 | 2 | 0.090 | -0.045 | +0.135 |
| gated ICT-Eval - gated No-trace | single fold model | 44 | 2 | 0.447 | 0.441 | +0.006 |
| ICT-Eval - No-trace | single fold model | 44 | 3 | 0.185 | 0.241 | -0.055 |
| gated ICT-Eval - gated No-trace | single fold model | 44 | 3 | 0.488 | 0.518 | -0.030 |
| ICT-Eval - No-trace | single fold model | 44 | 4 | 0.222 | 0.214 | +0.007 |
| gated ICT-Eval - gated No-trace | single fold model | 44 | 4 | 0.482 | 0.496 | -0.014 |

| comparison | regime | n models | min | max | n > 0 |
|---|---|---|---|---|---|
| ICT-Eval - No-trace | k-fold mean (mean of 5 fold models) | 3 | -0.076 | -0.019 | 0 |
| ICT-Eval - No-trace | seed-split (1 model per seed) | 3 | -0.037 | +0.201 | 2 |
| ICT-Eval - No-trace | single fold model | 15 | -0.322 | +0.162 | 6 |
| gated ICT-Eval - gated No-trace | k-fold mean (mean of 5 fold models) | 3 | -0.046 | -0.036 | 0 |
| gated ICT-Eval - gated No-trace | seed-split (1 model per seed) | 3 | -0.034 | +0.034 | 1 |
| gated ICT-Eval - gated No-trace | single fold model | 15 | -0.118 | +0.016 | 2 |

## Transfer gap (LCB value - in-distribution value; ID somers = stratified pooled-within Somers' D)

### vs TEST (same seed-split models on both sides)

Shown: learned methods, CODE-DiTing, the best judge by OOF pooled-within Somers' D (Vanilla (R1-Distill-32B) [trace]; chosen without LCB), gated variants, crash detector, exposed-test reference. All 27 judges: rq3_long.csv.

| method | metric | LCB | ID | gap [95% CI] | (m - crash) LCB | (m - crash) ID | change [95% CI] |
|---|---|---|---|---|---|---|---|
| ICT-Eval | somers | 0.204 | 0.432 | -0.228 [-0.370, -0.078] | -0.225 | +0.104 | -0.328 [-0.458, -0.193] |
| ICT-Eval | auc_w | 0.660 | 0.740 | -0.080 [-0.144, -0.019] | -0.044 | +0.081 | -0.125 [-0.194, -0.057] |
| ICT-Eval | somers_sil | 0.201 | 0.316 | -0.116 [-0.268, +0.043] | +0.201 | +0.316 | -0.116 [-0.268, +0.043] |
| ICT-Eval | auc_sil_w | 0.647 | 0.668 | -0.021 [-0.093, +0.051] | +0.147 | +0.168 | -0.021 [-0.093, +0.051] |
| No-trace | somers | 0.148 | 0.397 | -0.249 [-0.399, -0.095] | -0.281 | +0.069 | -0.349 [-0.530, -0.164] |
| No-trace | auc_w | 0.623 | 0.690 | -0.067 [-0.144, +0.009] | -0.082 | +0.030 | -0.112 [-0.205, -0.020] |
| No-trace | somers_sil | 0.158 | 0.376 | -0.218 [-0.370, -0.058] | +0.158 | +0.376 | -0.218 [-0.370, -0.058] |
| No-trace | auc_sil_w | 0.627 | 0.705 | -0.078 [-0.158, +0.003] | +0.127 | +0.205 | -0.078 [-0.158, +0.003] |
| All-tests | somers | 0.281 | 0.498 | -0.217 [-0.336, -0.088] | -0.148 | +0.170 | -0.317 [-0.426, -0.211] |
| All-tests | auc_w | 0.668 | 0.772 | -0.104 [-0.161, -0.049] | -0.037 | +0.112 | -0.149 [-0.201, -0.099] |
| All-tests | somers_sil | 0.038 | 0.364 | -0.326 [-0.462, -0.188] | +0.038 | +0.364 | -0.326 [-0.462, -0.188] |
| All-tests | auc_sil_w | 0.511 | 0.675 | -0.164 [-0.235, -0.095] | +0.011 | +0.175 | -0.164 [-0.235, -0.095] |
| LEVER | somers | 0.391 | 0.405 | -0.014 [-0.154, +0.135] | -0.038 | +0.076 | -0.115 [-0.245, +0.020] |
| LEVER | auc_w | 0.726 | 0.755 | -0.029 [-0.087, +0.031] | +0.021 | +0.095 | -0.073 [-0.131, -0.016] |
| LEVER | somers_sil | 0.210 | 0.296 | -0.087 [-0.228, +0.060] | +0.210 | +0.296 | -0.087 [-0.228, +0.060] |
| LEVER | auc_sil_w | 0.628 | 0.659 | -0.031 [-0.105, +0.046] | +0.128 | +0.159 | -0.031 [-0.105, +0.046] |
| RankEF | somers | 0.210 | 0.363 | -0.153 [-0.284, -0.016] | -0.219 | +0.035 | -0.254 [-0.421, -0.085] |
| RankEF | auc_w | 0.657 | 0.680 | -0.023 [-0.089, +0.044] | -0.047 | +0.020 | -0.068 [-0.146, +0.012] |
| RankEF | somers_sil | 0.188 | 0.321 | -0.133 [-0.272, +0.012] | +0.188 | +0.321 | -0.133 [-0.272, +0.012] |
| RankEF | auc_sil_w | 0.656 | 0.674 | -0.018 [-0.093, +0.057] | +0.156 | +0.174 | -0.018 [-0.093, +0.057] |
| OPENIA | somers | 0.708 | 0.419 | +0.289 [+0.158, +0.429] | +0.279 | +0.091 | +0.188 [+0.022, +0.361] |
| OPENIA | auc_w | 0.855 | 0.692 | +0.162 [+0.102, +0.225] | +0.150 | +0.032 | +0.118 [+0.044, +0.193] |
| OPENIA | somers_sil | 0.530 | 0.409 | +0.120 [-0.021, +0.272] | +0.530 | +0.409 | +0.120 [-0.021, +0.272] |
| OPENIA | auc_sil_w | 0.830 | 0.702 | +0.128 [+0.065, +0.192] | +0.330 | +0.202 | +0.128 [+0.065, +0.192] |
| CODE-DiTing-7B | somers | 0.762 | 0.437 | +0.325 [+0.193, +0.468] | +0.333 | +0.108 | +0.225 [+0.063, +0.389] |
| CODE-DiTing-7B | auc_w | 0.916 | 0.702 | +0.214 [+0.157, +0.272] | +0.211 | +0.043 | +0.169 [+0.100, +0.241] |
| CODE-DiTing-7B | somers_sil | 0.619 | 0.444 | +0.175 [+0.023, +0.337] | +0.619 | +0.444 | +0.175 [+0.023, +0.337] |
| CODE-DiTing-7B | auc_sil_w | 0.902 | 0.708 | +0.194 [+0.126, +0.261] | +0.402 | +0.208 | +0.194 [+0.126, +0.261] |
| CODE-DiTing-1.5B | somers | 0.676 | 0.410 | +0.265 [+0.126, +0.409] | +0.247 | +0.082 | +0.165 [-0.002, +0.333] |
| CODE-DiTing-1.5B | auc_w | 0.874 | 0.691 | +0.183 [+0.117, +0.250] | +0.169 | +0.031 | +0.138 [+0.055, +0.226] |
| CODE-DiTing-1.5B | somers_sil | 0.501 | 0.351 | +0.150 [-0.011, +0.314] | +0.501 | +0.351 | +0.150 [-0.011, +0.314] |
| CODE-DiTing-1.5B | auc_sil_w | 0.863 | 0.714 | +0.149 [+0.083, +0.216] | +0.363 | +0.214 | +0.149 [+0.083, +0.216] |
| Vanilla (R1-Distill-32B) [trace] | somers | 0.738 | 0.380 | +0.359 [+0.221, +0.508] | +0.309 | +0.051 | +0.258 [+0.116, +0.403] |
| Vanilla (R1-Distill-32B) [trace] | auc_w | 0.892 | 0.670 | +0.222 [+0.176, +0.266] | +0.187 | +0.010 | +0.177 [+0.125, +0.231] |
| Vanilla (R1-Distill-32B) [trace] | somers_sil | 0.703 | 0.323 | +0.379 [+0.229, +0.537] | +0.703 | +0.323 | +0.379 [+0.229, +0.537] |
| Vanilla (R1-Distill-32B) [trace] | auc_sil_w | 0.863 | 0.637 | +0.225 [+0.175, +0.273] | +0.363 | +0.137 | +0.225 [+0.175, +0.273] |
| gated ICT-Eval | somers | 0.486 | 0.465 | +0.020 [-0.114, +0.166] | +0.057 | +0.137 | -0.080 [-0.158, -0.005] |
| gated ICT-Eval | auc_w | 0.793 | 0.763 | +0.029 [-0.025, +0.082] | +0.088 | +0.103 | -0.015 [-0.068, +0.034] |
| gated ICT-Eval | somers_sil | 0.201 | 0.316 | -0.116 [-0.268, +0.043] | +0.201 | +0.316 | -0.116 [-0.268, +0.043] |
| gated ICT-Eval | auc_sil_w | 0.647 | 0.668 | -0.021 [-0.093, +0.051] | +0.147 | +0.168 | -0.021 [-0.093, +0.051] |
| gated No-trace | somers | 0.496 | 0.499 | -0.003 [-0.132, +0.139] | +0.067 | +0.171 | -0.104 [-0.179, -0.029] |
| gated No-trace | auc_w | 0.782 | 0.793 | -0.012 [-0.069, +0.045] | +0.077 | +0.133 | -0.056 [-0.113, -0.003] |
| gated No-trace | somers_sil | 0.158 | 0.376 | -0.218 [-0.370, -0.058] | +0.158 | +0.376 | -0.218 [-0.370, -0.058] |
| gated No-trace | auc_sil_w | 0.627 | 0.705 | -0.078 [-0.158, +0.003] | +0.127 | +0.205 | -0.078 [-0.158, +0.003] |
| Crash detector | somers | 0.429 | 0.328 | +0.101 [-0.021, +0.223] | +0.000 | +0.000 | +0.000 [+0.000, +0.000] |
| Crash detector | auc_w | 0.705 | 0.660 | +0.045 [+0.002, +0.084] | +0.000 | +0.000 | +0.000 [+0.000, +0.000] |
| Crash detector | somers_sil | 0.000 | 0.000 | +0.000 [+0.000, +0.000] | +0.000 | +0.000 | +0.000 [+0.000, +0.000] |
| Crash detector | auc_sil_w | 0.500 | 0.500 | +0.000 [+0.000, +0.000] | +0.000 | +0.000 | +0.000 [+0.000, +0.000] |
| Exposed-test pass rate [uses expected outputs] | somers | 0.836 | 0.761 | +0.075 [-0.010, +0.171] | +0.407 | +0.433 | -0.026 [-0.143, +0.092] |
| Exposed-test pass rate [uses expected outputs] | auc_w | 0.984 | 0.925 | +0.059 [+0.029, +0.090] | +0.280 | +0.266 | +0.014 [-0.030, +0.057] |
| Exposed-test pass rate [uses expected outputs] | somers_sil | 0.810 | 0.688 | +0.122 [+0.020, +0.231] | +0.810 | +0.688 | +0.122 [+0.020, +0.231] |
| Exposed-test pass rate [uses expected outputs] | auc_sil_w | 0.972 | 0.891 | +0.082 [+0.037, +0.128] | +0.472 | +0.391 | +0.082 [+0.037, +0.128] |

### vs OOF (learned: LCB [k-fold mean] of the same 5 fold models vs their OOF scores)

Shown: learned methods, CODE-DiTing, the best judge by OOF pooled-within Somers' D (Vanilla (R1-Distill-32B) [trace]; chosen without LCB), gated variants, crash detector, exposed-test reference. All 27 judges: rq3_long.csv.

| method | metric | LCB | ID | gap [95% CI] | (m - crash) LCB | (m - crash) ID | change [95% CI] |
|---|---|---|---|---|---|---|---|
| ICT-Eval | somers | 0.160 | 0.353 | -0.193 [-0.274, -0.115] | -0.269 | -0.019 | -0.250 [-0.339, -0.165] |
| ICT-Eval | auc_w | 0.622 | 0.701 | -0.079 [-0.120, -0.038] | -0.083 | +0.033 | -0.116 [-0.160, -0.073] |
| ICT-Eval | somers_sil | 0.140 | 0.186 | -0.046 [-0.125, +0.031] | +0.140 | +0.186 | -0.046 [-0.125, +0.031] |
| ICT-Eval | auc_sil_w | 0.599 | 0.609 | -0.011 [-0.057, +0.035] | +0.099 | +0.109 | -0.011 [-0.057, +0.035] |
| No-trace | somers | 0.203 | 0.212 | -0.009 [-0.091, +0.071] | -0.226 | -0.160 | -0.066 [-0.163, +0.032] |
| No-trace | auc_w | 0.646 | 0.607 | +0.039 [-0.004, +0.081] | -0.059 | -0.061 | +0.003 [-0.046, +0.050] |
| No-trace | somers_sil | 0.194 | 0.182 | +0.012 [-0.066, +0.090] | +0.194 | +0.182 | +0.012 [-0.066, +0.090] |
| No-trace | auc_sil_w | 0.651 | 0.593 | +0.058 [+0.013, +0.102] | +0.151 | +0.093 | +0.058 [+0.013, +0.102] |
| All-tests | somers | 0.397 | 0.375 | +0.022 [-0.053, +0.096] | -0.032 | +0.002 | -0.035 [-0.097, +0.027] |
| All-tests | auc_w | 0.737 | 0.711 | +0.026 [-0.009, +0.060] | +0.032 | +0.043 | -0.011 [-0.044, +0.021] |
| All-tests | somers_sil | 0.142 | 0.204 | -0.063 [-0.142, +0.015] | +0.142 | +0.204 | -0.063 [-0.142, +0.015] |
| All-tests | auc_sil_w | 0.601 | 0.601 | -0.000 [-0.045, +0.045] | +0.101 | +0.101 | -0.000 [-0.045, +0.045] |
| CODE-DiTing-7B | somers | 0.762 | 0.350 | +0.412 [+0.349, +0.477] | +0.333 | -0.022 | +0.355 [+0.273, +0.439] |
| CODE-DiTing-7B | auc_w | 0.916 | 0.712 | +0.204 [+0.179, +0.229] | +0.211 | +0.044 | +0.167 [+0.135, +0.200] |
| CODE-DiTing-7B | somers_sil | 0.619 | 0.326 | +0.293 [+0.218, +0.370] | +0.619 | +0.326 | +0.293 [+0.218, +0.370] |
| CODE-DiTing-7B | auc_sil_w | 0.902 | 0.711 | +0.191 [+0.162, +0.220] | +0.402 | +0.211 | +0.191 [+0.162, +0.220] |
| CODE-DiTing-1.5B | somers | 0.676 | 0.312 | +0.363 [+0.295, +0.430] | +0.247 | -0.060 | +0.306 [+0.221, +0.393] |
| CODE-DiTing-1.5B | auc_w | 0.874 | 0.696 | +0.178 [+0.148, +0.207] | +0.169 | +0.028 | +0.141 [+0.105, +0.177] |
| CODE-DiTing-1.5B | somers_sil | 0.501 | 0.285 | +0.216 [+0.138, +0.294] | +0.501 | +0.285 | +0.216 [+0.138, +0.294] |
| CODE-DiTing-1.5B | auc_sil_w | 0.863 | 0.694 | +0.169 [+0.137, +0.200] | +0.363 | +0.194 | +0.169 [+0.137, +0.200] |
| Vanilla (R1-Distill-32B) [trace] | somers | 0.738 | 0.457 | +0.282 [+0.220, +0.342] | +0.309 | +0.084 | +0.225 [+0.151, +0.299] |
| Vanilla (R1-Distill-32B) [trace] | auc_w | 0.892 | 0.718 | +0.174 [+0.152, +0.197] | +0.187 | +0.050 | +0.138 [+0.109, +0.166] |
| Vanilla (R1-Distill-32B) [trace] | somers_sil | 0.703 | 0.332 | +0.371 [+0.297, +0.443] | +0.703 | +0.332 | +0.371 [+0.297, +0.443] |
| Vanilla (R1-Distill-32B) [trace] | auc_sil_w | 0.863 | 0.668 | +0.194 [+0.168, +0.220] | +0.363 | +0.168 | +0.194 [+0.168, +0.220] |
| gated ICT-Eval | somers | 0.468 | 0.454 | +0.014 [-0.056, +0.084] | +0.039 | +0.082 | -0.043 [-0.075, -0.010] |
| gated ICT-Eval | auc_w | 0.764 | 0.740 | +0.024 [-0.009, +0.057] | +0.060 | +0.072 | -0.013 [-0.041, +0.015] |
| gated ICT-Eval | somers_sil | 0.140 | 0.186 | -0.046 [-0.125, +0.031] | +0.140 | +0.186 | -0.046 [-0.125, +0.031] |
| gated ICT-Eval | auc_sil_w | 0.599 | 0.609 | -0.011 [-0.057, +0.035] | +0.099 | +0.109 | -0.011 [-0.057, +0.035] |
| gated No-trace | somers | 0.508 | 0.449 | +0.059 [-0.009, +0.129] | +0.079 | +0.077 | +0.003 [-0.030, +0.035] |
| gated No-trace | auc_w | 0.795 | 0.729 | +0.066 [+0.035, +0.098] | +0.091 | +0.061 | +0.029 [+0.001, +0.057] |
| gated No-trace | somers_sil | 0.194 | 0.182 | +0.012 [-0.066, +0.090] | +0.194 | +0.182 | +0.012 [-0.066, +0.090] |
| gated No-trace | auc_sil_w | 0.651 | 0.593 | +0.058 [+0.013, +0.102] | +0.151 | +0.093 | +0.058 [+0.013, +0.102] |
| Crash detector | somers | 0.429 | 0.372 | +0.057 [-0.005, +0.119] | +0.000 | +0.000 | +0.000 [+0.000, +0.000] |
| Crash detector | auc_w | 0.705 | 0.668 | +0.037 [+0.016, +0.058] | +0.000 | +0.000 | +0.000 [+0.000, +0.000] |
| Crash detector | somers_sil | 0.000 | 0.000 | +0.000 [+0.000, +0.000] | +0.000 | +0.000 | +0.000 [+0.000, +0.000] |
| Crash detector | auc_sil_w | 0.500 | 0.500 | +0.000 [+0.000, +0.000] | +0.000 | +0.000 | +0.000 [+0.000, +0.000] |
| Exposed-test pass rate [uses expected outputs] | somers | 0.836 | 0.740 | +0.096 [+0.050, +0.141] | +0.407 | +0.368 | +0.039 [-0.023, +0.101] |
| Exposed-test pass rate [uses expected outputs] | auc_w | 0.984 | 0.926 | +0.059 [+0.047, +0.070] | +0.280 | +0.258 | +0.022 [+0.001, +0.043] |
| Exposed-test pass rate [uses expected outputs] | somers_sil | 0.810 | 0.659 | +0.150 [+0.101, +0.198] | +0.810 | +0.659 | +0.150 [+0.101, +0.198] |
| Exposed-test pass rate [uses expected outputs] | auc_sil_w | 0.972 | 0.889 | +0.084 [+0.066, +0.101] | +0.472 | +0.389 | +0.084 [+0.066, +0.101] |

## Cost (descriptive; see README for what each number measures)

### ICT-Eval end-to-end inference (rq3_timing, full_20261123_1143)

Seconds. 'per solution' = one generated solution; 'per problem (3 solutions)' = sum over the 3 generators' solutions of a problem. CI = percentile bootstrap 95% CI of the mean. Pooled 'ALL' rows of summary.csv are an unweighted pooled sample (HumanEvalPlus 51, MBPP 102, BigCodeBench 102, LiveCodeBench 102 rows) and are only in cost.csv, labelled as such.

| benchmark | unit | component | n | mean | median | p90 | 95% CI of the mean |
|---|---|---|---|---|---|---|---|
| HumanEvalPlus | s per solution | t_trace | 51 | 0.024 | 0.022 | 0.037 | [0.022, 0.028] |
| HumanEvalPlus | s per solution | t_e2e_bs1 | 51 | 0.039 | 0.037 | 0.051 | [0.036, 0.042] |
| HumanEvalPlus | s per solution | t_e2e_batched | 51 | 0.032 | 0.029 | 0.044 | [0.029, 0.035] |
| HumanEvalPlus | s per solution | t_model_bs1 | 51 | 0.014 | 0.014 | 0.015 | [0.014, 0.015] |
| HumanEvalPlus | s per solution | t_model_batched | 51 | 0.007 | 0.007 | 0.007 | [0.007, 0.007] |
| HumanEvalPlus | s per problem (3 solutions) | t_trace | 17 | 0.073 | 0.065 | 0.113 | [0.063, 0.085] |
| HumanEvalPlus | s per problem (3 solutions) | t_e2e_bs1 | 17 | 0.117 | 0.110 | 0.156 | [0.106, 0.129] |
| HumanEvalPlus | s per problem (3 solutions) | t_e2e_batched | 17 | 0.096 | 0.088 | 0.135 | [0.085, 0.108] |
| HumanEvalPlus | s per problem (3 solutions) | t_model_bs1 | 17 | 0.043 | 0.043 | 0.045 | [0.043, 0.044] |
| HumanEvalPlus | s per problem (3 solutions) | t_model_batched | 17 | 0.022 | 0.022 | 0.022 | [0.022, 0.022] |
| MBPP | s per solution | t_trace | 102 | 0.022 | 0.019 | 0.031 | [0.020, 0.026] |
| MBPP | s per solution | t_e2e_bs1 | 102 | 0.036 | 0.033 | 0.045 | [0.034, 0.040] |
| MBPP | s per solution | t_e2e_batched | 102 | 0.030 | 0.026 | 0.039 | [0.027, 0.033] |
| MBPP | s per solution | t_model_bs1 | 102 | 0.014 | 0.014 | 0.014 | [0.014, 0.014] |
| MBPP | s per solution | t_model_batched | 102 | 0.008 | 0.008 | 0.008 | [0.008, 0.008] |
| MBPP | s per problem (3 solutions) | t_trace | 34 | 0.067 | 0.057 | 0.109 | [0.055, 0.081] |
| MBPP | s per problem (3 solutions) | t_e2e_bs1 | 34 | 0.109 | 0.099 | 0.151 | [0.097, 0.123] |
| MBPP | s per problem (3 solutions) | t_e2e_batched | 34 | 0.090 | 0.079 | 0.132 | [0.078, 0.103] |
| MBPP | s per problem (3 solutions) | t_model_bs1 | 34 | 0.042 | 0.042 | 0.043 | [0.042, 0.042] |
| MBPP | s per problem (3 solutions) | t_model_batched | 34 | 0.023 | 0.023 | 0.023 | [0.023, 0.023] |
| BigCodeBench | s per solution | t_trace | 102 | 0.604 | 0.242 | 1.364 | [0.476, 0.749] |
| BigCodeBench | s per solution | t_e2e_bs1 | 102 | 0.619 | 0.257 | 1.378 | [0.489, 0.760] |
| BigCodeBench | s per solution | t_e2e_batched | 102 | 0.612 | 0.250 | 1.372 | [0.485, 0.756] |
| BigCodeBench | s per solution | t_model_bs1 | 102 | 0.015 | 0.014 | 0.015 | [0.014, 0.015] |
| BigCodeBench | s per solution | t_model_batched | 102 | 0.008 | 0.008 | 0.008 | [0.008, 0.008] |
| BigCodeBench | s per problem (3 solutions) | t_trace | 34 | 1.813 | 0.801 | 4.083 | [1.177, 2.553] |
| BigCodeBench | s per problem (3 solutions) | t_e2e_bs1 | 34 | 1.857 | 0.844 | 4.127 | [1.195, 2.631] |
| BigCodeBench | s per problem (3 solutions) | t_e2e_batched | 34 | 1.836 | 0.824 | 4.106 | [1.207, 2.584] |
| BigCodeBench | s per problem (3 solutions) | t_model_bs1 | 34 | 0.044 | 0.043 | 0.045 | [0.043, 0.044] |
| BigCodeBench | s per problem (3 solutions) | t_model_batched | 34 | 0.023 | 0.023 | 0.023 | [0.023, 0.023] |
| LiveCodeBench | s per solution | t_trace | 102 | 11.553 | 0.471 | 41.548 | [7.164, 16.774] |
| LiveCodeBench | s per solution | t_e2e_bs1 | 102 | 11.568 | 0.486 | 41.563 | [7.107, 16.938] |
| LiveCodeBench | s per solution | t_e2e_batched | 102 | 11.561 | 0.479 | 41.556 | [7.021, 16.857] |
| LiveCodeBench | s per solution | t_model_bs1 | 102 | 0.015 | 0.014 | 0.015 | [0.015, 0.015] |
| LiveCodeBench | s per solution | t_model_batched | 102 | 0.008 | 0.008 | 0.008 | [0.008, 0.008] |
| LiveCodeBench | s per problem (3 solutions) | t_trace | 34 | 34.659 | 6.393 | 105.708 | [19.451, 52.466] |
| LiveCodeBench | s per problem (3 solutions) | t_e2e_bs1 | 34 | 34.703 | 6.437 | 105.752 | [18.177, 53.663] |
| LiveCodeBench | s per problem (3 solutions) | t_e2e_batched | 34 | 34.683 | 6.417 | 105.732 | [19.621, 53.520] |
| LiveCodeBench | s per problem (3 solutions) | t_model_bs1 | 34 | 0.044 | 0.044 | 0.045 | [0.044, 0.044] |
| LiveCodeBench | s per problem (3 solutions) | t_model_batched | 34 | 0.024 | 0.023 | 0.027 | [0.023, 0.024] |

LiveCodeBench trace time is dominated by timeouts: 21 of 102 timed LCB rows hit the trace collector's per-test timeout (10 s per test; the labels use 8 s per test) on 99 test runs in total (max 11 per row); these rows account for 90.7% of the summed LCB trace time (84.0% is time spent waiting for the timeouts themselves). Without them, LCB t_trace per solution: mean 1.356 s, median 0.282 s, p90 3.544 s (all rows: mean 11.553 s, median 0.471 s). 20 of the 21 timed-out rows are crashed rows in the data.

CODE-DiTing-7B: 2 row(s) refused by vLLM as prompt too long (LiveCodeBench|DeepSeek|LCB/abc397_g|0 19688 prompt tokens; LiveCodeBench|DeepSeek|LCB/arc188_c|0 19825 prompt tokens; max_model_len 16384); counted as 0 generated tokens in the token means and scored 0.5.

CODE-DiTing-1.5B: 2 row(s) refused by vLLM as prompt too long (LiveCodeBench|DeepSeek|LCB/abc397_g|0 19688 prompt tokens; LiveCodeBench|DeepSeek|LCB/arc188_c|0 19825 prompt tokens; max_model_len 16384); counted as 0 generated tokens in the token means and scored 0.5.

### Other cost quantities (LiveCodeBench and benchmark-independent rows)

| method | component | benchmark | quantity | value | unit | status |
|---|---|---|---|---|---|---|
| Vanilla (R1-Distill-32B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) | 3381 | tokens | measured |
| Vanilla (R1-Distill-32B) [trace] | inference | LiveCodeBench | input tokens per solution (median) | 3560 | tokens | measured |
| Vanilla (R1-Distill-32B) [trace] | inference | all | LLM calls per solution | 1.000 | calls | design |
| Vanilla (R1-Distill-32B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 8192 | tokens | upper bound (cap, not measured) |
| Vanilla (R1-Distill-32B) [trace] | inference | all | latency per solution |  | s | not separable |
| Vanilla (R1-Distill-32B) [trace] | inference | all | API cost | 0.000 | USD | design |
| CodeJudge (R1-Distill-32B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) [CodeJudge: step 1 only] | 3431 | tokens | measured |
| CodeJudge (R1-Distill-32B) [trace] | inference | LiveCodeBench | input tokens per solution (median) [CodeJudge: step 1 only] | 3611 | tokens | measured |
| CodeJudge (R1-Distill-32B) [trace] | inference | all | LLM calls per solution | 2.000 | calls | design |
| CodeJudge (R1-Distill-32B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 16384 | tokens | upper bound (cap, not measured) |
| CodeJudge (R1-Distill-32B) [trace] | inference | all | latency per solution |  | s | not separable |
| CodeJudge (R1-Distill-32B) [trace] | inference | all | API cost | 0.000 | USD | design |
| ICE-Score (R1-Distill-32B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) | 3370 | tokens | measured |
| ICE-Score (R1-Distill-32B) [trace] | inference | LiveCodeBench | input tokens per solution (median) | 3550 | tokens | measured |
| ICE-Score (R1-Distill-32B) [trace] | inference | all | LLM calls per solution | 1.000 | calls | design |
| ICE-Score (R1-Distill-32B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 8192 | tokens | upper bound (cap, not measured) |
| ICE-Score (R1-Distill-32B) [trace] | inference | all | latency per solution |  | s | not separable |
| ICE-Score (R1-Distill-32B) [trace] | inference | all | API cost | 0.000 | USD | design |
| Vanilla (Qwen2.5-Coder-7B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) | 3405 | tokens | measured |
| Vanilla (Qwen2.5-Coder-7B) [trace] | inference | LiveCodeBench | input tokens per solution (median) | 3584 | tokens | measured |
| Vanilla (Qwen2.5-Coder-7B) [trace] | inference | all | LLM calls per solution | 1.000 | calls | design |
| Vanilla (Qwen2.5-Coder-7B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 8.000 | tokens | upper bound (cap, not measured) |
| Vanilla (Qwen2.5-Coder-7B) [trace] | inference | all | latency per solution |  | s | not separable |
| Vanilla (Qwen2.5-Coder-7B) [trace] | inference | all | API cost | 0.000 | USD | design |
| CodeJudge (Qwen2.5-Coder-7B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) [CodeJudge: step 1 only] | 3455 | tokens | measured |
| CodeJudge (Qwen2.5-Coder-7B) [trace] | inference | LiveCodeBench | input tokens per solution (median) [CodeJudge: step 1 only] | 3635 | tokens | measured |
| CodeJudge (Qwen2.5-Coder-7B) [trace] | inference | all | LLM calls per solution | 2.000 | calls | design |
| CodeJudge (Qwen2.5-Coder-7B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 1088 | tokens | upper bound (cap, not measured) |
| CodeJudge (Qwen2.5-Coder-7B) [trace] | inference | all | latency per solution |  | s | not separable |
| CodeJudge (Qwen2.5-Coder-7B) [trace] | inference | all | API cost | 0.000 | USD | design |
| ICE-Score (Qwen2.5-Coder-7B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) | 3394 | tokens | measured |
| ICE-Score (Qwen2.5-Coder-7B) [trace] | inference | LiveCodeBench | input tokens per solution (median) | 3574 | tokens | measured |
| ICE-Score (Qwen2.5-Coder-7B) [trace] | inference | all | LLM calls per solution | 1.000 | calls | design |
| ICE-Score (Qwen2.5-Coder-7B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 8.000 | tokens | upper bound (cap, not measured) |
| ICE-Score (Qwen2.5-Coder-7B) [trace] | inference | all | latency per solution |  | s | not separable |
| ICE-Score (Qwen2.5-Coder-7B) [trace] | inference | all | API cost | 0.000 | USD | design |
| Vanilla (Llama-3-8B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) | 2991 | tokens | measured |
| Vanilla (Llama-3-8B) [trace] | inference | LiveCodeBench | input tokens per solution (median) | 3198 | tokens | measured |
| Vanilla (Llama-3-8B) [trace] | inference | all | LLM calls per solution | 1.000 | calls | design |
| Vanilla (Llama-3-8B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 8.000 | tokens | upper bound (cap, not measured) |
| Vanilla (Llama-3-8B) [trace] | inference | all | latency per solution |  | s | not separable |
| Vanilla (Llama-3-8B) [trace] | inference | all | API cost | 0.000 | USD | design |
| CodeJudge (Llama-3-8B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) [CodeJudge: step 1 only] | 3041 | tokens | measured |
| CodeJudge (Llama-3-8B) [trace] | inference | LiveCodeBench | input tokens per solution (median) [CodeJudge: step 1 only] | 3248 | tokens | measured |
| CodeJudge (Llama-3-8B) [trace] | inference | all | LLM calls per solution | 2.000 | calls | design |
| CodeJudge (Llama-3-8B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 1088 | tokens | upper bound (cap, not measured) |
| CodeJudge (Llama-3-8B) [trace] | inference | all | latency per solution |  | s | not separable |
| CodeJudge (Llama-3-8B) [trace] | inference | all | API cost | 0.000 | USD | design |
| ICE-Score (Llama-3-8B) [trace] | inference | LiveCodeBench | input tokens per solution (mean) | 2980 | tokens | measured |
| ICE-Score (Llama-3-8B) [trace] | inference | LiveCodeBench | input tokens per solution (median) | 3187 | tokens | measured |
| ICE-Score (Llama-3-8B) [trace] | inference | all | LLM calls per solution | 1.000 | calls | design |
| ICE-Score (Llama-3-8B) [trace] | inference | all | output tokens per solution (UPPER BOUND) | 8.000 | tokens | upper bound (cap, not measured) |
| ICE-Score (Llama-3-8B) [trace] | inference | all | latency per solution |  | s | not separable |
| ICE-Score (Llama-3-8B) [trace] | inference | all | API cost | 0.000 | USD | design |
| Vanilla (Llama-3-8B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 607 | tokens | estimate (heuristic) |
| CodeJudge (Llama-3-8B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 1029 | tokens | estimate (heuristic) |
| ICE-Score (Llama-3-8B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 596 | tokens | estimate (heuristic) |
| Vanilla (Qwen2.5-Coder-7B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 607 | tokens | estimate (heuristic) |
| CodeJudge (Qwen2.5-Coder-7B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 1029 | tokens | estimate (heuristic) |
| ICE-Score (Qwen2.5-Coder-7B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 596 | tokens | estimate (heuristic) |
| Vanilla (R1-Distill-32B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 607 | tokens | estimate (heuristic) |
| CodeJudge (R1-Distill-32B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 1029 | tokens | estimate (heuristic) |
| ICE-Score (R1-Distill-32B) [base] | inference | LiveCodeBench | input tokens per solution (notebook ESTIMATE, chars/4) | 596 | tokens | estimate (heuristic) |
| CODE-DiTing-7B | inference | LiveCodeBench | input tokens per solution (mean, one prompt) | 820 | tokens | measured |
| CODE-DiTing-7B | inference | LiveCodeBench | generated tokens per solution (mean, sum over k samples) | 16854 | tokens | measured |
| CODE-DiTing-7B | inference | LiveCodeBench | generated tokens per solution (median) | 13518 | tokens | measured |
| CODE-DiTing-7B | inference | LiveCodeBench | rows refused: prompt too long (count) | 2.000 | rows | measured |
| CODE-DiTing-7B | inference | all | API cost | 0.000 | USD | design |
| CODE-DiTing-7B | inference | all | latency per solution |  | s | not measured |
| CODE-DiTing-1.5B | inference | LiveCodeBench | input tokens per solution (mean, one prompt) | 820 | tokens | measured |
| CODE-DiTing-1.5B | inference | LiveCodeBench | generated tokens per solution (mean, sum over k samples) | 16244 | tokens | measured |
| CODE-DiTing-1.5B | inference | LiveCodeBench | generated tokens per solution (median) | 15279 | tokens | measured |
| CODE-DiTing-1.5B | inference | LiveCodeBench | rows refused: prompt too long (count) | 2.000 | rows | measured |
| CODE-DiTing-1.5B | inference | all | API cost | 0.000 | USD | design |
| CODE-DiTing-1.5B | inference | all | latency per solution |  | s | not measured |
| LEVER | inference | LiveCodeBench | encoder input tokens per solution (mean) | 503 | tokens | measured |
| LEVER | training+scoring | all | wall-clock, 3 seeds, train + score 6,843 rows | 2.698 | GPU-h (H100, wall) | measured (shared GPU) |
| LEVER | inference | all | needs execution of exposed tests |  | - | descriptive |
| LEVER | inference | all | API cost | 0.000 | USD | design |
| RankEF | inference | LiveCodeBench | encoder input tokens per solution (mean) | 741 | tokens | measured |
| RankEF | training+scoring | all | wall-clock, 3 seeds, train + score 6,843 rows | 4.421 | GPU-h (H100, wall) | measured (shared GPU) |
| RankEF | training | all | peak GPU memory | 20.282 | GiB | measured |
| RankEF | inference | all | needs execution of exposed tests |  | - | descriptive |
| RankEF | inference | all | API cost | 0.000 | USD | design |
| OPENIA | inference | LiveCodeBench | generator input tokens per solution (mean) | 806 | tokens | measured |
| OPENIA | feature extraction | all | generator forward pass for hidden states (DeepSeek: deepseek-ai/DeepSeek-R1-Distill-Qwen-32B, bf16) |  | s | not recorded |
| OPENIA | feature extraction | all | generator forward pass for hidden states (Llama: meta-llama/Meta-Llama-3-8B-Instruct, bf16) |  | s | not recorded |
| OPENIA | feature extraction | all | generator forward pass for hidden states (Qwen: Qwen/Qwen2.5-Coder-7B-Instruct, bf16) |  | s | not recorded |
| OPENIA | probe training+scoring | all | wall-clock, 3 seeds, train probes + score 6,843 rows | 0.038 | h (wall) | measured (device not recorded) |
| OPENIA | inference | all | needs execution of exposed tests |  | - | descriptive |
| OPENIA | inference | all | API cost | 0.000 | USD | design |
| ICT-Eval | training (seed-split) | all | training wall-clock per seed (mean of 3) | 0.322 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| ICT-Eval | training (seed-split) | all | training wall-clock, 3 seeds total | 0.966 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| ICT-Eval | training (seed-split) | all | peak GPU memory | 25.738 | GB | measured |
| ICT-Eval | training (5-fold x 3 seeds) | all | wall-clock total (15 fold models) | 7.900 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| No-trace | training (seed-split) | all | training wall-clock per seed (mean of 3) | 0.189 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| No-trace | training (seed-split) | all | training wall-clock, 3 seeds total | 0.566 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| No-trace | training (seed-split) | all | peak GPU memory | 13.186 | GB | measured |
| No-trace | training (5-fold x 3 seeds) | all | wall-clock total (15 fold models) | 2.953 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| All-tests | training (seed-split) | all | training wall-clock per seed (mean of 3) | 0.360 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| All-tests | training (seed-split) | all | training wall-clock, 3 seeds total | 1.079 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| All-tests | training (seed-split) | all | peak GPU memory | 25.738 | GB | measured |
| All-tests | training (5-fold x 3 seeds) | all | wall-clock total (15 fold models) | 7.013 | GPU-h (H100, wall) | measured (GPU possibly shared) |
| ICT-Eval | inference | all | API cost | 0.000 | USD | design |
| Crash detector | inference | all | execution of exposed tests |  | s | not separately timed |
