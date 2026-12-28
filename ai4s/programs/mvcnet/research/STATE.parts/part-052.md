# State 阅读分段 52

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`183c062a8c9c5a6b4a6bc7554c4adc8e66066216f7a682d968aceb93a354d70a`。UTF-8 字节范围：[25500000, 26000000) / 32496320。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
      "group_accuracy": 89.40972222222223,
                      "group_errors": 61,
                      "hand_auc": 93.76929012345678,
                      "hand_pred_pct": 51.5625,
                      "hand_to_other": 26,
                      "left_hits": 121,
                      "nll_group": 0.32749664199166356,
                      "nll_within": 0.2929220568248226,
                      "other_to_hand": 35,
                      "right_hits": 106,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 95.46923225308642,
                      "within_blocked": 47,
                      "within_correct": 510,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 80.44153412993214,
                    "minimum_count_errors": 24,
                    "nll": 0.6204186988164861,
                    "pairwise_auc": {
                      "0-1": 0.9376929012345679,
                      "0-2": 0.9784432870370371,
                      "0-3": 0.9672550154320988,
                      "1-2": 0.9712094907407407,
                      "1-3": 0.9792631172839507,
                      "2-3": 0.9716917438271605
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 73.61111111111111,
                      "2": 81.25,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.32085838392337235,
                    "confusion": [
                      [
                        105,
                        10,
                        20,
                        9
                      ],
                      [
                        13,
                        93,
                        32,
                        6
                      ],
                      [
                        6,
                        8,
                        122,
                        8
                      ],
                      [
                        6,
                        10,
                        9,
                        119
                      ]
                    ],
                    "correct": 439,
                    "counts": [
                      130,
                      121,
                      183,
                      142
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.423611111111111,
                      "coarse_group_auc": 93.59688464506173,
                      "coarse_hands_feet_auc": 91.07831790123457,
                      "coarse_hands_tongue_auc": 96.11545138888889,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 98.17226080246914,
                      "full_group_auc": 92.88194444444444,
                      "full_hands_feet_auc": 92.74209104938272,
                      "full_hands_tongue_auc": 93.02179783950618,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_auc": 94.04417438271605,
                      "hand_pred_pct": 43.576388888888886,
                      "hand_to_other": 67,
                      "left_hits": 105,
                      "nll_group": 0.35380155570781535,
                      "nll_within": 0.2503288812928134,
                      "other_to_hand": 30,
                      "right_hits": 93,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 96.1082175925926,
                      "within_blocked": 72,
                      "within_correct": 511,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 76.16638380788692,
                    "minimum_count_errors": 39,
                    "nll": 0.6041304370006287,
                    "pairwise_auc": {
                      "0-1": 0.9404417438271605,
                      "0-2": 0.9691358024691358,
                      "0-3": 0.9777681327160493,
                      "1-2": 0.9310378086419753,
                      "1-3": 0.9652295524691358,
                      "2-3": 0.9817226080246914
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 64.58333333333333,
                      "2": 84.72222222222223,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer3": {
                  "A": {
                    "brier": 0.5930308412015954,
                    "confusion": [
                      [
                        64,
                        24,
                        55,
                        1
                      ],
                      [
                        14,
                        90,
                        34,
                        6
                      ],
                      [
                        7,
                        29,
                        104,
                        4
                      ],
                      [
                        6,
                        40,
                        36,
                        62
                      ]
                    ],
                    "correct": 320,
                    "counts": [
                      91,
                      183,
                      229,
                      73
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "coarse_group_auc": 73.32417052469135,
                      "coarse_hands_feet_auc": 75.52565586419753,
                      "coarse_hands_tongue_auc": 71.12268518518519,
                      "cross_errors_saved": -178,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 89.62673611111111,
                      "full_group_auc": 74.26456404320987,
                      "full_hands_feet_auc": 76.69994212962963,
                      "full_hands_tongue_auc": 71.82918595679013,
                      "group_accuracy": 69.09722222222223,
                      "group_errors": 178,
                      "hand_auc": 86.75250771604938,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 96,
                      "left_hits": 64,
                      "nll_group": 0.5847095045941658,
                      "nll_within": 0.4863494630467638,
                      "other_to_hand": 82,
                      "right_hits": 90,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 88.18962191358025,
                      "within_blocked": 126,
                      "within_correct": 446,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 55.605222218974326,
                    "minimum_count_errors": 124,
                    "nll": 1.0710589676409294,
                    "pairwise_auc": {
                      "0-1": 0.8675250771604939,
                      "0-2": 0.8360339506172839,
                      "0-3": 0.9507619598765432,
                      "1-2": 0.8127411265432098,
                      "1-3": 0.8641975308641975,
                      "2-3": 0.8962673611111112
                    },
                    "recall_pct": {
                      "0": 44.44444444444444,
                      "1": 62.5,
                      "2": 72.22222222222223,
                      "3": 43.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6098044343857796,
                    "confusion": [
                      [
                        49,
                        43,
                        48,
                        4
                      ],
                      [
                        10,
                        93,
                        38,
                        3
                      ],
                      [
                        8,
                        31,
                        96,
                        9
                      ],
                      [
                        4,
                        49,
                        44,
                        47
                      ]
                    ],
                    "correct": 285,
                    "counts": [
                      71,
                      216,
                      226,
                      63
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "coarse_group_auc": 74.91560570987654,
                      "coarse_hands_feet_auc": 78.28173225308642,
                      "coarse_hands_tongue_auc": 71.54947916666667,
                      "cross_errors_saved": -185,
                      "feet_tongue_direct": 72.22222222222223,
                      "foot_tongue_auc": 85.28163580246914,
                      "full_group_auc": 74.91560570987654,
                      "full_hands_feet_auc": 78.28173225308642,
                      "full_hands_tongue_auc": 71.54947916666667,
                      "group_accuracy": 67.88194444444444,
                      "group_errors": 185,
                      "hand_auc": 84.08564814814815,
                      "hand_pred_pct": 49.826388888888886,
                      "hand_to_other": 93,
                      "left_hits": 49,
                      "nll_group": 0.5570692463966158,
                      "nll_within": 0.542660663870679,
                      "other_to_hand": 92,
                      "right_hits": 93,
                      "true_hand_direct": 70.13888888888889,
                      "within_auc": 84.68364197530865,
                      "within_blocked": 125,
                      "within_correct": 410,
                      "within_errors_saved": -106
                    },
                    "macro_f1_pct": 48.63764548167986,
                    "minimum_count_errors": 154,
                    "nll": 1.099729910267295,
                    "pairwise_auc": {
                      "0-1": 0.8408564814814815,
                      "0-2": 0.837866512345679,
                      "0-3": 0.937548225308642,
                      "1-2": 0.8326581790123457,
                      "1-3": 0.8791956018518519,
                      "2-3": 0.8528163580246914
                    },
                    "recall_pct": {
                      "0": 34.02777777777778,
                      "1": 64.58333333333333,
                      "2": 66.66666666666667,
                      "3": 32.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5506859558796793,
                    "confusion": [
                      [
                        112,
                        13,
                        19,
                        0
                      ],
                      [
                        44,
                        74,
                        19,
                        7
                      ],
                      [
                        35,
                        24,
                        81,
                        4
                      ],
                      [
                        31,
                        27,
                        22,
                        64
                      ]
                    ],
                    "correct": 331,
                    "counts": [
                      222,
                      138,
                      141,
                      75
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.5,
                      "coarse_group_auc": 74.06322337962963,
                      "coarse_hands_feet_auc": 75.5979938271605,
                      "coarse_hands_tongue_auc": 72.52845293209876,
                      "cross_errors_saved": -162,
                      "feet_tongue_direct": 80.55555555555556,
                      "foot_tongue_auc": 90.66840277777777,
                      "full_group_auc": 81.05589313271605,
                      "full_hands_feet_auc": 81.71537422839506,
                      "full_hands_tongue_auc": 80.39641203703704,
                      "group_accuracy": 71.875,
                      "group_errors": 162,
                      "hand_auc": 87.80381944444444,
                      "hand_pred_pct": 62.5,
                      "hand_to_other": 45,
                      "left_hits": 112,
                      "nll_group": 0.5510067163798938,
                      "nll_within": 0.4562287433120815,
                      "other_to_hand": 117,
                      "right_hits": 74,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 89.23611111111111,
                      "within_blocked": 121,
                      "within_correct": 452,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 57.24351228588215,
                    "minimum_count_errors": 78,
                    "nll": 1.0072354596919755,
                    "pairwise_auc": {
                      "0-1": 0.8780381944444444,
                      "0-2": 0.8569637345679012,
                      "0-3": 0.9415027006172839,
                      "1-2": 0.8559027777777778,
                      "1-3": 0.8742283950617284,
                      "2-3": 0.9066840277777778
                    },
                    "recall_pct": {
                      "0": 77.77777777777777,
                      "1": 51.388888888888886,
                      "2": 56.25,
                      "3": 44.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer4": {
                  "A": {
                    "brier": 0.5596112626054971,
                    "confusion": [
                      [
                        129,
                        13,
                        0,
                        2
                      ],
                      [
                        14,
                        124,
                        0,
                        6
                      ],
                      [
                        41,
                        59,
                        41,
                        3
                      ],
                      [
                        51,
                        63,
                        0,
                        30
                      ]
                    ],
                    "correct": 324,
                    "counts": [
                      235,
                      259,
                      41,
                      41
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.763888888888886,
                      "coarse_group_auc": 77.00255594135803,
                      "coarse_hands_feet_auc": 80.53144290123457,
                      "coarse_hands_tongue_auc": 73.47366898148148,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 92.46238425925925,
                      "full_group_auc": 80.16493055555556,
                      "full_hands_feet_auc": 82.0264274691358,
                      "full_hands_tongue_auc": 78.3034336419753,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 96.77372685185185,
                      "hand_pred_pct": 85.76388888888889,
                      "hand_to_other": 8,
                      "left_hits": 129,
                      "nll_group": 0.7696398817150123,
                      "nll_within": 0.31192729426548904,
                      "other_to_hand": 214,
                      "right_hits": 124,
                      "true_hand_direct": 89.58333333333333,
                      "within_auc": 94.61805555555556,
                      "within_blocked": 173,
                      "within_correct": 497,
                      "within_errors_saved": -30
                    },
                    "macro_f1_pct": 51.59227423079666,
                    "minimum_count_errors": 206,
                    "nll": 1.0815671759805012,
                    "pairwise_auc": {
                      "0-1": 0.9677372685185185,
                      "0-2": 0.9364390432098766,
                      "0-3": 0.8813657407407407,
                      "1-2": 0.931664737654321,
                      "1-3": 0.8165509259259259,
                      "2-3": 0.9246238425925926
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 86.11111111111111,
                      "2": 28.47222222222222,
                      "3": 20.833333333333332
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6551088343692899,
                    "confusion": [
                      [
                        135,
                        8,
                        0,
                        1
                      ],
                      [
                        25,
                        116,
                        1,
                        2
                      ],
                      [
                        73,
                        52,
                        18,
                        1
                      ],
                      [
                        78,
                        60,
                        0,
                        6
                      ]
                    ],
                    "correct": 275,
                    "counts": [
                      311,
                      236,
                      19,
                      10
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 44.96527777777778,
                      "coarse_group_auc": 79.35715663580247,
                      "coarse_hands_feet_auc": 85.01157407407408,
                      "coarse_hands_tongue_auc": 73.70273919753086,
                      "cross_errors_saved": -267,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 90.6298225308642,
                      "full_group_auc": 79.35715663580247,
                      "full_hands_feet_auc": 85.01157407407408,
                      "full_hands_tongue_auc": 73.70273919753086,
                      "group_accuracy": 53.645833333333336,
                      "group_errors": 267,
                      "hand_auc": 95.36072530864197,
                      "hand_pred_pct": 94.96527777777777,
                      "hand_to_other": 4,
                      "left_hits": 135,
                      "nll_group": 0.903904143013309,
                      "nll_within": 0.387165678978316,
                      "other_to_hand": 263,
                      "right_hits": 116,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 92.99527391975309,
                      "within_blocked": 210,
                      "within_correct": 485,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 37.56784707059167,
                    "minimum_count_errors": 259,
                    "nll": 1.2910698219916248,
                    "pairwise_auc": {
                      "0-1": 0.9536072530864198,
                      "0-2": 0.9410686728395061,
                      "0-3": 0.8221932870370371,
                      "1-2": 0.9116512345679012,
                      "1-3": 0.7941743827160493,
                      "2-3": 0.906298225308642
                    },
                    "recall_pct": {
                      "0": 93.75,
                      "1": 80.55555555555556,
                      "2": 12.5,
                      "3": 4.166666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5844374225662133,
                    "confusion": [
                      [
                        133,
                        8,
                        1,
                        2
                      ],
                      [
                        8,
                        126,
                        1,
                        9
                      ],
                      [
                        41,
                        60,
                        38,
                        5
                      ],
                      [
                        51,
                        60,
                        0,
                        33
                      ]
                    ],
                    "correct": 330,
                    "counts": [
                      233,
                      254,
                      40,
                      49
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.548611111111114,
                      "coarse_group_auc": 71.70259452160494,
                      "coarse_hands_feet_auc": 76.09953703703704,
                      "coarse_hands_tongue_auc": 67.30565200617283,
                      "cross_errors_saved": -225,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 91.43036265432099,
                      "full_group_auc": 77.15567129629629,
                      "full_hands_feet_auc": 78.45052083333333,
                      "full_hands_tongue_auc": 75.86082175925925,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_auc": 97.55497685185185,
                      "hand_pred_pct": 84.54861111111111,
                      "hand_to_other": 13,
                      "left_hits": 133,
                      "nll_group": 0.8236465403407519,
                      "nll_within": 0.310947166653515,
                      "other_to_hand": 212,
                      "right_hits": 126,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 94.49266975308642,
                      "within_blocked": 176,
                      "within_correct": 506,
                      "within_errors_saved": -21
                    },
                    "macro_f1_pct": 52.34371277752212,
                    "minimum_count_errors": 199,
                    "nll": 1.134593706994267,
                    "pairwise_auc": {
                      "0-1": 0.9755497685185185,
                      "0-2": 0.9302662037037037,
                      "0-3": 0.8688271604938271,
                      "1-2": 0.9171489197530864,
                      "1-3": 0.7907503858024691,
                      "2-3": 0.9143036265432098
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 87.5,
                      "2": 26.38888888888889,
                      "3": 22.916666666666668
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer5": {
                  "A": {
                    "brier": 0.7649123055847138,
                    "confusion": [
                      [
                        47,
                        7,
                        34,
                        56
                      ],
                      [
                        5,
                        30,
                        55,
                        54
                      ],
                      [
                        7,
                        3,
                        100,
                        34
                      ],
                      [
                        6,
                        4,
                        18,
                        116
                      ]
                    ],
                    "correct": 293,
                    "counts": [
                      65,
                      44,
                      207,
                      260
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.07638888888889,
                      "coarse_group_auc": 76.30087770061728,
                      "coarse_hands_feet_auc": 79.35715663580247,
                      "coarse_hands_tongue_auc": 73.2445987654321,
                      "cross_errors_saved": -219,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 85.01639660493827,
                      "full_group_auc": 78.19492669753086,
                      "full_hands_feet_auc": 79.58140432098766,
                      "full_hands_tongue_auc": 76.80844907407408,
                      "group_accuracy": 61.979166666666664,
                      "group_errors": 219,
                      "hand_auc": 91.29050925925925,
                      "hand_pred_pct": 18.92361111111111,
                      "hand_to_other": 199,
                      "left_hits": 47,
                      "nll_group": 1.4915903329672116,
                      "nll_within": 0.5855294704994762,
                      "other_to_hand": 20,
                      "right_hits": 30,
                      "true_hand_direct": 82.98611111111111,
                      "within_auc": 88.15345293209876,
                      "within_blocked": 173,
                      "within_correct": 466,
                      "within_errors_saved": -64
                    },
                    "macro_f1_pct": 47.82419243158991,
                    "minimum_count_errors": 179,
                    "nll": 2.077119803466688,
                    "pairwise_auc": {
                      "0-1": 0.9129050925925926,
                      "0-2": 0.8777970679012346,
                      "0-3": 0.8563368055555556,
                      "1-2": 0.8356481481481481,
                      "1-3": 0.8216628086419753,
                      "2-3": 0.8501639660493827
                    },
                    "recall_pct": {
                      "0": 32.638888888888886,
                      "1": 20.833333333333332,
                      "2": 69.44444444444444,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.8415798748018337,
                    "confusion": [
                      [
                        35,
                        6,
                        44,
                        59
                      ],
                      [
                        7,
                        18,
                        58,
                        61
                      ],
                      [
                        4,
                        2,
                        100,
                        38
                      ],
                      [
                        9,
                        2,
                        28,
                        105
                      ]
                    ],
                    "correct": 258,
                    "counts": [
                      55,
                      28,
                      230,
                      263
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.59027777777778,
                      "coarse_group_auc": 76.90128279320987,
                      "coarse_hands_feet_auc": 78.56143904320987,
                      "coarse_hands_tongue_auc": 75.24112654320987,
                      "cross_errors_saved": -239,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 82.08429783950618,
                      "full_group_auc": 76.90128279320987,
                      "full_hands_feet_auc": 78.56143904320987,
                      "full_hands_tongue_auc": 75.24112654320987,
                      "group_accuracy": 58.50694444444444,
                      "group_errors": 239,
                      "hand_auc": 85.86033950617283,
                      "hand_pred_pct": 14.409722222222221,
                      "hand_to_other": 222,
                      "left_hits": 35,
                      "nll_group": 1.535339416917527,
                      "nll_within": 0.6387768266193112,
                      "other_to_hand": 17,
                      "right_hits": 18,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 83.9723186728395,
                      "within_blocked": 189,
                      "within_correct": 447,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 40.29477484526327,
                    "minimum_count_errors": 205,
                    "nll": 2.1741162435368384,
                    "pairwise_auc": {
                      "0-1": 0.8586033950617284,
                      "0-2": 0.8686342592592593,
                      "0-3": 0.8354552469135802,
                      "1-2": 0.8116801697530864,
                      "1-3": 0.7942708333333334,
                      "2-3": 0.8208429783950617
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 12.5,
                      "2": 69.44444444444444,
                      "3": 72.91666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.8327512705475577,
                    "confusion": [
                      [
                        36,
                        7,
                        21,
                        80
                      ],
                      [
                        3,
                        33,
                        35,
                        73
                      ],
                      [
                        3,
                        6,
                        80,
                        55
                      ],
                      [
                        3,
                        4,
                        9,
                        128
                      ]
                    ],
                    "correct": 277,
                    "counts": [
                      45,
                      50,
                      145,
                      336
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.50694444444444,
                      "coarse_group_auc": 75.35807291666667,
                      "coarse_hands_feet_auc": 76.7626350308642,
                      "coarse_hands_tongue_auc": 73.95351080246914,
                      "cross_errors_saved": -225,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 86.95023148148148,
                      "full_group_auc": 77.42091049382717,
                      "full_hands_feet_auc": 74.74199459876543,
                      "full_hands_tongue_auc": 80.09982638888889,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_auc": 92.08622685185185,
                      "hand_pred_pct": 16.493055555555557,
                      "hand_to_other": 209,
                      "left_hits": 36,
                      "nll_group": 1.7101127286846056,
                      "nll_within": 0.6351950115269926,
                      "other_to_hand": 16,
                      "right_hits": 33,
                      "true_hand_direct": 83.68055555555556,
                      "within_auc": 89.51822916666667,
                      "within_blocked": 183,
                      "within_correct": 460,
                      "within_errors_saved": -74
                    },
                    "macro_f1_pct": 45.2031279461451,
                    "minimum_count_errors": 193,
                    "nll": 2.3453077402115983,
                    "pairwise_auc": {
                      "0-1": 0.9208622685185185,
                      "0-2": 0.8796296296296297,
                      "0-3": 0.8770254629629629,
                      "1-2": 0.8158275462962963,
                      "1-3": 0.8340567129629629,
                      "2-3": 0.8695023148148148
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 22.916666666666668,
                      "2": 55.55555555555556,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer6": {
                  "A": {
                    "brier": 0.3834898669100176,
                    "confusion": [
                      [
                        117,
                        7,
                        13,
                        7
                      ],
                      [
                        17,
                        100,
                        11,
                        16
                      ],
                      [
                        32,
                        7,
                        99,
                        6
                      ],
                      [
                        21,
                        15,
                        6,
                        102
                      ]
                    ],
                    "correct": 418,
                    "counts": [
                      187,
                      129,
                      129,
                      131
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.861111111111111,
                      "coarse_group_auc": 84.70052083333333,
                      "coarse_hands_feet_auc": 83.81558641975309,
                      "coarse_hands_tongue_auc": 85.58545524691358,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 90.625,
                      "foot_tongue_auc": 96.8701774691358,
                      "full_group_auc": 86.35344328703704,
                      "full_hands_feet_auc": 85.83140432098766,
                      "full_hands_tongue_auc": 86.87548225308642,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_auc": 96.4795524691358,
                      "hand_pred_pct": 54.861111111111114,
                      "hand_to_other": 47,
                      "left_hits": 117,
                      "nll_group": 0.462065541059137,
                      "nll_within": 0.24433645471976315,
                      "other_to_hand": 75,
                      "right_hits": 100,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 96.6748649691358,
                      "within_blocked": 97,
                      "within_correct": 515,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 72.66605700442558,
                    "minimum_count_errors": 43,
                    "nll": 0.7064019957789002,
                    "pairwise_auc": {
                      "0-1": 0.964795524691358,
                      "0-2": 0.9144965277777778,
                      "0-3": 0.9536072530864198,
                      "1-2": 0.9529803240740741,
                      "1-3": 0.9175829475308642,
                      "2-3": 0.968701774691358
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 69.44444444444444,
                      "2": 68.75,
                      "3": 70.83333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.43890505087981035,
                    "confusion": [
                      [
                        122,
                        4,
                        13,
                        5
                      ],
                      [
                        25,
                        97,
                        7,
                        15
                      ],
                      [
                        37,
                        16,
                        84,
                        7
                      ],
                      [
                        23,
                        25,
                        7,
                        89
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      207,
                      142,
                      111,
                      116
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.590277777777779,
                      "coarse_group_auc": 84.95490933641975,
                      "coarse_hands_feet_auc": 83.81317515432099,
                      "coarse_hands_tongue_auc": 86.09664351851852,
                      "cross_errors_saved": -141,
                      "feet_tongue_direct": 89.58333333333333,
                      "foot_tongue_auc": 94.95081018518519,
                      "full_group_auc": 84.95490933641975,
                      "full_hands_feet_auc": 83.81317515432099,
                      "full_hands_tongue_auc": 86.09664351851852,
                      "group_accuracy": 75.52083333333333,
                      "group_errors": 141,
                      "hand_auc": 94.93152006172839,
                      "hand_pred_pct": 60.59027777777778,
                      "hand_to_other": 40,
                      "left_hits": 122,
                      "nll_group": 0.49880249832613655,
                      "nll_within": 0.31545835298473235,
                      "other_to_hand": 101,
                      "right_hits": 97,
                      "true_hand_direct": 85.41666666666667,
                      "within_auc": 94.94116512345678,
                      "within_blocked": 112,
                      "within_correct": 504,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 67.92293218763807,
                    "minimum_count_errors": 63,
                    "nll": 0.8142608513108689,
                    "pairwise_auc": {
                      "0-1": 0.9493152006172839,
                      "0-2": 0.8991608796296297,
                      "0-3": 0.9398630401234568,
                      "1-2": 0.9494116512345679,
                      "1-3": 0.8996431327160493,
                      "2-3": 0.9495081018518519
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 67.36111111111111,
                      "2": 58.333333333333336,
                      "3": 61.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.40096466254695595,
                    "confusion": [
                      [
                        103,
                        12,
                        20,
                        9
                      ],
                      [
                        10,
                        104,
                        11,
                        19
                      ],
                      [
                        23,
                        8,
                        106,
                        7
                      ],
                      [
                        17,
                        18,
                        7,
                        102
                      ]
                    ],
                    "correct": 415,
                    "counts": [
                      153,
                      142,
                      144,
                      137
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "coarse_group_auc": 80.84611304012346,
                      "coarse_hands_feet_auc": 81.13425925925925,
                      "coarse_hands_tongue_auc": 80.55796682098766,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 90.27777777777777,
                      "foot_tongue_auc": 97.11612654320987,
                      "full_group_auc": 84.24840856481481,
                      "full_hands_feet_auc": 83.93614969135803,
                      "full_hands_tongue_auc": 84.56066743827161,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 95.92496141975309,
                      "hand_pred_pct": 51.21527777777778,
                      "hand_to_other": 59,
                      "left_hits": 103,
                      "nll_group": 0.4895021593842931,
                      "nll_within": 0.24240277287052456,
                      "other_to_hand": 66,
                      "right_hits": 104,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 96.52054398148148,
                      "within_blocked": 93,
                      "within_correct": 508,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 72.07412949183411,
                    "minimum_count_errors": 9,
                    "nll": 0.7319049322548177,
                    "pairwise_auc": {
                      "0-1": 0.9592496141975309,
                      "0-2": 0.9017168209876543,
                      "0-3": 0.9428530092592593,
                      "1-2": 0.9391878858024691,
                      "1-3": 0.9085648148148148,
                      "2-3": 0.9711612654320988
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 72.22222222222223,
                      "2": 73.61111111111111,
                      "3": 70.83333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer7": {
                  "A": {
                    "brier": 0.3980815131624277,
                    "confusion": [
                      [
                        100,
                        4,
                        15,
                        25
                      ],
                      [
                        0,
                        105,
                        11,
                        28
                      ],
                      [
                        16,
                        26,
                        72,
                        30
                      ],
                      [
                        1,
                        3,
                        9,
                        131
                      ]
                    ],
                    "correct": 408,
                    "counts": [
                      117,
                      138,
                      107,
                      214
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 88.40181327160494,
                      "coarse_hands_feet_auc": 81.32716049382717,
                      "coarse_hands_tongue_auc": 95.47646604938272,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 93.29668209876543,
                      "full_group_auc": 88.49946952160494,
                      "full_hands_feet_auc": 80.52662037037037,
                      "full_hands_tongue_auc": 96.4723186728395,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 98.6304012345679,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 79,
                      "left_hits": 100,
                      "nll_group": 0.458020447275206,
                      "nll_within": 0.2903157697085495,
                      "other_to_hand": 46,
                      "right_hits": 105,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 95.96354166666667,
                      "within_blocked": 102,
                      "within_correct": 510,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 70.41282826674767,
                    "minimum_count_errors": 70,
                    "nll": 0.7483362169837554,
                    "pairwise_auc": {
                      "0-1": 0.986304012345679,
                      "0-2": 0.9165219907407407,
                      "0-3": 0.9757426697530864,
                      "1-2": 0.9296875,
                      "1-3": 0.9680266203703703,
                      "2-3": 0.9329668209876543
                    },
                    "recall_pct": {
                      "0": 69.44444444444444,
                      "1": 72.91666666666667,
                      "2": 50.0,
                      "3": 90.97222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.41376226374932,
                    "confusion": [
                      [
                        87,
                        11,
                        15,
                        31
                      ],
                      [
                        2,
                        116,
                        4,
                        22
                      ],
                      [
                        11,
                        32,
                        67,
                        34
                      ],
                      [
                        1,
                        8,
                        10,
                        125
                      ]
                    ],
                    "correct": 395,
                    "counts": [
                      101,
                      167,
                      96,
                      212
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.4722222222222223,
                      "coarse_group_auc": 88.0738811728395,
                      "coarse_hands_feet_auc": 81.12943672839506,
                      "coarse_hands_tongue_auc": 95.01832561728395,
                      "cross_errors_saved": -124,
                      "feet_tongue_direct": 79.86111111111111,
                      "foot_tongue_auc": 93.1520061728395,
                      "full_group_auc": 88.0738811728395,
                      "full_hands_feet_auc": 81.12943672839506,
                      "full_hands_tongue_auc": 95.01832561728395,
                      "group_accuracy": 78.47222222222223,
                      "group_errors": 124,
                      "hand_auc": 97.21739969135803,
                      "hand_pred_pct": 46.52777777777778,
                      "hand_to_other": 72,
                      "left_hits": 87,
                      "nll_group": 0.4362780182201547,
                      "nll_within": 0.34286860121084656,
                      "other_to_hand": 52,
                      "right_hits": 116,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 95.18470293209876,
                      "within_blocked": 94,
                      "within_correct": 489,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 67.91913283431802,
                    "minimum_count_errors": 91,
                    "nll": 0.7791466194310013,
                    "pairwise_auc": {
                      "0-1": 0.9721739969135802,
                      "0-2": 0.9143036265432098,
                      "0-3": 0.9719810956790124,
                      "1-2": 0.9328703703703703,
                      "1-3": 0.9625289351851852,
                      "2-3": 0.9315200617283951
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 80.55555555555556,
                      "2": 46.52777777777778,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.43948515145218564,
                    "confusion": [
                      [
                        94,
                        8,
                        15,
                        27
                      ],
                      [
                        1,
                        107,
                        10,
                        26
                      ],
                      [
                        17,
                        27,
                        70,
                        30
                      ],
                      [
                        0,
                        7,
                        15,
                        122
                      ]
                    ],
                    "correct": 393,
                    "counts": [
                      112,
                      149,
                      110,
                      205
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "coarse_group_auc": 86.32209683641975,
                      "coarse_hands_feet_auc": 79.39091435185185,
                      "coarse_hands_tongue_auc": 93.25327932098766,
                      "cross_errors_saved": -129,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 89.61226851851852,
                      "full_group_auc": 86.88753858024691,
                      "full_hands_feet_auc": 78.21421682098766,
                      "full_hands_tongue_auc": 95.56086033950618,
                      "group_accuracy": 77.60416666666667,
                      "group_errors": 129,
                      "hand_auc": 98.12885802469135,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 78,
                      "left_hits": 94,
                      "nll_group": 0.48032932858011346,
                      "nll_within": 0.3513629601525065,
                      "other_to_hand": 51,
                      "right_hits": 107,
                      "true_hand_direct": 93.05555555555556,
                      "within_auc": 93.87056327160494,
                      "within_blocked": 102,
                      "within_correct": 495,
                      "within_errors_saved": -54
                    },
                    "macro_f1_pct": 67.87679825323742,
                    "minimum_count_errors": 66,
                    "nll": 0.8316922887326199,
                    "pairwise_auc": {
                      "0-1": 0.9812885802469136,
                      "0-2": 0.9100597993827161,
                      "0-3": 0.9779128086419753,
                      "1-2": 0.9049479166666666,
                      "1-3": 0.9597318672839507,
                      "2-3": 0.8961226851851852
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 74.30555555555556,
                      "2": 48.611111111111114,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer8": {
                  "A": {
                    "brier": 0.6159275679177942,
                    "confusion": [
                      [
                        72,
                        63,
                        8,
                        1
                      ],
                      [
                        2,
                        103,
                        33,
                        6
                      ],
                      [
                        8,
                        29,
                        92,
                        15
                      ],
                      [
                        5,
                        10,
                        37,
                        92
                      ]
                    ],
                    "correct": 359,
                    "counts": [
                      87,
                      205,
                      170,
                      114
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "coarse_group_auc": 87.96778549382717,
                      "coarse_hands_feet_auc": 82.16628086419753,
                      "coarse_hands_tongue_auc": 93.76929012345678,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 87.43730709876543,
                      "full_group_auc": 88.11728395061728,
                      "full_hands_feet_auc": 83.79629629629629,
                      "full_hands_tongue_auc": 92.43827160493827,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 89.4386574074074,
                      "hand_pred_pct": 50.69444444444444,
                      "hand_to_other": 48,
                      "left_hits": 72,
                      "nll_group": 0.6905795671532184,
                      "nll_within": 0.8341469175677223,
                      "other_to_hand": 52,
                      "right_hits": 103,
                      "true_hand_direct": 72.91666666666667,
                      "within_auc": 88.43798225308642,
                      "within_blocked": 74,
                      "within_correct": 433,
                      "within_errors_saved": -117
                    },
                    "macro_f1_pct": 62.820001468823094,
                    "minimum_count_errors": 87,
                    "nll": 1.524726484720941,
                    "pairwise_auc": {
                      "0-1": 0.8943865740740741,
                      "0-2": 0.9506172839506173,
                      "0-3": 0.9932484567901234,
                      "1-2": 0.8015046296296297,
                      "1-3": 0.9346547067901234,
                      "2-3": 0.8743730709876543
                    },
                    "recall_pct": {
                      "0": 50.0,
                      "1": 71.52777777777777,
                      "2": 63.888888888888886,
                      "3": 63.888888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6158627319489167,
                    "confusion": [
                      [
                        76,
                        58,
                        8,
                        2
                      ],
                      [
                        2,
                        82,
                        47,
                        13
                      ],
                      [
                        8,
                        24,
                        80,
                        32
                      ],
                      [
                        3,
                        5,
                        33,
                        103
                      ]
                    ],
                    "correct": 341,
                    "counts": [
                      89,
                      169,
                      168,
                      150
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.208333333333333,
                      "coarse_group_auc": 87.7073688271605,
                      "coarse_hands_feet_auc": 82.32301311728395,
                      "coarse_hands_tongue_auc": 93.09172453703704,
                      "cross_errors_saved": -110,
                      "feet_tongue_direct": 73.61111111111111,
                      "foot_tongue_auc": 81.88657407407408,
                      "full_group_auc": 87.7073688271605,
                      "full_hands_feet_auc": 82.32301311728395,
                      "full_hands_tongue_auc": 93.09172453703704,
                      "group_accuracy": 80.90277777777777,
                      "group_errors": 110,
                      "hand_auc": 90.64429012345678,
                      "hand_pred_pct": 44.791666666666664,
                      "hand_to_other": 70,
                      "left_hits": 76,
                      "nll_group": 0.6921895456881989,
                      "nll_within": 0.6958098979252603,
                      "other_to_hand": 40,
                      "right_hits": 82,
                      "true_hand_direct": 74.65277777777777,
                      "within_auc": 86.26543209876543,
                      "within_blocked": 86,
                      "within_correct": 427,
                      "within_errors_saved": -125
                    },
                    "macro_f1_pct": 59.74557403231672,
                    "minimum_count_errors": 55,
                    "nll": 1.387999443613459,
                    "pairwise_auc": {
                      "0-1": 0.9064429012345679,
                      "0-2": 0.9520158179012346,
                      "0-3": 0.9951292438271605,
                      "1-2": 0.7864583333333334,
                      "1-3": 0.9306037808641975,
                      "2-3": 0.8188657407407407
                    },
                    "recall_pct": {
                      "0": 52.77777777777778,
                      "1": 56.94444444444444,
                      "2": 55.55555555555556,
                      "3": 71.52777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5900554232975379,
                    "confusion": [
                      [
                        82,
                        50,
                        11,
                        1
                      ],
                      [
                        1,
                        94,
                        38,
                        11
                      ],
                      [
                        9,
                        26,
                        96,
                        13
                      ],
                      [
                        8,
                        7,
                        42,
                        87
                      ]
                    ],
                    "correct": 359,
                    "counts": [
                      100,
                      177,
                      187,
                      112
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.9097222222222223,
                      "coarse_group_auc": 88.24387538580247,
                      "coarse_hands_feet_auc": 82.59307484567901,
                      "coarse_hands_tongue_auc": 93.89467592592592,
                      "cross_errors_saved": -111,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 87.64467592592592,
                      "full_group_auc": 88.17394868827161,
                      "full_hands_feet_auc": 84.48350694444444,
                      "full_hands_tongue_auc": 91.86439043209876,
                      "group_accuracy": 80.72916666666667,
                      "group_errors": 111,
                      "hand_auc": 89.6460262345679,
                      "hand_pred_pct": 48.09027777777778,
                      "hand_to_other": 61,
                      "left_hits": 82,
                      "nll_group": 0.69951754685905,
                      "nll_within": 0.7716278782715023,
                      "other_to_hand": 50,
                      "right_hits": 94,
                      "true_hand_direct": 76.73611111111111,
                      "within_auc": 88.64535108024691,
                      "within_blocked": 82,
                      "within_correct": 441,
                      "within_errors_saved": -106
                    },
                    "macro_f1_pct": 62.938721310829315,
                    "minimum_count_errors": 76,
                    "nll": 1.471145425130552,
                    "pairwise_auc": {
                      "0-1": 0.896460262345679,
                      "0-2": 0.9478202160493827,
                      "0-3": 0.9869791666666666,
                      "1-2": 0.8217592592592593,
                      "1-3": 0.9279513888888888,
                      "2-3": 0.8764467592592593
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 65.27777777777777,
                      "2": 66.66666666666667,
                      "3": 60.416666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer0": {
                  "A": {
                    "brier": 0.5246551598544342,
                    "confusion": [
                      [
                        76,
                        14,
                        37,
                        17
                      ],
                      [
                        33,
                        88,
                        17,
                        6
                      ],
                      [
                        1,
                        10,
                        116,
                        17
                      ],
                      [
                        6,
                        3,
                        58,
                        77
                      ]
                    ],
                    "correct": 357,
                    "counts": [
                      116,
                      115,
                      228,
                      117
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.895833333333334,
                      "coarse_group_auc": 94.16112075617283,
                      "coarse_hands_feet_auc": 94.39621913580247,
                      "coarse_hands_tongue_auc": 93.92602237654322,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 71.18055555555556,
                      "foot_tongue_auc": 81.20177469135803,
                      "full_group_auc": 93.06761188271605,
                      "full_hands_feet_auc": 92.94222608024691,
                      "full_hands_tongue_auc": 93.19299768518519,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_auc": 84.86689814814815,
                      "hand_pred_pct": 40.104166666666664,
                      "hand_to_other": 77,
                      "left_hits": 76,
                      "nll_group": 0.35258217576376893,
                      "nll_within": 0.6213238834107874,
                      "other_to_hand": 20,
                      "right_hits": 88,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 83.03433641975309,
                      "within_blocked": 65,
                      "within_correct": 422,
                      "within_errors_saved": -122
                    },
                    "macro_f1_pct": 61.946157307670106,
                    "minimum_count_errors": 84,
                    "nll": 0.9739060591745563,
                    "pairwise_auc": {
                      "0-1": 0.8486689814814815,
                      "0-2": 0.9469039351851852,
                      "0-3": 0.9282889660493827,
                      "1-2": 0.9597318672839507,
                      "1-3": 0.9496527777777778,
                      "2-3": 0.8120177469135802
                    },
                    "recall_pct": {
                      "0": 52.77777777777778,
                      "1": 61.111111111111114,
                      "2": 80.55555555555556,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4938843174927712,
                    "confusion": [
                      [
                        99,
                        22,
                        15,
                        8
                      ],
                      [
                        42,
                        93,
                        4,
                        5
                      ],
                      [
                        13,
                        8,
                        95,
                        28
                      ],
                      [
                        10,
                        2,
                        46,
                        86
                      ]
                    ],
                    "correct": 373,
                    "counts": [
                      164,
                      125,
                      160,
                      127
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "coarse_group_auc": 94.81336805555556,
                      "coarse_hands_feet_auc": 94.61323302469135,
                      "coarse_hands_tongue_auc": 95.01350308641975,
                      "cross_errors_saved": -65,
                      "feet_tongue_direct": 71.52777777777777,
                      "foot_tongue_auc": 79.69714506172839,
                      "full_group_auc": 94.81336805555556,
                      "full_hands_feet_auc": 94.61323302469135,
                      "full_hands_tongue_auc": 95.01350308641975,
                      "group_accuracy": 88.71527777777777,
                      "group_errors": 65,
                      "hand_auc": 82.08912037037037,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 32,
                      "left_hits": 99,
                      "nll_group": 0.3238846992847543,
                      "nll_within": 0.5930522469975789,
                      "other_to_hand": 33,
                      "right_hits": 93,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 80.89313271604938,
                      "within_blocked": 47,
                      "within_correct": 420,
                      "within_errors_saved": -138
                    },
                    "macro_f1_pct": 64.84983259617513,
                    "minimum_count_errors": 36,
                    "nll": 0.9169369462823332,
                    "pairwise_auc": {
                      "0-1": 0.8208912037037037,
                      "0-2": 0.9413097993827161,
                      "0-3": 0.921923225308642,
                      "1-2": 0.9639274691358025,
                      "1-3": 0.9607928240740741,
                      "2-3": 0.7969714506172839
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 64.58333333333333,
                      "2": 65.97222222222223,
                      "3": 59.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.44575630188880705,
                    "confusion": [
                      [
                        82,
                        21,
                        23,
                        18
                      ],
                      [
                        23,
                        106,
                        8,
                        7
                      ],
                      [
                        4,
                        10,
                        111,
                        19
                      ],
                      [
                        5,
                        3,
                        44,
                        92
                      ]
                    ],
                    "correct": 391,
                    "counts": [
                      114,
                      140,
                      186,
                      136
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.902777777777778,
                      "coarse_group_auc": 95.41739004629629,
                      "coarse_hands_feet_auc": 94.68315972222223,
                      "coarse_hands_tongue_auc": 96.15162037037037,
                      "cross_errors_saved": -78,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 85.13213734567901,
                      "full_group_auc": 94.76996527777777,
                      "full_hands_feet_auc": 93.81510416666667,
                      "full_hands_tongue_auc": 95.72482638888889,
                      "group_accuracy": 86.45833333333333,
                      "group_errors": 78,
                      "hand_auc": 85.79764660493827,
                      "hand_pred_pct": 44.09722222222222,
                      "hand_to_other": 56,
                      "left_hits": 82,
                      "nll_group": 0.2992907075643881,
                      "nll_within": 0.5345507857978169,
                      "other_to_hand": 22,
                      "right_hits": 106,
                      "true_hand_direct": 78.125,
                      "within_auc": 85.46489197530865,
                      "within_blocked": 49,
                      "within_correct": 440,
                      "within_errors_saved": -107
                    },
                    "macro_f1_pct": 67.80019794595621,
                    "minimum_count_errors": 42,
                    "nll": 0.833841493362205,
                    "pairwise_auc": {
                      "0-1": 0.8579764660493827,
                      "0-2": 0.9575135030864198,
                      "0-3": 0.9425636574074074,
                      "1-2": 0.9702932098765432,
                      "1-3": 0.9683159722222222,
                      "2-3": 0.8513213734567902
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 73.61111111111111,
                      "2": 77.08333333333333,
                      "3": 63.888888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer1": {
                  "A": {
                    "brier": 0.6269838840769144,
                    "confusion": [
                      [
                        35,
                        21,
                        48,
                        40
                      ],
                      [
                        7,
                        77,
                        31,
                        29
                      ],
                      [
                        5,
                        20,
                        91,
                        28
                      ],
                      [
                        1,
                        30,
                        20,
                        93
                      ]
                    ],
                    "correct": 296,
                    "counts": [
                      48,
                      148,
                      190,
                      190
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.972222222222221,
                      "coarse_group_auc": 67.87712191358025,
                      "coarse_hands_feet_auc": 74.31037808641975,
                      "coarse_hands_tongue_auc": 61.44386574074074,
                      "cross_errors_saved": -204,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 86.23167438271605,
                      "full_group_auc": 70.60185185185185,
                      "full_hands_feet_auc": 74.10059799382717,
                      "full_hands_tongue_auc": 67.10310570987654,
                      "group_accuracy": 64.58333333333333,
                      "group_errors": 204,
                      "hand_auc": 83.17418981481481,
                      "hand_pred_pct": 34.02777777777778,
                      "hand_to_other": 148,
                      "left_hits": 35,
                      "nll_group": 0.6677643971154813,
                      "nll_within": 0.5225325674852255,
                      "other_to_hand": 56,
                      "right_hits": 77,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 84.70293209876543,
                      "within_blocked": 133,
                      "within_correct": 429,
                      "within_errors_saved": -76
                    },
                    "macro_f1_pct": 49.84442501982337,
                    "minimum_count_errors": 96,
                    "nll": 1.1902969646007067,
                    "pairwise_auc": {
                      "0-1": 0.8317418981481481,
                      "0-2": 0.7666859567901234,
                      "0-3": 0.8503086419753086,
                      "1-2": 0.8254726080246914,
                      "1-3": 0.7932098765432098,
                      "2-3": 0.8623167438271605
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 53.47222222222222,
                      "2": 63.19444444444444,
                      "3": 64.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6592497518719456,
                    "confusion": [
                      [
                        37,
                        26,
                        50,
                        31
                      ],
                      [
                        9,
                        62,
                        41,
                        32
                      ],
                      [
                        6,
                        14,
                        96,
                        28
                      ],
                      [
                        6,
                        31,
                        31,
                        76
                      ]
                    ],
                    "correct": 271,
                    "counts": [
                      58,
                      133,
                      218,
                      167
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.84027777777778,
                      "coarse_group_auc": 70.35228587962963,
                      "coarse_hands_feet_auc": 75.44608410493827,
                      "coarse_hands_tongue_auc": 65.25848765432099,
                      "cross_errors_saved": -211,
                      "feet_tongue_direct": 70.83333333333333,
                      "foot_tongue_auc": 82.80285493827161,
                      "full_group_auc": 70.35228587962963,
                      "full_hands_feet_auc": 75.44608410493827,
                      "full_hands_tongue_auc": 65.25848765432099,
                      "group_accuracy": 63.36805555555556,
                      "group_errors": 211,
                      "hand_auc": 73.80883487654322,
                      "hand_pred_pct": 33.15972222222222,
                      "hand_to_other": 154,
                      "left_hits": 37,
                      "nll_group": 0.6609209229528068,
                      "nll_within": 0.5765803589768352,
                      "other_to_hand": 57,
                      "right_hits": 62,
                      "true_hand_direct": 67.36111111111111,
                      "within_auc": 78.3058449074074,
                      "within_blocked": 127,
                      "within_correct": 398,
                      "within_errors_saved": -94
                    },
                    "macro_f1_pct": 45.82806960762854,
                    "minimum_count_errors": 97,
                    "nll": 1.237501281929642,
                    "pairwise_auc": {
                      "0-1": 0.7380883487654321,
                      "0-2": 0.7588734567901234,
                      "0-3": 0.7771508487654321,
                      "1-2": 0.8029996141975309,
                      "1-3": 0.742139274691358,
                      "2-3": 0.8280285493827161
                    },
                    "recall_pct": {
                      "0": 25.694444444444443,
                      "1": 43.05555555555556,
                      "2": 66.66666666666667,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.637044484099121,
                    "confusion": [
                      [
                        53,
                        12,
                        48,
                        31
                      ],
                      [
                        7,
                        61,
                        45,
                        31
                      ],
                      [
                        13,
                        8,
                        96,
                        27
                      ],
                      [
                        9,
                        28,
                        29,
                        78
                      ]
                    ],
                    "correct": 288,
                    "counts": [
                      82,
                      109,
                      218,
                      167
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.84027777777778,
                      "coarse_group_auc": 64.59177276234568,
                      "coarse_hands_feet_auc": 74.86014660493827,
                      "coarse_hands_tongue_auc": 54.32339891975309,
                      "cross_errors_saved": -213,
                      "feet_tongue_direct": 75.0,
                      "foot_tongue_auc": 84.47145061728395,
                      "full_group_auc": 69.83386381172839,
                      "full_hands_feet_auc": 74.75405092592592,
                      "full_hands_tongue_auc": 64.91367669753086,
                      "group_accuracy": 63.020833333333336,
                      "group_errors": 213,
                      "hand_auc": 85.5324074074074,
                      "hand_pred_pct": 33.15972222222222,
                      "hand_to_other": 155,
                      "left_hits": 53,
                      "nll_group": 0.6842357225831592,
                      "nll_within": 0.486604342982228,
                      "other_to_hand": 58,
                      "right_hits": 61,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 85.00192901234568,
                      "within_blocked": 157,
                      "within_correct": 445,
                      "within_errors_saved": -75
                    },
                    "macro_f1_pct": 49.580861119525906,
                    "minimum_count_errors": 97,
                    "nll": 1.1708400655653872,
                    "pairwise_auc": {
                      "0-1": 0.8553240740740741,
                      "0-2": 0.7711709104938271,
                      "0-3": 0.8598572530864198,
                      "1-2": 0.839891975308642,
                      "1-3": 0.7632619598765432,
                      "2-3": 0.8447145061728395
                    },
                    "recall_pct": {
                      "0": 36.80555555555556,
                      "1": 42.361111111111114,
                      "2": 66.66666666666667,
                      "3": 54.166666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer2": {
                  "A": {
                    "brier": 0.3070419206266171,
                    "confusion": [
                      [
                        103,
                        13,
                        23,
                        5
                      ],
                      [
                        11,
                        103,
                        23,
                        7
                      ],
                      [
                        4,
                        5,
                        128,
                        7
                      ],
                      [
                        2,
                        9,
                        12,
                        121
                      ]
                    ],
                    "correct": 455,
                    "counts": [
                      120,
                      130,
                      186,
                      140
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.597222222222222,
                      "coarse_group_auc": 96.46629050925925,
                      "coarse_hands_feet_auc": 96.16367669753086,
                      "coarse_hands_tongue_auc": 96.76890432098766,
                      "cross_errors_saved": -78,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 98.21084104938272,
                      "full_group_auc": 94.47096836419753,
                      "full_hands_feet_auc": 95.20881558641975,
                      "full_hands_tongue_auc": 93.7331211419753,
                      "group_accuracy": 86.45833333333333,
                      "group_errors": 78,
                      "hand_auc": 94.80131172839506,
                      "hand_pred_pct": 43.40277777777778,
                      "hand_to_other": 58,
                      "left_hits": 103,
                      "nll_group": 0.3325297387377291,
                      "nll_within": 0.24503544024896634,
                      "other_to_hand": 20,
                      "right_hits": 103,
                      "true_hand_direct": 89.58333333333333,
                      "within_auc": 96.50607638888889,
                      "within_blocked": 69,
                      "within_correct": 524,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 78.9999524908798,
                    "minimum_count_errors": 42,
                    "nll": 0.5775651789866953,
                    "pairwise_auc": {
                      "0-1": 0.9480131172839507,
                      "0-2": 0.9707754629629629,
                      "0-3": 0.9840856481481481,
                      "1-2": 0.9596836419753086,
                      "1-3": 0.9746817129629629,
                      "2-3": 0.9821084104938271
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 71.52777777777777,
                      "2": 88.88888888888889,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.35153440986138285,
                    "confusion": [
                      [
                        133,
                        3,
                        5,
                        3
                      ],
                      [
                        48,
                        74,
                        13,
                        9
                      ],
                      [
                        21,
                        3,
                        110,
                        10
                      ],
                      [
                        9,
                        6,
                        7,
                        122
                      ]
                    ],
                    "correct": 439,
                    "counts": [
                      211,
                      86,
                      135,
                      144
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "coarse_group_auc": 94.48423032407408,
                      "coarse_hands_feet_auc": 93.06037808641975,
                      "coarse_hands_tongue_auc": 95.90808256172839,
                      "cross_errors_saved": -69,
                      "feet_tongue_direct": 90.27777777777777,
                      "foot_tongue_auc": 97.35725308641975,
                      "full_group_auc": 94.48423032407408,
                      "full_hands_feet_auc": 93.06037808641975,
                      "full_hands_tongue_auc": 95.90808256172839,
                      "group_accuracy": 88.02083333333333,
                      "group_errors": 69,
                      "hand_auc": 93.48958333333333,
                      "hand_pred_pct": 51.5625,
                      "hand_to_other": 30,
                      "left_hits": 133,
                      "nll_group": 0.3276170942709557,
                      "nll_within": 0.33799487468256684,
                      "other_to_hand": 39,
                      "right_hits": 74,
                      "true_hand_direct": 80.90277777777777,
                      "within_auc": 95.42341820987654,
                      "within_blocked": 54,
                      "within_correct": 493,
                      "within_errors_saved": -68
                    },
                    "macro_f1_pct": 75.7131680922374,
                    "minimum_count_errors": 67,
                    "nll": 0.6656119689535225,
                    "pairwise_auc": {
                      "0-1": 0.9348958333333334,
                      "0-2": 0.9613715277777778,
                      "0-3": 0.9764178240740741,
                      "1-2": 0.9725115740740741,
                      "1-3": 0.9735725308641975,
                      "2-3": 0.9735725308641975
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 51.388888888888886,
                      "2": 76.38888888888889,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.35230034518647585,
                    "confusion": [
                      [
                        97,
                        7,
                        31,
                        9
                      ],
                      [
                        11,
                        87,
                        34,
                        12
                      ],
                      [
                        5,
                        7,
                        126,
                        6
                      ],
                      [
                        3,
                        7,
                        10,
                        124
                      ]
                    ],
                    "correct": 434,
                    "counts": [
                      116,
                      108,
                      201,
                      151
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.11111111111111,
                      "coarse_group_auc": 95.46320408950618,
                      "coarse_hands_feet_auc": 93.23398919753086,
                      "coarse_hands_tongue_auc": 97.69241898148148,
                      "cross_errors_saved": -108,
                      "feet_tongue_direct": 93.75,
                      "foot_tongue_auc": 98.47608024691358,
                      "full_group_auc": 93.01818094135803,
                      "full_hands_feet_auc": 92.71556712962963,
                      "full_hands_tongue_auc": 93.32079475308642,
                      "group_accuracy": 81.25,
                      "group_errors": 108,
                      "hand_auc": 92.55883487654322,
                      "hand_pred_pct": 38.888888888888886,
                      "hand_to_other": 86,
                      "left_hits": 97,
                      "nll_group": 0.39118957834779944,
                      "nll_within": 0.25934699116275417,
                      "other_to_hand": 22,
                      "right_hits": 87,
                      "true_hand_direct": 86.80555555555556,
                      "within_auc": 95.51745756172839,
                      "within_blocked": 86,
                      "within_correct": 520,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 75.19356963351068,
                    "minimum_count_errors": 64,
                    "nll": 0.6505365695105536,
                    "pairwise_auc": {
                      "0-1": 0.9255883487654321,
                      "0-2": 0.9585262345679012,
                      "0-3": 0.9839409722222222,
                      "1-2": 0.9397665895061729,
                      "1-3": 0.9652777777777778,
                      "2-3": 0.9847608024691358
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 60.416666666666664,
                      "2": 87.5,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer3": {
                  "A": {
                    "brier": 0.5969839632355032,
                    "confusion": [
                      [
                        58,
                        21,
                        60,
                        5
                      ],
                      [
                        14,
                        81,
                        44,
                        5
                      ],
                      [
                        7,
                        28,
                        107,
                        2
                      ],
                      [
                        11,
                        24,
                        45,
                        64
                      ]
                    ],
                    "correct": 310,
                    "counts": [
                      90,
                      154,
                      256,
                      76
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.638888888888889,
                      "coarse_group_auc": 71.9581886574074,
                      "coarse_hands_feet_auc": 74.62866512345678,
                      "coarse_hands_tongue_auc": 69.28771219135803,
                      "cross_errors_saved": -184,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 89.52064043209876,
                      "full_group_auc": 74.74922839506173,
                      "full_hands_feet_auc": 75.82947530864197,
                      "full_hands_tongue_auc": 73.66898148148148,
                      "group_accuracy": 68.05555555555556,
                      "group_errors": 184,
                      "hand_auc": 87.73148148148148,
                      "hand_pred_pct": 42.361111111111114,
                      "hand_to_other": 114,
                      "left_hits": 58,
                      "nll_group": 0.5855360194345841,
                      "nll_within": 0.48287732139958844,
                      "other_to_hand": 70,
                      "right_hits": 81,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 88.62606095679013,
                      "within_blocked": 144,
                      "within_correct": 454,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 53.90422096546257,
                    "minimum_count_errors": 122,
                    "nll": 1.0684133408341725,
                    "pairwise_auc": {
                      "0-1": 0.8773148148148148,
                      "0-2": 0.8438946759259259,
                      "0-3": 0.9432388117283951,
                      "1-2": 0.8081597222222222,
                      "1-3": 0.8871045524691358,
                      "2-3": 0.8952064043209876
                    },
                    "recall_pct": {
                      "0": 40.27777777777778,
                      "1": 56.25,
                      "2": 74.30555555555556,
                      "3": 44.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.601659121203132,
                    "confusion": [
                      [
                        62,
                        21,
                        56,
                        5
                      ],
                      [
                        12,
                        83,
                        44,
                        5
                      ],
                      [
                        9,
                        17,
                        106,
                        12
                      ],
                      [
                        8,
                        36,
                        46,
                        54
                      ]
                    ],
                    "correct": 305,
                    "counts": [
                      91,
                      157,
                      252,
                      76
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.944444444444445,
                      "coarse_group_auc": 76.28882137345678,
                      "coarse_hands_feet_auc": 78.77121913580247,
                      "coarse_hands_tongue_auc": 73.80642361111111,
                      "cross_errors_saved": -180,
                      "feet_tongue_direct": 69.09722222222223,
                      "foot_tongue_auc": 83.09220679012346,
                      "full_group_auc": 76.28882137345678,
                      "full_hands_feet_auc": 78.77121913580247,
                      "full_hands_tongue_auc": 73.80642361111111,
                      "group_accuracy": 68.75,
                      "group_errors": 180,
                      "hand_auc": 85.22858796296296,
                      "hand_pred_pct": 43.05555555555556,
                      "hand_to_other": 110,
                      "left_hits": 62,
                      "nll_group": 0.5548178348302711,
                      "nll_within": 0.5322453017168739,
                      "other_to_hand": 70,
                      "right_hits": 83,
                      "true_hand_direct": 78.125,
                      "within_auc": 84.16039737654322,
                      "within_blocked": 119,
                      "within_correct": 424,
                      "within_errors_saved": -91
                    },
                    "macro_f1_pct": 52.63543043355017,
                    "minimum_count_errors": 121,
                    "nll": 1.0870631365471448,
                    "pairwise_auc": {
                      "0-1": 0.8522858796296297,
                      "0-2": 0.8109567901234568,
                      "0-3": 0.9283854166666666,
                      "1-2": 0.8475597993827161,
                      "1-3": 0.8695023148148148,
                      "2-3": 0.8309220679012346
                    },
                    "recall_pct": {
                      "0": 43.05555555555556,
                      "1": 57.638888888888886,
                      "2": 73.61111111111111,
                      "3": 37.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5841477243444828,
                    "confusion": [
                      [
                        79,
                        22,
                        43,
                        0
                      ],
                      [
                        24,
                        91,
                        28,
                        1
                      ],
                      [
                        14,
                        32,
                        96,
                        2
                      ],
                      [
                        26,
                        33,
                        33,
                        52
                      ]
                    ],
                    "correct": 318,
                    "counts": [
                      143,
                      178,
                      200,
                      55
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 70.1003086419753,
                      "coarse_hands_feet_auc": 78.05025077160494,
                      "coarse_hands_tongue_auc": 62.15036651234568,
                      "cross_errors_saved": -177,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 89.02874228395062,
                      "full_group_auc": 76.23577353395062,
                      "full_hands_feet_auc": 78.7109375,
                      "full_hands_tongue_auc": 73.76060956790124,
                      "group_accuracy": 69.27083333333333,
                      "group_errors": 177,
                      "hand_auc": 86.66087962962963,
                      "hand_pred_pct": 55.729166666666664,
                      "hand_to_other": 72,
                      "left_hits": 79,
                      "nll_group": 0.5742528374506226,
                      "nll_within": 0.5062421634926836,
                      "other_to_hand": 105,
                      "right_hits": 91,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 87.84481095679013,
                      "within_blocked": 126,
                      "within_correct": 444,
                      "within_errors_saved": -81
                    },
                    "macro_f1_pct": 54.91231598995814,
                    "minimum_count_errors": 90,
                    "nll": 1.080495000943306,
                    "pairwise_auc": {
                      "0-1": 0.8666087962962963,
                      "0-2": 0.8587962962962963,
                      "0-3": 0.9207658179012346,
                      "1-2": 0.8189139660493827,
                      "1-3": 0.8819926697530864,
                      "2-3": 0.8902874228395061
                    },
                    "recall_pct": {
                      "0": 54.861111111111114,
                      "1": 63.19444444444444,
                      "2": 66.66666666666667,
                      "3": 36.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer4": {
                  "A": {
                    "brier": 0.5713997537680766,
                    "confusion": [
                      [
                        134,
                        8,
                        1,
                        1
                      ],
                      [
                        20,
                        114,
                        1,
                        9
                      ],
                      [
                        48,
                        55,
                        33,
                        8
                      ],
                      [
                        57,
                        48,
                        0,
                        39
                      ]
                    ],
                    "correct": 320,
                    "counts": [
                      259,
                      225,
                      35,
                      57
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.02777777777778,
                      "coarse_group_auc": 73.73046875,
                      "coarse_hands_feet_auc": 73.98967978395062,
                      "coarse_hands_tongue_auc": 73.47125771604938,
                      "cross_errors_saved": -220,
                      "feet_tongue_direct": 84.375,
                      "foot_tongue_auc": 92.15856481481481,
                      "full_group_auc": 78.89298804012346,
                      "full_hands_feet_auc": 79.42949459876543,
                      "full_hands_tongue_auc": 78.35648148148148,
                      "group_accuracy": 61.80555555555556,
                      "group_errors": 220,
                      "hand_auc": 96.8701774691358,
                      "hand_pred_pct": 84.02777777777777,
                      "hand_to_other": 12,
                      "left_hits": 134,
                      "nll_group": 0.7930979905716994,
                      "nll_within": 0.3150737330871396,
                      "other_to_hand": 208,
                      "right_hits": 114,
                      "true_hand_direct": 88.88888888888889,
                      "within_auc": 94.5143711419753,
                      "within_blocked": 179,
                      "within_correct": 499,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 50.99183427752748,
                    "minimum_count_errors": 196,
                    "nll": 1.108171723658839,
                    "pairwise_auc": {
                      "0-1": 0.968701774691358,
                      "0-2": 0.9422743055555556,
                      "0-3": 0.8860435956790124,
                      "1-2": 0.91015625,
                      "1-3": 0.8156828703703703,
                      "2-3": 0.9215856481481481
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 79.16666666666667,
                      "2": 22.916666666666668,
                      "3": 27.083333333333332
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6365967542705943,
                    "confusion": [
                      [
                        134,
                        9,
                        0,
                        1
                      ],
                      [
                        24,
                        115,
                        1,
                        4
                      ],
                      [
                        73,
                        44,
                        26,
                        1
                      ],
                      [
                        69,
                        63,
                        0,
                        12
                      ]
                    ],
                    "correct": 287,
                    "counts": [
                      300,
                      231,
                      27,
                      18
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 42.1875,
                      "coarse_group_auc": 78.5300925925926,
                      "coarse_hands_feet_auc": 81.48871527777777,
                      "coarse_hands_tongue_auc": 75.5714699074074,
                      "cross_errors_saved": -255,
                      "feet_tongue_direct": 79.51388888888889,
                      "foot_tongue_auc": 89.74247685185185,
                      "full_group_auc": 78.5300925925926,
                      "full_hands_feet_auc": 81.48871527777777,
                      "full_hands_tongue_auc": 75.5714699074074,
                      "group_accuracy": 55.729166666666664,
                      "group_errors": 255,
                      "hand_auc": 94.89776234567901,
                      "hand_pred_pct": 92.1875,
                      "hand_to_other": 6,
                      "left_hits": 134,
                      "nll_group": 0.8366795080922105,
                      "nll_within": 0.3970521624954472,
                      "other_to_hand": 249,
                      "right_hits": 115,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 92.32011959876543,
                      "within_blocked": 196,
                      "within_correct": 483,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 41.72946630841368,
                    "minimum_count_errors": 243,
                    "nll": 1.2337316705876578,
                    "pairwise_auc": {
                      "0-1": 0.9489776234567902,
                      "0-2": 0.9196566358024691,
                      "0-3": 0.8352623456790124,
                      "1-2": 0.9115547839506173,
                      "1-3": 0.7785011574074074,
                      "2-3": 0.8974247685185185
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 79.86111111111111,
                      "2": 18.055555555555557,
                      "3": 8.333333333333334
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.553766907958002,
                    "confusion": [
                      [
                        123,
                        16,
                        3,
                        2
                      ],
                      [
                        6,
                        126,
                        3,
                        9
                      ],
                      [
                        24,
                        69,
                        44,
                        7
                      ],
                      [
                        33,
                        69,
                        0,
                        42
                      ]
                    ],
                    "correct": 335,
                    "counts": [
                      186,
                      280,
                      50,
                      60
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.90277777777778,
                      "coarse_group_auc": 71.39395254629629,
                      "coarse_hands_feet_auc": 77.50048225308642,
                      "coarse_hands_tongue_auc": 65.28742283950618,
                      "cross_errors_saved": -212,
                      "feet_tongue_direct": 86.80555555555556,
                      "foot_tongue_auc": 92.88194444444444,
                      "full_group_auc": 77.58728780864197,
                      "full_hands_feet_auc": 79.14255401234568,
                      "full_hands_tongue_auc": 76.03202160493827,
                      "group_accuracy": 63.19444444444444,
                      "group_errors": 212,
                      "hand_auc": 98.11921296296296,
                      "hand_pred_pct": 80.90277777777777,
                      "hand_to_other": 17,
                      "left_hits": 123,
                      "nll_group": 0.778864096437383,
                      "nll_within": 0.2883023540050145,
                      "other_to_hand": 195,
                      "right_hits": 126,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 95.50057870370371,
                      "within_blocked": 178,
                      "within_correct": 513,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 55.1291780350272,
                    "minimum_count_errors": 178,
                    "nll": 1.0671664504423974,
                    "pairwise_auc": {
                      "0-1": 0.9811921296296297,
                      "0-2": 0.9430941358024691,
                      "0-3": 0.9033082561728395,
                      "1-2": 0.9038387345679012,
                      "1-3": 0.7967785493827161,
                      "2-3": 0.9288194444444444
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 87.5,
                      "2": 30.555555555555557,
                      "3": 29.166666666666668
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer5": {
                  "A": {
                    "brier": 0.7258202933904818,
                    "confusion": [
                      [
                        63,
                        5,
                        29,
                        47
                      ],
                      [
                        6,
                        34,
                        50,
                        54
                      ],
                      [
                        7,
                        4,
                        107,
                        26
                      ],
                      [
                        9,
                        4,
                        20,
                        111
                      ]
                    ],
                    "correct": 315,
                    "counts": [
                      85,
                      47,
                      206,
                      238
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 27.083333333333332,
                      "coarse_group_auc": 76.70476466049382,
                      "coarse_hands_feet_auc": 78.99546682098766,
                      "coarse_hands_tongue_auc": 74.4140625,
                      "cross_errors_saved": -204,
                      "feet_tongue_direct": 80.55555555555556,
                      "foot_tongue_auc": 87.09972993827161,
                      "full_group_auc": 78.7254050925926,
                      "full_hands_feet_auc": 79.64168595679013,
                      "full_hands_tongue_auc": 77.80912422839506,
                      "group_accuracy": 64.58333333333333,
                      "group_errors": 204,
                      "hand_auc": 92.61670524691358,
                      "hand_pred_pct": 22.916666666666668,
                      "hand_to_other": 180,
                      "left_hits": 63,
                      "nll_group": 1.4724743228034158,
                      "nll_within": 0.5433384234375788,
                      "other_to_hand": 24,
                      "right_hits": 34,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 89.8582175925926,
                      "within_blocked": 168,
                      "within_correct": 483,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 52.47049217272588,
                    "minimum_count_errors": 156,
                    "nll": 2.0158127462409947,
                    "pairwise_auc": {
                      "0-1": 0.9261670524691358,
                      "0-2": 0.8802083333333334,
                      "0-3": 0.8753375771604939,
                      "1-2": 0.8454861111111112,
                      "1-3": 0.8248939043209876,
                      "2-3": 0.8709972993827161
                    },
                    "recall_pct": {
                      "0": 43.75,
                      "1": 23.61111111111111,
                      "2": 74.30555555555556,
                      "3": 77.08333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.8416764047193297,
                    "confusion": [
                      [
                        38,
                        7,
                        37,
                        62
                      ],
                      [
                        8,
                        22,
                        47,
                        67
                      ],
                      [
                        5,
                        4,
                        100,
                        35
                      ],
                      [
                        9,
                        2,
                        25,
                        108
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      60,
                      35,
                      209,
                      272
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.50694444444444,
                      "coarse_group_auc": 77.38353587962963,
                      "coarse_hands_feet_auc": 78.65065586419753,
                      "coarse_hands_tongue_auc": 76.11641589506173,
                      "cross_errors_saved": -233,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 81.69367283950618,
                      "full_group_auc": 77.38353587962963,
                      "full_hands_feet_auc": 78.65065586419753,
                      "full_hands_tongue_auc": 76.11641589506173,
                      "group_accuracy": 59.548611111111114,
                      "group_errors": 233,
                      "hand_auc": 85.62885802469135,
                      "hand_pred_pct": 16.493055555555557,
                      "hand_to_other": 213,
                      "left_hits": 38,
                      "nll_group": 1.6129560854072342,
                      "nll_within": 0.7021405928522709,
                      "other_to_hand": 20,
                      "right_hits": 22,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 83.66126543209876,
                      "within_blocked": 183,
                      "within_correct": 451,
                      "within_errors_saved": -75
                    },
                    "macro_f1_pct": 42.604052066621854,
                    "minimum_count_errors": 193,
                    "nll": 2.3150966782595055,
                    "pairwise_auc": {
                      "0-1": 0.8562885802469136,
                      "0-2": 0.8667534722222222,
                      "0-3": 0.828125,
                      "1-2": 0.8325617283950617,
                      "1-3": 0.7865065586419753,
                      "2-3": 0.8169367283950617
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 15.277777777777779,
                      "2": 69.44444444444444,
                      "3": 75.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.8323902338578606,
                    "confusion": [
                      [
                        44,
                        5,
                        23,
                        72
                      ],
                      [
                        4,
                        29,
                        39,
                        72
                      ],
                      [
                        6,
                        3,
                        86,
                        49
                      ],
                      [
                        4,
                        5,
                        12,
                        123
                      ]
                    ],
                    "correct": 282,
                    "counts": [
                      58,
                      42,
                      160,
                      316
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.638888888888886,
                      "coarse_group_auc": 75.55579668209876,
                      "coarse_hands_feet_auc": 77.3558063271605,
                      "coarse_hands_tongue_auc": 73.75578703703704,
                      "cross_errors_saved": -224,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 84.43769290123457,
                      "full_group_auc": 77.74522569444444,
                      "full_hands_feet_auc": 77.43296682098766,
                      "full_hands_tongue_auc": 78.05748456790124,
                      "group_accuracy": 61.111111111111114,
                      "group_errors": 224,
                      "hand_auc": 93.06520061728395,
                      "hand_pred_pct": 17.36111111111111,
                      "hand_to_other": 206,
                      "left_hits": 44,
                      "nll_group": 1.6608697612699141,
                      "nll_within": 0.6271797894792805,
                      "other_to_hand": 18,
                      "right_hits": 29,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 88.75144675925925,
                      "within_blocked": 186,
                      "within_correct": 468,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 46.20109009313864,
                    "minimum_count_errors": 188,
                    "nll": 2.2880495507491947,
                    "pairwise_auc": {
                      "0-1": 0.9306520061728395,
                      "0-2": 0.8798707561728395,
                      "0-3": 0.8715760030864198,
                      "1-2": 0.8376253858024691,
                      "1-3": 0.8099440586419753,
                      "2-3": 0.8443769290123457
                    },
                    "recall_pct": {
                      "0": 30.555555555555557,
                      "1": 20.13888888888889,
                      "2": 59.72222222222222,
                      "3": 85.41666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer6": {
                  "A": {
                    "brier": 0.4063108182607971,
                    "confusion": [
                      [
                        120,
                        12,
                        6,
                        6
                      ],
                      [
                        12,
                        120,
                        5,
                        7
                      ],
                      [
                        30,
                        24,
                        86,
                        4
                      ],
                      [
                        26,
                        37,
                        8,
                        73
                      ]
                    ],
                    "correct": 399,
                    "counts": [
                      188,
                      193,
                      105,
                      90
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.145833333333332,
                      "coarse_group_auc": 84.30386766975309,
                      "coarse_hands_feet_auc": 84.38464506172839,
                      "coarse_hands_tongue_auc": 84.22309027777777,
                      "cross_errors_saved": -141,
                      "feet_tongue_direct": 88.88888888888889,
                      "foot_tongue_auc": 96.22395833333333,
                      "full_group_auc": 86.79470486111111,
                      "full_hands_feet_auc": 86.56684027777777,
                      "full_hands_tongue_auc": 87.02256944444444,
                      "group_accuracy": 75.52083333333333,
                      "group_errors": 141,
                      "hand_auc": 96.92804783950618,
                      "hand_pred_pct": 66.14583333333333,
                      "hand_to_other": 24,
                      "left_hits": 120,
                      "nll_group": 0.5046338541515691,
                      "nll_within": 0.24427217596653517,
                      "other_to_hand": 117,
                      "right_hits": 120,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 96.57600308641975,
                      "within_blocked": 117,
                      "within_correct": 516,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 68.74381036280862,
                    "minimum_count_errors": 93,
                    "nll": 0.7489060301181043,
                    "pairwise_auc": {
                      "0-1": 0.9692804783950617,
                      "0-2": 0.9278067129629629,
                      "0-3": 0.9496527777777778,
                      "1-2": 0.943383487654321,
                      "1-3": 0.9203317901234568,
                      "2-3": 0.9622395833333334
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 83.33333333333333,
                      "2": 59.72222222222222,
                      "3": 50.69444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4734575027796322,
                    "confusion": [
                      [
                        119,
                        16,
                        6,
                        3
                      ],
                      [
                        16,
                        113,
                        3,
                        12
                      ],
                      [
                        41,
                        30,
                        69,
                        4
                      ],
                      [
                        28,
                        38,
                        4,
                        74
                      ]
                    ],
                    "correct": 375,
                    "counts": [
                      204,
                      197,
                      82,
                      93
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.618055555555557,
                      "coarse_group_auc": 84.47868441358025,
                      "coarse_hands_feet_auc": 83.03192515432099,
                      "coarse_hands_tongue_auc": 85.9254436728395,
                      "cross_errors_saved": -161,
                      "feet_tongue_direct": 86.11111111111111,
                      "foot_tongue_auc": 93.83198302469135,
                      "full_group_auc": 84.47868441358025,
                      "full_hands_feet_auc": 83.03192515432099,
                      "full_hands_tongue_auc": 85.9254436728395,
                      "group_accuracy": 72.04861111111111,
                      "group_errors": 161,
                      "hand_auc": 94.15027006172839,
                      "hand_pred_pct": 69.61805555555556,
                      "hand_to_other": 24,
                      "left_hits": 119,
                      "nll_group": 0.5439902854303278,
                      "nll_within": 0.3350563226394587,
                      "other_to_hand": 137,
                      "right_hits": 113,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 93.99112654320987,
                      "within_blocked": 121,
                      "within_correct": 496,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 64.5439171770923,
                    "minimum_count_errors": 113,
                    "nll": 0.8790466080697865,
                    "pairwise_auc": {
                      "0-1": 0.9415027006172839,
                      "0-2": 0.9118923611111112,
                      "0-3": 0.9284336419753086,
                      "1-2": 0.9459394290123457,
                      "1-3": 0.888647762345679,
                      "2-3": 0.9383198302469136
                    },
                    "recall_pct": {
                      "0": 82.63888888888889,
                      "1": 78.47222222222223,
                      "2": 47.916666666666664,
                      "3": 51.388888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.4090696400451793,
                    "confusion": [
                      [
                        121,
                        9,
                        8,
                        6
                      ],
                      [
                        13,
                        114,
                        6,
                        11
                      ],
                      [
                        41,
                        17,
                        84,
                        2
                      ],
                      [
                        24,
                        27,
                        4,
                        89
                      ]
                    ],
                    "correct": 408,
                    "counts": [
                      199,
                      167,
                      102,
                      108
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.541666666666666,
                      "coarse_group_auc": 80.78583140432099,
                      "coarse_hands_feet_auc": 80.2903163580247,
                      "coarse_hands_tongue_auc": 81.28134645061728,
                      "cross_errors_saved": -140,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 97.59355709876543,
                      "full_group_auc": 84.72463348765432,
                      "full_hands_feet_auc": 83.04639274691358,
                      "full_hands_tongue_auc": 86.40287422839506,
                      "group_accuracy": 75.69444444444444,
                      "group_errors": 140,
                      "hand_auc": 96.875,
                      "hand_pred_pct": 63.541666666666664,
                      "hand_to_other": 31,
                      "left_hits": 121,
                      "nll_group": 0.5160734355673349,
                      "nll_within": 0.2243984185899105,
                      "other_to_hand": 109,
                      "right_hits": 114,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 97.23427854938272,
                      "within_blocked": 117,
                      "within_correct": 525,
                      "within_errors_saved": -28
                    },
                    "macro_f1_pct": 70.69835913197939,
                    "minimum_count_errors": 78,
                    "nll": 0.7404718541572453,
                    "pairwise_auc": {
                      "0-1": 0.96875,
                      "0-2": 0.9086130401234568,
                      "0-3": 0.9458912037037037,
                      "1-2": 0.9402006172839507,
                      "1-3": 0.9165219907407407,
                      "2-3": 0.9759355709876543
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 79.16666666666667,
                      "2": 58.333333333333336,
                      "3": 61.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer7": {
                  "A": {
                    "brier": 0.4395554900860673,
                    "confusion": [
                      [
                        84,
                        8,
                        16,
                        36
                      ],
                      [
                        0,
                        115,
                        9,
                        20
                      ],
                      [
                        6,
                        35,
                        68,
                        35
                      ],
                      [
                        0,
                        7,
                        7,
                        130
                      ]
                    ],
                    "correct": 397,
                    "counts": [
                      90,
                      165,
                      100,
                      221
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 87.21667631172839,
                      "coarse_hands_feet_auc": 79.5042438271605,
                      "coarse_hands_tongue_auc": 94.92910879629629,
                      "cross_errors_saved": -129,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 92.74691358024691,
                      "full_group_auc": 86.56925154320987,
                      "full_hands_feet_auc": 78.19733796296296,
                      "full_hands_tongue_auc": 94.94116512345678,
                      "group_accuracy": 77.60416666666667,
                      "group_errors": 129,
                      "hand_auc": 98.21566358024691,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 81,
                      "left_hits": 84,
                      "nll_group": 0.4712460984263992,
                      "nll_within": 0.37877115516394544,
                      "other_to_hand": 48,
                      "right_hits": 115,
                      "true_hand_direct": 90.625,
                      "within_auc": 95.48128858024691,
                      "within_blocked": 95,
                      "within_correct": 492,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 68.29977759579053,
                    "minimum_count_errors": 98,
                    "nll": 0.8500172535903447,
                    "pairwise_auc": {
                      "0-1": 0.9821566358024691,
                      "0-2": 0.9174382716049383,
                      "0-3": 0.9760320216049383,
                      "1-2": 0.9100597993827161,
                      "1-3": 0.9734278549382716,
                      "2-3": 0.9274691358024691
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 79.86111111111111,
                      "2": 47.22222222222222,
                      "3": 90.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4125939244361378,
                    "confusion": [
                      [
                        82,
                        12,
                        19,
                        31
                      ],
                      [
                        0,
                        113,
                        8,
                        23
                      ],
                      [
                        6,
                        34,
                        76,
                        28
                      ],
                      [
                        0,
                        8,
                        11,
                        125
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      88,
                      167,
                      114,
                      207
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 88.24508101851852,
                      "coarse_hands_feet_auc": 82.03125,
                      "coarse_hands_tongue_auc": 94.45891203703704,
                      "cross_errors_saved": -129,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 91.8113425925926,
                      "full_group_auc": 88.24508101851852,
                      "full_hands_feet_auc": 82.03125,
                      "full_hands_tongue_auc": 94.45891203703704,
                      "group_accuracy": 77.60416666666667,
                      "group_errors": 129,
                      "hand_auc": 97.57908950617283,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 81,
                      "left_hits": 82,
                      "nll_group": 0.43070066668623275,
                      "nll_within": 0.3476857712540051,
                      "other_to_hand": 48,
                      "right_hits": 113,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 94.69521604938272,
                      "within_blocked": 97,
                      "within_correct": 493,
                      "within_errors_saved": -51
                    },
                    "macro_f1_pct": 68.37456634226116,
                    "minimum_count_errors": 86,
                    "nll": 0.778386437940238,
                    "pairwise_auc": {
                      "0-1": 0.9757908950617284,
                      "0-2": 0.9230806327160493,
                      "0-3": 0.9759355709876543,
                      "1-2": 0.9324845679012346,
                      "1-3": 0.9605999228395061,
                      "2-3": 0.9181134259259259
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 78.47222222222223,
                      "2": 52.77777777777778,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.4118408999128895,
                    "confusion": [
                      [
                        101,
                        5,
                        12,
                        26
                      ],
                      [
                        1,
                        111,
                        6,
                        26
                      ],
                      [
                        22,
                        24,
                        69,
                        29
                      ],
                      [
                        1,
                        5,
                        7,
                        131
                      ]
                    ],
                    "correct": 412,
                    "counts": [
                      125,
                      145,
                      94,
                      212
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.125,
                      "coarse_group_auc": 88.68031442901234,
                      "coarse_hands_feet_auc": 82.50868055555556,
                      "coarse_hands_tongue_auc": 94.85194830246914,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 82.29166666666667,
                      "foot_tongue_auc": 93.32079475308642,
                      "full_group_auc": 86.97916666666667,
                      "full_hands_feet_auc": 78.22627314814815,
                      "full_hands_tongue_auc": 95.73206018518519,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_auc": 98.60146604938272,
                      "hand_pred_pct": 46.875,
                      "hand_to_other": 70,
                      "left_hits": 101,
                      "nll_group": 0.4721918281153634,
                      "nll_within": 0.32783358423378484,
                      "other_to_hand": 52,
                      "right_hits": 111,
                      "true_hand_direct": 93.05555555555556,
                      "within_auc": 95.96113040123457,
                      "within_blocked": 93,
                      "within_correct": 505,
                      "within_errors_saved": -42
                    },
                    "macro_f1_pct": 70.87206117370056,
                    "minimum_count_errors": 69,
                    "nll": 0.8000254123491483,
                    "pairwise_auc": {
                      "0-1": 0.9860146604938271,
                      "0-2": 0.8965567129629629,
                      "0-3": 0.9798900462962963,
                      "1-2": 0.9234182098765432,
                      "1-3": 0.9624324845679012,
                      "2-3": 0.9332079475308642
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 77.08333333333333,
                      "2": 47.916666666666664,
                      "3": 90.97222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer8": {
                  "A": {
                    "brier": 0.5809262525646829,
                    "confusion": [
                      [
                        84,
                        46,
                        14,
                        0
                      ],
                      [
                        1,
                        91,
                        41,
                        11
                      ],
                      [
                        8,
                        26,
                        94,
                        16
                      ],
                      [
                        5,
                        6,
                        37,
                        96
                      ]
                    ],
                    "correct": 365,
                    "counts": [
                      98,
                      169,
                      186,
                      123
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "coarse_group_auc": 87.82431520061728,
                      "coarse_hands_feet_auc": 82.46286651234568,
                      "coarse_hands_tongue_auc": 93.18576388888889,
                      "cross_errors_saved": -111,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 87.62056327160494,
                      "full_group_auc": 88.12692901234568,
                      "full_hands_feet_auc": 84.07118055555556,
                      "full_hands_tongue_auc": 92.1826774691358,
                      "group_accuracy": 80.72916666666667,
                      "group_errors": 111,
                      "hand_auc": 89.13483796296296,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 66,
                      "left_hits": 84,
                      "nll_group": 0.663701456178945,
                      "nll_within": 0.745625082607711,
                      "other_to_hand": 45,
                      "right_hits": 91,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 88.37770061728395,
                      "within_blocked": 86,
                      "within_correct": 451,
                      "within_errors_saved": -100
                    },
                    "macro_f1_pct": 64.11206544719585,
                    "minimum_count_errors": 67,
                    "nll": 1.4093265387866563,
                    "pairwise_auc": {
                      "0-1": 0.8913483796296297,
                      "0-2": 0.9526909722222222,
                      "0-3": 0.9931037808641975,
                      "1-2": 0.8138020833333334,
                      "1-3": 0.9320023148148148,
                      "2-3": 0.8762056327160493
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 63.19444444444444,
                      "2": 65.27777777777777,
                      "3": 66.66666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5499282000400334,
                    "confusion": [
                      [
                        91,
                        45,
                        8,
                        0
                      ],
                      [
                        2,
                        88,
                        40,
                        14
                      ],
                      [
                        13,
                        26,
                        82,
                        23
                      ],
                      [
                        5,
                        4,
                        24,
                        111
                      ]
                    ],
                    "correct": 372,
                    "counts": [
                      111,
                      163,
                      154,
                      148
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "coarse_group_auc": 88.32947530864197,
                      "coarse_hands_feet_auc": 83.54311342592592,
                      "coarse_hands_tongue_auc": 93.11583719135803,
                      "cross_errors_saved": -110,
                      "feet_tongue_direct": 79.51388888888889,
                      "foot_tongue_auc": 88.26195987654322,
                      "full_group_auc": 88.32947530864197,
                      "full_hands_feet_auc": 83.54311342592592,
                      "full_hands_tongue_auc": 93.11583719135803,
                      "group_accuracy": 80.90277777777777,
                      "group_errors": 110,
                      "hand_auc": 90.29224537037037,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 62,
                      "left_hits": 91,
                      "nll_group": 0.625326227190397,
                      "nll_within": 0.5854214883507427,
                      "other_to_hand": 48,
                      "right_hits": 88,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 89.27710262345678,
                      "within_blocked": 83,
                      "within_correct": 455,
                      "within_errors_saved": -94
                    },
                    "macro_f1_pct": 64.94062338871868,
                    "minimum_count_errors": 33,
                    "nll": 1.2107477155411397,
                    "pairwise_auc": {
                      "0-1": 0.9029224537037037,
                      "0-2": 0.9592978395061729,
                      "0-3": 0.9967206790123457,
                      "1-2": 0.8068576388888888,
                      "1-3": 0.9436246141975309,
                      "2-3": 0.8826195987654321
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 61.111111111111114,
                      "2": 56.94444444444444,
                      "3": 77.08333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5884866888494587,
                    "confusion": [
                      [
                        81,
                        52,
                        11,
                        0
                      ],
                      [
                        3,
                        102,
                        33,
                        6
                      ],
                      [
                        7,
                        27,
                        101,
                        9
                      ],
                      [
                        10,
                        7,
                        50,
                        77
                      ]
                    ],
                    "correct": 361,
                    "counts": [
                      101,
                      188,
                      195,
                      92
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "coarse_group_auc": 88.35961612654322,
                      "coarse_hands_feet_auc": 83.25858410493827,
                      "coarse_hands_tongue_auc": 93.46064814814815,
                      "cross_errors_saved": -101,
                      "feet_tongue_direct": 74.30555555555556,
                      "foot_tongue_auc": 88.50790895061728,
                      "full_group_auc": 88.98775077160494,
                      "full_hands_feet_auc": 85.76147762345678,
                      "full_hands_tongue_auc": 92.21402391975309,
                      "group_accuracy": 82.46527777777777,
                      "group_errors": 101,
                      "hand_auc": 88.79243827160494,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 50,
                      "left_hits": 81,
                      "nll_group": 0.6083848910404914,
                      "nll_within": 0.8175328448530531,
                      "other_to_hand": 51,
                      "right_hits": 102,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 88.65017361111111,
                      "within_blocked": 71,
                      "within_correct": 432,
                      "within_errors_saved": -114
                    },
                    "macro_f1_pct": 63.10237251230628,
                    "minimum_count_errors": 95,
                    "nll": 1.4259177358935444,
                    "pairwise_auc": {
                      "0-1": 0.8879243827160493,
                      "0-2": 0.9602141203703703,
                      "0-3": 0.9876543209876543,
                      "1-2": 0.8286554783950617,
                      "1-3": 0.9272762345679012,
                      "2-3": 0.8850790895061729
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 70.83333333333333,
                      "2": 70.13888888888889,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                }
              },
              "gates": {
                "A-M4": true,
                "A-S": false
              },
              "interpretation": {
                "coarse_and_full_ordering_repeated": true,
                "cross_guard": false,
                "diagnostic_both_seeds_positive": {
                  "coarse_group_auc": true,
                  "coarse_hands_feet_auc": false,
                  "coarse_hands_tongue_auc": true,
                  "full_group_auc": true,
                  "full_hands_feet_auc": true,
                  "full_hands_tongue_auc": false
                },
                "diagnostic_only": true,
                "directional_comparisons": {
                  "A-M4": {
                    "excess": {
                      "hand_to_other": 102,
                      "other_to_hand": -199
                    },
                    "net": -97,
                    "pp": {
                      "hand_to_other": 1.9675925925925926,
                      "other_to_hand": -3.8387345679012346
                    },
                    "within_limits": false
                  },
                  "A-S": {
                    "excess": {
                      "hand_to_other": 59,
                      "other_to_hand": -88
                    },
                    "net": -29,
                    "pp": {
                      "hand_to_other": 1.1381172839506173,
                      "other_to_hand": -1.6975308641975309
                    },
                    "within_limits": false
                  },
                  "S-M4": {
                    "excess": {
                      "hand_to_other": 43,
                      "other_to_hand": -111
                    },
                    "net": -68,
                    "pp": {
                      "hand_to_other": 0.8294753086419753,
                      "other_to_hand": -2.1412037037037037
                    },
                    "within_limits": true
                  }
                },
                "four_class_and_directional_changes": {
                  "A-M4": {
                    "by_seed": {
                      "16": {
                        "by_true_class": [
                          -27,
                          34,
                          77,
                          88
                        ],
                        "hand_to_other": 54,
                        "net_correct": 172,
                        "non_tongue": 84,
                        "other_to_hand": -106
                      },
                      "17": {
                        "by_true_class": [
                          -38,
                          60,
                          70,
                          36
                        ],
                        "hand_to_other": 48,
                        "net_correct": 128,
                        "non_tongue": 92,
                        "other_to_hand": -93
                      }
                    },
                    "by_subject": {
                      "A01": {
                        "by_true_class": [
                          -53,
                          15,
                          32,
                          -3
                        ],
                        "hand_to_other": 68,
                        "net_correct": -9,
                        "non_tongue": -6,
                        "other_to_hand": -26
                      },
                      "A02": {
                        "by_true_class": [
                          -9,
                          28,
                          -15,
                          35
                        ],
                        "hand_to_other": -7,
                        "net_correct": 39,
                        "non_tongue": 4,
                        "other_to_hand": -4
                      },
                      "A03": {
                        "by_true_class": [
                          -45,
                          0,
                          31,
                          5
                        ],
                        "hand_to_other": 84,
                        "net_correct": -9,
                        "non_tongue": -14,
                        "other_to_hand": -33
                      },
                      "A04": {
                        "by_true_class": [
                          11,
                          -5,
                          9,
                          25
                        ],
                        "hand_to_other": 7,
                        "net_correct": 40,
                        "non_tongue": 15,
                        "other_to_hand": -10
                      },
                      "A05": {
                        "by_true_class": [
                          -6,
                          7,
                          30,
                          51
                        ],
                        "hand_to_other": 10,
                        "net_correct": 82,
                        "non_tongue": 31,
                        "other_to_hand": -90
                      },
                      "A06": {
                        "by_true_class": [
                          37,
                          24,
                          7,
                          14
                        ],
                        "hand_to_other": -56,
                        "net_correct": 82,
                        "non_tongue": 68,
                        "other_to_hand": 7
                      },
                      "A07": {
                        "by_true_class": [
                          -4,
                          10,
                          32,
                          12
                        ],
                        "hand_to_other": 7,
                        "net_correct": 50,
                        "non_tongue": 38,
                        "other_to_hand": -46
                      },
                      "A08": {
                        "by_true_class": [
                          15,
                          -9,
                          -3,
                          11
                        ],
                        "hand_to_other": 7,
                        "net_correct": 14,
                        "non_tongue": 3,
                        "other_to_hand": -6
                      },
                      "A09": {
                        "by_true_class": [
                          -11,
                          24,
                          24,
                          -26
                        ],
                        "hand_to_other": -18,
                        "net_correct": 11,
                        "non_tongue": 37,
                        "other_to_hand": 9
                      }
                    },
                    "pooled": {
                      "by_true_class": [
                        -65,
                        94,
                        147,
                        124
                      ],
                      "hand_to_other": 102,
                      "net_correct": 300,
                      "non_tongue": 176,
                      "other_to_hand": -199
                    }
                  },
                  "A-S": {
                    "by_seed": {
                      "16": {
                        "by_true_class": [
                          -37,
                          -3,
                          50,
                          30
                        ],
                        "hand_to_other": 42,
                        "net_correct": 40,
                        "non_tongue": 10,
                        "other_to_hand": -64
                      },
                      "17": {
                        "by_true_class": [
                          -24,
                          -4,
                          17,
                          -4
                        ],
                        "hand_to_other": 17,
                        "net_correct": -15,
                        "non_tongue": -11,
                        "other_to_hand": -24
                      }
                    },
                    "by_subject": {
                      "A01": {
                        "by_true_class": [
                          -4,
                          3,
                          6,
                          -9
                        ],
                        "hand_to_other": 0,
                        "net_correct": -4,
                        "non_tongue": 5,
                        "other_to_hand": -4
                      },
                      "A02": {
                        "by_true_class": [
                          -27,
                          -6,
                          -1,
                          36
                        ],
                        "hand_to_other": 29,
                        "net_correct": 2,
                        "non_tongue": -34,
                        "other_to_hand": -32
                      },
                      "A03": {
                        "by_true_class": [
                          7,
                          0,
                          10,
                          3
                        ],
                        "hand_to_other": -13,
                        "net_correct": 20,
                        "non_tongue": 17,
                        "other_to_hand": -11
                      },
                      "A04": {
                        "by_true_class": [
                          -69,
                          6,
                          34,
                          10
                        ],
                        "hand_to_other": 93,
                        "net_correct": -19,
                        "non_tongue": -29,
                        "other_to_hand": -70
                      },
                      "A05": {
                        "by_true_class": [
                          7,
                          -14,
                          -8,
                          -6
                        ],
                        "hand_to_other": -10,
                        "net_correct": -21,
                        "non_tongue": -15,
                        "other_to_hand": 15
                      },
                      "A06": {
                        "by_true_class": [
                          30,
                          2,
                          41,
                          -24
                        ],
                        "hand_to_other": -36,
                        "net_correct": 49,
                        "non_tongue": 73,
                        "other_to_hand": 10
                      },
                      "A07": {
                        "by_true_class": [
                          13,
                          2,
                          -5,
                          -16
                        ],
                        "hand_to_other": -19,
                        "net_correct": -6,
                        "non_tongue": 10,
                        "other_to_hand": 17
                      },
                      "A08": {
                        "by_true_class": [
                          -11,
                          2,
                          1,
                          8
                        ],
                        "hand_to_other": 12,
                        "net_correct": 0,
                        "non_tongue": -8,
                        "other_to_hand": -9
                      },
                      "A09": {
                        "by_true_class": [
                          -7,
                          -2,
                          -11,
                          24
                        ],
                        "hand_to_other": 3,
                        "net_correct": 4,
                        "non_tongue": -20,
                        "other_to_hand": -4
                      }
                    },
                    "pooled": {
                      "by_true_class": [
                        -61,
                        -7,
                        67,
                        26
                      ],
                      "hand_to_other": 59,
                      "net_correct": 25,
                      "non_tongue": -1,
                      "other_to_hand": -88
                    }
                  },
                  "S-M4": {
                    "by_seed": {
                      "16": {
                        "by_true_class": [
                          10,
                          37,
                          27,
                          58
                        ],
                        "hand_to_other": 12,
                        "net_correct": 132,
                        "non_tongue": 74,
                        "other_to_hand": -42
                      },
                      "17": {
                        "by_true_class": [
                          -14,
                          64,
                          53,
                          40
                        ],
                        "hand_to_other": 31,
                        "net_correct": 143,
                        "non_tongue": 103,
                        "other_to_hand": -69
                      }
                    },
                    "by_subject": {
                      "A01": {
                        "by_true_class": [
                          -49,
                          12,
                          26,
                          6
                        ],
                        "hand_to_other": 68,
                        "net_correct": -5,
                        "non_tongue": -11,
                        "other_to_hand": -22
                      },
                      "A02": {
                        "by_true_class": [
                          18,
                          34,
                          -14,
                          -1
                        ],
                        "hand_to_other": -36,
                        "net_correct": 37,
                        "non_tongue": 38,
                        "other_to_hand": 28
                      },
                      "A03": {
                        "by_true_class": [
                          -52,
                          0,
                          21,
                          2
                        ],
                        "hand_to_other": 97,
                        "net_correct": -29,
                        "non_tongue": -31,
                        "other_to_hand": -22
                      },
                      "A04": {
                        "by_true_class": [
                          80,
                          -11,
                          -25,
                          15
                        ],
                        "hand_to_other": -86,
                        "net_correct": 59,
                        "non_tongue": 44,
                        "other_to_hand": 60
                      },
                      "A05": {
                        "by_true_class": [
                          -13,
                          21,
                          38,
                          57
                        ],
                        "hand_to_other": 20,
                        "net_correct": 103,
                        "non_tongue": 46,
                        "other_to_hand": -105
                      },
                      "A06": {
                        "by_true_class": [
                          7,
                          22,
                          -34,
                          38
                        ],
                        "hand_to_other": -20,
                        "net_correct": 33,
                        "non_tongue": -5,
                        "other_to_hand": -3
                      },
                      "A07": {
                        "by_true_class": [
                          -17,
                          8,
                          37,
                          28
                        ],
                        "hand_to_other": 26,
                        "net_correct": 56,
                        "non_tongue": 28,
                        "other_to_hand": -63
                      },
                      "A08": {
                        "by_true_class": [
                          26,
                          -11,
                          -4,
                          3
                        ],
                        "hand_to_other": -5,
                        "net_correct": 14,
                        "non_tongue": 11,
                        "other_to_hand": 3
                      },
                      "A09": {
                        "by_true_class": [
                          -4,
                          26,
                          35,
                          -50
                        ],
                        "hand_to_other": -21,
                        "net_correct": 7,
                        "non_tongue": 57,
                        "other_to_hand": 13
                      }
                    },
                    "pooled": {
                      "by_true_class": [
                        -4,
                        101,
                        80,
                        98
                      ],
                      "hand_to_other": 43,
                      "net_correct": 275,
                      "non_tongue": 177,
                      "other_to_hand": -111
                    }
                  }
                },
                "increment_over_S": false,
                "no_control_promotion": true,
                "slot_contribution": {
                  "A": {
                    "fifth_slot_net_fraction": 0.7630477778767562,
                    "mean_true_margin_by_slot": [
                      0.0020829241493910216,
                      0.0017435684000156142,
                      0.0024078948110160233,
                      0.005197229030350762,
                      0.4916746276968078,
                      0.07340642782130855,
                      0.054199641824927876,
                      0.013643966373482221
                    ]
                  },
                  "M4": {
                    "fifth_slot_net_fraction": null,
                    "mean_true_margin_by_slot": [
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0
                    ]
                  },
                  "S": {
                    "fifth_slot_net_fraction": 0.7367200611421489,
                    "mean_true_margin_by_slot": [
                      0.0013591205347075067,
                      0.002177715320016029,
                      0.003518230669665041,
                      -0.0008442597820374915,
                      0.6977349697733034,
                      0.14304761781132444,
                      0.07203309417944931,
                      0.028056408478341857
                    ]
                  }
                },
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "A": 1345,
                "M4": 1333,
                "S": 1345
              },
              "secondary_differences": {
                "abs_hand_bias_pp_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 7.465277777777778,
                    "1": -0.2604166666666667,
                    "2": 7.03125,
                    "3": 1.4756944444444444,
                    "4": -8.680555555555555,
                    "5": -5.46875,
                    "6": -4.600694444444445,
                    "7": 1.1284722222222223,
                    "8": -1.6493055555555556
                  },
                  "by_seed": {
                    "16": -0.5401234567901234,
                    "17": -0.2507716049382716
                  },
                  "mean": -0.39544753086419754
                },
                "abs_hand_bias_pp_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.3472222222222222,
                    "1": 5.295138888888889,
                    "2": -0.1736111111111111,
                    "3": -4.079861111111111,
                    "4": 2.170138888888889,
                    "5": -3.9930555555555554,
                    "6": 3.125,
                    "7": 1.8229166666666667,
                    "8": 1.1284722222222223
                  },
                  "by_seed": {
                    "16": 0.5015432098765432,
                    "17": 0.7523148148148148
                  },
                  "mean": 0.626929012345679
                },
                "abs_hand_bias_pp_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 7.118055555555555,
                    "1": -5.555555555555555,
                    "2": 7.204861111111111,
                    "3": 5.555555555555555,
                    "4": -10.850694444444445,
                    "5": -1.4756944444444444,
                    "6": -7.725694444444445,
                    "7": -0.6944444444444444,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "16": -1.0416666666666667,
                    "17": -1.0030864197530864
                  },
                  "mean": -1.0223765432098766
                },
                "coarse_group_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.2863377700617284,
                    "1": -2.1207079475308643,
                    "2": 0.8186246141975309,
                    "3": -2.961033950617284,
                    "4": -3.5771122685185186,
                    "5": -0.6395881558641975,
                    "6": -0.21460262345679013,
                    "7": -0.3502363040123457,
                    "8": -0.12237172067901235
                  },
                  "by_seed": {
                    "16": -0.6937746484910837,
                    "17": -1.4069733796296295
                  },
                  "mean": -1.0503740140603566
                },
                "coarse_group_auc_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.48647280092592593,
                    "1": 3.4342447916666665,
                    "2": 1.3551311728395061,
                    "3": 0.5594135802469136,
                    "4": 3.818238811728395,
                    "5": 1.0458863811728396,
                    "6": 3.6862220293209877,
                    "7": 0.3080391589506173,
                    "8": -0.4056954089506173
                  },
                  "by_seed": {
                    "16": 1.8594875257201646,
                    "17": 1.0994030778463648
                  },
                  "mean": 1.4794453017832647
                },
                "coarse_group_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.20013503086419754,
                    "1": -5.554952739197531,
                    "2": -0.5365065586419753,
                    "3": -3.5204475308641974,
                    "4": -7.395351080246914,
                    "5": -1.685474537037037,
                    "6": -3.9008246527777777,
                    "7": -0.6582754629629629,
                    "8": 0.2833236882716049
                  },
                  "by_seed": {
                    "16": -2.5532621742112482,
                    "17": -2.5063764574759944
                  },
                  "mean": -2.5298193158436213
                },
                "coarse_hands_feet_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.41714891975308643,
                    "1": -1.4202353395061729,
                    "2": 1.0693962191358024,
                    "3": -3.449315200617284,
                    "4": -5.989583333333333,
                    "5": 0.570264274691358,
                    "6": 0.6775655864197531,
                    "7": -1.1646412037037037,
                    "8": -0.6184895833333334
                  },
                  "by_seed": {
                    "16": -1.075960219478738,
                    "17": -1.3111925582990398
                  },
                  "mean": -1.1935763888888888
                },
                "coarse_hands_feet_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.004822530864197531,
                    "1": -1.048900462962963,
                    "2": 2.961033950617284,
                    "3": -1.7469618055555556,
                    "4": 0.4605516975308642,
                    "5": 2.117091049382716,
                    "6": 3.3878279320987654,
                    "7": -0.5340952932098766,
                    "8": -0.6112557870370371
                  },
                  "by_seed": {
                    "16": 1.4296124828532235,
                    "17": -0.32284164951989025
                  },
                  "mean": 0.5533854166666666
                },
                "coarse_hands_feet_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.4123263888888889,
                    "1": -0.3713348765432099,
                    "2": -1.8916377314814814,
                    "3": -1.7023533950617284,
                    "4": -6.450135030864198,
                    "5": -1.546826774691358,
                    "6": -2.7102623456790123,
                    "7": -0.6305459104938271,
                    "8": -0.007233796296296296
                  },
                  "by_seed": {
                    "16": -2.5055727023319614,
                    "17": -0.9883509087791496
                  },
                  "mean": -1.7469618055555556
                },
                "coarse_hands_tongue_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.15552662037037038,
                    "1": -2.8211805555555554,
                    "2": 0.5678530092592593,
                    "3": -2.472752700617284,
                    "4": -1.1646412037037037,
                    "5": -1.8494405864197532,
                    "6": -1.1067708333333333,
                    "7": 0.46416859567901236,
                    "8": 0.37374614197530864
                  },
                  "by_seed": {
                    "16": -0.31158907750342935,
                    "17": -1.5027542009602195
                  },
                  "mean": -0.9071716392318244
                },
                "coarse_hands_tongue_auc_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.9681230709876543,
                    "1": 7.917390046296297,
                    "2": -0.2507716049382716,
                    "3": 2.865788966049383,
                    "4": 7.175925925925926,
                    "5": -0.02531828703703704,
                    "6": 3.98461612654321,
                    "7": 1.1501736111111112,
                    "8": -0.20013503086419754
                  },
                  "by_seed": {
                    "16": 2.2893625685871055,
                    "17": 2.52164780521262
                  },
                  "mean": 2.405505186899863
                },
                "coarse_hands_tongue_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.8125964506172839,
                    "1": -10.738570601851851,
                    "2": 0.8186246141975309,
                    "3": -5.338541666666667,
                    "4": -8.34056712962963,
                    "5": -1.824122299382716,
                    "6": -5.0913869598765435,
                    "7": -0.6860050154320988,
                    "8": 0.5738811728395061
                  },
                  "by_seed": {
                    "16": -2.600951646090535,
                    "17": -4.024402006172839
                  },
                  "mean": -3.3126768261316872
                },
                "cross_errors_saved_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -21.0,
                    "1": 5.5,
                    "2": -25.5,
                    "3": 1.5,
                    "4": 40.0,
                    "5": 24.5,
                    "6": 19.5,
                    "7": -0.5,
                    "8": 4.5
                  },
                  "by_seed": {
                    "16": 5.777777777777778,
                    "17": 5.0
                  },
                  "mean": 5.388888888888889
                },
                "cross_errors_saved_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.0,
                    "1": 1.5,
                    "2": 12.0,
                    "3": -11.5,
                    "4": -2.5,
                    "5": 13.0,
                    "6": 1.0,
                    "7": -1.5,
                    "8": 0.5
                  },
                  "by_seed": {
                    "16": 2.4444444444444446,
                    "17": 0.7777777777777778
                  },
                  "mean": 1.6111111111111112
                },
                "cross_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -23.0,
                    "1": 4.0,
                    "2": -37.5,
                    "3": 13.0,
                    "4": 42.5,
                    "5": 11.5,
                    "6": 18.5,
                    "7": 1.0,
                    "8": 4.0
                  },
                  "by_seed": {
                    "16": 3.3333333333333335,
                    "17": 4.222222222222222
                  },
                  "mean": 3.7777777777777777
                },
                "feet_tongue_direct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.5625,
                    "1": 4.6875,
                    "2": 2.4305555555555554,
                    "3": 6.423611111111111,
                    "4": 3.8194444444444446,
                    "5": 3.298611111111111,
                    "6": 1.9097222222222223,
                    "7": 0.6944444444444444,
                    "8": 1.2152777777777777
                  },
                  "by_seed": {
                    "16": 2.970679012345679,
                    "17": 2.816358024691358
                  },
                  "mean": 2.8935185185185186
                },
                "feet_tongue_direct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0416666666666667,
                    "1": 1.9097222222222223,
                    "2": 0.5208333333333334,
                    "3": -1.0416666666666667,
                    "4": -1.3888888888888888,
                    "5": 3.4722222222222223,
                    "6": -1.5625,
                    "7": 1.0416666666666667,
                    "8": 2.4305555555555554
                  },
                  "by_seed": {
                    "16": 0.9645061728395061,
                    "17": 0.0
                  },
                  "mean": 0.48225308641975306
                },
                "feet_tongue_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.6041666666666665,
                    "1": 2.7777777777777777,
                    "2": 1.9097222222222223,
                    "3": 7.465277777777778,
                    "4": 5.208333333333333,
                    "5": -0.1736111111111111,
                    "6": 3.4722222222222223,
                    "7": -0.3472222222222222,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "16": 2.006172839506173,
                    "17": 2.816358024691358
                  },
                  "mean": 2.4112654320987654
                },
                "foot_tongue_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.876639660493827,
                    "1": 3.062307098765432,
                    "2": 0.9283371913580247,
                    "3": 5.386766975308642,
                    "4": 2.1243248456790123,
                    "5": 4.169077932098766,
                    "6": 2.1556712962962963,
                    "7": 0.5401234567901234,
                    "8": 2.454668209876543
                  },
                  "by_seed": {
                    "16": 2.741340877914952,
                    "17": 2.5248628257887518
                  },
                  "mean": 2.6331018518518516
                },
                "foot_tongue_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.3286072530864197,
                    "1": 0.9862075617283951,
                    "2": -0.1326195987654321,
                    "3": -0.27488425925925924,
                    "4": 0.15432098765432098,
                    "5": 0.36410108024691357,
                    "6": -0.8077739197530864,
                    "7": 1.5552662037037037,
                    "8": -0.5473572530864198
                  },
                  "by_seed": {
                    "16": 0.30810613854595337,
                    "17": -0.3150720164609053
                  },
                  "mean": -0.0034829389574759944
                },
                "foot_tongue_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.205246913580247,
                    "1": 2.076099537037037,
                    "2": 1.060956790123457,
                    "3": 5.661651234567901,
                    "4": 1.9700038580246915,
                    "5": 3.8049768518518516,
                    "6": 2.963445216049383,
                    "7": -1.0151427469135803,
                    "8": 3.002025462962963
                  },
                  "by_seed": {
                    "16": 2.4332347393689986,
                    "17": 2.839934842249657
                  },
                  "mean": 2.636584790809328
                },
                "full_group_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.7554012345679013,
                    "1": 0.29477719907407407,
                    "2": -0.9253231095679012,
                    "3": -1.0953173225308641,
                    "4": 0.5853346836419753,
                    "5": 1.3177565586419753,
                    "6": 1.8572771990740742,
                    "7": -0.6251205632716049,
                    "8": 0.10368441358024691
                  },
                  "by_seed": {
                    "16": 0.046885716735253775,
                    "17": -0.10073731138545954
                  },
                  "mean": -0.02692579732510288
                },
                "full_group_auc_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.3273292824074074,
                    "1": 0.21158854166666666,
                    "2": 1.1911651234567902,
                    "3": -4.138937114197531,
                    "4": 2.1574797453703702,
                    "5": 0.8770978009259259,
                    "6": 2.0875530478395063,
                    "7": 0.6010079089506173,
                    "8": -0.4587432484567901
                  },
                  "by_seed": {
                    "16": 0.25385266632373116,
                    "17": 0.23523233882030178
                  },
                  "mean": 0.24454250257201646
                },
                "full_group_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.4280719521604939,
                    "1": 0.08318865740740741,
                    "2": -2.1164882330246915,
                    "3": 3.0436197916666665,
                    "4": -1.572145061728395,
                    "5": 0.4406587577160494,
                    "6": -0.2302758487654321,
                    "7": -1.2261284722222223,
                    "8": 0.5624276620370371
                  },
                  "by_seed": {
                    "16": -0.20696694958847736,
                    "17": -0.3359696502057613
                  },
                  "mean": -0.27146829989711935
                },
                "full_hands_feet_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.173755787037037,
                    "1": -0.6703317901234568,
                    "2": 0.5389178240740741,
                    "3": -2.261766975308642,
                    "4": -2.5221836419753085,
                    "5": 1.0054976851851851,
                    "6": 2.7765721450617282,
                    "7": -2.2183641975308643,
                    "8": 1.0006751543209877
                  },
                  "by_seed": {
                    "16": -0.48895104595336075,
                    "17": -0.5165466392318244
                  },
                  "mean": -0.5027488425925926
                },
                "full_hands_feet_auc_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.10368441358024691,
                    "1": -1.060956790123457,
                    "2": 1.8578800154320987,
                    "3": -3.9484471450617282,
                    "4": 1.9314236111111112,
                    "5": 3.5240644290123457,
                    "6": 2.707851080246914,
                    "7": 1.1417341820987654,
                    "8": -1.1887538580246915
                  },
                  "by_seed": {
                    "16": 0.8155435528120714,
                    "17": 0.2647033607681756
                  },
                  "mean": 0.5401234567901234
                },
                "full_hands_feet_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.07007137345679,
                    "1": 0.390625,
                    "2": -1.3189621913580247,
                    "3": 1.6866801697530864,
                    "4": -4.45360725308642,
                    "5": -2.5185667438271606,
                    "6": 0.06872106481481481,
                    "7": -3.3600983796296298,
                    "8": 2.189429012345679
                  },
                  "by_seed": {
                    "16": -1.3044945987654322,
                    "17": -0.78125
                  },
                  "mean": -1.042872299382716
                },
                "full_hands_tongue_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.3370466820987654,
                    "1": 1.259886188271605,
                    "2": -2.3895640432098766,
                    "3": 0.07113233024691358,
                    "4": 3.692853009259259,
                    "5": 1.6300154320987654,
                    "6": 0.9379822530864198,
                    "7": 0.9681230709876543,
                    "8": -0.7933063271604939
                  },
                  "by_seed": {
                    "16": 0.5827224794238683,
                    "17": 0.3150720164609053
                  },
                  "mean": 0.44889724794238683
                },
                "full_hands_tongue_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.5509741512345679,
                    "1": 1.4841338734567902,
                    "2": 0.5244502314814815,
                    "3": -4.329427083333333,
                    "4": 2.3835358796296298,
                    "5": -1.7698688271604939,
                    "6": 1.4672550154320987,
                    "7": 0.06028163580246913,
                    "8": 0.2712673611111111
                  },
                  "by_seed": {
                    "16": -0.30783822016460904,
                    "17": 0.205761316872428
                  },
                  "mean": -0.051038451646090534
                },
                "full_hands_tongue_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.7860725308641975,
                    "1": -0.22424768518518517,
                    "2": -2.914014274691358,
                    "3": 4.400559413580247,
                    "4": 1.3093171296296295,
                    "5": 3.399884259259259,
                    "6": -0.529272762345679,
                    "7": 0.9078414351851852,
                    "8": -1.064573688271605
                  },
                  "by_seed": {
                    "16": 0.8905606995884774,
                    "17": 0.10931069958847736
                  },
                  "mean": 0.4999356995884774
                },
                "group_accuracy_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.6458333333333335,
                    "1": 0.9548611111111112,
                    "2": -4.427083333333333,
                    "3": 0.2604166666666667,
                    "4": 6.944444444444445,
                    "5": 4.253472222222222,
                    "6": 3.3854166666666665,
                    "7": -0.08680555555555555,
                    "8": 0.78125
                  },
                  "by_seed": {
                    "16": 1.0030864197530864,
                    "17": 0.8680555555555556
                  },
                  "mean": 0.935570987654321
                },
                "group_accuracy_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.3472222222222222,
                    "1": 0.2604166666666667,
                    "2": 2.0833333333333335,
                    "3": -1.9965277777777777,
                    "4": -0.4340277777777778,
                    "5": 2.2569444444444446,
                    "6": 0.1736111111111111,
                    "7": -0.2604166666666667,
                    "8": 0.08680555555555555
                  },
                  "by_seed": {
                    "16": 0.4243827160493827,
                    "17": 0.13503086419753085
                  },
                  "mean": 0.2797067901234568
                },
                "group_accuracy_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.9930555555555554,
                    "1": 0.6944444444444444,
                    "2": -6.510416666666667,
                    "3": 2.2569444444444446,
                    "4": 7.378472222222222,
                    "5": 1.9965277777777777,
                    "6": 3.2118055555555554,
                    "7": 0.1736111111111111,
                    "8": 0.6944444444444444
                  },
                  "by_seed": {
                    "16": 0.5787037037037037,
                    "17": 0.7330246913580247
                  },
                  "mean": 0.6558641975308642
                },
                "group_errors_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 21.0,
                    "1": -5.5,
                    "2": 25.5,
                    "3": -1.5,
                    "4": -40.0,
                    "5": -24.5,
                    "6": -19.5,
                    "7": 0.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "16": -5.777777777777778,
                    "17": -5.0
                  },
                  "mean": -5.388888888888889
                },
                "group_errors_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0,
                    "1": -1.5,
                    "2": -12.0,
                    "3": 11.5,
                    "4": 2.5,
                    "5": -13.0,
                    "6": -1.0,
                    "7": 1.5,
                    "8": -0.5
                  },
                  "by_seed": {
                    "16": -2.4444444444444446,
                    "17": -0.7777777777777778
                  },
                  "mean": -1.6111111111111112
                },
                "group_errors_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 23.0,
                    "1": -4.0,
                    "2": 37.5,
                    "3": -13.0,
                    "4": -42.5,
                    "5": -11.5,
                    "6": -18.5,
                    "7": -1.0,
                    "8": -4.0
                  },
                  "by_seed": {
                    "16": -3.3333333333333335,
                    "17": -4.222222222222222
                  },
                  "mean": -3.7777777777777777
                },
                "hand_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.2255979938271606,
                    "1": 7.421875,
                    "2": 0.8005401234567902,
                    "3": 2.5848765432098766,
                    "4": 1.6927083333333333,
                    "5": 6.209008487654321,
                    "6": 2.1629050925925926,
                    "7": 1.0247878086419753,
                    "8": -1.181520061728395
                  },
                  "by_seed": {
                    "16": 2.0785108024691357,
                    "17": 3.019440157750343
                  },
                  "mean": 2.5489754801097395
                },
                "hand_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.9186921296296297,
                    "1": -3.3757716049382718,
                    "2": 1.1284722222222223,
                    "3": 0.009645061728395061,
                    "4": -1.0151427469135803,
                    "5": -0.6221064814814815,
                    "6": 0.3038194444444444,
                    "7": 0.05787037037037037,
                    "8": 0.06751543209876543
                  },
                  "by_seed": {
                    "16": -0.37669324417009603,
                    "17": -0.184863683127572
                  },
                  "mean": -0.280778463648834
                },
                "hand_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.3069058641975309,
                    "1": 10.797646604938272,
                    "2": -0.3279320987654321,
                    "3": 2.5752314814814814,
                    "4": 2.707851080246914,
                    "5": 6.831114969135802,
                    "6": 1.8590856481481481,
                    "7": 0.9669174382716049,
                    "8": -1.2490354938271604
                  },
                  "by_seed": {
                    "16": 2.4552040466392318,
                    "17": 3.2043038408779148
                  },
                  "mean": 2.8297539437585733
                },
                "hand_pred_pct_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -8.159722222222221,
                    "1": 0.2604166666666667,
                    "2": -10.15625,
                    "3": -1.4756944444444444,
                    "4": -8.680555555555555,
                    "5": 5.46875,
                    "6": -4.600694444444445,
                    "7": -1.1284722222222223,
                    "8": 2.34375
                  },
                  "by_seed": {
                    "16": -3.0864197530864197,
                    "17": -2.7199074074074074
                  },
                  "mean": -2.903163580246914
                },
                "hand_pred_pct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": -5.295138888888889,
                    "2": 0.1736111111111111,
                    "3": -14.149305555555555,
                    "4": 2.170138888888889,
                    "5": 3.9930555555555554,
                    "6": 3.125,
                    "7": -1.8229166666666667,
                    "8": -0.6076388888888888
                  },
                  "by_seed": {
                    "16": -2.044753086419753,
                    "17": -0.7908950617283951
                  },
                  "mean": -1.4178240740740742
                },
                "hand_pred_pct_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -7.8125,
                    "1": 5.555555555555555,
                    "2": -10.32986111111111,
                    "3": 12.67361111111111,
                    "4": -10.850694444444445,
                    "5": 1.4756944444444444,
                    "6": -7.725694444444445,
                    "7": 0.6944444444444444,
                    "8": 2.951388888888889
                  },
                  "by_seed": {
                    "16": -1.0416666666666667,
                    "17": -1.9290123456790123
                  },
                  "mean": -1.4853395061728396
                },
                "hand_to_other_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 34.0,
                    "1": -3.5,
                    "2": 42.0,
                    "3": 3.5,
                    "4": 5.0,
                    "5": -28.0,
                    "6": 3.5,
                    "7": 3.5,
                    "8": -9.0
                  },
                  "by_seed": {
                    "16": 6.0,
                    "17": 5.333333333333333
                  },
                  "mean": 5.666666666666667
                },
                "hand_to_other_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.0,
                    "1": 14.5,
                    "2": -6.5,
                    "3": 46.5,
                    "4": -5.0,
                    "5": -18.0,
                    "6": -9.5,
                    "7": 6.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "16": 4.666666666666667,
                    "17": 1.8888888888888888
                  },
                  "mean": 3.2777777777777777
                },
                "hand_to_other_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 34.0,
                    "1": -18.0,
                    "2": 48.5,
                    "3": -43.0,
                    "4": 10.0,
                    "5": -10.0,
                    "6": 13.0,
                    "7": -2.5,
                    "8": -10.5
                  },
                  "by_seed": {
                    "16": 1.3333333333333333,
                    "17": 3.4444444444444446
                  },
                  "mean": 2.388888888888889
                },
                "left_hits_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -26.5,
                    "1": -4.5,
                    "2": -22.5,
                    "3": 5.5,
                    "4": -3.0,
                    "5": 18.5,
                    "6": -2.0,
                    "7": 7.5,
                    "8": -5.5
                  },
                  "by_seed": {
                    "16": -3.0,
                    "17": -4.222222222222222
                  },
                  "mean": -3.611111111111111
                },
                "left_hits_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0,
                    "1": -13.5,
                    "2": 3.5,
                    "3": -34.5,
                    "4": 3.5,
                    "5": 15.0,
                    "6": 6.5,
                    "7": -5.5,
                    "8": -3.5
                  },
                  "by_seed": {
                    "16": -4.111111111111111,
                    "17": -2.6666666666666665
                  },
                  "mean": -3.388888888888889
                },
                "left_hits_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -24.5,
                    "1": 9.0,
                    "2": -26.0,
                    "3": 40.0,
                    "4": -6.5,
                    "5": 3.5,
                    "6": -8.5,
                    "7": 13.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "16": 1.1111111111111112,
                    "17": -1.5555555555555556
                  },
                  "mean": -0.2222222222222222
                },
                "nll_group_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.022478515796834353,
                    "1": 0.0027642549104353598,
                    "2": 0.03061622819096263,
                    "3": 0.029179221400931488,
                    "4": -0.0889228894094039,
                    "5": -0.0921154232770669,
                    "6": -0.0380466942728791,
                    "7": 0.031143930397608877,
                    "8": 0.0183826252267838
                  },
                  "by_seed": {
                    "16": -0.010634799012220968,
                    "17": -0.008147474551288676
                  },
                  "mean": -0.009391136781754822
                },
                "nll_group_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.014261392511112608,
                    "1": -0.0001747517746339966,
                    "2": -0.014322470705535134,
                    "3": 0.022492985099116736,
                    "4": -0.019886382245711598,
                    "5": -0.2034589170919462,
                    "6": -0.019438099870460912,
                    "7": -0.01162730549693583,
                    "8": 0.02318929271631104
                  },
                  "by_seed": {
                    "16": -0.030682412058278048,
                    "17": -0.015754089465873793
                  },
                  "mean": -0.02321825076207592
                },
                "nll_group_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.008217123285721745,
                    "1": 0.0029390066850693564,
                    "2": 0.044938698896497764,
                    "3": 0.006686236301814752,
                    "4": -0.0690365071636923,
                    "5": 0.11134349381487929,
                    "6": -0.018608594402418188,
                    "7": 0.04277123589454471,
                    "8": -0.004806667489527239
                  },
                  "by_seed": {
                    "16": 0.02004761304605708,
                    "17": 0.007606614914585117
                  },
                  "mean": 0.013827113980321097
                },
                "nll_within_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.004838525369656843,
                    "1": -0.04494567406917027,
                    "2": -0.06343921187593918,
                    "3": -0.05283959057060034,
                    "4": -0.07860840706056729,
                    "5": -0.10602476276726358,
                    "6": -0.08095302246894638,
                    "7": -0.010733723796178374,
                    "8": 0.14927030694971516
                  },
                  "by_seed": {
                    "16": -0.028721309268920543,
                    "17": -0.034264370795366886
                  },
                  "mean": -0.03149284003214372
                },
                "nll_within_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.009901252835635366,
                    "1": 0.020751873359492023,
                    "2": -0.0028186823500282454,
                    "3": 0.003377938820793569,
                    "4": 0.013875753347049546,
                    "5": -0.0667534535346091,
                    "6": 0.010903719612931628,
                    "7": -0.005054809756898204,
                    "8": -0.004694361474561037
                  },
                  "by_seed": {
                    "16": -0.007542227387926703,
                    "17": 0.002984278690105714
                  },
                  "mean": -0.0022789743489104947
                },
                "nll_within_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.005062727465978523,
                    "1": -0.0656975474286623,
                    "2": -0.06062052952591093,
                    "3": -0.056217529391393906,
                    "4": -0.09248416040761684,
                    "5": -0.03927130923265448,
                    "6": -0.09185674208187801,
                    "7": -0.00567891403928017,
                    "8": 0.1539646684242762
                  },
                  "by_seed": {
                    "16": -0.021179081880993836,
                    "17": -0.0372486494854726
                  },
                  "mean": -0.029213865683233215
                },
                "other_to_hand_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -13.0,
                    "1": -2.0,
                    "2": -16.5,
                    "3": -5.0,
                    "4": -45.0,
                    "5": 3.5,
                    "6": -23.0,
                    "7": -3.0,
                    "8": 4.5
                  },
                  "by_seed": {
                    "16": -11.777777777777779,
                    "17": -10.333333333333334
                  },
                  "mean": -11.055555555555555
                },
                "other_to_hand_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0,
                    "1": -16.0,
                    "2": -5.5,
                    "3": -35.0,
                    "4": 7.5,
                    "5": 5.0,
                    "6": 8.5,
                    "7": -4.5,
                    "8": -2.0
                  },
                  "by_seed": {
                    "16": -7.111111111111111,
                    "17": -2.6666666666666665
                  },
                  "mean": -4.888888888888889
                },
                "other_to_hand_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -11.0,
                    "1": 14.0,
                    "2": -11.0,
                    "3": 30.0,
                    "4": -52.5,
                    "5": -1.5,
                    "6": -31.5,
                    "7": 1.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "16": -4.666666666666667,
                    "17": -7.666666666666667
                  },
                  "mean": -6.166666666666667
                },
                "right_hits_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 7.5,
                    "1": 14.0,
                    "2": 0.0,
                    "3": -2.5,
                    "4": 3.5,
                    "5": 12.0,
                    "6": 5.0,
                    "7": -4.5,
                    "8": 12.0
                  },
                  "by_seed": {
                    "16": 3.7777777777777777,
                    "17": 6.666666666666667
                  },
                  "mean": 5.222222222222222
                },
                "right_hits_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.5,
                    "1": -3.0,
                    "2": 0.0,
                    "3": 3.0,
                    "4": -7.0,
                    "5": 1.0,
                    "6": 1.0,
                    "7": 1.0,
                    "8": -1.0
                  },
                  "by_seed": {
                    "16": -0.3333333333333333,
                    "17": -0.4444444444444444
                  },
                  "mean": -0.3888888888888889
                },
                "right_hits_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 6.0,
                    "1": 17.0,
                    "2": 0.0,
                    "3": -5.5,
                    "4": 10.5,
                    "5": 11.0,
                    "6": 4.0,
                    "7": -5.5,
                    "8": 13.0
                  },
                  "by_seed": {
                    "16": 4.111111111111111,
                    "17": 7.111111111111111
                  },
                  "mean": 5.611111111111111
                },
                "true_hand_direct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.2152777777777777,
                    "1": 4.340277777777778,
                    "2": 3.8194444444444446,
                    "3": 5.034722222222222,
                    "4": 1.0416666666666667,
                    "5": 5.555555555555555,
                    "6": 3.4722222222222223,
                    "7": 2.7777777777777777,
                    "8": -0.8680555555555556
                  },
                  "by_seed": {
                    "16": 2.623456790123457,
                    "17": 3.240740740740741
                  },
                  "mean": 2.932098765432099
                },
                "true_hand_direct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.1736111111111111,
                    "1": -4.6875,
                    "2": 0.8680555555555556,
                    "3": 1.7361111111111112,
                    "4": -2.6041666666666665,
                    "5": 0.1736111111111111,
                    "6": 1.2152777777777777,
                    "7": -0.6944444444444444,
                    "8": -0.5208333333333334
                  },
                  "by_seed": {
                    "16": -0.11574074074074074,
                    "17": -0.8487654320987654
                  },
                  "mean": -0.48225308641975306
                },
                "true_hand_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0416666666666667,
                    "1": 9.027777777777779,
                    "2": 2.951388888888889,
                    "3": 3.298611111111111,
                    "4": 3.6458333333333335,
                    "5": 5.381944444444445,
                    "6": 2.2569444444444446,
                    "7": 3.4722222222222223,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "16": 2.7391975308641974,
                    "17": 4.089506172839506
                  },
                  "mean": 3.4143518518518516
                },
                "within_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.5511188271604937,
                    "1": 5.242091049382716,
                    "2": 0.8644386574074074,
                    "3": 3.985821759259259,
                    "4": 1.9085165895061729,
                    "5": 5.1890432098765435,
                    "6": 2.1592881944444446,
                    "7": 0.7824556327160493,
                    "8": 0.6365740740740741
                  },
                  "by_seed": {
                    "16": 2.409925840192044,
                    "17": 2.7721514917695473
                  },
                  "mean": 2.5910386659807956
                },
                "within_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.20495756172839505,
                    "1": -1.1947820216049383,
                    "2": 0.4979263117283951,
                    "3": -0.1326195987654321,
                    "4": -0.43041087962962965,
                    "5": -0.12900270061728394,
                    "6": -0.251977237654321,
                    "7": 0.8065682870370371,
                    "8": -0.23992091049382716
                  },
                  "by_seed": {
                    "16": -0.03429355281207133,
                    "17": -0.2499678497942387
                  },
                  "mean": -0.142130701303155
                },
                "within_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.756076388888889,
                    "1": 6.436873070987654,
                    "2": 0.36651234567901236,
                    "3": 4.1184413580246915,
                    "4": 2.3389274691358026,
                    "5": 5.318045910493828,
                    "6": 2.4112654320987654,
                    "7": -0.024112654320987654,
                    "8": 0.8764949845679012
                  },
                  "by_seed": {
                    "16": 2.4442193930041154,
                    "17": 3.022119341563786
                  },
                  "mean": 2.7331693672839505
                },
                "within_blocked_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 12.5,
                    "1": 6.5,
                    "2": 22.5,
                    "3": 13.0,
                    "4": -27.0,
                    "5": -15.5,
                    "6": -9.5,
                    "7": 3.0,
                    "8": -4.5
                  },
                  "by_seed": {
                    "16": -3.0,
                    "17": 3.2222222222222223
                  },
                  "mean": 0.1111111111111111
                },
                "within_blocked_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.5,
                    "1": -9.0,
                    "2": -6.0,
                    "3": 11.5,
                    "4": -1.0,
                    "5": -14.0,
                    "6": 2.0,
                    "7": 1.0,
                    "8": 3.5
                  },
                  "by_seed": {
                    "16": -2.0,
                    "17": -0.7777777777777778
                  },
                  "mean": -1.3888888888888888
                },
                "within_blocked_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 13.0,
                    "1": 15.5,
                    "2": 28.5,
                    "3": 1.5,
                    "4": -26.0,
                    "5": -1.5,
                    "6": -11.5,
                    "7": 2.0,
                    "8": -8.0
                  },
                  "by_seed": {
                    "16": -1.0,
                    "17": 4.0
                  },
                  "mean": 1.5
                },
                "within_correct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 8.0,
                    "1": 26.0,
                    "2": 18.0,
                    "3": 33.0,
                    "4": 14.0,
                    "5": 25.5,
                    "6": 15.5,
                    "7": 10.0,
                    "8": 1.0
                  },
                  "by_seed": {
                    "16": 16.11111111111111,
                    "17": 17.444444444444443
                  },
                  "mean": 16.77777777777778
                },
                "within_correct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.5,
                    "1": -8.0,
                    "2": 4.0,
                    "3": 2.0,
                    "4": -11.5,
                    "5": 10.5,
                    "6": -1.0,
                    "7": 1.0,
                    "8": 5.5
                  },
                  "by_seed": {
                    "16": 2.4444444444444446,
                    "17": -2.4444444444444446
                  },
                  "mean": 0.0
                },
                "within_correct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 10.5,
                    "1": 34.0,
                    "2": 14.0,
                    "3": 31.0,
                    "4": 25.5,
                    "5": 15.0,
                    "6": 16.5,
                    "7": 9.0,
                    "8": -4.5
                  },
                  "by_seed": {
                    "16": 13.666666666666666,
                    "17": 19.88888888888889
                  },
                  "mean": 16.77777777777778
                },
                "within_errors_saved_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 16.5,
                    "1": 14.0,
                    "2": 21.0,
                    "3": 18.5,
                    "4": 1.0,
                    "5": 16.5,
                    "6": 5.5,
                    "7": 7.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "16": 13.333333333333334,
                    "17": 9.222222222222221
                  },
                  "mean": 11.277777777777779
                },
                "within_errors_saved_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.0,
                    "1": -0.5,
                    "2": -2.0,
                    "3": 2.0,
                    "4": -8.0,
                    "5": 11.5,
                    "6": -4.0,
                    "7": 1.5,
                    "8": 1.5
                  },
                  "by_seed": {
                    "16": 2.0,
                    "17": -2.4444444444444446
                  },
                  "mean": -0.2222222222222222
                },
                "within_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 20.5,
                    "1": 14.5,
                    "2": 23.0,
                    "3": 16.5,
                    "4": 9.0,
                    "5": 5.0,
                    "6": 9.5,
                    "7": 6.0,
                    "8": -0.5
                  },
                  "by_seed": {
                    "16": 11.333333333333334,
                    "17": 11.666666666666666
                  },
                  "mean": 11.5
                }
              },
              "selection_or_promotion": false
            }
          },
          "fit_count": 54,
          "fit_seal_sha256": "3d9104a9609d83afb8b1bcd8f6928bf19d8db59d0a139bc8dea36e075be80d51",
          "hosts_sha256": "71890e8889470da21e25a0c9ce9304c77b47c9b0455b9c93ee89e375b135b2db",
          "intake_proof": {
            "analysis_receipt_sha256": "4faf59a294d8f0992f75ecf35e447eda028dddb16f77da75dd14accdf7223d30",
            "artifact_manifest_sha256": "576f0afd74619c3eae49d00bb689f78c7a0abb9ddb288b144b160cb30f2b9a3c",
            "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
            "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
            "transfer_bytes": 20226721,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-coarse-recheck-001-v1",
          "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "STOP_CROSS_GROUP_COST",
        "round_id": "mvcnet-coarse-recheck-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-coarse-recheck-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-coarse-recheck-001-v1",
      "round_id": "mvcnet-coarse-recheck-001-v1",
      "run": {
        "bundle_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 111,
        "recorded_at": "2026-12-22T13:53:07.438579+00:00",
        "round_id": "mvcnet-coarse-recheck-001-v1",
        "run_prefix": "2026-12-22_mvcnet_coarse_recheck_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-22T13:56:06.886209+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-22T13:56:41.437595+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T13:57:19.687152+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
                "execution_seconds": 35.9581401348114,
                "queue_seconds": 0.9576942920684814,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 36.91583442687988
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T13:58:10.003529+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
                "execution_seconds": 85.28797101974487,
                "queue_seconds": 1.9085986614227295,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 87.1965696811676
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T14:21:27.733154+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
                "execution_seconds": 892.8420569896698,
                "queue_seconds": 2.9071433544158936,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 895.7492003440857
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-22T14:24:54.842546+00:00",
            "result": {
              "analysis_receipt_sha256": "4faf59a294d8f0992f75ecf35e447eda028dddb16f77da75dd14accdf7223d30",
              "artifact_manifest_sha256": "576f0afd74619c3eae49d00bb689f78c7a0abb9ddb288b144b160cb30f2b9a3c",
              "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
              "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
              "transfer_bytes": 20226721,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_sa4_analysis": {
          "arm_pass": {
            "A": false,
            "S": false
          },
          "check_count": 540,
          "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
          "datasets": {
            "BNCI2014001": {
              "arm_means_pct": {
                "A": 62.36882716049383,
                "B0": 56.40817901234568,
                "M4": 59.467592592592595,
                "S": 61.92515432098765,
                "S0": 58.692129629629626
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    61.111111111111114,
                    63.71527777777778,
                    64.40972222222223,
                    63.888888888888886,
                    63.020833333333336
                  ],
                  [
                    51.388888888888886,
                    52.083333333333336,
                    47.395833333333336,
                    48.611111111111114,
                    50.34722222222222
                  ],
                  [
                    78.29861111111111,
                    78.29861111111111,
                    79.86111111111111,
                    77.08333333333333,
                    77.08333333333333
                  ],
                  [
                    56.770833333333336,
                    53.47222222222222,
                    57.11805555555556,
                    55.38194444444444,
                    55.38194444444444
                  ],
                  [
                    56.076388888888886,
                    57.986111111111114,
                    54.6875,
                    57.291666666666664,
                    55.729166666666664
                  ],
                  [
                    49.479166666666664,
                    51.041666666666664,
                    50.69444444444444,
                    49.826388888888886,
                    51.5625
                  ],
                  [
                    72.04861111111111,
                    71.52777777777777,
                    72.22222222222223,
                    69.61805555555556,
                    73.26388888888889
                  ],
                  [
                    71.70138888888889,
                    71.00694444444444,
                    70.13888888888889,
                    71.52777777777777,
                    72.56944444444444
                  ],
                  [
                    63.888888888888886,
                    66.84027777777777,
                    61.979166666666664,
                    64.23611111111111,
                    64.93055555555556
                  ]
                ],
                "B0": [
                  [
                    64.40972222222223,
                    63.541666666666664,
                    64.75694444444444,
                    64.0625,
                    64.0625
                  ],
                  [
                    40.625,
                    40.104166666666664,
                    41.31944444444444,
                    38.541666666666664,
                    40.625
                  ],
                  [
                    79.16666666666667,
                    77.43055555555556,
                    79.86111111111111,
                    78.81944444444444,
                    75.69444444444444
                  ],
                  [
                    47.74305555555556,
                    50.69444444444444,
                    46.875,
                    49.13194444444444,
                    46.875
                  ],
                  [
                    43.40277777777778,
                    41.84027777777778,
                    43.576388888888886,
                    45.486111111111114,
                    45.3125
                  ],
                  [
                    44.09722222222222,
                    38.888888888888886,
                    39.583333333333336,
                    41.31944444444444,
                    40.451388888888886
                  ],
                  [
                    55.38194444444444,
                    55.38194444444444,
                    56.59722222222222,
                    54.166666666666664,
                    54.513888888888886
                  ],
                  [
                    69.61805555555556,
                    68.22916666666667,
                    66.49305555555556,
                    71.70138888888889,
                    68.22916666666667
                  ],
                  [
                    68.22916666666667,
                    66.49305555555556,
                    68.22916666666667,
                    67.70833333333333,
                    69.09722222222223
                  ]
                ],
                "M4": [
                  [
                    62.5,
                    63.541666666666664,
                    61.458333333333336,
                    64.75694444444444,
                    60.763888888888886
                  ],
                  [
                    43.576388888888886,
                    48.611111111111114,
                    45.138888888888886,
                    45.833333333333336,
                    47.74305555555556
                  ],
                  [
                    79.16666666666667,
                    76.21527777777777,
                    78.47222222222223,
                    76.38888888888889,
                    79.16666666666667
                  ],
                  [
                    51.90972222222222,
                    50.69444444444444,
                    50.86805555555556,
                    51.736111111111114,
                    52.951388888888886
                  ],
                  [
                    45.65972222222222,
                    50.69444444444444,
                    44.09722222222222,
                    47.916666666666664,
                    48.611111111111114
                  ],
                  [
                    46.701388888888886,
                    50.173611111111114,
                    47.22222222222222,
                    46.00694444444444,
                    45.3125
                  ],
                  [
                    68.22916666666667,
                    69.09722222222223,
                    70.3125,
                    67.36111111111111,
                    66.49305555555556
                  ],
                  [
                    71.00694444444444,
                    68.05555555555556,
                    69.79166666666667,
                    73.09027777777777,
                    69.61805555555556
                  ],
                  [
                    63.36805555555556,
                    63.541666666666664,
                    65.27777777777777,
                    63.36805555555556,
                    63.541666666666664
                  ]
                ],
                "S": [
                  [
                    66.66666666666667,
                    67.36111111111111,
                    64.40972222222223,
                    64.93055555555556,
                    63.888888888888886
                  ],
                  [
                    54.166666666666664,
                    51.21527777777778,
                    48.611111111111114,
                    47.916666666666664,
                    48.611111111111114
                  ],
                  [
                    72.56944444444444,
                    75.52083333333333,
                    77.77777777777777,
                    74.82638888888889,
                    75.34722222222223
                  ],
                  [
                    55.90277777777778,
                    54.513888888888886,
                    50.86805555555556,
                    56.94444444444444,
                    52.77777777777778
                  ],
                  [
                    55.729166666666664,
                    55.55555555555556,
                    60.06944444444444,
                    57.11805555555556,
                    55.03472222222222
                  ],
                  [
                    47.916666666666664,
                    51.388888888888886,
                    46.701388888888886,
                    46.701388888888886,
                    49.479166666666664
                  ],
                  [
                    72.91666666666667,
                    73.4375,
                    72.56944444444444,
                    70.13888888888889,
                    71.00694444444444
                  ],
                  [
                    70.83333333333333,
                    72.91666666666667,
                    72.22222222222223,
                    72.74305555555556,
                    71.35416666666667
                  ],
                  [
                    64.0625,
                    61.63194444444444,
                    61.28472222222222,
                    64.0625,
                    64.93055555555556
                  ]
                ],
                "S0": [
                  [
                    66.66666666666667,
                    68.57638888888889,
                    70.48611111111111,
                    67.01388888888889,
                    67.70833333333333
                  ],
                  [
                    44.44444444444444,
                    44.09722222222222,
                    42.1875,
                    42.88194444444444,
                    43.576388888888886
                  ],
                  [
                    77.43055555555556,
                    80.38194444444444,
                    79.51388888888889,
                    79.6875,
                    78.99305555555556
                  ],
                  [
                    53.81944444444444,
                    52.43055555555556,
                    52.25694444444444,
                    51.736111111111114,
                    51.90972222222222
                  ],
                  [
                    41.84027777777778,
                    43.40277777777778,
                    42.013888888888886,
                    43.40277777777778,
                    44.61805555555556
                  ],
                  [
                    43.229166666666664,
                    40.97222222222222,
                    41.49305555555556,
                    41.31944444444444,
                    41.666666666666664
                  ],
                  [
                    60.763888888888886,
                    62.326388888888886,
                    62.326388888888886,
                    59.375,
                    59.375
                  ],
                  [
                    73.09027777777777,
                    73.26388888888889,
                    70.65972222222223,
                    68.22916666666667,
                    71.52777777777777
                  ],
                  [
                    67.70833333333333,
                    71.52777777777777,
                    67.01388888888889,
                    65.45138888888889,
                    68.75
                  ]
                ]
              },
              "contrasts": {
                "A-B0": {
                  "average_pp": 5.960648148148148,
                  "by_person": [
                    -0.9375,
                    9.722222222222221,
                    -0.06944444444444445,
                    7.361111111111111,
                    12.430555555555555,
                    9.652777777777779,
                    16.52777777777778,
                    2.5347222222222223,
                    -3.576388888888889
                  ],
                  "by_seed": [
                    5.343364197530864,
                    7.040895061728395,
                    5.690586419753086,
                    5.169753086419753,
                    6.558641975308642
                  ],
                  "leave_one_min": 4.639756944444445,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -3.576388888888889
                },
                "A-M4": {
                  "auc_pp": 1.4354888260173908,
                  "average_pp": 2.9012345679012346,
                  "balanced_pp": 2.9012345679012346,
                  "by_person": [
                    0.625,
                    3.7847222222222223,
                    0.24305555555555555,
                    3.9930555555555554,
                    8.958333333333334,
                    3.4375,
                    3.4375,
                    1.0763888888888888,
                    0.5555555555555556
                  ],
                  "by_seed": [
                    3.1828703703703702,
                    2.816358024691358,
                    2.8742283950617282,
                    2.334104938271605,
                    3.298611111111111
                  ],
                  "cross_delta": -281,
                  "directional_count_delta": [
                    93,
                    -374
                  ],
                  "directional_pp": [
                    0.7175925925925926,
                    -2.8858024691358026
                  ],
                  "guard": true,
                  "leave_one_min": 2.1440972222222223,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 9,
                  "positive_seeds": 5,
                  "right_to_wrong": 1806,
                  "worst": 0.24305555555555555,
                  "wrong_to_right": 2558
                },
                "A-S": {
                  "auc_pp": 0.05740597850935103,
                  "average_pp": 0.44367283950617287,
                  "balanced_pp": 0.44367283950617287,
                  "by_person": [
                    -2.2222222222222223,
                    -0.1388888888888889,
                    2.9166666666666665,
                    1.4236111111111112,
                    -0.3472222222222222,
                    2.0833333333333335,
                    -0.2777777777777778,
                    -0.625,
                    1.1805555555555556
                  ],
                  "by_seed": [
                    0.0,
                    0.2700617283950617,
                    0.44367283950617287,
                    0.23148148148148148,
                    1.2731481481481481
                  ],
                  "cross_delta": -121,
                  "directional_count_delta": [
                    -35,
                    -86
                  ],
                  "directional_pp": [
                    -0.2700617283950617,
                    -0.6635802469135802
                  ],
                  "guard": true,
                  "leave_one_min": 0.1345486111111111,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 4,
                  "positive_seeds": 4,
                  "right_to_wrong": 1645,
                  "worst": -2.2222222222222223,
                  "wrong_to_right": 1760
                },
                "A-S0": {
                  "average_pp": 3.6766975308641974,
                  "by_person": [
                    -4.861111111111111,
                    6.527777777777778,
                    -1.0763888888888888,
                    3.1944444444444446,
                    13.29861111111111,
                    8.784722222222221,
                    10.902777777777779,
                    0.034722222222222224,
                    -3.7152777777777777
                  ],
                  "by_seed": [
                    3.5300925925925926,
                    3.2214506172839505,
                    3.3950617283950617,
                    4.263117283950617,
                    3.9737654320987654
                  ],
                  "leave_one_min": 2.4739583333333335,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -4.861111111111111
                },
                "M4-B0": {
                  "average_pp": 3.059413580246914,
                  "by_person": [
                    -1.5625,
                    5.9375,
                    -0.3125,
                    3.3680555555555554,
                    3.4722222222222223,
                    6.215277777777778,
                    13.090277777777779,
                    1.4583333333333333,
                    -4.131944444444445
                  ],
                  "by_seed": [
                    2.1604938271604937,
                    4.224537037037037,
                    2.816358024691358,
                    2.8356481481481484,
                    3.260030864197531
                  ],
                  "leave_one_min": 1.8055555555555556,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -4.131944444444445
                },
                "M4-S0": {
                  "average_pp": 0.7754629629629629,
                  "by_person": [
                    -5.486111111111111,
                    2.7430555555555554,
                    -1.3194444444444444,
                    -0.7986111111111112,
                    4.340277777777778,
                    5.347222222222222,
                    7.465277777777778,
                    -1.0416666666666667,
                    -4.270833333333333
                  ],
                  "by_seed": [
                    0.3472222222222222,
                    0.4050925925925926,
                    0.5208333333333334,
                    1.9290123456790123,
                    0.6751543209876543
                  ],
                  "leave_one_min": -0.06076388888888889,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "worst": -5.486111111111111
                },
                "S-B0": {
                  "average_pp": 5.5169753086419755,
                  "by_person": [
                    1.2847222222222223,
                    9.86111111111111,
                    -2.986111111111111,
                    5.9375,
                    12.777777777777779,
                    7.569444444444445,
                    16.805555555555557,
                    3.1597222222222223,
                    -4.756944444444445
                  ],
                  "by_seed": [
                    5.343364197530864,
                    6.770833333333333,
                    5.246913580246914,
                    4.938271604938271,
                    5.285493827160494
                  ],
                  "leave_one_min": 4.105902777777778,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "worst": -4.756944444444445
                },
                "S-M4": {
                  "auc_pp": 1.3780828475080398,
                  "average_pp": 2.4575617283950617,
                  "balanced_pp": 2.4575617283950617,
                  "by_person": [
                    2.8472222222222223,
                    3.923611111111111,
                    -2.673611111111111,
                    2.5694444444444446,
                    9.305555555555555,
                    1.3541666666666667,
                    3.7152777777777777,
                    1.7013888888888888,
                    -0.625
                  ],
                  "by_seed": [
                    3.1828703703703702,
                    2.5462962962962963,
                    2.4305555555555554,
                    2.1026234567901234,
                    2.025462962962963
                  ],
                  "cross_delta": -160,
                  "directional_count_delta": [
                    128,
                    -288
                  ],
                  "directional_pp": [
                    0.9876543209876543,
                    -2.2222222222222223
                  ],
                  "guard": true,
                  "leave_one_min": 1.6015625,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 2376,
                  "worst": -2.673611111111111,
                  "wrong_to_right": 3013
                },
                "S-S0": {
                  "average_pp": 3.2330246913580245,
                  "by_person": [
                    -2.638888888888889,
                    6.666666666666667,
                    -3.9930555555555554,
                    1.7708333333333333,
                    13.645833333333334,
                    6.701388888888889,
                    11.180555555555555,
                    0.6597222222222222,
                    -4.895833333333333
                  ],
                  "by_seed": [
                    3.5300925925925926,
                    2.951388888888889,
                    2.951388888888889,
                    4.031635802469136,
                    2.700617283950617
                  ],
                  "leave_one_min": 1.9314236111111112,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -4.895833333333333
                }
              },
              "dataset": "BNCI2014001",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 20.478323300679524,
                      "train_acc": 0.7786231884057969,
                      "train_loss": 2.6209122923598898,
                      "val_acc": 0.7707375478927203,
                      "val_ce_original": 0.6568825859935195
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 20.18672409481472,
                        "train_acc": 0.5664468599033816,
                        "train_loss": 4.293102081077766,
                        "val_acc": 0.597624521072797,
                        "val_ce_original": 0.9981480235523648
                      },
                      "11-20": {
                        "gradient_l2": 22.876617196400957,
                        "train_acc": 0.6873713768115942,
                        "train_loss": 3.4553370624849165,
                        "val_acc": 0.6929430076628352,
                        "val_ce_original": 0.8052120572990842
                      },
                      "21-30": {
                        "gradient_l2": 22.550493344200984,
                        "train_acc": 0.7201461352657005,
                        "train_loss": 3.175914105382459,
                        "val_acc": 0.7175598659003832,
                        "val_ce_original": 0.7485700738893616
                      },
                      "81-90": {
                        "gradient_l2": 21.309838326772052,
                        "train_acc": 0.7771654589371981,
                        "train_loss": 2.6264143244425457,
                        "val_acc": 0.7546599616858237,
                        "val_ce_original": 0.6706113279020344
                      },
                      "91-100": {
                        "gradient_l2": 21.08409017986721,
                        "train_acc": 0.780854468599034,
                        "train_loss": 2.589033243181148,
                        "val_acc": 0.7559506704980843,
                        "val_ce_original": 0.6686423636520351
                      }
                    }
                  },
                  "M4": {
                    "selected": {
                      "gradient_l2": 19.038584815131294,
                      "train_acc": 0.7365519323671499,
                      "train_loss": 2.7983352018042087,
                      "val_acc": 0.7481321839080459,
                      "val_ce_original": 0.7188562228944565
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.444002297719315,
                        "train_acc": 0.5315748792270532,
                        "train_loss": 4.393926319363473,
                        "val_acc": 0.5707878352490421,
                        "val_ce_original": 1.054505639747337
                      },
                      "11-20": {
                        "gradient_l2": 19.991906831529402,
                        "train_acc": 0.6432977053140095,
                        "train_loss": 3.6094887780960487,
                        "val_acc": 0.6684841954022989,
                        "val_ce_original": 0.8695773308762801
                      },
                      "21-30": {
                        "gradient_l2": 19.87353438483344,
                        "train_acc": 0.6741159420289855,
                        "train_loss": 3.3502464080130916,
                        "val_acc": 0.6910344827586208,
                        "val_ce_original": 0.8171882237681637
                      },
                      "81-90": {
                        "gradient_l2": 19.907862305111355,
                        "train_acc": 0.7346944444444446,
                        "train_loss": 2.8010928014366105,
                        "val_acc": 0.7321168582375479,
                        "val_ce_original": 0.7310965110284311
                      },
                      "91-100": {
                        "gradient_l2": 19.773269935184057,
                        "train_acc": 0.7395247584541063,
                        "train_loss": 2.762537939100887,
                        "val_acc": 0.7331944444444444,
                        "val_ce_original": 0.7264157742703402
                      }
                    }
                  },
                  "S": {
                    "selected": {
                      "gradient_l2": 25.709965091281468,
                      "train_acc": 0.7840519323671498,
                      "train_loss": 2.2844894569952374,
                      "val_acc": 0.7655651340996168,
                      "val_ce_original": 0.6664737691040392
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.023582331339522,
                        "train_acc": 0.5633786231884058,
                        "train_loss": 4.133084624115078,
                        "val_acc": 0.5907950191570881,
                        "val_ce_original": 1.0122840996362545
                      },
                      "11-20": {
                        "gradient_l2": 30.83516024695502,
                        "train_acc": 0.6867083333333334,
                        "train_loss": 3.189149825477051,
                        "val_acc": 0.6872198275862069,
                        "val_ce_original": 0.8187019049194125
                      },
                      "21-30": {
                        "gradient_l2": 29.631631240844733,
                        "train_acc": 0.7212826086956522,
                        "train_loss": 2.8762898150029312,
                        "val_acc": 0.709956896551724,
                        "val_ce_original": 0.7616349253875238
                      },
                      "81-90": {
                        "gradient_l2": 26.309942936367463,
                        "train_acc": 0.7820458937198069,
                        "train_loss": 2.290541783589513,
                        "val_acc": 0.7488984674329503,
                        "val_ce_original": 0.6799744259074882
                      },
                      "91-100": {
                        "gradient_l2": 25.732128770616317,
                        "train_acc": 0.786324275362319,
                        "train_loss": 2.24782088926012,
                        "val_acc": 0.7509913793103448,
                        "val_ce_original": 0.6775009453296662
                      }
                    }
                  }
                }
              },
              "profiles": {
                "A": {
                  "abs_detail_slot1": 0.20015883616007066,
                  "abs_detail_slot2": 0.19776406255868087,
                  "abs_detail_slot3": 0.18133620659959512,
                  "abs_detail_slot4": 0.18589034731765422,
                  "abs_detail_slot5": 0.792480875681428,
                  "abs_detail_slot6": 0.34040230475785904,
                  "abs_detail_slot7": 0.28458029822895753,
                  "abs_detail_slot8": 0.2279994599674179,
                  "accuracy": 62.36882716049383,
                  "balanced": 62.36882716049383,
                  "called_0": 22.604166666666668,
                  "called_1": 25.44753086419753,
                  "called_2": 26.63966049382716,
                  "called_3": 25.308641975308642,
                  "confusion": [
                    [
                      3906,
                      745,
                      1044,
                      785
                    ],
                    [
                      595,
                      4063,
                      977,
                      845
                    ],
                    [
                      728,
                      877,
                      4071,
                      804
                    ],
                    [
                      630,
                      911,
                      813,
                      4126
                    ]
                  ],
                  "detail_margin_slot1": 0.0014272045320987369,
                  "detail_margin_slot2": -0.011416775759666669,
                  "detail_margin_slot3": -0.011160079744081829,
                  "detail_margin_slot4": -0.008688029097040736,
                  "detail_margin_slot5": 0.2222113129473341,
                  "detail_margin_slot6": 0.013086612019344648,
                  "detail_margin_slot7": 0.013999033673161139,
                  "detail_margin_slot8": -0.006378381498339537,
                  "full_group_auc": 84.14887688614542,
                  "hands_out": 3651,
                  "main_accuracy": 58.69598765432099,
                  "main_group_auc": 83.45475394375856,
                  "main_pair_auc": 88.61938085848195,
                  "max_fit_mib": 1345,
                  "max_observed_fit_mib": 1345,
                  "median_fit_seconds": 424.526,
                  "nll": 1.0954727243072355,
                  "others_in": 3146,
                  "pair_auc": 90.52235153749429,
                  "per_seed": [
                    {
                      "accuracy": 62.3070987654321,
                      "balanced": 62.3070987654321,
                      "full_group_auc": 84.43153077846364,
                      "main_accuracy": 57.73533950617284,
                      "main_group_auc": 83.61799661351165,
                      "main_pair_auc": 88.76743255601279,
                      "pair_auc": 90.63455575560128
                    },
                    {
                      "accuracy": 62.885802469135804,
                      "balanced": 62.885802469135804,
                      "full_group_auc": 84.31820130315502,
                      "main_accuracy": 59.72222222222222,
                      "main_group_auc": 84.15289566186557,
                      "main_pair_auc": 89.08947045038866,
                      "pair_auc": 90.76646090534979
                    },
                    {
                      "accuracy": 62.05632716049383,
                      "balanced": 62.05632716049383,
                      "full_group_auc": 83.61906828703702,
                      "main_accuracy": 58.58410493827161,
                      "main_group_auc": 82.6672882373114,
                      "main_pair_auc": 88.4076181698674,
                      "pair_auc": 90.36360096593508
                    },
                    {
                      "accuracy": 61.94058641975309,
                      "balanced": 61.94058641975309,
                      "full_group_auc": 84.06542031035664,
                      "main_accuracy": 58.50694444444444,
                      "main_group_auc": 83.38236239711935,
                      "main_pair_auc": 88.32429555326934,
                      "pair_auc": 90.47487640032007
                    },
                    {
                      "accuracy": 62.65432098765432,
                      "balanced": 62.65432098765432,
                      "full_group_auc": 84.3101637517147,
                      "main_accuracy": 58.93132716049383,
                      "main_group_auc": 83.45322680898491,
                      "main_pair_auc": 88.50808756287151,
                      "pair_auc": 90.3722636602652
                    }
                  ],
                  "pred_change_pct": 21.064814814814813,
                  "recall_0": 60.27777777777778,
                  "recall_1": 62.70061728395062,
                  "recall_2": 62.824074074074076,
                  "recall_3": 63.67283950617284,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 2957
                },
                "M4": {
                  "abs_detail_slot1": 0.0,
                  "abs_detail_slot2": 0.0,
                  "abs_detail_slot3": 0.0,
                  "abs_detail_slot4": 0.0,
                  "abs_detail_slot5": 0.0,
                  "abs_detail_slot6": 0.0,
                  "abs_detail_slot7": 0.0,
                  "abs_detail_slot8": 0.0,
                  "accuracy": 59.467592592592595,
                  "balanced": 59.467592592592595,
                  "called_0": 24.39429012345679,
                  "called_1": 25.459104938271604,
                  "called_2": 26.608796296296298,
                  "called_3": 23.53780864197531,
                  "confusion": [
                    [
                      3925,
                      851,
                      1002,
                      702
                    ],
                    [
                      770,
                      3856,
                      1079,
                      775
                    ],
                    [
                      870,
                      959,
                      3830,
                      821
                    ],
                    [
                      758,
                      933,
                      986,
                      3803
                    ]
                  ],
                  "detail_margin_slot1": 0.0,
                  "detail_margin_slot2": 0.0,
                  "detail_margin_slot3": 0.0,
                  "detail_margin_slot4": 0.0,
                  "detail_margin_slot5": 0.0,
                  "detail_margin_slot6": 0.0,
                  "detail_margin_slot7": 0.0,
                  "detail_margin_slot8": 0.0,
                  "full_group_auc": 83.4714988425926,
                  "hands_out": 3558,
                  "main_accuracy": 59.467592592592595,
                  "main_group_auc": 83.4714988425926,
                  "main_pair_auc": 89.0868627114769,
                  "max_fit_mib": 1333,
                  "max_observed_fit_mib": 1333,
                  "median_fit_seconds": 354.32,
                  "nll": 1.1297124344455585,
                  "others_in": 3520,
                  "pair_auc": 89.0868627114769,
                  "per_seed": [
                    {
                      "accuracy": 59.12422839506173,
                      "balanced": 59.12422839506173,
                      "full_group_auc": 83.61330804183814,
                      "main_accuracy": 59.12422839506173,
                      "main_group_auc": 83.61330804183814,
                      "main_pair_auc": 89.24879258116141,
                      "pair_auc": 89.24879258116141
                    },
                    {
                      "accuracy": 60.06944444444444,
                      "balanced": 60.06944444444444,
                      "full_group_auc": 83.7164566186557,
                      "main_accuracy": 60.06944444444444,
                      "main_group_auc": 83.7164566186557,
                      "main_pair_auc": 89.12697902377687,
                      "pair_auc": 89.12697902377687
                    },
                    {
                      "accuracy": 59.1820987654321,
                      "balanced": 59.1820987654321,
                      "full_group_auc": 82.93842163923183,
                      "main_accuracy": 59.1820987654321,
                      "main_group_auc": 82.93842163923183,
                      "main_pair_auc": 89.08964906264288,
                      "pair_auc": 89.08964906264288
                    },
                    {
                      "accuracy": 59.60648148148148,
                      "balanced": 59.60648148148148,
                      "full_group_auc": 83.50493505658437,
                      "main_accuracy": 59.60648148148148,
                      "main_group_auc": 83.50493505658437,
                      "main_pair_auc": 89.00846979309556,
                      "pair_auc": 89.00846979309556
                    },
                    {
                      "accuracy": 59.35570987654321,
                      "balanced": 59.35570987654321,
                      "full_group_auc": 83.58437285665295,
                      "main_accuracy": 59.35570987654321,
                      "main_group_auc": 83.58437285665295,
                      "main_pair_auc": 88.96042309670783,
                      "pair_auc": 88.96042309670783
                    }
                  ],
                  "pred_change_pct": 0.0,
                  "recall_0": 60.57098765432099,
                  "recall_1": 59.50617283950617,
                  "recall_2": 59.10493827160494,
                  "recall_3": 58.68827160493827,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 3428
                },
                "S": {
                  "abs_detail_slot1": 0.2284717367425017,
                  "abs_detail_slot2": 0.22007305524591317,
                  "abs_detail_slot3": 0.20758926266152694,
                  "abs_detail_slot4": 0.22117983749491682,
                  "abs_detail_slot5": 1.1184694986173176,
                  "abs_detail_slot6": 0.5337325691964419,
                  "abs_detail_slot7": 0.36360422931491454,
                  "abs_detail_slot8": 0.29389024116843365,
                  "accuracy": 61.92515432098765,
                  "balanced": 61.92515432098765,
                  "called_0": 22.34182098765432,
                  "called_1": 25.906635802469136,
                  "called_2": 26.300154320987655,
                  "called_3": 25.45138888888889,
                  "confusion": [
                    [
                      3882,
                      781,
                      979,
                      838
                    ],
                    [
                      535,
                      4076,
                      990,
                      879
                    ],
                    [
                      735,
                      886,
                      4036,
                      823
                    ],
                    [
                      639,
                      972,
                      812,
                      4057
                    ]
                  ],
                  "detail_margin_slot1": -0.002756992626774938,
                  "detail_margin_slot2": -0.014335016272647364,
                  "detail_margin_slot3": -0.012397420194943594,
                  "detail_margin_slot4": -0.01241470126112005,
                  "detail_margin_slot5": 0.2771745329735708,
                  "detail_margin_slot6": 0.049277621040121004,
                  "detail_margin_slot7": 0.020703226912706776,
                  "detail_margin_slot8": -0.0040032799286270505,
                  "full_group_auc": 83.57470100308642,
                  "hands_out": 3686,
                  "main_accuracy": 55.33179012345679,
                  "main_group_auc": 81.2098658264746,
                  "main_pair_auc": 86.39556898719707,
                  "max_fit_mib": 1345,
                  "max_observed_fit_mib": 1345,
                  "median_fit_seconds": 406.366,
                  "nll": 1.1192132275062159,
                  "others_in": 3232,
                  "pair_auc": 90.46494555898494,
                  "per_seed": [
                    {
                      "accuracy": 62.3070987654321,
                      "balanced": 62.3070987654321,
                      "full_group_auc": 84.29743762860082,
                      "main_accuracy": 55.844907407407405,
                      "main_group_auc": 81.82254158093278,
                      "main_pair_auc": 86.84708290466392,
                      "pair_auc": 90.87184213534522
                    },
                    {
                      "accuracy": 62.61574074074074,
                      "balanced": 62.61574074074074,
                      "full_group_auc": 83.71431327160494,
                      "main_accuracy": 56.59722222222222,
                      "main_group_auc": 81.44491062242798,
                      "main_pair_auc": 86.42395047439415,
                      "pair_auc": 90.37851508916326
                    },
                    {
                      "accuracy": 61.61265432098765,
                      "balanced": 61.61265432098765,
                      "full_group_auc": 83.7380240483539,
                      "main_accuracy": 54.22453703703704,
                      "main_group_auc": 81.10545803326474,
                      "main_pair_auc": 86.17076760402377,
                      "pair_auc": 90.4326346021948
                    },
                    {
                      "accuracy": 61.70910493827161,
                      "balanced": 61.70910493827161,
                      "full_group_auc": 83.03768539951989,
                      "main_accuracy": 55.94135802469136,
                      "main_group_auc": 81.17310742455419,
                      "main_pair_auc": 86.37152777777777,
                      "pair_auc": 90.53801583219021
                    },
                    {
                      "accuracy": 61.38117283950617,
                      "balanced": 61.38117283950617,
                      "full_group_auc": 83.08604466735255,
                      "main_accuracy": 54.050925925925924,
                      "main_group_auc": 80.5033114711934,
                      "main_pair_auc": 86.16451617512575,
                      "pair_auc": 90.1037201360311
                    }
                  ],
                  "pred_change_pct": 30.79861111111111,
                  "recall_0": 59.907407407407405,
                  "recall_1": 62.901234567901234,
                  "recall_2": 62.28395061728395,
                  "recall_3": 62.608024691358025,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 2951
                }
              }
            },
            "BNCI2014002": {
              "arm_means_pct": {
                "A": 69.8125,
                "B0": 67.26785714285714,
                "M4": 69.35714285714286,
                "S": 70.08928571428571,
                "S0": 69.1875
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    49.375,
                    52.5,
                    52.5,
                    53.125,
                    50.625
                  ],
                  [
                    78.75,
                    78.125,
                    78.125,
                    78.125,
                    78.125
                  ],
                  [
                    81.875,
                    79.375,
                    75.625,
                    76.25,
                    76.25
                  ],
                  [
                    83.125,
                    90.0,
                    80.0,
                    81.875,
                    85.0
                  ],
                  [
                    61.25,
                    63.75,
                    65.625,
                    64.375,
                    65.0
                  ],
                  [
                    73.75,
                    74.375,
                    72.5,
                    73.125,
                    76.875
                  ],
                  [
                    90.625,
                    91.25,
                    90.625,
                    92.5,
                    88.75
                  ],
                  [
                    59.375,
                    58.75,
                    60.625,
                    55.625,
                    59.375
                  ],
                  [
                    95.625,
                    94.375,
                    94.375,
                    92.5,
                    95.0
                  ],
                  [
                    63.125,
                    69.375,
                    66.25,
                    64.375,
                    66.25
                  ],
                  [
                    73.125,
                    67.5,
                    68.125,
                    68.75,
                    71.25
                  ],
                  [
                    61.875,
                    59.375,
                    61.25,
                    58.75,
                    60.0
                  ],
                  [
                    58.75,
                    54.375,
                    57.5,
                    58.75,
                    56.875
                  ],
                  [
                    52.5,
                    50.625,
                    49.375,
                    48.125,
                    51.875
                  ]
                ],
                "B0": [
                  [
                    48.75,
                    51.875,
                    56.25,
                    48.125,
                    52.5
                  ],
                  [
                    83.75,
                    81.25,
                    81.25,
                    83.125,
                    79.375
                  ],
                  [
                    72.5,
                    76.875,
                    87.5,
                    77.5,
                    65.0
                  ],
                  [
                    78.75,
                    76.875,
                    68.125,
                    76.25,
                    75.0
                  ],
                  [
                    61.875,
                    74.375,
                    66.875,
                    69.375,
                    61.875
                  ],
                  [
                    76.875,
                    69.375,
                    72.5,
                    74.375,
                    74.375
                  ],
                  [
                    89.375,
                    90.625,
                    86.25,
                    87.5,
                    90.0
                  ],
                  [
                    58.125,
                    53.125,
                    54.375,
                    56.25,
                    55.0
                  ],
                  [
                    73.75,
                    81.25,
                    76.25,
                    74.375,
                    79.375
                  ],
                  [
                    61.875,
                    59.375,
                    66.25,
                    63.75,
                    64.375
                  ],
                  [
                    67.5,
                    73.75,
                    76.25,
                    70.625,
                    66.875
                  ],
                  [
                    65.0,
                    61.25,
                    57.5,
                    60.625,
                    55.0
                  ],
                  [
                    54.375,
                    58.125,
                    54.375,
                    53.75,
                    56.875
                  ],
                  [
                    47.5,
                    45.625,
                    47.5,
                    46.25,
                    46.25
                  ]
                ],
                "M4": [
                  [
                    50.0,
                    50.0,
                    49.375,
                    50.0,
                    50.0
                  ],
                  [
                    78.75,
                    72.5,
                    74.375,
                    74.375,
                    78.75
                  ],
                  [
                    77.5,
                    80.625,
                    65.625,
                    77.5,
                    83.125
                  ],
                  [
                    78.75,
                    86.875,
                    85.0,
                    86.875,
                    86.25
                  ],
                  [
                    61.25,
                    58.125,
                    66.875,
                    61.875,
                    66.875
                  ],
                  [
                    73.125,
                    73.75,
                    74.375,
                    74.375,
                    76.25
                  ],
                  [
                    95.625,
                    94.375,
                    93.75,
                    89.375,
                    95.0
                  ],
                  [
                    56.25,
                    56.25,
                    57.5,
                    55.625,
                    56.875
                  ],
                  [
                    95.625,
                    93.125,
                    94.375,
                    93.125,
                    93.75
                  ],
                  [
                    65.625,
                    72.5,
                    65.0,
                    63.125,
                    65.625
                  ],
                  [
                    69.375,
                    74.375,
                    76.25,
                    74.375,
                    74.375
                  ],
                  [
                    61.25,
                    56.875,
                    62.5,
                    53.75,
                    55.0
                  ],
                  [
                    53.125,
                    53.75,
                    53.75,
                    54.375,
                    53.75
                  ],
                  [
                    51.25,
                    51.25,
                    50.0,
                    50.0,
                    50.0
                  ]
                ],
                "S": [
                  [
                    50.0,
                    51.25,
                    52.5,
                    50.0,
                    50.625
                  ],
                  [
                    78.75,
                    78.125,
                    76.875,
                    74.375,
                    80.0
                  ],
                  [
                    78.75,
                    79.375,
                    80.625,
                    80.0,
                    83.125
                  ],
                  [
                    83.125,
                    83.125,
                    78.75,
                    85.0,
                    85.625
                  ],
                  [
                    63.125,
                    63.75,
                    58.75,
                    61.875,
                    60.0
                  ],
                  [
                    75.625,
                    76.875,
                    73.125,
                    75.625,
                    75.625
                  ],
                  [
                    90.625,
                    88.125,
                    91.875,
                    83.125,
                    91.875
                  ],
                  [
                    59.375,
                    60.625,
                    61.25,
                    58.75,
                    59.375
                  ],
                  [
                    95.0,
                    95.0,
                    95.0,
                    93.125,
                    95.625
                  ],
                  [
                    68.75,
                    73.75,
                    63.75,
                    66.875,
                    65.625
                  ],
                  [
                    70.625,
                    69.375,
                    76.875,
                    72.5,
                    72.5
                  ],
                  [
                    61.25,
                    62.5,
                    60.625,
                    63.75,
                    58.125
                  ],
                  [
                    53.75,
                    56.875,
                    53.125,
                    59.375,
                    56.875
                  ],
                  [
                    51.875,
                    49.375,
                    48.75,
                    51.25,
                    55.0
                  ]
                ],
                "S0": [
                  [
                    48.75,
                    50.0,
                    49.375,
                    49.375,
                    49.375
                  ],
                  [
                    81.875,
                    81.25,
                    83.125,
                    80.0,
                    82.5
                  ],
                  [
                    88.75,
                    80.625,
                    73.125,
                    87.5,
                    83.125
                  ],
                  [
                    86.25,
                    88.75,
                    80.625,
                    83.75,
                    90.625
                  ],
                  [
                    63.75,
                    65.0,
                    56.875,
                    63.75,
                    65.0
                  ],
                  [
                    77.5,
                    78.125,
                    75.0,
                    71.25,
                    76.875
                  ],
                  [
                    91.875,
                    93.125,
                    85.0,
                    78.75,
                    89.375
                  ],
                  [
                    54.375,
                    58.75,
                    58.125,
                    57.5,
                    57.5
                  ],
                  [
                    86.875,
                    86.875,
                    86.25,
                    90.0,
                    74.375
                  ],
                  [
                    61.25,
                    63.75,
                    60.625,
                    58.75,
                    61.25
                  ],
                  [
                    74.375,
                    75.0,
                    78.125,
                    75.0,
                    69.375
                  ],
                  [
                    65.0,
                    60.0,
                    60.625,
                    61.25,
                    58.75
                  ],
                  [
                    56.875,
                    53.75,
                    55.0,
                    55.0,
                    58.75
                  ],
                  [
                    45.0,
                    48.75,
                    51.25,
                    48.75,
                    46.25
                  ]
                ]
              },
              "contrasts": {
                "A-B0": {
                  "average_pp": 2.544642857142857,
                  "by_person": [
                    0.125,
                    -3.5,
                    2.0,
                    9.0,
                    -2.875,
                    0.625,
                    2.0,
                    3.375,
                    17.375,
                    2.75,
                    -1.25,
                    0.375,
                    1.75,
                    3.875
                  ],
                  "by_seed": [
                    3.080357142857143,
                    2.142857142857143,
                    1.5178571428571428,
                    1.7410714285714286,
                    4.241071428571429
                  ],
                  "leave_one_min": 1.4038461538461537,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 11,
                  "positive_seeds": 5,
                  "worst": -3.5
                },
                "A-M4": {
                  "auc_pp": -0.17544642857143344,
                  "average_pp": 0.45535714285714285,
                  "balanced_pp": 0.45535714285714285,
                  "by_person": [
                    1.75,
                    2.5,
                    1.0,
                    -0.75,
                    1.0,
                    -0.25,
                    -2.875,
                    2.25,
                    0.375,
                    -0.5,
                    -4.0,
                    2.375,
                    3.5,
                    0.0
                  ],
                  "by_seed": [
                    1.1160714285714286,
                    0.6696428571428571,
                    0.26785714285714285,
                    0.5357142857142857,
                    -0.3125
                  ],
                  "leave_one_min": 0.22115384615384615,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 4,
                  "right_to_wrong": 586,
                  "worst": -4.0,
                  "wrong_to_right": 637
                },
                "A-S": {
                  "auc_pp": -0.17767857142857224,
                  "average_pp": -0.2767857142857143,
                  "balanced_pp": -0.2767857142857143,
                  "by_person": [
                    0.75,
                    0.625,
                    -2.5,
                    0.875,
                    2.5,
                    -1.25,
                    1.625,
                    -1.125,
                    -0.375,
                    -1.875,
                    -2.625,
                    -1.0,
                    1.25,
                    -0.75
                  ],
                  "by_seed": [
                    0.17857142857142858,
                    -0.3125,
                    0.044642857142857144,
                    -0.6696428571428571,
                    -0.625
                  ],
                  "leave_one_min": -0.49038461538461536,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 2,
                  "right_to_wrong": 534,
                  "worst": -2.625,
                  "wrong_to_right": 503
                },
                "A-S0": {
                  "average_pp": 0.625,
                  "by_person": [
                    2.25,
                    -3.5,
                    -4.75,
                    -2.0,
                    1.125,
                    -1.625,
                    3.125,
                    1.5,
                    9.5,
                    4.75,
                    -4.625,
                    -0.875,
                    1.375,
                    2.5
                  ],
                  "by_seed": [
                    0.044642857142857144,
                    0.0,
                    1.3839285714285714,
                    0.4017857142857143,
                    1.2946428571428572
                  ],
                  "leave_one_min": -0.057692307692307696,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 4,
                  "worst": -4.75
                },
                "M4-B0": {
                  "average_pp": 2.0892857142857144,
                  "by_person": [
                    -1.625,
                    -6.0,
                    1.0,
                    9.75,
                    -3.875,
                    0.875,
                    4.875,
                    1.125,
                    17.0,
                    3.25,
                    2.75,
                    -2.0,
                    -1.75,
                    3.875
                  ],
                  "by_seed": [
                    1.9642857142857142,
                    1.4732142857142858,
                    1.25,
                    1.2053571428571428,
                    4.553571428571429
                  ],
                  "leave_one_min": 0.9423076923076923,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 9,
                  "positive_seeds": 5,
                  "worst": -6.0
                },
                "M4-S0": {
                  "average_pp": 0.16964285714285715,
                  "by_person": [
                    0.5,
                    -6.0,
                    -5.75,
                    -1.25,
                    0.125,
                    -1.375,
                    6.0,
                    -0.75,
                    9.125,
                    5.25,
                    -0.625,
                    -3.25,
                    -2.125,
                    2.5
                  ],
                  "by_seed": [
                    -1.0714285714285714,
                    -0.6696428571428571,
                    1.1160714285714286,
                    -0.13392857142857142,
                    1.6071428571428572
                  ],
                  "leave_one_min": -0.5192307692307693,
                  "lose10": 0,
                  "lose5": 2,
                  "positive_people": 6,
                  "positive_seeds": 2,
                  "worst": -6.0
                },
                "S-B0": {
                  "average_pp": 2.8214285714285716,
                  "by_person": [
                    -0.625,
                    -4.125,
                    4.5,
                    8.125,
                    -5.375,
                    1.875,
                    0.375,
                    4.5,
                    17.75,
                    4.625,
                    1.375,
                    1.375,
                    0.5,
                    4.625
                  ],
                  "by_seed": [
                    2.9017857142857144,
                    2.455357142857143,
                    1.4732142857142858,
                    2.4107142857142856,
                    4.866071428571429
                  ],
                  "leave_one_min": 1.6730769230769231,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 11,
                  "positive_seeds": 5,
                  "worst": -5.375
                },
                "S-M4": {
                  "auc_pp": 0.002232142857138797,
                  "average_pp": 0.7321428571428571,
                  "balanced_pp": 0.7321428571428571,
                  "by_person": [
                    1.0,
                    1.875,
                    3.5,
                    -1.625,
                    -1.5,
                    1.0,
                    -4.5,
                    3.375,
                    0.75,
                    1.375,
                    -1.375,
                    3.375,
                    2.25,
                    0.75
                  ],
                  "by_seed": [
                    0.9375,
                    0.9821428571428571,
                    0.22321428571428573,
                    1.2053571428571428,
                    0.3125
                  ],
                  "leave_one_min": 0.5192307692307693,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 10,
                  "positive_seeds": 5,
                  "right_to_wrong": 632,
                  "worst": -4.5,
                  "wrong_to_right": 714
                },
                "S-S0": {
                  "average_pp": 0.9017857142857143,
                  "by_person": [
                    1.5,
                    -4.125,
                    -2.25,
                    -2.875,
                    -1.375,
                    -0.375,
                    1.5,
                    2.625,
                    9.875,
                    6.625,
                    -2.0,
                    0.125,
                    0.125,
                    3.25
                  ],
                  "by_seed": [
                    -0.13392857142857142,
                    0.3125,
                    1.3392857142857142,
                    1.0714285714285714,
                    1.9196428571428572
                  ],
                  "leave_one_min": 0.21153846153846154,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 4,
                  "worst": -4.125
                }
              },
              "dataset": "BNCI2014002",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 12.539443281718663,
                      "train_acc": 0.8132297390109888,
                      "train_loss": 1.660046825795383,
                      "val_acc": 0.7744505494505496,
                      "val_ce_original": 0.5277311304698185
                    },
                    "selected_epoch_median": 77.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.588524050712586,
                        "train_acc": 0.6715264423076924,
                        "train_loss": 2.38495421889719,
                        "val_acc": 0.6575240384615384,
                        "val_ce_original": 0.6243889901315679
                      },
                      "11-20": {
                        "gradient_l2": 12.15267749582018,
                        "train_acc": 0.7496419986263737,
                        "train_loss": 2.0390645194708648,
                        "val_acc": 0.7204876373626375,
                        "val_ce_original": 0.5729256658529748
                      },
                      "21-30": {
                        "gradient_l2": 12.322767163004196,
                        "train_acc": 0.7710989010989011,
                        "train_loss": 1.9145030064438726,
                        "val_acc": 0.7294471153846154,
                        "val_ce_original": 0.5600100156482385
                      },
                      "81-90": {
                        "gradient_l2": 12.894844433920724,
                        "train_acc": 0.8207898351648352,
                        "train_loss": 1.6154072420053431,
                        "val_acc": 0.7383653846153847,
                        "val_ce_original": 0.559244935579446
                      },
                      "91-100": {
                        "gradient_l2": 12.182561943190436,
                        "train_acc": 0.82359375,
                        "train_loss": 1.5962331357729305,
                        "val_acc": 0.7358207417582419,
                        "val_ce_original": 0.5667040027495549
                      }
                    }
                  },
                  "M4": {
                    "selected": {
                      "gradient_l2": 9.320932102203368,
                      "train_acc": 0.7932005494505494,
                      "train_loss": 1.7214904177319874,
                      "val_acc": 0.7701579670329669,
                      "val_ce_original": 0.5220230001271988
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.432767337390356,
                        "train_acc": 0.6799244505494505,
                        "train_loss": 2.3671268646337165,
                        "val_acc": 0.6686401098901099,
                        "val_ce_original": 0.619158837415126
                      },
                      "11-20": {
                        "gradient_l2": 11.070329650470189,
                        "train_acc": 0.7477764423076922,
                        "train_loss": 2.036645015176836,
                        "val_acc": 0.7229292582417581,
                        "val_ce_original": 0.5670906794557766
                      },
                      "21-30": {
                        "gradient_l2": 10.884027267183576,
                        "train_acc": 0.7638796359890109,
                        "train_loss": 1.9241717217322243,
                        "val_acc": 0.7282932692307692,
                        "val_ce_original": 0.5566392766577858
                      },
                      "81-90": {
                        "gradient_l2": 11.705647809846058,
                        "train_acc": 0.8052661401098901,
                        "train_loss": 1.6505392084606398,
                        "val_acc": 0.7294299450549452,
                        "val_ce_original": 0.5625947548905197
                      },
                      "91-100": {
                        "gradient_l2": 11.55890013899122,
                        "train_acc": 0.8082666552197801,
                        "train_loss": 1.6317154999683192,
                        "val_acc": 0.7280185439560439,
                        "val_ce_original": 0.56884047739968
                      }
                    }
                  },
                  "S": {
                    "selected": {
                      "gradient_l2": 14.101512568337577,
                      "train_acc": 0.8140539148351648,
                      "train_loss": 1.594245385534161,
                      "val_acc": 0.7713598901098901,
                      "val_ce_original": 0.5274066572894855
                    },
                    "selected_epoch_median": 82.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.374544267654416,
                        "train_acc": 0.6628425480769232,
                        "train_loss": 2.4146383526233524,
                        "val_acc": 0.6516861263736263,
                        "val_ce_original": 0.6301169764873934
                      },
                      "11-20": {
                        "gradient_l2": 14.793079784938268,
                        "train_acc": 0.7432967032967033,
                        "train_loss": 2.047607906748961,
                        "val_acc": 0.7163358516483518,
                        "val_ce_original": 0.57412462840579
                      },
                      "21-30": {
                        "gradient_l2": 15.217675521033152,
                        "train_acc": 0.7673729395604395,
                        "train_loss": 1.8994954620023354,
                        "val_acc": 0.7283070054945054,
                        "val_ce_original": 0.5585129785963469
                      },
                      "81-90": {
                        "gradient_l2": 15.827631115232192,
                        "train_acc": 0.8206318681318683,
                        "train_loss": 1.5591854404748142,
                        "val_acc": 0.7405837912087913,
                        "val_ce_original": 0.5541834693995058
                      },
                      "91-100": {
                        "gradient_l2": 15.272044094630653,
                        "train_acc": 0.8248403159340658,
                        "train_loss": 1.5286014526591196,
                        "val_acc": 0.7415968406593406,
                        "val_ce_original": 0.5569022258173445
                      }
                    }
                  }
                }
              },
              "profiles": {
                "A": {
                  "abs_detail_slot1": 0.5551020022216755,
                  "abs_detail_slot2": 0.21379827339235002,
                  "abs_detail_slot3": 0.28680671871498564,
                  "abs_detail_slot4": 0.2091069801496978,
                  "abs_detail_slot5": 0.2831243096489266,
                  "abs_detail_slot6": 0.23660238868582714,
                  "abs_detail_slot7": 0.25792318094382033,
                  "abs_detail_slot8": 0.1877671675941556,
                  "accuracy": 69.8125,
                  "balanced": 69.8125,
                  "called_0": 51.723214285714285,
                  "called_1": 48.276785714285715,
                  "confusion": [
                    [
                      4006,
                      1594
                    ],
                    [
                      1787,
                      3813
                    ]
                  ],
                  "detail_margin_slot1": 0.14057928609647194,
                  "detail_margin_slot2": -0.00436185085055601,
                  "detail_margin_slot3": -0.06112925789631475,
                  "detail_margin_slot4": 0.0245665066752457,
                  "detail_margin_slot5": -0.007977677604136918,
                  "detail_margin_slot6": 0.04357923598552016,
                  "detail_margin_slot7": 0.011687219966642511,
                  "detail_margin_slot8": 0.008599031233480001,
                  "main_accuracy": 70.19642857142857,
                  "main_pair_auc": 77.38683035714286,
                  "max_fit_mib": null,
                  "max_observed_fit_mib": 1349,
                  "median_fit_seconds": 210.76,
                  "nll": 3.2947570190852034,
                  "pair_auc": 76.76495535714285,
                  "per_seed": [
                    {
                      "accuracy": 70.22321428571429,
                      "balanced": 70.22321428571429,
                      "main_accuracy": 70.80357142857143,
                      "main_pair_auc": 77.81473214285714,
                      "pair_auc": 77.1875
                    },
                    {
                      "accuracy": 70.26785714285714,
                      "balanced": 70.26785714285714,
                      "main_accuracy": 70.66964285714286,
                      "main_pair_auc": 76.9453125,
                      "pair_auc": 76.72767857142857
                    },
                    {
                      "accuracy": 69.46428571428571,
                      "balanced": 69.46428571428571,
                      "main_accuracy": 69.73214285714286,
                      "main_pair_auc": 77.41517857142857,
                      "pair_auc": 76.73995535714286
                    },
                    {
                      "accuracy": 69.01785714285714,
                      "balanced": 69.01785714285714,
                      "main_accuracy": 69.46428571428571,
                      "main_pair_auc": 76.97098214285714,
                      "pair_auc": 76.4765625
                    },
                    {
                      "accuracy": 70.08928571428571,
                      "balanced": 70.08928571428571,
                      "main_accuracy": 70.3125,
                      "main_pair_auc": 77.78794642857143,
                      "pair_auc": 76.69308035714286
                    }
                  ],
                  "pred_change_pct": 8.348214285714286,
                  "recall_0": 71.53571428571429,
                  "recall_1": 68.08928571428571,
                  "uncontended": 0,
                  "unknown_fit_memory": 2
                },
                "M4": {
                  "abs_detail_slot1": 0.0,
                  "abs_detail_slot2": 0.0,
                  "abs_detail_slot3": 0.0,
                  "abs_detail_slot4": 0.0,
                  "abs_detail_slot5": 0.0,
                  "abs_detail_slot6": 0.0,
                  "abs_detail_slot7": 0.0,
                  "abs_detail_slot8": 0.0,
                  "accuracy": 69.35714285714286,
                  "balanced": 69.35714285714286,
                  "called_0": 51.125,
                  "called_1": 48.875,
                  "confusion": [
                    [
                      3947,
                      1653
                    ],
                    [
                      1779,
                      3821
                    ]
                  ],
                  "detail_margin_slot1": 0.0,
                  "detail_margin_slot2": 0.0,
                  "detail_margin_slot3": 0.0,
                  "detail_margin_slot4": 0.0,
                  "detail_margin_slot5": 0.0,
                  "detail_margin_slot6": 0.0,
                  "detail_margin_slot7": 0.0,
                  "detail_margin_slot8": 0.0,
                  "main_accuracy": 69.35714285714286,
                  "main_pair_auc": 76.94040178571429,
                  "max_fit_mib": null,
                  "max_observed_fit_mib": 1333,
                  "median_fit_seconds": 191.296,
                  "nll": 2.859300913559334,
                  "pair_auc": 76.94040178571429,
                  "per_seed": [
                    {
                      "accuracy": 69.10714285714286,
                      "balanced": 69.10714285714286,
                      "main_accuracy": 69.10714285714286,
                      "main_pair_auc": 76.90736607142857,
                      "pair_auc": 76.90736607142857
                    },
                    {
                      "accuracy": 69.59821428571429,
                      "balanced": 69.59821428571429,
                      "main_accuracy": 69.59821428571429,
                      "main_pair_auc": 77.46316964285714,
                      "pair_auc": 77.46316964285714
                    },
                    {
                      "accuracy": 69.19642857142857,
                      "balanced": 69.19642857142857,
                      "main_accuracy": 69.19642857142857,
                      "main_pair_auc": 77.20870535714286,
                      "pair_auc": 77.20870535714286
                    },
                    {
                      "accuracy": 68.48214285714286,
                      "balanced": 68.48214285714286,
                      "main_accuracy": 68.48214285714286,
                      "main_pair_auc": 76.60825892857143,
                      "pair_auc": 76.60825892857143
                    },
                    {
                      "accuracy": 70.40178571428571,
                      "balanced": 70.40178571428571,
                      "main_accuracy": 70.40178571428571,
                      "main_pair_auc": 76.51450892857143,
                      "pair_auc": 76.51450892857143
                    }
                  ],
                  "pred_change_pct": 0.0,
                  "recall_0": 70.48214285714286,
                  "recall_1": 68.23214285714286,
                  "uncontended": 0,
                  "unknown_fit_memory": 1
                },
                "S": {
                  "abs_detail_slot1": 0.6753226538266172,
                  "abs_detail_slot2": 0.2700207913938758,
                  "abs_detail_slot3": 0.4706711948879421,
                  "abs_detail_slot4": 0.28319788486722536,
                  "abs_detail_slot5": 0.31236752381210786,
                  "abs_detail_slot6": 0.3338747477943339,
                  "abs_detail_slot7": 0.3054565973822494,
                  "abs_detail_slot8": 0.23293277962701545,
                  "accuracy": 70.08928571428571,
                  "balanced": 70.08928571428571,
                  "called_0": 50.767857142857146,
                  "called_1": 49.232142857142854,
                  "confusion": [
                    [
                      3968,
                      1632
                    ],
                    [
                      1718,
                      3882
                    ]
                  ],
                  "detail_margin_slot1": 0.13330899043282957,
                  "detail_margin_slot2": 0.019020357384162037,
                  "detail_margin_slot3": -0.2125636328284609,
                  "detail_margin_slot4": 0.020115218123940588,
                  "detail_margin_slot5": 0.028755513802280662,
                  "detail_margin_slot6": 0.02920029398359406,
                  "detail_margin_slot7": -0.015121700679767905,
                  "detail_margin_slot8": 0.004853965359193234,
                  "main_accuracy": 70.79464285714286,
                  "main_pair_auc": 77.66763392857143,
                  "max_fit_mib": null,
                  "max_observed_fit_mib": 1349,
                  "median_fit_seconds": 209.64249999999998,
                  "nll": 3.3614314426277714,
                  "pair_auc": 76.94263392857142,
                  "per_seed": [
                    {
                      "accuracy": 70.04464285714286,
                      "balanced": 70.04464285714286,
                      "main_accuracy": 71.07142857142857,
                      "main_pair_auc": 78.1328125,
                      "pair_auc": 77.28236607142857
                    },
                    {
                      "accuracy": 70.58035714285714,
                      "balanced": 70.58035714285714,
                      "main_accuracy": 71.69642857142857,
                      "main_pair_auc": 78.0625,
                      "pair_auc": 76.93080357142857
                    },
                    {
                      "accuracy": 69.41964285714286,
                      "balanced": 69.41964285714286,
                      "main_accuracy": 69.82142857142857,
                      "main_pair_auc": 77.58816964285714,
                      "pair_auc": 76.72879464285714
                    },
                    {
                      "accuracy": 69.6875,
                      "balanced": 69.6875,
                      "main_accuracy": 70.44642857142857,
                      "main_pair_auc": 77.05245535714286,
                      "pair_auc": 76.49776785714286
                    },
                    {
                      "accuracy": 70.71428571428571,
                      "balanced": 70.71428571428571,
                      "main_accuracy": 70.9375,
                      "main_pair_auc": 77.50223214285714,
                      "pair_auc": 77.2734375
                    }
                  ],
                  "pred_change_pct": 10.4375,
                  "recall_0": 70.85714285714286,
                  "recall_1": 69.32142857142857,
                  "uncontended": 0,
                  "unknown_fit_memory": 1
                }
              }
            },
            "BNCI2014004": {
              "arm_means_pct": {
                "A": 71.85115817571958,
                "B0": 70.74367917969569,
                "M4": 71.08899198476082,
                "S": 71.60143089425856,
                "S0": 71.11397052367124
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    67.36111111111111,
                    62.361111111111114,
                    68.19444444444444,
                    65.27777777777777,
                    65.69444444444444
                  ],
                  [
                    72.5,
                    72.05882352941177,
                    71.32352941176471,
                    68.38235294117646,
                    70.73529411764706
                  ],
                  [
                    63.47222222222222,
                    67.08333333333333,
                    61.25,
                    60.97222222222222,
                    65.13888888888889
                  ],
                  [
                    72.70270270270271,
                    72.29729729729729,
                    74.05405405405405,
                    73.51351351351352,
                    71.35135135135135
                  ],
                  [
                    83.37837837837837,
                    81.89189189189189,
                    81.48648648648648,
                    81.08108108108108,
                    80.94594594594595
                  ],
                  [
                    71.11111111111111,
                    68.61111111111111,
                    71.11111111111111,
                    66.94444444444444,
                    72.63888888888889
                  ],
                  [
                    81.94444444444444,
                    81.80555555555556,
                    79.86111111111111,
                    83.61111111111111,
                    81.66666666666667
                  ],
                  [
                    74.86842105263158,
                    73.55263157894737,
                    74.07894736842105,
                    73.55263157894737,
                    73.15789473684211
                  ],
                  [
                    65.69444444444444,
                    65.41666666666667,
                    66.11111111111111,
                    67.63888888888889,
                    65.41666666666667
                  ]
                ],
                "B0": [
                  [
                    66.11111111111111,
                    65.55555555555556,
                    66.11111111111111,
                    66.94444444444444,
                    65.13888888888889
                  ],
                  [
                    65.1470588235294,
                    63.970588235294116,
                    63.6764705882353,
                    63.23529411764706,
                    63.6764705882353
                  ],
                  [
                    61.388888888888886,
                    57.5,
                    56.111111111111114,
                    56.666666666666664,
                    60.55555555555556
                  ],
                  [
                    80.27027027027027,
                    80.4054054054054,
                    79.45945945945945,
                    80.4054054054054,
                    79.72972972972973
                  ],
                  [
                    80.94594594594595,
                    81.48648648648648,
                    82.56756756756756,
                    81.35135135135135,
                    80.13513513513513
                  ],
                  [
                    71.11111111111111,
                    73.88888888888889,
                    70.27777777777777,
                    65.27777777777777,
                    70.27777777777777
                  ],
                  [
                    79.30555555555556,
                    79.58333333333333,
                    79.02777777777777,
                    80.83333333333333,
                    79.16666666666667
                  ],
                  [
                    72.10526315789474,
                    72.63157894736842,
                    72.10526315789474,
                    72.10526315789474,
                    72.5
                  ],
                  [
                    65.0,
                    65.83333333333333,
                    63.47222222222222,
                    66.94444444444444,
                    63.47222222222222
                  ]
                ],
                "M4": [
                  [
                    61.25,
                    61.25,
                    62.083333333333336,
                    62.22222222222222,
                    60.55555555555556
                  ],
                  [
                    67.79411764705883,
                    69.41176470588235,
                    64.8529411764706,
                    69.26470588235294,
                    67.79411764705883
                  ],
                  [
                    63.75,
                    64.16666666666667,
                    59.44444444444444,
                    61.666666666666664,
                    63.611111111111114
                  ],
                  [
                    72.97297297297297,
                    74.72972972972973,
                    73.64864864864865,
                    75.13513513513513,
                    70.13513513513513
                  ],
                  [
                    83.78378378378379,
                    81.08108108108108,
                    82.97297297297297,
                    83.37837837837837,
                    81.75675675675676
                  ],
                  [
                    64.16666666666667,
                    70.0,
                    69.86111111111111,
                    67.36111111111111,
                    71.11111111111111
                  ],
                  [
                    82.63888888888889,
                    84.16666666666667,
                    84.72222222222223,
                    84.72222222222223,
                    85.0
                  ],
                  [
                    74.47368421052632,
                    73.94736842105263,
                    75.13157894736842,
                    74.73684210526316,
                    73.94736842105263
                  ],
                  [
                    63.47222222222222,
                    65.55555555555556,
                    64.58333333333333,
                    66.25,
                    64.44444444444444
                  ]
                ],
                "S": [
                  [
                    66.52777777777777,
                    67.08333333333333,
                    67.77777777777777,
                    67.91666666666667,
                    67.63888888888889
                  ],
                  [
                    71.32352941176471,
                    72.79411764705883,
                    71.17647058823529,
                    69.8529411764706,
                    70.73529411764706
                  ],
                  [
                    59.583333333333336,
                    63.05555555555556,
                    59.72222222222222,
                    63.47222222222222,
                    60.97222222222222
                  ],
                  [
                    72.02702702702703,
                    71.35135135135135,
                    73.64864864864865,
                    73.37837837837837,
                    72.16216216216216
                  ],
                  [
                    82.16216216216216,
                    80.4054054054054,
                    80.27027027027027,
                    81.21621621621621,
                    81.35135135135135
                  ],
                  [
                    68.19444444444444,
                    65.97222222222223,
                    69.02777777777777,
                    69.58333333333333,
                    69.44444444444444
                  ],
                  [
                    83.05555555555556,
                    83.33333333333333,
                    83.75,
                    81.38888888888889,
                    81.66666666666667
                  ],
                  [
                    74.73684210526316,
                    74.07894736842105,
                    73.6842105263158,
                    76.05263157894737,
                    76.1842105263158
                  ],
                  [
                    66.11111111111111,
                    64.86111111111111,
                    63.75,
                    65.41666666666667,
                    64.16666666666667
                  ]
                ],
                "S0": [
                  [
                    59.72222222222222,
                    60.0,
                    61.111111111111114,
                    60.416666666666664,
                    61.111111111111114
                  ],
                  [
                    67.3529411764706,
                    66.76470588235294,
                    66.76470588235294,
                    66.61764705882354,
                    67.20588235294117
                  ],
                  [
                    60.138888888888886,
                    56.111111111111114,
                    59.02777777777778,
                    57.083333333333336,
                    61.111111111111114
                  ],
                  [
                    78.10810810810811,
                    77.43243243243244,
                    76.89189189189189,
                    77.97297297297297,
                    77.56756756756756
                  ],
                  [
                    83.24324324324324,
                    82.02702702702703,
                    83.24324324324324,
                    81.89189189189189,
                    83.24324324324324
                  ],
                  [
                    70.13888888888889,
                    69.44444444444444,
                    72.22222222222223,
                    70.27777777777777,
                    70.55555555555556
                  ],
                  [
                    84.30555555555556,
                    83.75,
                    84.72222222222223,
                    85.55555555555556,
                    84.72222222222223
                  ],
                  [
                    74.21052631578948,
                    74.47368421052632,
                    74.47368421052632,
                    75.39473684210526,
                    75.52631578947368
                  ],
                  [
                    63.19444444444444,
                    63.47222222222222,
                    64.16666666666667,
                    63.19444444444444,
                    64.16666666666667
                  ]
                ]
              },
              "contrasts": {
                "A-B0": {
                  "average_pp": 1.1074789960238878,
                  "by_person": [
                    -0.19444444444444445,
                    7.0588235294117645,
                    5.138888888888889,
                    -7.27027027027027,
                    0.4594594594594595,
                    -0.08333333333333333,
                    2.1944444444444446,
                    1.5526315789473684,
                    1.1111111111111112
                  ],
                  "by_seed": [
                    1.2941811780821069,
                    0.4692502099622843,
                    1.6291149250385577,
                    0.8011158733552954,
                    1.343732793681194
                  ],
                  "leave_one_min": 0.363560929350403,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -7.27027027027027
                },
                "A-M4": {
                  "auc_pp": 0.83380734646164,
                  "average_pp": 0.7621661909587606,
                  "balanced_pp": 0.7621661909587606,
                  "by_person": [
                    4.305555555555555,
                    3.176470588235294,
                    1.0555555555555556,
                    -0.5405405405405406,
                    -0.8378378378378378,
                    1.5833333333333333,
                    -2.4722222222222223,
                    -0.6052631578947368,
                    1.1944444444444444
                  ],
                  "by_seed": [
                    2.081166563880702,
                    0.08550991652126844,
                    1.1300232120665556,
                    -0.4181400182432174,
                    0.9322712805684942
                  ],
                  "leave_one_min": 0.31924252038416123,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 5,
                  "positive_seeds": 4,
                  "right_to_wrong": 1852,
                  "worst": -2.4722222222222223,
                  "wrong_to_right": 2090
                },
                "A-S": {
                  "auc_pp": 0.3328354684470156,
                  "average_pp": 0.2497272814610276,
                  "balanced_pp": 0.2497272814610276,
                  "by_person": [
                    -1.6111111111111112,
                    -0.17647058823529413,
                    2.2222222222222223,
                    0.2702702702702703,
                    0.6756756756756757,
                    1.6388888888888888,
                    -0.8611111111111112,
                    -1.105263157894737,
                    1.1944444444444444
                  ],
                  "by_seed": [
                    1.0345613931785242,
                    0.23811608305932352,
                    0.5181574763618108,
                    -0.8115468409586056,
                    0.26934829566408514
                  ],
                  "leave_one_min": 0.003165413865878262,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 5,
                  "positive_seeds": 4,
                  "right_to_wrong": 1407,
                  "worst": -1.6111111111111112,
                  "wrong_to_right": 1487
                },
                "A-S0": {
                  "average_pp": 0.7371876520483331,
                  "by_person": [
                    5.305555555555555,
                    4.0588235294117645,
                    4.888888888888889,
                    -4.8108108108108105,
                    -0.972972972972973,
                    -0.4444444444444444,
                    -2.8333333333333335,
                    -0.9736842105263158,
                    2.4166666666666665
                  ],
                  "by_seed": [
                    1.4020018470482867,
                    1.2891994161344007,
                    0.5385855411655205,
                    0.28544411284349364,
                    0.17070734304996432
                  ],
                  "leave_one_min": 0.16614166410993036,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "worst": -4.8108108108108105
                },
                "M4-B0": {
                  "average_pp": 0.34531280506512707,
                  "by_person": [
                    -4.5,
                    3.8823529411764706,
                    4.083333333333333,
                    -6.72972972972973,
                    1.2972972972972974,
                    -1.6666666666666667,
                    4.666666666666667,
                    2.1578947368421053,
                    -0.08333333333333333
                  ],
                  "by_seed": [
                    -0.7869853857985953,
                    0.38374029344101585,
                    0.49909171297200194,
                    1.2192558915985128,
                    0.4114615131126999
                  ],
                  "leave_one_min": -0.19485642763506542,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 5,
                  "positive_seeds": 4,
                  "worst": -6.72972972972973
                },
                "M4-S0": {
                  "average_pp": -0.024978538910427454,
                  "by_person": [
                    1.0,
                    0.8823529411764706,
                    3.8333333333333335,
                    -4.27027027027027,
                    -0.13513513513513514,
                    -2.0277777777777777,
                    -0.3611111111111111,
                    -0.3684210526315789,
                    1.2222222222222223
                  ],
                  "by_seed": [
                    -0.6791647168324155,
                    1.2036894996131322,
                    -0.5914376709010352,
                    0.703584131086711,
                    -0.7615639375185299
                  ],
                  "leave_one_min": -0.5072675229408976,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 4,
                  "positive_seeds": 2,
                  "worst": -4.27027027027027
                },
                "S-B0": {
                  "average_pp": 0.85775171456286,
                  "by_person": [
                    1.4166666666666667,
                    7.235294117647059,
                    2.9166666666666665,
                    -7.54054054054054,
                    -0.21621621621621623,
                    -1.7222222222222223,
                    3.0555555555555554,
                    2.6578947368421053,
                    -0.08333333333333333
                  ],
                  "by_seed": [
                    0.2596197849035826,
                    0.23113412690296076,
                    1.1109574486767468,
                    1.6126627143139012,
                    1.074384498017109
                  ],
                  "leave_one_min": 0.06055891417733523,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 5,
                  "positive_seeds": 5,
                  "worst": -7.54054054054054
                },
                "S-M4": {
                  "auc_pp": 0.5009718780146244,
                  "average_pp": 0.5124389094977331,
                  "balanced_pp": 0.5124389094977331,
                  "by_person": [
                    5.916666666666667,
                    3.3529411764705883,
                    -1.1666666666666667,
                    -0.8108108108108109,
                    -1.5135135135135136,
                    -0.05555555555555555,
                    -1.6111111111111112,
                    0.5,
                    0.0
                  ],
                  "by_seed": [
                    1.046605170702178,
                    -0.1526061665380551,
                    0.611865735704745,
                    0.39340682271538824,
                    0.662922984904409
                  ],
                  "leave_one_min": -0.1630895601483837,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 3,
                  "positive_seeds": 4,
                  "right_to_wrong": 2093,
                  "worst": -1.6111111111111112,
                  "wrong_to_right": 2251
                },
                "S-S0": {
                  "average_pp": 0.48746037058730557,
                  "by_person": [
                    6.916666666666667,
                    4.235294117647059,
                    2.6666666666666665,
                    -5.081081081081081,
                    -1.6486486486486487,
                    -2.0833333333333335,
                    -1.9722222222222223,
                    0.13157894736842105,
                    1.2222222222222223
                  ],
                  "by_seed": [
                    0.36744045386976243,
                    1.051083333075077,
                    0.0204280648037098,
                    1.0969909538020992,
                    -0.09864095261412083
                  ],
                  "leave_one_min": -0.3161904164226146,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 5,
                  "positive_seeds": 4,
                  "worst": -5.081081081081081
                }
              },
              "dataset": "BNCI2014004",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 7.80802698135376,
                      "train_acc": 0.7552387675701482,
                      "train_loss": 2.059424923406465,
                      "val_acc": 0.7595064568188986,
                      "val_ce_original": 0.531608835877421
                    },
                    "selected_epoch_median": 79.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.059141036139595,
                        "train_acc": 0.6945640115478516,
                        "train_loss": 2.3527207810707793,
                        "val_acc": 0.7025485144531877,
                        "val_ce_original": 0.5782245227289788
                      },
                      "11-20": {
                        "gradient_l2": 9.783816340764362,
                        "train_acc": 0.7303907025926996,
                        "train_loss": 2.189440911470402,
                        "val_acc": 0.7296064922405887,
                        "val_ce_original": 0.5500048811428729
                      },
                      "21-30": {
                        "gradient_l2": 8.99698755423228,
                        "train_acc": 0.7400997471129901,
                        "train_loss": 2.14246787762397,
                        "val_acc": 0.7360644306014297,
                        "val_ce_original": 0.5425038098314895
                      },
                      "81-90": {
                        "gradient_l2": 7.392137947612339,
                        "train_acc": 0.7569659600240164,
                        "train_loss": 2.050808066311835,
                        "val_acc": 0.7461001113426985,
                        "val_ce_original": 0.5362173462769984
                      },
                      "91-100": {
                        "gradient_l2": 7.0281330723232704,
                        "train_acc": 0.757980857967502,
                        "train_loss": 2.043274125574295,
                        "val_acc": 0.7462275650579548,
                        "val_ce_original": 0.5363747912403282
                      }
                    }
                  },
                  "M4": {
                    "selected": {
                      "gradient_l2": 4.978202162848579,
                      "train_acc": 0.7547810807616128,
                      "train_loss": 2.0567246305343763,
                      "val_acc": 0.7534616482810159,
                      "val_ce_original": 0.5405597050829782
                    },
                    "selected_epoch_median": 84.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.073814602957832,
                        "train_acc": 0.6881488371059018,
                        "train_loss": 2.350175174806054,
                        "val_acc": 0.6973918092411711,
                        "val_ce_original": 0.586074414516208
                      },
                      "11-20": {
                        "gradient_l2": 7.562134127087062,
                        "train_acc": 0.7273319938391329,
                        "train_loss": 2.191722536117983,
                        "val_acc": 0.7243107158604029,
                        "val_ce_original": 0.5575406343684017
                      },
                      "21-30": {
                        "gradient_l2": 6.752464133898416,
                        "train_acc": 0.7370778456177581,
                        "train_loss": 2.147373109817525,
                        "val_acc": 0.7302432953924657,
                        "val_ce_original": 0.5508785983027382
                      },
                      "81-90": {
                        "gradient_l2": 4.898236270480686,
                        "train_acc": 0.7547973023667887,
                        "train_loss": 2.0550046169234673,
                        "val_acc": 0.74092622571292,
                        "val_ce_original": 0.5436154741989939
                      },
                      "91-100": {
                        "gradient_l2": 4.562906937069363,
                        "train_acc": 0.7558381599940815,
                        "train_loss": 2.0469847082297408,
                        "val_acc": 0.741605626048581,
                        "val_ce_original": 0.5436218670876171
                      }
                    }
                  },
                  "S": {
                    "selected": {
                      "gradient_l2": 12.383238018883599,
                      "train_acc": 0.7561230970574593,
                      "train_loss": 2.0352162632536164,
                      "val_acc": 0.7575318931356981,
                      "val_ce_original": 0.5334109677944654
                    },
                    "selected_epoch_median": 88.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.833610739178127,
                        "train_acc": 0.6915238609051142,
                        "train_loss": 2.3438437759163073,
                        "val_acc": 0.6980464166927378,
                        "val_ce_original": 0.5840144221228077
                      },
                      "11-20": {
                        "gradient_l2": 14.262460183037655,
                        "train_acc": 0.7285090749918898,
                        "train_loss": 2.180083622956979,
                        "val_acc": 0.7268533003870069,
                        "val_ce_original": 0.5534295927074299
                      },
                      "21-30": {
                        "gradient_l2": 13.549815101623532,
                        "train_acc": 0.7385131132861747,
                        "train_loss": 2.1314711723843445,
                        "val_acc": 0.7320482632196451,
                        "val_ce_original": 0.5462459702556438
                      },
                      "81-90": {
                        "gradient_l2": 12.049208920796714,
                        "train_acc": 0.7565611977715524,
                        "train_loss": 2.034053970871289,
                        "val_acc": 0.7440368600433526,
                        "val_ce_original": 0.5386137514314999
                      },
                      "91-100": {
                        "gradient_l2": 11.513816758261788,
                        "train_acc": 0.7577263573033861,
                        "train_loss": 2.025651100659943,
                        "val_acc": 0.7449056957571539,
                        "val_ce_original": 0.5380323470868486
                      }
                    }
                  }
                }
              },
              "profiles": {
                "A": {
                  "abs_detail_slot1": 0.07742118833493652,
                  "abs_detail_slot2": 0.0839227191574085,
                  "abs_detail_slot3": 0.09890484616667589,
                  "abs_detail_slot4": 0.10097218686562308,
                  "abs_detail_slot5": 0.10473426134156721,
                  "abs_detail_slot6": 0.09943679290563981,
                  "abs_detail_slot7": 0.33736279088026894,
                  "abs_detail_slot8": 0.3236324376134503,
                  "accuracy": 71.85115817571958,
                  "balanced": 71.85115817571958,
                  "called_0": 48.73951454034013,
                  "called_1": 51.26048545965987,
                  "confusion": [
                    [
                      11495,
                      4805
                    ],
                    [
                      4355,
                      11945
                    ]
                  ],
                  "detail_margin_slot1": -0.0005674244416576327,
                  "detail_margin_slot2": -2.4917334304379178e-05,
                  "detail_margin_slot3": -0.000826120816911918,
                  "detail_margin_slot4": 0.0011443123087636268,
                  "detail_margin_slot5": 0.0007363980695760931,
                  "detail_margin_slot6": 7.563545079148239e-05,
                  "detail_margin_slot7": 0.0922732579500669,
                  "detail_margin_slot8": 0.06559696146134429,
                  "main_accuracy": 71.31081700895942,
                  "main_pair_auc": 78.28269205882658,
                  "max_fit_mib": 1329,
                  "max_observed_fit_mib": 1329,
                  "median_fit_seconds": 389.439,
                  "nll": 0.6107715023494241,
                  "pair_auc": 79.11566856083763,
                  "per_seed": [
                    {
                      "accuracy": 72.5592039407829,
                      "balanced": 72.5592039407829,
                      "main_accuracy": 71.67506774059922,
                      "main_pair_auc": 78.46687307715862,
                      "pair_auc": 79.18906908180931
                    },
                    {
                      "accuracy": 71.67538023059178,
                      "balanced": 71.67538023059178,
                      "main_accuracy": 70.7996541433074,
                      "main_pair_auc": 78.48411039225705,
                      "pair_auc": 79.2721632127789
                    },
                    {
                      "accuracy": 71.94119945538934,
                      "balanced": 71.94119945538934,
                      "main_accuracy": 71.34248541627282,
                      "main_pair_auc": 78.26871241725274,
                      "pair_auc": 79.338364076153
                    },
                    {
                      "accuracy": 71.2193359510181,
                      "balanced": 71.2193359510181,
                      "main_accuracy": 71.02918708181866,
                      "main_pair_auc": 77.11747602117913,
                      "pair_auc": 78.07621948876627
                    },
                    {
                      "accuracy": 71.86067130081578,
                      "balanced": 71.86067130081578,
                      "main_accuracy": 71.70769066279902,
                      "main_pair_auc": 79.07628838628534,
                      "pair_auc": 79.70252694468078
                    }
                  ],
                  "pred_change_pct": 11.252474869089935,
                  "recall_0": 70.59067271605971,
                  "recall_1": 73.11164363537945,
                  "uncontended": 0,
                  "unknown_fit_memory": 0
                },
                "M4": {
                  "abs_detail_slot1": 0.0,
                  "abs_detail_slot2": 0.0,
                  "abs_detail_slot3": 0.0,
                  "abs_detail_slot4": 0.0,
                  "abs_detail_slot5": 0.0,
                  "abs_detail_slot6": 0.0,
                  "abs_detail_slot7": 0.0,
                  "abs_detail_slot8": 0.0,
                  "accuracy": 71.08899198476082,
                  "balanced": 71.08899198476082,
                  "called_0": 49.60980691734046,
                  "called_1": 50.39019308265954,
                  "confusion": [
                    [
                      11518,
                      4782
                    ],
                    [
                      4616,
                      11684
                    ]
                  ],
                  "detail_margin_slot1": 0.0,
                  "detail_margin_slot2": 0.0,
                  "detail_margin_slot3": 0.0,
                  "detail_margin_slot4": 0.0,
                  "detail_margin_slot5": 0.0,
                  "detail_margin_slot6": 0.0,
                  "detail_margin_slot7": 0.0,
                  "detail_margin_slot8": 0.0,
                  "main_accuracy": 71.08899198476082,
                  "main_pair_auc": 78.281861214376,
                  "max_fit_mib": 1315,
                  "max_observed_fit_mib": 1315,
                  "median_fit_seconds": 335.506,
                  "nll": 0.612634655585542,
                  "pair_auc": 78.281861214376,
                  "per_seed": [
                    {
                      "accuracy": 70.47803737690218,
                      "balanced": 70.47803737690218,
                      "main_accuracy": 70.47803737690218,
                      "main_pair_auc": 77.94821673520454,
                      "pair_auc": 77.94821673520454
                    },
                    {
                      "accuracy": 71.58987031407052,
                      "balanced": 71.58987031407052,
                      "main_accuracy": 71.58987031407052,
                      "main_pair_auc": 78.86918790735793,
                      "pair_auc": 78.86918790735793
                    },
                    {
                      "accuracy": 70.81117624332279,
                      "balanced": 70.81117624332279,
                      "main_accuracy": 70.81117624332279,
                      "main_pair_auc": 77.66512488889776,
                      "pair_auc": 77.66512488889776
                    },
                    {
                      "accuracy": 71.63747596926132,
                      "balanced": 71.63747596926132,
                      "main_accuracy": 71.63747596926132,
                      "main_pair_auc": 78.38166302340123,
                      "pair_auc": 78.38166302340123
                    },
                    {
                      "accuracy": 70.92840002024728,
                      "balanced": 70.92840002024728,
                      "main_accuracy": 70.92840002024728,
                      "main_pair_auc": 78.54511351701849,
                      "pair_auc": 78.54511351701849
                    }
                  ],
                  "pred_change_pct": 0.0,
                  "recall_0": 70.69879890210127,
                  "recall_1": 71.47918506742036,
                  "uncontended": 0,
                  "unknown_fit_memory": 0
                },
                "S": {
                  "abs_detail_slot1": 0.08428639282432734,
                  "abs_detail_slot2": 0.08856495883934781,
                  "abs_detail_slot3": 0.09473832708056205,
                  "abs_detail_slot4": 0.12375335972028208,
                  "abs_detail_slot5": 0.11392394270016323,
                  "abs_detail_slot6": 0.10832908258460523,
                  "abs_detail_slot7": 0.4124252345888464,
                  "abs_detail_slot8": 0.4151734386859697,
                  "accuracy": 71.60143089425856,
                  "balanced": 71.60143089425856,
                  "called_0": 49.6224477831805,
                  "called_1": 50.3775522168195,
                  "confusion": [
                    [
                      11603,
                      4697
                    ],
                    [
                      4543,
                      11757
                    ]
                  ],
                  "detail_margin_slot1": 0.000251630281099695,
                  "detail_margin_slot2": -6.337309121682238e-05,
                  "detail_margin_slot3": -0.001482044273646534,
                  "detail_margin_slot4": 0.0020867467466760986,
                  "detail_margin_slot5": -0.00023828994173897205,
                  "detail_margin_slot6": 0.00021293612263891012,
                  "detail_margin_slot7": 0.13703076041045373,
                  "detail_margin_slot8": 0.12310566894868871,
                  "main_accuracy": 70.05960268834366,
                  "main_pair_auc": 77.1859370156918,
                  "max_fit_mib": 1329,
                  "max_observed_fit_mib": 1329,
                  "median_fit_seconds": 369.384,
                  "nll": 0.6138425708432942,
                  "pair_auc": 78.78283309239062,
                  "per_seed": [
                    {
                      "accuracy": 71.52464254760436,
                      "balanced": 71.52464254760436,
                      "main_accuracy": 70.2319850810563,
                      "main_pair_auc": 77.05636613352296,
                      "pair_auc": 78.66900303228348
                    },
                    {
                      "accuracy": 71.43726414753246,
                      "balanced": 71.43726414753246,
                      "main_accuracy": 69.676752345741,
                      "main_pair_auc": 77.19320008708773,
                      "pair_auc": 79.02305305947947
                    },
                    {
                      "accuracy": 71.42304197902753,
                      "balanced": 71.42304197902753,
                      "main_accuracy": 70.05799917564623,
                      "main_pair_auc": 77.51416181178372,
                      "pair_auc": 78.93358000511772
                    },
                    {
                      "accuracy": 72.03088279197671,
                      "balanced": 72.03088279197671,
                      "main_accuracy": 70.15807086756519,
                      "main_pair_auc": 76.91879384645817,
                      "pair_auc": 78.73565817717582
                    },
                    {
                      "accuracy": 71.5913230051517,
                      "balanced": 71.5913230051517,
                      "main_accuracy": 70.17320597170958,
                      "main_pair_auc": 77.24716319960642,
                      "pair_auc": 78.55287118789671
                    }
                  ],
                  "pred_change_pct": 14.469426598941563,
                  "recall_0": 71.22387867743905,
                  "recall_1": 71.97898311107805,
                  "uncontended": 0,
                  "unknown_fit_memory": 0
                }
              }
            },
            "Zhou2016": {
              "arm_means_pct": {
                "A": 70.96988795518207,
                "B0": 80.58888888888889,
                "M4": 73.60359477124183,
                "S": 65.65802987861811,
                "S0": 82.02474323062559
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    60.50420168067227,
                    69.74789915966386,
                    63.02521008403362,
                    66.38655462184875,
                    68.0672268907563
                  ],
                  [
                    68.0,
                    68.0,
                    66.0,
                    72.0,
                    67.0
                  ],
                  [
                    74.0,
                    83.0,
                    81.0,
                    77.0,
                    79.0
                  ],
                  [
                    75.55555555555556,
                    74.44444444444444,
                    71.11111111111111,
                    70.0,
                    65.55555555555556
                  ]
                ],
                "B0": [
                  [
                    83.19327731092437,
                    82.3529411764706,
                    77.3109243697479,
                    78.15126050420169,
                    78.99159663865547
                  ],
                  [
                    77.0,
                    75.0,
                    79.0,
                    77.0,
                    77.0
                  ],
                  [
                    82.0,
                    86.0,
                    88.0,
                    85.0,
                    88.0
                  ],
                  [
                    87.77777777777777,
                    73.33333333333333,
                    78.88888888888889,
                    75.55555555555556,
                    82.22222222222223
                  ]
                ],
                "M4": [
                  [
                    67.22689075630252,
                    67.22689075630252,
                    65.54621848739495,
                    68.0672268907563,
                    67.22689075630252
                  ],
                  [
                    74.0,
                    78.0,
                    67.0,
                    79.0,
                    73.0
                  ],
                  [
                    83.0,
                    86.0,
                    85.0,
                    74.0,
                    80.0
                  ],
                  [
                    78.88888888888889,
                    75.55555555555556,
                    68.88888888888889,
                    68.88888888888889,
                    65.55555555555556
                  ]
                ],
                "S": [
                  [
                    63.02521008403362,
                    64.70588235294117,
                    57.142857142857146,
                    64.70588235294117,
                    63.02521008403362
                  ],
                  [
                    60.0,
                    59.0,
                    60.0,
                    61.0,
                    59.0
                  ],
                  [
                    70.0,
                    80.0,
                    77.0,
                    67.0,
                    62.0
                  ],
                  [
                    73.33333333333333,
                    71.11111111111111,
                    65.55555555555556,
                    70.0,
                    65.55555555555556
                  ]
                ],
                "S0": [
                  [
                    84.87394957983193,
                    88.23529411764706,
                    83.19327731092437,
                    87.39495798319328,
                    82.3529411764706
                  ],
                  [
                    78.0,
                    74.0,
                    78.0,
                    78.0,
                    74.0
                  ],
                  [
                    86.0,
                    88.0,
                    89.0,
                    87.0,
                    88.0
                  ],
                  [
                    84.44444444444444,
                    73.33333333333333,
                    81.11111111111111,
                    75.55555555555556,
                    80.0
                  ]
                ]
              },
              "contrasts": {
                "A-B0": {
                  "average_pp": -9.619000933706817,
                  "by_person": [
                    -14.453781512605042,
                    -8.8,
                    -7.0,
                    -8.222222222222221
                  ],
                  "by_seed": [
                    -12.97782446311858,
                    -5.3734827264239025,
                    -10.515873015873016,
                    -7.580065359477124,
                    -11.647759103641457
                  ],
                  "leave_one_min": -10.492001244942422,
                  "lose10": 1,
                  "lose5": 4,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -14.453781512605042
                },
                "A-M4": {
                  "auc_pp": -2.4389947687800912,
                  "average_pp": -2.633706816059757,
                  "balanced_pp": -2.6326741996233523,
                  "by_person": [
                    -1.5126050420168067,
                    -6.0,
                    -2.8,
                    -0.2222222222222222
                  ],
                  "by_seed": [
                    -6.264005602240896,
                    -2.8975256769374416,
                    -1.3246965452847805,
                    -1.142390289449113,
                    -1.5399159663865547
                  ],
                  "leave_one_min": -3.4375350140056025,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "right_to_wrong": 170,
                  "worst": -6.0,
                  "wrong_to_right": 116
                },
                "A-S": {
                  "auc_pp": 6.757615819209022,
                  "average_pp": 5.311858076563959,
                  "balanced_pp": 5.3119114877589455,
                  "by_person": [
                    3.0252100840336134,
                    8.4,
                    7.6,
                    2.2222222222222223
                  ],
                  "by_seed": [
                    2.9253034547152192,
                    5.093837535014005,
                    5.359477124183006,
                    5.670168067226891,
                    7.510504201680672
                  ],
                  "leave_one_min": 4.2824774354186115,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "right_to_wrong": 95,
                  "worst": 2.2222222222222223,
                  "wrong_to_right": 203
                },
                "A-S0": {
                  "average_pp": -11.054855275443511,
                  "by_person": [
                    -19.66386554621849,
                    -8.2,
                    -8.8,
                    -7.555555555555555
                  ],
                  "by_seed": [
                    -13.814659197012139,
                    -7.09407096171802,
                    -12.542016806722689,
                    -10.640989729225023,
                    -11.182539682539682
                  ],
                  "leave_one_min": -12.221288515406162,
                  "lose10": 1,
                  "lose5": 4,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -19.66386554621849
                },
                "M4-B0": {
                  "average_pp": -6.985294117647059,
                  "by_person": [
                    -12.941176470588236,
                    -2.8,
                    -4.2,
                    -8.0
                  ],
                  "by_seed": [
                    -6.7138188608776845,
                    -2.4759570494864613,
                    -9.191176470588236,
                    -6.437675070028011,
                    -10.107843137254902
                  ],
                  "leave_one_min": -8.380392156862746,
                  "lose10": 1,
                  "lose5": 2,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -12.941176470588236
                },
                "M4-S0": {
                  "average_pp": -8.421148459383753,
                  "by_person": [
                    -18.15126050420168,
                    -2.2,
                    -6.0,
                    -7.333333333333333
                  ],
                  "by_seed": [
                    -7.550653594771242,
                    -4.196545284780579,
                    -11.217320261437909,
                    -9.49859943977591,
                    -9.642623716153128
                  ],
                  "leave_one_min": -10.494864612511671,
                  "lose10": 1,
                  "lose5": 3,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -18.15126050420168
                },
                "S-B0": {
                  "average_pp": -14.930859010270774,
                  "by_person": [
                    -17.478991596638654,
                    -17.2,
                    -14.6,
                    -10.444444444444445
                  ],
                  "by_seed": [
                    -15.9031279178338,
                    -10.467320261437909,
                    -15.875350140056023,
                    -13.250233426704016,
                    -19.15826330532213
                  ],
                  "leave_one_min": -16.426330532212884,
                  "lose10": 4,
                  "lose5": 4,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -17.478991596638654
                },
                "S-M4": {
                  "auc_pp": -9.196610587989113,
                  "average_pp": -7.945564892623716,
                  "balanced_pp": -7.944585687382298,
                  "by_person": [
                    -4.53781512605042,
                    -14.4,
                    -10.4,
                    -2.4444444444444446
                  ],
                  "by_seed": [
                    -9.189309056956116,
                    -7.991363211951447,
                    -6.684173669467787,
                    -6.8125583566760035,
                    -9.050420168067227
                  ],
                  "leave_one_min": -9.779271708683474,
                  "lose10": 2,
                  "lose5": 2,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "right_to_wrong": 316,
                  "worst": -14.4,
                  "wrong_to_right": 154
                },
                "S-S0": {
                  "average_pp": -16.36671335200747,
                  "by_person": [
                    -22.689075630252102,
                    -16.6,
                    -16.4,
                    -9.777777777777779
                  ],
                  "by_seed": [
                    -16.739962651727357,
                    -12.187908496732026,
                    -17.901493930905694,
                    -16.311157796451916,
                    -18.693043884220355
                  ],
                  "leave_one_min": -18.563025210084035,
                  "lose10": 3,
                  "lose5": 4,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -22.689075630252102
                }
              },
              "dataset": "Zhou2016",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 13.51248745918274,
                      "train_acc": 0.9848660566418387,
                      "train_loss": 0.40860464200377467,
                      "val_acc": 0.8115432077308121,
                      "val_ce_original": 0.6222133189439774
                    },
                    "selected_epoch_median": 89.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.537724959850312,
                        "train_acc": 0.7156096025873702,
                        "train_loss": 2.300689913779497,
                        "val_acc": 0.5789572615406007,
                        "val_ce_original": 0.6859853285551071
                      },
                      "11-20": {
                        "gradient_l2": 16.166096534729004,
                        "train_acc": 0.8704599815774416,
                        "train_loss": 1.5984799241274597,
                        "val_acc": 0.6644239258898776,
                        "val_ce_original": 0.6550570756196976
                      },
                      "21-30": {
                        "gradient_l2": 15.905016474723814,
                        "train_acc": 0.9304876787166074,
                        "train_loss": 1.162424343973398,
                        "val_acc": 0.7110229247775305,
                        "val_ce_original": 0.6529007732868194
                      },
                      "81-90": {
                        "gradient_l2": 11.963406584262849,
                        "train_acc": 0.9882163100546656,
                        "train_loss": 0.3902343991212547,
                        "val_acc": 0.7712954498053394,
                        "val_ce_original": 0.6731179784238339
                      },
                      "91-100": {
                        "gradient_l2": 11.722170853614807,
                        "train_acc": 0.9890078292450581,
                        "train_loss": 0.3566523814946413,
                        "val_acc": 0.7729629275583982,
                        "val_ce_original": 0.6835965833067894
                      }
                    }
                  },
                  "M4": {
                    "selected": {
                      "gradient_l2": 12.908611392974853,
                      "train_acc": 0.9676347269327946,
                      "train_loss": 0.49979575015604494,
                      "val_acc": 0.851975285038932,
                      "val_ce_original": 0.48571210280060767
                    },
                    "selected_epoch_median": 82.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.871931805610656,
                        "train_acc": 0.6848221928866479,
                        "train_loss": 2.394874241352081,
                        "val_acc": 0.5561236443270301,
                        "val_ce_original": 0.6867909047007561
                      },
                      "11-20": {
                        "gradient_l2": 13.746726429462433,
                        "train_acc": 0.8360985244160487,
                        "train_loss": 1.7346384799480439,
                        "val_acc": 0.6697840482480534,
                        "val_ce_original": 0.6329449132084847
                      },
                      "21-30": {
                        "gradient_l2": 14.476854825019837,
                        "train_acc": 0.8997688040803367,
                        "train_loss": 1.2801824230700731,
                        "val_acc": 0.7513299499443826,
                        "val_ce_original": 0.5658161400258541
                      },
                      "81-90": {
                        "gradient_l2": 13.21850856304169,
                        "train_acc": 0.973656963685935,
                        "train_loss": 0.45192771129310116,
                        "val_acc": 0.8155826786707452,
                        "val_ce_original": 0.5254877147823572
                      },
                      "91-100": {
                        "gradient_l2": 13.139846749305724,
                        "train_acc": 0.9751316350636303,
                        "train_loss": 0.41445873361080887,
                        "val_acc": 0.8146187604282537,
                        "val_ce_original": 0.5388955453038216
                      }
                    }
                  },
                  "S": {
                    "selected": {
                      "gradient_l2": 15.723596334457397,
                      "train_acc": 0.9797720276858476,
                      "train_loss": 0.37869192007929087,
                      "val_acc": 0.7790313890433815,
                      "val_ce_original": 0.7605958908796311
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.71972835063934,
                        "train_acc": 0.7168282561803165,
                        "train_loss": 2.177831402570009,
                        "val_acc": 0.5758602440211347,
                        "val_ce_original": 0.6861861523985863
                      },
                      "11-20": {
                        "gradient_l2": 22.186875925064086,
                        "train_acc": 0.8707424578375257,
                        "train_loss": 1.39046169616282,
                        "val_acc": 0.6498505283648498,
                        "val_ce_original": 0.6608471240103245
                      },
                      "21-30": {
                        "gradient_l2": 21.936571326255798,
                        "train_acc": 0.927049758015729,
                        "train_loss": 0.948057299591601,
                        "val_acc": 0.6785335268353727,
                        "val_ce_original": 0.6907297469675541
                      },
                      "81-90": {
                        "gradient_l2": 14.013245325088505,
                        "train_acc": 0.9869088702701518,
                        "train_loss": 0.24895437866449358,
                        "val_acc": 0.7268708286985539,
                        "val_ce_original": 0.8212996052205563
                      },
                      "91-100": {
                        "gradient_l2": 13.836965625286103,
                        "train_acc": 0.9883567160216036,
                        "train_loss": 0.2215081178117544,
                        "val_acc": 0.7257534413236931,
                        "val_ce_original": 0.8451982581615448
                      }
                    }
                  }
                }
              },
              "profiles": {
                "A": {
                  "abs_detail_slot1": 0.5475565429008988,
                  "abs_detail_slot2": 0.5609211021333491,
                  "abs_detail_slot3": 0.47716934399340893,
                  "abs_detail_slot4": 0.5024944642988298,
                  "abs_detail_slot5": 0.4235591133784126,
                  "abs_detail_slot6": 0.4751400129245583,
                  "abs_detail_slot7": 0.5082960009407447,
                  "abs_detail_slot8": 0.4377838694204015,
                  "accuracy": 70.96988795518207,
                  "balanced": 70.94844632768361,
                  "called_0": 49.87847805788982,
                  "called_1": 50.12152194211018,
                  "confusion": [
                    [
                      727,
                      298
                    ],
                    [
                      301,
                      719
                    ]
                  ],
                  "detail_margin_slot1": 0.024222220736919757,
                  "detail_margin_slot2": 0.12682945693494663,
                  "detail_margin_slot3": 0.05312673353776742,
                  "detail_margin_slot4": -0.02279292329978424,
                  "detail_margin_slot5": 0.03728307318545273,
                  "detail_margin_slot6": 0.0018145175784379706,
                  "detail_margin_slot7": 0.02319985399463364,
                  "detail_margin_slot8": -0.028223656103361333,
                  "main_accuracy": 73.58972922502335,
                  "main_pair_auc": 80.76359070935342,
                  "max_fit_mib": null,
                  "max_observed_fit_mib": 1345,
                  "median_fit_seconds": 100.924,
                  "nll": 1.0417677935505791,
                  "pair_auc": 78.11589704959195,
                  "per_seed": [
                    {
                      "accuracy": 69.51493930905696,
                      "balanced": 69.48775894538606,
                      "main_accuracy": 75.5046685340803,
                      "main_pair_auc": 82.09378112575854,
                      "pair_auc": 78.34240845365139
                    },
                    {
                      "accuracy": 73.79808590102708,
                      "balanced": 73.77989642184558,
                      "main_accuracy": 77.45611577964519,
                      "main_pair_auc": 84.12938690102533,
                      "pair_auc": 81.54600544046872
                    },
                    {
                      "accuracy": 70.28408029878618,
                      "balanced": 70.26224105461394,
                      "main_accuracy": 71.87091503267973,
                      "main_pair_auc": 79.45898305084746,
                      "pair_auc": 77.69654320987655
                    },
                    {
                      "accuracy": 71.34663865546219,
                      "balanced": 71.32132768361582,
                      "main_accuracy": 71.9091970121382,
                      "main_pair_auc": 79.2560661226198,
                      "pair_auc": 76.97540071144591
                    },
                    {
                      "accuracy": 69.90569561157797,
                      "balanced": 69.89100753295669,
                      "main_accuracy": 71.2077497665733,
                      "main_pair_auc": 78.87973634651601,
                      "pair_auc": 76.01912743251727
                    }
                  ],
                  "pred_change_pct": 12.904715219421101,
                  "recall_0": 70.79444444444445,
                  "recall_1": 71.10244821092279,
                  "uncontended": 0,
                  "unknown_fit_memory": 1
                },
                "M4": {
                  "abs_detail_slot1": 0.0,
                  "abs_detail_slot2": 0.0,
                  "abs_detail_slot3": 0.0,
                  "abs_detail_slot4": 0.0,
                  "abs_detail_slot5": 0.0,
                  "abs_detail_slot6": 0.0,
                  "abs_detail_slot7": 0.0,
                  "abs_detail_slot8": 0.0,
                  "accuracy": 73.60359477124183,
                  "balanced": 73.58112052730696,
                  "called_0": 51.071195144724555,
                  "called_1": 48.928804855275445,
                  "confusion": [
                    [
                      767,
                      258
                    ],
                    [
                      287,
                      733
                    ]
                  ],
                  "detail_margin_slot1": 0.0,
                  "detail_margin_slot2": 0.0,
                  "detail_margin_slot3": 0.0,
                  "detail_margin_slot4": 0.0,
                  "detail_margin_slot5": 0.0,
                  "detail_margin_slot6": 0.0,
                  "detail_margin_slot7": 0.0,
                  "detail_margin_slot8": 0.0,
                  "main_accuracy": 73.60359477124183,
                  "main_pair_auc": 80.55489181837204,
                  "max_fit_mib": 1333,
                  "max_observed_fit_mib": 1333,
                  "median_fit_seconds": 102.2575,
                  "nll": 0.8691038162288827,
                  "pair_auc": 80.55489181837204,
                  "per_seed": [
                    {
                      "accuracy": 75.77894491129786,
                      "balanced": 75.75188323917138,
                      "main_accuracy": 75.77894491129786,
                      "main_pair_auc": 82.57642603055032,
                      "pair_auc": 82.57642603055032
                    },
                    {
                      "accuracy": 76.69561157796451,
                      "balanced": 76.6756120527307,
                      "main_accuracy": 76.69561157796451,
                      "main_pair_auc": 83.86176815233313,
                      "pair_auc": 83.86176815233313
                    },
                    {
                      "accuracy": 71.60877684407096,
                      "balanced": 71.5852165725047,
                      "main_accuracy": 71.60877684407096,
                      "main_pair_auc": 78.79304247750576,
                      "pair_auc": 78.79304247750576
                    },
                    {
                      "accuracy": 72.4890289449113,
                      "balanced": 72.4708097928437,
                      "main_accuracy": 72.4890289449113,
                      "main_pair_auc": 78.86952291274324,
                      "pair_auc": 78.86952291274324
                    },
                    {
                      "accuracy": 71.44561157796451,
                      "balanced": 71.42208097928437,
                      "main_accuracy": 71.44561157796451,
                      "main_pair_auc": 78.67369951872777,
                      "pair_auc": 78.67369951872777
                    }
                  ],
                  "pred_change_pct": 0.0,
                  "recall_0": 74.61666666666666,
                  "recall_1": 72.54557438794727,
                  "uncontended": 0,
                  "unknown_fit_memory": 0
                },
                "S": {
                  "abs_detail_slot1": 0.7407221843517493,
                  "abs_detail_slot2": 0.7621077666515749,
                  "abs_detail_slot3": 0.6283420066420202,
                  "abs_detail_slot4": 0.6426707475648914,
                  "abs_detail_slot5": 0.5236024288785879,
                  "abs_detail_slot6": 0.6053880670176003,
                  "abs_detail_slot7": 0.6694755022387336,
                  "abs_detail_slot8": 0.5222810569399664,
                  "accuracy": 65.65802987861811,
                  "balanced": 65.63653483992466,
                  "called_0": 51.43403361344538,
                  "called_1": 48.56596638655462,
                  "confusion": [
                    [
                      688,
                      337
                    ],
                    [
                      370,
                      650
                    ]
                  ],
                  "detail_margin_slot1": 0.016848257049115446,
                  "detail_margin_slot2": 0.1681645668800476,
                  "detail_margin_slot3": 0.051884991552867285,
                  "detail_margin_slot4": -0.04762363078423669,
                  "detail_margin_slot5": 0.041548036020922524,
                  "detail_margin_slot6": -0.006860539164641436,
                  "detail_margin_slot7": 0.035598739758170815,
                  "detail_margin_slot8": -0.02410221162008423,
                  "main_accuracy": 71.7046685340803,
                  "main_pair_auc": 77.40664030131828,
                  "max_fit_mib": 1345,
                  "max_observed_fit_mib": 1345,
                  "median_fit_seconds": 94.992,
                  "nll": 1.0624565910131318,
                  "pair_auc": 71.35828123038293,
                  "per_seed": [
                    {
                      "accuracy": 66.58963585434174,
                      "balanced": 66.57485875706215,
                      "main_accuracy": 73.5203081232493,
                      "main_pair_auc": 79.48614145218664,
                      "pair_auc": 71.92656204226826
                    },
                    {
                      "accuracy": 68.70424836601308,
                      "balanced": 68.6647834274953,
                      "main_accuracy": 76.1591970121382,
                      "main_pair_auc": 81.11835739694496,
                      "pair_auc": 74.26182883448419
                    },
                    {
                      "accuracy": 64.92460317460318,
                      "balanced": 64.89736346516007,
                      "main_accuracy": 71.92133520074697,
                      "main_pair_auc": 77.60244611843483,
                      "pair_auc": 71.61770663318686
                    },
                    {
                      "accuracy": 65.67647058823529,
                      "balanced": 65.66525423728814,
                      "main_accuracy": 69.91783380018674,
                      "main_pair_auc": 77.22086838250681,
                      "pair_auc": 72.7913412847876
                    },
                    {
                      "accuracy": 62.39519140989729,
                      "balanced": 62.3804143126177,
                      "main_accuracy": 67.0046685340803,
                      "main_pair_auc": 71.6053881565181,
                      "pair_auc": 66.19396735718769
                    }
                  ],
                  "pred_change_pct": 22.533660130718953,
                  "recall_0": 67.04444444444445,
                  "recall_1": 64.22862523540489,
                  "uncontended": 1,
                  "unknown_fit_memory": 0
                }
              }
            }
          },
          "disposition": "NO_GENERAL_RECIPE",
          "fit_count": 540,
          "fit_seal_sha256": "00764161119dbfa18c91a1c7b1cf3f9814d1ba62b6f27d35433aee111eba07b8",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "332967b1e316ffa85f33026ef18dcba157d57965f826dbfaaf66a9332a74c5bd",
            "artifact_manifest_sha256": "f4b7c18b685f6e478508fc0baca981a179f64591fe97a2a4a27d4557c48060b1",
            "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
            "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx",
            "transfer_bytes": 172171170,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "partitions": {
            "A-M4": {
              "min_leave_person_pp": -0.7400038933965662,
              "passed": false,
              "reference": {
                "cross_guard": true,
                "people": true,
                "robust": true,
                "safety": true,
                "seeds": true,
                "size": true
              },
              "reference_pass": true,
              "reference_utility": true,
              "transfer": {
                "class_balance": false,
                "dataset_signs": true,
                "leave_dataset": false,
                "leave_person": false,
                "people": false,
                "safety": true,
                "seeds": false,
                "size": false
              },
              "transfer_balanced_pp": -0.4717169552691496,
              "transfer_drop_dataset_pp": [
                -0.9357703125504984,
                -1.0891748366013072,
                0.6087616669079517
              ],
              "transfer_pass": false,
              "transfer_pp": -0.47206116074795124,
              "transfer_seed_pp": [
                -1.0222558699295885,
                -0.7141243010911054,
                0.024394603212972665,
                -0.3416053406593482,
                -0.3067148952726868
              ]
            },
            "A-S": {
              "min_leave_person_pp": 1.4184730008646418,
              "passed": false,
              "reference": {
                "people": false,
                "robust": true,
                "safety": true,
                "seeds": true,
                "size": false
              },
              "reference_pass": false,
              "reference_utility": false,
              "transfer": {
                "class_balance": true,
                "dataset_signs": true,
                "leave_dataset": false,
                "leave_person": true,
                "people": true,
                "safety": true,
                "seeds": true,
                "size": true
              },
              "transfer_balanced_pp": 1.7616176849780862,
              "transfer_drop_dataset_pp": [
                2.7807926790124933,
                2.517536181139122,
                -0.013529216412343347
              ],
              "transfer_pass": false,
              "transfer_pp": 1.761599881246424,
              "transfer_seed_pp": [
                1.379478758821724,
                1.6731512060244431,
                1.9740924858958915,
                1.3963261230418094,
                2.3849508324482525
              ]
            },
            "S-M4": {
              "min_leave_person_pp": -2.844896647347628,
              "passed": false,
              "reference": {
                "cross_guard": true,
                "people": true,
                "robust": true,
                "safety": true,
                "seeds": true,
                "size": true
              },
              "reference_pass": true,
              "reference_utility": true,
              "transfer": {
                "class_balance": false,
                "dataset_signs": true,
                "leave_dataset": false,
                "leave_person": false,
                "people": false,
                "safety": false,
                "seeds": false,
                "size": false
              },
              "transfer_balanced_pp": -2.233334640247236,
              "transfer_drop_dataset_pp": [
                -3.7165629915629914,
                -3.6067110177404293,
                0.622290883320295
              ],
              "transfer_pass": false,
              "transfer_pp": -2.233661041994375,
              "transfer_seed_pp": [
                -2.4017346287513126,
                -2.3872755071155485,
                -1.9496978826829188,
                -1.7379314637011576,
                -2.6916657277209395
              ]
            }
          },
          "resource_observation_repair": {
            "manifest_sha256": "30517719a3f881ff5c820ae2ded79a76bd2aee51728664bfc7386245bdcfc625",
            "missing_fits": 5,
            "qualification_gate": "unchanged",
            "scope": "fit telemetry only, no imputation, no performance gate changes"
          },
          "round_id": "mvcnet-sa4-v1",
          "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "S",
              "outer": 0,
              "primary_acc_ties": 1,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 78,
              "seed": 0,
              "source_only_shadow_epoch": 84,
              "task_id": "fit-S-BNCI2014001-seed0-outer0"
            },
            {
              "arm": "S",
              "outer": 2,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 91,
              "seed": 0,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-S-BNCI2014002-seed0-outer2"
            },
            {
              "arm": "A",
              "outer": 0,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 87,
              "seed": 1,
              "source_only_shadow_epoch": 51,
              "task_id": "fit-A-BNCI2014002-seed1-outer0"
            },
            {
              "arm": "A",
              "outer": 3,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 98,
              "seed": 2,
              "source_only_shadow_epoch": 90,
              "task_id": "fit-A-BNCI2014001-seed2-outer3"
            }
          ],
          "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "NO_GENERAL_RECIPE",
        "round_id": "mvcnet-sa4-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-sa4-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-sa4-v1",
      "round_id": "mvcnet-sa4-v1",
      "run": {
        "bundle_id": "2026-12-22_mvcnet_sa4_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 1092,
        "recorded_at": "2026-12-22T15:02:30.673395+00:00",
        "round_id": "mvcnet-sa4-v1",
        "run_prefix": "2026-12-22_mvcnet_sa4_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-22T15:05:26.174992+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-22T15:06:11.514100+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T15:06:59.663910+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
                "execution_seconds": 38.102166414260864,
                "queue_seconds": 3.3225245475769043,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 41.42469096183777
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T15:10:32.056573+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
                "execution_seconds": 238.01395845413208,
                "queue_seconds": 15.806724548339844,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 253.82068300247192
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T16:16:36.915483+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
                "execution_seconds": 4190.715312004089,
                "queue_seconds": 28.05788278579712,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4218.7731947898865
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T19:00:54.325523+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
                "execution_seconds": 13838.038204193115,
                "queue_seconds": 238.7673237323761,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 14076.805527925491
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T19:59:08.723673+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
                "execution_seconds": 17318.520709991455,
                "queue_seconds": 252.76639938354492,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17571.287109375
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T20:29:07.299772+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
                "execution_seconds": 18360.795028924942,
                "queue_seconds": 252.76639938354492,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18613.561428308487
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-22T21:01:02.785124+00:00",
            "result": {
              "analysis_receipt_sha256": "332967b1e316ffa85f33026ef18dcba157d57965f826dbfaaf66a9332a74c5bd",
              "artifact_manifest_sha256": "f4b7c18b685f6e478508fc0baca981a179f64591fe97a2a4a27d4557c48060b1",
              "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-22_mvcnet_sa4_lab10-full-w1",
              "transaction_id": "2026-12-22_mvcnet_sa4_lab10-tx",
              "transfer_bytes": 172171170,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_polar_views_analysis": {
          "check_count": 104,
          "contract_sha256": "2a9c65ad538a3d38566517327a53bbda29497eae81680becbaabf718cc1ba94b",
          "datasets": {
            "BNCI2014001": {
              "arm_means_pct": {
                "A": 62.48070987654321,
                "B0": 56.529706790123456,
                "E": 61.46797839506173,
                "J": 59.40393518518518,
                "P": 59.03742283950617,
                "S0": 58.72878086419753
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    61.111111111111114,
                    63.020833333333336
                  ],
                  [
                    51.388888888888886,
                    50.34722222222222
                  ],
                  [
                    78.29861111111111,
                    77.08333333333333
                  ],
                  [
                    56.770833333333336,
                    55.38194444444444
                  ],
                  [
                    56.076388888888886,
                    55.729166666666664
                  ],
                  [
                    49.479166666666664,
                    51.5625
                  ],
                  [
                    72.04861111111111,
                    73.26388888888889
                  ],
                  [
                    71.70138888888889,
                    72.56944444444444
                  ],
                  [
                    63.888888888888886,
                    64.93055555555556
                  ]
                ],
                "B0": [
                  [
                    64.40972222222223,
                    64.0625
                  ],
                  [
                    40.625,
                    40.625
                  ],
                  [
                    79.16666666666667,
                    75.69444444444444
                  ],
                  [
                    47.74305555555556,
                    46.875
                  ],
                  [
                    43.40277777777778,
                    45.3125
                  ],
                  [
                    44.09722222222222,
                    40.451388888888886
                  ],
                  [
                    55.38194444444444,
                    54.513888888888886
                  ],
                  [
                    69.61805555555556,
                    68.22916666666667
                  ],
                  [
                    68.22916666666667,
                    69.09722222222223
                  ]
                ],
                "E": [
                  [
                    67.88194444444444,
                    68.92361111111111
                  ],
                  [
                    46.875,
                    46.354166666666664
                  ],
                  [
                    79.16666666666667,
                    78.64583333333333
                  ],
                  [
                    58.333333333333336,
                    56.59722222222222
                  ],
                  [
                    46.00694444444444,
                    51.21527777777778
                  ],
                  [
                    46.52777777777778,
                    46.52777777777778
                  ],
                  [
                    65.45138888888889,
                    66.31944444444444
                  ],
                  [
                    74.82638888888889,
                    73.95833333333333
                  ],
                  [
                    66.49305555555556,
                    66.31944444444444
                  ]
                ],
                "J": [
                  [
                    65.625,
                    65.10416666666667
                  ],
                  [
                    42.88194444444444,
                    43.05555555555556
                  ],
                  [
                    81.25,
                    79.34027777777777
                  ],
                  [
                    54.34027777777778,
                    51.90972222222222
                  ],
                  [
                    46.18055555555556,
                    45.138888888888886
                  ],
                  [
                    45.138888888888886,
                    40.104166666666664
                  ],
                  [
                    62.326388888888886,
                    65.79861111111111
                  ],
                  [
                    72.22222222222223,
                    72.56944444444444
                  ],
                  [
                    67.36111111111111,
                    68.92361111111111
                  ]
                ],
                "P": [
                  [
                    65.625,
                    67.53472222222223
                  ],
                  [
                    40.27777777777778,
                    44.44444444444444
                  ],
                  [
                    80.55555555555556,
                    80.38194444444444
                  ],
                  [
                    53.99305555555556,
                    52.604166666666664
                  ],
                  [
                    40.451388888888886,
                    45.486111111111114
                  ],
                  [
                    43.05555555555556,
                    42.013888888888886
                  ],
                  [
                    61.111111111111114,
                    62.673611111111114
                  ],
                  [
                    71.00694444444444,
                    75.34722222222223
                  ],
                  [
                    67.53472222222223,
                    68.57638888888889
                  ]
                ],
                "S0": [
                  [
                    66.66666666666667,
                    67.70833333333333
                  ],
                  [
                    44.44444444444444,
                    43.576388888888886
                  ],
                  [
                    77.43055555555556,
                    78.99305555555556
                  ],
                  [
                    53.81944444444444,
                    51.90972222222222
                  ],
                  [
                    41.84027777777778,
                    44.61805555555556
                  ],
                  [
                    43.229166666666664,
                    41.666666666666664
                  ],
                  [
                    60.763888888888886,
                    59.375
                  ],
                  [
                    73.09027777777777,
                    71.52777777777777
                  ],
                  [
                    67.70833333333333,
                    68.75
                  ]
                ]
              },
              "contrasts": {
                "A-B0": {
                  "average_pp": 5.951003086419753,
                  "by_person": [
                    -2.170138888888889,
                    10.243055555555555,
                    0.2604166666666667,
                    8.76736111111111,
                    11.54513888888889,
                    8.246527777777779,
                    17.708333333333332,
                    3.2118055555555554,
                    -4.253472222222222
                  ],
                  "by_seed": [
                    5.343364197530864,
                    6.558641975308642
                  ],
                  "leave_one_min": 4.481336805555555,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 7,
                  "positive_seeds": 2,
                  "worst": -4.253472222222222
                },
                "A-S0": {
                  "average_pp": 3.751929012345679,
                  "by_person": [
                    -5.121527777777778,
                    6.857638888888889,
                    -0.5208333333333334,
                    3.2118055555555554,
                    12.67361111111111,
                    8.072916666666666,
                    12.586805555555555,
                    -0.1736111111111111,
                    -3.8194444444444446
                  ],
                  "by_seed": [
                    3.5300925925925926,
                    3.9737654320987654
                  ],
                  "leave_one_min": 2.63671875,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 5,
                  "positive_seeds": 2,
                  "worst": -5.121527777777778
                },
                "E-A": {
                  "auc_pp": 0.5825438671696475,
                  "average_pp": -1.0127314814814814,
                  "balanced_pp": -1.0127314814814814,
                  "by_person": [
                    6.336805555555555,
                    -4.253472222222222,
                    1.2152777777777777,
                    1.3888888888888888,
                    -7.291666666666667,
                    -3.9930555555555554,
                    -6.770833333333333,
                    2.2569444444444446,
                    1.9965277777777777
                  ],
                  "by_seed": [
                    -1.0223765432098766,
                    -1.0030864197530864
                  ],
                  "cross_delta": 190,
                  "directional_count_delta": [
                    98,
                    92
                  ],
                  "directional_pp": [
                    1.8904320987654322,
                    1.7746913580246915
                  ],
                  "guard": false,
                  "leave_one_min": -1.9314236111111112,
                  "lose10": 0,
                  "lose5": 2,
                  "positive_people": 5,
                  "positive_seeds": 0,
                  "right_to_wrong": 934,
                  "worst": -7.291666666666667,
                  "wrong_to_right": 829
                },
                "E-B0": {
                  "average_pp": 4.938271604938271,
                  "by_person": [
                    4.166666666666667,
                    5.989583333333333,
                    1.4756944444444444,
                    10.15625,
                    4.253472222222222,
                    4.253472222222222,
                    10.9375,
                    5.46875,
                    -2.2569444444444446
                  ],
                  "by_seed": [
                    4.320987654320987,
                    5.555555555555555
                  ],
                  "leave_one_min": 4.188368055555555,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 2,
                  "worst": -2.2569444444444446
                },
                "E-J": {
                  "auc_pp": 1.7306634373570944,
                  "average_pp": 2.064043209876543,
                  "balanced_pp": 2.064043209876543,
                  "by_person": [
                    3.0381944444444446,
                    3.6458333333333335,
                    -1.3888888888888888,
                    4.340277777777778,
                    2.951388888888889,
                    3.90625,
                    1.8229166666666667,
                    1.9965277777777777,
                    -1.7361111111111112
                  ],
                  "by_seed": [
                    1.5817901234567902,
                    2.5462962962962963
                  ],
                  "cross_delta": -102,
                  "directional_count_delta": [
                    5,
                    -107
                  ],
                  "directional_pp": [
                    0.09645061728395062,
                    -2.064043209876543
                  ],
                  "guard": true,
                  "leave_one_min": 1.7795138888888888,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 7,
                  "positive_seeds": 2,
                  "right_to_wrong": 691,
                  "worst": -1.7361111111111112,
                  "wrong_to_right": 905
                },
                "E-P": {
                  "auc_pp": 1.910659936556911,
                  "average_pp": 2.4305555555555554,
                  "balanced_pp": 2.4305555555555554,
                  "by_person": [
                    1.8229166666666667,
                    4.253472222222222,
                    -1.5625,
                    4.166666666666667,
                    5.642361111111111,
                    3.9930555555555554,
                    3.9930555555555554,
                    1.2152777777777777,
                    -1.6493055555555556
                  ],
                  "by_seed": [
                    3.10570987654321,
                    1.7554012345679013
                  ],
                  "cross_delta": -112,
                  "directional_count_delta": [
                    75,
                    -187
                  ],
                  "directional_pp": [
                    1.4467592592592593,
                    -3.607253086419753
                  ],
                  "guard": false,
                  "leave_one_min": 2.029079861111111,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 7,
                  "positive_seeds": 2,
                  "right_to_wrong": 729,
                  "worst": -1.6493055555555556,
                  "wrong_to_right": 981
                },
                "E-S0": {
                  "average_pp": 2.7391975308641974,
                  "by_person": [
                    1.2152777777777777,
                    2.6041666666666665,
                    0.6944444444444444,
                    4.600694444444445,
                    5.381944444444445,
                    4.079861111111111,
                    5.815972222222222,
                    2.0833333333333335,
                    -1.8229166666666667
                  ],
                  "by_seed": [
                    2.507716049382716,
                    2.970679012345679
                  ],
                  "leave_one_min": 2.3546006944444446,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 2,
                  "worst": -1.8229166666666667
                },
                "J-A": {
                  "auc_pp": -1.148119570187447,
                  "average_pp": -3.0767746913580245,
                  "balanced_pp": -3.0767746913580245,
                  "by_person": [
                    3.298611111111111,
                    -7.899305555555555,
                    2.6041666666666665,
                    -2.951388888888889,
                    -10.243055555555555,
                    -7.899305555555555,
                    -8.59375,
                    0.2604166666666667,
                    3.732638888888889
                  ],
                  "by_seed": [
                    -2.6041666666666665,
                    -3.549382716049383
                  ],
                  "cross_delta": 292,
                  "directional_count_delta": [
                    93,
                    199
                  ],
                  "directional_pp": [
                    1.7939814814814814,
                    3.8387345679012346
                  ],
                  "guard": false,
                  "leave_one_min": -3.927951388888889,
                  "lose10": 1,
                  "lose5": 4,
                  "positive_people": 4,
                  "positive_seeds": 0,
                  "right_to_wrong": 1277,
                  "worst": -10.243055555555555,
                  "wrong_to_right": 958
                },
                "J-B0": {
                  "average_pp": 2.8742283950617282,
                  "by_person": [
                    1.1284722222222223,
                    2.34375,
                    2.8645833333333335,
                    5.815972222222222,
                    1.3020833333333333,
                    0.3472222222222222,
                    9.114583333333334,
                    3.4722222222222223,
                    -0.5208333333333334
                  ],
                  "by_seed": [
                    2.7391975308641974,
                    3.009259259259259
                  ],
                  "leave_one_min": 2.0941840277777777,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 2,
                  "worst": -0.5208333333333334
                },
                "J-P": {
                  "auc_pp": 0.17999649919981664,
                  "average_pp": 0.36651234567901236,
                  "balanced_pp": 0.36651234567901236,
                  "by_person": [
                    -1.2152777777777777,
                    0.6076388888888888,
                    -0.1736111111111111,
                    -0.1736111111111111,
                    2.6909722222222223,
                    0.08680555555555555,
                    2.170138888888889,
                    -0.78125,
                    0.08680555555555555
                  ],
                  "by_seed": [
                    1.5239197530864197,
                    -0.7908950617283951
                  ],
                  "cross_delta": -10,
                  "directional_count_delta": [
                    70,
                    -80
                  ],
                  "directional_pp": [
                    1.3503086419753085,
                    -1.5432098765432098
                  ],
                  "guard": false,
                  "leave_one_min": 0.0759548611111111,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 5,
                  "positive_seeds": 1,
                  "right_to_wrong": 529,
                  "worst": -1.2152777777777777,
                  "wrong_to_right": 567
                },
                "J-S0": {
                  "average_pp": 0.6751543209876543,
                  "by_person": [
                    -1.8229166666666667,
                    -1.0416666666666667,
                    2.0833333333333335,
                    0.2604166666666667,
                    2.4305555555555554,
                    0.1736111111111111,
                    3.9930555555555554,
                    0.08680555555555555,
                    -0.08680555555555555
                  ],
                  "by_seed": [
                    0.9259259259259259,
                    0.4243827160493827
                  ],
                  "leave_one_min": 0.2604166666666667,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 2,
                  "worst": -1.8229166666666667
                },
                "P-A": {
                  "auc_pp": -1.3281160693872636,
                  "average_pp": -3.443287037037037,
                  "balanced_pp": -3.443287037037037,
                  "by_person": [
                    4.513888888888889,
                    -8.506944444444445,
                    2.7777777777777777,
                    -2.7777777777777777,
                    -12.934027777777779,
                    -7.986111111111111,
                    -10.76388888888889,
                    1.0416666666666667,
                    3.6458333333333335
                  ],
                  "by_seed": [
                    -4.128086419753086,
                    -2.7584876543209877
                  ],
                  "cross_delta": 302,
                  "directional_count_delta": [
                    23,
                    279
                  ],
                  "directional_pp": [
                    0.44367283950617287,
                    5.381944444444445
                  ],
                  "guard": false,
                  "leave_one_min": -4.437934027777778,
                  "lose10": 2,
                  "lose5": 4,
                  "positive_people": 4,
                  "positive_seeds": 0,
                  "right_to_wrong": 1310,
                  "worst": -12.934027777777779,
                  "wrong_to_right": 953
                },
                "P-B0": {
                  "average_pp": 2.507716049382716,
                  "by_person": [
                    2.34375,
                    1.7361111111111112,
                    3.0381944444444446,
                    5.989583333333333,
                    -1.3888888888888888,
                    0.2604166666666667,
                    6.944444444444445,
                    4.253472222222222,
                    -0.6076388888888888
                  ],
                  "by_seed": [
                    1.2152777777777777,
                    3.8001543209876543
                  ],
                  "leave_one_min": 1.953125,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 7,
                  "positive_seeds": 2,
                  "worst": -1.3888888888888888
                },
                "P-S0": {
                  "average_pp": 0.30864197530864196,
                  "by_person": [
                    -0.6076388888888888,
                    -1.6493055555555556,
                    2.2569444444444446,
                    0.4340277777777778,
                    -0.2604166666666667,
                    0.08680555555555555,
                    1.8229166666666667,
                    0.8680555555555556,
                    -0.1736111111111111
                  ],
                  "by_seed": [
                    -0.5979938271604939,
                    1.2152777777777777
                  ],
                  "leave_one_min": 0.06510416666666667,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 5,
                  "positive_seeds": 1,
                  "worst": -1.6493055555555556
                }
              },
              "dataset": "BNCI2014001",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 20.789561801486546,
                      "train_acc": 0.7791062801932367,
                      "train_loss": 2.615219624905751,
                      "val_acc": 0.7653256704980843,
                      "val_ce_original": 0.6689002798663245
                    },
                    "selected_epoch_median": 89.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 20.17844854460822,
                        "train_acc": 0.5653774154589372,
                        "train_loss": 4.3049328971183165,
                        "val_acc": 0.5949473180076628,
                        "val_ce_original": 1.0060552079037384
                      },
                      "11-20": {
                        "gradient_l2": 22.695152468151516,
                        "train_acc": 0.6878079710144928,
                        "train_loss": 3.4627487986252223,
                        "val_acc": 0.6893378831417625,
                        "val_ce_original": 0.8133341277528693
                      },
                      "21-30": {
                        "gradient_l2": 22.946024741066825,
                        "train_acc": 0.7215277777777778,
                        "train_loss": 3.1764006985786777,
                        "val_acc": 0.7145234674329503,
                        "val_ce_original": 0.7550573058867897
                      },
                      "81-90": {
                        "gradient_l2": 20.78011565208435,
                        "train_acc": 0.7781431159420289,
                        "train_loss": 2.623822322887479,
                        "val_acc": 0.7495330459770115,
                        "val_ce_original": 0.6817558646202087
                      },
                      "91-100": {
                        "gradient_l2": 21.175883674621584,
                        "train_acc": 0.7827702294685991,
                        "train_loss": 2.583971443429761,
                        "val_acc": 0.7494492337164751,
                        "val_ce_original": 0.6807446707233233
                      }
                    }
                  },
                  "E": {
                    "selected": {
                      "gradient_l2": 18.43339506785075,
                      "train_acc": 0.7445048309178744,
                      "train_loss": 40.5112040305503,
                      "val_acc": 0.7614942528735633,
                      "val_ce_original": 0.6620632134653904
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 4470268399.990038,
                        "train_acc": 0.536105072463768,
                        "train_loss": 20.544494734321972,
                        "val_acc": 0.5726652298850574,
                        "val_ce_original": 1.0380878376629616
                      },
                      "11-20": {
                        "gradient_l2": 3658326792.9231963,
                        "train_acc": 0.6587062198067632,
                        "train_loss": 22.752153288769993,
                        "val_acc": 0.6746827107279694,
                        "val_ce_original": 0.8335870828231176
                      },
                      "21-30": {
                        "gradient_l2": 1787002907.4852648,
                        "train_acc": 0.6894444444444444,
                        "train_loss": 26.454051480919006,
                        "val_acc": 0.6993714080459771,
                        "val_ce_original": 0.7737324828682122
                      },
                      "81-90": {
                        "gradient_l2": 2074624129.0634487,
                        "train_acc": 0.7440775966183576,
                        "train_loss": 53.079658609834205,
                        "val_acc": 0.7459889846743295,
                        "val_ce_original": 0.6757127894240398
                      },
                      "91-100": {
                        "gradient_l2": 1064337527.2485504,
                        "train_acc": 0.7470516304347826,
                        "train_loss": 52.41362123334089,
                        "val_acc": 0.7462763409961686,
                        "val_ce_original": 0.6702969444294771
                      }
                    }
                  },
                  "J": {
                    "selected": {
                      "gradient_l2": 15.612381935119629,
                      "train_acc": 0.6991998792270531,
                      "train_loss": 3.262677700583505,
                      "val_acc": 0.7432950191570882,
                      "val_ce_original": 0.7224304255512026
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.882908990648057,
                        "train_acc": 0.478155193236715,
                        "train_loss": 4.757320571105598,
                        "val_acc": 0.5351412835249042,
                        "val_ce_original": 1.1123195046186447
                      },
                      "11-20": {
                        "gradient_l2": 13.551239411036171,
                        "train_acc": 0.5918825483091787,
                        "train_loss": 4.081977340590451,
                        "val_acc": 0.6387092911877394,
                        "val_ce_original": 0.9284530820890708
                      },
                      "21-30": {
                        "gradient_l2": 14.995706182056002,
                        "train_acc": 0.6294625603864734,
                        "train_loss": 3.809892793953191,
                        "val_acc": 0.6704561781609195,
                        "val_ce_original": 0.8591511244906319
                      },
                      "81-90": {
                        "gradient_l2": 15.335137775209212,
                        "train_acc": 0.6986246980676329,
                        "train_loss": 3.2751431581846138,
                        "val_acc": 0.7245390325670499,
                        "val_ce_original": 0.7360925509532293
                      },
                      "91-100": {
                        "gradient_l2": 15.88282078637017,
                        "train_acc": 0.703636775362319,
                        "train_loss": 3.239334432421059,
                        "val_acc": 0.725969827586207,
                        "val_ce_original": 0.7297040773100324
                      }
                    }
                  },
                  "P": {
                    "selected": {
                      "gradient_l2": 14.296177440219456,
                      "train_acc": 0.6991696859903382,
                      "train_loss": 3.2584933446741653,
                      "val_acc": 0.7437739463601533,
                      "val_ce_original": 0.7330871033447761
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.68531535996331,
                        "train_acc": 0.4880993357487923,
                        "train_loss": 4.7195274067336115,
                        "val_acc": 0.5432411398467434,
                        "val_ce_original": 1.1128593696709033
                      },
                      "11-20": {
                        "gradient_l2": 12.836455800798204,
                        "train_acc": 0.5963677536231884,
                        "train_loss": 4.0637997632282445,
                        "val_acc": 0.6437799329501915,
                        "val_ce_original": 0.930503129451363
                      },
                      "21-30": {
                        "gradient_l2": 14.19414766099718,
                        "train_acc": 0.6313828502415458,
                        "train_loss": 3.808120009200326,
                        "val_acc": 0.676676245210728,
                        "val_ce_original": 0.8644947999715805
                      },
                      "81-90": {
                        "gradient_l2": 14.574151764975653,
                        "train_acc": 0.7002370169082126,
                        "train_loss": 3.277644802281683,
                        "val_acc": 0.725514846743295,
                        "val_ce_original": 0.7453323569397132
                      },
                      "91-100": {
                        "gradient_l2": 15.157801813549465,
                        "train_acc": 0.7048807367149758,
                        "train_loss": 3.242062473456978,
                        "val_acc": 0.7285081417624522,
                        "val_ce_original": 0.7389166758954525
                      }
                    }
                  }
                }
              },
              "profiles": {
                "A": {
                  "abs_detail_slot1": 0.20318688172387084,
                  "abs_detail_slot2": 0.1916523830884375,
                  "abs_detail_slot3": 0.1818486274777125,
                  "abs_detail_slot4": 0.1863819414945478,
                  "abs_detail_slot5": 0.8085789841374037,
                  "abs_detail_slot6": 0.34319175346557823,
                  "abs_detail_slot7": 0.2956947777399754,
                  "abs_detail_slot8": 0.23097410768907892,
                  "accuracy": 62.48070987654321,
                  "balanced": 62.48070987654321,
                  "called_0": 22.04861111111111,
                  "called_1": 24.604552469135804,
                  "called_2": 26.668595679012345,
                  "called_3": 26.67824074074074,
                  "confusion": [
                    [
                      1552,
                      285,
                      410,
                      345
                    ],
                    [
                      227,
                      1601,
                      388,
                      376
                    ],
                    [
                      265,
                      343,
                      1632,
                      352
                    ],
                    [
                      242,
                      322,
                      335,
                      1693
                    ]
                  ],
                  "detail_margin_slot1": 0.001632372038427938,
                  "detail_margin_slot2": -0.008111647841005966,
                  "detail_margin_slot3": -0.01070532926007953,
                  "detail_margin_slot4": -0.00781560703156793,
                  "detail_margin_slot5": 0.22368780852138348,
                  "detail_margin_slot6": 0.013355768625232215,
                  "detail_margin_slot7": 0.014880442013219138,
                  "detail_margin_slot8": -0.0027802127494033885,
                  "full_group_auc": 84.37084726508917,
                  "hands_out": 1519,
                  "main_accuracy": 58.333333333333336,
                  "main_group_auc": 83.53561171124827,
                  "main_pair_auc": 88.63776005944217,
                  "max_fit_mib": 1345,
                  "max_observed_fit_mib": 1345,
                  "median_fit_seconds": 290.4985,
                  "nll": 1.1047890400843725,
                  "others_in": 1172,
                  "pair_auc": 90.50340970793323,
                  "per_seed": [
                    {
                      "accuracy": 62.3070987654321,
                      "balanced": 62.3070987654321,
                      "full_group_auc": 84.43153077846364,
                      "main_accuracy": 57.73533950617284,
                      "main_group_auc": 83.61799661351165,
                      "main_pair_auc": 88.76743255601279,
                      "pair_auc": 90.63455575560128
                    },
                    {
                      "accuracy": 62.65432098765432,
                      "balanced": 62.65432098765432,
                      "full_group_auc": 84.3101637517147,
                      "main_accuracy": 58.93132716049383,
                      "main_group_auc": 83.45322680898491,
                      "main_pair_auc": 88.50808756287151,
                      "pair_auc": 90.3722636602652
                    }
                  ],
                  "pred_change_pct": 21.421682098765434,
                  "recall_0": 59.876543209876544,
                  "recall_1": 61.766975308641975,
                  "recall_2": 62.96296296296296,
                  "recall_3": 65.31635802469135,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 1199
                },
                "E": {
                  "abs_detail_slot1": 0.16272219733676085,
                  "abs_detail_slot2": 0.14823498392799533,
                  "abs_detail_slot3": 0.1452147330984864,
                  "abs_detail_slot4": 0.1449872462197903,
                  "abs_detail_slot5": 0.6287259906188776,
                  "abs_detail_slot6": 0.3080888829337362,
                  "abs_detail_slot7": 0.21287839114184334,
                  "abs_detail_slot8": 0.14210941594799786,
                  "accuracy": 61.46797839506173,
                  "balanced": 61.46797839506173,
                  "called_0": 23.312114197530864,
                  "called_1": 23.28317901234568,
                  "called_2": 27.613811728395063,
                  "called_3": 25.790895061728396,
                  "confusion": [
                    [
                      1511,
                      262,
                      471,
                      348
                    ],
                    [
                      209,
                      1585,
                      426,
                      372
                    ],
                    [
                      343,
                      294,
                      1639,
                      316
                    ],
                    [
                      354,
                      273,
                      327,
                      1638
                    ]
                  ],
                  "detail_margin_slot1": -0.004190596890299731,
                  "detail_margin_slot2": -0.005074085550465374,
                  "detail_margin_slot3": -0.010889187842693104,
                  "detail_margin_slot4": -0.008723881613659959,
                  "detail_margin_slot5": 0.18697050906698978,
                  "detail_margin_slot6": 0.04604666832056091,
                  "detail_margin_slot7": 0.029355399601350734,
                  "detail_margin_slot8": 0.008150630486295487,
                  "full_group_auc": 84.05684692215362,
                  "hands_out": 1617,
                  "main_accuracy": 57.05054012345679,
                  "main_group_auc": 82.37807034465021,
                  "main_pair_auc": 88.75189328989485,
                  "max_fit_mib": 1607,
                  "max_observed_fit_mib": 1607,
                  "median_fit_seconds": 931.5385,
                  "nll": 1.0727206641296068,
                  "others_in": 1264,
                  "pair_auc": 91.08595357510288,
                  "per_seed": [
                    {
                      "accuracy": 61.28472222222222,
                      "balanced": 61.28472222222222,
                      "full_group_auc": 84.03514553326474,
                      "main_accuracy": 57.13734567901235,
                      "main_group_auc": 82.5397590877915,
                      "main_pair_auc": 88.89255044010059,
                      "pair_auc": 91.13315186328305
                    },
                    {
                      "accuracy": 61.651234567901234,
                      "balanced": 61.651234567901234,
                      "full_group_auc": 84.07854831104252,
                      "main_accuracy": 56.963734567901234,
                      "main_group_auc": 82.21638160150893,
                      "main_pair_auc": 88.61123613968908,
                      "pair_auc": 91.03875528692272
                    }
                  ],
                  "pred_change_pct": 19.347993827160494,
                  "recall_0": 58.29475308641975,
                  "recall_1": 61.14969135802469,
                  "recall_2": 63.233024691358025,
                  "recall_3": 63.19444444444444,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 1114
                },
                "J": {
                  "abs_detail_slot1": 0.0822675378028537,
                  "abs_detail_slot2": 0.08030578903283006,
                  "abs_detail_slot3": 0.08452596779651853,
                  "abs_detail_slot4": 0.0840690195567229,
                  "abs_detail_slot5": 0.20027663740660046,
                  "abs_detail_slot6": 0.14778054166271673,
                  "abs_detail_slot7": 0.10100088835942839,
                  "abs_detail_slot8": 0.0834697414297218,
                  "accuracy": 59.40393518518518,
                  "balanced": 59.40393518518518,
                  "called_0": 24.556327160493826,
                  "called_1": 23.119212962962962,
                  "called_2": 28.395061728395063,
                  "called_3": 23.92939814814815,
                  "confusion": [
                    [
                      1497,
                      262,
                      524,
                      309
                    ],
                    [
                      259,
                      1554,
                      452,
                      327
                    ],
                    [
                      380,
                      325,
                      1575,
                      312
                    ],
                    [
                      410,
                      256,
                      393,
                      1533
                    ]
                  ],
                  "detail_margin_slot1": -0.004079820252886583,
                  "detail_margin_slot2": -0.0021584488280493217,
                  "detail_margin_slot3": -0.0038125680867202097,
                  "detail_margin_slot4": -0.002139506628682054,
                  "detail_margin_slot5": 0.03552257050905578,
                  "detail_margin_slot6": 0.0030573229805572182,
                  "detail_margin_slot7": 0.0062356035918947695,
                  "detail_margin_slot8": 0.003475403324353541,
                  "full_group_auc": 82.89562167781206,
                  "hands_out": 1612,
                  "main_accuracy": 58.883101851851855,
                  "main_group_auc": 83.02529417438271,
                  "main_pair_auc": 89.21092678326477,
                  "max_fit_mib": 1607,
                  "max_observed_fit_mib": 1607,
                  "median_fit_seconds": 961.624,
                  "nll": 1.1332276151390595,
                  "others_in": 1371,
                  "pair_auc": 89.35529013774578,
                  "per_seed": [
                    {
                      "accuracy": 59.70293209876543,
                      "balanced": 59.70293209876543,
                      "full_group_auc": 83.21303798010973,
                      "main_accuracy": 59.1820987654321,
                      "main_group_auc": 83.12998328189299,
                      "main_pair_auc": 89.30228695130317,
                      "pair_auc": 89.51644304412439
                    },
                    {
                      "accuracy": 59.10493827160494,
                      "balanced": 59.10493827160494,
                      "full_group_auc": 82.5782053755144,
                      "main_accuracy": 58.58410493827161,
                      "main_group_auc": 82.92060506687241,
                      "main_pair_auc": 89.11956661522635,
                      "pair_auc": 89.19413723136716
                    }
                  ],
                  "pred_change_pct": 8.61304012345679,
                  "recall_0": 57.754629629629626,
                  "recall_1": 59.9537037037037,
                  "recall_2": 60.763888888888886,
                  "recall_3": 59.14351851851852,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 1226
                },
                "P": {
                  "abs_detail_slot1": 0.0,
                  "abs_detail_slot2": 0.0,
                  "abs_detail_slot3": 0.0,
                  "abs_detail_slot4": 0.0,
                  "abs_detail_slot5": 0.0,
                  "abs_detail_slot6": 0.0,
                  "abs_detail_slot7": 0.0,
                  "abs_detail_slot8": 0.0,
                  "accuracy": 59.03742283950617,
                  "balanced": 59.03742283950617,
                  "called_0": 25.62692901234568,
                  "called_1": 23.49537037037037,
                  "called_2": 26.929012345679013,
                  "called_3": 23.948688271604937,
                  "confusion": [
                    [
                      1529,
                      285,
                      486,
                      292
                    ],
                    [
                      277,
                      1551,
                      431,
                      333
                    ],
                    [
                      428,
                      333,
                      1507,
                      324
                    ],
                    [
                      423,
                      267,
                      368,
                      1534
                    ]
                  ],
                  "detail_margin_slot1": 0.0,
                  "detail_margin_slot2": 0.0,
                  "detail_margin_slot3": 0.0,
                  "detail_margin_slot4": 0.0,
                  "detail_margin_slot5": 0.0,
                  "detail_margin_slot6": 0.0,
                  "detail_margin_slot7": 0.0,
                  "detail_margin_slot8": 0.0,
                  "full_group_auc": 82.98798653978052,
                  "hands_out": 1542,
                  "main_accuracy": 59.03742283950617,
                  "main_group_auc": 82.98798653978052,
                  "main_pair_auc": 89.17529363854597,
                  "max_fit_mib": 1593,
                  "max_observed_fit_mib": 1593,
                  "median_fit_seconds": 966.3365,
                  "nll": 1.1342708842382792,
                  "others_in": 1451,
                  "pair_auc": 89.17529363854597,
                  "per_seed": [
                    {
                      "accuracy": 58.17901234567901,
                      "balanced": 58.17901234567901,
                      "full_group_auc": 82.5349365569273,
                      "main_accuracy": 58.17901234567901,
                      "main_group_auc": 82.5349365569273,
                      "main_pair_auc": 89.19770947645176,
                      "pair_auc": 89.19770947645176
                    },
                    {
                      "accuracy": 59.895833333333336,
                      "balanced": 59.895833333333336,
                      "full_group_auc": 83.44103652263374,
                      "main_accuracy": 59.895833333333336,
                      "main_group_auc": 83.44103652263374,
                      "main_pair_auc": 89.15287780064016,
                      "pair_auc": 89.15287780064016
                    }
                  ],
                  "pred_change_pct": 0.0,
                  "recall_0": 58.989197530864196,
                  "recall_1": 59.83796296296296,
                  "recall_2": 58.14043209876543,
                  "recall_3": 59.1820987654321,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 1254
                }
              }
            },
            "Zhou2016": {
              "arm_means_pct": {
                "A": 69.71031746031746,
                "B0": 82.02310924369748,
                "E": 77.43615779645191,
                "J": 82.17682072829132,
                "P": 82.6516106442577,
                "S0": 82.20891690009337
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    60.50420168067227,
                    68.0672268907563
                  ],
                  [
                    68.0,
                    67.0
                  ],
                  [
                    74.0,
                    79.0
                  ],
                  [
                    75.55555555555556,
                    65.55555555555556
                  ]
                ],
                "B0": [
                  [
                    83.19327731092437,
                    78.99159663865547
                  ],
                  [
                    77.0,
                    77.0
                  ],
                  [
                    82.0,
                    88.0
                  ],
                  [
                    87.77777777777777,
                    82.22222222222223
                  ]
                ],
                "E": [
                  [
                    73.94957983193277,
                    71.42857142857143
                  ],
                  [
                    69.0,
                    72.0
                  ],
                  [
                    84.0,
                    88.0
                  ],
                  [
                    83.33333333333333,
                    77.77777777777777
                  ]
                ],
                "J": [
                  [
                    86.5546218487395,
                    83.19327731092437
                  ],
                  [
                    74.0,
                    74.0
                  ],
                  [
                    85.0,
                    88.0
                  ],
                  [
                    85.55555555555556,
                    81.11111111111111
                  ]
                ],
                "P": [
                  [
                    81.5126050420168,
                    84.03361344537815
                  ],
                  [
                    79.0,
                    75.0
                  ],
                  [
                    88.0,
                    87.0
                  ],
                  [
                    85.55555555555556,
                    81.11111111111111
                  ]
                ],
                "S0": [
                  [
                    84.87394957983193,
                    82.3529411764706
                  ],
                  [
                    78.0,
                    74.0
                  ],
                  [
                    86.0,
                    88.0
                  ],
                  [
                    84.44444444444444,
                    80.0
                  ]
                ]
              },
              "contrasts": {
                "A-B0": {
                  "average_pp": -12.31279178338002,
                  "by_person": [
                    -16.80672268907563,
                    -9.5,
                    -8.5,
                    -14.444444444444445
                  ],
                  "by_seed": [
                    -12.97782446311858,
                    -11.647759103641457
                  ],
                  "leave_one_min": -13.583722377840026,
                  "lose10": 2,
                  "lose5": 4,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -16.80672268907563
                },
                "A-S0": {
                  "average_pp": -12.49859943977591,
                  "by_person": [
                    -19.327731092436974,
                    -8.5,
                    -10.5,
                    -11.666666666666666
                  ],
                  "by_seed": [
                    -13.814659197012139,
                    -11.182539682539682
                  ],
                  "leave_one_min": -13.831465919701214,
                  "lose10": 3,
                  "lose5": 4,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -19.327731092436974
                },
                "E-A": {
                  "auc_pp": 10.672504708097904,
                  "average_pp": 7.725840336134453,
                  "balanced_pp": 7.727754237288136,
                  "by_person": [
                    8.403361344537815,
                    3.0,
                    9.5,
                    10.0
                  ],
                  "by_seed": [
                    8.055788982259571,
                    7.395891690009337
                  ],
                  "leave_one_min": 6.9677871148459385,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 4,
                  "positive_seeds": 2,
                  "right_to_wrong": 63,
                  "worst": 3.0,
                  "wrong_to_right": 126
                },
                "E-B0": {
                  "average_pp": -4.586951447245565,
                  "by_person": [
                    -8.403361344537815,
                    -6.5,
                    1.0,
                    -4.444444444444445
                  ],
                  "by_seed": [
                    -4.9220354808590105,
                    -4.2518674136321195
                  ],
                  "leave_one_min": -6.4492685963274194,
                  "lose10": 0,
                  "lose5": 2,
                  "positive_people": 1,
                  "positive_seeds": 0,
                  "worst": -8.403361344537815
                },
                "E-J": {
                  "auc_pp": -2.7376658296714993,
                  "average_pp": -4.7406629318394025,
                  "balanced_pp": -4.754119585687382,
                  "by_person": [
                    -12.184873949579831,
                    -3.5,
                    -0.5,
                    -2.7777777777777777
                  ],
                  "by_seed": [
                    -5.206816059757236,
                    -4.2745098039215685
                  ],
                  "leave_one_min": -6.154217242452536,
                  "lose10": 1,
                  "lose5": 1,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "right_to_wrong": 72,
                  "worst": -12.184873949579831,
                  "wrong_to_right": 30
                },
                "E-P": {
                  "auc_pp": -3.8785478133500817,
                  "average_pp": -5.215452847805789,
                  "balanced_pp": -5.219161958568738,
                  "by_person": [
                    -10.084033613445378,
                    -6.5,
                    -1.5,
                    -2.7777777777777777
                  ],
                  "by_seed": [
                    -5.946311858076564,
                    -4.484593837535014
                  ],
                  "leave_one_min": -6.453937130407718,
                  "lose10": 1,
                  "lose5": 2,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "right_to_wrong": 72,
                  "worst": -10.084033613445378,
                  "wrong_to_right": 27
                },
                "E-S0": {
                  "average_pp": -4.772759103641457,
                  "by_person": [
                    -10.92436974789916,
                    -5.5,
                    -1.0,
                    -1.6666666666666667
                  ],
                  "by_seed": [
                    -5.758870214752568,
                    -3.7866479925303453
                  ],
                  "leave_one_min": -6.030345471521942,
                  "lose10": 1,
                  "lose5": 2,
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "worst": -10.92436974789916
                },
                "J-A": {
                  "auc_pp": 13.410170537769403,
                  "average_pp": 12.466503267973856,
                  "balanced_pp": 12.481873822975517,
                  "by_person": [
                    20.58823529411765,
                    6.5,
                    10.0,
                    12.777777777777779
                  ],
                  "by_seed": [
                    13.262605042016807,
                    11.670401493930905
                  ],
                  "leave_one_min": 9.75925925925926,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 4,
                  "positive_seeds": 2,
                  "right_to_wrong": 69,
                  "worst": 6.5,
                  "wrong_to_right": 174
                },
                "J-B0": {
                  "average_pp": 0.15371148459383754,
                  "by_person": [
                    3.7815126050420167,
                    -3.0,
                    1.5,
                    -1.6666666666666667
                  ],
                  "by_seed": [
                    0.28478057889822594,
                    0.022642390289449112
                  ],
                  "leave_one_min": -1.0555555555555556,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 2,
                  "positive_seeds": 2,
                  "worst": -3.0
                },
                "J-P": {
                  "auc_pp": -1.1408819836785824,
                  "average_pp": -0.47478991596638653,
                  "balanced_pp": -0.4650423728813559,
                  "by_person": [
                    2.100840336134454,
                    -3.0,
                    -1.0,
                    0.0
                  ],
                  "by_seed": [
                    -0.7394957983193278,
                    -0.21008403361344538
                  ],
                  "leave_one_min": -1.3333333333333333,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 1,
                  "positive_seeds": 0,
                  "right_to_wrong": 34,
                  "worst": -3.0,
                  "wrong_to_right": 31
                },
                "J-S0": {
                  "average_pp": -0.03209617180205415,
                  "by_person": [
                    1.2605042016806722,
                    -2.0,
                    -0.5,
                    1.1111111111111112
                  ],
                  "by_seed": [
                    -0.5520541549953315,
                    0.48786181139122314
                  ],
                  "leave_one_min": -0.46296296296296297,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 2,
                  "positive_seeds": 1,
                  "worst": -2.0
                },
                "P-A": {
                  "auc_pp": 14.551052521447986,
                  "average_pp": 12.941293183940243,
                  "balanced_pp": 12.946916195856874,
                  "by_person": [
                    18.48739495798319,
                    9.5,
                    11.0,
                    12.777777777777779
                  ],
                  "by_seed": [
                    14.002100840336135,
                    11.880485527544351
                  ],
                  "leave_one_min": 11.092592592592593,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 4,
                  "positive_seeds": 2,
                  "right_to_wrong": 57,
                  "worst": 9.5,
                  "wrong_to_right": 165
                },
                "P-B0": {
                  "average_pp": 0.6285014005602241,
                  "by_person": [
                    1.680672268907563,
                    0.0,
                    2.5,
                    -1.6666666666666667
                  ],
                  "by_seed": [
                    1.0242763772175536,
                    0.2327264239028945
                  ],
                  "leave_one_min": 0.004668534080298786,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 2,
                  "positive_seeds": 2,
                  "worst": -1.6666666666666667
                },
                "P-S0": {
                  "average_pp": 0.4426937441643324,
                  "by_person": [
                    -0.8403361344537815,
                    1.0,
                    0.5,
                    1.1111111111111112
                  ],
                  "by_seed": [
                    0.18744164332399627,
                    0.6979458450046685
                  ],
                  "leave_one_min": 0.21988795518207283,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 3,
                  "positive_seeds": 2,
                  "worst": -0.8403361344537815
                }
              },
              "dataset": "Zhou2016",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 15.25629997253418,
                      "train_acc": 0.9820704180387777,
                      "train_loss": 0.44492238480597734,
                      "val_acc": 0.8073380144605116,
                      "val_ce_original": 0.5241000168025494
                    },
                    "selected_epoch_median": 80.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.492119956016541,
                        "train_acc": 0.7192315160218771,
                        "train_loss": 2.3022542383521793,
                        "val_acc": 0.583289592602892,
                        "val_ce_original": 0.6838537350296974
                      },
                      "11-20": {
                        "gradient_l2": 16.38533147573471,
                        "train_acc": 0.8766154143843772,
                        "train_loss": 1.5726829478517175,
                        "val_acc": 0.6858688473303671,
                        "val_ce_original": 0.6144252672791481
                      },
                      "21-30": {
                        "gradient_l2": 16.471271693706512,
                        "train_acc": 0.9385578736590267,
                        "train_loss": 1.1123513847589492,
                        "val_acc": 0.7317577255978864,
                        "val_ce_original": 0.5664765030145645
                      },
                      "81-90": {
                        "gradient_l2": 11.780863678455354,
                        "train_acc": 0.9881577835308353,
                        "train_loss": 0.3760129498317838,
                        "val_acc": 0.762710737625139,
                        "val_ce_original": 0.5597824811935426
                      },
                      "91-100": {
                        "gradient_l2": 11.202457928657532,
                        "train_acc": 0.9895722888659862,
                        "train_loss": 0.33913292991928756,
                        "val_acc": 0.7600973738181313,
                        "val_ce_original": 0.5632242754101753
                      }
                    }
                  },
                  "E": {
                    "selected": {
                      "gradient_l2": 9.516680598258972,
                      "train_acc": 0.9438318732840058,
                      "train_loss": 0.8171136472374201,
                      "val_acc": 0.894235782814238,
                      "val_ce_original": 0.30344880372285843
                    },
                    "selected_epoch_median": 84.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 7.893539208173751,
                        "train_acc": 0.6821881937543969,
                        "train_loss": 2.5138685617595913,
                        "val_acc": 0.5445410264877641,
                        "val_ce_original": 0.6879279226064682
                      },
                      "11-20": {
                        "gradient_l2": 9.423878598213195,
                        "train_acc": 0.8540555992395562,
                        "train_loss": 1.7914459265768528,
                        "val_acc": 0.7461452395022247,
                        "val_ce_original": 0.5499480172991753
                      },
                      "21-30": {
                        "gradient_l2": 10.427200973033905,
                        "train_acc": 0.9068543028512536,
                        "train_loss": 1.2984921988099813,
                        "val_acc": 0.8317620707035593,
                        "val_ce_original": 0.3798791844397783
                      },
                      "81-90": {
                        "gradient_l2": 11.33827111721039,
                        "train_acc": 0.9603013528809541,
                        "train_loss": 0.6802692018449308,
                        "val_acc": 0.8431027965100111,
                        "val_ce_original": 0.31357495710253713
                      },
                      "91-100": {
                        "gradient_l2": 11.018811142444612,
                        "train_acc": 0.9606643156005945,
                        "train_loss": 0.6519523737952113,
                        "val_acc": 0.8467003267519466,
                        "val_ce_original": 0.31776021514087915
                      }
                    }
                  },
                  "J": {
                    "selected": {
                      "gradient_l2": 12.128632843494415,
                      "train_acc": 0.9069900246500945,
                      "train_loss": 0.7772084251046181,
                      "val_acc": 0.9229047900444939,
                      "val_ce_original": 0.26638236828148365
                    },
                    "selected_epoch_median": 78.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 7.482888269424438,
                        "train_acc": 0.6083080741720115,
                        "train_loss": 2.5626526184380056,
                        "val_acc": 0.525721287541713,
                        "val_ce_original": 0.6901613011956216
                      },
                      "11-20": {
                        "gradient_l2": 8.487212586402894,
                        "train_acc": 0.7948635194340196,
                        "train_loss": 1.8688819784671067,
                        "val_acc": 0.737468497983871,
                        "val_ce_original": 0.5688072919845581
                      },
                      "21-30": {
                        "gradient_l2": 10.178305011987687,
                        "train_acc": 0.8558673195999047,
                        "train_loss": 1.3682975076138972,
                        "val_acc": 0.8498724711484983,
                        "val_ce_original": 0.381798554956913
                      },
                      "81-90": {
                        "gradient_l2": 11.778441739082336,
                        "train_acc": 0.9138845464368911,
                        "train_loss": 0.7432116618379951,
                        "val_acc": 0.8705401835372635,
                        "val_ce_original": 0.279686719737947
                      },
                      "91-100": {
                        "gradient_l2": 11.055858409404756,
                        "train_acc": 0.9188883120433711,
                        "train_loss": 0.7130915364250541,
                        "val_acc": 0.872409013487208,
                        "val_ce_original": 0.2774159401655197
                      }
                    }
                  },
                  "P": {
                    "selected": {
                      "gradient_l2": 10.726986408233643,
                      "train_acc": 0.93318230702165,
                      "train_loss": 0.7465078365057707,
                      "val_acc": 0.9124200500556174,
                      "val_ce_original": 0.26539864018559456
                    },
                    "selected_epoch_median": 81.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 6.442768251895904,
                        "train_acc": 0.6387461839231016,
                        "train_loss": 2.5601262360811234,
                        "val_acc": 0.535315715378198,
                        "val_ce_original": 0.6903616935014725
                      },
                      "11-20": {
                        "gradient_l2": 7.548725026845933,
                        "train_acc": 0.8403339824342413,
                        "train_loss": 1.8502182576805355,
                        "val_acc": 0.7646645143909899,
                        "val_ce_original": 0.5624352313578129
                      },
                      "21-30": {
                        "gradient_l2": 9.669649302959442,
                        "train_acc": 0.8886101456148563,
                        "train_loss": 1.347537328861654,
                        "val_acc": 0.8438999061457175,
                        "val_ce_original": 0.37413382567465303
                      },
                      "81-90": {
                        "gradient_l2": 10.988693004846573,
                        "train_acc": 0.9248906767963363,
                        "train_loss": 0.753796537220478,
                        "val_acc": 0.8720312065489433,
                        "val_ce_original": 0.27531354036182165
                      },
                      "91-100": {
                        "gradient_l2": 11.036134678125382,
                        "train_acc": 0.9307452290912177,
                        "train_loss": 0.7215122445486486,
                        "val_acc": 0.8746126338292547,
                        "val_ce_original": 0.27532916218042375
                      }
                    }
                  }
                }
              },
              "profiles": {
                "A": {
                  "abs_detail_slot1": 0.5302418537558191,
                  "abs_detail_slot2": 0.5852849634342092,
                  "abs_detail_slot3": 0.47067848677027746,
                  "abs_detail_slot4": 0.4872125648444623,
                  "abs_detail_slot5": 0.45168905986860913,
                  "abs_detail_slot6": 0.4864541519765764,
                  "abs_detail_slot7": 0.48692575544330713,
                  "abs_detail_slot8": 0.4209774114021638,
                  "accuracy": 69.71031746031746,
                  "balanced": 69.68938323917138,
                  "called_0": 50.909897292250236,
                  "called_1": 49.090102707749764,
                  "confusion": [
                    [
                      289,
                      121
                    ],
                    [
                      129,
                      279
                    ]
                  ],
                  "detail_margin_slot1": 0.007573129619911765,
                  "detail_margin_slot2": 0.1356888692044526,
                  "detail_margin_slot3": 0.041892012698326986,
                  "detail_margin_slot4": -0.0484175828425286,
                  "detail_margin_slot5": 0.05466207515239144,
                  "detail_margin_slot6": 0.0020068856955132077,
                  "detail_margin_slot7": 0.02897334881810379,
                  "detail_margin_slot8": -0.014885372912949226,
                  "main_accuracy": 73.35620915032679,
                  "main_pair_auc": 80.48675873613729,
                  "max_fit_mib": 1345,
                  "max_observed_fit_mib": 1345,
                  "median_fit_seconds": 53.0065,
                  "nll": 1.0593637161264784,
                  "pair_auc": 77.18076794308433,
                  "per_seed": [
                    {
                      "accuracy": 69.51493930905696,
                      "balanced": 69.48775894538606,
                      "main_accuracy": 75.5046685340803,
                      "main_pair_auc": 82.09378112575854,
                      "pair_auc": 78.34240845365139
                    },
                    {
                      "accuracy": 69.90569561157797,
                      "balanced": 69.89100753295669,
                      "main_accuracy": 71.2077497665733,
                      "main_pair_auc": 78.87973634651601,
                      "pair_auc": 76.01912743251727
                    }
                  ],
                  "pred_change_pct": 13.929038281979459,
                  "recall_0": 70.56944444444444,
                  "recall_1": 68.80932203389831,
                  "uncontended": 0,
                  "unknown_fit_memory": 0
                },
                "E": {
                  "abs_detail_slot1": 0.45229204099794496,
                  "abs_detail_slot2": 0.42348341278790025,
                  "abs_detail_slot3": 0.32168462261522357,
                  "abs_detail_slot4": 0.2938436953861026,
                  "abs_detail_slot5": 0.23809338212232256,
                  "abs_detail_slot6": 0.20922442958733684,
                  "abs_detail_slot7": 0.1749575240949376,
                  "abs_detail_slot8": 0.23353496337537782,
                  "accuracy": 77.43615779645191,
                  "balanced": 77.41713747645952,
                  "called_0": 49.76925770308123,
                  "called_1": 50.23074229691877,
                  "confusion": [
                    [
                      317,
                      93
                    ],
                    [
                      94,
                      314
                    ]
                  ],
                  "detail_margin_slot1": 0.02653910387665201,
                  "detail_margin_slot2": 0.07304147736269333,
                  "detail_margin_slot3": 0.023627470747011957,
                  "detail_margin_slot4": -0.02931112919317378,
                  "detail_margin_slot5": 0.015743461659256375,
                  "detail_margin_slot6": -0.019662386280610997,
                  "detail_margin_slot7": 0.0008073908069070545,
                  "detail_margin_slot8": -0.012482317909683908,
                  "main_accuracy": 81.94502801120449,
                  "main_pair_auc": 91.91742310106716,
                  "max_fit_mib": 1587,
                  "max_observed_fit_mib": 1587,
                  "median_fit_seconds": 84.372,
                  "nll": 0.5195186851500571,
                  "pair_auc": 87.85327265118224,
                  "per_seed": [
                    {
                      "accuracy": 77.57072829131653,
                      "balanced": 77.55790960451978,
                      "main_accuracy": 82.03618113912232,
                      "main_pair_auc": 92.12278510148568,
                      "pair_auc": 88.13297342540281
                    },
                    {
                      "accuracy": 77.3015873015873,
                      "balanced": 77.27636534839925,
                      "main_accuracy": 81.85387488328665,
                      "main_pair_auc": 91.71206110064867,
                      "pair_auc": 87.57357187696171
                    }
                  ],
                  "pred_change_pct": 9.793650793650794,
                  "recall_0": 77.13888888888889,
                  "recall_1": 77.69538606403013,
                  "uncontended": 0,
                  "unknown_fit_memory": 0
                },
                "J": {
                  "abs_detail_slot1": 0.14748348383592416,
                  "abs_detail_slot2": 0.11628182679270835,
                  "abs_detail_slot3": 0.15360459171453708,
                  "abs_detail_slot4": 0.17852647795657095,
                  "abs_detail_slot5": 0.12849510485779123,
                  "abs_detail_slot6": 0.1737652738517147,
                  "abs_detail_slot7": 0.13964350513898574,
                  "abs_detail_slot8": 0.13539010302557447,
                  "accuracy": 82.17682072829132,
                  "balanced": 82.17125706214689,
                  "called_0": 50.193627450980394,
                  "called_1": 49.806372549019606,
                  "confusion": [
                    [
                      338,
                      72
                    ],
                    [
                      73,
                      335
                    ]
                  ],
                  "detail_margin_slot1": 0.0005286187227305811,
                  "detail_margin_slot2": 0.006841822137449296,
                  "detail_margin_slot3": 0.020009601798478757,
                  "detail_margin_slot4": -0.01738719532244666,
                  "detail_margin_slot5": 0.012196563714037316,
                  "detail_margin_slot6": -0.012849262306868198,
                  "detail_margin_slot7": -0.0035132657102368856,
                  "detail_margin_slot8": -0.0054660778957847786,
                  "main_accuracy": 83.05532212885154,
                  "main_pair_auc": 91.80619899560577,
                  "max_fit_mib": 1587,
                  "max_observed_fit_mib": 1587,
                  "median_fit_seconds": 165.597,
                  "nll": 0.45601500009864226,
                  "pair_auc": 90.59093848085374,
                  "per_seed": [
                    {
                      "accuracy": 82.77754435107376,
                      "balanced": 82.7737758945386,
                      "main_accuracy": 83.53968253968254,
                      "main_pair_auc": 92.17438585478133,
                      "pair_auc": 91.13729022808118
                    },
                    {
                      "accuracy": 81.57609710550886,
                      "balanced": 81.56873822975518,
                      "main_accuracy": 82.57096171802054,
                      "main_pair_auc": 91.43801213643022,
                      "pair_auc": 90.04458673362629
                    }
                  ],
                  "pred_change_pct": 5.198062558356676,
                  "recall_0": 82.29166666666667,
                  "recall_1": 82.05084745762711,
                  "uncontended": 0,
                  "unknown_fit_memory": 0
                },
                "P": {
                  "abs_detail_slot1": 0.0,
                  "abs_detail_slot2": 0.0,
                  "abs_detail_slot3": 0.0,
                  "abs_detail_slot4": 0.0,
                  "abs_detail_slot5": 0.0,
                  "abs_detail_slot6": 0.0,
                  "abs_detail_slot7": 0.0,
                  "abs_detail_slot8": 0.0,
                  "accuracy": 82.6516106442577,
                  "balanced": 82.63629943502825,
                  "called_0": 52.84908963585434,
                  "called_1": 47.15091036414566,
                  "confusion": [
                    [
                      351,
                      59
                    ],
                    [
                      83,
                      325
                    ]
                  ],
                  "detail_margin_slot1": 0.0,
                  "detail_margin_slot2": 0.0,
                  "detail_margin_slot3": 0.0,
                  "detail_margin_slot4": 0.0,
                  "detail_margin_slot5": 0.0,
                  "detail_margin_slot6": 0.0,
                  "detail_margin_slot7": 0.0,
                  "detail_margin_slot8": 0.0,
                  "main_accuracy": 82.6516106442577,
                  "main_pair_auc": 91.73182046453232,
                  "max_fit_mib": 1573,
                  "max_observed_fit_mib": 1573,
                  "median_fit_seconds": 85.225,
                  "nll": 0.42883754606139163,
                  "pair_auc": 91.73182046453232,
                  "per_seed": [
                    {
                      "accuracy": 83.5170401493931,
                      "balanced": 83.49552730696799,
                      "main_accuracy": 83.5170401493931,
                      "main_pair_auc": 92.42676082862523,
                      "pair_auc": 92.42676082862523
                    },
                    {
                      "accuracy": 81.78618113912232,
                      "balanced": 81.77707156308851,
                      "main_accuracy": 81.78618113912232,
                      "main_pair_auc": 91.03688010043943,
                      "pair_auc": 91.03688010043943
                    }
                  ],
                  "pred_change_pct": 0.0,
                  "recall_0": 85.41666666666667,
                  "recall_1": 79.85593220338983,
                  "uncontended": 0,
                  "unknown_fit_memory": 0
                }
              }
            }
          },
          "disposition": "NO_DUAL_UTILITY",
          "fit_count": 104,
          "fit_seal_sha256": "c0015e6fd79ee8da27f05ced84f8bec180ecd86aac3adb38fd79e00fd699d552",
          "hosts_sha256": "dad09603083c3f13a654162c27fc15f03bbb6507264a41c1707d724437348bca",
          "intake_proof": {
            "analysis_receipt_sha256": "14142f9bcc23529bd938af92b724e6b969626e9a63eebb237fa3e684ec61d15d",
            "artifact_manifest_sha256": "5b4387d07f33bdd9de0a225b48803cac00d9b5b35410f027d3bbd11043935ec4",
            "contract_sha256": "2a9c65ad538a3d38566517327a53bbda29497eae81680becbaabf718cc1ba94b",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
            "transaction_id": "2026-12-23_mvcnet_polar_views_lab10-tx",
            "transfer_bytes": 34974185,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "partitions": {
            "E": {
              "passed": false,
              "reference": {
                "cross_guard": false,
                "leave_one": true,
                "people": true,
                "protect_A": false,
                "protect_P": true,
                "retain_A": false,
                "seeds": true,
                "size": true
              },
              "reference_pass": false,
              "transfer": {
                "leave_one": true,
                "people": true,
                "protect_A": true,
                "protect_P": false,
                "retain_P": false,
                "retain_S0": false,
                "seeds": true,
                "size": true
              },
              "transfer_pass": false
            },
            "E-J": {
              "criteria": {
                "leave_one": true,
                "people": true,
                "protect_reference": true,
                "protect_transfer": false,
                "seeds": true,
                "size": true,
                "zhou": false
              },
              "passed": false
            },
            "J": {
              "passed": false,
              "reference": {
                "cross_guard": false,
                "leave_one": true,
                "people": true,
                "protect_A": false,
                "protect_P": true,
                "retain_A": false,
                "seeds": false,
                "size": false
              },
              "reference_pass": false,
              "transfer": {
                "leave_one": true,
                "people": true,
                "protect_A": true,
                "protect_P": true,
                "retain_P": true,
                "retain_S0": true,
                "seeds": true,
                "size": true
              },
              "transfer_pass": true
            }
          },
          "round_id": "mvcnet-polar-views-v1",
          "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "transaction_id": "2026-12-23_mvcnet_polar_views_lab10-tx",
          "utility_pass": {
            "E": false,
            "E-J": false,
            "J": false
          }
        },
        "next_training_authorized": false,
        "reason": "NO_DUAL_UTILITY",
        "round_id": "mvcnet-polar-views-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-polar-views-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-polar-views-v1",
      "round_id": "mvcnet-polar-views-v1",
      "run": {
        "bundle_id": "2026-12-23_mvcnet_polar_views_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 216,
        "recorded_at": "2026-12-22T21:49:21.568002+00:00",
        "round_id": "mvcnet-polar-views-v1",
        "run_prefix": "2026-12-23_mvcnet_polar_views_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-22T21:51:58.072228+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-22T21:52:29.684027+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T21:53:05.790269+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2a9c65ad538a3d38566517327a53bbda29497eae81680becbaabf718cc1ba94b",
                "execution_seconds": 24.73561382293701,
                "queue_seconds": 7.7118895053863525,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
                "transaction_id": "2026-12-23_mvcnet_polar_views_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 32.447503328323364
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T21:58:40.756607+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "2a9c65ad538a3d38566517327a53bbda29497eae81680becbaabf718cc1ba94b",
                "execution_seconds": 316.42358803749084,
                "queue_seconds": 7.7118895053863525,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
                "transaction_id": "2026-12-23_mvcnet_polar_views_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 324.1354775428772
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T22:05:09.550693+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2a9c65ad538a3d38566517327a53bbda29497eae81680becbaabf718cc1ba94b",
                "execution_seconds": 739.104660987854,
                "queue_seconds": 17.112571239471436,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
                "transaction_id": "2026-12-23_mvcnet_polar_views_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 756.2172322273254
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T22:06:52.182557+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2a9c65ad538a3d38566517327a53bbda29497eae81680becbaabf718cc1ba94b",
                "execution_seconds": 832.8500821590424,
                "queue_seconds": 25.985013961791992,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
                "transaction_id": "2026-12-23_mvcnet_polar_views_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 858.8350961208344
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-23T02:11:05.036857+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "2a9c65ad538a3d38566517327a53bbda29497eae81680becbaabf718cc1ba94b",
                "execution_seconds": 15317.547122955322,
                "queue_seconds": 84.43073630332947,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
                "transaction_id": "2026-12-23_mvcnet_polar_views_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15401.977859258652
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-23T02:15:56.251970+00:00",
            "result": {
              "analysis_receipt_sha256": "14142f9bcc23529bd938af92b724e6b969626e9a63eebb237fa3e684ec61d15d",
              "artifact_manifest_sha256": "5b4387d07f33bdd9de0a225b48803cac00d9b5b35410f027d3bbd11043935ec4",
              "contract_sha256": "2a9c65ad538a3d38566517327a53bbda29497eae81680becbaabf718cc1ba94b",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-23_mvcnet_polar_views_lab10-full-w1",
              "transaction_id": "2026-12-23_mvcnet_polar_views_lab10-tx",
              "transfer_bytes": 34974185,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_time_iso_analysis": {
          "arm_pass": {
            "A": false,
            "L1": false
          },
          "check_count": 171,
          "contract_sha256": "bed03775f03b6491be767a5eb25ac4c43dc213fb755730aabf8ad169a317c380",
          "datasets": {
            "early": {
              "arm_means_pct": {
                "A": 60.02121913580247,
                "M4": 57.69675925925926
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    62.15277777777778,
                    63.36805555555556
                  ],
                  [
                    48.958333333333336,
                    49.13194444444444
                  ],
                  [
                    73.26388888888889,
                    70.83333333333333
                  ],
                  [
                    52.083333333333336,
                    53.298611111111114
                  ],
                  [
                    54.861111111111114,
                    52.604166666666664
                  ],
                  [
                    46.354166666666664,
                    48.4375
                  ],
                  [
                    72.56944444444444,
                    70.3125
                  ],
                  [
                    70.48611111111111,
                    67.53472222222223
                  ],
                  [
                    61.979166666666664,
                    62.15277777777778
                  ]
                ],
                "M4": [
                  [
                    55.55555555555556,
                    56.94444444444444
                  ],
                  [
                    44.61805555555556,
                    43.229166666666664
                  ],
                  [
                    74.82638888888889,
                    72.39583333333333
                  ],
                  [
                    49.826388888888886,
                    55.729166666666664
                  ],
                  [
                    48.09027777777778,
                    48.4375
                  ],
                  [
                    45.138888888888886,
                    44.44444444444444
                  ],
                  [
                    68.75,
                    66.31944444444444
                  ],
                  [
                    68.92361111111111,
                    67.53472222222223
                  ],
                  [
                    65.79861111111111,
                    61.979166666666664
                  ]
                ]
              },
              "cell_main_accuracy_pct": {
                "A": [
                  [
                    58.333333333333336,
                    59.548611111111114
                  ],
                  [
                    44.61805555555556,
                    43.923611111111114
                  ],
                  [
                    76.38888888888889,
                    72.22222222222223
                  ],
                  [
                    48.958333333333336,
                    51.041666666666664
                  ],
                  [
                    46.875,
                    44.61805555555556
                  ],
                  [
                    40.798611111111114,
                    41.145833333333336
                  ],
                  [
                    67.01388888888889,
                    64.58333333333333
                  ],
                  [
                    66.66666666666667,
                    65.97222222222223
                  ],
                  [
                    62.5,
                    58.50694444444444
                  ]
                ],
                "M4": [
                  [
                    55.55555555555556,
                    56.94444444444444
                  ],
                  [
                    44.61805555555556,
                    43.229166666666664
                  ],
                  [
                    74.82638888888889,
                    72.39583333333333
                  ],
                  [
                    49.826388888888886,
                    55.729166666666664
                  ],
                  [
                    48.09027777777778,
                    48.4375
                  ],
                  [
                    45.138888888888886,
                    44.44444444444444
                  ],
                  [
                    68.75,
                    66.31944444444444
                  ],
                  [
                    68.92361111111111,
                    67.53472222222223
                  ],
                  [
                    65.79861111111111,
                    61.979166666666664
                  ]
                ]
              },
              "contrasts": {
                "A-M4": {
                  "average_pp": 2.32445987654321,
                  "bootstrap_95": {
                    "high": 4.253472222222223,
                    "low": 0.3665123456790123,
                    "repeats": 10000,
                    "seed": 20261223,
                    "unit": "person"
                  },
                  "by_person": [
                    6.510416666666667,
                    5.121527777777778,
                    -1.5625,
                    -0.08680555555555555,
                    5.46875,
                    2.6041666666666665,
                    3.90625,
                    0.78125,
                    -1.8229166666666667
                  ],
                  "by_seed": [
                    2.353395061728395,
                    2.2955246913580245
                  ],
                  "cross_delta": -72,
                  "directional_count_delta": [
                    34,
                    -106
                  ],
                  "directional_pp": [
                    0.6558641975308642,
                    -2.044753086419753
                  ],
                  "guard": true,
                  "leave_one": [
                    1.8012152777777777,
                    1.9748263888888888,
                    2.810329861111111,
                    2.6258680555555554,
                    1.9314236111111112,
                    2.2894965277777777,
                    2.126736111111111,
                    2.517361111111111,
                    2.8428819444444446
                  ],
                  "leave_one_min": 1.8012152777777777,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 2,
                  "right_to_wrong": 775,
                  "worst": -1.8229166666666667,
                  "wrong_to_right": 1016
                }
              },
              "dataset": "early",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 19.33244774076674,
                      "train_acc": 0.7435688405797101,
                      "train_loss": 2.9569433742556077,
                      "val_acc": 0.7452107279693486,
                      "val_ce_original": 0.7171508991056018
                    },
                    "selected_epoch_median": 89.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 19.1549528810713,
                        "train_acc": 0.558564311594203,
                        "train_loss": 4.378932718824154,
                        "val_acc": 0.5872246168582376,
                        "val_ce_original": 1.024574710804003
                      },
                      "11-20": {
                        "gradient_l2":
```
