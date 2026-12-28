# State 阅读分段 50

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`183c062a8c9c5a6b4a6bc7554c4adc8e66066216f7a682d968aceb93a354d70a`。UTF-8 字节范围：[24500000, 25000000) / 32496320。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
    144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.6459873107803102,
                    "confusion": [
                      [
                        38,
                        16,
                        71,
                        19
                      ],
                      [
                        5,
                        66,
                        55,
                        18
                      ],
                      [
                        6,
                        5,
                        120,
                        13
                      ],
                      [
                        7,
                        31,
                        36,
                        70
                      ]
                    ],
                    "correct": 294,
                    "counts": [
                      56,
                      118,
                      282,
                      120
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.791666666666668,
                      "cross_errors_saved": -212,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 88.0835262345679,
                      "group_accuracy": 63.19444444444444,
                      "group_errors": 212,
                      "hand_auc": 85.94714506172839,
                      "hand_pred_pct": 30.208333333333332,
                      "hand_to_other": 163,
                      "left_hits": 38,
                      "nll_group": 0.7083984921807466,
                      "nll_within": 0.48775202565613757,
                      "other_to_hand": 49,
                      "right_hits": 66,
                      "true_hand_direct": 78.125,
                      "within_auc": 87.01533564814815,
                      "within_blocked": 153,
                      "within_correct": 447,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 49.43750264715752,
                    "minimum_count_errors": 138,
                    "nll": 1.1961505178368843,
                    "pairwise_auc": {
                      "0-1": 0.8594714506172839,
                      "0-2": 0.7599826388888888,
                      "0-3": 0.8428819444444444,
                      "1-2": 0.8644386574074074,
                      "1-3": 0.7782118055555556,
                      "2-3": 0.880835262345679
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 45.833333333333336,
                      "2": 83.33333333333333,
                      "3": 48.611111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed14-outer2": {
                  "A": {
                    "brier": 0.31335201384932393,
                    "confusion": [
                      [
                        111,
                        7,
                        19,
                        7
                      ],
                      [
                        15,
                        86,
                        34,
                        9
                      ],
                      [
                        5,
                        4,
                        129,
                        6
                      ],
                      [
                        8,
                        9,
                        11,
                        116
                      ]
                    ],
                    "correct": 442,
                    "counts": [
                      139,
                      106,
                      193,
                      138
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.465277777777778,
                      "cross_errors_saved": -95,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 97.96971450617283,
                      "group_accuracy": 83.50694444444444,
                      "group_errors": 95,
                      "hand_auc": 95.07619598765432,
                      "hand_pred_pct": 42.53472222222222,
                      "hand_to_other": 69,
                      "left_hits": 111,
                      "nll_group": 0.35287659163281365,
                      "nll_within": 0.24182558493907147,
                      "other_to_hand": 26,
                      "right_hits": 86,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 96.52295524691358,
                      "within_blocked": 75,
                      "within_correct": 517,
                      "within_errors_saved": -39
                    },
                    "macro_f1_pct": 76.51814918239043,
                    "minimum_count_errors": 49,
                    "nll": 0.5947021765718851,
                    "pairwise_auc": {
                      "0-1": 0.9507619598765432,
                      "0-2": 0.9758391203703703,
                      "0-3": 0.9758391203703703,
                      "1-2": 0.9607445987654321,
                      "1-3": 0.9686535493827161,
                      "2-3": 0.9796971450617284
                    },
                    "recall_pct": {
                      "0": 77.08333333333333,
                      "1": 59.72222222222222,
                      "2": 89.58333333333333,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.31391305043268,
                    "confusion": [
                      [
                        95,
                        21,
                        22,
                        6
                      ],
                      [
                        9,
                        107,
                        24,
                        4
                      ],
                      [
                        3,
                        12,
                        124,
                        5
                      ],
                      [
                        6,
                        14,
                        10,
                        114
                      ]
                    ],
                    "correct": 440,
                    "counts": [
                      113,
                      154,
                      180,
                      129
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -91,
                      "feet_tongue_direct": 92.70833333333333,
                      "foot_tongue_auc": 98.09510030864197,
                      "group_accuracy": 84.20138888888889,
                      "group_errors": 91,
                      "hand_auc": 94.66628086419753,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 56,
                      "left_hits": 95,
                      "nll_group": 0.3530831286712479,
                      "nll_within": 0.2428893703409203,
                      "other_to_hand": 35,
                      "right_hits": 107,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.38069058641975,
                      "within_blocked": 76,
                      "within_correct": 516,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 76.45043375485841,
                    "minimum_count_errors": 46,
                    "nll": 0.5959724990121683,
                    "pairwise_auc": {
                      "0-1": 0.9466628086419753,
                      "0-2": 0.9714023919753086,
                      "0-3": 0.9736207561728395,
                      "1-2": 0.9540895061728395,
                      "1-3": 0.9712577160493827,
                      "2-3": 0.9809510030864198
                    },
                    "recall_pct": {
                      "0": 65.97222222222223,
                      "1": 74.30555555555556,
                      "2": 86.11111111111111,
                      "3": 79.16666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.34620182125076243,
                    "confusion": [
                      [
                        105,
                        4,
                        29,
                        6
                      ],
                      [
                        16,
                        77,
                        42,
                        9
                      ],
                      [
                        4,
                        5,
                        130,
                        5
                      ],
                      [
                        7,
                        9,
                        13,
                        115
                      ]
                    ],
                    "correct": 427,
                    "counts": [
                      132,
                      95,
                      214,
                      135
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.590277777777779,
                      "cross_errors_saved": -111,
                      "feet_tongue_direct": 92.70833333333333,
                      "foot_tongue_auc": 98.03722993827161,
                      "group_accuracy": 80.72916666666667,
                      "group_errors": 111,
                      "hand_auc": 94.55054012345678,
                      "hand_pred_pct": 39.40972222222222,
                      "hand_to_other": 86,
                      "left_hits": 105,
                      "nll_group": 0.3869037249023399,
                      "nll_within": 0.2512285628114255,
                      "other_to_hand": 25,
                      "right_hits": 77,
                      "true_hand_direct": 85.76388888888889,
                      "within_auc": 96.2938850308642,
                      "within_blocked": 87,
                      "within_correct": 514,
                      "within_errors_saved": -38
                    },
                    "macro_f1_pct": 73.8962693187348,
                    "minimum_count_errors": 70,
                    "nll": 0.6381322877137653,
                    "pairwise_auc": {
                      "0-1": 0.9455054012345679,
                      "0-2": 0.9691840277777778,
                      "0-3": 0.9787326388888888,
                      "1-2": 0.9427083333333334,
                      "1-3": 0.9628182870370371,
                      "2-3": 0.9803722993827161
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 53.47222222222222,
                      "2": 90.27777777777777,
                      "3": 79.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.32845079092999585,
                    "confusion": [
                      [
                        124,
                        7,
                        4,
                        9
                      ],
                      [
                        39,
                        90,
                        12,
                        3
                      ],
                      [
                        19,
                        3,
                        113,
                        9
                      ],
                      [
                        6,
                        5,
                        9,
                        124
                      ]
                    ],
                    "correct": 451,
                    "counts": [
                      188,
                      105,
                      138,
                      145
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.8680555555555556,
                      "cross_errors_saved": -61,
                      "feet_tongue_direct": 91.66666666666667,
                      "foot_tongue_auc": 96.73032407407408,
                      "group_accuracy": 89.40972222222223,
                      "group_errors": 61,
                      "hand_auc": 94.10204475308642,
                      "hand_pred_pct": 50.86805555555556,
                      "hand_to_other": 28,
                      "left_hits": 124,
                      "nll_group": 0.3255917313852781,
                      "nll_within": 0.30479413877872535,
                      "other_to_hand": 33,
                      "right_hits": 90,
                      "true_hand_direct": 81.94444444444444,
                      "within_auc": 95.41618441358025,
                      "within_blocked": 49,
                      "within_correct": 500,
                      "within_errors_saved": -64
                    },
                    "macro_f1_pct": 78.23573614194687,
                    "minimum_count_errors": 45,
                    "nll": 0.6303858701640035,
                    "pairwise_auc": {
                      "0-1": 0.9410204475308642,
                      "0-2": 0.9754050925925926,
                      "0-3": 0.9691840277777778,
                      "1-2": 0.9765625,
                      "1-3": 0.9738136574074074,
                      "2-3": 0.9673032407407407
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 62.5,
                      "2": 78.47222222222223,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.3285171523251489,
                    "confusion": [
                      [
                        87,
                        17,
                        31,
                        9
                      ],
                      [
                        8,
                        98,
                        32,
                        6
                      ],
                      [
                        2,
                        8,
                        128,
                        6
                      ],
                      [
                        4,
                        10,
                        10,
                        120
                      ]
                    ],
                    "correct": 433,
                    "counts": [
                      101,
                      133,
                      201,
                      141
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.375,
                      "cross_errors_saved": -102,
                      "feet_tongue_direct": 92.70833333333333,
                      "foot_tongue_auc": 98.09510030864197,
                      "group_accuracy": 82.29166666666667,
                      "group_errors": 102,
                      "hand_auc": 94.66628086419753,
                      "hand_pred_pct": 40.625,
                      "hand_to_other": 78,
                      "left_hits": 87,
                      "nll_group": 0.3756948220215557,
                      "nll_within": 0.24288937034092026,
                      "other_to_hand": 24,
                      "right_hits": 98,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.38069058641975,
                      "within_blocked": 83,
                      "within_correct": 516,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 75.04798894336543,
                    "minimum_count_errors": 57,
                    "nll": 0.618584192362476,
                    "pairwise_auc": {
                      "0-1": 0.9466628086419753,
                      "0-2": 0.9714023919753086,
                      "0-3": 0.9736207561728395,
                      "1-2": 0.9540895061728395,
                      "1-3": 0.9712577160493827,
                      "2-3": 0.9809510030864198
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 68.05555555555556,
                      "2": 88.88888888888889,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed14-outer3": {
                  "A": {
                    "brier": 0.588831439317806,
                    "confusion": [
                      [
                        73,
                        20,
                        51,
                        0
                      ],
                      [
                        23,
                        71,
                        45,
                        5
                      ],
                      [
                        15,
                        22,
                        104,
                        3
                      ],
                      [
                        13,
                        36,
                        37,
                        58
                      ]
                    ],
                    "correct": 306,
                    "counts": [
                      124,
                      149,
                      237,
                      66
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "cross_errors_saved": -187,
                      "feet_tongue_direct": 78.47222222222223,
                      "foot_tongue_auc": 90.56712962962963,
                      "group_accuracy": 67.53472222222223,
                      "group_errors": 187,
                      "hand_auc": 85.38290895061728,
                      "hand_pred_pct": 47.395833333333336,
                      "hand_to_other": 101,
                      "left_hits": 73,
                      "nll_group": 0.564492268823192,
                      "nll_within": 0.4909854102259733,
                      "other_to_hand": 86,
                      "right_hits": 71,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 87.97501929012346,
                      "within_blocked": 148,
                      "within_correct": 454,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 53.19326171348443,
                    "minimum_count_errors": 98,
                    "nll": 1.0554776790491653,
                    "pairwise_auc": {
                      "0-1": 0.8538290895061729,
                      "0-2": 0.8523341049382716,
                      "0-3": 0.9392843364197531,
                      "1-2": 0.8247492283950617,
                      "1-3": 0.8815586419753086,
                      "2-3": 0.9056712962962963
                    },
                    "recall_pct": {
                      "0": 50.69444444444444,
                      "1": 49.30555555555556,
                      "2": 72.22222222222223,
                      "3": 40.27777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6276646794434113,
                    "confusion": [
                      [
                        107,
                        13,
                        24,
                        0
                      ],
                      [
                        49,
                        55,
                        38,
                        2
                      ],
                      [
                        35,
                        16,
                        90,
                        3
                      ],
                      [
                        50,
                        29,
                        32,
                        33
                      ]
                    ],
                    "correct": 285,
                    "counts": [
                      241,
                      113,
                      184,
                      38
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.458333333333334,
                      "cross_errors_saved": -194,
                      "feet_tongue_direct": 73.61111111111111,
                      "foot_tongue_auc": 90.65875771604938,
                      "group_accuracy": 66.31944444444444,
                      "group_errors": 194,
                      "hand_auc": 84.82831790123457,
                      "hand_pred_pct": 61.458333333333336,
                      "hand_to_other": 64,
                      "left_hits": 107,
                      "nll_group": 0.6036049814858614,
                      "nll_within": 0.5555759672222932,
                      "other_to_hand": 130,
                      "right_hits": 55,
                      "true_hand_direct": 72.56944444444444,
                      "within_auc": 87.74353780864197,
                      "within_blocked": 136,
                      "within_correct": 421,
                      "within_errors_saved": -97
                    },
                    "macro_f1_pct": 47.38193926221828,
                    "minimum_count_errors": 137,
                    "nll": 1.1591809487081546,
                    "pairwise_auc": {
                      "0-1": 0.8482831790123457,
                      "0-2": 0.8444733796296297,
                      "0-3": 0.9331114969135802,
                      "1-2": 0.8084972993827161,
                      "1-3": 0.8686824845679012,
                      "2-3": 0.9065875771604939
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 38.19444444444444,
                      "2": 62.5,
                      "3": 22.916666666666668
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5943782425748293,
                    "confusion": [
                      [
                        92,
                        14,
                        38,
                        0
                      ],
                      [
                        37,
                        57,
                        46,
                        4
                      ],
                      [
                        21,
                        11,
                        109,
                        3
                      ],
                      [
                        26,
                        16,
                        48,
                        54
                      ]
                    ],
                    "correct": 312,
                    "counts": [
                      176,
                      98,
                      241,
                      61
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "cross_errors_saved": -162,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 89.92091049382717,
                      "group_accuracy": 71.875,
                      "group_errors": 162,
                      "hand_auc": 85.51311728395062,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 88,
                      "left_hits": 92,
                      "nll_group": 0.5438083072662347,
                      "nll_within": 0.5481729403212303,
                      "other_to_hand": 74,
                      "right_hits": 57,
                      "true_hand_direct": 75.0,
                      "within_auc": 87.71701388888889,
                      "within_blocked": 119,
                      "within_correct": 431,
                      "within_errors_saved": -102
                    },
                    "macro_f1_pct": 53.478435367293464,
                    "minimum_count_errors": 129,
                    "nll": 1.091981247587465,
                    "pairwise_auc": {
                      "0-1": 0.8551311728395061,
                      "0-2": 0.8604841820987654,
                      "0-3": 0.9528356481481481,
                      "1-2": 0.8274016203703703,
                      "1-3": 0.894579475308642,
                      "2-3": 0.8992091049382716
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 39.583333333333336,
                      "2": 75.69444444444444,
                      "3": 37.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6127610884234947,
                    "confusion": [
                      [
                        58,
                        34,
                        47,
                        5
                      ],
                      [
                        10,
                        90,
                        39,
                        5
                      ],
                      [
                        9,
                        36,
                        95,
                        4
                      ],
                      [
                        6,
                        50,
                        41,
                        47
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      83,
                      210,
                      222,
                      61
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.8680555555555556,
                      "cross_errors_saved": -197,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 87.81828703703704,
                      "group_accuracy": 65.79861111111111,
                      "group_errors": 197,
                      "hand_auc": 83.75771604938272,
                      "hand_pred_pct": 50.86805555555556,
                      "hand_to_other": 96,
                      "left_hits": 58,
                      "nll_group": 0.5815306286623586,
                      "nll_within": 0.5182812566094488,
                      "other_to_hand": 101,
                      "right_hits": 90,
                      "true_hand_direct": 73.61111111111111,
                      "within_auc": 85.78800154320987,
                      "within_blocked": 137,
                      "within_correct": 427,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 49.9287515139045,
                    "minimum_count_errors": 144,
                    "nll": 1.0998118852718073,
                    "pairwise_auc": {
                      "0-1": 0.8375771604938271,
                      "0-2": 0.8310667438271605,
                      "0-3": 0.9325810185185185,
                      "1-2": 0.7939814814814815,
                      "1-3": 0.8709490740740741,
                      "2-3": 0.8781828703703703
                    },
                    "recall_pct": {
                      "0": 40.27777777777778,
                      "1": 62.5,
                      "2": 65.97222222222223,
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
                    "brier": 0.6281715388241123,
                    "confusion": [
                      [
                        108,
                        13,
                        23,
                        0
                      ],
                      [
                        49,
                        55,
                        38,
                        2
                      ],
                      [
                        36,
                        16,
                        89,
                        3
                      ],
                      [
                        50,
                        29,
                        32,
                        33
                      ]
                    ],
                    "correct": 285,
                    "counts": [
                      243,
                      113,
                      182,
                      38
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.805555555555555,
                      "cross_errors_saved": -194,
                      "feet_tongue_direct": 73.61111111111111,
                      "foot_tongue_auc": 90.65875771604938,
                      "group_accuracy": 66.31944444444444,
                      "group_errors": 194,
                      "hand_auc": 84.82831790123457,
                      "hand_pred_pct": 61.80555555555556,
                      "hand_to_other": 63,
                      "left_hits": 108,
                      "nll_group": 0.6046784905052824,
                      "nll_within": 0.5555759672222931,
                      "other_to_hand": 131,
                      "right_hits": 55,
                      "true_hand_direct": 72.56944444444444,
                      "within_auc": 87.74353780864197,
                      "within_blocked": 136,
                      "within_correct": 421,
                      "within_errors_saved": -97
                    },
                    "macro_f1_pct": 47.37011829155171,
                    "minimum_count_errors": 137,
                    "nll": 1.1602544577275755,
                    "pairwise_auc": {
                      "0-1": 0.8482831790123457,
                      "0-2": 0.8444733796296297,
                      "0-3": 0.9331114969135802,
                      "1-2": 0.8084972993827161,
                      "1-3": 0.8686824845679012,
                      "2-3": 0.9065875771604939
                    },
                    "recall_pct": {
                      "0": 75.0,
                      "1": 38.19444444444444,
                      "2": 61.80555555555556,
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
                "seed14-outer4": {
                  "A": {
                    "brier": 0.5449386037375494,
                    "confusion": [
                      [
                        132,
                        8,
                        1,
                        3
                      ],
                      [
                        11,
                        124,
                        2,
                        7
                      ],
                      [
                        33,
                        64,
                        40,
                        7
                      ],
                      [
                        38,
                        67,
                        0,
                        39
                      ]
                    ],
                    "correct": 335,
                    "counts": [
                      214,
                      263,
                      43,
                      56
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.8125,
                      "cross_errors_saved": -215,
                      "feet_tongue_direct": 86.11111111111111,
                      "foot_tongue_auc": 93.1616512345679,
                      "group_accuracy": 62.673611111111114,
                      "group_errors": 215,
                      "hand_auc": 97.58391203703704,
                      "hand_pred_pct": 82.8125,
                      "hand_to_other": 13,
                      "left_hits": 132,
                      "nll_group": 0.7537091609050963,
                      "nll_within": 0.28601544931212775,
                      "other_to_hand": 202,
                      "right_hits": 124,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 95.37278163580247,
                      "within_blocked": 179,
                      "within_correct": 514,
                      "within_errors_saved": -26
                    },
                    "macro_f1_pct": 54.11435658913477,
                    "minimum_count_errors": 189,
                    "nll": 1.039724610217224,
                    "pairwise_auc": {
                      "0-1": 0.9758391203703703,
                      "0-2": 0.9542341820987654,
                      "0-3": 0.8908179012345679,
                      "1-2": 0.9156057098765432,
                      "1-3": 0.8123070987654321,
                      "2-3": 0.931616512345679
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 86.11111111111111,
                      "2": 27.77777777777778,
                      "3": 27.083333333333332
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6136711169266973,
                    "confusion": [
                      [
                        137,
                        6,
                        0,
                        1
                      ],
                      [
                        17,
                        125,
                        1,
                        1
                      ],
                      [
                        45,
                        65,
                        30,
                        4
                      ],
                      [
                        55,
                        72,
                        0,
                        17
                      ]
                    ],
                    "correct": 309,
                    "counts": [
                      254,
                      268,
                      31,
                      23
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 40.625,
                      "cross_errors_saved": -240,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 92.23090277777777,
                      "group_accuracy": 58.333333333333336,
                      "group_errors": 240,
                      "hand_auc": 97.50675154320987,
                      "hand_pred_pct": 90.625,
                      "hand_to_other": 3,
                      "left_hits": 137,
                      "nll_group": 0.8981792526643271,
                      "nll_within": 0.31533632645285675,
                      "other_to_hand": 237,
                      "right_hits": 125,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 94.86882716049382,
                      "within_blocked": 185,
                      "within_correct": 494,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 46.042207119713275,
                    "minimum_count_errors": 234,
                    "nll": 1.2135155791171839,
                    "pairwise_auc": {
                      "0-1": 0.9750675154320988,
                      "0-2": 0.9632523148148148,
                      "0-3": 0.8708043981481481,
                      "1-2": 0.9187403549382716,
                      "1-3": 0.7729552469135802,
                      "2-3": 0.9223090277777778
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 86.80555555555556,
                      "2": 20.833333333333332,
                      "3": 11.805555555555555
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5900039741725455,
                    "confusion": [
                      [
                        135,
                        6,
                        2,
                        1
                      ],
                      [
                        18,
                        118,
                        1,
                        7
                      ],
                      [
                        53,
                        52,
                        32,
                        7
                      ],
                      [
                        59,
                        55,
                        0,
                        30
                      ]
                    ],
                    "correct": 315,
                    "counts": [
                      265,
                      231,
                      35,
                      45
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.111111111111114,
                      "cross_errors_saved": -230,
                      "feet_tongue_direct": 84.72222222222223,
                      "foot_tongue_auc": 91.8113425925926,
                      "group_accuracy": 60.06944444444444,
                      "group_errors": 230,
                      "hand_auc": 96.91358024691358,
                      "hand_pred_pct": 86.11111111111111,
                      "hand_to_other": 11,
                      "left_hits": 135,
                      "nll_group": 0.8059156587087379,
                      "nll_within": 0.32236403317383855,
                      "other_to_hand": 219,
                      "right_hits": 118,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 94.36246141975309,
                      "within_blocked": 188,
                      "within_correct": 503,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 49.11205623753738,
                    "minimum_count_errors": 208,
                    "nll": 1.1282796918825764,
                    "pairwise_auc": {
                      "0-1": 0.9691358024691358,
                      "0-2": 0.9453125,
                      "0-3": 0.8865740740740741,
                      "1-2": 0.9123263888888888,
                      "1-3": 0.7875192901234568,
                      "2-3": 0.9181134259259259
                    },
                    "recall_pct": {
                      "0": 93.75,
                      "1": 81.94444444444444,
                      "2": 22.22222222222222,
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
                    "brier": 0.6601922064612019,
                    "confusion": [
                      [
                        127,
                        16,
                        0,
                        1
                      ],
                      [
                        18,
                        125,
                        0,
                        1
                      ],
                      [
                        59,
                        72,
                        12,
                        1
                      ],
                      [
                        55,
                        82,
                        0,
                        7
                      ]
                    ],
                    "correct": 271,
                    "counts": [
                      259,
                      295,
                      12,
                      10
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.18055555555556,
                      "cross_errors_saved": -270,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 91.46412037037037,
                      "group_accuracy": 53.125,
                      "group_errors": 270,
                      "hand_auc": 94.18402777777777,
                      "hand_pred_pct": 96.18055555555556,
                      "hand_to_other": 2,
                      "left_hits": 127,
                      "nll_group": 0.8874828252025854,
                      "nll_within": 0.38152738976130757,
                      "other_to_hand": 268,
                      "right_hits": 125,
                      "true_hand_direct": 87.84722222222223,
                      "within_auc": 92.82407407407408,
                      "within_blocked": 220,
                      "within_correct": 491,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 36.11260699033496,
                    "minimum_count_errors": 266,
                    "nll": 1.2690102149638929,
                    "pairwise_auc": {
                      "0-1": 0.9418402777777778,
                      "0-2": 0.9429494598765432,
                      "0-3": 0.8605324074074074,
                      "1-2": 0.9209104938271605,
                      "1-3": 0.8024691358024691,
                      "2-3": 0.9146412037037037
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 86.80555555555556,
                      "2": 8.333333333333334,
                      "3": 4.861111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.619116945938474,
                    "confusion": [
                      [
                        137,
                        6,
                        0,
                        1
                      ],
                      [
                        17,
                        125,
                        1,
                        1
                      ],
                      [
                        45,
                        67,
                        28,
                        4
                      ],
                      [
                        55,
                        72,
                        0,
                        17
                      ]
                    ],
                    "correct": 307,
                    "counts": [
                      254,
                      270,
                      29,
                      23
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 40.97222222222222,
                      "cross_errors_saved": -242,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 92.23090277777777,
                      "group_accuracy": 57.986111111111114,
                      "group_errors": 242,
                      "hand_auc": 97.50675154320987,
                      "hand_pred_pct": 90.97222222222223,
                      "hand_to_other": 3,
                      "left_hits": 137,
                      "nll_group": 0.912767168416656,
                      "nll_within": 0.31533632645285675,
                      "other_to_hand": 239,
                      "right_hits": 125,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 94.86882716049382,
                      "within_blocked": 187,
                      "within_correct": 494,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 45.48997954228422,
                    "minimum_count_errors": 236,
                    "nll": 1.2281034948695126,
                    "pairwise_auc": {
                      "0-1": 0.9750675154320988,
                      "0-2": 0.9632523148148148,
                      "0-3": 0.8708043981481481,
                      "1-2": 0.9187403549382716,
                      "1-3": 0.7729552469135802,
                      "2-3": 0.9223090277777778
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 86.80555555555556,
                      "2": 19.444444444444443,
                      "3": 11.805555555555555
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed14-outer5": {
                  "A": {
                    "brier": 0.7712058420750175,
                    "confusion": [
                      [
                        49,
                        5,
                        42,
                        48
                      ],
                      [
                        9,
                        23,
                        48,
                        64
                      ],
                      [
                        8,
                        1,
                        101,
                        34
                      ],
                      [
                        9,
                        2,
                        16,
                        117
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      75,
                      31,
                      207,
                      263
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.59722222222222,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 79.86111111111111,
                      "foot_tongue_auc": 87.5,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 91.32908950617283,
                      "hand_pred_pct": 18.40277777777778,
                      "hand_to_other": 202,
                      "left_hits": 49,
                      "nll_group": 1.575506160123352,
                      "nll_within": 0.5591063886748076,
                      "other_to_hand": 20,
                      "right_hits": 23,
                      "true_hand_direct": 82.98611111111111,
                      "within_auc": 89.41454475308642,
                      "within_blocked": 179,
                      "within_correct": 469,
                      "within_errors_saved": -64
                    },
                    "macro_f1_pct": 46.519571944229476,
                    "minimum_count_errors": 182,
                    "nll": 2.1346125487981595,
                    "pairwise_auc": {
                      "0-1": 0.9132908950617284,
                      "0-2": 0.8805941358024691,
                      "0-3": 0.8599537037037037,
                      "1-2": 0.8426890432098766,
                      "1-3": 0.8157310956790124,
                      "2-3": 0.875
                    },
                    "recall_pct": {
                      "0": 34.02777777777778,
                      "1": 15.972222222222221,
                      "2": 70.13888888888889,
                      "3": 81.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.7594167677896712,
                    "confusion": [
                      [
                        60,
                        5,
                        15,
                        64
                      ],
                      [
                        7,
                        30,
                        30,
                        77
                      ],
                      [
                        7,
                        4,
                        79,
                        54
                      ],
                      [
                        5,
                        4,
                        7,
                        128
                      ]
                    ],
                    "correct": 297,
                    "counts": [
                      79,
                      43,
                      131,
                      323
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 28.819444444444443,
                      "cross_errors_saved": -206,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 88.0979938271605,
                      "group_accuracy": 64.23611111111111,
                      "group_errors": 206,
                      "hand_auc": 92.99286265432099,
                      "hand_pred_pct": 21.180555555555557,
                      "hand_to_other": 186,
                      "left_hits": 60,
                      "nll_group": 1.3015502710798534,
                      "nll_within": 0.6050951872133412,
                      "other_to_hand": 20,
                      "right_hits": 30,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 90.54542824074075,
                      "within_blocked": 168,
                      "within_correct": 465,
                      "within_errors_saved": -73
                    },
                    "macro_f1_pct": 49.54243832418276,
                    "minimum_count_errors": 179,
                    "nll": 1.9066454582931947,
                    "pairwise_auc": {
                      "0-1": 0.9299286265432098,
                      "0-2": 0.8885513117283951,
                      "0-3": 0.8722993827160493,
                      "1-2": 0.8391203703703703,
                      "1-3": 0.8413869598765432,
                      "2-3": 0.8809799382716049
                    },
                    "recall_pct": {
                      "0": 41.666666666666664,
                      "1": 20.833333333333332,
                      "2": 54.861111111111114,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.78237762177138,
                    "confusion": [
                      [
                        45,
                        7,
                        20,
                        72
                      ],
                      [
                        5,
                        29,
                        34,
                        76
                      ],
                      [
                        3,
                        6,
                        87,
                        48
                      ],
                      [
                        5,
                        3,
                        9,
                        127
                      ]
                    ],
                    "correct": 288,
                    "counts": [
                      58,
                      45,
                      150,
                      323
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.11805555555556,
                      "cross_errors_saved": -219,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 88.32465277777777,
                      "group_accuracy": 61.979166666666664,
                      "group_errors": 219,
                      "hand_auc": 92.33217592592592,
                      "hand_pred_pct": 17.881944444444443,
                      "hand_to_other": 202,
                      "left_hits": 45,
                      "nll_group": 1.5167611510138435,
                      "nll_within": 0.5824150825763682,
                      "other_to_hand": 17,
                      "right_hits": 29,
                      "true_hand_direct": 84.72222222222223,
                      "within_auc": 90.32841435185185,
                      "within_blocked": 181,
                      "within_correct": 469,
                      "within_errors_saved": -69
                    },
                    "macro_f1_pct": 47.203920307543,
                    "minimum_count_errors": 185,
                    "nll": 2.0991762335902115,
                    "pairwise_auc": {
                      "0-1": 0.9233217592592593,
                      "0-2": 0.8963638117283951,
                      "0-3": 0.8665123456790124,
                      "1-2": 0.8374807098765432,
                      "1-3": 0.8206983024691358,
                      "2-3": 0.8832465277777778
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 20.13888888888889,
                      "2": 60.416666666666664,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.8045217917054993,
                    "confusion": [
                      [
                        41,
                        14,
                        28,
                        61
                      ],
                      [
                        9,
                        28,
                        44,
                        63
                      ],
                      [
                        3,
                        5,
                        97,
                        39
                      ],
                      [
                        12,
                        6,
                        20,
                        106
                      ]
                    ],
                    "correct": 272,
                    "counts": [
                      65,
                      53,
                      189,
                      269
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 29.51388888888889,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 82.78356481481481,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 86.37152777777777,
                      "hand_pred_pct": 20.48611111111111,
                      "hand_to_other": 196,
                      "left_hits": 41,
                      "nll_group": 1.3780092020548653,
                      "nll_within": 0.6548354373387814,
                      "other_to_hand": 26,
                      "right_hits": 28,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 84.57754629629629,
                      "within_blocked": 177,
                      "within_correct": 449,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 44.31270577160985,
                    "minimum_count_errors": 170,
                    "nll": 2.032844639393647,
                    "pairwise_auc": {
                      "0-1": 0.8637152777777778,
                      "0-2": 0.875048225308642,
                      "0-3": 0.8194926697530864,
                      "1-2": 0.8304880401234568,
                      "1-3": 0.7933545524691358,
                      "2-3": 0.8278356481481481
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 19.444444444444443,
                      "2": 67.36111111111111,
                      "3": 73.61111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.7823760838769501,
                    "confusion": [
                      [
                        56,
                        5,
                        15,
                        68
                      ],
                      [
                        7,
                        28,
                        31,
                        78
                      ],
                      [
                        7,
                        4,
                        79,
                        54
                      ],
                      [
                        5,
                        2,
                        7,
                        130
                      ]
                    ],
                    "correct": 293,
                    "counts": [
                      75,
                      39,
                      132,
                      330
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.208333333333332,
                      "cross_errors_saved": -210,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 88.0979938271605,
                      "group_accuracy": 63.541666666666664,
                      "group_errors": 210,
                      "hand_auc": 92.99286265432099,
                      "hand_pred_pct": 19.791666666666668,
                      "hand_to_other": 192,
                      "left_hits": 56,
                      "nll_group": 1.3907457596982904,
                      "nll_within": 0.6050951872133412,
                      "other_to_hand": 18,
                      "right_hits": 28,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 90.54542824074075,
                      "within_blocked": 172,
                      "within_correct": 465,
                      "within_errors_saved": -73
                    },
                    "macro_f1_pct": 48.46033572357252,
                    "minimum_count_errors": 186,
                    "nll": 1.9958409469116316,
                    "pairwise_auc": {
                      "0-1": 0.9299286265432098,
                      "0-2": 0.8885513117283951,
                      "0-3": 0.8722993827160493,
                      "1-2": 0.8391203703703703,
                      "1-3": 0.8413869598765432,
                      "2-3": 0.8809799382716049
                    },
                    "recall_pct": {
                      "0": 38.888888888888886,
                      "1": 19.444444444444443,
                      "2": 54.861111111111114,
                      "3": 90.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed14-outer6": {
                  "A": {
                    "brier": 0.3809799643160852,
                    "confusion": [
                      [
                        117,
                        7,
                        13,
                        7
                      ],
                      [
                        9,
                        120,
                        5,
                        10
                      ],
                      [
                        31,
                        13,
                        96,
                        4
                      ],
                      [
                        15,
                        34,
                        7,
                        88
                      ]
                    ],
                    "correct": 421,
                    "counts": [
                      172,
                      174,
                      121,
                      109
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.069444444444445,
                      "cross_errors_saved": -128,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 96.32523148148148,
                      "group_accuracy": 77.77777777777777,
                      "group_errors": 128,
                      "hand_auc": 97.75270061728395,
                      "hand_pred_pct": 60.06944444444444,
                      "hand_to_other": 35,
                      "left_hits": 117,
                      "nll_group": 0.4752315238316831,
                      "nll_within": 0.22919861071156541,
                      "other_to_hand": 93,
                      "right_hits": 120,
                      "true_hand_direct": 90.625,
                      "within_auc": 97.03896604938272,
                      "within_blocked": 102,
                      "within_correct": 523,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 72.88509465114589,
                    "minimum_count_errors": 58,
                    "nll": 0.7044301345432485,
                    "pairwise_auc": {
                      "0-1": 0.9775270061728395,
                      "0-2": 0.9268422067901234,
                      "0-3": 0.953173225308642,
                      "1-2": 0.9599247685185185,
                      "1-3": 0.9021508487654321,
                      "2-3": 0.9632523148148148
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 83.33333333333333,
                      "2": 66.66666666666667,
                      "3": 61.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.4096295295558483,
                    "confusion": [
                      [
                        126,
                        8,
                        6,
                        4
                      ],
                      [
                        13,
                        114,
                        6,
                        11
                      ],
                      [
                        45,
                        10,
                        86,
                        3
                      ],
                      [
                        32,
                        30,
                        5,
                        77
                      ]
                    ],
                    "correct": 403,
                    "counts": [
                      216,
                      162,
                      103,
                      95
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.625,
                      "cross_errors_saved": -144,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 97.06307870370371,
                      "group_accuracy": 75.0,
                      "group_errors": 144,
                      "hand_auc": 97.0679012345679,
                      "hand_pred_pct": 65.625,
                      "hand_to_other": 27,
                      "left_hits": 126,
                      "nll_group": 0.5228692037734797,
                      "nll_within": 0.2230496186005924,
                      "other_to_hand": 117,
                      "right_hits": 114,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 97.0654899691358,
                      "within_blocked": 122,
                      "within_correct": 525,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 69.64514447386192,
                    "minimum_count_errors": 90,
                    "nll": 0.745918822374072,
                    "pairwise_auc": {
                      "0-1": 0.970679012345679,
                      "0-2": 0.9152681327160493,
                      "0-3": 0.947241512345679,
                      "1-2": 0.9518229166666666,
                      "1-3": 0.9031635802469136,
                      "2-3": 0.9706307870370371
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 79.16666666666667,
                      "2": 59.72222222222222,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.39486133269909446,
                    "confusion": [
                      [
                        118,
                        9,
                        14,
                        3
                      ],
                      [
                        7,
                        124,
                        6,
                        7
                      ],
                      [
                        35,
                        15,
                        90,
                        4
                      ],
                      [
                        23,
                        39,
                        4,
                        78
                      ]
                    ],
                    "correct": 410,
                    "counts": [
                      183,
                      187,
                      114,
                      92
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 14.23611111111111,
                      "cross_errors_saved": -142,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 97.19328703703704,
                      "group_accuracy": 75.34722222222223,
                      "group_errors": 142,
                      "hand_auc": 97.38136574074075,
                      "hand_pred_pct": 64.23611111111111,
                      "hand_to_other": 30,
                      "left_hits": 118,
                      "nll_group": 0.4884562776371002,
                      "nll_within": 0.22169157404007447,
                      "other_to_hand": 112,
                      "right_hits": 124,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 97.28732638888889,
                      "within_blocked": 115,
                      "within_correct": 525,
                      "within_errors_saved": -24
                    },
                    "macro_f1_pct": 70.74121547436074,
                    "minimum_count_errors": 82,
                    "nll": 0.7101478516771746,
                    "pairwise_auc": {
                      "0-1": 0.9738136574074074,
                      "0-2": 0.9249614197530864,
                      "0-3": 0.9524016203703703,
                      "1-2": 0.9596354166666666,
                      "1-3": 0.9258777006172839,
                      "2-3": 0.9719328703703703
                    },
                    "recall_pct": {
                      "0": 81.94444444444444,
                      "1": 86.11111111111111,
                      "2": 62.5,
                      "3": 54.166666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4607475572157403,
                    "confusion": [
                      [
                        122,
                        10,
                        8,
                        4
                      ],
                      [
                        21,
                        107,
                        5,
                        11
                      ],
                      [
                        41,
                        21,
                        76,
                        6
                      ],
                      [
                        29,
                        32,
                        8,
                        75
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      213,
                      170,
                      97,
                      96
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.493055555555557,
                      "cross_errors_saved": -151,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 93.86574074074075,
                      "group_accuracy": 73.78472222222223,
                      "group_errors": 151,
                      "hand_auc": 94.69521604938272,
                      "hand_pred_pct": 66.49305555555556,
                      "hand_to_other": 28,
                      "left_hits": 122,
                      "nll_group": 0.527753170739594,
                      "nll_within": 0.325041963964682,
                      "other_to_hand": 123,
                      "right_hits": 107,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 94.28047839506173,
                      "within_blocked": 118,
                      "within_correct": 498,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 65.51768614917489,
                    "minimum_count_errors": 95,
                    "nll": 0.852795134704276,
                    "pairwise_auc": {
                      "0-1": 0.9469521604938271,
                      "0-2": 0.8957368827160493,
                      "0-3": 0.9280478395061729,
                      "1-2": 0.9457465277777778,
                      "1-3": 0.8915412808641975,
                      "2-3": 0.9386574074074074
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 74.30555555555556,
                      "2": 52.77777777777778,
                      "3": 52.083333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.3975311687849517,
                    "confusion": [
                      [
                        124,
                        8,
                        7,
                        5
                      ],
                      [
                        13,
                        108,
                        8,
                        15
                      ],
                      [
                        35,
                        9,
                        95,
                        5
                      ],
                      [
                        28,
                        25,
                        5,
                        86
                      ]
                    ],
                    "correct": 413,
                    "counts": [
                      200,
                      150,
                      115,
                      111
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.76388888888889,
                      "cross_errors_saved": -132,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 97.06307870370371,
                      "group_accuracy": 77.08333333333333,
                      "group_errors": 132,
                      "hand_auc": 97.0679012345679,
                      "hand_pred_pct": 60.763888888888886,
                      "hand_to_other": 35,
                      "left_hits": 124,
                      "nll_group": 0.5020717146036272,
                      "nll_within": 0.2230496186005924,
                      "other_to_hand": 97,
                      "right_hits": 108,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 97.0654899691358,
                      "within_blocked": 112,
                      "within_correct": 525,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 71.59311619053655,
                    "minimum_count_errors": 62,
                    "nll": 0.7251213332042196,
                    "pairwise_auc": {
                      "0-1": 0.970679012345679,
                      "0-2": 0.9152681327160493,
                      "0-3": 0.947241512345679,
                      "1-2": 0.9518229166666666,
                      "1-3": 0.9031635802469136,
                      "2-3": 0.9706307870370371
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 75.0,
                      "2": 65.97222222222223,
                      "3": 59.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed14-outer7": {
                  "A": {
                    "brier": 0.4089401079434319,
                    "confusion": [
                      [
                        97,
                        7,
                        9,
                        31
                      ],
                      [
                        2,
                        109,
                        7,
                        26
                      ],
                      [
                        17,
                        29,
                        64,
                        34
                      ],
                      [
                        1,
                        6,
                        9,
                        128
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      117,
                      151,
                      89,
                      219
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.4722222222222223,
                      "cross_errors_saved": -126,
                      "feet_tongue_direct": 80.90277777777777,
                      "foot_tongue_auc": 92.96875,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_auc": 97.96006944444444,
                      "hand_pred_pct": 46.52777777777778,
                      "hand_to_other": 73,
                      "left_hits": 97,
                      "nll_group": 0.4501428648362883,
                      "nll_within": 0.3309839212347369,
                      "other_to_hand": 53,
                      "right_hits": 109,
                      "true_hand_direct": 94.44444444444444,
                      "within_auc": 95.46440972222223,
                      "within_blocked": 107,
                      "within_correct": 505,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 68.42171132400314,
                    "minimum_count_errors": 82,
                    "nll": 0.7811267860710251,
                    "pairwise_auc": {
                      "0-1": 0.9796006944444444,
                      "0-2": 0.9210551697530864,
                      "0-3": 0.9698109567901234,
                      "1-2": 0.9329185956790124,
                      "1-3": 0.9565007716049383,
                      "2-3": 0.9296875
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 75.69444444444444,
                      "2": 44.44444444444444,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.4025716962190448,
                    "confusion": [
                      [
                        98,
                        7,
                        9,
                        30
                      ],
                      [
                        2,
                        118,
                        5,
                        19
                      ],
                      [
                        17,
                        33,
                        67,
                        27
                      ],
                      [
                        2,
                        7,
                        7,
                        128
                      ]
                    ],
                    "correct": 411,
                    "counts": [
                      119,
                      165,
                      88,
                      204
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 93.30150462962963,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_auc": 97.96006944444444,
                      "hand_pred_pct": 49.30555555555556,
                      "hand_to_other": 63,
                      "left_hits": 98,
                      "nll_group": 0.453896507649839,
                      "nll_within": 0.3314080632158485,
                      "other_to_hand": 59,
                      "right_hits": 118,
                      "true_hand_direct": 92.70833333333333,
                      "within_auc": 95.63078703703704,
                      "within_blocked": 95,
                      "within_correct": 506,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 70.55548961002536,
                    "minimum_count_errors": 81,
                    "nll": 0.7853045708656874,
                    "pairwise_auc": {
                      "0-1": 0.9796006944444444,
                      "0-2": 0.916039737654321,
                      "0-3": 0.9721257716049383,
                      "1-2": 0.9341242283950617,
                      "1-3": 0.9631076388888888,
                      "2-3": 0.9330150462962963
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 81.94444444444444,
                      "2": 46.52777777777778,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.37415745563693864,
                    "confusion": [
                      [
                        103,
                        10,
                        14,
                        17
                      ],
                      [
                        1,
                        120,
                        8,
                        15
                      ],
                      [
                        17,
                        25,
                        81,
                        21
                      ],
                      [
                        1,
                        7,
                        13,
                        123
                      ]
                    ],
                    "correct": 427,
                    "counts": [
                      122,
                      162,
                      116,
                      176
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 85.06944444444444,
                      "foot_tongue_auc": 92.66493055555556,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_auc": 98.26871141975309,
                      "hand_pred_pct": 49.30555555555556,
                      "hand_to_other": 54,
                      "left_hits": 103,
                      "nll_group": 0.42326549743145,
                      "nll_within": 0.2959290137764886,
                      "other_to_hand": 50,
                      "right_hits": 120,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 95.46682098765432,
                      "within_blocked": 89,
                      "within_correct": 516,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 73.76441846981707,
                    "minimum_count_errors": 50,
                    "nll": 0.7191945112079386,
                    "pairwise_auc": {
                      "0-1": 0.9826871141975309,
                      "0-2": 0.9185474537037037,
                      "0-3": 0.9710648148148148,
                      "1-2": 0.9385127314814815,
                      "1-3": 0.9622395833333334,
                      "2-3": 0.9266493055555556
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 83.33333333333333,
                      "2": 56.25,
                      "3": 85.41666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.41532869101794867,
                    "confusion": [
                      [
                        87,
                        6,
                        10,
                        41
                      ],
                      [
                        3,
                        107,
                        7,
                        27
                      ],
                      [
                        11,
                        26,
                        69,
                        38
                      ],
                      [
                        0,
                        5,
                        9,
                        130
                      ]
                    ],
                    "correct": 393,
                    "counts": [
                      101,
                      144,
                      95,
                      236
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.465277777777778,
                      "cross_errors_saved": -127,
                      "feet_tongue_direct": 79.51388888888889,
                      "foot_tongue_auc": 93.08931327160494,
                      "group_accuracy": 77.95138888888889,
                      "group_errors": 127,
                      "hand_auc": 97.75752314814815,
                      "hand_pred_pct": 42.53472222222222,
                      "hand_to_other": 85,
                      "left_hits": 87,
                      "nll_group": 0.43965881993056144,
                      "nll_within": 0.33327904242410633,
                      "other_to_hand": 42,
                      "right_hits": 107,
                      "true_hand_direct": 92.01388888888889,
                      "within_auc": 95.42341820987654,
                      "within_blocked": 101,
                      "within_correct": 494,
                      "within_errors_saved": -56
                    },
                    "macro_f1_pct": 67.87190053111459,
                    "minimum_count_errors": 92,
                    "nll": 0.7729378623546677,
                    "pairwise_auc": {
                      "0-1": 0.9775752314814815,
                      "0-2": 0.9375,
                      "0-3": 0.9710648148148148,
                      "1-2": 0.9357156635802469,
                      "1-3": 0.9580439814814815,
                      "2-3": 0.9308931327160493
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 74.30555555555556,
                      "2": 47.916666666666664,
                      "3": 90.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.40856815291668125,
                    "confusion": [
                      [
                        96,
                        7,
                        9,
                        32
                      ],
                      [
                        1,
                        113,
                        6,
                        24
                      ],
                      [
                        14,
                        29,
                        72,
                        29
                      ],
                      [
                        2,
                        7,
                        7,
                        128
                      ]
                    ],
                    "correct": 409,
                    "counts": [
                      113,
                      156,
                      94,
                      213
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.298611111111111,
                      "cross_errors_saved": -123,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 93.30150462962963,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_auc": 97.96006944444444,
                      "hand_pred_pct": 46.701388888888886,
                      "hand_to_other": 71,
                      "left_hits": 96,
                      "nll_group": 0.46117575563115687,
                      "nll_within": 0.3314080632158485,
                      "other_to_hand": 52,
                      "right_hits": 113,
                      "true_hand_direct": 92.70833333333333,
                      "within_auc": 95.63078703703704,
                      "within_blocked": 97,
                      "within_correct": 506,
                      "within_errors_saved": -44
                    },
                    "macro_f1_pct": 70.56359742340517,
                    "minimum_count_errors": 81,
                    "nll": 0.7925838188470054,
                    "pairwise_auc": {
                      "0-1": 0.9796006944444444,
                      "0-2": 0.916039737654321,
                      "0-3": 0.9721257716049383,
                      "1-2": 0.9341242283950617,
                      "1-3": 0.9631076388888888,
                      "2-3": 0.9330150462962963
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 78.47222222222223,
                      "2": 50.0,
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
                "seed14-outer8": {
                  "A": {
                    "brier": 0.5467231770301016,
                    "confusion": [
                      [
                        74,
                        59,
                        10,
                        1
                      ],
                      [
                        2,
                        106,
                        29,
                        7
                      ],
                      [
                        12,
                        27,
                        88,
                        17
                      ],
                      [
                        6,
                        8,
                        22,
                        108
                      ]
                    ],
                    "correct": 376,
                    "counts": [
                      94,
                      200,
                      149,
                      133
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 90.29224537037037,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 90.0559413580247,
                      "hand_pred_pct": 51.041666666666664,
                      "hand_to_other": 47,
                      "left_hits": 74,
                      "nll_group": 0.6214105329076159,
                      "nll_within": 0.7176988729718925,
                      "other_to_hand": 53,
                      "right_hits": 106,
                      "true_hand_direct": 73.26388888888889,
                      "within_auc": 90.17409336419753,
                      "within_blocked": 73,
                      "within_correct": 449,
                      "within_errors_saved": -100
                    },
                    "macro_f1_pct": 65.46484491554251,
                    "minimum_count_errors": 61,
                    "nll": 1.3391094058795083,
                    "pairwise_auc": {
                      "0-1": 0.9005594135802469,
                      "0-2": 0.9461805555555556,
                      "0-3": 0.9919463734567902,
                      "1-2": 0.8192033179012346,
                      "1-3": 0.9389949845679012,
                      "2-3": 0.9029224537037037
                    },
                    "recall_pct": {
                      "0": 51.388888888888886,
                      "1": 73.61111111111111,
                      "2": 61.111111111111114,
                      "3": 75.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5459845757081647,
                    "confusion": [
                      [
                        91,
                        43,
                        9,
                        1
                      ],
                      [
                        4,
                        101,
                        28,
                        11
                      ],
                      [
                        7,
                        28,
                        94,
                        15
                      ],
                      [
                        8,
                        11,
                        32,
                        93
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      110,
                      183,
                      163,
                      120
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.8680555555555556,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 88.90817901234568,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_auc": 89.30844907407408,
                      "hand_pred_pct": 50.86805555555556,
                      "hand_to_other": 49,
                      "left_hits": 91,
                      "nll_group": 0.5952390989348884,
                      "nll_within": 0.7182501475810178,
                      "other_to_hand": 54,
                      "right_hits": 101,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 89.10831404320987,
                      "within_blocked": 79,
                      "within_correct": 458,
                      "within_errors_saved": -94
                    },
                    "macro_f1_pct": 66.27989352093229,
                    "minimum_count_errors": 58,
                    "nll": 1.313489246515906,
                    "pairwise_auc": {
                      "0-1": 0.8930844907407407,
                      "0-2": 0.966772762345679,
                      "0-3": 0.9871720679012346,
                      "1-2": 0.8296199845679012,
                      "1-3": 0.9359567901234568,
                      "2-3": 0.8890817901234568
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 70.13888888888889,
                      "2": 65.27777777777777,
                      "3": 64.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5889430850890185,
                    "confusion": [
                      [
                        70,
                        64,
                        10,
                        0
                      ],
                      [
                        2,
                        98,
                        35,
                        9
                      ],
                      [
                        5,
                        26,
                        102,
                        11
                      ],
                      [
                        7,
                        6,
                        34,
                        97
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      84,
                      194,
                      181,
                      117
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "cross_errors_saved": -98,
                      "feet_tongue_direct": 80.90277777777777,
                      "foot_tongue_auc": 89.85339506172839,
                      "group_accuracy": 82.98611111111111,
                      "group_errors": 98,
                      "hand_auc": 87.09008487654322,
                      "hand_pred_pct": 48.263888888888886,
                      "hand_to_other": 54,
                      "left_hits": 70,
                      "nll_group": 0.6590157955475511,
                      "nll_within": 0.8371431558287381,
                      "other_to_hand": 44,
                      "right_hits": 98,
                      "true_hand_direct": 71.18055555555556,
                      "within_auc": 88.4717399691358,
                      "within_blocked": 71,
                      "within_correct": 438,
                      "within_errors_saved": -111
                    },
                    "macro_f1_pct": 64.1226017843357,
                    "minimum_count_errors": 87,
                    "nll": 1.4961589513762894,
                    "pairwise_auc": {
                      "0-1": 0.8709008487654321,
                      "0-2": 0.9650366512345679,
                      "0-3": 0.990210262345679,
                      "1-2": 0.8195891203703703,
                      "1-3": 0.931664737654321,
                      "2-3": 0.8985339506172839
                    },
                    "recall_pct": {
                      "0": 48.611111111111114,
                      "1": 68.05555555555556,
                      "2": 70.83333333333333,
                      "3": 67.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5572645942721407,
                    "confusion": [
                      [
                        83,
                        50,
                        10,
                        1
                      ],
                      [
                        2,
                        87,
                        39,
                        16
                      ],
                      [
                        8,
                        26,
                        87,
                        23
                      ],
                      [
                        3,
                        1,
                        27,
                        113
                      ]
                    ],
                    "correct": 370,
                    "counts": [
                      96,
                      164,
                      163,
                      153
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.861111111111111,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 79.16666666666667,
                      "foot_tongue_auc": 87.9050925925926,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_auc": 90.46585648148148,
                      "hand_pred_pct": 45.138888888888886,
                      "hand_to_other": 66,
                      "left_hits": 83,
                      "nll_group": 0.6299618059968886,
                      "nll_within": 0.6258831205990669,
                      "other_to_hand": 38,
                      "right_hits": 87,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 89.18547453703704,
                      "within_blocked": 75,
                      "within_correct": 445,
                      "within_errors_saved": -102
                    },
                    "macro_f1_pct": 64.60799342110417,
                    "minimum_count_errors": 48,
                    "nll": 1.2558449265959553,
                    "pairwise_auc": {
                      "0-1": 0.9046585648148148,
                      "0-2": 0.9628182870370371,
                      "0-3": 0.994116512345679,
                      "1-2": 0.7936439043209876,
                      "1-3": 0.9501832561728395,
                      "2-3": 0.8790509259259259
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 60.416666666666664,
                      "2": 60.416666666666664,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5424809460863693,
                    "confusion": [
                      [
                        89,
                        43,
                        11,
                        1
                      ],
                      [
                        4,
                        99,
                        30,
                        11
                      ],
                      [
                        6,
                        25,
                        97,
                        16
                      ],
                      [
                        8,
                        8,
                        32,
                        96
                      ]
                    ],
                    "correct": 381,
                    "counts": [
                      107,
                      175,
                      170,
                      124
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 88.90817901234568,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 89.30844907407408,
                      "hand_pred_pct": 48.958333333333336,
                      "hand_to_other": 53,
                      "left_hits": 89,
                      "nll_group": 0.5945883136974799,
                      "nll_within": 0.7182501475810178,
                      "other_to_hand": 47,
                      "right_hits": 99,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 89.10831404320987,
                      "within_blocked": 77,
                      "within_correct": 458,
                      "within_errors_saved": -95
                    },
                    "macro_f1_pct": 66.60263267845448,
                    "minimum_count_errors": 57,
                    "nll": 1.312838461278498,
                    "pairwise_auc": {
                      "0-1": 0.8930844907407407,
                      "0-2": 0.966772762345679,
                      "0-3": 0.9871720679012346,
                      "1-2": 0.8296199845679012,
                      "1-3": 0.9359567901234568,
                      "2-3": 0.8890817901234568
                    },
                    "recall_pct": {
                      "0": 61.80555555555556,
                      "1": 68.75,
                      "2": 67.36111111111111,
                      "3": 66.66666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer0": {
                  "A": {
                    "brier": 0.4861817387217142,
                    "confusion": [
                      [
                        83,
                        18,
                        28,
                        15
                      ],
                      [
                        37,
                        91,
                        8,
                        8
                      ],
                      [
                        4,
                        11,
                        101,
                        28
                      ],
                      [
                        6,
                        7,
                        39,
                        92
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      130,
                      127,
                      176,
                      143
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.381944444444445,
                      "cross_errors_saved": -87,
                      "feet_tongue_direct": 73.26388888888889,
                      "foot_tongue_auc": 81.4573688271605,
                      "group_accuracy": 84.89583333333333,
                      "group_errors": 87,
                      "hand_auc": 83.04398148148148,
                      "hand_pred_pct": 44.61805555555556,
                      "hand_to_other": 59,
                      "left_hits": 83,
                      "nll_group": 0.3138745397202567,
                      "nll_within": 0.6092294361627739,
                      "other_to_hand": 28,
                      "right_hits": 91,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 82.25067515432099,
                      "within_blocked": 62,
                      "within_correct": 429,
                      "within_errors_saved": -122
                    },
                    "macro_f1_pct": 63.74477786259875,
                    "minimum_count_errors": 32,
                    "nll": 0.9231039758830306,
                    "pairwise_auc": {
                      "0-1": 0.8304398148148148,
                      "0-2": 0.9350887345679012,
                      "0-3": 0.9423225308641975,
                      "1-2": 0.9543306327160493,
                      "1-3": 0.9514853395061729,
                      "2-3": 0.8145736882716049
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 63.19444444444444,
                      "2": 70.13888888888889,
                      "3": 63.888888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5159745690868305,
                    "confusion": [
                      [
                        78,
                        13,
                        40,
                        13
                      ],
                      [
                        30,
                        88,
                        18,
                        8
                      ],
                      [
                        6,
                        16,
                        106,
                        16
                      ],
                      [
                        6,
                        9,
                        47,
                        82
                      ]
                    ],
                    "correct": 354,
                    "counts": [
                      120,
                      126,
                      211,
                      119
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.291666666666667,
                      "cross_errors_saved": -116,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 82.30131172839506,
                      "group_accuracy": 79.86111111111111,
                      "group_errors": 116,
                      "hand_auc": 83.33333333333333,
                      "hand_pred_pct": 42.708333333333336,
                      "hand_to_other": 79,
                      "left_hits": 78,
                      "nll_group": 0.35839226876319125,
                      "nll_within": 0.619991835161898,
                      "other_to_hand": 37,
                      "right_hits": 88,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 82.8173225308642,
                      "within_blocked": 87,
                      "within_correct": 441,
                      "within_errors_saved": -106
                    },
                    "macro_f1_pct": 61.5879546459796,
                    "minimum_count_errors": 67,
                    "nll": 0.9783841039250893,
                    "pairwise_auc": {
                      "0-1": 0.8333333333333334,
                      "0-2": 0.9216338734567902,
                      "0-3": 0.9435281635802469,
                      "1-2": 0.9305073302469136,
                      "1-3": 0.9539930555555556,
                      "2-3": 0.8230131172839507
                    },
                    "recall_pct": {
                      "0": 54.166666666666664,
                      "1": 61.111111111111114,
                      "2": 73.61111111111111,
                      "3": 56.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5272944304903274,
                    "confusion": [
                      [
                        69,
                        13,
                        48,
                        14
                      ],
                      [
                        22,
                        92,
                        23,
                        7
                      ],
                      [
                        5,
                        13,
                        111,
                        15
                      ],
                      [
                        9,
                        6,
                        53,
                        76
                      ]
                    ],
                    "correct": 348,
                    "counts": [
                      105,
                      124,
                      235,
                      112
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.243055555555555,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 72.22222222222223,
                      "foot_tongue_auc": 82.09394290123457,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 85.9230324074074,
                      "hand_pred_pct": 39.75694444444444,
                      "hand_to_other": 92,
                      "left_hits": 69,
                      "nll_group": 0.3739311551246591,
                      "nll_within": 0.6326163884129237,
                      "other_to_hand": 33,
                      "right_hits": 92,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 84.00848765432099,
                      "within_blocked": 83,
                      "within_correct": 431,
                      "within_errors_saved": -103
                    },
                    "macro_f1_pct": 60.50715026352012,
                    "minimum_count_errors": 91,
                    "nll": 1.0065475435375828,
                    "pairwise_auc": {
                      "0-1": 0.8592303240740741,
                      "0-2": 0.935522762345679,
                      "0-3": 0.9339313271604939,
                      "1-2": 0.9432388117283951,
                      "1-3": 0.9509066358024691,
                      "2-3": 0.8209394290123457
                    },
                    "recall_pct": {
                      "0": 47.916666666666664,
                      "1": 63.888888888888886,
                      "2": 77.08333333333333,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5352612508337466,
                    "confusion": [
                      [
                        94,
                        15,
                        29,
                        6
                      ],
                      [
                        37,
                        86,
                        17,
                        4
                      ],
                      [
                        9,
                        7,
                        106,
                        22
                      ],
                      [
                        10,
                        3,
                        59,
                        72
                      ]
                    ],
                    "correct": 358,
                    "counts": [
                      150,
                      111,
                      211,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "cross_errors_saved": -85,
                      "feet_tongue_direct": 68.05555555555556,
                      "foot_tongue_auc": 77.17496141975309,
                      "group_accuracy": 85.24305555555556,
                      "group_errors": 85,
                      "hand_auc": 82.93306327160494,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 56,
                      "left_hits": 94,
                      "nll_group": 0.33598462363052406,
                      "nll_within": 0.6549408166358346,
                      "other_to_hand": 29,
                      "right_hits": 86,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 80.05401234567901,
                      "within_blocked": 58,
                      "within_correct": 416,
                      "within_errors_saved": -133
                    },
                    "macro_f1_pct": 62.294846152909145,
                    "minimum_count_errors": 73,
                    "nll": 0.9909254402663588,
                    "pairwise_auc": {
                      "0-1": 0.8293306327160493,
                      "0-2": 0.9466628086419753,
                      "0-3": 0.9279513888888888,
                      "1-2": 0.955102237654321,
                      "1-3": 0.9584297839506173,
                      "2-3": 0.7717496141975309
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 59.72222222222222,
                      "2": 73.61111111111111,
                      "3": 50.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5241314367716794,
                    "confusion": [
                      [
                        75,
                        12,
                        43,
                        14
                      ],
                      [
                        30,
                        85,
                        21,
                        8
                      ],
                      [
                        6,
                        14,
                        108,
                        16
                      ],
                      [
                        6,
                        8,
                        47,
                        83
                      ]
                    ],
                    "correct": 351,
                    "counts": [
                      117,
                      119,
                      219,
                      121
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.027777777777779,
                      "cross_errors_saved": -120,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 82.30131172839506,
                      "group_accuracy": 79.16666666666667,
                      "group_errors": 120,
                      "hand_auc": 83.33333333333333,
                      "hand_pred_pct": 40.97222222222222,
                      "hand_to_other": 86,
                      "left_hits": 75,
                      "nll_group": 0.3729306960063709,
                      "nll_within": 0.619991835161898,
                      "other_to_hand": 34,
                      "right_hits": 85,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 82.8173225308642,
                      "within_blocked": 90,
                      "within_correct": 441,
                      "within_errors_saved": -105
                    },
                    "macro_f1_pct": 61.06392232578632,
                    "minimum_count_errors": 75,
                    "nll": 0.992922531168269,
                    "pairwise_auc": {
                      "0-1": 0.8333333333333334,
                      "0-2": 0.9216338734567902,
                      "0-3": 0.9435281635802469,
                      "1-2": 0.9305073302469136,
                      "1-3": 0.9539930555555556,
                      "2-3": 0.8230131172839507
                    },
                    "recall_pct": {
                      "0": 52.083333333333336,
                      "1": 59.02777777777778,
                      "2": 75.0,
                      "3": 57.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer1": {
                  "A": {
                    "brier": 0.6313697055488939,
                    "confusion": [
                      [
                        48,
                        17,
                        53,
                        26
                      ],
                      [
                        15,
                        62,
                        38,
                        29
                      ],
                      [
                        10,
                        14,
                        98,
                        22
                      ],
                      [
                        8,
                        37,
                        23,
                        76
                      ]
                    ],
                    "correct": 284,
                    "counts": [
                      81,
                      130,
                      212,
                      153
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.368055555555555,
                      "cross_errors_saved": -215,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 84.73186728395062,
                      "group_accuracy": 62.673611111111114,
                      "group_errors": 215,
                      "hand_auc": 82.70158179012346,
                      "hand_pred_pct": 36.63194444444444,
                      "hand_to_other": 146,
                      "left_hits": 48,
                      "nll_group": 0.6693479868869221,
                      "nll_within": 0.508854177535737,
                      "other_to_hand": 69,
                      "right_hits": 62,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 83.71672453703704,
                      "within_blocked": 154,
                      "within_correct": 438,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 48.53919301823837,
                    "minimum_count_errors": 77,
                    "nll": 1.1782021644226592,
                    "pairwise_auc": {
                      "0-1": 0.8270158179012346,
                      "0-2": 0.7623939043209876,
                      "0-3": 0.8468846450617284,
                      "1-2": 0.8402295524691358,
                      "1-3": 0.7430555555555556,
                      "2-3": 0.8473186728395061
                    },
                    "recall_pct": {
                      "0": 33.333333333333336,
                      "1": 43.05555555555556,
                      "2": 68.05555555555556,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6284620751233787,
                    "confusion": [
                      [
                        45,
                        32,
                        42,
                        25
                      ],
                      [
                        6,
                        93,
                        27,
                        18
                      ],
                      [
                        12,
                        29,
                        83,
                        20
                      ],
                      [
                        7,
                        57,
                        12,
                        68
                      ]
                    ],
                    "correct": 289,
                    "counts": [
                      70,
                      211,
                      164,
                      131
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "cross_errors_saved": -217,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 86.87789351851852,
                      "group_accuracy": 62.326388888888886,
                      "group_errors": 217,
                      "hand_auc": 86.60300925925925,
                      "hand_pred_pct": 48.78472222222222,
                      "hand_to_other": 112,
                      "left_hits": 45,
                      "nll_group": 0.6666317468558659,
                      "nll_within": 0.498715069936393,
                      "other_to_hand": 105,
                      "right_hits": 93,
                      "true_hand_direct": 72.22222222222223,
                      "within_auc": 86.74045138888889,
                      "within_blocked": 142,
                      "within_correct": 431,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 49.450272578546894,
                    "minimum_count_errors": 87,
                    "nll": 1.165346816792259,
                    "pairwise_auc": {
                      "0-1": 0.8660300925925926,
                      "0-2": 0.7631655092592593,
                      "0-3": 0.8372878086419753,
                      "1-2": 0.8388310185185185,
                      "1-3": 0.7713155864197531,
                      "2-3": 0.8687789351851852
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 64.58333333333333,
                      "2": 57.638888888888886,
                      "3": 47.22222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.6236669690036217,
                    "confusion": [
                      [
                        45,
                        14,
                        48,
                        37
                      ],
                      [
                        9,
                        74,
                        32,
                        29
                      ],
                      [
                        12,
                        17,
                        87,
                        28
                      ],
                      [
                        6,
                        34,
                        20,
                        84
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      72,
                      139,
                      187,
                      178
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.368055555555555,
                      "cross_errors_saved": -215,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 86.1159336419753,
                      "group_accuracy": 62.673611111111114,
                      "group_errors": 215,
                      "hand_auc": 83.9891975308642,
                      "hand_pred_pct": 36.63194444444444,
                      "hand_to_other": 146,
                      "left_hits": 45,
                      "nll_group": 0.6644225834848341,
                      "nll_within": 0.4920484941183394,
                      "other_to_hand": 69,
                      "right_hits": 74,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 85.05256558641975,
                      "within_blocked": 153,
                      "within_correct": 443,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 49.676343832236626,
                    "minimum_count_errors": 77,
                    "nll": 1.1564710776031735,
                    "pairwise_auc": {
                      "0-1": 0.839891975308642,
                      "0-2": 0.7605131172839507,
                      "0-3": 0.8563850308641975,
                      "1-2": 0.8537326388888888,
                      "1-3": 0.7464313271604939,
                      "2-3": 0.8611593364197531
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 51.388888888888886,
                      "2": 60.416666666666664,
                      "3": 58.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.649557408655184,
                    "confusion": [
                      [
                        42,
                        13,
                        58,
                        31
                      ],
                      [
                        14,
                        43,
                        50,
                        37
                      ],
                      [
                        8,
                        5,
                        110,
                        21
                      ],
                      [
                        11,
                        22,
                        30,
                        81
                      ]
                    ],
                    "correct": 276,
                    "counts": [
                      75,
                      83,
                      248,
                      170
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.569444444444443,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 85.08873456790124,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 77.89351851851852,
                      "hand_pred_pct": 27.430555555555557,
                      "hand_to_other": 176,
                      "left_hits": 42,
                      "nll_group": 0.6898677344281231,
                      "nll_within": 0.5265083267326615,
                      "other_to_hand": 46,
                      "right_hits": 43,
                      "true_hand_direct": 72.56944444444444,
                      "within_auc": 81.49112654320987,
                      "within_blocked": 151,
                      "within_correct": 427,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 45.989108151529415,
                    "minimum_count_errors": 130,
                    "nll": 1.2163760611607843,
                    "pairwise_auc": {
                      "0-1": 0.7789351851851852,
                      "0-2": 0.7850597993827161,
                      "0-3": 0.8094618055555556,
                      "1-2": 0.8019868827160493,
                      "1-3": 0.7337480709876543,
                      "2-3": 0.8508873456790124
                    },
                    "recall_pct": {
                      "0": 29.166666666666668,
                      "1": 29.86111111111111,
                      "2": 76.38888888888889,
                      "3": 56.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.63020090985331,
                    "confusion": [
                      [
                        37,
                        30,
                        47,
                        30
                      ],
                      [
                        3,
                        87,
                        30,
                        24
                      ],
                      [
                        9,
                        21,
                        90,
                        24
                      ],
                      [
                        7,
                        45,
                        14,
                        78
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      56,
                      183,
                      181,
                      156
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.506944444444445,
                      "cross_errors_saved": -213,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 86.87789351851852,
                      "group_accuracy": 63.020833333333336,
                      "group_errors": 213,
                      "hand_auc": 86.60300925925925,
                      "hand_pred_pct": 41.49305555555556,
                      "hand_to_other": 131,
                      "left_hits": 37,
                      "nll_group": 0.6745544972908827,
                      "nll_within": 0.498715069936393,
                      "other_to_hand": 82,
                      "right_hits": 87,
                      "true_hand_direct": 72.22222222222223,
                      "within_auc": 86.74045138888889,
                      "within_blocked": 139,
                      "within_correct": 431,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 49.39890613973183,
                    "minimum_count_errors": 88,
                    "nll": 1.1732695672272757,
                    "pairwise_auc": {
                      "0-1": 0.8660300925925926,
                      "0-2": 0.7631655092592593,
                      "0-3": 0.8372878086419753,
                      "1-2": 0.8388310185185185,
                      "1-3": 0.7713155864197531,
                      "2-3": 0.8687789351851852
                    },
                    "recall_pct": {
                      "0": 25.694444444444443,
                      "1": 60.416666666666664,
                      "2": 62.5,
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
                "seed15-outer2": {
                  "A": {
                    "brier": 0.3147006317213598,
                    "confusion": [
                      [
                        107,
                        5,
                        21,
                        11
                      ],
                      [
                        13,
                        96,
                        24,
                        11
                      ],
                      [
                        4,
                        4,
                        122,
                        14
                      ],
                      [
                        3,
                        10,
                        9,
                        122
                      ]
                    ],
                    "correct": 447,
                    "counts": [
                      127,
                      115,
                      176,
                      158
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.986111111111111,
                      "cross_errors_saved": -88,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 97.82021604938272,
                      "group_accuracy": 84.72222222222223,
                      "group_errors": 88,
                      "hand_auc": 95.60667438271605,
                      "hand_pred_pct": 42.013888888888886,
                      "hand_to_other": 67,
                      "left_hits": 107,
                      "nll_group": 0.3519829663478956,
                      "nll_within": 0.23746700364684387,
                      "other_to_hand": 21,
                      "right_hits": 96,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 96.71344521604938,
                      "within_blocked": 74,
                      "within_correct": 521,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 77.53569144648145,
                    "minimum_count_errors": 46,
                    "nll": 0.5894499699947394,
                    "pairwise_auc": {
                      "0-1": 0.9560667438271605,
                      "0-2": 0.9710165895061729,
                      "0-3": 0.9764660493827161,
                      "1-2": 0.9586709104938271,
                      "1-3": 0.9663869598765432,
                      "2-3": 0.9782021604938271
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 66.66666666666667,
                      "2": 84.72222222222223,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.3090865664691475,
                    "confusion": [
                      [
                        99,
                        15,
                        22,
                        8
                      ],
                      [
                        9,
                        95,
                        30,
                        10
                      ],
                      [
                        3,
                        8,
                        128,
                        5
                      ],
                      [
                        4,
                        11,
                        10,
                        119
                      ]
                    ],
                    "correct": 441,
                    "counts": [
                      115,
                      129,
                      190,
                      142
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.638888888888889,
                      "cross_errors_saved": -96,
                      "feet_tongue_direct": 93.05555555555556,
                      "foot_tongue_auc": 98.2301311728395,
                      "group_accuracy": 83.33333333333333,
                      "group_errors": 96,
                      "hand_auc": 94.75790895061728,
                      "hand_pred_pct": 42.361111111111114,
                      "hand_to_other": 70,
                      "left_hits": 99,
                      "nll_group": 0.3510121590165935,
                      "nll_within": 0.23405232719798205,
                      "other_to_hand": 26,
                      "right_hits": 95,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.49402006172839,
                      "within_blocked": 76,
                      "within_correct": 517,
                      "within_errors_saved": -39
                    },
                    "macro_f1_pct": 76.4771089621389,
                    "minimum_count_errors": 46,
                    "nll": 0.5850644862145755,
                    "pairwise_auc": {
                      "0-1": 0.9475790895061729,
                      "0-2": 0.9735725308641975,
                      "0-3": 0.9769483024691358,
                      "1-2": 0.9527874228395061,
                      "1-3": 0.9713059413580247,
                      "2-3": 0.9823013117283951
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 65.97222222222223,
                      "2": 88.88888888888889,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.2992247650838113,
                    "confusion": [
                      [
                        110,
                        6,
                        19,
                        9
                      ],
                      [
                        16,
                        94,
                        30,
                        4
                      ],
                      [
                        2,
                        5,
                        134,
                        3
                      ],
                      [
                        4,
                        9,
                        10,
                        121
                      ]
                    ],
                    "correct": 459,
                    "counts": [
                      132,
                      114,
                      193,
                      137
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.291666666666667,
                      "cross_errors_saved": -82,
                      "feet_tongue_direct": 94.09722222222223,
                      "foot_tongue_auc": 98.30246913580247,
                      "group_accuracy": 85.76388888888889,
                      "group_errors": 82,
                      "hand_auc": 94.83989197530865,
                      "hand_pred_pct": 42.708333333333336,
                      "hand_to_other": 62,
                      "left_hits": 110,
                      "nll_group": 0.32218082091279626,
                      "nll_within": 0.23758434404558504,
                      "other_to_hand": 20,
                      "right_hits": 94,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 96.57118055555556,
                      "within_blocked": 63,
                      "within_correct": 522,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 79.55614524375243,
                    "minimum_count_errors": 49,
                    "nll": 0.5597651649583812,
                    "pairwise_auc": {
                      "0-1": 0.9483989197530864,
                      "0-2": 0.9771894290123457,
                      "0-3": 0.9802758487654321,
                      "1-2": 0.9587191358024691,
                      "1-3": 0.9720775462962963,
                      "2-3": 0.9830246913580247
                    },
                    "recall_pct": {
                      "0": 76.38888888888889,
                      "1": 65.27777777777777,
                      "2": 93.05555555555556,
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
                    "brier": 0.33616733397197696,
                    "confusion": [
                      [
                        129,
                        3,
                        5,
                        7
                      ],
                      [
                        44,
                        81,
                        12,
                        7
                      ],
                      [
                        20,
                        3,
                        114,
                        7
                      ],
                      [
                        11,
                        5,
                        8,
                        120
                      ]
                    ],
                    "correct": 444,
                    "counts": [
                      204,
                      92,
                      139,
                      141
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -70,
                      "feet_tongue_direct": 91.66666666666667,
                      "foot_tongue_auc": 97.13059413580247,
                      "group_accuracy": 87.84722222222223,
                      "group_errors": 70,
                      "hand_auc": 94.87364969135803,
                      "hand_pred_pct": 51.388888888888886,
                      "hand_to_other": 31,
                      "left_hits": 129,
                      "nll_group": 0.33496750482317367,
                      "nll_within": 0.3109324759853864,
                      "other_to_hand": 39,
                      "right_hits": 81,
                      "true_hand_direct": 81.94444444444444,
                      "within_auc": 96.00212191358025,
                      "within_blocked": 56,
                      "within_correct": 500,
                      "within_errors_saved": -62
                    },
                    "macro_f1_pct": 76.88947404290434,
                    "minimum_count_errors": 60,
                    "nll": 0.6458999808085601,
                    "pairwise_auc": {
                      "0-1": 0.9487364969135802,
                      "0-2": 0.9759837962962963,
                      "0-3": 0.9672550154320988,
                      "1-2": 0.9820601851851852,
                      "1-3": 0.9717881944444444,
                      "2-3": 0.9713059413580247
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 56.25,
                      "2": 79.16666666666667,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.3197940458187186,
                    "confusion": [
                      [
                        96,
                        13,
                        23,
                        12
                      ],
                      [
                        9,
                        93,
                        32,
                        10
                      ],
                      [
                        2,
                        7,
                        130,
                        5
                      ],
                      [
                        4,
                        10,
                        10,
                        120
                      ]
                    ],
                    "correct": 439,
                    "counts": [
                      111,
                      123,
                      195,
                      147
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.375,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 93.05555555555556,
                      "foot_tongue_auc": 98.2301311728395,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 94.75790895061728,
                      "hand_pred_pct": 40.625,
                      "hand_to_other": 77,
                      "left_hits": 96,
                      "nll_group": 0.36902810220665017,
                      "nll_within": 0.23405232719798205,
                      "other_to_hand": 23,
                      "right_hits": 93,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.49402006172839,
                      "within_blocked": 78,
                      "within_correct": 517,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 76.03185774780938,
                    "minimum_count_errors": 54,
                    "nll": 0.6030804294046322,
                    "pairwise_auc": {
                      "0-1": 0.9475790895061729,
                      "0-2": 0.9735725308641975,
                      "0-3": 0.9769483024691358,
                      "1-2": 0.9527874228395061,
                      "1-3": 0.9713059413580247,
                      "2-3": 0.9823013117283951
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 64.58333333333333,
                      "2": 90.27777777777777,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer3": {
                  "A": {
                    "brier": 0.5357132284287637,
                    "confusion": [
                      [
                        97,
                        16,
                        30,
                        1
                      ],
                      [
                        32,
                        74,
                        32,
                        6
                      ],
                      [
                        27,
                        20,
                        93,
                        4
                      ],
                      [
                        26,
                        21,
                        26,
                        71
                      ]
                    ],
                    "correct": 335,
                    "counts": [
                      182,
                      131,
                      181,
                      82
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -163,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 91.23746141975309,
                      "group_accuracy": 71.70138888888889,
                      "group_errors": 163,
                      "hand_auc": 87.22029320987654,
                      "hand_pred_pct": 54.34027777777778,
                      "hand_to_other": 69,
                      "left_hits": 97,
                      "nll_group": 0.5216742786314303,
                      "nll_within": 0.44483193657073766,
                      "other_to_hand": 94,
                      "right_hits": 74,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 89.22887731481481,
                      "within_blocked": 126,
                      "within_correct": 461,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 58.347502977504604,
                    "minimum_count_errors": 75,
                    "nll": 0.9665062152021682,
                    "pairwise_auc": {
                      "0-1": 0.8722029320987654,
                      "0-2": 0.865210262345679,
                      "0-3": 0.9424189814814815,
                      "1-2": 0.8508391203703703,
                      "1-3": 0.9073591820987654,
                      "2-3": 0.9123746141975309
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 51.388888888888886,
                      "2": 64.58333333333333,
                      "3": 49.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5753158653214777,
                    "confusion": [
                      [
                        95,
                        19,
                        30,
                        0
                      ],
                      [
                        35,
                        84,
                        23,
                        2
                      ],
                      [
                        27,
                        28,
                        83,
                        6
                      ],
                      [
                        38,
                        31,
                        25,
                        50
                      ]
                    ],
                    "correct": 312,
                    "counts": [
                      195,
                      162,
                      161,
                      58
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.979166666666666,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 90.78896604938272,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_auc": 85.80729166666667,
                      "hand_pred_pct": 61.979166666666664,
                      "hand_to_other": 55,
                      "left_hits": 95,
                      "nll_group": 0.5680136809080122,
                      "nll_within": 0.4706616669068668,
                      "other_to_hand": 124,
                      "right_hits": 84,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 88.2981288580247,
                      "within_blocked": 138,
                      "within_correct": 450,
                      "within_errors_saved": -85
                    },
                    "macro_f1_pct": 53.720084606919485,
                    "minimum_count_errors": 86,
                    "nll": 1.038675347814879,
                    "pairwise_auc": {
                      "0-1": 0.8580729166666666,
                      "0-2": 0.8536844135802469,
                      "0-3": 0.9439139660493827,
                      "1-2": 0.8427372685185185,
                      "1-3": 0.8927951388888888,
                      "2-3": 0.9078896604938271
                    },
                    "recall_pct": {
                      "0": 65.97222222222223,
                      "1": 58.333333333333336,
                      "2": 57.638888888888886,
                      "3": 34.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.6006651723820416,
                    "confusion": [
                      [
                        80,
                        17,
                        47,
                        0
                      ],
                      [
                        33,
                        62,
                        42,
                        7
                      ],
                      [
                        19,
                        16,
                        107,
                        2
                      ],
                      [
                        23,
                        21,
                        47,
                        53
                      ]
                    ],
                    "correct": 302,
                    "counts": [
                      155,
                      116,
                      243,
                      62
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.951388888888889,
                      "cross_errors_saved": -175,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 87.57716049382717,
                      "group_accuracy": 69.61805555555556,
                      "group_errors": 175,
                      "hand_auc": 85.20929783950618,
                      "hand_pred_pct": 47.048611111111114,
                      "hand_to_other": 96,
                      "left_hits": 80,
                      "nll_group": 0.5457646515085057,
                      "nll_within": 0.5488573116968412,
                      "other_to_hand": 79,
                      "right_hits": 62,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 86.39322916666667,
                      "within_blocked": 135,
                      "within_correct": 437,
                      "within_errors_saved": -99
                    },
                    "macro_f1_pct": 51.98937042006927,
                    "minimum_count_errors": 110,
                    "nll": 1.094621963205347,
                    "pairwise_auc": {
                      "0-1": 0.8520929783950617,
                      "0-2": 0.8425925925925926,
                      "0-3": 0.9513406635802469,
                      "1-2": 0.8391685956790124,
                      "1-3": 0.8747588734567902,
                      "2-3": 0.8757716049382716
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 43.05555555555556,
                      "2": 74.30555555555556,
                      "3": 36.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5899544445797624,
                    "confusion": [
                      [
                        52,
                        30,
                        57,
                        5
                      ],
                      [
                        9,
                        91,
                        40,
                        4
                      ],
                      [
                        9,
                        19,
                        103,
                        13
                      ],
                      [
                        6,
                        32,
                        41,
                        65
                      ]
                    ],
                    "correct": 311,
                    "counts": [
                      76,
                      172,
                      241,
                      87
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.944444444444445,
                      "cross_errors_saved": -172,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 85.99054783950618,
                      "group_accuracy": 70.13888888888889,
                      "group_errors": 172,
                      "hand_auc": 82.21932870370371,
                      "hand_pred_pct": 43.05555555555556,
                      "hand_to_other": 106,
                      "left_hits": 52,
                      "nll_group": 0.5462494715080534,
                      "nll_within": 0.5236397095862816,
                      "other_to_hand": 66,
                      "right_hits": 91,
                      "true_hand_direct": 73.61111111111111,
                      "within_auc": 84.10493827160494,
                      "within_blocked": 118,
                      "within_correct": 429,
                      "within_errors_saved": -93
                    },
                    "macro_f1_pct": 53.662803441284446,
                    "minimum_count_errors": 125,
                    "nll": 1.069889181094335,
                    "pairwise_auc": {
                      "0-1": 0.8221932870370371,
                      "0-2": 0.8114872685185185,
                      "0-3": 0.9148341049382716,
                      "1-2": 0.8492476851851852,
                      "1-3": 0.8912519290123457,
                      "2-3": 0.8599054783950617
                    },
                    "recall_pct": {
                      "0": 36.111111111111114,
                      "1": 63.19444444444444,
                      "2": 71.52777777777777,
                      "3": 45.138888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5662425519952234,
                    "confusion": [
                      [
                        82,
                        17,
                        45,
                        0
                      ],
                      [
                        31,
                        77,
                        32,
                        4
                      ],
                      [
                        22,
                        17,
                        99,
                        6
                      ],
                      [
                        30,
                        23,
                        33,
                        58
                      ]
                    ],
                    "correct": 316,
                    "counts": [
                      165,
                      134,
                      209,
                      68
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.9097222222222223,
                      "cross_errors_saved": -173,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 90.78896604938272,
                      "group_accuracy": 69.96527777777777,
                      "group_errors": 173,
                      "hand_auc": 85.80729166666667,
                      "hand_pred_pct": 51.90972222222222,
                      "hand_to_other": 81,
                      "left_hits": 82,
                      "nll_group": 0.5463605126580146,
                      "nll_within": 0.47066166690686667,
                      "other_to_hand": 92,
                      "right_hits": 77,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 88.2981288580247,
                      "within_blocked": 134,
                      "within_correct": 450,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 54.81943745008612,
                    "minimum_count_errors": 86,
                    "nll": 1.0170221795648813,
                    "pairwise_auc": {
                      "0-1": 0.8580729166666666,
                      "0-2": 0.8536844135802469,
                      "0-3": 0.9439139660493827,
                      "1-2": 0.8427372685185185,
                      "1-3": 0.8927951388888888,
                      "2-3": 0.9078896604938271
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 53.47222222222222,
                      "2": 68.75,
                      "3": 40.27777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer4": {
                  "A": {
                    "brier": 0.5913483003024035,
                    "confusion": [
                      [
                        131,
                        9,
                        1,
                        3
                      ],
                      [
                        12,
                        125,
                        2,
                        5
                      ],
                      [
                        40,
                        63,
                        37,
                        4
                      ],
                      [
                        45,
                        72,
                        2,
                        25
                      ]
                    ],
                    "correct": 318,
                    "counts": [
                      228,
                      269,
                      42,
                      37
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.28472222222222,
                      "cross_errors_saved": -231,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 91.5895061728395,
                      "group_accuracy": 59.895833333333336,
                      "group_errors": 231,
                      "hand_auc": 97.01485339506173,
                      "hand_pred_pct": 86.28472222222223,
                      "hand_to_other": 11,
                      "left_hits": 131,
                      "nll_group": 0.8458578157593709,
                      "nll_within": 0.3098728986365375,
                      "other_to_hand": 220,
                      "right_hits": 125,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.30217978395062,
                      "within_blocked": 184,
                      "within_correct": 502,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 49.59301270175944,
                    "minimum_count_errors": 209,
                    "nll": 1.1557307143959086,
                    "pairwise_auc": {
                      "0-1": 0.9701485339506173,
                      "0-2": 0.9371624228395061,
                      "0-3": 0.8535879629629629,
                      "1-2": 0.9103491512345679,
                      "1-3": 0.7951871141975309,
                      "2-3": 0.9158950617283951
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 86.80555555555556,
                      "2": 25.694444444444443,
                      "3": 17.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6110906444923724,
                    "confusion": [
                      [
                        133,
                        10,
                        1,
                        0
                      ],
                      [
                        14,
                        126,
                        1,
                        3
                      ],
                      [
                        50,
                        58,
                        32,
                        4
                      ],
                      [
                        51,
                        70,
                        0,
                        23
                      ]
                    ],
                    "correct": 314,
                    "counts": [
                      248,
                      264,
                      34,
                      30
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 38.888888888888886,
                      "cross_errors_saved": -234,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 92.42380401234568,
                      "group_accuracy": 59.375,
                      "group_errors": 234,
                      "hand_auc": 97.33314043209876,
                      "hand_pred_pct": 88.88888888888889,
                      "hand_to_other": 5,
                      "left_hits": 133,
                      "nll_group": 0.9163550804390379,
                      "nll_within": 0.30439700788659557,
                      "other_to_hand": 229,
                      "right_hits": 126,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.87847222222223,
                      "within_blocked": 195,
                      "within_correct": 509,
                      "within_errors_saved": -28
                    },
                    "macro_f1_pct": 48.00342163211662,
                    "minimum_count_errors": 224,
                    "nll": 1.2207520883256333,
                    "pairwise_auc": {
                      "0-1": 0.9733314043209876,
                      "0-2": 0.9290605709876543,
                      "0-3": 0.8590374228395061,
                      "1-2": 0.9271797839506173,
                      "1-3": 0.7876639660493827,
                      "2-3": 0.9242380401234568
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 87.5,
                      "2": 22.22222222222222,
                      "3": 15.972222222222221
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5777423791471095,
                    "confusion": [
                      [
                        136,
                        3,
                        2,
                        3
                      ],
                      [
                        17,
                        118,
                        3,
                        6
                      ],
                      [
                        61,
                        35,
                        42,
                        6
                      ],
                      [
                        65,
                        47,
                        2,
                        30
                      ]
                    ],
                    "correct": 326,
                    "counts": [
                      279,
                      203,
                      49,
                      45
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.68055555555556,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 92.03317901234568,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 97.48263888888889,
                      "hand_pred_pct": 83.68055555555556,
                      "hand_to_other": 14,
                      "left_hits": 136,
                      "nll_group": 0.8178564805458788,
                      "nll_within": 0.30854602554062227,
                      "other_to_hand": 208,
                      "right_hits": 118,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 94.75790895061728,
                      "within_blocked": 177,
                      "within_correct": 503,
                      "within_errors_saved": -28
                    },
                    "macro_f1_pct": 51.89586891463569,
                    "minimum_count_errors": 194,
                    "nll": 1.126402506086501,
                    "pairwise_auc": {
                      "0-1": 0.9748263888888888,
                      "0-2": 0.9251543209876543,
                      "0-3": 0.8582175925925926,
                      "1-2": 0.9162326388888888,
                      "1-3": 0.8150077160493827,
                      "2-3": 0.9203317901234568
                    },
                    "recall_pct": {
                      "0": 94.44444444444444,
                      "1": 81.94444444444444,
                      "2": 29.166666666666668,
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
                    "brier": 0.6580702351100424,
                    "confusion": [
                      [
                        129,
                        14,
                        0,
                        1
                      ],
                      [
                        25,
                        115,
                        0,
                        4
                      ],
                      [
                        71,
                        59,
                        13,
                        1
                      ],
                      [
                        63,
                        68,
                        0,
                        13
                      ]
                    ],
                    "correct": 270,
                    "counts": [
                      288,
                      256,
                      13,
                      19
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 44.44444444444444,
                      "cross_errors_saved": -266,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 89.74729938271605,
                      "group_accuracy": 53.81944444444444,
                      "group_errors": 266,
                      "hand_auc": 94.09722222222223,
                      "hand_pred_pct": 94.44444444444444,
                      "hand_to_other": 5,
                      "left_hits": 129,
                      "nll_group": 0.8706289998706032,
                      "nll_within": 0.3960963758140943,
                      "other_to_hand": 261,
                      "right_hits": 115,
                      "true_hand_direct": 85.76388888888889,
                      "within_auc": 91.92226080246914,
                      "within_blocked": 215,
                      "within_correct": 485,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 37.43341300544027,
                    "minimum_count_errors": 256,
                    "nll": 1.2667253756846975,
                    "pairwise_auc": {
                      "0-1": 0.9409722222222222,
                      "0-2": 0.9310378086419753,
                      "0-3": 0.8506462191358025,
                      "1-2": 0.8994984567901234,
                      "1-3": 0.7757523148148148,
                      "2-3": 0.8974729938271605
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 79.86111111111111,
                      "2": 9.027777777777779,
                      "3": 9.027777777777779
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5733955916013761,
                    "confusion": [
                      [
                        133,
                        10,
                        1,
                        0
                      ],
                      [
                        13,
                        123,
                        1,
                        7
                      ],
                      [
                        42,
                        54,
                        44,
                        4
                      ],
                      [
                        49,
                        65,
                        1,
                        29
                      ]
                    ],
                    "correct": 329,
                    "counts": [
                      237,
                      252,
                      47,
                      40
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.895833333333336,
                      "cross_errors_saved": -219,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 92.42380401234568,
                      "group_accuracy": 61.979166666666664,
                      "group_errors": 219,
                      "hand_auc": 97.33314043209876,
                      "hand_pred_pct": 84.89583333333333,
                      "hand_to_other": 9,
                      "left_hits": 133,
                      "nll_group": 0.8212709718111311,
                      "nll_within": 0.3043970078865955,
                      "other_to_hand": 210,
                      "right_hits": 123,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.87847222222223,
                      "within_blocked": 180,
                      "within_correct": 509,
                      "within_errors_saved": -28
                    },
                    "macro_f1_pct": 52.383130661711384,
                    "minimum_count_errors": 201,
                    "nll": 1.1256679796977265,
                    "pairwise_auc": {
                      "0-1": 0.9733314043209876,
                      "0-2": 0.9290605709876543,
                      "0-3": 0.8590374228395061,
                      "1-2": 0.9271797839506173,
                      "1-3": 0.7876639660493827,
                      "2-3": 0.9242380401234568
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 85.41666666666667,
                      "2": 30.555555555555557,
                      "3": 20.13888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer5": {
                  "A": {
                    "brier": 0.8201221988436567,
                    "confusion": [
                      [
                        35,
                        8,
                        30,
                        71
                      ],
                      [
                        4,
                        25,
                        39,
                        76
                      ],
                      [
                        4,
                        2,
                        91,
                        47
                      ],
                      [
                        4,
                        4,
                        11,
                        125
                      ]
                    ],
                    "correct": 276,
                    "counts": [
                      47,
                      39,
                      171,
                      319
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.06944444444444,
                      "cross_errors_saved": -230,
                      "feet_tongue_direct": 77.77777777777777,
                      "foot_tongue_auc": 87.38425925925925,
                      "group_accuracy": 60.06944444444444,
                      "group_errors": 230,
                      "hand_auc": 91.2229938271605,
                      "hand_pred_pct": 14.930555555555555,
                      "hand_to_other": 216,
                      "left_hits": 35,
                      "nll_group": 1.7045818103264547,
                      "nll_within": 0.5923398236931843,
                      "other_to_hand": 14,
                      "right_hits": 25,
                      "true_hand_direct": 82.98611111111111,
                      "within_auc": 89.30362654320987,
                      "within_blocked": 187,
                      "within_correct": 463,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 43.93626928865517,
                    "minimum_count_errors": 202,
                    "nll": 2.296921634019639,
                    "pairwise_auc": {
                      "0-1": 0.9122299382716049,
                      "0-2": 0.8907696759259259,
                      "0-3": 0.8697434413580247,
                      "1-2": 0.828125,
                      "1-3": 0.8215181327160493,
                      "2-3": 0.8738425925925926
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 17.36111111111111,
                      "2": 63.19444444444444,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.7588946821974486,
                    "confusion": [
                      [
                        51,
                        7,
                        20,
                        66
                      ],
                      [
                        3,
                        34,
                        34,
                        73
                      ],
                      [
                        4,
                        6,
                        92,
                        42
                      ],
                      [
                        4,
                        4,
                        14,
                        122
                      ]
                    ],
                    "correct": 299,
                    "counts": [
                      62,
                      51,
                      160,
                      303
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.381944444444443,
                      "cross_errors_saved": -211,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 87.72183641975309,
                      "group_accuracy": 63.36805555555556,
                      "group_errors": 211,
                      "hand_auc": 93.3738425925926,
                      "hand_pred_pct": 19.618055555555557,
                      "hand_to_other": 193,
                      "left_hits": 51,
                      "nll_group": 1.4585910951062044,
                      "nll_within": 0.5688629499618538,
                      "other_to_hand": 18,
                      "right_hits": 34,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 90.54783950617283,
                      "within_blocked": 174,
                      "within_correct": 473,
                      "within_errors_saved": -66
                    },
                    "macro_f1_pct": 49.87470088049491,
                    "minimum_count_errors": 175,
                    "nll": 2.027454045068058,
                    "pairwise_auc": {
                      "0-1": 0.9337384259259259,
                      "0-2": 0.888647762345679,
                      "0-3": 0.8679108796296297,
                      "1-2": 0.8461130401234568,
                      "1-3": 0.8440393518518519,
                      "2-3": 0.8772183641975309
                    },
                    "recall_pct": {
                      "0": 35.416666666666664,
                      "1": 23.61111111111111,
                      "2": 63.888888888888886,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.8322720321955619,
                    "confusion": [
                      [
                        33,
                        5,
                        31,
                        75
                      ],
                      [
                        3,
                        23,
                        37,
                        81
                      ],
                      [
                        2,
                        3,
                        95,
                        44
                      ],
                      [
                        3,
                        3,
                        11,
                        127
                      ]
                    ],
                    "correct": 278,
                    "counts": [
                      41,
                      34,
                      174,
                      327
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.979166666666664,
                      "cross_errors_saved": -235,
                      "feet_tongue_direct": 79.16666666666667,
                      "foot_tongue_auc": 86.81037808641975,
                      "group_accuracy": 59.201388888888886,
                      "group_errors": 235,
                      "hand_auc": 91.09278549382717,
                      "hand_pred_pct": 13.020833333333334,
                      "hand_to_other": 224,
                      "left_hits": 33,
                      "nll_group": 1.8159037402306606,
                      "nll_within": 0.6378227620165168,
                      "other_to_hand": 11,
                      "right_hits": 23,
                      "true_hand_direct": 81.94444444444444,
                      "within_auc": 88.95158179012346,
                      "within_blocked": 186,
                      "within_correct": 464,
                      "within_errors_saved": -63
                    },
                    "macro_f1_pct": 43.79865328533177,
                    "minimum_count_errors": 213,
                    "nll": 2.4537265022471773,
                    "pairwise_auc": {
                      "0-1": 0.9109278549382716,
                      "0-2": 0.8936149691358025,
                      "0-3": 0.8693576388888888,
                      "1-2": 0.8342496141975309,
                      "1-3": 0.8089313271604939,
                      "2-3": 0.8681037808641975
                    },
                    "recall_pct": {
                      "0": 22.916666666666668,
                      "1": 15.972222222222221,
                      "2": 65.97222222222223,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.850312442808755,
                    "confusion": [
                      [
                        32,
                        9,
                        39,
                        64
                      ],
                      [
                        5,
                        23,
                        47,
                        69
                      ],
                      [
                        4,
                        4,
                        92,
                        44
                      ],
                      [
                        7,
                        4,
                        20,
                        113
                      ]
                    ],
                    "correct": 260,
                    "counts": [
                      48,
                      40,
                      198,
                      290
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.72222222222222,
                      "cross_errors_saved": -238,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 82.55208333333333,
                      "group_accuracy": 58.68055555555556,
                      "group_errors": 238,
                      "hand_auc": 86.61265432098766,
                      "hand_pred_pct": 15.277777777777779,
                      "hand_to_other": 219,
                      "left_hits": 32,
                      "nll_group": 1.6128175313902762,
                      "nll_within": 0.6408349028650868,
                      "other_to_hand": 19,
                      "right_hits": 23,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 84.5823688271605,
                      "within_blocked": 186,
                      "within_correct": 446,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 41.05205891071765,
                    "minimum_count_errors": 200,
                    "nll": 2.253652434255363,
                    "pairwise_auc": {
                      "0-1": 0.8661265432098766,
                      "0-2": 0.8848861882716049,
                      "0-3": 0.8419174382716049,
                      "1-2": 0.8338155864197531,
                      "1-3": 0.8037229938271605,
                      "2-3": 0.8255208333333334
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 15.972222222222221,
                      "2": 63.888888888888886,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.7839233795146476,
                    "confusion": [
                      [
                        43,
                        6,
                        24,
                        71
                      ],
                      [
                        3,
                        32,
                        35,
                        74
                      ],
                      [
                        3,
                        4,
                        94,
                        43
                      ],
                      [
                        3,
                        4,
                        15,
                        122
                      ]
                    ],
                    "correct": 291,
                    "counts": [
                      52,
                      46,
                      168,
                      310
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.986111111111114,
                      "cross_errors_saved": -218,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 87.72183641975309,
                      "group_accuracy": 62.15277777777778,
                      "group_errors": 218,
                      "hand_auc": 93.3738425925926,
                      "hand_pred_pct": 17.01388888888889,
                      "hand_to_other": 204,
                      "left_hits": 43,
                      "nll_group": 1.5741516498683934,
                      "nll_within": 0.5688629499618538,
                      "other_to_hand": 14,
                      "right_hits": 32,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 90.54783950617283,
                      "within_blocked": 182,
                      "within_correct": 473,
                      "within_errors_saved": -67
                    },
                    "macro_f1_pct": 47.89066629880117,
                    "minimum_count_errors": 190,
                    "nll": 2.143014599830247,
                    "pairwise_auc": {
                      "0-1": 0.9337384259259259,
                      "0-2": 0.888647762345679,
                      "0-3": 0.8679108796296297,
                      "1-2": 0.8461130401234568,
                      "1-3": 0.8440393518518519,
                      "2-3": 0.8772183641975309
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 22.22222222222222,
                      "2": 65.27777777777777,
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
                "seed15-outer6": {
                  "A": {
                    "brier": 0.3867638844906469,
                    "confusion": [
                      [
                        121,
                        6,
                        11,
                        6
                      ],
                      [
                        11,
                        113,
                        7,
                        13
                      ],
                      [
                        29,
                        12,
                        97,
                        6
                      ],
                      [
                        26,
                        21,
                        6,
                        91
                      ]
                    ],
                    "correct": 422,
                    "counts": [
                      187,
                      152,
                      121,
                      116
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.854166666666666,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 96.77854938271605,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 97.52604166666667,
                      "hand_pred_pct": 58.854166666666664,
                      "hand_to_other": 37,
                      "left_hits": 121,
                      "nll_group": 0.4897437423854086,
                      "nll_within": 0.22404576572927734,
                      "other_to_hand": 88,
                      "right_hits": 113,
                      "true_hand_direct": 92.01388888888889,
                      "within_auc": 97.15229552469135,
                      "within_blocked": 102,
                      "within_correct": 524,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 73.167670249626,
                    "minimum_count_errors": 51,
                    "nll": 0.7137895081146859,
                    "pairwise_auc": {
                      "0-1": 0.9752604166666666,
                      "0-2": 0.9089988425925926,
                      "0-3": 0.9445891203703703,
                      "1-2": 0.9480131172839507,
                      "1-3": 0.9182098765432098,
                      "2-3": 0.9677854938271605
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 78.47222222222223,
                      "2": 67.36111111111111,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.3788537393164404,
                    "confusion": [
                      [
                        125,
                        4,
                        11,
                        4
                      ],
                      [
                        8,
                        116,
                        12,
                        8
                      ],
                      [
                        32,
                        12,
                        97,
                        3
                      ],
                      [
                        23,
                        30,
                        7,
                        84
                      ]
                    ],
                    "correct": 422,
                    "counts": [
                      188,
                      162,
                      127,
                      99
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.76388888888889,
                      "cross_errors_saved": -132,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 97.0871913580247,
                      "group_accuracy": 77.08333333333333,
                      "group_errors": 132,
                      "hand_auc": 98.0516975308642,
                      "hand_pred_pct": 60.763888888888886,
                      "hand_to_other": 35,
                      "left_hits": 125,
                      "nll_group": 0.4768942603399522,
                      "nll_within": 0.21074283818342615,
                      "other_to_hand": 97,
                      "right_hits": 116,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 97.56944444444444,
                      "within_blocked": 108,
                      "within_correct": 530,
                      "within_errors_saved": -22
                    },
                    "macro_f1_pct": 72.96017915490597,
                    "minimum_count_errors": 62,
                    "nll": 0.6876370985233784,
                    "pairwise_auc": {
                      "0-1": 0.980516975308642,
                      "0-2": 0.9225983796296297,
                      "0-3": 0.9533179012345679,
                      "1-2": 0.94921875,
                      "1-3": 0.9291087962962963,
                      "2-3": 0.9708719135802469
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 80.55555555555556,
                      "2": 67.36111111111111,
                      "3": 58.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.4029103958006137,
                    "confusion": [
                      [
                        123,
                        8,
                        11,
                        2
                      ],
                      [
                        15,
                        103,
                        14,
                        12
                      ],
                      [
                        41,
                        5,
                        93,
                        5
                      ],
                      [
                        29,
                        14,
                        8,
                        93
                      ]
                    ],
                    "correct": 412,
                    "counts": [
                      208,
                      130,
                      126,
                      112
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.680555555555555,
                      "cross_errors_saved": -128,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 96.73514660493827,
                      "group_accuracy": 77.77777777777777,
                      "group_errors": 128,
                      "hand_auc": 97.18846450617283,
                      "hand_pred_pct": 58.68055555555556,
                      "hand_to_other": 39,
                      "left_hits": 123,
                      "nll_group": 0.49566744169888644,
                      "nll_within": 0.23749777993436755,
                      "other_to_hand": 89,
                      "right_hits": 103,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 96.96180555555556,
                      "within_blocked": 107,
                      "within_correct": 519,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 71.65349606926934,
                    "minimum_count_errors": 64,
                    "nll": 0.733165221633254,
                    "pairwise_auc": {
                      "0-1": 0.9718846450617284,
                      "0-2": 0.9042245370370371,
                      "0-3": 0.9530285493827161,
                      "1-2": 0.9513888888888888,
                      "1-3": 0.9210551697530864,
                      "2-3": 0.9673514660493827
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 71.52777777777777,
                      "2": 64.58333333333333,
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
                    "brier": 0.4608331151186999,
                    "confusion": [
                      [
                        120,
                        12,
                        6,
                        6
                      ],
                      [
                        18,
                        114,
                        3,
                        9
                      ],
                      [
                        43,
                        22,
                        74,
                        5
                      ],
                      [
                        26,
                        31,
                        3,
                        84
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      207,
                      179,
                      86,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.01388888888889,
                      "cross_errors_saved": -146,
                      "feet_tongue_direct": 87.5,
                      "foot_tongue_auc": 94.70003858024691,
                      "group_accuracy": 74.65277777777777,
                      "group_errors": 146,
                      "hand_auc": 94.3528163580247,
                      "hand_pred_pct": 67.01388888888889,
                      "hand_to_other": 24,
                      "left_hits": 120,
                      "nll_group": 0.5392472953115744,
                      "nll_within": 0.32030344085414014,
                      "other_to_hand": 122,
                      "right_hits": 114,
                      "true_hand_direct": 87.84722222222223,
                      "within_auc": 94.5264274691358,
                      "within_blocked": 113,
                      "within_correct": 505,
                      "within_errors_saved": -38
                    },
                    "macro_f1_pct": 67.76351631025337,
                    "minimum_count_errors": 98,
                    "nll": 0.8595507361657145,
                    "pairwise_auc": {
                      "0-1": 0.9435281635802469,
                      "0-2": 0.8993055555555556,
                      "0-3": 0.9288194444444444,
                      "1-2": 0.9375,
                      "1-3": 0.9037905092592593,
                      "2-3": 0.9470003858024691
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 79.16666666666667,
                      "2": 51.388888888888886,
                      "3": 58.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.3711046209504365,
                    "confusion": [
                      [
                        124,
                        3,
                        12,
                        5
                      ],
                      [
                        7,
                        113,
                        15,
                        9
                      ],
                      [
                        28,
                        11,
                        101,
                        4
                      ],
                      [
                        21,
                        27,
                        8,
                        88
                      ]
                    ],
                    "correct": 426,
                    "counts": [
                      180,
                      154,
                      136,
                      106
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.986111111111111,
                      "cross_errors_saved": -128,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 97.0871913580247,
                      "group_accuracy": 77.77777777777777,
                      "group_errors": 128,
                      "hand_auc": 98.0516975308642,
                      "hand_pred_pct": 57.986111111111114,
                      "hand_to_other": 41,
                      "left_hits": 124,
                      "nll_group": 0.4626924515272055,
                      "nll_within": 0.21074283818342615,
                      "other_to_hand": 87,
                      "right_hits": 113,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 97.56944444444444,
                      "within_blocked": 104,
                      "within_correct": 530,
                      "within_errors_saved": -22
                    },
                    "macro_f1_pct": 73.73124829847424,
                    "minimum_count_errors": 46,
                    "nll": 0.6734352897106316,
                    "pairwise_auc": {
                      "0-1": 0.980516975308642,
                      "0-2": 0.9225983796296297,
                      "0-3": 0.9533179012345679,
                      "1-2": 0.94921875,
                      "1-3": 0.9291087962962963,
                      "2-3": 0.9708719135802469
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 78.47222222222223,
                      "2": 70.13888888888889,
                      "3": 61.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer7": {
                  "A": {
                    "brier": 0.398447220300854,
                    "confusion": [
                      [
                        92,
                        4,
                        16,
                        32
                      ],
                      [
                        1,
                        110,
                        14,
                        19
                      ],
                      [
                        14,
                        24,
                        85,
                        21
                      ],
                      [
                        0,
                        7,
                        17,
                        120
                      ]
                    ],
                    "correct": 407,
                    "counts": [
                      107,
                      145,
                      132,
                      192
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.25,
                      "cross_errors_saved": -126,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 91.21817129629629,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_auc": 98.16261574074075,
                      "hand_pred_pct": 43.75,
                      "hand_to_other": 81,
                      "left_hits": 92,
                      "nll_group": 0.4742570391807356,
                      "nll_within": 0.30883961203820615,
                      "other_to_hand": 45,
                      "right_hits": 110,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 94.69039351851852,
                      "within_blocked": 100,
                      "within_correct": 507,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 70.61352867738428,
                    "minimum_count_errors": 49,
                    "nll": 0.7830966512189418,
                    "pairwise_auc": {
                      "0-1": 0.9816261574074074,
                      "0-2": 0.9186921296296297,
                      "0-3": 0.9713059413580247,
                      "1-2": 0.9222608024691358,
                      "1-3": 0.9604552469135802,
                      "2-3": 0.9121817129629629
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 76.38888888888889,
                      "2": 59.02777777777778,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.41594986126327577,
                    "confusion": [
                      [
                        92,
                        7,
                        10,
                        35
                      ],
                      [
                        0,
                        108,
                        12,
                        24
                      ],
                      [
                        14,
                        22,
                        79,
                        29
                      ],
                      [
                        0,
                        4,
                        14,
                        126
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      106,
                      141,
                      115,
                      214
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.118055555555555,
                      "cross_errors_saved": -121,
                      "feet_tongue_direct": 81.25,
                      "foot_tongue_auc": 92.56847993827161,
                      "group_accuracy": 78.99305555555556,
                      "group_errors": 121,
                      "hand_auc": 98.77507716049382,
                      "hand_pred_pct": 42.88194444444444,
                      "hand_to_other": 81,
                      "left_hits": 92,
                      "nll_group": 0.5106771048746529,
                      "nll_within": 0.3102055594251809,
                      "other_to_hand": 40,
                      "right_hits": 108,
                      "true_hand_direct": 94.79166666666667,
                      "within_auc": 95.67177854938272,
                      "within_blocked": 102,
                      "within_correct": 507,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 70.19609903514637,
                    "minimum_count_errors": 70,
                    "nll": 0.8208826642998338,
                    "pairwise_auc": {
                      "0-1": 0.9877507716049383,
                      "0-2": 0.9140625,
                      "0-3": 0.9724633487654321,
                      "1-2": 0.9211516203703703,
                      "1-3": 0.9724633487654321,
                      "2-3": 0.9256847993827161
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 75.0,
                      "2": 54.861111111111114,
                      "3": 87.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.39399088373836766,
                    "confusion": [
                      [
                        91,
                        7,
                        13,
                        33
                      ],
                      [
                        1,
                        109,
                        8,
                        26
                      ],
                      [
                        12,
                        23,
                        83,
                        26
                      ],
                      [
                        0,
                        4,
                        9,
                        131
                      ]
                    ],
                    "correct": 414,
                    "counts": [
                      104,
                      143,
                      113,
                      216
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.118055555555555,
                      "cross_errors_saved": -119,
                      "feet_tongue_direct": 83.68055555555556,
                      "foot_tongue_auc": 93.97665895061728,
                      "group_accuracy": 79.34027777777777,
                      "group_errors": 119,
                      "hand_auc": 98.11439043209876,
                      "hand_pred_pct": 42.88194444444444,
                      "hand_to_other": 80,
                      "left_hits": 91,
                      "nll_group": 0.4699803600295309,
                      "nll_within": 0.31010397082857555,
                      "other_to_hand": 39,
                      "right_hits": 109,
                      "true_hand_direct": 93.05555555555556,
                      "within_auc": 96.04552469135803,
                      "within_blocked": 95,
                      "within_correct": 509,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 71.67862559849935,
                    "minimum_count_errors": 72,
                    "nll": 0.7800843308581066,
                    "pairwise_auc": {
                      "0-1": 0.9811439043209876,
                      "0-2": 0.9296875,
                      "0-3": 0.9728973765432098,
                      "1-2": 0.9357156635802469,
                      "1-3": 0.9735243055555556,
                      "2-3": 0.9397665895061729
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 75.69444444444444,
                      "2": 57.638888888888886,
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
                    "brier": 0.41986270016317817,
                    "confusion": [
                      [
                        84,
                        16,
                        17,
                        27
                      ],
                      [
                        0,
                        124,
                        8,
                        12
                      ],
                      [
                        3,
                        39,
                        75,
                        27
                      ],
                      [
                        0,
                        14,
                        14,
                        116
                      ]
                    ],
                    "correct": 399,
                    "counts": [
                      87,
                      193,
                      114,
                      182
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -120,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 91.43036265432099,
                      "group_accuracy": 79.16666666666667,
                      "group_errors": 120,
                      "hand_auc": 97.4440586419753,
                      "hand_pred_pct": 48.611111111111114,
                      "hand_to_other": 64,
                      "left_hits": 84,
                      "nll_group": 0.4268037045450325,
                      "nll_within": 0.3642461780988785,
                      "other_to_hand": 56,
                      "right_hits": 124,
                      "true_hand_direct": 88.54166666666667,
                      "within_auc": 94.43721064814815,
                      "within_blocked": 94,
                      "within_correct": 493,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 68.90573905845284,
                    "minimum_count_errors": 87,
                    "nll": 0.791049882643911,
                    "pairwise_auc": {
                      "0-1": 0.9744405864197531,
                      "0-2": 0.9341724537037037,
                      "0-3": 0.9735243055555556,
                      "1-2": 0.9256365740740741,
                      "1-3": 0.9580439814814815,
                      "2-3": 0.9143036265432098
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 86.11111111111111,
                      "2": 52.083333333333336,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.4118969793607894,
                    "confusion": [
                      [
                        93,
                        7,
                        10,
                        34
                      ],
                      [
                        0,
                        109,
                        11,
                        24
                      ],
                      [
                        14,
                        24,
                        77,
                        29
                      ],
                      [
                        0,
                        4,
                        14,
                        126
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      107,
                      144,
                      112,
                      213
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.423611111111111,
                      "cross_errors_saved": -121,
                      "feet_tongue_direct": 81.25,
                      "foot_tongue_auc": 92.56847993827161,
                      "group_accuracy": 78.99305555555556,
                      "group_errors": 121,
                      "hand_auc": 98.77507716049382,
                      "hand_pred_pct": 43.576388888888886,
                      "hand_to_other": 79,
                      "left_hits": 93,
                      "nll_group": 0.5043072674784707,
                      "nll_within": 0.31020555942518097,
                      "other_to_hand": 42,
                      "right_hits": 109,
                      "true_hand_direct": 94.79166666666667,
                      "within_auc": 95.67177854938272,
                      "within_blocked": 102,
                      "within_correct": 507,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 70.13562884898316,
                    "minimum_count_errors": 69,
                    "nll": 0.8145128269036516,
                    "pairwise_auc": {
                      "0-1": 0.9877507716049383,
                      "0-2": 0.9140625,
                      "0-3": 0.9724633487654321,
                      "1-2": 0.9211516203703703,
                      "1-3": 0.9724633487654321,
                      "2-3": 0.9256847993827161
                    },
                    "recall_pct": {
                      "0": 64.58333333333333,
                      "1": 75.69444444444444,
                      "2": 53.47222222222222,
                      "3": 87.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer8": {
                  "A": {
                    "brier": 0.49296209498564875,
                    "confusion": [
                      [
                        97,
                        41,
                        5,
                        1
                      ],
                      [
                        4,
                        98,
                        23,
                        19
                      ],
                      [
                        7,
                        31,
                        82,
                        24
                      ],
                      [
                        6,
                        5,
                        14,
                        119
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      114,
                      175,
                      124,
                      163
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 91.9801311728395,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_auc": 91.10725308641975,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 48,
                      "left_hits": 97,
                      "nll_group": 0.5871565223102111,
                      "nll_within": 0.5638377671645783,
                      "other_to_hand": 49,
                      "right_hits": 98,
                      "true_hand_direct": 79.86111111111111,
                      "within_auc": 91.54369212962963,
                      "within_blocked": 73,
                      "within_correct": 469,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 68.83856613434448,
                    "minimum_count_errors": 50,
                    "nll": 1.1509942894747893,
                    "pairwise_auc": {
                      "0-1": 0.9110725308641975,
                      "0-2": 0.9731867283950617,
                      "0-3": 0.9945987654320988,
                      "1-2": 0.8342496141975309,
                      "1-3": 0.9480131172839507,
                      "2-3": 0.9198013117283951
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 68.05555555555556,
                      "2": 56.94444444444444,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5614380557582124,
                    "confusion": [
                      [
                        80,
                        58,
                        5,
                        1
                      ],
                      [
                        3,
                        104,
                        24,
                        13
                      ],
                      [
                        8,
                        34,
                        91,
                        11
                      ],
                      [
                        9,
                        12,
                        23,
                        100
                      ]
                    ],
                    "correct": 375,
                    "counts": [
                      100,
                      208,
                      143,
                      125
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.4722222222222223,
                      "cross_errors_saved": -106,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 92.09587191358025,
                      "group_accuracy": 81.59722222222223,
                      "group_errors": 106,
                      "hand_auc": 89.15895061728395,
                      "hand_pred_pct": 53.47222222222222,
                      "hand_to_other": 43,
                      "left_hits": 80,
                      "nll_group": 0.6427101971792527,
                      "nll_within": 0.722972722574841,
                      "other_to_hand": 63,
                      "right_hits": 104,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 90.6274112654321,
                      "within_blocked": 82,
                      "within_correct": 457,
                      "within_errors_saved": -95
                    },
                    "macro_f1_pct": 65.607189027059,
                    "minimum_count_errors": 64,
                    "nll": 1.3656829197540938,
                    "pairwise_auc": {
                      "0-1": 0.8915895061728395,
                      "0-2": 0.9680266203703703,
                      "0-3": 0.9922839506172839,
                      "1-2": 0.8326581790123457,
                      "1-3": 0.9313271604938271,
                      "2-3": 0.9209587191358025
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 72.22222222222223,
                      "2": 63.19444444444444,
                      "3": 69.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5300787668857644,
                    "confusion": [
                      [
                        94,
                        43,
                        6,
                        1
                      ],
                      [
                        7,
                        91,
                        32,
                        14
                      ],
                      [
                        13,
                        25,
                        94,
                        12
                      ],
                      [
                        9,
                        4,
                        27,
                        104
                      ]
                    ],
                    "correct": 383,
                    "counts": [
                      123,
                      163,
                      159,
                      131
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 81.25,
                      "foot_tongue_auc": 90.4176311728395,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_auc": 86.78144290123457,
                      "hand_pred_pct": 49.65277777777778,
                      "hand_to_other": 53,
                      "left_hits": 94,
                      "nll_group": 0.6123853474232848,
                      "nll_within": 0.6933232953705072,
                      "other_to_hand": 51,
                      "right_hits": 91,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 88.59953703703704,
                      "within_blocked": 71,
                      "within_correct": 454,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 66.84448522442553,
                    "minimum_count_errors": 34,
                    "nll": 1.3057086427937918,
                    "pairwise_auc": {
                      "0-1": 0.8678144290123457,
                      "0-2": 0.9519193672839507,
                      "0-3": 0.9908854166666666,
                      "1-2": 0.8244116512345679,
                      "1-3": 0.9379340277777778,
                      "2-3": 0.9041763117283951
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 63.19444444444444,
                      "2": 65.27777777777777,
                      "3": 72.22222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.468931649166548,
                    "confusion": [
                      [
                        97,
                        37,
                        8,
                        2
                      ],
                      [
                        2,
                        83,
                        43,
                        16
                      ],
                      [
                        9,
                        20,
                        86,
                        29
                      ],
                      [
                        2,
                        1,
                        16,
                        125
                      ]
                    ],
                    "correct": 391,
                    "counts": [
                      110,
                      141,
                      153,
                      172
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.423611111111111,
                      "cross_errors_saved": -101,
                      "feet_tongue_direct": 80.55555555555556,
                      "foot_tongue_auc": 91.24710648148148,
                      "group_accuracy": 82.46527777777777,
                      "group_errors": 101,
                      "hand_auc": 93.40277777777777,
                      "hand_pred_pct": 43.576388888888886,
                      "hand_to_other": 69,
                      "left_hits": 97,
                      "nll_group": 0.6436776537940522,
                      "nll_within": 0.45878272783825913,
                      "other_to_hand": 32,
                      "right_hits": 83,
                      "true_hand_direct": 82.63888888888889,
                      "within_auc": 92.32494212962963,
                      "within_blocked": 79,
                      "within_correct": 470,
                      "within_errors_saved": -84
                    },
                    "macro_f1_pct": 67.91248718852101,
                    "minimum_count_errors": 37,
                    "nll": 1.1024603816323113,
                    "pairwise_auc": {
                      "0-1": 0.9340277777777778,
                      "0-2": 0.9654706790123457,
                      "0-3": 0.9976851851851852,
                      "1-2": 0.8209876543209876,
                      "1-3": 0.9560185185185185,
                      "2-3": 0.9124710648148148
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 57.638888888888886,
                      "2": 59.72222222222222,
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
                    "brier": 0.5578061188243816,
                    "confusion": [
                      [
                        80,
                        58,
                        5,
                        1
                      ],
                      [
                        3,
                        101,
                        25,
                        15
                      ],
                      [
                        8,
                        34,
                        91,
                        11
                      ],
                      [
                        9,
                        10,
                        23,
                        102
                      ]
                    ],
                    "correct": 374,
                    "counts": [
                      100,
                      203,
                      144,
                      129
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "cross_errors_saved": -107,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 92.09587191358025,
                      "group_accuracy": 81.42361111111111,
                      "group_errors": 107,
                      "hand_auc": 89.15895061728395,
                      "hand_pred_pct": 52.604166666666664,
                      "hand_to_other": 46,
                      "left_hits": 80,
                      "nll_group": 0.636196302283778,
                      "nll_within": 0.722972722574841,
                      "other_to_hand": 61,
                      "right_hits": 101,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 90.6274112654321,
                      "within_blocked": 83,
                      "within_correct": 457,
                      "within_errors_saved": -95
                    },
                    "macro_f1_pct": 65.42668653641807,
                    "minimum_count_errors": 59,
                    "nll": 1.3591690248586188,
                    "pairwise_auc": {
                      "0-1": 0.8915895061728395,
                      "0-2": 0.9680266203703703,
                      "0-3": 0.9922839506172839,
                      "1-2": 0.8326581790123457,
                      "1-3": 0.9313271604938271,
                      "2-3": 0.9209587191358025
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 70.13888888888889,
                      "2": 63.19444444444444,
                      "3": 70.83333333333333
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
                "G-A": false,
                "G-B": false,
                "G-M4": true,
                "G-S": true
              },
              "interpretation": {
                "cross_guard": false,
                "directional_comparisons": {
                  "A-M4": {
                    "excess": {
                      "hand_to_other": 57,
                      "other_to_hand": -183
                    },
                    "net": -126,
                    "pp": {
                      "hand_to_other": 1.099537037037037,
                      "other_to_hand": -3.5300925925925926
                    },
                    "within_limits": false
                  },
                  "A-S": {
                    "excess": {
                      "hand_to_other": 11,
                      "other_to_hand": -101
                    },
                    "net": -90,
                    "pp": {
                      "hand_to_other": 0.21219135802469136,
                      "other_to_hand": -1.9483024691358024
                    },
                    "within_limits": true
                  },
                  "B-M4": {
                    "excess": {
                      "hand_to_other": -132,
                      "other_to_hand": 103
                    },
                    "net": -29,
                    "pp": {
                      "hand_to_other": -2.5462962962962963,
                      "other_to_hand": 1.9868827160493827
                    },
                    "within_limits": false
                  },
                  "B-S": {
                    "excess": {
                      "hand_to_other": -178,
                      "other_to_hand": 185
                    },
                    "net": 7,
                    "pp": {
                      "hand_to_other": -3.433641975308642,
                      "other_to_hand": 3.568672839506173
                    },
                    "within_limits": false
                  },
                  "G-A": {
                    "excess": {
                      "hand_to_other": 63,
                      "other_to_hand": 8
                    },
                    "net": 71,
                    "pp": {
                      "hand_to_other": 1.2152777777777777,
                      "other_to_hand": 0.15432098765432098
                    },
                    "within_limits": false
                  },
                  "G-B": {
                    "excess": {
                      "hand_to_other": 252,
                      "other_to_hand": -278
                    },
                    "net": -26,
                    "pp": {
                      "hand_to_other": 4.861111111111111,
                      "other_to_hand": -5.362654320987654
                    },
                    "within_limits": false
                  },
                  "G-M4": {
                    "excess": {
                      "hand_to_other": 120,
                      "other_to_hand": -175
                    },
                    "net": -55,
                    "pp": {
                      "hand_to_other": 2.314814814814815,
                      "other_to_hand": -3.3757716049382718
                    },
                    "within_limits": false
                  },
                  "G-S": {
                    "excess": {
                      "hand_to_other": 74,
                      "other_to_hand": -93
                    },
                    "net": -19,
                    "pp": {
                      "hand_to_other": 1.4274691358024691,
                      "other_to_hand": -1.7939814814814814
                    },
                    "within_limits": false
                  },
                  "S-M4": {
                    "excess": {
                      "hand_to_other": 46,
                      "other_to_hand": -82
                    },
                    "net": -36,
                    "pp": {
                      "hand_to_other": 0.8873456790123457,
                      "other_to_hand": -1.5817901234567902
                    },
                    "within_limits": true
                  }
                },
                "expansion_reviewable": false,
                "hand_error_reduction_vs_S_pp": -1.4274691358024691,
                "hand_errors_saved_vs_S_by_seed": [
                  -22,
                  -52
                ],
                "hand_hits_delta_vs_S": -62,
                "repair_checks": {
                  "S_repeats_hand_cost": false,
                  "both_seeds_reduce": false,
                  "hand_hits_not_lower": false,
                  "pooled_reduction": false,
                  "retained_within_auc": true
                },
                "repair_supported": false,
                "specific_support": false,
                "versus_A": false,
                "versus_B": false,
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "A": 1345,
                "G": 1345,
                "M4": 1333,
                "S": 1345
              },
              "secondary_differences": {
                "abs_hand_bias_pp_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3888888888888888,
                    "1": 1.0416666666666667,
                    "2": 6.597222222222222,
                    "3": -0.4340277777777778,
                    "4": -10.76388888888889,
                    "5": 1.2152777777777777,
                    "6": -7.291666666666667,
                    "7": 0.4340277777777778,
                    "8": -5.034722222222222
                  },
                  "by_seed": {
                    "14": -0.4243827160493827,
                    "15": -2.4305555555555554
                  },
                  "mean": -1.4274691358024691
                },
                "abs_hand_bias_pp_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.9965277777777777,
                    "1": 2.170138888888889,
                    "2": -1.6493055555555556,
                    "3": -3.3854166666666665,
                    "4": -3.3854166666666665,
                    "5": 1.7361111111111112,
                    "6": 0.08680555555555555,
                    "7": 0.0,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "14": -2.1412037037037037,
                    "15": 0.44367283950617287
                  },
                  "mean": -0.8487654320987654
                },
                "abs_hand_bias_pp_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9097222222222223,
                    "1": -12.586805555555555,
                    "2": 4.513888888888889,
                    "3": 7.8125,
                    "4": -5.555555555555555,
                    "5": -2.517361111111111,
                    "6": -3.5590277777777777,
                    "7": -0.5208333333333334,
                    "8": -3.4722222222222223
                  },
                  "by_seed": {
                    "14": -0.7908950617283951,
                    "15": -2.314814814814815
                  },
                  "mean": -1.552854938271605
                },
                "abs_hand_bias_pp_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.4756944444444444,
                    "1": -11.458333333333334,
                    "2": -3.732638888888889,
                    "3": 4.861111111111111,
                    "4": 1.8229166666666667,
                    "5": -1.9965277777777777,
                    "6": 3.8194444444444446,
                    "7": -0.9548611111111112,
                    "8": 0.3472222222222222
                  },
                  "by_seed": {
                    "14": -2.507716049382716,
                    "15": 0.5594135802469136
                  },
                  "mean": -0.9741512345679012
                },
                "abs_hand_bias_pp_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.4340277777777778,
                    "2": 1.2152777777777777,
                    "3": -0.78125,
                    "4": 0.3472222222222222,
                    "5": 1.2152777777777777,
                    "6": 1.9965277777777777,
                    "7": -0.9548611111111112,
                    "8": 0.4340277777777778
                  },
                  "by_seed": {
                    "14": 0.5401234567901234,
                    "15": 0.3279320987654321
                  },
                  "mean": 0.4340277777777778
                },
                "abs_hand_bias_pp_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": 14.0625,
                    "2": 3.298611111111111,
                    "3": -9.027777777777779,
                    "4": -4.861111111111111,
                    "5": 4.947916666666667,
                    "6": -1.7361111111111112,
                    "7": 0.0,
                    "8": -1.1284722222222223
                  },
                  "by_seed": {
                    "14": 0.9066358024691358,
                    "15": 0.21219135802469136
                  },
                  "mean": 0.5594135802469136
                },
                "abs_hand_bias_pp_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3888888888888888,
                    "1": 1.4756944444444444,
                    "2": 7.8125,
                    "3": -1.2152777777777777,
                    "4": -10.416666666666666,
                    "5": 2.4305555555555554,
                    "6": -5.295138888888889,
                    "7": -0.5208333333333334,
                    "8": -4.600694444444445
                  },
                  "by_seed": {
                    "14": 0.11574074074074074,
                    "15": -2.1026234567901234
                  },
                  "mean": -0.9934413580246914
                },
                "abs_hand_bias_pp_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.9965277777777777,
                    "1": 2.6041666666666665,
                    "2": -0.4340277777777778,
                    "3": -4.166666666666667,
                    "4": -3.0381944444444446,
                    "5": 2.951388888888889,
                    "6": 2.0833333333333335,
                    "7": -0.9548611111111112,
                    "8": -0.78125
                  },
                  "by_seed": {
                    "14": -1.6010802469135803,
                    "15": 0.7716049382716049
                  },
                  "mean": -0.41473765432098764
                },
                "abs_hand_bias_pp_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.3854166666666665,
                    "1": -1.1284722222222223,
                    "2": 8.246527777777779,
                    "3": 2.951388888888889,
                    "4": -7.378472222222222,
                    "5": -0.5208333333333334,
                    "6": -7.378472222222222,
                    "7": 0.4340277777777778,
                    "8": -3.8194444444444446
                  },
                  "by_seed": {
                    "14": 1.716820987654321,
                    "15": -2.8742283950617282
                  },
                  "mean": -0.5787037037037037
                },
                "cross_errors_saved_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0,
                    "1": 6.0,
                    "2": -26.0,
                    "3": 9.5,
                    "4": 45.0,
                    "5": 4.0,
                    "6": 22.0,
                    "7": -2.5,
                    "8": 4.0
                  },
                  "by_seed": {
                    "14": 7.555555555555555,
                    "15": 6.444444444444445
                  },
                  "mean": 7.0
                },
                "cross_errors_saved_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 22.5,
                    "1": 4.5,
                    "2": 9.5,
                    "3": 8.5,
                    "4": 7.5,
                    "5": -12.0,
                    "6": 3.5,
                    "7": -4.0,
                    "8": 5.0
                  },
                  "by_seed": {
                    "14": 5.888888888888889,
                    "15": 4.111111111111111
                  },
                  "mean": 5.0
                },
                "cross_errors_saved_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -17.0,
                    "1": -1.5,
                    "2": -28.0,
                    "3": -2.0,
                    "4": 31.0,
                    "5": 21.5,
                    "6": 10.5,
                    "7": 2.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "14": 2.3333333333333335,
                    "15": 0.8888888888888888
                  },
                  "mean": 1.6111111111111112
                },
                "cross_errors_saved_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.5,
                    "1": -3.0,
                    "2": 7.5,
                    "3": -3.0,
                    "4": -6.5,
                    "5": 5.5,
                    "6": -8.0,
                    "7": 0.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "14": 0.6666666666666666,
                    "15": -1.4444444444444444
                  },
                  "mean": -0.3888888888888889
                },
                "cross_errors_saved_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -28.0,
                    "1": -8.5,
                    "2": -5.0,
                    "3": 6.5,
                    "4": -3.0,
                    "5": -1.0,
                    "6": -8.5,
                    "7": 14.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "14": -3.111111111111111,
                    "15": -4.777777777777778
                  },
                  "mean": -3.9444444444444446
                },
                "cross_errors_saved_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": -10.0,
                    "1": -1.0,
                    "2": -3.0,
                    "3": 18.0,
                    "4": 11.0,
                    "5": -18.5,
                    "6": 3.0,
                    "7": 10.0,
                    "8": 3.5
                  },
                  "by_seed": {
                    "14": 2.111111111111111,
                    "15": 0.7777777777777778
                  },
                  "mean": 1.4444444444444444
                },
                "cross_errors_saved_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -27.0,
                    "1": -2.5,
                    "2": -31.0,
                    "3": 16.0,
                    "4": 42.0,
                    "5": 3.0,
                    "6": 13.5,
                    "7": 12.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "14": 4.444444444444445,
                    "15": 1.6666666666666667
                  },
                  "mean": 3.0555555555555554
                },
                "cross_errors_saved_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": -4.0,
                    "2": 4.5,
                    "3": 15.0,
                    "4": 4.5,
                    "5": -13.0,
                    "6": -5.0,
                    "7": 10.5,
                    "8": 2.5
                  },
                  "by_seed": {
                    "14": 2.7777777777777777,
                    "15": -0.6666666666666666
                  },
                  "mean": 1.0555555555555556
                },
                "cross_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -21.5,
                    "1": 1.5,
                    "2": -35.5,
                    "3": 1.0,
                    "4": 37.5,
                    "5": 16.0,
                    "6": 18.5,
                    "7": 1.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "14": 1.6666666666666667,
                    "15": 2.3333333333333335
                  },
                  "mean": 2.0
                },
                "feet_tongue_direct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.8194444444444446,
                    "1": 1.2152777777777777,
                    "2": 0.0,
                    "3": 5.555555555555555,
                    "4": 2.0833333333333335,
                    "5": 2.4305555555555554,
                    "6": 3.8194444444444446,
                    "7": 0.3472222222222222,
                    "8": 2.951388888888889
                  },
                  "by_seed": {
                    "14": 2.816358024691358,
                    "15": 2.121913580246914
                  },
                  "mean": 2.4691358024691357
                },
                "feet_tongue_direct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.5208333333333334,
                    "1": -0.6944444444444444,
                    "2": -1.2152777777777777,
                    "3": 4.340277777777778,
                    "4": 1.7361111111111112,
                    "5": 1.5625,
                    "6": 0.0,
                    "7": -0.6944444444444444,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "14": 1.9290123456790123,
                    "15": -0.46296296296296297
                  },
                  "mean": 0.7330246913580247
                },
                "feet_tongue_direct_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.298611111111111,
                    "1": 1.9097222222222223,
                    "2": 1.2152777777777777,
                    "3": 1.2152777777777777,
                    "4": 0.3472222222222222,
                    "5": 0.8680555555555556,
                    "6": 3.8194444444444446,
                    "7": 1.0416666666666667,
                    "8": 1.9097222222222223
                  },
                  "by_seed": {
                    "14": 0.8873456790123457,
                    "15": 2.5848765432098766
                  },
                  "mean": 1.7361111111111112
                },
                "feet_tongue_direct_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "feet_tongue_direct_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0833333333333335,
                    "1": 0.0,
                    "2": 1.7361111111111112,
                    "3": -6.25,
                    "4": -0.6944444444444444,
                    "5": -0.1736111111111111,
                    "6": 0.0,
                    "7": 2.951388888888889,
                    "8": -1.7361111111111112
                  },
                  "by_seed": {
                    "14": -0.9645061728395061,
                    "15": -0.4243827160493827
                  },
                  "mean": -0.6944444444444444
                },
                "feet_tongue_direct_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5625,
                    "1": -0.6944444444444444,
                    "2": 0.5208333333333334,
                    "3": -1.9097222222222223,
                    "4": 1.0416666666666667,
                    "5": 1.3888888888888888,
                    "6": 0.0,
                    "7": 2.2569444444444446,
                    "8": -0.6944444444444444
                  },
                  "by_seed": {
                    "14": 0.9645061728395061,
                    "15": -0.8873456790123457
                  },
                  "mean": 0.038580246913580245
                },
                "feet_tongue_direct_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.7361111111111112,
                    "1": 1.2152777777777777,
                    "2": 1.7361111111111112,
                    "3": -0.6944444444444444,
                    "4": 1.3888888888888888,
                    "5": 2.2569444444444446,
                    "6": 3.8194444444444446,
                    "7": 3.298611111111111,
                    "8": 1.2152777777777777
                  },
                  "by_seed": {
                    "14": 1.8518518518518519,
                    "15": 1.6975308641975309
                  },
                  "mean": 1.7746913580246915
                },
                "feet_tongue_direct_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5625,
                    "1": -0.6944444444444444,
                    "2": 0.5208333333333334,
                    "3": -1.9097222222222223,
                    "4": 1.0416666666666667,
                    "5": 1.3888888888888888,
                    "6": 0.0,
                    "7": 2.2569444444444446,
                    "8": -0.6944444444444444
                  },
                  "by_seed": {
                    "14": 0.9645061728395061,
                    "15": -0.8873456790123457
                  },
                  "mean": 0.038580246913580245
                },
                "feet_tongue_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.298611111111111,
                    "1": 1.9097222222222223,
                    "2": 1.2152777777777777,
                    "3": 1.2152777777777777,
                    "4": 0.3472222222222222,
                    "5": 0.8680555555555556,
                    "6": 3.8194444444444446,
                    "7": 1.0416666666666667,
                    "8": 1.9097222222222223
                  },
                  "by_seed": {
                    "14": 0.8873456790123457,
                    "15": 2.5848765432098766
                  },
                  "mean": 1.7361111111111112
                },
                "foot_tongue_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.714699074074074,
                    "1": 1.0464891975308641,
                    "2": 0.9645061728395061,
                    "3": 3.997878086419753,
                    "4": 1.7698688271604939,
                    "5": 4.774305555555555,
                    "6": 2.2690007716049383,
                    "7": -0.16637731481481483,
                    "8": 1.5600887345679013
                  },
                  "by_seed": {
                    "14": 2.7472350823045266,
                    "15": 2.1262002743484225
                  },
                  "mean": 2.436717678326475
                },
                "foot_tongue_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.1477623456790123,
                    "1": -1.9266010802469136,
                    "2": -0.26765046296296297,
                    "3": 0.17843364197530864,
                    "4": 0.04822530864197531,
                    "5": -0.4677854938271605,
                    "6": -0.5232445987654321,
                    "7": -0.8415316358024691,
                    "8": 0.6341628086419753
                  },
                  "by_seed": {
                    "14": 0.2068329903978052,
                    "15": -0.6553283607681756
                  },
                  "mean": -0.22424768518518517
                },
                "foot_tongue_auc_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.566936728395062,
                    "1": 2.9730902777777777,
                    "2": 1.2321566358024691,
                    "3": 3.8194444444444446,
                    "4": 1.7216435185185186,
                    "5": 5.242091049382716,
                    "6": 2.7922453703703702,
                    "7": 0.6751543209876543,
                    "8": 0.9259259259259259
                  },
                  "by_seed": {
                    "14": 2.5404020919067216,
                    "15": 2.781528635116598
                  },
                  "mean": 2.66096536351166
                },
                "foot_tongue_auc_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "foot_tongue_auc_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.8656442901234568,
                    "1": 1.8036265432098766,
                    "2": 0.27488425925925924,
                    "3": -2.1532600308641974,
                    "4": -0.4533179012345679,
                    "5": 0.1253858024691358,
                    "6": 0.4123263888888889,
                    "7": 1.2273341049382716,
                    "8": -1.0006751543209877
                  },
                  "by_seed": {
                    "14": -0.12484996570644719,
                    "15": -0.015003429355281208
                  },
                  "mean": -0.0699266975308642
                },
                "foot_tongue_auc_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.2821180555555556,
                    "1": -0.12297453703703703,
                    "2": 0.007233796296296296,
                    "3": -1.9748263888888888,
                    "4": -0.4050925925925926,
                    "5": -0.34239969135802467,
                    "6": -0.11091820987654322,
                    "7": 0.38580246913580246,
                    "8": -0.36651234567901236
                  },
                  "by_seed": {
                    "14": 0.08198302469135803,
                    "15": -0.6703317901234568
                  },
                  "mean": -0.2941743827160494
                },
                "foot_tongue_auc_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.849054783950617,
                    "1": 2.850115740740741,
                    "2": 1.2393904320987654,
                    "3": 1.8446180555555556,
                    "4": 1.3165509259259258,
                    "5": 4.8996913580246915,
                    "6": 2.681327160493827,
                    "7": 1.060956790123457,
                    "8": 0.5594135802469136
                  },
                  "by_seed": {
                    "14": 2.6223851165980796,
                    "15": 2.1111968449931413
                  },
                  "mean": 2.3667909807956105
                },
                "foot_tongue_auc_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.2821180555555556,
                    "1": -0.12297453703703703,
                    "2": 0.007233796296296296,
                    "3": -1.9748263888888888,
                    "4": -0.4050925925925926,
                    "5": -0.34239969135802467,
                    "6": -0.11091820987654322,
                    "7": 0.38580246913580246,
                    "8": -0.36651234567901236
                  },
                  "by_seed": {
                    "14": 0.08198302469135803,
                    "15": -0.6703317901234568
                  },
                  "mean": -0.2941743827160494
                },
                "foot_tongue_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.566936728395062,
                    "1": 2.9730902777777777,
                    "2": 1.2321566358024691,
                    "3": 3.8194444444444446,
                    "4": 1.7216435185185186,
                    "5": 5.242091049382716,
                    "6": 2.7922453703703702,
                    "7": 0.6751543209876543,
                    "8": 0.9259259259259259
                  },
                  "by_seed": {
                    "14": 2.5404020919067216,
                    "15": 2.781528635116598
                  },
                  "mean": 2.66096536351166
                },
                "group_accuracy_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.1736111111111111,
                    "1": 1.0416666666666667,
                    "2": -4.513888888888889,
                    "3": 1.6493055555555556,
                    "4": 7.8125,
                    "5": 0.6944444444444444,
                    "6": 3.8194444444444446,
                    "7": -0.4340277777777778,
                    "8": 0.6944444444444444
                  },
                  "by_seed": {
                    "14": 1.3117283950617284,
                    "15": 1.1188271604938271
                  },
                  "mean": 1.2152777777777777
                },
                "group_accuracy_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.90625,
                    "1": 0.78125,
                    "2": 1.6493055555555556,
                    "3": 1.4756944444444444,
                    "4": 1.3020833333333333,
                    "5": -2.0833333333333335,
                    "6": 0.6076388888888888,
                    "7": -0.6944444444444444,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "14": 1.0223765432098766,
                    "15": 0.7137345679012346
                  },
                  "mean": 0.8680555555555556
                },
                "group_accuracy_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.951388888888889,
                    "1": -0.2604166666666667,
                    "2": -4.861111111111111,
                    "3": -0.3472222222222222,
                    "4": 5.381944444444445,
                    "5": 3.732638888888889,
                    "6": 1.8229166666666667,
                    "7": 0.3472222222222222,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "14": 0.4050925925925926,
                    "15": 0.15432098765432098
                  },
                  "mean": 0.2797067901234568
                },
                "group_accuracy_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.78125,
                    "1": -0.5208333333333334,
                    "2": 1.3020833333333333,
                    "3": -0.5208333333333334,
                    "4": -1.1284722222222223,
                    "5": 0.9548611111111112,
                    "6": -1.3888888888888888,
                    "7": 0.08680555555555555,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "14": 0.11574074074074074,
                    "15": -0.2507716049382716
                  },
                  "mean": -0.06751543209876543
                },
                "group_accuracy_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.861111111111111,
                    "1": -1.4756944444444444,
                    "2": -0.8680555555555556,
                    "3": 1.1284722222222223,
                    "4": -0.5208333333333334,
                    "5": -0.1736111111111111,
                    "6": -1.4756944444444444,
                    "7": 2.517361111111111,
                    "8": -0.4340277777777778
                  },
                  "by_seed": {
                    "14": -0.5401234567901234,
                    "15": -0.8294753086419753
                  },
                  "mean": -0.6847993827160493
                },
                "group_accuracy_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.7361111111111112,
                    "1": -0.1736111111111111,
                    "2": -0.5208333333333334,
                    "3": 3.125,
                    "4": 1.9097222222222223,
                    "5": -3.2118055555555554,
                    "6": 0.5208333333333334,
                    "7": 1.7361111111111112,
                    "8": 0.6076388888888888
                  },
                  "by_seed": {
                    "14": 0.36651234567901236,
                    "15": 0.13503086419753085
                  },
                  "mean": 0.2507716049382716
                },
                "group_accuracy_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -4.6875,
                    "1": -0.4340277777777778,
                    "2": -5.381944444444445,
                    "3": 2.7777777777777777,
                    "4": 7.291666666666667,
                    "5": 0.5208333333333334,
                    "6": 2.34375,
                    "7": 2.0833333333333335,
                    "8": 0.2604166666666667
                  },
                  "by_seed": {
                    "14": 0.7716049382716049,
                    "15": 0.28935185185185186
                  },
                  "mean": 0.5304783950617284
                },
                "group_accuracy_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.9548611111111112,
                    "1": -0.6944444444444444,
                    "2": 0.78125,
                    "3": 2.6041666666666665,
                    "4": 0.78125,
                    "5": -2.2569444444444446,
                    "6": -0.8680555555555556,
                    "7": 1.8229166666666667,
                    "8": 0.4340277777777778
                  },
                  "by_seed": {
                    "14": 0.48225308641975306,
                    "15": -0.11574074074074074
                  },
                  "mean": 0.18325617283950618
                },
                "group_accuracy_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.732638888888889,
                    "1": 0.2604166666666667,
                    "2": -6.163194444444445,
                    "3": 0.1736111111111111,
                    "4": 6.510416666666667,
                    "5": 2.7777777777777777,
                    "6": 3.2118055555555554,
                    "7": 0.2604166666666667,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "14": 0.28935185185185186,
                    "15": 0.4050925925925926
                  },
                  "mean": 0.3472222222222222
                },
                "group_errors_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0,
                    "1": -6.0,
                    "2": 26.0,
                    "3": -9.5,
                    "4": -45.0,
                    "5": -4.0,
                    "6": -22.0,
                    "7": 2.5,
                    "8": -4.0
                  },
                  "by_seed": {
                    "14": -7.555555555555555,
                    "15": -6.444444444444445
                  },
                  "mean": -7.0
                },
                "group_errors_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -22.5,
                    "1": -4.5,
                    "2": -9.5,
                    "3": -8.5,
                    "4": -7.5,
                    "5": 12.0,
                    "6": -3.5,
                    "7": 4.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "14": -5.888888888888889,
                    "15": -4.111111111111111
                  },
                  "mean": -5.0
                },
                "group_errors_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 17.0,
                    "1": 1.5,
                    "2": 28.0,
                    "3": 2.0,
                    "4": -31.0,
                    "5": -21.5,
                    "6": -10.5,
                    "7": -2.0,
                    "8": 2.0
                  },
                  "by_seed": {
                    "14": -2.3333333333333335,
                    "15": -0.8888888888888888
                  },
                  "mean": -1.6111111111111112
                },
                "group_errors_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.5,
                    "1": 3.0,
                    "2": -7.5,
                    "3": 3.0,
                    "4": 6.5,
                    "5": -5.5,
                    "6": 8.0,
                    "7": -0.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "14": -0.6666666666666666,
                    "15": 1.4444444444444444
                  },
                  "mean": 0.3888888888888889
                },
                "group_errors_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 28.0,
                    "1": 8.5,
                    "2": 5.0,
                    "3": -6.5,
                    "4": 3.0,
                    "5": 1.0,
                    "6": 8.5,
                    "7": -14.5,
                    "8": 2.5
                  },
                  "by_seed": {
                    "14": 3.111111111111111,
                    "15": 4.777777777777778
                  },
                  "mean": 3.9444444444444446
                },
                "group_errors_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 10.0,
                    "1": 1.0,
                    "2": 3.0,
                    "3": -18.0,
                    "4": -11.0,
                    "5": 18.5,
                    "6": -3.0,
                    "7": -10.0,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": -2.111111111111111,
                    "15": -0.7777777777777778
                  },
                  "mean": -1.4444444444444444
                },
                "group_errors_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 27.0,
                    "1": 2.5,
                    "2": 31.0,
                    "3": -16.0,
                    "4": -42.0,
                    "5": -3.0,
                    "6": -13.5,
                    "7": -12.0,
                    "8": -1.5
                  },
                  "by_seed": {
                    "14": -4.444444444444445,
                    "15": -1.6666666666666667
                  },
                  "mean": -3.0555555555555554
                },
                "group_errors_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.5,
                    "1": 4.0,
                    "2": -4.5,
                    "3": -15.0,
                    "4": -4.5,
                    "5": 13.0,
                    "6": 5.0,
                    "7": -10.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "14": -2.7777777777777777,
                    "15": 0.6666666666666666
                  },
                  "mean": -1.0555555555555556
                },
                "group_errors_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 21.5,
                    "1": -1.5,
                    "2": 35.5,
                    "3": -1.0,
                    "4": -37.5,
                    "5": -16.0,
                    "6": -18.5,
                    "7": -1.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "14": -1.6666666666666667,
                    "15": -2.3333333333333335
                  },
                  "mean": -2.0
                },
                "hand_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.24594907407407407,
                    "1": 6.341628086419753,
                    "2": 0.8535879629629629,
                    "3": 3.3130787037037037,
                    "4": 3.158757716049383,
                    "5": 4.783950617283951,
                    "6": 3.115354938271605,
                    "7": 0.4605516975308642,
                    "8": -1.3527199074074074
                  },
                  "by_seed": {
                    "14": 2.342142489711934,
                    "15": 2.197466563786008
                  },
                  "mean": 2.2698045267489713
                },
                "hand_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.004822530864197531,
                    "1": -2.7826003086419755,
                    "2": 0.6293402777777778,
                    "3": 0.9837962962962963,
                    "4": -0.12056327160493827,
                    "5": -1.9073109567901234,
                    "6": 0.07957175925925926,
                    "7": -0.3062307098765432,
                    "8": 1.3478973765432098
                  },
                  "by_seed": {
                    "14": -0.06376457475994513,
                    "15": -0.3986625514403292
                  },
                  "mean": -0.2312135631001372
                },
                "hand_auc_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.24112654320987653,
                    "1": 9.124228395061728,
                    "2": 0.22424768518518517,
                    "3": 2.3292824074074074,
                    "4": 3.279320987654321,
                    "5": 6.691261574074074,
                    "6": 3.0357831790123457,
                    "7": 0.7667824074074074,
                    "8": -2.700617283950617
                  },
                  "by_seed": {
                    "14": 2.4059070644718794,
                    "15": 2.5961291152263373
                  },
                  "mean": 2.5010180898491083
                },
                "hand_auc_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "hand_auc_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.398533950617284,
                    "1": 1.7144097222222223,
                    "2": -0.6462191358024691,
                    "3": -0.9403935185185185,
                    "4": -0.10127314814814815,
                    "5": 0.43643904320987653,
                    "6": -0.35445601851851855,
                    "7": 0.13020833333333334,
                    "8": -3.6458333333333335
                  },
                  "by_seed": {
                    "14": -0.11466906721536352,
                    "15": -0.3316829561042524
                  },
                  "mean": -0.22317601165980797
                },
                "hand_auc_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3937114197530864,
                    "1": -1.0681905864197532,
                    "2": -0.016878858024691357,
                    "3": 0.043402777777777776,
                    "4": -0.22183641975308643,
                    "5": -1.4708719135802468,
                    "6": -0.27488425925925924,
                    "7": -0.17602237654320987,
                    "8": -2.2979359567901234
                  },
                  "by_seed": {
                    "14": -0.17843364197530864,
                    "15": -0.7303455075445816
                  },
                  "mean": -0.4543895747599451
                },
                "hand_auc_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.1525848765432098,
                    "1": 8.056037808641975,
                    "2": 0.20736882716049382,
                    "3": 2.372685185185185,
                    "4": 3.0574845679012346,
                    "5": 5.220389660493828,
                    "6": 2.760898919753086,
                    "7": 0.5907600308641975,
                    "8": -4.9985532407407405
                  },
                  "by_seed": {
                    "14": 2.2274734224965704,
                    "15": 1.8657836076817558
                  },
                  "mean": 2.0466285150891634
                },
                "hand_auc_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3937114197530864,
                    "1": -1.0681905864197532,
                    "2": -0.016878858024691357,
                    "3": 0.043402777777777776,
                    "4": -0.22183641975308643,
                    "5": -1.4708719135802468,
                    "6": -0.27488425925925924,
                    "7": -0.17602237654320987,
                    "8": -2.2979359567901234
                  },
                  "by_seed": {
                    "14": -0.17843364197530864,
                    "15": -0.7303455075445816
                  },
                  "mean": -0.4543895747599451
                },
                "hand_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.24112654320987653,
                    "1": 9.124228395061728,
                    "2": 0.22424768518518517,
                    "3": 2.3292824074074074,
                    "4": 3.279320987654321,
                    "5": 6.691261574074074,
                    "6": 3.0357831790123457,
                    "7": 0.7667824074074074,
                    "8": -2.700617283950617
                  },
                  "by_seed": {
                    "14": 2.4059070644718794,
                    "15": 2.5961291152263373
                  },
                  "mean": 2.5010180898491083
                },
                "hand_pred_pct_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.3888888888888888,
                    "1": -1.0416666666666667,
                    "2": -8.854166666666666,
                    "3": 3.90625,
                    "4": -10.76388888888889,
                    "5": -1.2152777777777777,
                    "6": -7.291666666666667,
                    "7": -0.4340277777777778,
                    "8": 6.25
                  },
                  "by_seed": {
                    "14": -4.128086419753086,
                    "15": -0.5015432098765432
                  },
                  "mean": -2.314814814814815
                },
                "hand_pred_pct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9965277777777777,
                    "1": -2.170138888888889,
                    "2": 1.6493055555555556,
                    "3": -5.989583333333333,
                    "4": -3.3854166666666665,
                    "5": -1.7361111111111112,
                    "6": 0.08680555555555555,
                    "7": 0.0,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "14": -2.2183641975308643,
                    "15": 0.05787037037037037
                  },
                  "mean": -1.0802469135802468
                },
                "hand_pred_pct_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.9097222222222223,
                    "1": 12.586805555555555,
                    "2": -6.770833333333333,
                    "3": 14.756944444444445,
                    "4": -5.555555555555555,
                    "5": 2.517361111111111,
                    "6": -3.5590277777777777,
                    "7": 0.5208333333333334,
                    "8": 7.8125
                  },
                  "by_seed": {
                    "14": 1.716820987654321,
                    "15": 2.816358024691358
                  },
                  "mean": 2.2665895061728394
                },
                "hand_pred_pct_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.4756944444444444,
                    "1": 11.458333333333334,
                    "2": 3.732638888888889,
                    "3": 4.861111111111111,
                    "4": 1.8229166666666667,
                    "5": 1.9965277777777777,
                    "6": 3.8194444444444446,
                    "7": 0.9548611111111112,
                    "8": 1.3888888888888888
                  },
                  "by_seed": {
                    "14": 3.626543209876543,
                    "15": 3.3757716049382718
                  },
                  "mean": 3.5011574074074074
                },
                "hand_pred_pct_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": -0.4340277777777778,
                    "2": -1.2152777777777777,
                    "3": -3.5590277777777777,
                    "4": 0.3472222222222222,
                    "5": -1.2152777777777777,
                    "6": 1.9965277777777777,
                    "7": 0.9548611111111112,
                    "8": -1.6493055555555556
                  },
                  "by_seed": {
                    "14": 0.8873456790123457,
                    "15": -1.9483024691358024
                  },
                  "mean": -0.5304783950617284
                },
                "hand_pred_pct_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.5208333333333334,
                    "1": -14.0625,
                    "2": -3.298611111111111,
                    "3": -14.409722222222221,
                    "4": -4.861111111111111,
                    "5": -4.947916666666667,
                    "6": -1.7361111111111112,
                    "7": 0.0,
                    "8": -3.2118055555555554
                  },
                  "by_seed": {
                    "14": -4.957561728395062,
                    "15": -5.266203703703703
                  },
                  "mean": -5.111882716049383
                },
                "hand_pred_pct_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.3888888888888888,
                    "1": -1.4756944444444444,
                    "2": -10.069444444444445,
                    "3": 0.3472222222222222,
                    "4": -10.416666666666666,
                    "5": -2.4305555555555554,
                    "6": -5.295138888888889,
                    "7": 0.5208333333333334,
                    "8": 4.600694444444445
                  },
                  "by_seed": {
                    "14": -3.240740740740741,
                    "15": -2.4498456790123457
                  },
                  "mean": -2.845293209876543
                },
                "hand_pred_pct_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9965277777777777,
                    "1": -2.6041666666666665,
                    "2": 0.4340277777777778,
                    "3": -9.54861111111111,
                    "4": -3.0381944444444446,
                    "5": -2.951388888888889,
                    "6": 2.0833333333333335,
                    "7": 0.9548611111111112,
                    "8": -1.8229166666666667
                  },
                  "by_seed": {
                    "14": -1.3310185185185186,
                    "15": -1.8904320987654322
                  },
                  "mean": -1.6107253086419753
                },
                "hand_pred_pct_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.3854166666666665,
                    "1": 1.1284722222222223,
                    "2": -10.503472222222221,
                    "3": 9.895833333333334,
                    "4": -7.378472222222222,
                    "5": 0.5208333333333334,
                    "6": -7.378472222222222,
                    "7": -0.4340277777777778,
                    "8": 6.423611111111111
                  },
                  "by_seed": {
                    "14": -1.9097222222222223,
                    "15": -0.5594135802469136
                  },
                  "mean": -1.2345679012345678
                },
                "hand_to_other_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.5,
                    "1": 0.0,
                    "2": 38.5,
                    "3": -16.0,
                    "4": 8.5,
                    "5": 1.5,
                    "6": 10.0,
                    "7": 2.5,
                    "8": -20.0
                  },
                  "by_seed": {
                    "14": 8.11111111111111,
                    "15": -1.7777777777777777
                  },
                  "mean": 3.1666666666666665
                },
                "hand_to_other_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -17.0,
                    "1": 4.0,
                    "2": -9.5,
                    "3": 13.0,
                    "4": 6.0,
                    "5": 11.0,
                    "6": -2.0,
                    "7": 2.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "14": 3.4444444444444446,
                    "15": -2.2222222222222223
                  },
                  "mean": 0.6111111111111112
                },
                "hand_to_other_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.0,
                    "1": -35.5,
                    "2": 33.5,
                    "3": -41.5,
                    "4": 0.5,
                    "5": -18.0,
                    "6": 5.0,
                    "7": -2.5,
                    "8": -21.5
                  },
                  "by_seed": {
                    "14": -6.111111111111111,
                    "15": -8.555555555555555
                  },
                  "mean": -7.333333333333333
                },
                "hand_to_other_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -6.5,
                    "1": -31.5,
                    "2": -14.5,
                    "3": -12.5,
                    "4": -2.0,
                    "5": -8.5,
                    "6": -7.0,
                    "7": -3.0,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": -10.777777777777779,
                    "15": -9.0
                  },
                  "mean": -9.88888888888889
                },
                "hand_to_other_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.0,
                    "1": 5.5,
                    "2": 6.0,
                    "3": 7.0,
                    "4": 0.5,
                    "5": 4.0,
                    "6": -1.5,
                    "7": -10.0,
                    "8": 6.0
                  },
                  "by_seed": {
                    "14": -1.0,
                    "15": 8.0
                  },
                  "mean": 3.5
                },
                "hand_to_other_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.5,
                    "1": 41.0,
                    "2": 11.0,
                    "3": 32.5,
                    "4": 8.5,
                    "5": 23.5,
                    "6": 3.5,
                    "7": -5.0,
                    "8": 7.5
                  },
                  "by_seed": {
                    "14": 13.222222222222221,
                    "15": 14.777777777777779
                  },
                  "mean": 14.0
                },
                "hand_to_other_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 17.5,
                    "1": 5.5,
                    "2": 44.5,
                    "3": -9.0,
                    "4": 9.0,
                    "5": 5.5,
                    "6": 8.5,
                    "7": -7.5,
                    "8": -14.0
                  },
                  "by_seed": {
                    "14": 7.111111111111111,
                    "15": 6.222222222222222
                  },
                  "mean": 6.666666666666667
                },
                "hand_to_other_G-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.0,
                    "1": 9.5,
                    "2": -3.5,
                    "3": 20.0,
                    "4": 6.5,
                    "5": 15.0,
                    "6": -3.5,
                    "7": -8.0,
                    "8": 4.0
                  },
                  "by_seed": {
                    "14": 2.4444444444444446,
                    "15": 5.777777777777778
                  },
                  "mean": 4.111111111111111
                },
                "hand_to_other_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 20.5,
                    "1": -4.0,
                    "2": 48.0,
                    "3": -29.0,
                    "4": 2.5,
                    "5": -9.5,
                    "6": 12.0,
                    "7": 0.5,
                    "8": -18.0
                  },
                  "by_seed": {
                    "14": 4.666666666666667,
                    "15": 0.4444444444444444
                  },
                  "mean": 2.5555555555555554
                },
                "left_hits_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -13.5,
                    "1": 8.5,
                    "2": -17.5,
                    "3": 30.0,
                    "4": 3.5,
                    "5": 5.5,
                    "6": -2.0,
                    "7": 9.0,
                    "8": -4.5
                  },
                  "by_seed": {
                    "14": 0.6666666666666666,
                    "15": 3.5555555555555554
                  },
                  "mean": 2.111111111111111
                },
                "left_hits_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.0,
                    "1": 12.5,
                    "2": 17.5,
                    "3": -10.0,
                    "4": -3.5,
                    "5": -7.5,
                    "6": -5.0,
                    "7": 0.0,
                    "8": 1.0
                  },
                  "by_seed": {
                    "14": -3.3333333333333335,
                    "15": 5.333333333333333
                  },
                  "mean": 1.0
                },
                "left_hits_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -15.5,
                    "1": 8.0,
                    "2": -29.5,
                    "3": 46.0,
                    "4": 7.0,
                    "5": 19.0,
                    "6": 4.5,
                    "7": 9.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "14": 7.777777777777778,
                    "15": 2.111111111111111
                  },
                  "mean": 4.944444444444445
                },
                "left_hits_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.0,
                    "1": 12.0,
                    "2": 5.5,
                    "3": 6.0,
                    "4": 0.0,
                    "5": 6.0,
                    "6": 1.5,
                    "7": 0.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "14": 3.7777777777777777,
                    "15": 3.888888888888889
                  },
                  "mean": 3.8333333333333335
                },
                "left_hits_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -9.0,
                    "1": -10.0,
                    "2": -1.5,
                    "3": 1.0,
                    "4": 4.0,
                    "5": -3.0,
                    "6": 1.5,
                    "7": 2.5,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": -0.6666666666666666,
                    "15": -3.3333333333333335
                  },
                  "mean": -2.0
                },
                "left_hits_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": -7.0,
                    "1": -9.5,
                    "2": 10.5,
                    "3": -15.0,
                    "4": 0.5,
                    "5": -16.5,
                    "6": -5.0,
                    "7": 2.0,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": -7.777777777777778,
                    "15": -1.8888888888888888
                  },
                  "mean": -4.833333333333333
                },
                "left_hits_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -22.5,
                    "1": -1.5,
                    "2": -19.0,
                    "3": 31.0,
                    "4": 7.5,
                    "5": 2.5,
                    "6": -0.5,
                    "7": 11.5,
                    "8": -8.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.2222222222222222
                  },
                  "mean": 0.1111111111111111
                },
                "left_hits_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.0,
                    "1": 2.5,
                    "2": 16.0,
                    "3": -9.0,
                    "4": 0.5,
                    "5": -10.5,
                    "6": -3.5,
                    "7": 2.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "14": -4.0,
                    "15": 2.0
                  },
                  "mean": -1.0
                },
                "left_hits_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -17.5,
                    "1": -4.0,
                    "2": -35.0,
                    "3": 40.0,
                    "4": 7.0,
                    "5": 13.0,
                    "6": 3.0,
                    "7": 9.0,
                    "8": -5.5
                  },
                  "by_seed": {
                    "14": 4.0,
                    "15": -1.7777777777777777
                  },
                  "mean": 1.1111111111111112
                },
                "nll_group_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.005623646560188794,
                    "1": -0.005297398083732752,
                    "2": 0.022150160886128756,
                    "3": -0.020806776357894796,
                    "4": -0.07927242420436065,
                    "5": 0.1446306185023326,
                    "6": -0.05101259991703841,
                    "7": 0.028968689770714956,
                    "8": -0.03253620228655685
                  },
                  "by_seed": {
                    "14": 0.0074070274991433725,
                    "15": -0.004640868639191892
                  },
                  "mean": 0.0013830794299757403
                },
                "nll_group_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.03374503951368918,
                    "1": -0.027232249517832763,
                    "2": -0.019931683123748295,
                    "3": -0.03243622785433731,
                    "4": -0.06723558178165989,
                    "5": 0.15759528044156146,
                    "6": 0.00010555004312948202,
                    "7": -0.020541559546301824,
                    "8": -0.011108780381715422
                  },
                  "by_seed": {
                    "14": -0.01178275920966402,
                    "15": -0.0003350832869123657
                  },
                  "mean": -0.006058921248288194
                },
                "nll_group_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.025872605916618663,
                    "1": -0.0009158704339379264,
                    "2": 0.02176802573969483,
                    "3": 0.021919281111730804,
                    "4": 0.028211254015088227,
                    "5": -0.11534268362954181,
                    "6": -0.033618500968868315,
                    "7": 0.04905554402444898,
                    "8": -0.017845081838399834
                  },
                  "by_seed": {
                    "14": 0.0010195637435907704,
                    "15": -0.005662991757627744
                  },
                  "mean": -0.0023217140070184872
                },
                "nll_group_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.01349608015725931,
                    "1": -0.022850721868037938,
                    "2": -0.02031381827018222,
                    "3": 0.010289829615288293,
                    "4": 0.04024809643778898,
                    "5": -0.10237802169031296,
                    "6": 0.017499648991299577,
                    "7": -0.000454705292567803,
                    "8": 0.0035823400664415916
                  },
                  "by_seed": {
                    "14": -0.018170222965216625,
                    "15": -0.0013572064053482176
                  },
                  "mean": -0.00976371468528242
                },
                "nll_group_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.018560167283940693,
                    "1": 0.021177498790800053,
                    "2": 0.002112493917213437,
                    "3": 0.0017032056600590484,
                    "4": 0.012102581295074744,
                    "5": 0.026288460397348667,
                    "6": 0.00957422655944748,
                    "7": -0.01557702327802149,
                    "8": 0.0314170438765044
                  },
                  "by_seed": {
                    "14": 0.006122381066042564,
                    "15": 0.01773509771226122
                  },
                  "mean": 0.011928739389151892
                },
                "nll_group_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.0016887920724891758,
                    "1": 0.016795971141005228,
                    "2": 0.0024946290636473634,
                    "3": -0.04102285180956655,
                    "4": -0.09538109692437413,
                    "5": 0.2862617625292231,
                    "6": -0.007819872388722615,
                    "7": -0.03566387753175551,
                    "8": 0.01672592342834739
                  },
                  "by_seed": {
                    "14": 0.012509844821595166,
                    "15": 0.01875722083069707
                  },
                  "mean": 0.01563353282614612
                },
                "nll_group_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.024183813844129487,
                    "1": 0.0158801007070673,
                    "2": 0.024262654803342193,
                    "3": -0.019103570697835748,
                    "4": -0.0671698429092859,
                    "5": 0.17091907889968128,
                    "6": -0.04143837335759093,
                    "7": 0.013391666492693466,
                    "8": -0.0011191584100524454
                  },
                  "by_seed": {
                    "14": 0.013529408565185938,
                    "15": 0.013094229073069329
                  },
                  "mean": 0.013311818819127633
                },
                "nll_group_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.015184872229748486,
                    "1": -0.0060547507270327094,
                    "2": -0.017819189206534858,
                    "3": -0.03073302219427826,
                    "4": -0.05513300048658515,
                    "5": 0.18388374083891013,
                    "6": 0.009679776602576962,
                    "7": -0.036118582824323314,
                    "8": 0.02030826349478898
                  },
                  "by_seed": {
                    "14": -0.005660378143621457,
                    "15": 0.017400014425348855
                  },
                  "mean": 0.005869818140863699
                },
                "nll_group_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.03936868607387797,
                    "1": 0.02193485143410001,
                    "2": 0.04208184400987705,
                    "3": 0.011629451496442511,
                    "4": -0.012036842422700755,
                    "5": -0.01296466193922885,
                    "6": -0.05111814996016789,
                    "7": 0.04951024931701678,
                    "8": -0.021427421904841426
                  },
                  "by_seed": {
                    "14": 0.019189786708807395,
                    "15": -0.004305785352279527
                  },
                  "mean": 0.0074420006782639336
                },
                "nll_within_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.03374364949595321,
                    "1": -0.04714600193226762,
                    "2": -0.06821701308909822,
                    "3": -0.053051809699509705,
                    "4": -0.09086770881336831,
                    "5": -0.07211206391793817,
                    "6": -0.09605051418898969,
                    "7": -0.028850843625020883,
                    "8": 0.0984353958495724
                  },
                  "by_seed": {
                    "14": -0.04291576495471111,
                    "15": -0.044107392581416306
                  },
                  "mean": -0.04351157876806371
                },
                "nll_within_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.04339420003914146,
                    "1": 0.0019368081870982656,
                    "2": 0.001175445523506513,
                    "3": -0.04521014366622439,
                    "4": -0.011922493195393513,
                    "5": -0.011255962403601605,
                    "6": 0.009725959828412109,
                    "7": -0.0008950446840431947,
                    "8": -0.07984311500969399
                  },
                  "by_seed": {
                    "14": -0.02423132609566682,
                    "15": -0.01569817289524013
                  },
                  "mean": -0.019964749495453474
                },
                "nll_within_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.009650550543188308,
                    "1": -0.04908281011936583,
                    "2": -0.06939245861260471,
                    "3": -0.007841666033285205,
                    "4": -0.07894521561797477,
                    "5": -0.06085610151433657,
                    "6": -0.1057764740174018,
                    "7": -0.027955798940977716,
                    "8": 0.17827851085926638
                  },
                  "by_seed": {
                    "14": -0.018684438859044243,
                    "15": -0.02840921968617618
                  },
                  "mean": -0.02354682927261021
                },
                "nll_within_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.551115123125783e-17,
                    "1": 5.551115123125783e-17,
                    "2": 2.7755575615628914e-17,
                    "3": 1.1102230246251565e-16,
                    "4": 2.7755575615628914e-17,
                    "5": 0.0,
                    "6": 0.0,
                    "7": -2.7755575615628914e-17,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 4.3175339846533866e-17,
                    "15": 1.2335811384723961e-17
                  },
                  "mean": 2.7755575615628914e-17
                },
                "nll_within_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.05057970023214203,
                    "1": -0.007920860929337609,
                    "2": 0.004760159135547615,
                    "3": 0.08060645261068025,
                    "4": 0.01751085538289779,
                    "5": 0.034395816112446576,
                    "6": 0.002972488766799633,
                    "7": -0.016895274333939447,
                    "8": 0.12446490553138723
                  },
                  "by_seed": {
                    "14": 0.031318503803427294,
                    "15": 0.03323132786515584
                  },
                  "mean": 0.03227491583429157
                },
                "nll_within_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.007185500193000516,
                    "1": -0.0059840527422393985,
                    "2": 0.0059356046590541,
                    "3": 0.03539630894445575,
                    "4": 0.005588362187504248,
                    "5": 0.02313985370884497,
                    "6": 0.012698448595211742,
                    "7": -0.017790319017982614,
                    "8": 0.04462179052169324
                  },
                  "by_seed": {
                    "14": 0.007087177707760428,
                    "15": 0.017533154969915695
                  },
                  "mean": 0.012310166338838061
                },
                "nll_within_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.016836050736188823,
                    "1": -0.055066862861605226,
                    "2": -0.06345685395355061,
                    "3": 0.027554642911170546,
                    "4": -0.07335685343047052,
                    "5": -0.0377162478054916,
                    "6": -0.09307802542219006,
                    "7": -0.04574611795896033,
                    "8": 0.22290030138095962
                  },
                  "by_seed": {
                    "14": -0.011597261151283813,
                    "15": -0.010876064716260483
                  },
                  "mean": -0.011236662933772148
                },
                "nll_within_G-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.007185500193000571,
                    "1": -0.005984052742239343,
                    "2": 0.005935604659054128,
                    "3": 0.03539630894445586,
                    "4": 0.0055883621875042755,
                    "5": 0.02313985370884497,
                    "6": 0.012698448595211742,
                    "7": -0.017790319017982642,
                    "8": 0.04462179052169324
                  },
                  "by_seed": {
                    "14": 0.007087177707760471,
                    "15": 0.01753315496991571
                  },
                  "mean": 0.012310166338838089
                },
                "nll_within_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.009650550543188252,
                    "1": -0.04908281011936588,
                    "2": -0.06939245861260473,
                    "3": -0.007841666033285316,
                    "4": -0.0789452156179748,
                    "5": -0.06085610151433657,
                    "6": -0.1057764740174018,
                    "7": -0.02795579894097769,
                    "8": 0.17827851085926638
                  },
                  "by_seed": {
                    "14": -0.018684438859044288,
                    "15": -0.02840921968617618
                  },
                  "mean": -0.023546829272610245
                },
                "other_to_hand_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.5,
                    "1": -6.0,
                    "2": -12.5,
                    "3": 6.5,
                    "4": -53.5,
                    "5": -5.5,
                    "6": -32.0,
                    "7": 0.0,
                    "8": 16.0
                  },
                  "by_seed": {
                    "14": -15.666666666666666,
                    "15": -4.666666666666667
                  },
                  "mean": -10.166666666666666
                },
                "other_to_hand_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": -8.5,
                    "2": 0.0,
                    "3": -21.5,
                    "4": -13.5,
                    "5": 1.0,
                    "6": -1.5,
                    "7": 2.0,
                    "8": -3.0
                  },
                  "by_seed": {
                    "14": -9.333333333333334,
                    "15": -1.8888888888888888
                  },
                  "mean": -5.611111111111111
                },
                "other_to_hand_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.0,
                    "1": 37.0,
                    "2": -5.5,
                    "3": 43.5,
                    "4": -31.5,
                    "5": -3.5,
                    "6": -15.5,
                    "7": 0.5,
                    "8": 23.5
                  },
                  "by_seed": {
                    "14": 3.7777777777777777,
                    "15": 7.666666666666667
                  },
                  "mean": 5.722222222222222
                },
                "other_to_hand_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.0,
                    "1": 34.5,
                    "2": 7.0,
                    "3": 15.5,
                    "4": 8.5,
                    "5": 3.0,
                    "6": 15.0,
                    "7": 2.5,
                    "8": 4.5
                  },
                  "by_seed": {
                    "14": 10.11111111111111,
                    "15": 10.444444444444445
                  },
                  "mean": 10.277777777777779
                },
                "other_to_hand_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.0,
                    "1": 3.0,
                    "2": -1.0,
                    "3": -13.5,
                    "4": 2.5,
                    "5": -3.0,
                    "6": 10.0,
                    "7": -4.5,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": 4.111111111111111,
                    "15": -3.2222222222222223
                  },
                  "mean": 0.4444444444444444
                },
                "other_to_hand_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 6.5,
                    "1": -40.0,
                    "2": -8.0,
                    "3": -50.5,
                    "4": -19.5,
                    "5": -5.0,
                    "6": -6.5,
                    "7": -5.0,
                    "8": -11.0
                  },
                  "by_seed": {
                    "14": -15.333333333333334,
                    "15": -15.555555555555555
                  },
                  "mean": -15.444444444444445
                },
                "other_to_hand_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 9.5,
                    "1": -3.0,
                    "2": -13.5,
                    "3": -7.0,
                    "4": -51.0,
                    "5": -8.5,
                    "6": -22.0,
                    "7": -4.5,
                    "8": 12.5
                  },
                  "by_seed": {
                    "14": -11.555555555555555,
                    "15": -7.888888888888889
                  },
                  "mean": -9.722222222222221
                },
                "other_to_hand_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 8.5,
                    "1": -5.5,
                    "2": -1.0,
                    "3": -35.0,
                    "4": -11.0,
                    "5": -2.0,
                    "6": 8.5,
                    "7": -2.5,
                    "8": -6.5
                  },
                  "by_seed": {
                    "14": -5.222222222222222,
                    "15": -5.111111111111111
                  },
                  "mean": -5.166666666666667
                },
                "other_to_hand_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.0,
                    "1": 2.5,
                    "2": -12.5,
                    "3": 28.0,
                    "4": -40.0,
                    "5": -6.5,
                    "6": -30.5,
                    "7": -2.0,
                    "8": 19.0
                  },
                  "by_seed": {
                    "14": -6.333333333333333,
                    "15": -2.7777777777777777
                  },
                  "mean": -4.555555555555555
                },
                "right_hits_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 9.5,
                    "1": 0.0,
                    "2": 5.5,
                    "3": -18.0,
                    "4": 4.5,
                    "5": -1.5,
                    "6": 6.0,
                    "7": -6.0,
                    "8": 17.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 3.7777777777777777
                  },
                  "mean": 1.8888888888888888
                },
                "right_hits_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.5,
                    "1": -15.5,
                    "2": -4.5,
                    "3": 6.5,
                    "4": 0.5,
                    "5": -6.0,
                    "6": 6.0,
                    "7": -1.5,
                    "8": 2.0
                  },
                  "by_seed": {
                    "14": 1.1111111111111112,
                    "15": -2.888888888888889
                  },
                  "mean": -0.8888888888888888
                },
                "right_hits_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 8.0,
                    "1": 27.0,
                    "2": 15.5,
                    "3": -21.0,
                    "4": 5.5,
                    "5": 6.5,
                    "6": 4.5,
                    "7": -2.5,
                    "8": 17.5
                  },
                  "by_seed": {
                    "14": 3.7777777777777777,
                    "15": 9.777777777777779
                  },
                  "mean": 6.777777777777778
                },
                "right_hits_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.0,
                    "1": 11.5,
                    "2": 5.5,
                    "3": 3.5,
                    "4": 1.5,
                    "5": 2.0,
                    "6": 4.5,
                    "7": 2.0,
                    "8": 2.5
                  },
                  "by_seed": {
                    "14": 4.888888888888889,
                    "15": 3.111111111111111
                  },
                  "mean": 4.0
                },
                "right_hits_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 6.0,
                    "1": 8.5,
                    "2": -5.5,
                    "3": -13.0,
                    "4": -6.5,
                    "5": 2.0,
                    "6": -3.0,
                    "7": 5.0,
                    "8": -7.5
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": -3.111111111111111
                  },
                  "mean": -1.5555555555555556
                },
                "right_hits_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 7.5,
                    "1": -18.5,
                    "2": -15.5,
                    "3": -10.0,
                    "4": -7.5,
                    "5": -6.0,
                    "6": -1.5,
                    "7": 1.5,
                    "8": -8.0
                  },
                  "by_seed": {
                    "14": -3.7777777777777777,
                    "15": -9.11111111111111
                  },
                  "mean": -6.444444444444445
                },
                "right_hits_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 15.5,
                    "1": 8.5,
                    "2": 0.0,
                    "3": -31.0,
                    "4": -2.0,
                    "5": 0.5,
                    "6": 3.0,
                    "7": -1.0,
                    "8": 9.5
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.6666666666666666
                  },
                  "mean": 0.3333333333333333
                },
                "right_hits_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 10.5,
                    "1": -7.0,
                    "2": -10.0,
                    "3": -6.5,
                    "4": -6.0,
                    "5": -4.0,
                    "6": 3.0,
                    "7": 3.5,
                    "8": -5.5
                  },
                  "by_seed": {
                    "14": 1.1111111111111112,
                    "15": -6.0
                  },
                  "mean": -2.4444444444444446
                },
                "right_hits_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.0,
                    "1": 15.5,
                    "2": 10.0,
                    "3": -24.5,
                    "4": 4.0,
                    "5": 4.5,
                    "6": 0.0,
                    "7": -4.5,
                    "8": 15.0
                  },
                  "by_seed": {
                    "14": -1.1111111111111112,
                    "15": 6.666666666666667
                  },
                  "mean": 2.7777777777777777
                },
                "true_hand_direct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": 6.076388888888889,
                    "2": 6.597222222222222,
                    "3": 4.6875,
                    "4": 4.861111111111111,
                    "5": 3.9930555555555554,
                    "6": 3.8194444444444446,
                    "7": 3.9930555555555554,
                    "8": -2.4305555555555554
                  },
                  "by_seed": {
                    "14": 3.5108024691358026,
                    "15": 3.3950617283950617
                  },
                  "mean": 3.452932098765432
                },
                "true_hand_direct_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.2152777777777777,
                    "1": 2.2569444444444446,
                    "2": 2.0833333333333335,
                    "3": 3.298611111111111,
                    "4": 0.5208333333333334,
                    "5": -2.6041666666666665,
                    "6": -1.3888888888888888,
                    "7": 0.5208333333333334,
                    "8": -0.5208333333333334
                  },
                  "by_seed": {
                    "14": 0.23148148148148148,
                    "15": 0.4243827160493827
                  },
                  "mean": 0.3279320987654321
                },
                "true_hand_direct_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.6944444444444444,
                    "1": 3.8194444444444446,
                    "2": 4.513888888888889,
                    "3": 1.3888888888888888,
                    "4": 4.340277777777778,
                    "5": 6.597222222222222,
                    "6": 5.208333333333333,
                    "7": 3.4722222222222223,
                    "8": -1.9097222222222223
                  },
                  "by_seed": {
                    "14": 3.279320987654321,
                    "15": 2.970679012345679
                  },
                  "mean": 3.125
                },
                "true_hand_direct_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "true_hand_direct_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.8680555555555556,
                    "1": 0.5208333333333334,
                    "2": -2.0833333333333335,
                    "3": -1.9097222222222223,
                    "4": -1.0416666666666667,
                    "5": 0.3472222222222222,
                    "6": -0.5208333333333334,
                    "7": -0.6944444444444444,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "14": -0.8101851851851852,
                    "15": -0.8101851851851852
                  },
                  "mean": -0.8101851851851852
                },
                "true_hand_direct_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": 2.7777777777777777,
                    "2": 0.0,
                    "3": 1.3888888888888888,
                    "4": -0.5208333333333334,
                    "5": -2.2569444444444446,
                    "6": -1.9097222222222223,
                    "7": -0.1736111111111111,
                    "8": -3.298611111111111
                  },
                  "by_seed": {
                    "14": -0.5787037037037037,
                    "15": -0.38580246913580246
                  },
                  "mean": -0.48225308641975306
                },
                "true_hand_direct_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.3472222222222222,
                    "1": 6.597222222222222,
                    "2": 4.513888888888889,
                    "3": 2.7777777777777777,
                    "4": 3.8194444444444446,
                    "5": 4.340277777777778,
                    "6": 3.298611111111111,
                    "7": 3.298611111111111,
                    "8": -5.208333333333333
                  },
                  "by_seed": {
                    "14": 2.700617283950617,
                    "15": 2.5848765432098766
                  },
                  "mean": 2.642746913580247
                },
                "true_hand_direct_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": 2.7777777777777777,
                    "2": 0.0,
                    "3": 1.3888888888888888,
                    "4": -0.5208333333333334,
                    "5": -2.2569444444444446,
                    "6": -1.9097222222222223,
                    "7": -0.1736111111111111,
                    "8": -3.298611111111111
                  },
                  "by_seed": {
                    "14": -0.5787037037037037,
                    "15": -0.38580246913580246
                  },
                  "mean": -0.48225308641975306
                },
                "true_hand_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.6944444444444444,
                    "1": 3.8194444444444446,
                    "2": 4.513888888888889,
                    "3": 1.3888888888888888,
                    "4": 4.340277777777778,
                    "5": 6.597222222222222,
                    "6": 5.208333333333333,
                    "7": 3.4722222222222223,
                    "8": -1.9097222222222223
                  },
                  "by_seed": {
                    "14": 3.279320987654321,
                    "15": 2.970679012345679
                  },
                  "mean": 3.125
                },
                "within_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.734375,
                    "1": 3.6940586419753085,
                    "2": 0.9090470679012346,
                    "3": 3.6554783950617282,
                    "4": 2.4643132716049383,
                    "5": 4.779128086419753,
                    "6": 2.6921778549382718,
                    "7": 0.1470871913580247,
                    "8": 0.10368441358024691
                  },
                  "by_seed": {
                    "14": 2.5446887860082303,
                    "15": 2.1618334190672153
                  },
                  "mean": 2.353261102537723
                },
                "within_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.5714699074074074,
                    "1": -2.3546006944444446,
                    "2": 0.1808449074074074,
                    "3": 0.5811149691358025,
                    "4": -0.03616898148148148,
                    "5": -1.187548225308642,
                    "6": -0.22183641975308643,
                    "7": -0.5738811728395061,
                    "8": 0.9910300925925926
                  },
                  "by_seed": {
                    "14": 0.07153420781893004,
                    "15": -0.5269954561042524
                  },
                  "mean": -0.22773062414266118
                },
                "within_auc_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.1629050925925926,
                    "1": 6.048659336419753,
                    "2": 0.7282021604938271,
                    "3": 3.074363425925926,
                    "4": 2.5004822530864197,
                    "5": 5.966676311728395,
                    "6": 2.914014274691358,
                    "7": 0.7209683641975309,
                    "8": -0.8873456790123457
                  },
                  "by_seed": {
                    "14": 2.4731545781893005,
                    "15": 2.6888288751714677
                  },
                  "mean": 2.580991726680384
                },
                "within_auc_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "within_auc_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.26644483024691357,
                    "1": 1.7590181327160495,
                    "2": -0.18566743827160495,
                    "3": -1.546826774691358,
                    "4": -0.27729552469135804,
                    "5": 0.2809124228395062,
                    "6": 0.028935185185185185,
                    "7": 0.6787712191358025,
                    "8": -2.3232542438271606
                  },
                  "by_seed": {
                    "14": -0.11975951646090535,
                    "15": -0.1733431927297668
                  },
                  "mean": -0.14655135459533608
                },
                "within_auc_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.837914737654321,
                    "1": -0.5955825617283951,
                    "2": -0.004822530864197531,
                    "3": -0.9657118055555556,
                    "4": -0.3134645061728395,
                    "5": -0.9066358024691358,
                    "6": -0.19290123456790123,
                    "7": 0.1048900462962963,
                    "8": -1.3322241512345678
                  },
                  "by_seed": {
                    "14": -0.04822530864197531,
                    "15": -0.7003386488340192
                  },
                  "mean": -0.37428197873799723
                },
                "within_auc_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.000819830246914,
                    "1": 5.453076774691358,
                    "2": 0.7233796296296297,
                    "3": 2.1086516203703702,
                    "4": 2.1870177469135803,
                    "5": 5.0600405092592595,
                    "6": 2.721113040123457,
                    "7": 0.8258584104938271,
                    "8": -2.219569830246914
                  },
                  "by_seed": {
                    "14": 2.424929269547325,
                    "15": 1.9884902263374487
                  },
                  "mean": 2.2067097479423867
                },
                "within_auc_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.837914737654321,
                    "1": -0.5955825617283951,
                    "2": -0.004822530864197531,
                    "3": -0.9657118055555556,
                    "4": -0.3134645061728395,
                    "5": -0.9066358024691358,
                    "6": -0.19290123456790123,
                    "7": 0.1048900462962963,
                    "8": -1.3322241512345678
                  },
                  "by_seed": {
                    "14": -0.04822530864197531,
                    "15": -0.7003386488340192
                  },
                  "mean": -0.37428197873799723
                },
                "within_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.1629050925925926,
                    "1": 6.048659336419753,
                    "2": 0.7282021604938271,
                    "3": 3.074363425925926,
                    "4": 2.5004822530864197,
                    "5": 5.966676311728395,
                    "6": 2.914014274691358,
                    "7": 0.7209683641975309,
                    "8": -0.8873456790123457
                  },
                  "by_seed": {
                    "14": 2.4731545781893005,
                    "15": 2.6888288751714677
                  },
                  "mean": 2.580991726680384
                },
                "within_blocked_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.5,
                    "1": 6.5,
                    "2": 22.0,
                    "3": 9.5,
                    "4": -36.0,
                    "5": 1.5,
                    "6": -13.5,
                    "7": 6.0,
                    "8": -4.0
                  },
                  "by_seed": {
                    "14": -1.0,
                    "15": -0.8888888888888888
                  },
                  "mean": -0.9444444444444444
                },
                "within_blocked_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -17.5,
                    "1": 3.5,
                    "2": -6.0,
                    "3": 2.0,
                    "4": -2.0,
                    "5": 6.0,
                    "6": -6.0,
                    "7": 4.0,
                    "8": -7.0
                  },
                  "by_seed": {
                    "14": -1.7777777777777777,
                    "15": -3.3333333333333335
                  },
                  "mean": -2.5555555555555554
                },
                "within_blocked_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.0,
                    "1": 3.5,
                    "2": 23.5,
                    "3": 9.5,
                    "4": -27.5,
                    "5": -10.5,
                    "6": -0.5,
                    "7": 1.0,
                    "8": 3.5
                  },
                  "by_seed": {
                    "14": -0.1111111111111111,
                    "15": 3.7777777777777777
                  },
                  "mean": 1.8333333333333333
                },
                "within_blocked_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.0,
                    "1": 0.5,
                    "2": -4.5,
                    "3": 2.0,
                    "4": 6.5,
                    "5": -6.0,
                    "6": 7.0,
                    "7": -1.0,
                    "8": 0.5
                  },
                  "by_seed": {
                    "14": -0.8888888888888888,
                    "15": 1.3333333333333333
                  },
                  "mean": 0.2222222222222222
                },
                "within_blocked_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 15.0,
                    "1": 6.0,
                    "2": 0.5,
                    "3": -10.0,
                    "4": 1.0,
                    "5": 0.5,
                    "6": 9.0,
                    "7": -11.5,
                    "8": -2.0
                  },
                  "by_seed": {
                    "14": 1.0,
                    "15": 0.8888888888888888
                  },
                  "mean": 0.9444444444444444
                },
                "within_blocked_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.5,
                    "1": 9.0,
                    "2": -1.0,
                    "3": -10.0,
                    "4": -7.5,
                    "5": 12.5,
                    "6": -4.0,
                    "7": -6.5,
                    "8": -9.5
                  },
                  "by_seed": {
                    "14": 0.1111111111111111,
                    "15": -3.7777777777777777
                  },
                  "mean": -1.8333333333333333
                },
                "within_blocked_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.5,
                    "1": 12.5,
                    "2": 22.5,
                    "3": -0.5,
                    "4": -35.0,
                    "5": 2.0,
                    "6": -4.5,
                    "7": -5.5,
                    "8": -6.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "within_blocked_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.5,
                    "1": 9.5,
                    "2": -5.5,
                    "3": -8.0,
                    "4": -1.0,
                    "5": 6.5,
                    "6": 3.0,
                    "7": -7.5,
                    "8": -9.0
                  },
                  "by_seed": {
                    "14": -0.7777777777777778,
                    "15": -2.4444444444444446
                  },
                  "mean": -1.6111111111111112
                },
                "within_blocked_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 17.0,
                    "1": 3.0,
                    "2": 28.0,
                    "3": 7.5,
                    "4": -34.0,
                    "5": -4.5,
                    "6": -7.5,
                    "7": 2.0,
                    "8": 3.0
                  },
                  "by_seed": {
                    "14": 0.7777777777777778,
                    "15": 2.4444444444444446
                  },
                  "mean": 1.6111111111111112
                },
                "within_correct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 9.5,
                    "1": 21.0,
                    "2": 19.0,
                    "3": 29.5,
                    "4": 20.0,
                    "5": 18.5,
                    "6": 22.0,
                    "7": 12.5,
                    "8": 1.5
                  },
                  "by_seed": {
                    "14": 18.22222222222222,
                    "15": 15.88888888888889
                  },
                  "mean": 17.055555555555557
                },
                "within_correct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0,
                    "1": 4.5,
                    "2": 2.5,
                    "3": 22.0,
                    "4": 6.5,
                    "5": -3.0,
                    "6": -4.0,
                    "7": -0.5,
                    "8": 1.5
                  },
                  "by_seed": {
                    "14": 6.222222222222222,
                    "15": -0.1111111111111111
                  },
                  "mean": 3.0555555555555554
                },
                "within_correct_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 11.5,
                    "1": 16.5,
                    "2": 16.5,
                    "3": 7.5,
                    "4": 13.5,
                    "5": 21.5,
                    "6": 26.0,
                    "7": 13.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 12.0,
                    "15": 16.0
                  },
                  "mean": 14.0
                },
                "within_correct_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "within_correct_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.5,
                    "1": 1.5,
                    "2": -1.0,
                    "3": -23.5,
                    "4": -5.0,
                    "5": 0.5,
                    "6": -1.5,
                    "7": 6.5,
                    "8": -13.0
                  },
                  "by_seed": {
                    "14": -5.111111111111111,
                    "15": -3.5555555555555554
                  },
                  "mean": -4.333333333333333
                },
                "within_correct_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": 6.0,
                    "2": 1.5,
                    "3": -1.5,
                    "4": 1.5,
                    "5": -2.5,
                    "6": -5.5,
                    "7": 6.0,
                    "8": -11.5
                  },
                  "by_seed": {
                    "14": 1.1111111111111112,
                    "15": -3.6666666666666665
                  },
                  "mean": -1.2777777777777777
                },
                "within_correct_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 6.0,
                    "1": 22.5,
                    "2": 18.0,
                    "3": 6.0,
                    "4": 15.0,
                    "5": 19.0,
                    "6": 20.5,
                    "7": 19.0,
                    "8": -11.5
                  },
                  "by_seed": {
                    "14": 13.11111111111111,
                    "15": 12.333333333333334
                  },
                  "mean": 12.722222222222221
                },
                "within_correct_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": 6.0,
                    "2": 1.5,
                    "3": -1.5,
                    "4": 1.5,
                    "5": -2.5,
                    "6": -5.5,
                    "7": 6.0,
                    "8": -11.5
                  },
                  "by_seed": {
                    "14": 1.1111111111111112,
                    "15": -3.6666666666666665
                  },
                  "mean": -1.2777777777777777
                },
                "within_correct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 11.5,
                    "1": 16.5,
                    "2": 16.5,
                    "3": 7.5,
                    "4": 13.5,
                    "5": 21.5,
                    "6": 26.0,
                    "7": 13.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 12.0,
                    "15": 16.0
                  },
                  "mean": 14.0
                },
                "within_errors_saved_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 9.0,
                    "1": 8.5,
                    "2": 23.0,
                    "3": 10.5,
                    "4": 11.0,
                    "5": 13.0,
                    "6": 13.5,
                    "7": 9.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "14": 11.666666666666666,
                    "15": 10.333333333333334
                  },
                  "mean": 11.0
                },
                "within_errors_saved_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -7.0,
                    "1": -3.5,
                    "2": -1.0,
                    "3": 11.5,
                    "4": 1.0,
                    "5": 3.0,
                    "6": -1.5,
                    "7": -0.5,
                    "8": 3.5
                  },
                  "by_seed": {
                    "14": 2.111111111111111,
                    "15": -0.8888888888888888
                  },
                  "mean": 0.6111111111111112
                },
                "within_errors_saved_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 14.5,
                    "1": 14.5,
                    "2": 21.0,
                    "3": 0.0,
                    "4": 10.0,
                    "5": 10.5,
                    "6": 16.0,
                    "7": 10.0,
                    "8": -1.5
                  },
                  "by_seed": {
                    "14": 9.777777777777779,
                    "15": 11.333333333333334
                  },
                  "mean": 10.555555555555555
                },
                "within_errors_saved_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.5,
                    "1": 2.5,
                    "2": -3.0,
                    "3": 1.0,
                    "4": 0.0,
                    "5": 0.5,
                    "6": 1.0,
                    "7": 0.5,
                    "8": 0.5
                  },
                  "by_seed": {
                    "14": 0.2222222222222222,
                    "15": 0.1111111111111111
                  },
                  "mean": 0.16666666666666666
                },
                "within_errors_saved_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 9.5,
                    "1": 4.0,
                    "2": 3.5,
                    "3": -20.0,
                    "4": -3.0,
                    "5": 1.0,
                    "6": -2.0,
                    "7": 3.5,
                    "8": -8.5
                  },
                  "by_seed": {
                    "14": -3.0,
                    "15": 0.3333333333333333
                  },
                  "mean": -1.3333333333333333
                },
                "within_errors_saved_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.0,
                    "1": -2.0,
                    "2": 5.5,
                    "3": -9.5,
                    "4": -2.0,
                    "5": 3.5,
                    "6": -4.5,
                    "7": 2.5,
                    "8": -5.5
                  },
                  "by_seed": {
                    "14": -1.1111111111111112,
                    "15": -0.6666666666666666
                  },
                  "mean": -0.8888888888888888
                },
                "within_errors_saved_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 18.5,
                    "1": 12.5,
                    "2": 26.5,
                    "3": -9.5,
                    "4": 8.0,
                    "5": 14.0,
                    "6": 11.5,
                    "7": 12.5,
                    "8": -7.0
                  },
                  "by_seed": {
                    "14": 8.666666666666666,
                    "15": 10.666666666666666
                  },
                  "mean": 9.666666666666666
                },
                "within_errors_saved_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.5,
                    "1": 0.5,
                    "2": 2.5,
                    "3": -8.5,
                    "4": -2.0,
                    "5": 4.0,
                    "6": -3.5,
                    "7": 3.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "14": -0.8888888888888888,
                    "15": -0.5555555555555556
                  },
                  "mean": -0.7222222222222222
                },
                "within_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 16.0,
                    "1": 12.0,
                    "2": 24.0,
                    "3": -1.0,
                    "4": 10.0,
                    "5": 10.0,
                    "6": 15.0,
                    "7": 9.5,
                    "8": -2.0
                  },
                  "by_seed": {
                    "14": 9.555555555555555,
                    "15": 11.222222222222221
                  },
                  "mean": 10.38888888888889
                }
              },
              "selection_or_promotion": false,
              "source_offset_reference": {
                "accuracy_pct": 61.64158950617284,
                "arm": "B",
                "derived_from": "S",
                "source_intercepts": {
                  "seed14-outer0": -0.1533874978058283,
                  "seed14-outer1": -0.4381434952698485,
                  "seed14-outer2": -0.31510729570873075,
                  "seed14-outer3": 0.011778540063507724,
                  "seed14-outer4": 0.04547890023551075,
                  "seed14-outer5": -0.31216063325941246,
                  "seed14-outer6": -0.2332039702288887,
                  "seed14-outer7": -0.245182628415363,
                  "seed14-outer8": -0.438241207326317,
                  "seed15-outer0": -0.18421455349712432,
                  "seed15-outer1": -0.22336476668006866,
                  "seed15-outer2": -0.22517649442990023,
                  "seed15-outer3": -0.4244566736145592,
                  "seed15-outer4": -0.3235723487486173,
                  "seed15-outer5": -0.36793800334587856,
                  "seed15-outer6": -0.215504558801489,
                  "seed15-outer7": 0.08897895922368075,
                  "seed15-outer8": -0.24576492214312204
                }
              }
            }
          },
          "fit_count": 72,
          "fit_seal_sha256": "c43f568a975b64c4956cc1cf3e185322e4d2ab48997cc5ffb5b4d84494f98b25",
          "hosts_sha256": "2f217e630fb01fb346111617ce1219e290f059881d1150837db0686b86b75555",
          "intake_proof": {
            "analysis_receipt_sha256": "f974c0f00a971696101b584f30e5689f572ed3c215d97f725a29c454c68a3a9e",
            "artifact_manifest_sha256": "a8559aa100ff9e305a707f3497d12c969a23e632c315975b738e1f4c641a87b4",
            "contract_sha256": "8620ce51041a19af8b0b3ebb55f4333c192c473d2fd5a7bff096632ac7366e7f",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
            "transaction_id": "2026-12-22_mvcnet_group_anchor_001_lab10-tx",
            "transfer_bytes": 27430672,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-group-anchor-001-v1",
          "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "A",
              "outer": 4,
              "primary_acc_ties": 1,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 76,
              "seed": 14,
              "source_only_shadow_epoch": 91,
              "task_id": "fit-A-BNCI2014001-seed14-outer4"
            },
            {
              "arm": "S",
              "outer": 8,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 90,
              "seed": 14,
              "source_only_shadow_epoch": 61,
              "task_id": "fit-S-BNCI2014001-seed14-outer8"
            }
          ],
          "transaction_id": "2026-12-22_mvcnet_group_anchor_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "STOP_CROSS_GROUP_COST",
        "round_id": "mvcnet-group-anchor-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-group-anchor-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-group-anchor-001-v1",
      "round_id": "mvcnet-group-anchor-001-v1",
      "run": {
        "bundle_id": "2026-12-22_mvcnet_group_anchor_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-22T09:26:52.942855+00:00",
        "round_id": "mvcnet-group-anchor-001-v1",
        "run_prefix": "2026-12-22_mvcnet_group_anchor_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-22T09:29:34.454108+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-22T09:30:00.534694+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T09:30:37.103994+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8620ce51041a19af8b0b3ebb55f4333c192c473d2fd5a7bff096632ac7366e7f",
                "execution_seconds": 34.30541372299194,
                "queue_seconds": 0.9580216407775879,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_group_anchor_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 35.26343536376953
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T09:31:47.317902+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8620ce51041a19af8b0b3ebb55f4333c192c473d2fd5a7bff096632ac7366e7f",
                "execution_seconds": 103.54317784309387,
                "queue_seconds": 1.932809829711914,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_group_anchor_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 105.47598767280579
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T10:09:00.050767+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8620ce51041a19af8b0b3ebb55f4333c192c473d2fd5a7bff096632ac7366e7f",
                "execution_seconds": 2282.497509241104,
                "queue_seconds": 5.638285398483276,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_group_anchor_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2288.1357946395874
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-22T10:13:58.097140+00:00",
            "result": {
              "analysis_receipt_sha256": "f974c0f00a971696101b584f30e5689f572ed3c215d97f725a29c454c68a3a9e",
              "artifact_manifest_sha256": "a8559aa100ff9e305a707f3497d12c969a23e632c315975b738e1f4c641a87b4",
              "contract_sha256": "8620ce51041a19af8b0b3ebb55f4333c192c473d2fd5a7bff096632ac7366e7f",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-22_mvcnet_group_anchor_001_lab10-full-w1",
              "transaction_id": "2026-12-22_mvcnet_group_anchor_001_lab10-tx",
              "transfer_bytes": 27430672,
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
        "mvcnet_coarse_recheck_analysis": {
          "arm_pass": {
            "A": false
          },
          "check_count": 54,
          "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "A": 62.26851851851852,
                "M4": 59.375,
                "S": 62.02739197530864
              },
              "arm_pass": {
                "A": false
              },
              "contrasts_pp": {
                "A-M4": {
                  "by_person": {
                    "0": -0.78125,
                    "1": 3.3854166666666665,
                    "2": -0.78125,
                    "3": 3.4722222222222223,
                    "4": 7.118055555555555,
                    "5": 7.118055555555555,
                    "6": 4.340277777777778,
                    "7": 1.2152777777777777,
                    "8": 0.9548611111111112
                  },
                  "by_seed": {
                    "16": 3.317901234567901,
                    "17": 2.4691358024691357
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": true,
                    "minimum": true,
                    "people_positive": true,
                    "seed_positive": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 4,
                  "leave_one_out_pp": {
                    "0": 3.3528645833333335,
                    "1": 2.83203125,
                    "2": 3.3528645833333335,
                    "3": 2.8211805555555554,
                    "4": 2.365451388888889,
                    "5": 2.365451388888889,
                    "6": 2.712673611111111,
                    "7": 3.103298611111111,
                    "8": 3.1358506944444446
                  },
                  "mean": 2.8935185185185186,
                  "mean_excluding_largest_gain_person": 2.365451388888889,
                  "new_correct": 1075,
                  "new_wrong": 775,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    1.0802469135802468,
                    4.764660493827161
                  ],
                  "positive_people": 7,
                  "threshold_pp": 1.0
                },
                "A-S": {
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": 0.1736111111111111,
                    "2": 1.7361111111111112,
                    "3": -1.6493055555555556,
                    "4": -1.8229166666666667,
                    "5": 4.253472222222222,
                    "6": -0.5208333333333334,
                    "7": 0.0,
                    "8": 0.3472222222222222
                  },
                  "by_seed": {
                    "16": 0.7716049382716049,
                    "17": -0.28935185185185186
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "people_positive": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 5,
                  "leave_one_out_pp": {
                    "0": 0.3146701388888889,
                    "1": 0.2495659722222222,
                    "2": 0.054253472222222224,
                    "3": 0.4774305555555556,
                    "4": 0.4991319444444444,
                    "5": -0.2604166666666667,
                    "6": 0.3363715277777778,
                    "7": 0.2712673611111111,
                    "8": 0.22786458333333334
                  },
                  "mean": 0.24112654320987653,
                  "mean_excluding_largest_gain_person": -0.2604166666666667,
                  "new_correct": 733,
                  "new_wrong": 708,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.7716049382716049,
                    1.4660493827160495
                  ],
                  "positive_people": 4,
                  "threshold_pp": 0.6
                },
                "S-M4": {
                  "by_person": {
                    "0": -0.4340277777777778,
                    "1": 3.2118055555555554,
                    "2": -2.517361111111111,
                    "3": 5.121527777777778,
                    "4": 8.940972222222221,
                    "5": 2.8645833333333335,
                    "6": 4.861111111111111,
                    "7": 1.2152777777777777,
                    "8": 0.6076388888888888
                  },
                  "by_seed": {
                    "16": 2.5462962962962963,
                    "17": 2.7584876543209877
                  },
                  "largest_gain_person": 4,
                  "mean": 2.652391975308642,
                  "mean_excluding_largest_gain_person": 1.8663194444444444,
                  "new_correct": 1267,
                  "new_wrong": 992
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "A": {
                  "median_seconds": 259.5635,
                  "observed_without_contention": 0
                },
                "M4": {
                  "median_seconds": 253.806,
                  "observed_without_contention": 0
                },
                "S": {
                  "median_seconds": 261.07550000000003,
                  "observed_without_contention": 0
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "source_probes": {
                  "fit-A-BNCI2014001-seed16-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.695825574173276,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.999587842092009,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08879169821739197,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.893225589976235,
                        2.205112325653909,
                        9.925559930193739,
                        2.3770489170385014
                      ],
                      "head_grad_cos": [
                        0.37510328152322936,
                        0.4303091530374525,
                        0.4091516543810979
                      ],
                      "loss_by_route": [
                        1.406754493713379,
                        1.3640458583831787,
                        1.419670820236206,
                        1.4391562938690186
                      ],
                      "raw_loss_parts": [
                        [
                          2.8378143310546875,
                          2.7918131351470947
                        ],
                        [
                          2.8378143310546875,
                          2.7918131351470947
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010794797912240028,
                        0.009727599564939737,
                        0.010731169022619724,
                        0.012174054514616728
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.245468077977676,
                      "detail_logit_rms": 0.6072994584636865,
                      "detail_rms": 0.9995835732746918,
                      "detail_weight": 0.5760580912904562,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05798922851681709,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.977570631566392,
                        1.8495543596920416,
                        7.696897683083994,
                        2.220169609551217
                      ],
                      "head_grad_cos": [
                        0.3393961375587625,
                        0.40728696854625274,
                        0.3758595590270233
                      ],
                      "loss_by_route": [
                        0.9528807401657104,
                        0.959356963634491,
                        0.914654552936554,
                        1.0126919746398926
                      ],
                      "raw_loss_parts": [
                        [
                          2.065730571746826,
                          1.3889073133468628
                        ],
                        [
                          2.2673850059509277,
                          1.9571455717086792
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011204693699255586,
                        0.010748611995950341,
                        0.0108559625223279,
                        0.010730065405368805
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.9560890478773403,
                      "detail_logit_rms": 0.8747381400838552,
                      "detail_rms": 0.9993663746407447,
                      "detail_weight": 1.0946189312678747,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04065955430269241,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.116413833914946,
                        1.5708533589970541,
                        6.146401164454893,
                        1.2624737409962652
                      ],
                      "head_grad_cos": [
                        0.2937892133459983,
                        0.1418820590000504,
                        0.33954605211243705
                      ],
                      "loss_by_route": [
                        0.5626776218414307,
                        0.6383506059646606,
                        0.6007745862007141,
                        0.6407262682914734
                      ],
                      "raw_loss_parts": [
                        [
                          1.4132704734802246,
                          0.7555174827575684
                        ],
                        [
                          1.6774272918701172,
                          1.0388431549072266
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014237970549402235,
                        0.014273477368988097,
                        0.013454700736474479,
                        0.015617705641509216
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.045180288182524,
                      "detail_logit_rms": 0.8611354179239608,
                      "detail_rms": 0.9993006526362669,
                      "detail_weight": 1.1721982953862427,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04631774127483368,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.245563606670967,
                        1.1626966741733606,
                        10.378674344309063,
                        1.4961007702462377
                      ],
                      "head_grad_cos": [
                        0.45924817534892215,
                        0.33484734726710397,
                        0.4245052782706713
                      ],
                      "loss_by_route": [
                        0.6418378949165344,
                        0.6061818599700928,
                        0.6763830184936523,
                        0.6705833077430725
                      ],
                      "raw_loss_parts": [
                        [
                          1.4382374286651611,
                          0.8920865058898926
                        ],
                        [
                          1.6853506565093994,
                          1.174297571182251
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014111375727225095,
                        0.014743908774107695,
                        0.013757062908553053,
                        0.01500368864799384
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed16-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.888329552114554,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996471638980262,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08854493498802185,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.91331162997656,
                        2.0229230107009473,
                        10.607087735644452,
                        2.454219685354253
                      ],
                      "head_grad_cos": [
                        0.36394758268800936,
                        0.42061310105836336,
                        0.41249975142005135
                      ],
                      "loss_by_route": [
                        1.4021103382110596,
                        1.3605408668518066,
                        1.4244545698165894,
                        1.437211036682129
                      ],
                      "raw_loss_parts": [
                        [
                          2.8457727432250977,
                          2.778543472290039
                        ],
                        [
                          2.8457727432250977,
                          2.778543472290039
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010778415482491255,
                        0.009751883801072836,
                        0.01065734913572669,
                        0.00986612169072032
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.268563762366457,
                      "detail_logit_rms": 0.5652537033151911,
                      "detail_rms": 0.9995509406380889,
                      "detail_weight": 0.5615660692726874,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.061554573476314545,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.501016988003938,
                        1.8231725193644643,
                        7.901033757106506,
                        2.220752756738757
                      ],
                      "head_grad_cos": [
                        0.32408302456641613,
                        0.37623163323582975,
                        0.2979200973028597
                      ],
                      "loss_by_route": [
                        1.0339930057525635,
                        0.9804328680038452,
                        0.9554196000099182,
                        1.0156384706497192
                      ],
                      "raw_loss_parts": [
                        [
                          2.1291775703430176,
                          1.5206739902496338
                        ],
                        [
                          2.232724189758301,
                          2.0883917808532715
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01203344902023673,
                        0.011558969505131245,
                        0.01159840659238398,
                        0.010639673564583063
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.1806626097622748,
                      "detail_logit_rms": 0.8318361734850993,
                      "detail_rms": 0.9993051835489237,
                      "detail_weight": 1.093509703666169,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04767736420035362,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.909625782297152,
                        1.4921916081756414,
                        10.6007343229913,
                        1.5219991652979563
                      ],
                      "head_grad_cos": [
                        0.17293918873404387,
                        0.4059187617318066,
                        0.2599950521864693
                      ],
                      "loss_by_route": [
                        0.6446218490600586,
                        0.6968373656272888,
                        0.5544366836547852,
                        0.553329348564148
                      ],
                      "raw_loss_parts": [
                        [
                          1.3537535667419434,
                          0.9197916388511658
                        ],
                        [
                          1.4128546714782715,
                          1.2120506763458252
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012654202757403255,
                        0.013777948915958405,
                        0.012771210227867869,
                        0.01468777463725246
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.9832308258376874,
                      "detail_logit_rms": 0.7877536064617695,
                      "detail_rms": 0.9992003915254632,
                      "detail_weight": 1.1668203490344602,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04623829573392868,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.601954292388873,
                        1.22074469010036,
                        11.446200677947227,
                        1.440432170495023
                      ],
                      "head_grad_cos": [
                        0.4485032691146629,
                        0.2716727754056114,
                        0.3670248306447639
                      ],
                      "loss_by_route": [
                        0.5841478705406189,
                        0.6870973706245422,
                        0.5536806583404541,
                        0.7320225238800049
                      ],
                      "raw_loss_parts": [
                        [
                          1.3746079206466675,
                          0.8939242362976074
                        ],
                        [
                          1.56965970993042,
                          1.275705099105835
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013354273047298193,
                        0.014101258828304708,
                        0.01428909134119749,
                        0.014866066463582683
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed16-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.715417569990245,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996610898327432,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08831287920475006,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.915061919274628,
                        1.9750443329185279,
                        11.41627139976956,
                        2.4716731497614375
                      ],
                      "head_grad_cos": [
                        0.35898950444704686,
                        0.4072985263659067,
                        0.4134347908999913
                      ],
                      "loss_by_route": [
                        1.4019804000854492,
                        1.3579903841018677,
                        1.4145214557647705,
                        1.4335390329360962
                      ],
                      "raw_loss_parts": [
                        [
                          2.840569257736206,
                          2.7674617767333984
                        ],
                        [
                          2.840569257736206,
                          2.7674617767333984
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010856492910534143,
                        0.009788041701540351,
                        0.009738046443089843,
                        0.009929465595632792
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.246980179489729,
                      "detail_logit_rms": 0.5440910192831854,
                      "detail_rms": 0.9996485274778055,
                      "detail_weight": 0.5405206199642224,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06357786059379578,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.698181037876916,
                        1.8140757202266893,
                        11.536764741027154,
                        2.2797483065526456
                      ],
                      "head_grad_cos": [
                        0.3390129022265216,
                        0.3891731099604472,
                        0.3569003018428314
                      ],
                      "loss_by_route": [
                        1.0277063846588135,
                        1.0384533405303955,
                        0.9885626435279846,
                        1.0321502685546875
                      ],
                      "raw_loss_parts": [
                        [
                          2.1858532428741455,
                          1.6127926111221313
                        ],
                        [
                          2.2885589599609375,
                          2.0865402221679688
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011700368486344814,
                        0.010938936611637473,
                        0.011063574347645044,
                        0.011799052823334932
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.084995253161513,
                      "detail_logit_rms": 0.7893479442500853,
                      "detail_rms": 0.9994011622445793,
                      "detail_weight": 1.0380988271988654,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05338439345359802,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.672354526129116,
                        1.8617411626745886,
                        9.098352103144517,
                        1.2783879218677652
                      ],
                      "head_grad_cos": [
                        0.3154741594993717,
                        0.36567056705058665,
                        0.36007187400539925
                      ],
                      "loss_by_route": [
                        0.704562246799469,
                        0.6927318572998047,
                        0.6837037801742554,
                        0.6394120454788208
                      ],
                      "raw_loss_parts": [
                        [
                          1.3265178203582764,
                          1.1452234983444214
                        ],
                        [
                          1.5332363843917847,
                          1.4358422756195068
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01099929679185152,
                        0.014202663049218245,
                        0.010532426640565973,
                        0.009974592675916938
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.0693236399133315,
                      "detail_logit_rms": 0.8459715648084035,
                      "detail_rms": 0.9993077755131288,
                      "detail_weight": 1.1280398332670214,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04634925350546837,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        11.604173480041293,
                        1.1186265362708339,
                        9.790666090482215,
                        1.3533742756184828
                      ],
                      "head_grad_cos": [
                        0.2916118504498121,
                        0.24243426038881477,
                        0.27332849941844045
                      ],
                      "loss_by_route": [
                        0.6792494058609009,
                        0.7071725130081177,
                        0.650090217590332,
                        0.7491371631622314
                      ],
                      "raw_loss_parts": [
                        [
                          1.6156103610992432,
                          0.9203605651855469
                        ],
                        [
                          1.7150139808654785,
                          1.320313811302185
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013366886996664107,
                        0.01488377503119409,
                        0.015459161080798367,
                        0.013819270650856197
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed16-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.78734713134338,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996441160301035,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08889429271221161,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.81628494369878,
                        1.9525735973992122,
                        13.064752504426496,
                        2.69941337291858
                      ],
                      "head_grad_cos": [
                        0.40795343462697076,
                        0.45700451796099506,
                        0.43916397046072086
                      ],
                      "loss_by_route": [
                        1.402596116065979,
                        1.3620655536651611,
                        1.4293689727783203,
                        1.4322612285614014
                      ],
                      "raw_loss_parts": [
                        [
                          2.8321573734283447,
                          2.7941346168518066
                        ],
                        [
                          2.8321573734283447,
                          2.7941346168518066
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010807395679876208,
                        0.009764025686308742,
                        0.01074485806748271,
                        0.009867186890915036
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.2455352123328005,
                      "detail_logit_rms": 0.5219773279556905,
                      "detail_rms": 0.9995410341281998,
                      "detail_weight": 0.562073801378438,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06385058164596558,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.016684705178888,
                        1.948206749130481,
                        8.70237803672125,
                        2.033784473644883
                      ],
                      "head_grad_cos": [
                        0.29186791528609024,
                        0.42453362361433744,
                        0.27555628116019903
                      ],
                      "loss_by_route": [
                        0.9999920129776001,
                        0.9823547601699829,
                        0.9263838529586792,
                        1.005554437637329
                      ],
                      "raw_loss_parts": [
                        [
                          1.9670255184173584,
                          1.6524934768676758
                        ],
                        [
                          2.133589267730713,
                          2.0754616260528564
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012258542148629203,
                        0.011292425449937582,
                        0.01129530230537057,
                        0.012760098790749907
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.30599245221409,
                      "detail_logit_rms": 0.8122300041098438,
                      "detail_rms": 0.9994244361534632,
                      "detail_weight": 1.0607959994015055,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.051319971680641174,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.187337120163285,
                        1.5967882945656942,
                        7.278366617898965,
                        1.4627701588501587
                      ],
                      "head_grad_cos": [
                        0.2552925701850984,
                        0.21713799392748645,
                        0.21619783141601118
                      ],
                      "loss_by_route": [
                        0.7665458917617798,
                        0.7328944206237793,
                        0.7280759811401367,
                        0.673322856426239
                      ],
                      "raw_loss_parts": [
                        [
                          1.4361472129821777,
                          1.2549679279327393
                        ],
                        [
                          1.5075874328613281,
                          1.6029757261276245
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011894691386260092,
                        0.013310983194969594,
                        0.01390392321627587,
                        0.013020378159126267
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.589333133248375,
                      "detail_logit_rms": 0.8564801590318518,
                      "detail_rms": 0.9992708611249795,
                      "detail_weight": 1.1384805388151236,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03521906957030296,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.289480862513096,
                        1.0604033140517664,
                        6.618960535654375,
                        1.0627191734284536
                      ],
                      "head_grad_cos": [
                        0.4100462025333738,
                        0.2857674648878884,
                        0.36443700188372585
                      ],
                      "loss_by_route": [
                        0.5819233655929565,
                        0.5100592970848083,
                        0.5668152570724487,
                        0.5052550435066223
                      ],
                      "raw_loss_parts": [
                        [
                          1.3363912105560303,
                          0.5662817358970642
                        ],
                        [
                          1.5107135772705078,
                          0.9147194623947144
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013286574743688107,
                        0.014466017484664917,
                        0.011661527736578137,
                        0.012903741138870828
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed16-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.757985878085294,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996426236011278,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08882463723421097,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.817591082304077,
                        1.8730867487735872,
                        12.012008490239877,
                        2.651241284189873
                      ],
                      "head_grad_cos": [
                        0.3928170644858483,
                        0.4280858350267382,
                        0.4213821466153953
                      ],
                      "loss_by_route": [
                        1.3979957103729248,
                        1.3693102598190308,
                        1.41933012008667,
                        1.4270778894424438
                      ],
                      "raw_loss_parts": [
                        [
                          2.8228724002838135,
                          2.790841579437256
                        ],
                        [
                          2.8228724002838135,
                          2.790841579437256
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010773172602057457,
                        0.009752036770805717,
                        0.010729957837611437,
                        0.009866141248494387
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.3134983763143815,
                      "detail_logit_rms": 0.5124841126440152,
                      "detail_rms": 0.9995205151649853,
                      "detail_weight": 0.559662853775526,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06044943258166313,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.548132546786551,
                        2.127616678002085,
                        8.674082560242676,
                        2.0052867221293567
                      ],
                      "head_grad_cos": [
                        0.3732259242100636,
                        0.4303244006926842,
                        0.32734799840311635
                      ],
                      "loss_by_route": [
                        0.9953699707984924,
                        1.0079610347747803,
                        0.9532532691955566,
                        1.0251553058624268
                      ],
                      "raw_loss_parts": [
                        [
                          2.0652425289154053,
                          1.528743028640747
                        ],
                        [
                          2.2400031089782715,
                          2.129490852355957
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012053628917783499,
                        0.013546866830438375,
                        0.011674860026687384,
                        0.011415270622819662
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.671678479192933,
                      "detail_logit_rms": 0.8294631483521435,
                      "detail_rms": 0.9992924781360646,
                      "detail_weight": 1.07550213473345,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05545135587453842,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.149799203232709,
                        1.6651335932563165,
                        10.25512387726961,
                        1.603711590639998
                      ],
                      "head_grad_cos": [
                        0.3164620893681803,
                        0.3531560691257443,
                        0.2234898426513305
                      ],
                      "loss_by_route": [
                        0.6715059876441956,
                        0.738604724407196,
                        0.7907932996749878,
                        0.7842185497283936
                      ],
                      "raw_loss_parts": [
                        [
                          1.5221492052078247,
                          1.2734620571136475
                        ],
                        [
                          1.6116623878479004,
                          1.5629714727401733
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011981576062680688,
                        0.013570010254625231,
                        0.014289860155258793,
                        0.013747540915382217
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.144321492722879,
                      "detail_logit_rms": 0.9401997466973077,
                      "detail_rms": 0.9991848949193346,
                      "detail_weight": 1.171725098377207,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03972262516617775,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.213588068343858,
                        1.1810591249323465,
                        8.084108000042795,
                        1.4362923314481442
                      ],
                      "head_grad_cos": [
                        0.4397173918247541,
                        0.40308141877610193,
                        0.43107269955792693
                      ],
                      "loss_by_route": [
                        0.6265847682952881,
                        0.5292706489562988,
                        0.5941287875175476,
                        0.609991192817688
                      ],
                      "raw_loss_parts": [
                        [
                          1.4723185300827026,
                          0.675713300704956
                        ],
                        [
                          1.5311405658721924,
                          1.0407780408859253
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012906751362606883,
                        0.014990201164891914,
                        0.015135171324800467,
                        0.015556358244793955
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed16-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.656392548315465,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.999650307356158,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08878660947084427,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.728571819957424,
                        1.963583610233097,
                        11.803494465948274,
                        2.6221817984875724
                      ],
                      "head_grad_cos": [
                        0.3902322957900119,
                        0.43215930550733556,
                        0.4274658804795469
                      ],
                      "loss_by_route": [
                        1.3968178033828735,
                        1.3569400310516357,
                        1.4146268367767334,
                        1.4282952547073364
                      ],
                      "raw_loss_parts": [
                        [
                          2.8081817626953125,
                          2.7884981632232666
                        ],
                        [
                          2.8081817626953125,
                          2.7884981632232666
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010841657873243093,
                        0.009796808240935206,
                        0.010795756010338664,
                        0.00991227850317955
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.199261539382607,
                      "detail_logit_rms": 0.5046067429775365,
                      "detail_rms": 0.9995471013023391,
                      "detail_weight": 0.5656277644967149,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.061885666102170944,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.373855396290262,
                        2.0834204634587095,
                        12.658887998173908,
                        2.188406903475826
                      ],
                      "head_grad_cos": [
                        0.32638969716015526,
                        0.38632799982386445,
                        0.3336276791394119
                      ],
                      "loss_by_route": [
                        1.0036288499832153,
                        0.9883435964584351,
                        0.9717894792556763,
                        1.023237705230713
                      ],
                      "raw_loss_parts": [
                        [
                          2.1637630462646484,
                          1.5698453187942505
                        ],
                        [
                          2.236135482788086,
                          2.004255771636963
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013091626577079296,
                        0.012709899339824915,
                        0.011421927716583014,
                        0.012256989546585828
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.4888132908800604,
                      "detail_logit_rms": 0.8400168165115671,
                      "detail_rms": 0.9994016863353291,
                      "detail_weight": 1.0872282680663228,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05167531594634056,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.129616868516944,
                        1.6076107039539869,
                        12.860745692918735,
                        1.683492101568152
                      ],
                      "head_grad_cos": [
                        0.2707478354168829,
                        0.19962137119995,
                        0.28161626435182197
                      ],
                      "loss_by_route": [
                        0.9038314819335938,
                        0.7531076669692993,
                        0.7268519401550293,
                        0.6364881992340088
                      ],
                      "raw_loss_parts": [
                        [
                          1.44973623752594,
                          1.2848187685012817
                        ],
                        [
                          1.5375101566314697,
                          1.7684931755065918
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012884098097856622,
                        0.012704195803962648,
                        0.012112652340192653,
                        0.012052548700012267
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.0433532335187765,
                      "detail_logit_rms": 0.8324902093431257,
                      "detail_rms": 0.9992849434842378,
                      "detail_weight": 1.1841743449186817,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04085782915353775,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.068138139015844,
                        1.2976170586528224,
                        7.059402416051965,
                        1.5059079715544728
                      ],
                      "head_grad_cos": [
                        0.40159012980928954,
                        0.32579116355979587,
                        0.460869846726233
                      ],
                      "loss_by_route": [
                        0.6133404970169067,
                        0.4672695994377136,
                        0.7064226269721985,
                        0.5758296847343445
                      ],
                      "raw_loss_parts": [
                        [
                          1.34837806224823,
                          0.7514315843582153
                        ],
                        [
                          1.5884231328964233,
                          1.037492036819458
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013438887428492308,
                        0.015017875695775729,
                        0.014943500515073538,
                        0.014427644200623035
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed16-outer6": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.84478531065518,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996425301560597,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08873188495635986,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.246752734185187,
                        1.8524820971170302,
                        10.128130104681986,
                        2.469623847868639
                      ],
                      "head_grad_cos": [
                        0.3422302492575484,
                        0.39007887936006047,
                        0.3928712917497772
                      ],
                      "loss_by_route": [
                        1.410260796546936,
                        1.3617836236953735,
                        1.4330817461013794,
                        1.423254132270813
                      ],
                      "raw_loss_parts": [
                        [
                          2.8408398628234863,
                          2.7875401973724365
                        ],
                        [
                          2.8408398628234863,
                          2.7875401973724365
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010799364070408046,
                        0.009756257757544518,
                        0.010781489312648773,
                        0.009860501158982515
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.3544347305191184,
                      "detail_logit_rms": 0.43563413347061575,
                      "detail_rms": 0.9995468494092066,
                      "detail_weight": 0.5355414723540171,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06312214583158493,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.329519349295254,
                        1.6778328157078093,
                        8.205884588258302,
                        2.780363482450681
                      ],
                      "head_grad_cos": [
                        0.38557382798950113,
                        0.35812359409265865,
                        0.3727501732219527
                      ],
                      "loss_by_route": [
                        1.0085887908935547,
                        1.042326807975769,
                        0.9817579388618469,
                        1.0119664669036865
                      ],
                      "raw_loss_parts": [
                        [
                          2.0239813327789307,
                          1.6820164918899536
                        ],
                        [
                          2.2905051708221436,
                          2.0927767753601074
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012714601820334792,
                        0.01251485850661993,
                        0.011671086307615042,
                        0.010425109067000449
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.558902513846351,
                      "detail_logit_rms": 0.83271135794148,
                      "detail_rms": 0.9993335259606451,
                      "detail_weight": 1.0639181346053102,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.055682502686977386,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.169517326400587,
                        1.7054740766876784,
                        11.025591337791052,
                        1.7326800324594909
                      ],
                      "head_grad_cos": [
                        0.269179002218346,
                        0.4136693769742149,
                        0.31797919263493
                      ],
                      "loss_by_route": [
                        0.7820772528648376,
                        0.7614520788192749,
                        0.6610981225967407,
                        0.7417724132537842
                      ],
                      "raw_loss_parts": [
                        [
                          1.3741192817687988,
                          1.318753957748413
                        ],
                        [
                          1.5106850862503052,
                          1.6892414093017578
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013723932595281596,
                        0.01488304952906594,
                        0.01316694324486889,
                        0.0149018183874432
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.264791519712799,
                      "detail_logit_rms": 0.9119772522690901,
                      "detail_rms": 0.9992475867679086,
                      "detail_weight": 1.1656859705780926,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04283533990383148,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.442525714559242,
                        1.1031441327087268,
                        9.474201458098184,
                        1.0726533694373048
                      ],
                      "head_grad_cos": [
                        0.287864070591582,
                        0.29404817206645667,
                        0.330059765606074
                      ],
                      "loss_by_route": [
                        0.5445032119750977,
                        0.5557855367660522,
                        0.6638971567153931,
                        0.6013182997703552
                      ],
                      "raw_loss_parts": [
                        [
                          1.283214807510376,
                          0.7851318717002869
                        ],
                        [
                          1.4677724838256836,
                          1.1948894262313843
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012281139597689616,
                        0.012992751464480534,
                        0.014806373044848442,
                        0.012700179599960393
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed16-outer7": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.680294924230916,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996615926052163,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08942744135856628,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.6511002941649915,
                        1.743993246734187,
                        9.199375481029042,
                        2.477374672819628
                      ],
                      "head_grad_cos": [
                        0.32425351366581473,
                        0.36572820946643947,
                        0.3443446907350889
                      ],
                      "loss_by_route": [
                        1.4258403778076172,
                        1.377252221107483,
                        1.4299867153167725,
                        1.4268512725830078
                      ],
                      "raw_loss_parts": [
                        [
                          2.8387861251831055,
                          2.8211443424224854
                        ],
                        [
                          2.8387861251831055,
                          2.8211443424224854
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010859905509278178,
                        0.009788695024326444,
                        0.010846202727407217,
                        0.009934076108038425
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.710552073327557,
                      "detail_logit_rms": 0.4966347930116959,
                      "detail_rms": 0.9996026469920658,
                      "detail_weight": 0.5825216692898072,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.061728812754154205,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.776538854945664,
                        1.6283972713227692,
                        9.621836775825626,
                        2.9105998640180935
                      ],
                      "head_grad_cos": [
                        0.3739222091452728,
                        0.39647056143563186,
                        0.4002506550177445
                      ],
                      "loss_by_route": [
                        1.0427734851837158,
                        1.0536900758743286,
                        0.9740046262741089,
                        1.0263698101043701
                      ],
                      "raw_loss_parts": [
                        [
                          2.1625545024871826,
                          1.584989309310913
                        ],
                        [
                          2.245722770690918,
                          2.2004096508026123
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010493479203432798,
                        0.0131779620423913,
                        0.01027372432872653,
                        0.011549268499948084
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.3510197369080004,
                      "detail_logit_rms": 0.902192117759035,
                      "detail_rms": 0.9993293937577047,
                      "detail_weight": 1.0553580554601227,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04863419011235237,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.99623858097153,
                        1.6462062971144298,
                        9.398325756385859,
                        1.425480940562019
                      ],
                      "head_grad_cos": [
                        0.30700007994344714,
                        0.4733098092623087,
                        0.438679319939805
                      ],
                      "loss_by_route": [
                        0.6953235864639282,
                        0.6571930646896362,
                        0.6251955032348633,
                        0.6437439322471619
                      ],
                      "raw_loss_parts": [
                        [
                          1.0922430753707886,
                          1.036458134651184
                        ],
                        [
                          1.3911187648773193,
                          1.7230924367904663
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012794327572919428,
                        0.011870939983054996,
                        0.01330921333283186,
                        0.01075905142351985
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.1219322386671315,
                      "detail_logit_rms": 0.8760696273722709,
                      "detail_rms": 0.9991816468348151,
                      "detail_weight": 1.1342192845207408,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04484839737415314,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.115027137261581,
                        1.0626805717440064,
                        9.03908819001994,
                        1.2703594485287315
                      ],
                      "head_grad_cos": [
                        0.2887683540730699,
                        0.2459311721488112,
                        0.2696037686932615
                      ],
                      "loss_by_route": [
                        0.5792211294174194,
                        0.5299115180969238,
                        0.6251764297485352,
                        0.6044657230377197
                      ],
                      "raw_loss_parts": [
                        [
                          1.3065193891525269,
                          0.8353790640830994
                        ],
                        [
                          1.4522552490234375,
                          1.0833958387374878
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014961364169721492,
                        0.01398217212408781,
                        0.014168278605211526,
                        0.014580272138118744
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed16-outer8": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.744958907780777,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996496704525122,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09042810648679733,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.367603975420782,
                        1.681260341637246,
                        9.405585729695385,
                        2.5559303632849195
                      ],
                      "head_grad_cos": [
                        0.35314656397024236,
                        0.3720392731822694,
                        0.32337676673111115
                      ],
                      "loss_by_route": [
                        1.4293386936187744,
                        1.3811999559402466,
                        1.431749701499939,
                        1.4428207874298096
                      ],
                      "raw_loss_parts": [
                        [
                          2.813408374786377,
                          2.8717007637023926
                        ],
                        [
                          2.813408374786377,
                          2.8717007637023926
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011151900980621576,
                        0.009926578029990196,
                        0.01084828726015985,
                        0.01069681579247117
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.350255121049073,
                      "detail_logit_rms": 0.4849253537480348,
                      "detail_rms": 0.9994582982208506,
                      "detail_weight": 0.5724450575958405,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.053449179977178574,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.267492575546266,
                        1.6854982526428326,
                        7.808789072770964,
                        2.440619589795175
                      ],
                      "head_grad_cos": [
                        0.3437285529493341,
                        0.3652294784956489,
                        0.35673102803731904
                      ],
                      "loss_by_route": [
                        0.9696784019470215,
                        0.9331021308898926,
                        0.8927236199378967,
                        0.8900032043457031
                      ],
                      "raw_loss_parts": [
                        [
                          2.0598995685577393,
                          1.2826578617095947
                        ],
                        [
                          2.270761728286743,
                          1.7576956748962402
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013317644712515175,
                        0.013492179103195667,
                        0.012158356606960297,
                        0.011252944823354483
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.5415312057426265,
                      "detail_logit_rms": 0.8848277209580441,
                      "detail_rms": 0.9994282631808019,
                      "detail_weight": 1.0440427139497293,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06093157082796097,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        11.078041652079758,
                        2.663996137865564,
                        14.633304616092179,
                        1.7826569771161882
                      ],
                      "head_grad_cos": [
                        0.46858836924339464,
                        0.49064946460762604,
                        0.6034499028952223
                      ],
                      "loss_by_route": [
                        0.8705509901046753,
                        0.7664450407028198,
                        0.7430398464202881,
                        0.8639786243438721
                      ],
                      "raw_loss_parts": [
                        [
                          1.2062668800354004,
                          1.5514326095581055
                        ],
                        [
                          1.650092363357544,
                          2.0802369117736816
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012680313549935818,
                        0.012453462346456945,
                        0.011915638577193022,
                        0.01184643479064107
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.800539996725166,
                      "detail_logit_rms": 0.8656678927451245,
                      "detail_rms": 0.999254833459707,
                      "detail_weight": 1.1122052457653777,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.043084967881441116,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.611009040030444,
                        0.9840968169287797,
                        7.533336946894187,
                        1.0119073338253577
                      ],
                      "head_grad_cos": [
                        0.32225320021418996,
                        0.3039101157336973,
                        0.3424244347879469
                      ],
                      "loss_by_route": [
                        0.5458053350448608,
                        0.5047626495361328,
                        0.593681275844574,
                        0.5940569639205933
                      ],
                      "raw_loss_parts": [
                        [
                          1.1569395065307617,
                          0.8024550080299377
                        ],
                        [
                          1.3834811449050903,
                          1.1337368488311768
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011869542351632845,
                        0.011947479681111872,
                        0.011715291766449809,
                        0.013524082722142339
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed17-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.410118911636585,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994926025074458,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08940169960260391,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.448433636833549,
                        1.6724782749752338,
                        13.380454763203256,
                        5.246259500700641
                      ],
                      "head_grad_cos": [
                        0.6326419899772676,
                        0.6345900481416595,
                        0.6607812449943844
                      ],
                      "loss_by_route": [
                        1.4317741394042969,
                        1.427354335784912,
                        1.4339486360549927,
                        1.4071602821350098
                      ],
                      "raw_loss_parts": [
                        [
                          2.876582384109497,
                          2.823655128479004
                        ],
                        [
                          2.876582384109497,
                          2.823655128479004
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012093169847503304,
                        0.011053841095417738,
                        0.011454349616542459,
                        0.012331801583059132
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.390263804787565,
                      "detail_logit_rms": 0.5536059773593373,
                      "detail_rms": 0.999629991099867,
                      "detail_weight": 0.5779231251381055,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06028067693114281,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.591336635392006,
                        2.794547999180459,
                        8.20583342765581,
                        2.955402940405828
                      ],
                      "head_grad_cos": [
                        0.5506077258541183,
                        0.5888318252015594,
                        0.541602177958131
                      ],
                      "loss_by_route": [
                        0.9847420454025269,
                        1.0231138467788696,
                        0.9454635977745056,
                        1.0539668798446655
                      ],
                      "raw_loss_parts": [
                        [
                          2.285653591156006,
                          1.4832162857055664
                        ],
                        [
                          2.3893816471099854,
                          1.856321096420288
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01103366882307455,
                        0.011913623893633485,
                        0.012187037151306868,
                        0.012472864138544537
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.6838689717739066,
                      "detail_logit_rms": 0.7849598246633941,
                      "detail_rms": 0.9994724754155432,
                      "detail_weight": 1.0555260905700716,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.047663614153862,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.676577515546159,
                        2.0209141450101744,
                        8.254536578034445,
                        1.4630142786830502
                      ],
                      "head_grad_cos": [
                        0.44900310311397323,
                        0.4826275914004588,
                        0.42255753970389487
                      ],
                      "loss_by_route": [
                        0.8123701214790344,
                        0.8623672723770142,
                        0.7505284547805786,
                        0.6481766700744629
                      ],
                      "raw_loss_parts": [
                        [
                          2.0224545001983643,
                          0.9494398832321167
                        ],
                        [
                          2.116973876953125,
                          1.0580168962478638
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014375291764736176,
                        0.015338025937808197,
                        0.013662073311934364,
                        0.012694776523858309
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8971804583784637,
                      "detail_logit_rms": 0.8300757808236043,
                      "detail_rms": 0.9993245725752617,
                      "detail_weight": 1.1718647186698823,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.047484029084444046,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.806370246599776,
                        1.0490123444258788,
                        9.43156746344822,
                        0.8686915763190153
                      ],
                      "head_grad_cos": [
                        0.17890154482640128,
                        0.20940529229549765,
                        0.2567370997400453
                      ],
                      "loss_by_route": [
                        0.6890147924423218,
                        0.6479724645614624,
                        0.5777269005775452,
                        0.601965069770813
                      ],
                      "raw_loss_parts": [
                        [
                          1.432752251625061,
                          0.9174210429191589
                        ],
                        [
                          1.6473984718322754,
                          1.0357866287231445
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014002415271534119,
                        0.011539072496816516,
                        0.01204703701660037,
                        0.014712576288729906
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed17-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.556466314500715,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995030414473886,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08995968848466873,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.786737494669827,
                        1.8742631281365314,
                        12.931558898094861,
                        5.435398383339132
                      ],
                      "head_grad_cos": [
                        0.6509660105138837,
                        0.6541461860323811,
                        0.6771375565216423
                      ],
                      "loss_by_route": [
                        1.4417383670806885,
                        1.4323937892913818,
                        1.4444876909255981,
                        1.4209152460098267
                      ],
                      "raw_loss_parts": [
                        [
                          2.8900344371795654,
                          2.8495004177093506
                        ],
                        [
                          2.8900344371795654,
                          2.8495004177093506
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012079610023647547,
                        0.011013110401108861,
                        0.011410241015255451,
                        0.012245312798768282
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.327917062146287,
                      "detail_logit_rms": 0.499103017048429,
                      "detail_rms": 0.9995643934928703,
                      "detail_weight": 0.5656686659651954,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06229734048247337,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.6460902273542235,
                        2.588498952755817,
                        9.789887425859991,
                        3.0476715760641513
                      ],
                      "head_grad_cos": [
                        0.5787702492177014,
                        0.556799190599593,
                        0.5584748703169009
                      ],
                      "loss_by_route": [
                        0.9284019470214844,
                        0.9841285347938538,
                        0.9029320478439331,
                        1.0314953327178955
                      ],
                      "raw_loss_parts": [
                        [
                          2.0329723358154297,
                          1.5997135639190674
                        ],
                        [
                          2.2111287117004395,
                          1.850101113319397
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011167617049068213,
                        0.013794704806059599,
                        0.011722901836037636,
                        0.012497820309363306
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.323507240143026,
                      "detail_logit_rms": 0.7892417861952427,
                      "detail_rms": 0.9994713257412713,
                      "detail_weight": 1.102207618838653,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04722018912434578,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.128905099488595,
                        1.637443882588424,
                        8.76208496456767,
                        1.5677593972509472
                      ],
                      "head_grad_cos": [
                        0.4055368007791935,
                        0.39028669276802874,
                        0.29642277981387877
                      ],
                      "loss_by_route": [
                        0.7819176912307739,
                        0.8033850789070129,
                        0.6092284917831421,
                        0.6703997850418091
                      ],
                      "raw_loss_parts": [
                        [
                          1.6897224187850952,
                          0.9512288570404053
                        ],
                        [
                          1.7964577674865723,
                          1.2924529314041138
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014549803981935838,
                        0.014421093525015749,
                        0.013249259849544615,
                        0.012935993319842964
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.0660011274865706,
                      "detail_logit_rms": 0.8442684616169562,
                      "detail_rms": 0.9993574955897252,
                      "detail_weight": 1.1916403673299634,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.043638676404953,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.407662050103445,
                        1.2368536549110842,
                        10.455334719716316,
                        0.9736368224934698
                      ],
                      "head_grad_cos": [
                        0.22266258951050205,
                        0.20168323895324072,
                        0.2596709156586626
                      ],
                      "loss_by_route": [
                        0.6330970525741577,
                        0.5317055583000183,
                        0.5675803422927856,
                        0.5680432319641113
                      ],
                      "raw_loss_parts": [
                        [
                          1.2946083545684814,
                          0.8449106216430664
                        ],
                        [
                          1.489085078239441,
                          0.9722483158111572
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.015176188100667787,
                        0.011209947115276009,
                        0.014868291320624394,
                        0.015444988152012229
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed17-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.5444566955336425,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995255427245283,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08943795412778854,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.028265391657522,
                        2.0395455728797054,
                        12.170988853864754,
                        5.818632774439626
                      ],
                      "head_grad_cos": [
                        0.6707180469009026,
                        0.6656397659013288,
                        0.6931501379573018
                      ],
                      "loss_by_route": [
                        1.437361240386963,
                        1.4341404438018799,
                        1.443331003189087,
                        1.4093416929244995
                      ],
                      "raw_loss_parts": [
                        [
                          2.900454044342041,
                          2.8237204551696777
                        ],
                        [
                          2.900454044342041,
                          2.8237204551696777
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012234164401888847,
                        0.011088850209489465,
                        0.0115210663061589,
                        0.012365190545096993
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.857596310690153,
                      "detail_logit_rms": 0.5182282300825951,
                      "detail_rms": 0.999611564735618,
                      "detail_weight": 0.5488063757075932,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06405278295278549,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.457675599190577,
                        2.6196817533583956,
                        9.353202059654903,
                        3.128394016621763
                      ],
                      "head_grad_cos": [
                        0.5866766270200809,
                        0.5543186353722555,
                        0.5675849050903067
                      ],
                      "loss_by_route": [
                        1.0504224300384521,
                        1.0919502973556519,
                        1.0265480279922485,
                        1.1287702322006226
                      ],
                      "raw_loss_parts": [
                        [
                          2.342433452606201,
                          1.68214750289917
                        ],
                        [
                          2.493715763092041,
                          2.077085256576538
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012245669844560325,
                        0.012082633911632001,
                        0.013571484945714474,
                        0.013571699324529618
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.4223646765586087,
                      "detail_logit_rms": 0.8752968339502382,
                      "detail_rms": 0.9993619960245819,
                      "detail_weight": 1.0887291432718524,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04477086663246155,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.135862510049119,
                        1.445564284557504,
                        9.148288093661922,
                        1.5344107936207192
                      ],
                      "head_grad_cos": [
                        0.5176161320961965,
                        0.357389246719095,
                        0.3580717864226902
                      ],
                      "loss_by_route": [
                        0.7100276947021484,
                        0.757729709148407,
                        0.7166943550109863,
                        0.6538609862327576
                      ],
                      "raw_loss_parts": [
                        [
                          1.6382982730865479,
                          0.854830265045166
                        ],
                        [
                          1.9368369579315186,
                          1.2466599941253662
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012157760502304882,
                        0.014133081737327302,
                        0.01391158695332706,
                        0.013989486794343975
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.158473059814965,
                      "detail_logit_rms": 0.7949447701536423,
                      "detail_rms": 0.9992763491588833,
                      "detail_weight": 1.1595934417930227,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04817593842744827,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.628721067282148,
                        1.2857742254519036,
                        9.387760484857234,
                        0.7749891005260469
                      ],
                      "head_grad_cos": [
                        0.23050309734195104,
                        0.32887139432966683,
                        0.3059403508206433
                      ],
                      "loss_by_route": [
                        0.7202935218811035,
                        0.6033976078033447,
                        0.656782329082489,
                        0.6525313258171082
                      ],
                      "raw_loss_parts": [
                        [
                          1.4315810203552246,
                          0.9611613750457764
                        ],
                        [
                          1.8513835668563843,
                          1.0218836069107056
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015353431466792244,
                        0.013707728361623595,
                        0.014101604429015424,
                        0.012665364774875343
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed17-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.637493476232255,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995047528931288,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08988454937934875,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.385655418915624,
                        1.9348716426716879,
                        12.47884730783997,
                        5.887529224394736
                      ],
                      "head_grad_cos": [
                        0.6711920658931669,
                        0.6770794336601484,
                        0.6974374870879225
                      ],
                      "loss_by_route": [
                        1.4351515769958496,
                        1.4298532009124756,
                        1.4526630640029907,
                        1.4235702753067017
                      ],
                      "raw_loss_parts": [
                        [
                          2.895592212677002,
                          2.8456459045410156
                        ],
                        [
                          2.895592212677002,
                          2.8456459045410156
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.012054225895553827,
                        0.010969210648909211,
                        0.011397040914744139,
                        0.012250237632542849
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.664314910812087,
                      "detail_logit_rms": 0.48418593694425915,
                      "detail_rms": 0.999504056988196,
                      "detail_weight": 0.5572414466230234,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06113959848880768,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.412080982831101,
                        2.4475190874277404,
                        9.545370299497609,
                        3.106032672866912
                      ],
                      "head_grad_cos": [
                        0.5502958250426161,
                        0.5317995812707954,
                        0.5834857423136118
                      ],
                      "loss_by_route": [
                        0.9623908400535583,
                        1.0401579141616821,
                        0.9379428625106812,
                        1.045154333114624
                      ],
                      "raw_loss_parts": [
                        [
                          2.0610852241516113,
                          1.5459364652633667
                        ],
                        [
                          2.370462656021118,
                          1.9938075542449951
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010536183835938573,
                        0.011195072904229164,
                        0.012040430447086692,
                        0.01185029000043869
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.524414347235656,
                      "detail_logit_rms": 0.8256648823259218,
                      "detail_rms": 0.9993830178534389,
                      "detail_weight": 1.0735433781801664,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.051520850509405136,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.060268410396745,
                        1.5165606402880347,
                        10.765484456753542,
                        1.9270288199414456
                      ],
                      "head_grad_cos": [
                        0.4611232848867047,
                        0.4359550446629157,
                        0.414972494597251
                      ],
                      "loss_by_route": [
                        0.6679018139839172,
                        0.8216418623924255,
                        0.742576003074646,
                        0.68117356300354
                      ],
                      "raw_loss_parts": [
                        [
                          1.7245070934295654,
                          1.0357329845428467
                        ],
                        [
                          1.8732976913452148,
                          1.1930485963821411
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014446928398683667,
                        0.014699271792778745,
                        0.01347411381721031,
                        0.013060854282230139
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.545902865129488,
                      "detail_logit_rms": 0.7779321879413281,
                      "detail_rms": 0.9992693327927537,
                      "detail_weight": 1.153910630647231,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04470394179224968,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.158142361356514,
                        1.009635888496266,
                        7.634010803106768,
                        0.7640312408397284
                      ],
                      "head_grad_cos": [
                        0.3127284924887227,
                        0.22181291869451944,
                        0.313575811899572
                      ],
                      "loss_by_route": [
                        0.5557648539543152,
                        0.5532184839248657,
                        0.48852968215942383,
                        0.6138973236083984
                      ],
                      "raw_loss_parts": [
                        [
                          1.1980409622192383,
                          0.8119117617607117
                        ],
                        [
                          1.5148181915283203,
                          0.8980496525764465
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013542057015001774,
                        0.012519875657744706,
                        0.009404595108208014,
                        0.014820104797991007
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed17-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.899797277581754,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994838682012306,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08983950316905975,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.169612987680265,
                        2.094271947207538,
                        12.232911232895571,
                        5.885043999619756
                      ],
                      "head_grad_cos": [
                        0.6876164045924914,
                        0.6830262231823507,
                        0.7021873203363913
                      ],
                      "loss_by_route": [
                        1.4293608665466309,
                        1.427310585975647,
                        1.4669089317321777,
                        1.4239802360534668
                      ],
                      "raw_loss_parts": [
                        [
                          2.902984380722046,
                          2.844576358795166
                        ],
                        [
                          2.902984380722046,
                          2.844576358795166
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011978993657976389,
                        0.010264485143125057,
                        0.01132041122764349,
                        0.012151979375630617
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.559709136303813,
                      "detail_logit_rms": 0.4939114935681887,
                      "detail_rms": 0.9995209425726979,
                      "detail_weight": 0.554926179875292,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06514877825975418,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.615146964929076,
                        2.503075305872477,
                        12.736769789252547,
                        3.1353893251916687
                      ],
                      "head_grad_cos": [
                        0.5994250643621797,
                        0.5897877557878354,
                        0.5977144118462758
                      ],
                      "loss_by_route": [
                        1.0074033737182617,
                        1.0623486042022705,
                        0.948013424873352,
                        1.0277459621429443
                      ],
                      "raw_loss_parts": [
                        [
                          2.121098756790161,
                          1.719704031944275
                        ],
                        [
                          2.1857309341430664,
                          2.0644888877868652
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010862927883863449,
                        0.012778727221302688,
                        0.011670781765133142,
                        0.01166512374766171
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.2656789367418644,
                      "detail_logit_rms": 0.818158948922776,
                      "detail_rms": 0.9994229045539823,
                      "detail_weight": 1.0666005498464084,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05256856605410576,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.4124909930105,
                        1.265151506443959,
                        10.158382092922862,
                        1.6292031928153683
                      ],
                      "head_grad_cos": [
                        0.5294157234259231,
                        0.35920773545553836,
                        0.3792775047166365
                      ],
                      "loss_by_route": [
                        0.5978204011917114,
                        0.6755473613739014,
                        0.7220728397369385,
                        0.6649806499481201
                      ],
                      "raw_loss_parts": [
                        [
                          1.470151662826538,
                          1.0866605043411255
                        ],
                        [
                          1.578721046447754,
                          1.1853094100952148
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011624092070803727,
                        0.013721379917114973,
                        0.013449088204652071,
                        0.015102464092706214
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.384144638755413,
                      "detail_logit_rms": 0.7863072952042692,
                      "detail_rms": 0.9992372730927193,
                      "detail_weight": 1.1785157562791253,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04107871651649475,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.268823117544335,
                        1.5530324891115777,
                        7.448120063140207,
                        0.9059584499505237
                      ],
                      "head_grad_cos": [
                        0.29097474162373405,
                        0.28782403879017204,
                        0.39185449627909824
                      ],
                      "loss_by_route": [
                        0.632522463798523,
                        0.6783732175827026,
                        0.7208435535430908,
                        0.7071259021759033
                      ],
                      "raw_loss_parts": [
                        [
                          1.7185966968536377,
                          0.7831752896308899
                        ],
                        [
                          1.9191014766693115,
                          1.056856632232666
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014921803945981083,
                        0.015304778349673143,
                        0.015567377573461272,
                        0.015329767687944695
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed17-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 6.026051637426597,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994927334304606,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08959592133760452,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.609824717539198,
                        2.14443520283494,
                        11.981973191356653,
                        5.782954272891892
                      ],
                      "head_grad_cos": [
                        0.681578028643878,
                        0.6796662894770642,
                        0.6886843674893159
                      ],
                      "loss_by_route": [
                        1.4243628978729248,
                        1.4235727787017822,
                        1.4664989709854126,
                        1.4240318536758423
                      ],
                      "raw_loss_parts": [
                        [
                          2.9049816131591797,
                          2.833484649658203
                        ],
                        [
                          2.9049816131591797,
                          2.833484649658203
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012091163080185652,
                        0.010334029328078032,
                        0.011446735821664333,
                        0.012276121182367206
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.646901564463016,
                      "detail_logit_rms": 0.49671044314209095,
                      "detail_rms": 0.9994981108233058,
                      "detail_weight": 0.5648249723151442,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06643049418926239,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.602201235633517,
                        2.8598391989563674,
                        11.942315380818826,
                        2.8412348174260242
                      ],
                      "head_grad_cos": [
                        0.5601605056352273,
                        0.5422536079399558,
                        0.5568100852381238
                      ],
                      "loss_by_route": [
                        1.0010864734649658,
                        1.057356595993042,
                        0.9597432017326355,
                        1.0358872413635254
                      ],
                      "raw_loss_parts": [
                        [
                          2.274310350418091,
                          1.7445545196533203
                        ],
                        [
                          2.1998441219329834,
                          1.8894380331039429
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010607504053041339,
                        0.012242112425155938,
                        0.011300243204459548,
                        0.013190476107411087
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.6467850805064255,
                      "detail_logit_rms": 0.9034825165107344,
                      "detail_rms": 0.9993349441530502,
                      "detail_weight": 1.104927571429218,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04330682381987572,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.32016404906658,
                        1.4707178773880996,
                        8.155316332802443,
                        0.974838598394453
                      ],
                      "head_grad_cos": [
                        0.3319191659475542,
                        0.34703712463500636,
                        0.42976988029194196
                      ],
                      "loss_by_route": [
                        0.6121852397918701,
                        0.5902279019355774,
                        0.4922056198120117,
                        0.5578405857086182
                      ],
                      "raw_loss_parts": [
                        [
                          1.4068851470947266,
                          0.7827723026275635
                        ],
                        [
                          1.3878501653671265,
                          0.9274110794067383
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013295829608978238,
                        0.011945458129048347,
                        0.011404050863347948,
                        0.010472313100763131
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.09106130620117,
                      "detail_
```
