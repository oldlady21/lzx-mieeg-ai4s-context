# State 阅读分段 48

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`183c062a8c9c5a6b4a6bc7554c4adc8e66066216f7a682d968aceb93a354d70a`。UTF-8 字节范围：[23500000, 24000000) / 32496320。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
                      "within_blocked": 196,
                      "within_correct": 470,
                      "within_errors_saved": -67
                    },
                    "macro_f1_pct": 43.54243887580132,
                    "minimum_count_errors": 203,
                    "nll": 2.4813692274705823,
                    "pairwise_auc": {
                      "0-1": 0.9252025462962963,
                      "0-2": 0.8651138117283951,
                      "0-3": 0.8629918981481481,
                      "1-2": 0.8061342592592593,
                      "1-3": 0.8179976851851852,
                      "2-3": 0.8612557870370371
                    },
                    "recall_pct": {
                      "0": 27.083333333333332,
                      "1": 15.277777777777779,
                      "2": 61.111111111111114,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed12-outer6": {
                  "F": {
                    "brier": 0.39099120518884434,
                    "confusion": [
                      [
                        116,
                        11,
                        9,
                        8
                      ],
                      [
                        13,
                        102,
                        9,
                        20
                      ],
                      [
                        34,
                        16,
                        87,
                        7
                      ],
                      [
                        13,
                        25,
                        2,
                        104
                      ]
                    ],
                    "correct": 409,
                    "counts": [
                      176,
                      154,
                      107,
                      139
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.291666666666667,
                      "cross_errors_saved": -134,
                      "feet_tongue_direct": 92.70833333333333,
                      "foot_tongue_auc": 97.4585262345679,
                      "group_accuracy": 76.73611111111111,
                      "group_errors": 134,
                      "hand_auc": 96.98591820987654,
                      "hand_pred_pct": 57.291666666666664,
                      "hand_to_other": 46,
                      "left_hits": 116,
                      "nll_group": 0.4921026435635239,
                      "nll_within": 0.2157426899125333,
                      "other_to_hand": 88,
                      "right_hits": 102,
                      "true_hand_direct": 90.625,
                      "within_auc": 97.22222222222223,
                      "within_blocked": 119,
                      "within_correct": 528,
                      "within_errors_saved": -33
                    },
                    "macro_f1_pct": 70.94432955445512,
                    "minimum_count_errors": 42,
                    "nll": 0.7078453334760572,
                    "pairwise_auc": {
                      "0-1": 0.9698591820987654,
                      "0-2": 0.9160879629629629,
                      "0-3": 0.9549575617283951,
                      "1-2": 0.9392843364197531,
                      "1-3": 0.9075520833333334,
                      "2-3": 0.974585262345679
                    },
                    "recall_pct": {
                      "0": 80.55555555555556,
                      "1": 70.83333333333333,
                      "2": 60.416666666666664,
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
                    "brier": 0.43007004591324033,
                    "confusion": [
                      [
                        117,
                        9,
                        9,
                        9
                      ],
                      [
                        11,
                        112,
                        6,
                        15
                      ],
                      [
                        33,
                        25,
                        79,
                        7
                      ],
                      [
                        28,
                        18,
                        4,
                        94
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      189,
                      164,
                      98,
                      125
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.284722222222221,
                      "cross_errors_saved": -143,
                      "feet_tongue_direct": 88.54166666666667,
                      "foot_tongue_auc": 96.01176697530865,
                      "group_accuracy": 75.17361111111111,
                      "group_errors": 143,
                      "hand_auc": 95.4957561728395,
                      "hand_pred_pct": 61.28472222222222,
                      "hand_to_other": 39,
                      "left_hits": 117,
                      "nll_group": 0.5141494566544593,
                      "nll_within": 0.29188255393613294,
                      "other_to_hand": 104,
                      "right_hits": 112,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 95.75376157407408,
                      "within_blocked": 110,
                      "within_correct": 512,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 69.54381875808033,
                    "minimum_count_errors": 65,
                    "nll": 0.8060320105905923,
                    "pairwise_auc": {
                      "0-1": 0.9549575617283951,
                      "0-2": 0.9063464506172839,
                      "0-3": 0.9260223765432098,
                      "1-2": 0.9376929012345679,
                      "1-3": 0.9039834104938271,
                      "2-3": 0.9601176697530864
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 77.77777777777777,
                      "2": 54.861111111111114,
                      "3": 65.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.3913822501766406,
                    "confusion": [
                      [
                        119,
                        10,
                        8,
                        7
                      ],
                      [
                        12,
                        111,
                        9,
                        12
                      ],
                      [
                        34,
                        15,
                        89,
                        6
                      ],
                      [
                        25,
                        25,
                        3,
                        91
                      ]
                    ],
                    "correct": 410,
                    "counts": [
                      190,
                      161,
                      109,
                      116
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.9375,
                      "cross_errors_saved": -135,
                      "feet_tongue_direct": 91.31944444444444,
                      "foot_tongue_auc": 97.61766975308642,
                      "group_accuracy": 76.5625,
                      "group_errors": 135,
                      "hand_auc": 96.80748456790124,
                      "hand_pred_pct": 60.9375,
                      "hand_to_other": 36,
                      "left_hits": 119,
                      "nll_group": 0.4843148954049885,
                      "nll_within": 0.21799938275788883,
                      "other_to_hand": 99,
                      "right_hits": 111,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 97.21257716049382,
                      "within_blocked": 113,
                      "within_correct": 523,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 71.10002537528455,
                    "minimum_count_errors": 63,
                    "nll": 0.7023142781628773,
                    "pairwise_auc": {
                      "0-1": 0.9680748456790124,
                      "0-2": 0.9267939814814815,
                      "0-3": 0.9497492283950617,
                      "1-2": 0.9499421296296297,
                      "1-3": 0.9185956790123457,
                      "2-3": 0.9761766975308642
                    },
                    "recall_pct": {
                      "0": 82.63888888888889,
                      "1": 77.08333333333333,
                      "2": 61.80555555555556,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed12-outer7": {
                  "F": {
                    "brier": 0.4443708160165458,
                    "confusion": [
                      [
                        90,
                        8,
                        23,
                        23
                      ],
                      [
                        0,
                        101,
                        15,
                        28
                      ],
                      [
                        13,
                        24,
                        87,
                        20
                      ],
                      [
                        0,
                        5,
                        24,
                        115
                      ]
                    ],
                    "correct": 393,
                    "counts": [
                      103,
                      138,
                      149,
                      186
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.159722222222221,
                      "cross_errors_saved": -131,
                      "feet_tongue_direct": 79.51388888888889,
                      "foot_tongue_auc": 89.37596450617283,
                      "group_accuracy": 77.25694444444444,
                      "group_errors": 131,
                      "hand_auc": 97.68036265432099,
                      "hand_pred_pct": 41.84027777777778,
                      "hand_to_other": 89,
                      "left_hits": 90,
                      "nll_group": 0.487517033092039,
                      "nll_within": 0.36803219927365455,
                      "other_to_hand": 42,
                      "right_hits": 101,
                      "true_hand_direct": 90.625,
                      "within_auc": 93.52816358024691,
                      "within_blocked": 97,
                      "within_correct": 490,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 68.39708370671609,
                    "minimum_count_errors": 47,
                    "nll": 0.8555492323656935,
                    "pairwise_auc": {
                      "0-1": 0.9768036265432098,
                      "0-2": 0.8931327160493827,
                      "0-3": 0.9730420524691358,
                      "1-2": 0.8909625771604939,
                      "1-3": 0.9499421296296297,
                      "2-3": 0.8937596450617284
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 70.13888888888889,
                      "2": 60.416666666666664,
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
                    "brier": 0.4135836699396552,
                    "confusion": [
                      [
                        91,
                        10,
                        18,
                        25
                      ],
                      [
                        2,
                        116,
                        4,
                        22
                      ],
                      [
                        5,
                        39,
                        70,
                        30
                      ],
                      [
                        0,
                        13,
                        10,
                        121
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      98,
                      178,
                      102,
                      198
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -126,
                      "feet_tongue_direct": 82.29166666666667,
                      "foot_tongue_auc": 92.9639274691358,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_auc": 97.42476851851852,
                      "hand_pred_pct": 47.916666666666664,
                      "hand_to_other": 69,
                      "left_hits": 91,
                      "nll_group": 0.43426521223206715,
                      "nll_within": 0.3495841515864286,
                      "other_to_hand": 57,
                      "right_hits": 116,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 95.19434799382717,
                      "within_blocked": 93,
                      "within_correct": 491,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 68.73177600876535,
                    "minimum_count_errors": 88,
                    "nll": 0.7838493638184958,
                    "pairwise_auc": {
                      "0-1": 0.9742476851851852,
                      "0-2": 0.9241415895061729,
                      "0-3": 0.9754533179012346,
                      "1-2": 0.9461805555555556,
                      "1-3": 0.9575617283950617,
                      "2-3": 0.929639274691358
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 80.55555555555556,
                      "2": 48.611111111111114,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.4494668256005007,
                    "confusion": [
                      [
                        82,
                        3,
                        20,
                        39
                      ],
                      [
                        0,
                        88,
                        22,
                        34
                      ],
                      [
                        10,
                        14,
                        93,
                        27
                      ],
                      [
                        0,
                        3,
                        15,
                        126
                      ]
                    ],
                    "correct": 389,
                    "counts": [
                      92,
                      108,
                      150,
                      226
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.277777777777779,
                      "cross_errors_saved": -142,
                      "feet_tongue_direct": 82.29166666666667,
                      "foot_tongue_auc": 91.6184413580247,
                      "group_accuracy": 75.34722222222223,
                      "group_errors": 142,
                      "hand_auc": 97.95524691358025,
                      "hand_pred_pct": 34.72222222222222,
                      "hand_to_other": 115,
                      "left_hits": 82,
                      "nll_group": 0.5197021875249688,
                      "nll_within": 0.32060247475767845,
                      "other_to_hand": 27,
                      "right_hits": 88,
                      "true_hand_direct": 93.05555555555556,
                      "within_auc": 94.78684413580247,
                      "within_blocked": 116,
                      "within_correct": 505,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 67.67655237388894,
                    "minimum_count_errors": 88,
                    "nll": 0.840304662282647,
                    "pairwise_auc": {
                      "0-1": 0.9795524691358025,
                      "0-2": 0.9146412037037037,
                      "0-3": 0.9754050925925926,
                      "1-2": 0.9120370370370371,
                      "1-3": 0.9633487654320988,
                      "2-3": 0.9161844135802469
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 61.111111111111114,
                      "2": 64.58333333333333,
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
                "seed12-outer8": {
                  "F": {
                    "brier": 0.5453915996766336,
                    "confusion": [
                      [
                        87,
                        47,
                        10,
                        0
                      ],
                      [
                        2,
                        93,
                        31,
                        18
                      ],
                      [
                        10,
                        22,
                        100,
                        12
                      ],
                      [
                        5,
                        8,
                        26,
                        105
                      ]
                    ],
                    "correct": 385,
                    "counts": [
                      104,
                      170,
                      167,
                      135
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 83.68055555555556,
                      "foot_tongue_auc": 90.37905092592592,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_auc": 89.97395833333333,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 59,
                      "left_hits": 87,
                      "nll_group": 0.6531998025425998,
                      "nll_within": 0.7123762740114159,
                      "other_to_hand": 45,
                      "right_hits": 93,
                      "true_hand_direct": 78.125,
                      "within_auc": 90.17650462962963,
                      "within_blocked": 81,
                      "within_correct": 466,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 67.2436144971791,
                    "minimum_count_errors": 49,
                    "nll": 1.3655760765540157,
                    "pairwise_auc": {
                      "0-1": 0.8997395833333334,
                      "0-2": 0.9444444444444444,
                      "0-3": 0.9860628858024691,
                      "1-2": 0.8381076388888888,
                      "1-3": 0.9338348765432098,
                      "2-3": 0.9037905092592593
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 64.58333333333333,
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
                  "M4": {
                    "brier": 0.5203186058019038,
                    "confusion": [
                      [
                        81,
                        53,
                        8,
                        2
                      ],
                      [
                        2,
                        97,
                        30,
                        15
                      ],
                      [
                        6,
                        28,
                        78,
                        32
                      ],
                      [
                        2,
                        5,
                        13,
                        124
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      91,
                      183,
                      129,
                      173
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "cross_errors_saved": -96,
                      "feet_tongue_direct": 79.51388888888889,
                      "foot_tongue_auc": 89.08661265432099,
                      "group_accuracy": 83.33333333333333,
                      "group_errors": 96,
                      "hand_auc": 92.95910493827161,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 55,
                      "left_hits": 81,
                      "nll_group": 0.5540609320234788,
                      "nll_within": 0.5797041940222828,
                      "other_to_hand": 41,
                      "right_hits": 97,
                      "true_hand_direct": 76.73611111111111,
                      "within_auc": 91.02285879629629,
                      "within_blocked": 70,
                      "within_correct": 450,
                      "within_errors_saved": -100
                    },
                    "macro_f1_pct": 65.90992074170245,
                    "minimum_count_errors": 68,
                    "nll": 1.1337651260457617,
                    "pairwise_auc": {
                      "0-1": 0.9295910493827161,
                      "0-2": 0.9698591820987654,
                      "0-3": 0.9963348765432098,
                      "1-2": 0.8258584104938271,
                      "1-3": 0.9526427469135802,
                      "2-3": 0.8908661265432098
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 67.36111111111111,
                      "2": 54.166666666666664,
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
                    "brier": 0.5629109914648226,
                    "confusion": [
                      [
                        86,
                        51,
                        6,
                        1
                      ],
                      [
                        4,
                        94,
                        28,
                        18
                      ],
                      [
                        13,
                        31,
                        82,
                        18
                      ],
                      [
                        6,
                        4,
                        23,
                        111
                      ]
                    ],
                    "correct": 373,
                    "counts": [
                      109,
                      180,
                      139,
                      148
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "cross_errors_saved": -107,
                      "feet_tongue_direct": 81.59722222222223,
                      "foot_tongue_auc": 90.0270061728395,
                      "group_accuracy": 81.42361111111111,
                      "group_errors": 107,
                      "hand_auc": 87.58198302469135,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 53,
                      "left_hits": 86,
                      "nll_group": 0.7113854197171985,
                      "nll_within": 0.7820488670566498,
                      "other_to_hand": 54,
                      "right_hits": 94,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 88.80449459876543,
                      "within_blocked": 80,
                      "within_correct": 453,
                      "within_errors_saved": -96
                    },
                    "macro_f1_pct": 64.99670209423863,
                    "minimum_count_errors": 40,
                    "nll": 1.4934342867738486,
                    "pairwise_auc": {
                      "0-1": 0.8758198302469136,
                      "0-2": 0.9596354166666666,
                      "0-3": 0.9880401234567902,
                      "1-2": 0.8185763888888888,
                      "1-3": 0.9346064814814815,
                      "2-3": 0.9002700617283951
                    },
                    "recall_pct": {
                      "0": 59.72222222222222,
                      "1": 65.27777777777777,
                      "2": 56.94444444444444,
                      "3": 77.08333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed13-outer0": {
                  "F": {
                    "brier": 0.4622115813461055,
                    "confusion": [
                      [
                        77,
                        26,
                        29,
                        12
                      ],
                      [
                        27,
                        105,
                        5,
                        7
                      ],
                      [
                        2,
                        10,
                        108,
                        24
                      ],
                      [
                        4,
                        2,
                        42,
                        96
                      ]
                    ],
                    "correct": 386,
                    "counts": [
                      110,
                      143,
                      184,
                      139
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.076388888888889,
                      "cross_errors_saved": -71,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 84.98746141975309,
                      "group_accuracy": 87.67361111111111,
                      "group_errors": 71,
                      "hand_auc": 83.71913580246914,
                      "hand_pred_pct": 43.923611111111114,
                      "hand_to_other": 53,
                      "left_hits": 77,
                      "nll_group": 0.3035327392383256,
                      "nll_within": 0.554549411916626,
                      "other_to_hand": 18,
                      "right_hits": 105,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 84.35329861111111,
                      "within_blocked": 49,
                      "within_correct": 435,
                      "within_errors_saved": -119
                    },
                    "macro_f1_pct": 66.87470861798572,
                    "minimum_count_errors": 40,
                    "nll": 0.8580821511549516,
                    "pairwise_auc": {
                      "0-1": 0.8371913580246914,
                      "0-2": 0.9454089506172839,
                      "0-3": 0.9603587962962963,
                      "1-2": 0.9637827932098766,
                      "1-3": 0.9642168209876543,
                      "2-3": 0.8498746141975309
                    },
                    "recall_pct": {
                      "0": 53.47222222222222,
                      "1": 72.91666666666667,
                      "2": 75.0,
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
                    "brier": 0.5076682166998131,
                    "confusion": [
                      [
                        103,
                        14,
                        18,
                        9
                      ],
                      [
                        44,
                        85,
                        10,
                        5
                      ],
                      [
                        7,
                        9,
                        100,
                        28
                      ],
                      [
                        15,
                        3,
                        47,
                        79
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      169,
                      111,
                      175,
                      121
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -76,
                      "feet_tongue_direct": 71.18055555555556,
                      "foot_tongue_auc": 79.18113425925925,
                      "group_accuracy": 86.80555555555556,
                      "group_errors": 76,
                      "hand_auc": 83.10185185185185,
                      "hand_pred_pct": 48.611111111111114,
                      "hand_to_other": 42,
                      "left_hits": 103,
                      "nll_group": 0.3429037220732964,
                      "nll_within": 0.5843338773850127,
                      "other_to_hand": 34,
                      "right_hits": 85,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 81.14149305555556,
                      "within_blocked": 52,
                      "within_correct": 419,
                      "within_errors_saved": -133
                    },
                    "macro_f1_pct": 63.69998235665347,
                    "minimum_count_errors": 56,
                    "nll": 0.9272375994583091,
                    "pairwise_auc": {
                      "0-1": 0.8310185185185185,
                      "0-2": 0.9413097993827161,
                      "0-3": 0.9323398919753086,
                      "1-2": 0.953173225308642,
                      "1-3": 0.9748263888888888,
                      "2-3": 0.7918113425925926
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 59.02777777777778,
                      "2": 69.44444444444444,
                      "3": 54.861111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.4886865096701154,
                    "confusion": [
                      [
                        88,
                        19,
                        29,
                        8
                      ],
                      [
                        33,
                        100,
                        5,
                        6
                      ],
                      [
                        10,
                        16,
                        103,
                        15
                      ],
                      [
                        12,
                        7,
                        48,
                        77
                      ]
                    ],
                    "correct": 368,
                    "counts": [
                      143,
                      142,
                      185,
                      106
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.5208333333333334,
                      "cross_errors_saved": -93,
                      "feet_tongue_direct": 72.91666666666667,
                      "foot_tongue_auc": 84.05189043209876,
                      "group_accuracy": 83.85416666666667,
                      "group_errors": 93,
                      "hand_auc": 83.7721836419753,
                      "hand_pred_pct": 49.479166666666664,
                      "hand_to_other": 48,
                      "left_hits": 88,
                      "nll_group": 0.3333348394295832,
                      "nll_within": 0.5908434254495508,
                      "other_to_hand": 45,
                      "right_hits": 100,
                      "true_hand_direct": 74.65277777777777,
                      "within_auc": 83.91203703703704,
                      "within_blocked": 57,
                      "within_correct": 425,
                      "within_errors_saved": -115
                    },
                    "macro_f1_pct": 63.86702337620864,
                    "minimum_count_errors": 41,
                    "nll": 0.924178264879134,
                    "pairwise_auc": {
                      "0-1": 0.8377218364197531,
                      "0-2": 0.9317611882716049,
                      "0-3": 0.9249614197530864,
                      "1-2": 0.9523051697530864,
                      "1-3": 0.9405864197530864,
                      "2-3": 0.8405189043209876
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 69.44444444444444,
                      "2": 71.52777777777777,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed13-outer1": {
                  "F": {
                    "brier": 0.6650142629623716,
                    "confusion": [
                      [
                        35,
                        7,
                        58,
                        44
                      ],
                      [
                        4,
                        36,
                        56,
                        48
                      ],
                      [
                        9,
                        8,
                        102,
                        25
                      ],
                      [
                        3,
                        20,
                        24,
                        97
                      ]
                    ],
                    "correct": 270,
                    "counts": [
                      51,
                      71,
                      240,
                      214
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 28.819444444444443,
                      "cross_errors_saved": -246,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 85.64332561728395,
                      "group_accuracy": 57.291666666666664,
                      "group_errors": 246,
                      "hand_auc": 86.07735339506173,
                      "hand_pred_pct": 21.180555555555557,
                      "hand_to_other": 206,
                      "left_hits": 35,
                      "nll_group": 0.7549419594257665,
                      "nll_within": 0.4780433884715871,
                      "other_to_hand": 40,
                      "right_hits": 36,
                      "true_hand_direct": 78.125,
                      "within_auc": 85.86033950617283,
                      "within_blocked": 182,
                      "within_correct": 452,
                      "within_errors_saved": -60
                    },
                    "macro_f1_pct": 44.17518803113434,
                    "minimum_count_errors": 166,
                    "nll": 1.2329853478973536,
                    "pairwise_auc": {
                      "0-1": 0.8607735339506173,
                      "0-2": 0.7783082561728395,
                      "0-3": 0.8059895833333334,
                      "1-2": 0.8482349537037037,
                      "1-3": 0.7416087962962963,
                      "2-3": 0.8564332561728395
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 25.0,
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
                    "brier": 0.6722613458442578,
                    "confusion": [
                      [
                        37,
                        37,
                        46,
                        24
                      ],
                      [
                        11,
                        79,
                        33,
                        21
                      ],
                      [
                        11,
                        27,
                        84,
                        22
                      ],
                      [
                        7,
                        54,
                        21,
                        62
                      ]
                    ],
                    "correct": 262,
                    "counts": [
                      66,
                      197,
                      184,
                      129
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -223,
                      "feet_tongue_direct": 73.26388888888889,
                      "foot_tongue_auc": 81.79012345679013,
                      "group_accuracy": 61.28472222222222,
                      "group_errors": 223,
                      "hand_auc": 75.3954475308642,
                      "hand_pred_pct": 45.65972222222222,
                      "hand_to_other": 124,
                      "left_hits": 37,
                      "nll_group": 0.6816074715038055,
                      "nll_within": 0.5776771973297176,
                      "other_to_hand": 99,
                      "right_hits": 79,
                      "true_hand_direct": 66.66666666666667,
                      "within_auc": 78.59278549382717,
                      "within_blocked": 141,
                      "within_correct": 403,
                      "within_errors_saved": -91
                    },
                    "macro_f1_pct": 44.55329092622563,
                    "minimum_count_errors": 93,
                    "nll": 1.2592846688335229,
                    "pairwise_auc": {
                      "0-1": 0.753954475308642,
                      "0-2": 0.7307098765432098,
                      "0-3": 0.7652391975308642,
                      "1-2": 0.7648051697530864,
                      "1-3": 0.7178337191358025,
                      "2-3": 0.8179012345679012
                    },
                    "recall_pct": {
                      "0": 25.694444444444443,
                      "1": 54.861111111111114,
                      "2": 58.333333333333336,
                      "3": 43.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.6318455585796596,
                    "confusion": [
                      [
                        53,
                        20,
                        48,
                        23
                      ],
                      [
                        10,
                        74,
                        37,
                        23
                      ],
                      [
                        19,
                        10,
                        95,
                        20
                      ],
                      [
                        12,
                        38,
                        24,
                        70
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      94,
                      142,
                      204,
                      136
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.027777777777779,
                      "cross_errors_saved": -210,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 86.39081790123457,
                      "group_accuracy": 63.541666666666664,
                      "group_errors": 210,
                      "hand_auc": 85.97608024691358,
                      "hand_pred_pct": 40.97222222222222,
                      "hand_to_other": 131,
                      "left_hits": 53,
                      "nll_group": 0.6890436026188167,
                      "nll_within": 0.47792817470179916,
                      "other_to_hand": 79,
                      "right_hits": 74,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 86.18344907407408,
                      "within_blocked": 151,
                      "within_correct": 443,
                      "within_errors_saved": -74
                    },
                    "macro_f1_pct": 50.22094200593187,
                    "minimum_count_errors": 60,
                    "nll": 1.166971777320616,
                    "pairwise_auc": {
                      "0-1": 0.8597608024691358,
                      "0-2": 0.7418499228395061,
                      "0-3": 0.837866512345679,
                      "1-2": 0.8553722993827161,
                      "1-3": 0.7373167438271605,
                      "2-3": 0.8639081790123457
                    },
                    "recall_pct": {
                      "0": 36.80555555555556,
                      "1": 51.388888888888886,
                      "2": 65.97222222222223,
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
                "seed13-outer2": {
                  "F": {
                    "brier": 0.37596289003761557,
                    "confusion": [
                      [
                        82,
                        17,
                        36,
                        9
                      ],
                      [
                        15,
                        86,
                        36,
                        7
                      ],
                      [
                        3,
                        10,
                        128,
                        3
                      ],
                      [
                        6,
                        10,
                        11,
                        117
                      ]
                    ],
                    "correct": 413,
                    "counts": [
                      106,
                      123,
                      211,
                      136
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.243055555555555,
                      "cross_errors_saved": -117,
                      "feet_tongue_direct": 93.75,
                      "foot_tongue_auc": 98.64004629629629,
                      "group_accuracy": 79.6875,
                      "group_errors": 117,
                      "hand_auc": 91.83063271604938,
                      "hand_pred_pct": 39.75694444444444,
                      "hand_to_other": 88,
                      "left_hits": 82,
                      "nll_group": 0.4113593300656454,
                      "nll_within": 0.27053695256017185,
                      "other_to_hand": 29,
                      "right_hits": 86,
                      "true_hand_direct": 84.02777777777777,
                      "within_auc": 95.23533950617283,
                      "within_blocked": 99,
                      "within_correct": 512,
                      "within_errors_saved": -46
                    },
                    "macro_f1_pct": 71.42589507079933,
                    "minimum_count_errors": 67,
                    "nll": 0.6818962826258174,
                    "pairwise_auc": {
                      "0-1": 0.9183063271604939,
                      "0-2": 0.9617091049382716,
                      "0-3": 0.9709201388888888,
                      "1-2": 0.9264564043209876,
                      "1-3": 0.9621913580246914,
                      "2-3": 0.9864004629629629
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 59.72222222222222,
                      "2": 88.88888888888889,
                      "3": 81.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.32022167348503644,
                    "confusion": [
                      [
                        122,
                        6,
                        7,
                        9
                      ],
                      [
                        25,
                        100,
                        15,
                        4
                      ],
                      [
                        10,
                        10,
                        115,
                        9
                      ],
                      [
                        4,
                        10,
                        9,
                        121
                      ]
                    ],
                    "correct": 458,
                    "counts": [
                      161,
                      126,
                      146,
                      143
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "cross_errors_saved": -69,
                      "feet_tongue_direct": 92.01388888888889,
                      "foot_tongue_auc": 97.41030092592592,
                      "group_accuracy": 88.02083333333333,
                      "group_errors": 69,
                      "hand_auc": 94.70003858024691,
                      "hand_pred_pct": 49.826388888888886,
                      "hand_to_other": 35,
                      "left_hits": 122,
                      "nll_group": 0.3335348001595578,
                      "nll_within": 0.2786919207037479,
                      "other_to_hand": 34,
                      "right_hits": 100,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.05516975308642,
                      "within_blocked": 56,
                      "within_correct": 514,
                      "within_errors_saved": -49
                    },
                    "macro_f1_pct": 79.42624409823738,
                    "minimum_count_errors": 19,
                    "nll": 0.6122267208633055,
                    "pairwise_auc": {
                      "0-1": 0.9470003858024691,
                      "0-2": 0.9781539351851852,
                      "0-3": 0.9812885802469136,
                      "1-2": 0.9710165895061729,
                      "1-3": 0.9733796296296297,
                      "2-3": 0.9741030092592593
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 69.44444444444444,
                      "2": 79.86111111111111,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.33951419785410186,
                    "confusion": [
                      [
                        100,
                        13,
                        22,
                        9
                      ],
                      [
                        14,
                        87,
                        34,
                        9
                      ],
                      [
                        1,
                        6,
                        132,
                        5
                      ],
                      [
                        7,
                        10,
                        10,
                        117
                      ]
                    ],
                    "correct": 436,
                    "counts": [
                      122,
                      116,
                      198,
                      140
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.680555555555555,
                      "cross_errors_saved": -98,
                      "feet_tongue_direct": 93.05555555555556,
                      "foot_tongue_auc": 98.29282407407408,
                      "group_accuracy": 82.98611111111111,
                      "group_errors": 98,
                      "hand_auc": 92.74209104938272,
                      "hand_pred_pct": 41.31944444444444,
                      "hand_to_other": 74,
                      "left_hits": 100,
                      "nll_group": 0.3758560504896351,
                      "nll_within": 0.26062851915655544,
                      "other_to_hand": 24,
                      "right_hits": 87,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 95.51745756172839,
                      "within_blocked": 77,
                      "within_correct": 513,
                      "within_errors_saved": -42
                    },
                    "macro_f1_pct": 75.4245988753031,
                    "minimum_count_errors": 54,
                    "nll": 0.6364845696461905,
                    "pairwise_auc": {
                      "0-1": 0.9274209104938271,
                      "0-2": 0.9725115740740741,
                      "0-3": 0.9729456018518519,
                      "1-2": 0.9415991512345679,
                      "1-3": 0.9578510802469136,
                      "2-3": 0.9829282407407407
                    },
                    "recall_pct": {
                      "0": 69.44444444444444,
                      "1": 60.416666666666664,
                      "2": 91.66666666666667,
                      "3": 81.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed13-outer3": {
                  "F": {
                    "brier": 0.6235592392008557,
                    "confusion": [
                      [
                        65,
                        19,
                        60,
                        0
                      ],
                      [
                        20,
                        70,
                        44,
                        10
                      ],
                      [
                        12,
                        23,
                        104,
                        5
                      ],
                      [
                        16,
                        30,
                        45,
                        53
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      113,
                      142,
                      253,
                      68
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "cross_errors_saved": -195,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 86.27507716049382,
                      "group_accuracy": 66.14583333333333,
                      "group_errors": 195,
                      "hand_auc": 86.25096450617283,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 114,
                      "left_hits": 65,
                      "nll_group": 0.6092600544356359,
                      "nll_within": 0.5221909067433634,
                      "other_to_hand": 81,
                      "right_hits": 70,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 86.26302083333333,
                      "within_blocked": 145,
                      "within_correct": 437,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 50.48191341046804,
                    "minimum_count_errors": 109,
                    "nll": 1.1314509611789993,
                    "pairwise_auc": {
                      "0-1": 0.8625096450617284,
                      "0-2": 0.8194444444444444,
                      "0-3": 0.9388985339506173,
                      "1-2": 0.8096547067901234,
                      "1-3": 0.8460165895061729,
                      "2-3": 0.8627507716049383
                    },
                    "recall_pct": {
                      "0": 45.138888888888886,
                      "1": 48.611111111111114,
                      "2": 72.22222222222223,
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
                    "brier": 0.5717708440655266,
                    "confusion": [
                      [
                        72,
                        32,
                        34,
                        6
                      ],
                      [
                        10,
                        104,
                        26,
                        4
                      ],
                      [
                        17,
                        30,
                        83,
                        14
                      ],
                      [
                        6,
                        39,
                        36,
                        63
                      ]
                    ],
                    "correct": 322,
                    "counts": [
                      105,
                      205,
                      179,
                      87
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.8194444444444446,
                      "cross_errors_saved": -162,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 85.95679012345678,
                      "group_accuracy": 71.875,
                      "group_errors": 162,
                      "hand_auc": 84.28819444444444,
                      "hand_pred_pct": 53.81944444444444,
                      "hand_to_other": 70,
                      "left_hits": 72,
                      "nll_group": 0.5336536284787536,
                      "nll_within": 0.5016414956779788,
                      "other_to_hand": 92,
                      "right_hits": 104,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 85.12249228395062,
                      "within_blocked": 119,
                      "within_correct": 441,
                      "within_errors_saved": -92
                    },
                    "macro_f1_pct": 55.84220564233584,
                    "minimum_count_errors": 96,
                    "nll": 1.0352951241567325,
                    "pairwise_auc": {
                      "0-1": 0.8428819444444444,
                      "0-2": 0.8302951388888888,
                      "0-3": 0.9430941358024691,
                      "1-2": 0.8416280864197531,
                      "1-3": 0.9000771604938271,
                      "2-3": 0.8595679012345679
                    },
                    "recall_pct": {
                      "0": 50.0,
                      "1": 72.22222222222223,
                      "2": 57.638888888888886,
                      "3": 43.75
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5287487715655202,
                    "confusion": [
                      [
                        93,
                        14,
                        35,
                        2
                      ],
                      [
                        28,
                        70,
                        36,
                        10
                      ],
                      [
                        18,
                        6,
                        113,
                        7
                      ],
                      [
                        21,
                        21,
                        30,
                        72
                      ]
                    ],
                    "correct": 348,
                    "counts": [
                      160,
                      111,
                      214,
                      91
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.951388888888889,
                      "cross_errors_saved": -149,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 90.11863425925925,
                      "group_accuracy": 74.13194444444444,
                      "group_errors": 149,
                      "hand_auc": 88.19444444444444,
                      "hand_pred_pct": 47.048611111111114,
                      "hand_to_other": 83,
                      "left_hits": 93,
                      "nll_group": 0.5117576710051662,
                      "nll_within": 0.44680571633264754,
                      "other_to_hand": 66,
                      "right_hits": 70,
                      "true_hand_direct": 81.25,
                      "within_auc": 89.15653935185185,
                      "within_blocked": 117,
                      "within_correct": 465,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 60.12281466885552,
                    "minimum_count_errors": 86,
                    "nll": 0.9585633873378138,
                    "pairwise_auc": {
                      "0-1": 0.8819444444444444,
                      "0-2": 0.8893229166666666,
                      "0-3": 0.9454571759259259,
                      "1-2": 0.873070987654321,
                      "1-3": 0.880883487654321,
                      "2-3": 0.9011863425925926
                    },
                    "recall_pct": {
                      "0": 64.58333333333333,
                      "1": 48.611111111111114,
                      "2": 78.47222222222223,
                      "3": 50.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed13-outer4": {
                  "F": {
                    "brier": 0.62860104632442,
                    "confusion": [
                      [
                        138,
                        6,
                        0,
                        0
                      ],
                      [
                        18,
                        122,
                        2,
                        2
                      ],
                      [
                        56,
                        50,
                        36,
                        2
                      ],
                      [
                        61,
                        68,
                        3,
                        12
                      ]
                    ],
                    "correct": 308,
                    "counts": [
                      273,
                      246,
                      41,
                      16
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 40.104166666666664,
                      "cross_errors_saved": -239,
                      "feet_tongue_direct": 80.55555555555556,
                      "foot_tongue_auc": 90.86612654320987,
                      "group_accuracy": 58.50694444444444,
                      "group_errors": 239,
                      "hand_auc": 97.55015432098766,
                      "hand_pred_pct": 90.10416666666667,
                      "hand_to_other": 4,
                      "left_hits": 138,
                      "nll_group": 0.911388199119161,
                      "nll_within": 0.33562293150109673,
                      "other_to_hand": 235,
                      "right_hits": 122,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.20814043209876,
                      "within_blocked": 186,
                      "within_correct": 494,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 45.667517960683426,
                    "minimum_count_errors": 231,
                    "nll": 1.2470111306202576,
                    "pairwise_auc": {
                      "0-1": 0.9755015432098766,
                      "0-2": 0.9364872685185185,
                      "0-3": 0.8968942901234568,
                      "1-2": 0.8894675925925926,
                      "1-3": 0.7739197530864198,
                      "2-3": 0.9086612654320988
                    },
                    "recall_pct": {
                      "0": 95.83333333333333,
                      "1": 84.72222222222223,
                      "2": 25.0,
                      "3": 8.333333333333334
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6414070407395857,
                    "confusion": [
                      [
                        134,
                        9,
                        1,
                        0
                      ],
                      [
                        17,
                        125,
                        0,
                        2
                      ],
                      [
                        63,
                        64,
                        16,
                        1
                      ],
                      [
                        69,
                        69,
                        0,
                        6
                      ]
                    ],
                    "correct": 281,
                    "counts": [
                      283,
                      267,
                      17,
                      9
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 45.486111111111114,
                      "cross_errors_saved": -268,
                      "feet_tongue_direct": 80.90277777777777,
                      "foot_tongue_auc": 91.32908950617283,
                      "group_accuracy": 53.47222222222222,
                      "group_errors": 268,
                      "hand_auc": 95.27874228395062,
                      "hand_pred_pct": 95.48611111111111,
                      "hand_to_other": 3,
                      "left_hits": 134,
                      "nll_group": 0.863525699239221,
                      "nll_within": 0.37979413897810177,
                      "other_to_hand": 265,
                      "right_hits": 125,
                      "true_hand_direct": 90.625,
                      "within_auc": 93.30391589506173,
                      "within_blocked": 213,
                      "within_correct": 494,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 37.82740757571114,
                    "minimum_count_errors": 262,
                    "nll": 1.243319838217323,
                    "pairwise_auc": {
                      "0-1": 0.9527874228395061,
                      "0-2": 0.9328221450617284,
                      "0-3": 0.8620756172839507,
                      "1-2": 0.9228877314814815,
                      "1-3": 0.8266300154320988,
                      "2-3": 0.9132908950617284
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 86.80555555555556,
                      "2": 11.11111111111111,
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
                    "brier": 0.5804240446830868,
                    "confusion": [
                      [
                        133,
                        10,
                        1,
                        0
                      ],
                      [
                        10,
                        120,
                        3,
                        11
                      ],
                      [
                        37,
                        61,
                        41,
                        5
                      ],
                      [
                        46,
                        71,
                        1,
                        26
                      ]
                    ],
                    "correct": 320,
                    "counts": [
                      226,
                      262,
                      46,
                      42
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.72222222222222,
                      "cross_errors_saved": -230,
                      "feet_tongue_direct": 83.68055555555556,
                      "foot_tongue_auc": 89.95466820987654,
                      "group_accuracy": 60.06944444444444,
                      "group_errors": 230,
                      "hand_auc": 97.46817129629629,
                      "hand_pred_pct": 84.72222222222223,
                      "hand_to_other": 15,
                      "left_hits": 133,
                      "nll_group": 0.8156577927261655,
                      "nll_within": 0.3259648374644118,
                      "other_to_hand": 215,
                      "right_hits": 120,
                      "true_hand_direct": 92.01388888888889,
                      "within_auc": 93.71141975308642,
                      "within_blocked": 186,
                      "within_correct": 506,
                      "within_errors_saved": -26
                    },
                    "macro_f1_pct": 50.53001909216417,
                    "minimum_count_errors": 200,
                    "nll": 1.1416226301905772,
                    "pairwise_auc": {
                      "0-1": 0.9746817129629629,
                      "0-2": 0.9320505401234568,
                      "0-3": 0.8697916666666666,
                      "1-2": 0.8862364969135802,
                      "1-3": 0.7501929012345679,
                      "2-3": 0.8995466820987654
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 83.33333333333333,
                      "2": 28.47222222222222,
                      "3": 18.055555555555557
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed13-outer5": {
                  "F": {
                    "brier": 0.7901620208249784,
                    "confusion": [
                      [
                        51,
                        6,
                        21,
                        66
                      ],
                      [
                        6,
                        29,
                        32,
                        77
                      ],
                      [
                        4,
                        8,
                        88,
                        44
                      ],
                      [
                        5,
                        3,
                        12,
                        124
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      66,
                      46,
                      153,
                      311
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.555555555555557,
                      "cross_errors_saved": -216,
                      "feet_tongue_direct": 77.77777777777777,
                      "foot_tongue_auc": 85.42631172839506,
                      "group_accuracy": 62.5,
                      "group_errors": 216,
                      "hand_auc": 92.27912808641975,
                      "hand_pred_pct": 19.444444444444443,
                      "hand_to_other": 196,
                      "left_hits": 51,
                      "nll_group": 1.522832803470038,
                      "nll_within": 0.6525995998707632,
                      "other_to_hand": 20,
                      "right_hits": 29,
                      "true_hand_direct": 84.375,
                      "within_auc": 88.8527199074074,
                      "within_blocked": 175,
                      "within_correct": 467,
                      "within_errors_saved": -68
                    },
                    "macro_f1_pct": 48.215624531414,
                    "minimum_count_errors": 176,
                    "nll": 2.1754324033408015,
                    "pairwise_auc": {
                      "0-1": 0.9227912808641975,
                      "0-2": 0.8609182098765432,
                      "0-3": 0.8666087962962963,
                      "1-2": 0.8224826388888888,
                      "1-3": 0.810570987654321,
                      "2-3": 0.8542631172839507
                    },
                    "recall_pct": {
                      "0": 35.416666666666664,
                      "1": 20.13888888888889,
                      "2": 61.111111111111114,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.865390808730149,
                    "confusion": [
                      [
                        23,
                        9,
                        31,
                        81
                      ],
                      [
                        5,
                        29,
                        34,
                        76
                      ],
                      [
                        4,
                        5,
                        80,
                        55
                      ],
                      [
                        6,
                        5,
                        15,
                        118
                      ]
                    ],
                    "correct": 250,
                    "counts": [
                      38,
                      48,
                      160,
                      330
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.06944444444444,
                      "cross_errors_saved": -242,
                      "feet_tongue_direct": 73.61111111111111,
                      "foot_tongue_auc": 82.78838734567901,
                      "group_accuracy": 57.986111111111114,
                      "group_errors": 242,
                      "hand_auc": 85.67226080246914,
                      "hand_pred_pct": 14.930555555555555,
                      "hand_to_other": 222,
                      "left_hits": 23,
                      "nll_group": 1.56179113903782,
                      "nll_within": 0.7058567093947041,
                      "other_to_hand": 20,
                      "right_hits": 29,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 84.23032407407408,
                      "within_blocked": 179,
                      "within_correct": 429,
                      "within_errors_saved": -84
                    },
                    "macro_f1_pct": 39.475916772823005,
                    "minimum_count_errors": 202,
                    "nll": 2.267647848432524,
                    "pairwise_auc": {
                      "0-1": 0.8567226080246914,
                      "0-2": 0.8731674382716049,
                      "0-3": 0.8377700617283951,
                      "1-2": 0.8269193672839507,
                      "1-3": 0.7916666666666666,
                      "2-3": 0.8278838734567902
                    },
                    "recall_pct": {
                      "0": 15.972222222222221,
                      "1": 20.13888888888889,
                      "2": 55.55555555555556,
                      "3": 81.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.8390822931670461,
                    "confusion": [
                      [
                        42,
                        7,
                        18,
                        77
                      ],
                      [
                        4,
                        32,
                        32,
                        76
                      ],
                      [
                        7,
                        4,
                        74,
                        59
                      ],
                      [
                        4,
                        4,
                        9,
                        127
                      ]
                    ],
                    "correct": 275,
                    "counts": [
                      57,
                      47,
                      133,
                      339
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.944444444444443,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 87.05150462962963,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 92.7710262345679,
                      "hand_pred_pct": 18.055555555555557,
                      "hand_to_other": 203,
                      "left_hits": 42,
                      "nll_group": 1.571800581439523,
                      "nll_within": 0.6190947896539328,
                      "other_to_hand": 19,
                      "right_hits": 32,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 89.91126543209876,
                      "within_blocked": 185,
                      "within_correct": 460,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 45.329123196443476,
                    "minimum_count_errors": 195,
                    "nll": 2.190895371093456,
                    "pairwise_auc": {
                      "0-1": 0.927710262345679,
                      "0-2": 0.8764467592592593,
                      "0-3": 0.8580246913580247,
                      "1-2": 0.8408082561728395,
                      "1-3": 0.8276909722222222,
                      "2-3": 0.8705150462962963
                    },
                    "recall_pct": {
                      "0": 29.166666666666668,
                      "1": 22.22222222222222,
                      "2": 51.388888888888886,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed13-outer6": {
                  "F": {
                    "brier": 0.417407334908926,
                    "confusion": [
                      [
                        123,
                        6,
                        7,
                        8
                      ],
                      [
                        17,
                        101,
                        12,
                        14
                      ],
                      [
                        48,
                        11,
                        81,
                        4
                      ],
                      [
                        22,
                        18,
                        7,
                        97
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      210,
                      136,
                      107,
                      123
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.069444444444445,
                      "cross_errors_saved": -140,
                      "feet_tongue_direct": 90.625,
                      "foot_tongue_auc": 96.76408179012346,
                      "group_accuracy": 75.69444444444444,
                      "group_errors": 140,
                      "hand_auc": 97.45370370370371,
                      "hand_pred_pct": 60.06944444444444,
                      "hand_to_other": 41,
                      "left_hits": 123,
                      "nll_group": 0.5189501768803679,
                      "nll_within": 0.23275134008519055,
                      "other_to_hand": 99,
                      "right_hits": 101,
                      "true_hand_direct": 89.58333333333333,
                      "within_auc": 97.10889274691358,
                      "within_blocked": 117,
                      "within_correct": 519,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 69.7088478164678,
                    "minimum_count_errors": 66,
                    "nll": 0.7517015169655584,
                    "pairwise_auc": {
                      "0-1": 0.9745370370370371,
                      "0-2": 0.9070216049382716,
                      "0-3": 0.9494598765432098,
                      "1-2": 0.9344618055555556,
                      "1-3": 0.9088541666666666,
                      "2-3": 0.9676408179012346
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 70.13888888888889,
                      "2": 56.25,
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
                    "brier": 0.46260887575881937,
                    "confusion": [
                      [
                        125,
                        6,
                        8,
                        5
                      ],
                      [
                        18,
                        108,
                        7,
                        11
                      ],
                      [
                        41,
                        19,
                        79,
                        5
                      ],
                      [
                        29,
                        34,
                        6,
                        75
                      ]
                    ],
                    "correct": 387,
                    "counts": [
                      213,
                      167,
                      100,
                      96
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.972222222222221,
                      "cross_errors_saved": -154,
                      "feet_tongue_direct": 86.80555555555556,
                      "foot_tongue_auc": 94.35763888888889,
                      "group_accuracy": 73.26388888888889,
                      "group_errors": 154,
                      "hand_auc": 95.15817901234568,
                      "hand_pred_pct": 65.97222222222223,
                      "hand_to_other": 31,
                      "left_hits": 125,
                      "nll_group": 0.5292233439199486,
                      "nll_within": 0.3257637896079316,
                      "other_to_hand": 123,
                      "right_hits": 108,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 94.75790895061728,
                      "within_blocked": 117,
                      "within_correct": 504,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 66.68387144273133,
                    "minimum_count_errors": 92,
                    "nll": 0.8549871335278802,
                    "pairwise_auc": {
                      "0-1": 0.9515817901234568,
                      "0-2": 0.9076967592592593,
                      "0-3": 0.929735725308642,
                      "1-2": 0.9406346450617284,
                      "1-3": 0.8810763888888888,
                      "2-3": 0.9435763888888888
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 75.0,
                      "2": 54.861111111111114,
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
                    "brier": 0.3788909868570852,
                    "confusion": [
                      [
                        114,
                        11,
                        10,
                        9
                      ],
                      [
                        11,
                        118,
                        4,
                        11
                      ],
                      [
                        29,
                        13,
                        95,
                        7
                      ],
                      [
                        15,
                        32,
                        4,
                        93
                      ]
                    ],
                    "correct": 420,
                    "counts": [
                      169,
                      174,
                      113,
                      120
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.54861111111111,
                      "cross_errors_saved": -123,
                      "feet_tongue_direct": 93.05555555555556,
                      "foot_tongue_auc": 97.09683641975309,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_auc": 96.98109567901234,
                      "hand_pred_pct": 59.548611111111114,
                      "hand_to_other": 34,
                      "left_hits": 114,
                      "nll_group": 0.46738795874145134,
                      "nll_within": 0.2199996029694334,
                      "other_to_hand": 89,
                      "right_hits": 118,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 97.03896604938272,
                      "within_blocked": 108,
                      "within_correct": 528,
                      "within_errors_saved": -33
                    },
                    "macro_f1_pct": 72.86044837531507,
                    "minimum_count_errors": 55,
                    "nll": 0.6873875617108847,
                    "pairwise_auc": {
                      "0-1": 0.9698109567901234,
                      "0-2": 0.9379822530864198,
                      "0-3": 0.9587191358024691,
                      "1-2": 0.9584780092592593,
                      "1-3": 0.9092881944444444,
                      "2-3": 0.9709683641975309
                    },
                    "recall_pct": {
                      "0": 79.16666666666667,
                      "1": 81.94444444444444,
                      "2": 65.97222222222223,
                      "3": 64.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed13-outer7": {
                  "F": {
                    "brier": 0.4638349589018625,
                    "confusion": [
                      [
                        89,
                        9,
                        14,
                        32
                      ],
                      [
                        3,
                        100,
                        8,
                        33
                      ],
                      [
                        17,
                        24,
                        68,
                        35
                      ],
                      [
                        0,
                        5,
                        11,
                        128
                      ]
                    ],
                    "correct": 385,
                    "counts": [
                      109,
                      138,
                      101,
                      228
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.118055555555555,
                      "cross_errors_saved": -133,
                      "feet_tongue_direct": 78.47222222222223,
                      "foot_tongue_auc": 89.54957561728395,
                      "group_accuracy": 76.90972222222223,
                      "group_errors": 133,
                      "hand_auc": 97.78163580246914,
                      "hand_pred_pct": 42.88194444444444,
                      "hand_to_other": 87,
                      "left_hits": 89,
                      "nll_group": 0.5008276781085157,
                      "nll_within": 0.39660368098324356,
                      "other_to_hand": 46,
                      "right_hits": 100,
                      "true_hand_direct": 91.66666666666667,
                      "within_auc": 93.66560570987654,
                      "within_blocked": 105,
                      "within_correct": 490,
                      "within_errors_saved": -58
                    },
                    "macro_f1_pct": 66.4012813559018,
                    "minimum_count_errors": 84,
                    "nll": 0.8974313590917592,
                    "pairwise_auc": {
                      "0-1": 0.9778163580246914,
                      "0-2": 0.896508487654321,
                      "0-3": 0.9742959104938271,
                      "1-2": 0.9007040895061729,
                      "1-3": 0.9577546296296297,
                      "2-3": 0.8954957561728395
                    },
                    "recall_pct": {
                      "0": 61.80555555555556,
                      "1": 69.44444444444444,
                      "2": 47.22222222222222,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.41688789491693007,
                    "confusion": [
                      [
                        85,
                        12,
                        20,
                        27
                      ],
                      [
                        1,
                        114,
                        6,
                        23
                      ],
                      [
                        6,
                        38,
                        72,
                        28
                      ],
                      [
                        1,
                        10,
                        12,
                        121
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      93,
                      174,
                      110,
                      199
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -131,
                      "feet_tongue_direct": 80.90277777777777,
                      "foot_tongue_auc": 91.46412037037037,
                      "group_accuracy": 77.25694444444444,
                      "group_errors": 131,
                      "hand_auc": 97.48746141975309,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 76,
                      "left_hits": 85,
                      "nll_group": 0.4321520627772942,
                      "nll_within": 0.33975836504759027,
                      "other_to_hand": 55,
                      "right_hits": 114,
                      "true_hand_direct": 88.88888888888889,
                      "within_auc": 94.47579089506173,
                      "within_blocked": 97,
                      "within_correct": 489,
                      "within_errors_saved": -53
                    },
                    "macro_f1_pct": 67.66873006483485,
                    "minimum_count_errors": 85,
                    "nll": 0.7719104278248845,
                    "pairwise_auc": {
                      "0-1": 0.9748746141975309,
                      "0-2": 0.9274209104938271,
                      "0-3": 0.9729938271604939,
                      "1-2": 0.9337866512345679,
                      "1-3": 0.9556327160493827,
                      "2-3": 0.9146412037037037
                    },
                    "recall_pct": {
                      "0": 59.02777777777778,
                      "1": 79.16666666666667,
                      "2": 50.0,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.4217472142092496,
                    "confusion": [
                      [
                        91,
                        7,
                        12,
                        34
                      ],
                      [
                        2,
                        99,
                        12,
                        31
                      ],
                      [
                        12,
                        25,
                        78,
                        29
                      ],
                      [
                        0,
                        7,
                        10,
                        127
                      ]
                    ],
                    "correct": 395,
                    "counts": [
                      105,
                      138,
                      112,
                      221
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.8125,
                      "cross_errors_saved": -133,
                      "feet_tongue_direct": 82.29166666666667,
                      "foot_tongue_auc": 93.23398919753086,
                      "group_accuracy": 76.90972222222223,
                      "group_errors": 133,
                      "hand_auc": 97.4633487654321,
                      "hand_pred_pct": 42.1875,
                      "hand_to_other": 89,
                      "left_hits": 91,
                      "nll_group": 0.45514803772772144,
                      "nll_within": 0.3383961466569646,
                      "other_to_hand": 44,
                      "right_hits": 99,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 95.34866898148148,
                      "within_blocked": 102,
                      "within_correct": 497,
                      "within_errors_saved": -48
                    },
                    "macro_f1_pct": 68.45791913281222,
                    "minimum_count_errors": 77,
                    "nll": 0.793544184384686,
                    "pairwise_auc": {
                      "0-1": 0.974633487654321,
                      "0-2": 0.9267457561728395,
                      "0-3": 0.97265625,
                      "1-2": 0.9289641203703703,
                      "1-3": 0.9578510802469136,
                      "2-3": 0.9323398919753086
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 68.75,
                      "2": 54.166666666666664,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed13-outer8": {
                  "F": {
                    "brier": 0.5738012844794321,
                    "confusion": [
                      [
                        91,
                        46,
                        7,
                        0
                      ],
                      [
                        6,
                        103,
                        27,
                        8
                      ],
                      [
                        20,
                        28,
                        83,
                        13
                      ],
                      [
                        13,
                        10,
                        34,
                        87
                      ]
                    ],
                    "correct": 364,
                    "counts": [
                      130,
                      187,
                      151,
                      108
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.034722222222222,
                      "cross_errors_saved": -113,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 87.48070987654322,
                      "group_accuracy": 80.38194444444444,
                      "group_errors": 113,
                      "hand_auc": 88.00636574074075,
                      "hand_pred_pct": 55.03472222222222,
                      "hand_to_other": 42,
                      "left_hits": 91,
                      "nll_group": 0.6574011226918659,
                      "nll_within": 0.7439555494476562,
                      "other_to_hand": 71,
                      "right_hits": 103,
                      "true_hand_direct": 77.08333333333333,
                      "within_auc": 87.74353780864197,
                      "within_blocked": 83,
                      "within_correct": 447,
                      "within_errors_saved": -99
                    },
                    "macro_f1_pct": 63.49445317483959,
                    "minimum_count_errors": 50,
                    "nll": 1.401356672139522,
                    "pairwise_auc": {
                      "0-1": 0.8800636574074074,
                      "0-2": 0.9286747685185185,
                      "0-3": 0.9785879629629629,
                      "1-2": 0.8078221450617284,
                      "1-3": 0.9364390432098766,
                      "2-3": 0.8748070987654321
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 71.52777777777777,
                      "2": 57.638888888888886,
                      "3": 60.416666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5202667088007747,
                    "confusion": [
                      [
                        96,
                        41,
                        7,
                        0
                      ],
                      [
                        2,
                        82,
                        42,
                        18
                      ],
                      [
                        8,
                        25,
                        80,
                        31
                      ],
                      [
                        4,
                        1,
                        19,
                        120
                      ]
                    ],
                    "correct": 378,
                    "counts": [
                      110,
                      149,
                      148,
                      169
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.034722222222222,
                      "cross_errors_saved": -105,
                      "feet_tongue_direct": 78.47222222222223,
                      "foot_tongue_auc": 87.55304783950618,
                      "group_accuracy": 81.77083333333333,
                      "group_errors": 105,
                      "hand_auc": 91.76793981481481,
                      "hand_pred_pct": 44.96527777777778,
                      "hand_to_other": 67,
                      "left_hits": 96,
                      "nll_group": 0.6466236354131029,
                      "nll_within": 0.5317667604796329,
                      "other_to_hand": 38,
                      "right_hits": 82,
                      "true_hand_direct": 80.90277777777777,
                      "within_auc": 89.6604938271605,
                      "within_blocked": 81,
                      "within_correct": 459,
                      "within_errors_saved": -93
                    },
                    "macro_f1_pct": 65.75877106717776,
                    "minimum_count_errors": 34,
                    "nll": 1.1783903958927355,
                    "pairwise_auc": {
                      "0-1": 0.9176793981481481,
                      "0-2": 0.9666763117283951,
                      "0-3": 0.9968171296296297,
                      "1-2": 0.8049286265432098,
                      "1-3": 0.9408757716049383,
                      "2-3": 0.8755304783950617
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 56.94444444444444,
                      "2": 55.55555555555556,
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
                    "brier": 0.5673050815627069,
                    "confusion": [
                      [
                        80,
                        55,
                        9,
                        0
                      ],
                      [
                        3,
                        102,
                        30,
                        9
                      ],
                      [
                        9,
                        30,
                        99,
                        6
                      ],
                      [
                        10,
                        11,
                        37,
                        86
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      102,
                      198,
                      175,
                      101
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -108,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 88.93711419753086,
                      "group_accuracy": 81.25,
                      "group_errors": 108,
                      "hand_auc": 88.35841049382717,
                      "hand_pred_pct": 52.083333333333336,
                      "hand_to_other": 48,
                      "left_hits": 80,
                      "nll_group": 0.6028825991608986,
                      "nll_within": 0.7477186118384886,
                      "other_to_hand": 60,
                      "right_hits": 102,
                      "true_hand_direct": 75.0,
                      "within_auc": 88.64776234567901,
                      "within_blocked": 72,
                      "within_correct": 439,
                      "within_errors_saved": -101
                    },
                    "macro_f1_pct": 64.24070509085401,
                    "minimum_count_errors": 85,
                    "nll": 1.3506012109993872,
                    "pairwise_auc": {
                      "0-1": 0.8835841049382716,
                      "0-2": 0.9501350308641975,
                      "0-3": 0.9824942129629629,
                      "1-2": 0.8182870370370371,
                      "1-3": 0.9272280092592593,
                      "2-3": 0.8893711419753086
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 70.83333333333333,
                      "2": 68.75,
                      "3": 59.72222222222222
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
                "S-F": true,
                "S-M4": true
              },
              "interpretation": {
                "cross_excess": -72,
                "cross_guard": false,
                "error_rate_increase_pp": {
                  "hand_to_other": 2.7584876543209877,
                  "other_to_hand": -4.147376543209877
                },
                "excess_by_side": {
                  "hand_to_other": 143,
                  "other_to_hand": -215
                },
                "expansion_reviewable": false,
                "matched_detail_gate": true,
                "specific_support": false,
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "F": 1349,
                "M4": 1333,
                "S": 1345
              },
              "secondary_differences": {
                "abs_hand_bias_pp_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.5590277777777777,
                    "1": 11.197916666666666,
                    "2": 9.288194444444445,
                    "3": 2.517361111111111,
                    "4": -6.163194444444445,
                    "5": -1.9965277777777777,
                    "6": -4.947916666666667,
                    "7": 4.774305555555555,
                    "8": 0.0
                  },
                  "by_seed": {
                    "12": 0.8487654320987654,
                    "13": 3.2021604938271606
                  },
                  "mean": 2.025462962962963
                },
                "abs_hand_bias_pp_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.2569444444444446,
                    "1": -10.416666666666666,
                    "2": -1.1284722222222223,
                    "3": -2.517361111111111,
                    "4": -6.510416666666667,
                    "5": 1.5625,
                    "6": 1.5625,
                    "7": 3.90625,
                    "8": -2.6041666666666665
                  },
                  "by_seed": {
                    "12": -0.038580246913580245,
                    "13": -4.050925925925926
                  },
                  "mean": -2.044753086419753
                },
                "abs_hand_bias_pp_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3020833333333333,
                    "1": 0.78125,
                    "2": 8.159722222222221,
                    "3": 0.0,
                    "4": -12.67361111111111,
                    "5": -0.4340277777777778,
                    "6": -3.3854166666666665,
                    "7": 8.680555555555555,
                    "8": -2.6041666666666665
                  },
                  "by_seed": {
                    "12": 0.8101851851851852,
                    "13": -0.8487654320987654
                  },
                  "mean": -0.019290123456790122
                },
                "cross_errors_saved_F-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": -13.5,
                    "2": -43.5,
                    "3": -20.5,
                    "4": 25.5,
                    "5": 14.5,
                    "6": 11.5,
                    "7": -3.5,
                    "8": -8.0
                  },
                  "by_seed": {
                    "12": -5.111111111111111,
                    "13": -4.444444444444445
                  },
                  "mean": -4.777777777777778
                },
                "cross_errors_saved_S-F": {
                  "both_positive": true,
                  "by_person": {
                    "0": -10.0,
                    "1": 29.0,
                    "2": 16.5,
                    "3": 31.5,
                    "4": 16.5,
                    "5": -8.0,
                    "6": 8.0,
                    "7": -5.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "12": 6.0,
                    "13": 11.555555555555555
                  },
                  "mean": 8.777777777777779
                },
                "cross_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -15.5,
                    "1": 15.5,
                    "2": -27.0,
                    "3": 11.0,
                    "4": 42.0,
                    "5": 6.5,
                    "6": 19.5,
                    "7": -9.0,
                    "8": -7.0
                  },
                  "by_seed": {
                    "12": 0.8888888888888888,
                    "13": 7.111111111111111
                  },
                  "mean": 4.0
                },
                "feet_tongue_direct_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.8194444444444446,
                    "1": 1.7361111111111112,
                    "2": 1.5625,
                    "3": -0.3472222222222222,
                    "4": 2.6041666666666665,
                    "5": 2.951388888888889,
                    "6": 3.9930555555555554,
                    "7": -2.6041666666666665,
                    "8": 1.9097222222222223
                  },
                  "by_seed": {
                    "12": 1.7746913580246915,
                    "13": 1.6975308641975309
                  },
                  "mean": 1.7361111111111112
                },
                "feet_tongue_direct_S-F": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.0833333333333335,
                    "1": 0.1736111111111111,
                    "2": -0.5208333333333334,
                    "3": 5.208333333333333,
                    "4": 1.0416666666666667,
                    "5": -0.8680555555555556,
                    "6": 0.5208333333333334,
                    "7": 3.298611111111111,
                    "8": -1.3888888888888888
                  },
                  "by_seed": {
                    "12": 0.5787037037037037,
                    "13": 0.6172839506172839
                  },
                  "mean": 0.5979938271604939
                },
                "feet_tongue_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.7361111111111112,
                    "1": 1.9097222222222223,
                    "2": 1.0416666666666667,
                    "3": 4.861111111111111,
                    "4": 3.6458333333333335,
                    "5": 2.0833333333333335,
                    "6": 4.513888888888889,
                    "7": 0.6944444444444444,
                    "8": 0.5208333333333334
                  },
                  "by_seed": {
                    "12": 2.353395061728395,
                    "13": 2.314814814814815
                  },
                  "mean": 2.334104938271605
                },
                "foot_tongue_auc_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.051601080246914,
                    "1": 1.140528549382716,
                    "2": 0.7185570987654321,
                    "3": 1.5335648148148149,
                    "4": 0.8608217592592593,
                    "5": 3.8941936728395063,
                    "6": 1.9266010802469136,
                    "7": -2.7512538580246915,
                    "8": 0.6100501543209876
                  },
                  "by_seed": {
                    "12": 1.3519161522633745,
                    "13": 1.5335648148148149
                  },
                  "mean": 1.4427404835390947
                },
                "foot_tongue_auc_S-F": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.1332947530864197,
                    "1": 1.2779706790123457,
                    "2": 0.17119984567901234,
                    "3": 2.498070987654321,
                    "4": -0.19048996913580246,
                    "5": 1.256269290123457,
                    "6": 0.24594907407407407,
                    "7": 2.963445216049383,
                    "8": 0.5521797839506173
                  },
                  "by_seed": {
                    "12": 0.6430041152263375,
                    "13": 1.055062585733882
                  },
                  "mean": 0.8490333504801097
                },
                "foot_tongue_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.9183063271604937,
                    "1": 2.4184992283950617,
                    "2": 0.8897569444444444,
                    "3": 4.031635802469136,
                    "4": 0.6703317901234568,
                    "5": 5.150462962962963,
                    "6": 2.1725501543209877,
                    "7": 0.21219135802469136,
                    "8": 1.162229938271605
                  },
                  "by_seed": {
                    "12": 1.994920267489712,
                    "13": 2.5886274005486967
                  },
                  "mean": 2.2917738340192044
                },
                "group_accuracy_F-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.9548611111111112,
                    "1": -2.34375,
                    "2": -7.552083333333333,
                    "3": -3.5590277777777777,
                    "4": 4.427083333333333,
                    "5": 2.517361111111111,
                    "6": 1.9965277777777777,
                    "7": -0.6076388888888888,
                    "8": -1.3888888888888888
                  },
                  "by_seed": {
                    "12": -0.8873456790123457,
                    "13": -0.7716049382716049
                  },
                  "mean": -0.8294753086419753
                },
                "group_accuracy_S-F": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.7361111111111112,
                    "1": 5.034722222222222,
                    "2": 2.8645833333333335,
                    "3": 5.46875,
                    "4": 2.8645833333333335,
                    "5": -1.3888888888888888,
                    "6": 1.3888888888888888,
                    "7": -0.9548611111111112,
                    "8": 0.1736111111111111
                  },
                  "by_seed": {
                    "12": 1.0416666666666667,
                    "13": 2.006172839506173
                  },
                  "mean": 1.5239197530864197
                },
                "group_accuracy_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.6909722222222223,
                    "1": 2.6909722222222223,
                    "2": -4.6875,
                    "3": 1.9097222222222223,
                    "4": 7.291666666666667,
                    "5": 1.1284722222222223,
                    "6": 3.3854166666666665,
                    "7": -1.5625,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "12": 0.15432098765432098,
                    "13": 1.2345679012345678
                  },
                  "mean": 0.6944444444444444
                },
                "group_errors_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.5,
                    "1": 13.5,
                    "2": 43.5,
                    "3": 20.5,
                    "4": -25.5,
                    "5": -14.5,
                    "6": -11.5,
                    "7": 3.5,
                    "8": 8.0
                  },
                  "by_seed": {
                    "12": 5.111111111111111,
                    "13": 4.444444444444445
                  },
                  "mean": 4.777777777777778
                },
                "group_errors_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": 10.0,
                    "1": -29.0,
                    "2": -16.5,
                    "3": -31.5,
                    "4": -16.5,
                    "5": 8.0,
                    "6": -8.0,
                    "7": 5.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "12": -6.0,
                    "13": -11.555555555555555
                  },
                  "mean": -8.777777777777779
                },
                "group_errors_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 15.5,
                    "1": -15.5,
                    "2": 27.0,
                    "3": -11.0,
                    "4": -42.0,
                    "5": -6.5,
                    "6": -19.5,
                    "7": 9.0,
                    "8": 7.0
                  },
                  "by_seed": {
                    "12": -0.8888888888888888,
                    "13": -7.111111111111111
                  },
                  "mean": -4.0
                },
                "hand_auc_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0971257716049383,
                    "1": 10.58545524691358,
                    "2": -1.4732831790123457,
                    "3": 2.816358024691358,
                    "4": 2.712673611111111,
                    "5": 6.317515432098766,
                    "6": 1.8928433641975309,
                    "7": 0.27488425925925924,
                    "8": -3.373360339506173
                  },
                  "by_seed": {
                    "12": 2.6223851165980796,
                    "13": 2.0109953703703702
                  },
                  "mean": 2.316690243484225
                },
                "hand_auc_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.14226466049382716,
                    "1": 0.7788387345679012,
                    "2": 0.2604166666666667,
                    "3": 0.41473765432098764,
                    "4": -0.09162808641975309,
                    "5": 0.935570987654321,
                    "6": -0.3255208333333333,
                    "7": -0.021701388888888888,
                    "8": -1.0199652777777777
                  },
                  "by_seed": {
                    "12": -0.13342335390946503,
                    "13": 0.30864197530864196
                  },
                  "mean": 0.08760931069958848
                },
                "hand_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.9548611111111112,
                    "1": 11.364293981481481,
                    "2": -1.212866512345679,
                    "3": 3.2310956790123457,
                    "4": 2.621045524691358,
                    "5": 7.253086419753086,
                    "6": 1.5673225308641976,
                    "7": 0.25318287037037035,
                    "8": -4.393325617283951
                  },
                  "by_seed": {
                    "12": 2.4889617626886147,
                    "13": 2.3196373456790123
                  },
                  "mean": 2.4042995541838135
                },
                "hand_pred_pct_F-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.5590277777777777,
                    "1": -11.197916666666666,
                    "2": -9.288194444444445,
                    "3": -1.6493055555555556,
                    "4": -6.163194444444445,
                    "5": 1.9965277777777777,
                    "6": -4.947916666666667,
                    "7": -4.774305555555555,
                    "8": 5.034722222222222
                  },
                  "by_seed": {
                    "12": -2.2376543209876543,
                    "13": -5.439814814814815
                  },
                  "mean": -3.8387345679012346
                },
                "hand_pred_pct_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.2569444444444446,
                    "1": 10.416666666666666,
                    "2": 1.1284722222222223,
                    "3": 0.2604166666666667,
                    "4": -6.510416666666667,
                    "5": -1.5625,
                    "6": 1.5625,
                    "7": -3.90625,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "12": -1.3117283950617284,
                    "13": 2.0833333333333335
                  },
                  "mean": 0.38580246913580246
                },
                "hand_pred_pct_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.3020833333333333,
                    "1": -0.78125,
                    "2": -8.159722222222221,
                    "3": -1.3888888888888888,
                    "4": -12.67361111111111,
                    "5": 0.4340277777777778,
                    "6": -3.3854166666666665,
                    "7": -8.680555555555555,
                    "8": 4.861111111111111
                  },
                  "by_seed": {
                    "12": -3.549382716049383,
                    "13": -3.3564814814814814
                  },
                  "mean": -3.452932098765432
                },
                "hand_to_other_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 13.0,
                    "1": 39.0,
                    "2": 48.5,
                    "3": 15.0,
                    "4": 5.0,
                    "5": -13.0,
                    "6": 8.5,
                    "7": 15.5,
                    "8": -10.5
                  },
                  "by_seed": {
                    "12": 9.0,
                    "13": 17.88888888888889
                  },
                  "mean": 13.444444444444445
                },
                "hand_to_other_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5,
                    "1": -44.5,
                    "2": -11.5,
                    "3": -16.5,
                    "4": 10.5,
                    "5": 8.5,
                    "6": -8.5,
                    "7": 14.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "12": 0.7777777777777778,
                    "13": -11.777777777777779
                  },
                  "mean": -5.5
                },
                "hand_to_other_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 11.5,
                    "1": -5.5,
                    "2": 37.0,
                    "3": -1.5,
                    "4": 15.5,
                    "5": -4.5,
                    "6": 0.0,
                    "7": 29.5,
                    "8": -10.5
                  },
                  "by_seed": {
                    "12": 9.777777777777779,
                    "13": 6.111111111111111
                  },
                  "mean": 7.944444444444445
                },
                "left_hits_F-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -24.5,
                    "1": -0.5,
                    "2": -25.0,
                    "3": 5.5,
                    "4": 0.0,
                    "5": 24.5,
                    "6": -1.5,
                    "7": 1.5,
                    "8": 0.5
                  },
                  "by_seed": {
                    "12": 0.7777777777777778,
                    "13": -5.111111111111111
                  },
                  "mean": -2.1666666666666665
                },
                "left_hits_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": 9.5,
                    "1": 7.0,
                    "2": 7.5,
                    "3": 18.5,
                    "4": -2.0,
                    "5": -12.0,
                    "6": -3.0,
                    "7": -3.0,
                    "8": -6.0
                  },
                  "by_seed": {
                    "12": -1.1111111111111112,
                    "13": 4.777777777777778
                  },
                  "mean": 1.8333333333333333
                },
                "left_hits_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -15.0,
                    "1": 6.5,
                    "2": -17.5,
                    "3": 24.0,
                    "4": -2.0,
                    "5": 12.5,
                    "6": -4.5,
                    "7": -1.5,
                    "8": -5.5
                  },
                  "by_seed": {
                    "12": -0.3333333333333333,
                    "13": -0.3333333333333333
                  },
                  "mean": -0.3333333333333333
                },
                "nll_group_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.01451240262471687,
                    "1": 0.05035858119432973,
                    "2": 0.07508524540053751,
                    "3": 0.062261478534213655,
                    "4": -0.015273216890033192,
                    "5": 0.11899313674757761,
                    "6": -0.016159990065258062,
                    "7": 0.06096371809559667,
                    "8": 0.054958178898942
                  },
                  "by_seed": {
                    "12": 0.0542078775277618,
                    "13": 0.029497617870280213
                  },
                  "mean": 0.04185274769902101
                },
                "nll_group_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0169222960820212,
                    "1": -0.04435132390415858,
                    "2": -0.016635245582171804,
                    "3": -0.06613481486588085,
                    "4": -0.08976782059282923,
                    "5": 0.10412872097715709,
                    "6": -0.029674983148725992,
                    "7": -0.006747242973932227,
                    "8": 0.0018335468218156903
                  },
                  "by_seed": {
                    "12": 0.011863466191439045,
                    "13": -0.0408472144551512
                  },
                  "mean": -0.014491874131856078
                },
                "nll_group_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0024098934573043296,
                    "1": 0.006007257290171153,
                    "2": 0.05844999981836571,
                    "3": -0.0038733363316671987,
                    "4": -0.10504103748286242,
                    "5": 0.2231218577247347,
                    "6": -0.045834973213984054,
                    "7": 0.05421647512166444,
                    "8": 0.05679172572075769
                  },
                  "by_seed": {
                    "12": 0.06607134371920084,
                    "13": -0.01134959658487099
                  },
                  "mean": 0.02736087356716492
                },
                "nll_within_F-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.013175292222428414,
                    "1": -0.05119443773539356,
                    "2": -0.006246821398683322,
                    "3": 0.014205738462603756,
                    "4": -0.06775524544140957,
                    "5": -0.06070619869033428,
                    "6": -0.08457615677317036,
                    "7": 0.037646681811439625,
                    "8": 0.1724304344785782
                  },
                  "by_seed": {
                    "12": -0.008923566888097426,
                    "13": -0.004270054780524335
                  },
                  "mean": -0.006596810834310882
                },
                "nll_within_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.04219046577015462,
                    "1": -0.02423954577693832,
                    "2": -0.024755488747487883,
                    "3": -0.04884176199060719,
                    "4": 0.00046371476950088364,
                    "5": -0.06662495414223313,
                    "6": -0.0052475221352007995,
                    "7": -0.05281862942112753,
                    "8": 0.03671782771803317
                  },
                  "by_seed": {
                    "12": -0.014093094506210886,
                    "13": -0.017719326372879377
                  },
                  "mean": -0.01590621043954513
                },
                "nll_within_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.029015173547726203,
                    "1": -0.07543398351233188,
                    "2": -0.031002310146171205,
                    "3": -0.034636023528003435,
                    "4": -0.06729153067190868,
                    "5": -0.1273311528325674,
                    "6": -0.08982367890837116,
                    "7": -0.015171947609687902,
                    "8": 0.20914826219661137
                  },
                  "by_seed": {
                    "12": -0.02301666139430831,
                    "13": -0.021989381153403716
                  },
                  "mean": -0.022503021273856005
                },
                "other_to_hand_F-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -7.5,
                    "1": -25.5,
                    "2": -5.0,
                    "3": 5.5,
                    "4": -30.5,
                    "5": -1.5,
                    "6": -20.0,
                    "7": -12.0,
                    "8": 18.5
                  },
                  "by_seed": {
                    "12": -3.888888888888889,
                    "13": -13.444444444444445
                  },
                  "mean": -8.666666666666666
                },
                "other_to_hand_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": 11.5,
                    "1": 15.5,
                    "2": -5.0,
                    "3": -15.0,
                    "4": -27.0,
                    "5": -0.5,
                    "6": 0.5,
                    "7": -8.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "12": -6.777777777777778,
                    "13": 0.2222222222222222
                  },
                  "mean": -3.2777777777777777
                },
                "other_to_hand_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.0,
                    "1": -10.0,
                    "2": -10.0,
                    "3": -9.5,
                    "4": -57.5,
                    "5": -2.0,
                    "6": -19.5,
                    "7": -20.5,
                    "8": 17.5
                  },
                  "by_seed": {
                    "12": -10.666666666666666,
                    "13": -13.222222222222221
                  },
                  "mean": -11.944444444444445
                },
                "right_hits_F-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 19.0,
                    "1": -16.5,
                    "2": -14.0,
                    "3": -16.0,
                    "4": 4.5,
                    "5": -8.0,
                    "6": -8.5,
                    "7": -14.5,
                    "8": 8.5
                  },
                  "by_seed": {
                    "12": -1.8888888888888888,
                    "13": -8.222222222222221
                  },
                  "mean": -5.055555555555555
                },
                "right_hits_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": -9.5,
                    "1": 28.5,
                    "2": 8.0,
                    "3": -10.5,
                    "4": -7.5,
                    "5": 5.0,
                    "6": 13.0,
                    "7": -7.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "12": -1.1111111111111112,
                    "13": 5.555555555555555
                  },
                  "mean": 2.2222222222222223
                },
                "right_hits_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 9.5,
                    "1": 12.0,
                    "2": -6.0,
                    "3": -26.5,
                    "4": -3.0,
                    "5": -3.0,
                    "6": 4.5,
                    "7": -21.5,
                    "8": 8.5
                  },
                  "by_seed": {
                    "12": -3.0,
                    "13": -2.6666666666666665
                  },
                  "mean": -2.8333333333333335
                },
                "true_hand_direct_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.2569444444444446,
                    "1": 9.895833333333334,
                    "2": -1.0416666666666667,
                    "3": 2.4305555555555554,
                    "4": 2.7777777777777777,
                    "5": 8.680555555555555,
                    "6": 1.3888888888888888,
                    "7": 2.6041666666666665,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "12": 3.9737654320987654,
                    "13": 2.199074074074074
                  },
                  "mean": 3.0864197530864197
                },
                "true_hand_direct_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.6944444444444444,
                    "1": -0.1736111111111111,
                    "2": 1.9097222222222223,
                    "3": 0.0,
                    "4": -0.3472222222222222,
                    "5": 1.0416666666666667,
                    "6": 0.1736111111111111,
                    "7": 0.5208333333333334,
                    "8": -2.2569444444444446
                  },
                  "by_seed": {
                    "12": -0.23148148148148148,
                    "13": 0.2700617283950617
                  },
                  "mean": 0.019290123456790122
                },
                "true_hand_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.5625,
                    "1": 9.722222222222221,
                    "2": 0.8680555555555556,
                    "3": 2.4305555555555554,
                    "4": 2.4305555555555554,
                    "5": 9.722222222222221,
                    "6": 1.5625,
                    "7": 3.125,
                    "8": -3.4722222222222223
                  },
                  "by_seed": {
                    "12": 3.742283950617284,
                    "13": 2.4691358024691357
                  },
                  "mean": 3.10570987654321
                },
                "within_auc_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.074363425925926,
                    "1": 5.862991898148148,
                    "2": -0.3773630401234568,
                    "3": 2.174961419753086,
                    "4": 1.7867476851851851,
                    "5": 5.105854552469136,
                    "6": 1.9097222222222223,
                    "7": -1.238184799382716,
                    "8": -1.3816550925925926
                  },
                  "by_seed": {
                    "12": 1.987150634430727,
                    "13": 1.7722800925925926
                  },
                  "mean": 1.87971536351166
                },
                "within_auc_S-F": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.6377797067901234,
                    "1": 1.0284047067901234,
                    "2": 0.2158082561728395,
                    "3": 1.4564043209876543,
                    "4": -0.1410590277777778,
                    "5": 1.0959201388888888,
                    "6": -0.03978587962962963,
                    "7": 1.4708719135802468,
                    "8": -0.23389274691358025
                  },
                  "by_seed": {
                    "12": 0.25479038065843623,
                    "13": 0.681852280521262
                  },
                  "mean": 0.4683213305898491
                },
                "within_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.4365837191358026,
                    "1": 6.891396604938271,
                    "2": -0.1615547839506173,
                    "3": 3.631365740740741,
                    "4": 1.6456886574074074,
                    "5": 6.2017746913580245,
                    "6": 1.8699363425925926,
                    "7": 0.23268711419753085,
                    "8": -1.6155478395061729
                  },
                  "by_seed": {
                    "12": 2.2419410150891634,
                    "13": 2.4541323731138545
                  },
                  "mean": 2.3480366941015087
                },
                "within_blocked_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.0,
                    "1": 33.0,
                    "2": 34.0,
                    "3": 16.0,
                    "4": -16.0,
                    "5": 4.0,
                    "6": 4.5,
                    "7": 6.0,
                    "8": 6.5
                  },
                  "by_seed": {
                    "12": 11.11111111111111,
                    "13": 9.555555555555555
                  },
                  "mean": 10.333333333333334
                },
                "within_blocked_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.0,
                    "1": -25.0,
                    "2": -17.0,
                    "3": -16.0,
                    "4": -12.0,
                    "5": 13.0,
                    "6": -7.5,
                    "7": 8.0,
                    "8": -6.0
                  },
                  "by_seed": {
                    "12": -3.2222222222222223,
                    "13": -9.555555555555555
                  },
                  "mean": -6.388888888888889
                },
                "within_blocked_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 10.0,
                    "1": 8.0,
                    "2": 17.0,
                    "3": 0.0,
                    "4": -28.0,
                    "5": 17.0,
                    "6": -3.0,
                    "7": 14.0,
                    "8": 0.5
                  },
                  "by_seed": {
                    "12": 7.888888888888889,
                    "13": 0.0
                  },
                  "mean": 3.9444444444444446
                },
                "within_correct_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 17.5,
                    "1": 33.5,
                    "2": 1.5,
                    "3": 6.0,
                    "4": 15.5,
                    "5": 33.5,
                    "6": 15.5,
                    "7": 0.0,
                    "8": 2.0
                  },
                  "by_seed": {
                    "12": 16.555555555555557,
                    "13": 11.222222222222221
                  },
                  "mean": 13.88888888888889
                },
                "within_correct_S-F": {
                  "both_positive": true,
                  "by_person": {
                    "0": -8.0,
                    "1": 0.0,
                    "2": 4.0,
                    "3": 15.0,
                    "4": 2.0,
                    "5": 0.5,
                    "6": 2.0,
                    "7": 11.0,
                    "8": -10.5
                  },
                  "by_seed": {
                    "12": 1.0,
                    "13": 2.5555555555555554
                  },
                  "mean": 1.7777777777777777
                },
                "within_correct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 9.5,
                    "1": 33.5,
                    "2": 5.5,
                    "3": 21.0,
                    "4": 17.5,
                    "5": 34.0,
                    "6": 17.5,
                    "7": 11.0,
                    "8": -8.5
                  },
                  "by_seed": {
                    "12": 17.555555555555557,
                    "13": 13.777777777777779
                  },
                  "mean": 15.666666666666666
                },
                "within_errors_saved_F-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 18.0,
                    "1": 14.0,
                    "2": 11.0,
                    "3": 10.5,
                    "4": 6.0,
                    "5": 15.0,
                    "6": -0.5,
                    "7": -2.5,
                    "8": 3.5
                  },
                  "by_seed": {
                    "12": 10.555555555555555,
                    "13": 6.111111111111111
                  },
                  "mean": 8.333333333333334
                },
                "within_errors_saved_S-F": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.0,
                    "1": -4.0,
                    "2": 4.5,
                    "3": -0.5,
                    "4": -2.5,
                    "5": -4.5,
                    "6": 1.5,
                    "7": 8.5,
                    "8": -5.5
                  },
                  "by_seed": {
                    "12": -1.7777777777777777,
                    "13": 0.5555555555555556
                  },
                  "mean": -0.6111111111111112
                },
                "within_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 15.0,
                    "1": 10.0,
                    "2": 15.5,
                    "3": 10.0,
                    "4": 3.5,
                    "5": 10.5,
                    "6": 1.0,
                    "7": 6.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "12": 8.777777777777779,
                    "13": 6.666666666666667
                  },
                  "mean": 7.722222222222222
                }
              },
              "selection_or_promotion": false
            }
          },
          "fit_count": 54,
          "fit_seal_sha256": "51d936298f572815638ece0da5f8942917a23daf9bb9007514ffb6c05f732528",
          "hosts_sha256": "084439672360840dbab4b39e030f753b85a6c98ffad6f77721ab39367e078407",
          "intake_proof": {
            "analysis_receipt_sha256": "727e682f23237e9e38f7b904c741122a211920866291c25bf4f88c7db068ab73",
            "artifact_manifest_sha256": "c21ddd351d88f49ccd78df9e99adc305dd4ec890dcb95684a68c843ceb6ee081",
            "contract_sha256": "6208b7898c64468e3dea64990349125319e9161ab47d6d930d97d79e820e524d",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1",
            "transaction_id": "2026-12-22_mvcnet_signed_detail_001_lab10-tx",
            "transfer_bytes": 19957409,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-signed-detail-001-v1",
          "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "transaction_id": "2026-12-22_mvcnet_signed_detail_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "STOP_CROSS_GROUP_COST",
        "round_id": "mvcnet-signed-detail-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-signed-detail-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-signed-detail-001-v1",
      "round_id": "mvcnet-signed-detail-001-v1",
      "run": {
        "bundle_id": "2026-12-22_mvcnet_signed_detail_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 111,
        "recorded_at": "2026-12-22T07:06:26.795711+00:00",
        "round_id": "mvcnet-signed-detail-001-v1",
        "run_prefix": "2026-12-22_mvcnet_signed_detail_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-22T07:08:27.246074+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-22T07:08:50.323086+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T07:09:23.421715+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6208b7898c64468e3dea64990349125319e9161ab47d6d930d97d79e820e524d",
                "execution_seconds": 30.802095890045166,
                "queue_seconds": 0.949732780456543,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_signed_detail_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 31.75182867050171
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T07:27:15.853191+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "6208b7898c64468e3dea64990349125319e9161ab47d6d930d97d79e820e524d",
                "execution_seconds": 1019.7690699100494,
                "queue_seconds": 3.4162821769714355,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_signed_detail_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1023.1853520870209
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-22T07:30:08.704599+00:00",
            "result": {
              "analysis_receipt_sha256": "727e682f23237e9e38f7b904c741122a211920866291c25bf4f88c7db068ab73",
              "artifact_manifest_sha256": "c21ddd351d88f49ccd78df9e99adc305dd4ec890dcb95684a68c843ceb6ee081",
              "contract_sha256": "6208b7898c64468e3dea64990349125319e9161ab47d6d930d97d79e820e524d",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-22_mvcnet_signed_detail_001_lab10-full-w1",
              "transaction_id": "2026-12-22_mvcnet_signed_detail_001_lab10-tx",
              "transfer_bytes": 19957409,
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
        "mvcnet_group_anchor_analysis": {
          "arm_pass": {
            "G": false
          },
          "check_count": 72,
          "contract_sha256": "8620ce51041a19af8b0b3ebb55f4333c192c473d2fd5a7bff096632ac7366e7f",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "A": 62.65432098765432,
                "G": 61.73804012345679,
                "M4": 59.52932098765432,
                "S": 61.68016975308642
              },
              "arm_pass": {
                "G": false
              },
              "contrasts_pp": {
                "A-M4": {
                  "by_person": {
                    "0": 1.7361111111111112,
                    "1": 2.517361111111111,
                    "2": -0.5208333333333334,
                    "3": 3.4722222222222223,
                    "4": 9.722222222222221,
                    "5": 2.951388888888889,
                    "6": 6.163194444444445,
                    "7": 1.1284722222222223,
                    "8": 0.9548611111111112
                  },
                  "by_seed": {
                    "14": 3.3371913580246915,
                    "15": 2.9128086419753085
                  },
                  "largest_gain_person": 4,
                  "mean": 3.125,
                  "mean_excluding_largest_gain_person": 2.3003472222222223,
                  "new_correct": 1090,
                  "new_wrong": 766
                },
                "A-S": {
                  "by_person": {
                    "0": 2.6909722222222223,
                    "1": 0.1736111111111111,
                    "2": 1.4756944444444444,
                    "3": 3.4722222222222223,
                    "4": 1.4756944444444444,
                    "5": -1.5625,
                    "6": 0.3472222222222222,
                    "7": -0.78125,
                    "8": 1.4756944444444444
                  },
                  "by_seed": {
                    "14": 1.3888888888888888,
                    "15": 0.5594135802469136
                  },
                  "largest_gain_person": 3,
                  "mean": 0.9741512345679012,
                  "mean_excluding_largest_gain_person": 0.6618923611111112,
                  "new_correct": 727,
                  "new_wrong": 626
                },
                "B-M4": {
                  "by_person": {
                    "0": -0.4340277777777778,
                    "1": 2.2569444444444446,
                    "2": -1.2152777777777777,
                    "3": -0.3472222222222222,
                    "4": 7.118055555555555,
                    "5": 5.555555555555555,
                    "6": 4.600694444444445,
                    "7": 2.0833333333333335,
                    "8": -0.6076388888888888
                  },
                  "by_seed": {
                    "14": 2.1026234567901234,
                    "15": 2.121913580246914
                  },
                  "largest_gain_person": 4,
                  "mean": 2.1122685185185186,
                  "mean_excluding_largest_gain_person": 1.4865451388888888,
                  "new_correct": 1212,
                  "new_wrong": 993
                },
                "B-S": {
                  "by_person": {
                    "0": 0.5208333333333334,
                    "1": -0.08680555555555555,
                    "2": 0.78125,
                    "3": -0.3472222222222222,
                    "4": -1.1284722222222223,
                    "5": 1.0416666666666667,
                    "6": -1.2152777777777777,
                    "7": 0.1736111111111111,
                    "8": -0.08680555555555555
                  },
                  "by_seed": {
                    "14": 0.15432098765432098,
                    "15": -0.23148148148148148
                  },
                  "largest_gain_person": 5,
                  "mean": -0.038580246913580245,
                  "mean_excluding_largest_gain_person": -0.1736111111111111,
                  "new_correct": 149,
                  "new_wrong": 153
                },
                "G-A": {
                  "by_person": {
                    "0": -3.2118055555555554,
                    "1": -0.78125,
                    "2": -0.2604166666666667,
                    "3": -2.34375,
                    "4": -1.0416666666666667,
                    "5": 0.0,
                    "6": -1.8229166666666667,
                    "7": 3.125,
                    "8": -1.9097222222222223
                  },
                  "by_seed": {
                    "14": -1.060956790123457,
                    "15": -0.7716049382716049
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "people_positive": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": -0.6293402777777778,
                    "1": -0.9331597222222222,
                    "2": -0.9982638888888888,
                    "3": -0.7378472222222222,
                    "4": -0.9006076388888888,
                    "5": -1.0308159722222223,
                    "6": -0.8029513888888888,
                    "7": -1.4214409722222223,
                    "8": -0.7921006944444444
                  },
                  "mean": -0.9162808641975309,
                  "mean_excluding_largest_gain_person": -1.4214409722222223,
                  "new_correct": 596,
                  "new_wrong": 691,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -1.9290123456790123,
                    0.33757716049382713
                  ],
                  "positive_people": 1,
                  "threshold_pp": 0.6
                },
                "G-B": {
                  "by_person": {
                    "0": -1.0416666666666667,
                    "1": -0.5208333333333334,
                    "2": 0.4340277777777778,
                    "3": 1.4756944444444444,
                    "4": 1.5625,
                    "5": -2.6041666666666665,
                    "6": -0.2604166666666667,
                    "7": 2.170138888888889,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "14": 0.1736111111111111,
                    "15": 0.019290123456790122
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "people_positive": false,
                    "seed_positive": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": 0.2387152777777778,
                    "1": 0.1736111111111111,
                    "2": 0.054253472222222224,
                    "3": -0.0759548611111111,
                    "4": -0.08680555555555555,
                    "5": 0.4340277777777778,
                    "6": 0.1410590277777778,
                    "7": -0.16276041666666666,
                    "8": 0.1519097222222222
                  },
                  "mean": 0.09645061728395062,
                  "mean_excluding_largest_gain_person": -0.16276041666666666,
                  "new_correct": 627,
                  "new_wrong": 617,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.8391203703703703,
                    0.9934413580246912
                  ],
                  "positive_people": 4,
                  "threshold_pp": 0.6
                },
                "G-M4": {
                  "by_person": {
                    "0": -1.4756944444444444,
                    "1": 1.7361111111111112,
                    "2": -0.78125,
                    "3": 1.1284722222222223,
                    "4": 8.680555555555555,
                    "5": 2.951388888888889,
                    "6": 4.340277777777778,
                    "7": 4.253472222222222,
                    "8": -0.9548611111111112
                  },
                  "by_seed": {
                    "14": 2.2762345679012346,
                    "15": 2.1412037037037037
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
                    "0": 2.6692708333333335,
                    "1": 2.267795138888889,
                    "2": 2.5824652777777777,
                    "3": 2.34375,
                    "4": 1.3997395833333333,
                    "5": 2.1158854166666665,
                    "6": 1.9422743055555556,
                    "7": 1.953125,
                    "8": 2.6041666666666665
                  },
                  "mean": 2.208719135802469,
                  "mean_excluding_largest_gain_person": 1.3997395833333333,
                  "new_correct": 1158,
                  "new_wrong": 929,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    0.32793209876543217,
                    4.2826485339505975
                  ],
                  "positive_people": 6,
                  "threshold_pp": 1.0
                },
                "G-S": {
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": -0.6076388888888888,
                    "2": 1.2152777777777777,
                    "3": 1.1284722222222223,
                    "4": 0.4340277777777778,
                    "5": -1.5625,
                    "6": -1.4756944444444444,
                    "7": 2.34375,
                    "8": -0.4340277777777778
                  },
                  "by_seed": {
                    "14": 0.3279320987654321,
                    "15": -0.21219135802469136
                  },
                  "checks": {
                    "harm_guard": true,
                    "minimum": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": 0.13020833333333334,
                    "1": 0.1410590277777778,
                    "2": -0.08680555555555555,
                    "3": -0.0759548611111111,
                    "4": 0.010850694444444444,
                    "5": 0.2604166666666667,
                    "6": 0.2495659722222222,
                    "7": -0.22786458333333334,
                    "8": 0.1193576388888889
                  },
                  "mean": 0.05787037037037037,
                  "mean_excluding_largest_gain_person": -0.22786458333333334,
                  "new_correct": 591,
                  "new_wrong": 585,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.7429108796296294,
                    0.8969907407407407
                  ],
                  "positive_people": 4,
                  "threshold_pp": -0.5
                },
                "S-M4": {
                  "by_person": {
                    "0": -0.9548611111111112,
                    "1": 2.34375,
                    "2": -1.9965277777777777,
                    "3": 0.0,
                    "4": 8.246527777777779,
                    "5": 4.513888888888889,
                    "6": 5.815972222222222,
                    "7": 1.9097222222222223,
                    "8": -0.5208333333333334
                  },
                  "by_seed": {
                    "14": 1.9483024691358024,
                    "15": 2.353395061728395
                  },
                  "largest_gain_person": 4,
                  "mean": 2.150848765432099,
                  "mean_excluding_largest_gain_person": 1.3888888888888888,
                  "new_correct": 1211,
                  "new_wrong": 988
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "A": {
                  "median_seconds": 297.1165,
                  "observed_without_contention": 0
                },
                "G": {
                  "median_seconds": 369.3695,
                  "observed_without_contention": 0
                },
                "M4": {
                  "median_seconds": 276.4755,
                  "observed_without_contention": 0
                },
                "S": {
                  "median_seconds": 340.1205,
                  "observed_without_contention": 0
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "source_probes": {
                  "fit-A-BNCI2014001-seed14-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.184999781690254,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995693887103632,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08958547562360764,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.499921131253068,
                        1.65460281811162,
                        10.724096812953773,
                        3.0219228684851123
                      ],
                      "head_grad_cos": [
                        0.4191725973209105,
                        0.4222699311356962,
                        0.4417004369832235
                      ],
                      "loss_by_route": [
                        1.4154365062713623,
                        1.386972427368164,
                        1.4182049036026,
                        1.391986608505249
                      ],
                      "raw_loss_parts": [
                        [
                          2.7844996452331543,
                          2.8281006813049316
                        ],
                        [
                          2.7844996452331543,
                          2.8281006813049316
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00961671257391572,
                        0.010542615782469511,
                        0.009954222245141864,
                        0.009643624071031809
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.059907106150517,
                      "detail_logit_rms": 0.5079174369253415,
                      "detail_rms": 0.9996026526678977,
                      "detail_weight": 0.5807569764268005,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07202044129371643,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.107926610293104,
                        2.3413300004736652,
                        10.962395504499467,
                        2.726778738011293
                      ],
                      "head_grad_cos": [
                        0.4565994135079614,
                        0.4139912167123094,
                        0.43589245031359175
                      ],
                      "loss_by_route": [
                        1.175328254699707,
                        1.1188747882843018,
                        1.1280698776245117,
                        1.1793427467346191
                      ],
                      "raw_loss_parts": [
                        [
                          2.4450297355651855,
                          2.0243887901306152
                        ],
                        [
                          2.508852481842041,
                          2.2249605655670166
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013615295174531639,
                        0.0115461484529078,
                        0.012324009876465425,
                        0.012264509685337543
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8963660493686407,
                      "detail_logit_rms": 0.8602647725379449,
                      "detail_rms": 0.999382849081054,
                      "detail_weight": 1.0762585529985722,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.044948920607566833,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.100544273097386,
                        1.4366745372140954,
                        8.1948122469309,
                        1.2152002032395963
                      ],
                      "head_grad_cos": [
                        0.22788009377898935,
                        0.15525215471429507,
                        0.2560077981235801
                      ],
                      "loss_by_route": [
                        0.717204749584198,
                        0.6793367862701416,
                        0.6583118438720703,
                        0.6772818565368652
                      ],
                      "raw_loss_parts": [
                        [
                          1.5692176818847656,
                          0.8459129333496094
                        ],
                        [
                          1.783955454826355,
                          1.2651844024658203
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012021554401144385,
                        0.015477717854082584,
                        0.014396744322539234,
                        0.011908889515325427
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.055665584968642,
                      "detail_logit_rms": 0.800489785036224,
                      "detail_rms": 0.9993087901544547,
                      "detail_weight": 1.1819518381447036,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03770233318209648,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.803604510129748,
                        1.4290890997107772,
                        6.620937808932195,
                        0.8504158334728101
                      ],
                      "head_grad_cos": [
                        0.34737196495173706,
                        0.1657658975612899,
                        0.2863553263675104
                      ],
                      "loss_by_route": [
                        0.7526137232780457,
                        0.6008497476577759,
                        0.6132253408432007,
                        0.6992571353912354
                      ],
                      "raw_loss_parts": [
                        [
                          1.6415414810180664,
                          0.681318998336792
                        ],
                        [
                          1.9541270732879639,
                          1.0549042224884033
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01486421562731266,
                        0.012397384092764696,
                        0.01313051744364202,
                        0.015157196110521909
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.003834762253875,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995980119172385,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08962290734052658,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.4925105668173,
                        1.6742883213150455,
                        10.876366111765602,
                        3.08248602307394
                      ],
                      "head_grad_cos": [
                        0.4283812069264015,
                        0.42582427530801503,
                        0.45557331926061684
                      ],
                      "loss_by_route": [
                        1.4124724864959717,
                        1.3801605701446533,
                        1.4163849353790283,
                        1.3947968482971191
                      ],
                      "raw_loss_parts": [
                        [
                          2.7728679180145264,
                          2.830946922302246
                        ],
                        [
                          2.7728679180145264,
                          2.830946922302246
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009614423383027315,
                        0.010506663704290986,
                        0.009919837350025773,
                        0.009604361839592457
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.233925359231835,
                      "detail_logit_rms": 0.5820170768528059,
                      "detail_rms": 0.9995937339100152,
                      "detail_weight": 0.5796498184875182,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07317257672548294,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.518172310834698,
                        2.5096908436886887,
                        15.076155901882192,
                        2.672343979978694
                      ],
                      "head_grad_cos": [
                        0.42539962665622766,
                        0.42195087495616823,
                        0.4251824973308021
                      ],
                      "loss_by_route": [
                        1.1889703273773193,
                        1.1276140213012695,
                        1.1511833667755127,
                        1.1815838813781738
                      ],
                      "raw_loss_parts": [
                        [
                          2.4691407680511475,
                          2.057401418685913
                        ],
                        [
                          2.469755172729492,
                          2.302406072616577
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01210219954373315,
                        0.013236261438578367,
                        0.012847721576690674,
                        0.013996738940477371
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.901314238380632,
                      "detail_logit_rms": 0.8346668093416982,
                      "detail_rms": 0.9993801993041821,
                      "detail_weight": 1.0667511573909743,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0427258126437664,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.301188645600863,
                        1.3744197400579117,
                        8.68016466362022,
                        1.1370970668260603
                      ],
                      "head_grad_cos": [
                        0.1827204799321282,
                        0.16501913907126625,
                        0.267385588205049
                      ],
                      "loss_by_route": [
                        0.6418269872665405,
                        0.6344891786575317,
                        0.5403546094894409,
                        0.6029247045516968
                      ],
                      "raw_loss_parts": [
                        [
                          1.3335644006729126,
                          0.8202109336853027
                        ],
                        [
                          1.475480318069458,
                          1.2099355459213257
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01361893373541534,
                        0.014806616120040417,
                        0.01201902818866074,
                        0.014816626848187298
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8093266615498402,
                      "detail_logit_rms": 0.7844310038741873,
                      "detail_rms": 0.9992864016337955,
                      "detail_weight": 1.1491904865979712,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04097934067249298,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.346976434136986,
                        1.309325159985681,
                        6.825229525184272,
                        0.8779609232107544
                      ],
                      "head_grad_cos": [
                        0.24497101517598552,
                        0.23102278847959906,
                        0.22455869821446386
                      ],
                      "loss_by_route": [
                        0.5855007171630859,
                        0.49041396379470825,
                        0.6082925796508789,
                        0.5564199686050415
                      ],
                      "raw_loss_parts": [
                        [
                          1.2400543689727783,
                          0.7550545930862427
                        ],
                        [
                          1.592505931854248,
                          0.8936396837234497
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01465846915380098,
                        0.013023956678807735,
                        0.014334400507237888,
                        0.012692528704064898
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.124385941404767,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996045546119134,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08970877528190613,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.156608466944705,
                        1.685353954287381,
                        10.193297237602952,
                        3.0173597809083517
                      ],
                      "head_grad_cos": [
                        0.4280581403386592,
                        0.4161869440503323,
                        0.45032933754848714
                      ],
                      "loss_by_route": [
                        1.4162343740463257,
                        1.3816807270050049,
                        1.4183778762817383,
                        1.3925981521606445
                      ],
                      "raw_loss_parts": [
                        [
                          2.773362398147583,
                          2.835528612136841
                        ],
                        [
                          2.773362398147583,
                          2.835528612136841
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00964107527397573,
                        0.01053962018340826,
                        0.009968492202460766,
                        0.009614820592105389
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.4018190574752145,
                      "detail_logit_rms": 0.5098897880627266,
                      "detail_rms": 0.9996576342231603,
                      "detail_weight": 0.5602723565914454,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07689578086137772,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.1880954651082964,
                        2.5185104473377153,
                        12.532226082164286,
                        2.9917862916646043
                      ],
                      "head_grad_cos": [
                        0.443697108776964,
                        0.4327162469012402,
                        0.46030470920633215
                      ],
                      "loss_by_route": [
                        1.1896774768829346,
                        1.1891295909881592,
                        1.1757001876831055,
                        1.247295618057251
                      ],
                      "raw_loss_parts": [
                        [
                          2.411892890930176,
                          2.247429847717285
                        ],
                        [
                          2.5028653144836426,
                          2.441417694091797
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013787817326374352,
                        0.011207049479708076,
                        0.012893448511022143,
                        0.012709737056866288
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.05521138715913,
                      "detail_logit_rms": 0.8309511172775647,
                      "detail_rms": 0.9994087532106541,
                      "detail_weight": 1.0557011668936425,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04474703595042229,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.244326621632059,
                        1.788725496357349,
                        9.669553113522117,
                        1.091838138748911
                      ],
                      "head_grad_cos": [
                        0.2793085224623442,
                        0.2868183871667312,
                        0.410778869796951
                      ],
                      "loss_by_route": [
                        0.6890178918838501,
                        0.671664834022522,
                        0.6083196401596069,
                        0.6427185535430908
                      ],
                      "raw_loss_parts": [
                        [
                          1.4767119884490967,
                          0.8855105638504028
                        ],
                        [
                          1.6526837348937988,
                          1.2085356712341309
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013477853359290748,
                        0.014172429218888283,
                        0.011536852805875242,
                        0.013631244248244911
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8841109818353963,
                      "detail_logit_rms": 0.874125556286534,
                      "detail_rms": 0.999285379398311,
                      "detail_weight": 1.1428066391633278,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.039763063192367554,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.123746177566524,
                        1.0844287343055714,
                        6.503376038659295,
                        0.7593347301514091
                      ],
                      "head_grad_cos": [
                        0.32911429989945934,
                        0.003581444339765566,
                        0.0683318011782964
                      ],
                      "loss_by_route": [
                        0.695751428604126,
                        0.5299981236457825,
                        0.5719600319862366,
                        0.5040441751480103
                      ],
                      "raw_loss_parts": [
                        [
                          1.3584939241409302,
                          0.680214524269104
                        ],
                        [
                          1.6251014471054077,
                          0.9396977424621582
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014753332128748298,
                        0.013995378627441823,
                        0.013778282940620556,
                        0.011033379938453436
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.484407790858443,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995760620877028,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08898817747831345,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.808723815917811,
                        1.6822205880967054,
                        9.399483176952529,
                        3.052953384325614
                      ],
                      "head_grad_cos": [
                        0.4167095135440215,
                        0.44301377001481584,
                        0.45077825611947464
                      ],
                      "loss_by_route": [
                        1.4020705223083496,
                        1.379902720451355,
                        1.4042481184005737,
                        1.3832776546478271
                      ],
                      "raw_loss_parts": [
                        [
                          2.7693119049072266,
                          2.800187349319458
                        ],
                        [
                          2.7693119049072266,
                          2.800187349319458
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009529069066047668,
                        0.010406697168946266,
                        0.009818435180932283,
                        0.009529935661703348
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.0002052633579925,
                      "detail_logit_rms": 0.5099582524288885,
                      "detail_rms": 0.9996385137450627,
                      "detail_weight": 0.5676396024478657,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07460958510637283,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.612894759168654,
                        2.6225494104821094,
                        11.108625190921087,
                        2.876601332834767
                      ],
                      "head_grad_cos": [
                        0.4255357036493672,
                        0.42836732100447933,
                        0.43261099857071106
                      ],
                      "loss_by_route": [
                        1.1454920768737793,
                        1.0853168964385986,
                        1.1998642683029175,
                        1.2125582695007324
                      ],
                      "raw_loss_parts": [
                        [
                          2.3276262283325195,
                          2.139455795288086
                        ],
                        [
                          2.405219554901123,
                          2.4141616821289062
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011528364848345518,
                        0.012585838790982962,
                        0.011755263549275696,
                        0.011984993238002062
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.1137693952669556,
                      "detail_logit_rms": 0.9115615878896779,
                      "detail_rms": 0.999369352063518,
                      "detail_weight": 1.0643145214871903,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.048897549510002136,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.923754494702836,
                        1.710352762949609,
                        9.705752079764432,
                        1.3203490511262013
                      ],
                      "head_grad_cos": [
                        0.3649736734323448,
                        0.3216527008975914,
                        0.3545264131633775
                      ],
                      "loss_by_route": [
                        0.6374791860580444,
                        0.605878472328186,
                        0.5989564657211304,
                        0.6040817499160767
                      ],
                      "raw_loss_parts": [
                        [
                          1.1452677249908447,
                          0.9952874183654785
                        ],
                        [
                          1.6243566274642944,
                          1.1278799772262573
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011327055864967406,
                        0.01352419437989738,
                        0.012316795997321606,
                        0.015177986756953032
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.852421550849586,
                      "detail_logit_rms": 0.8073005653841482,
                      "detail_rms": 0.9992820505655653,
                      "detail_weight": 1.1564929999659117,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.042450305074453354,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.508169173035334,
                        1.1284450331679194,
                        8.104198324161802,
                        1.1960761295079676
                      ],
                      "head_grad_cos": [
                        0.36066675680885774,
                        0.11543096090116592,
                        0.3549606983784599
                      ],
                      "loss_by_route": [
                        0.679795503616333,
                        0.5598474740982056,
                        0.5185869932174683,
                        0.5785622596740723
                      ],
                      "raw_loss_parts": [
                        [
                          1.3279930353164673,
                          0.813755452632904
                        ],
                        [
                          1.5406403541564941,
                          0.9911956787109375
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014186972752213478,
                        0.013378208270296454,
                        0.014704732690006495,
                        0.0142927750130184
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.449573547110972,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995589219776911,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08841973543167114,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.314274284641524,
                        1.789995302468411,
                        11.84219276265536,
                        3.0431136044475044
                      ],
                      "head_grad_cos": [
                        0.4339164438884339,
                        0.4433089731279127,
                        0.46198651828114967
                      ],
                      "loss_by_route": [
                        1.3979742527008057,
                        1.381687879562378,
                        1.394885540008545,
                        1.3872019052505493
                      ],
                      "raw_loss_parts": [
                        [
                          2.7879085540771484,
                          2.7738406658172607
                        ],
                        [
                          2.7879085540771484,
                          2.7738406658172607
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009514620993286371,
                        0.010391549672931433,
                        0.009784922702237964,
                        0.009917167481034994
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.2689301718624755,
                      "detail_logit_rms": 0.4948358630285873,
                      "detail_rms": 0.9995927580937943,
                      "detail_weight": 0.5635155513968381,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0788528323173523,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.656955902767243,
                        2.6820198400735054,
                        8.866715143485557,
                        2.5799400180854026
                      ],
                      "head_grad_cos": [
                        0.41571884404412174,
                        0.409836054242677,
                        0.4297663120601627
                      ],
                      "loss_by_route": [
                        1.187690258026123,
                        1.1871058940887451,
                        1.2147819995880127,
                        1.1993530988693237
                      ],
                      "raw_loss_parts": [
                        [
                          2.262423038482666,
                          2.4124202728271484
                        ],
                        [
                          2.387960910797119,
                          2.5150580406188965
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011772310826927423,
                        0.012032801285386086,
                        0.012123682536184788,
                        0.011457288404926658
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.9877739999413673,
                      "detail_logit_rms": 0.86767354555949,
                      "detail_rms": 0.9992724438224729,
                      "detail_weight": 1.0761533563813066,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04725313559174538,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.348661301439286,
                        1.541569723137157,
                        7.115474276163043,
                        0.9846439966978617
                      ],
                      "head_grad_cos": [
                        0.23603236872057842,
                        0.21566503656647917,
                        0.16658502831678496
                      ],
                      "loss_by_route": [
                        0.6131746768951416,
                        0.5000322461128235,
                        0.5451251268386841,
                        0.6044062376022339
                      ],
                      "raw_loss_parts": [
                        [
                          1.0801759958267212,
                          0.9059903025627136
                        ],
                        [
                          1.418631911277771,
                          1.120678424835205
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012251661508344114,
                        0.012501196935772896,
                        0.012682682398008183,
                        0.015226314623063786
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.0791739139826744,
                      "detail_logit_rms": 0.8229404550204262,
                      "detail_rms": 0.9992225202674225,
                      "detail_weight": 1.1597752694508598,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.048738911747932434,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.595170478577602,
                        1.1775000433632137,
                        8.775531871179094,
                        1.179129798222156
                      ],
                      "head_grad_cos": [
                        0.3128020089337838,
                        0.13568425189981714,
                        0.45174405174192434
                      ],
                      "loss_by_route": [
                        0.7523525357246399,
                        0.5098886489868164,
                        0.5383457541465759,
                        0.6430699825286865
                      ],
                      "raw_loss_parts": [
                        [
                          1.2654832601547241,
                          0.975247323513031
                        ],
                        [
                          1.3790894746780396,
                          1.2674939632415771
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01307946557062678,
                        0.01335436973005244,
                        0.014118908962700516,
                        0.013772937789326534
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.512585134946232,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995772151129058,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08749599009752274,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.679523117343693,
                        1.8286883200340163,
                        10.479970661115756,
                        2.914818512149959
                      ],
                      "head_grad_cos": [
                        0.42924413153958685,
                        0.4313932462303685,
                        0.45114016213814523
                      ],
                      "loss_by_route": [
                        1.3849513530731201,
                        1.379781723022461,
                        1.3920875787734985,
                        1.3714544773101807
                      ],
                      "raw_loss_parts": [
                        [
                          2.7996912002563477,
                          2.728583812713623
                        ],
                        [
                          2.7996912002563477,
                          2.728583812713623
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009633555542677641,
                        0.010563415009528399,
                        0.009976795641705394,
                        0.01002849591895938
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.1615891530346865,
                      "detail_logit_rms": 0.43480377078121224,
                      "detail_rms": 0.9996278665507939,
                      "detail_weight": 0.5654900707212903,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07249303162097931,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.076450547166144,
                        3.1495419043686446,
                        7.248157959669356,
                        2.324027458700286
                      ],
                      "head_grad_cos": [
                        0.41220342577959174,
                        0.49109998229628976,
                        0.4521971860114084
                      ],
                      "loss_by_route": [
                        1.1314754486083984,
                        1.1187639236450195,
                        1.1694868803024292,
                        1.1621962785720825
                      ],
                      "raw_loss_parts": [
                        [
                          2.279421091079712,
                          2.0507235527038574
                        ],
                        [
                          2.4926910400390625,
                          2.3410096168518066
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01141442358493805,
                        0.012011125683784485,
                        0.012959292624145746,
                        0.011518653482198715
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.6813400584732388,
                      "detail_logit_rms": 0.8687944625292005,
                      "detail_rms": 0.9992988271968466,
                      "detail_weight": 1.1029766116446416,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04520939290523529,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.9073235813332525,
                        1.375625718026211,
                        7.385825403604196,
                        0.9779531836029045
                      ],
                      "head_grad_cos": [
                        0.17003074944974622,
                        0.2529018946366527,
                        0.2567094388400546
                      ],
                      "loss_by_route": [
                        0.5423606038093567,
                        0.5185506939888,
                        0.4746238887310028,
                        0.5993555784225464
                      ],
                      "raw_loss_parts": [
                        [
                          1.0576419830322266,
                          0.843109667301178
                        ],
                        [
                          1.3994030952453613,
                          0.969626784324646
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01517349248751998,
                        0.012451704125851393,
                        0.01246037264354527,
                        0.01540942440260551
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.121096235778684,
                      "detail_logit_rms": 0.8896124936119256,
                      "detail_rms": 0.9992695945451037,
                      "detail_weight": 1.188962046762977,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.050523918122053146,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.057262484997864,
                        0.9771484530773668,
                        10.436203003002024,
                        1.8935740149232125
                      ],
                      "head_grad_cos": [
                        0.4001754442601029,
                        0.4320185498284005,
                        0.5315599815215134
                      ],
                      "loss_by_route": [
                        0.7483769655227661,
                        0.5780796408653259,
                        0.5775455832481384,
                        0.6095808744430542
                      ],
                      "raw_loss_parts": [
                        [
                          1.1534019708633423,
                          1.0826160907745361
                        ],
                        [
                          1.3317928314208984,
                          1.4593554735183716
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014272490749135613,
                        0.01312997801869642,
                        0.014368724194355309,
                        0.013803131878376007
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer6": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.457661895716358,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995764805870072,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08735670894384384,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.271925183263405,
                        1.8260011918490122,
                        9.693506258923291,
                        2.8474921674639884
                      ],
                      "head_grad_cos": [
                        0.4098162766251906,
                        0.413766656194279,
                        0.4386780869776131
                      ],
                      "loss_by_route": [
                        1.3739665746688843,
                        1.3836380243301392,
                        1.3896753787994385,
                        1.366918683052063
                      ],
                      "raw_loss_parts": [
                        [
                          2.7921054363250732,
                          2.722093105316162
                        ],
                        [
                          2.7921054363250732,
                          2.722093105316162
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009565477259457111,
                        0.010502279037609696,
                        0.009892012225463986,
                        0.009985607117414474
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.945471358466056,
                      "detail_logit_rms": 0.46792512895964056,
                      "detail_rms": 0.9996176017181041,
                      "detail_weight": 0.5326641969524961,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07311984151601791,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.136102201148126,
                        3.086243616205912,
                        9.533073850118122,
                        2.0756029307633157
                      ],
                      "head_grad_cos": [
                        0.414944820356155,
                        0.4774385703452553,
                        0.4265840996981788
                      ],
                      "loss_by_route": [
                        1.1303963661193848,
                        1.138044834136963,
                        1.138604760169983,
                        1.1401945352554321
                      ],
                      "raw_loss_parts": [
                        [
                          2.213226318359375,
                          2.0660176277160645
                        ],
                        [
                          2.489229202270508,
                          2.3260080814361572
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011711764527717605,
                        0.013282157306093723,
                        0.01224348577670753,
                        0.009831706993281841
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.7945359074784895,
                      "detail_logit_rms": 0.8570149620577853,
                      "detail_rms": 0.999333029697613,
                      "detail_weight": 1.0447635815905456,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04647992551326752,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.028830968449795,
                        1.3672956189353869,
                        7.723279059214506,
                        1.2649661242076977
                      ],
                      "head_grad_cos": [
                        0.21937420407944305,
                        0.22073834392875868,
                        0.305430186802512
                      ],
                      "loss_by_route": [
                        0.5967670679092407,
                        0.518805980682373,
                        0.5297845602035522,
                        0.5894384384155273
                      ],
                      "raw_loss_parts": [
                        [
                          1.0054192543029785,
                          0.9054563641548157
                        ],
                        [
                          1.3966217041015625,
                          1.1620948314666748
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012777107876900118,
                        0.012146662455052137,
                        0.0127010652795434,
                        0.013840102590620518
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.410856620701827,
                      "detail_logit_rms": 0.8390414298060219,
                      "detail_rms": 0.9991903667975249,
                      "detail_weight": 1.144459765982741,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04720388352870941,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.518328177231865,
                        1.218507966534407,
                        9.739620348926987,
                        1.322070113744006
                      ],
                      "head_grad_cos": [
                        0.46619145116390537,
                        0.18275496248158585,
                        0.4207138207210857
                      ],
                      "loss_by_route": [
                        0.7617747783660889,
                        0.6298558712005615,
                        0.7055651545524597,
                        0.6241236329078674
                      ],
                      "raw_loss_parts": [
                        [
                          1.443427324295044,
                          0.9514321088790894
                        ],
                        [
                          1.5527523756027222,
                          1.49502694606781
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015253647117788205,
                        0.015060033947520424,
                        0.013197639142163098,
                        0.014325306809041649
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer7": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.380311740262352,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996012133231683,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08835472911596298,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.954628758881048,
                        1.853977662033095,
                        8.479639759234775,
                        2.763839567233676
                      ],
                      "head_grad_cos": [
                        0.38623645127582507,
                        0.39172726671006997,
                        0.39934687602648566
                      ],
                      "loss_by_route": [
                        1.386742353439331,
                        1.3943774700164795,
                        1.391850471496582,
                        1.3919153213500977
                      ],
                      "raw_loss_parts": [
                        [
                          2.797278881072998,
                          2.7676072120666504
                        ],
                        [
                          2.797278881072998,
                          2.7676072120666504
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009207327384501696,
                        0.010618315543979406,
                        0.009861476253718138,
                        0.01006048102863133
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.696699004270315,
                      "detail_logit_rms": 0.5429098029282996,
                      "detail_rms": 0.9996484386741036,
                      "detail_weight": 0.5976177553453658,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06800151616334915,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.534581121747726,
                        2.7340005097714024,
                        8.24290391765804,
                        2.515954326189503
                      ],
                      "head_grad_cos": [
                        0.39520065559901385,
                        0.4045749507952744,
                        0.4114510404224253
                      ],
                      "loss_by_route": [
                        1.038683295249939,
                        1.0811073780059814,
                        1.0362334251403809,
                        1.1319365501403809
                      ],
                      "raw_loss_parts": [
                        [
                          2.082139253616333,
                          1.8354414701461792
                        ],
                        [
                          2.445305824279785,
                          2.2130351066589355
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01118423673324287,
                        0.012968010472832248,
                        0.01196138618979603,
                        0.01225862861610949
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.6293880100820233,
                      "detail_logit_rms": 0.9750445166072821,
                      "detail_rms": 0.999327127616468,
                      "detail_weight": 1.0800900195795813,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.056270938366651535,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.127447004875721,
                        1.6024203493512494,
                        9.503620364900312,
                        1.4944955195307363
                      ],
                      "head_grad_cos": [
                        0.24738840647518862,
                        0.26084056492323715,
                        0.243437777444433
                      ],
                      "loss_by_route": [
                        0.7316768169403076,
                        0.628780722618103,
                        0.6161501407623291,
                        0.7503328919410706
                      ],
                      "raw_loss_parts": [
                        [
                          1.134700059890747,
                          1.3287887573242188
                        ],
                        [
                          1.5928210020065308,
                          1.397571325302124
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012605455820448697,
                        0.013724108059705031,
                        0.01265309687005356,
                        0.013406722864601761
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.2366818671531234,
                      "detail_logit_rms": 0.8888671577375417,
                      "detail_rms": 0.9992046312353978,
                      "detail_weight": 1.174857280329076,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.046584390103816986,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.10172929171606,
                        1.0861726295860612,
                        10.285307350643956,
                        1.4175813463412337
                      ],
                      "head_grad_cos": [
                        0.486105823312828,
                        0.5350263031227765,
                        0.5172845694183568
                      ],
                      "loss_by_route": [
                        0.7299914360046387,
                        0.6291399598121643,
                        0.6392545700073242,
                        0.6505149602890015
                      ],
                      "raw_loss_parts": [
                        [
                          1.402320146560669,
                          0.9046199321746826
                        ],
                        [
                          1.4372012615203857,
                          1.5536606311798096
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015471657841771957,
                        0.014439597514865454,
                        0.014173260540701449,
                        0.011129753780551255
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer8": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.341826543026281,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995951095696977,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08867983520030975,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.055245700153526,
                        1.8536326922849056,
                        8.167594264034955,
                        2.8290667540733803
                      ],
                      "head_grad_cos": [
                        0.3922307227464566,
                        0.4015133331761607,
                        0.3964268249157079
                      ],
                      "loss_by_route": [
                        1.4045432806015015,
                        1.387183666229248,
                        1.3711514472961426,
                        1.4005290269851685
                      ],
                      "raw_loss_parts": [
                        [
                          2.7788660526275635,
                          2.784541606903076
                        ],
                        [
                          2.7788660526275635,
                          2.784541606903076
                        ]
                      ],
                      "reconstructed_loss_error": 1.430511474609375e-06,
                      "route_common_abs": [
                        0.009424029616639018,
                        0.010204439517110586,
                        0.00988831534050405,
                        0.010150664718821645
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.52831662782155,
                      "detail_logit_rms": 0.5116456472276616,
                      "detail_rms": 0.9996907644022078,
                      "detail_weight": 0.5644021525933562,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06464476883411407,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.823313417375159,
                        3.271378481230982,
                        14.520198037035037,
                        2.6074141107039264
                      ],
                      "head_grad_cos": [
                        0.5488820579887265,
                        0.5601991744656813,
                        0.5711220122207663
                      ],
                      "loss_by_route": [
                        1.031034231185913,
                        1.0128201246261597,
                        0.9836989641189575,
                        1.0258677005767822
                      ],
                      "raw_loss_parts": [
                        [
                          2.031379461288452,
                          1.679200291633606
                        ],
                        [
                          2.261544942855835,
                          2.1347177028656006
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012178413453511894,
                        0.012506995117291808,
                        0.012409724993631244,
                        0.010176415205933154
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.2032897428595555,
                      "detail_logit_rms": 0.9302119353277666,
                      "detail_rms": 0.9992605274114311,
                      "detail_weight": 1.0582394119522218,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04788060486316681,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.22857304713355,
                        1.2981577304304783,
                        7.976696358619244,
                        1.2020226567821934
                      ],
                      "head_grad_cos": [
                        0.2599323024303761,
                        0.21832135791065754,
                        0.3591974005043844
                      ],
                      "loss_by_route": [
                        0.6768099069595337,
                        0.542747974395752,
                        0.6873471736907959,
                        0.6473087668418884
                      ],
                      "raw_loss_parts": [
                        [
                          1.2732577323913574,
                          0.9347208738327026
                        ],
                        [
                          1.534629225730896,
                          1.365820050239563
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013415935914963484,
                        0.013398819835856557,
                        0.014705805806443095,
                        0.01218868351134006
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.984602525729565,
                      "detail_logit_rms": 0.8489350657951188,
                      "detail_rms": 0.999115982443209,
                      "detail_weight": 1.148751103060436,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04421002417802811,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.922028201206052,
                        0.948378338316993,
                        9.420812049740784,
                        1.0126207975245174
                      ],
                      "head_grad_cos": [
                        0.3039748598958403,
                        0.35464999091039406,
                        0.27005776702730233
                      ],
                      "loss_by_route": [
                        0.6278394460678101,
                        0.6219736933708191,
                        0.5121196508407593,
                        0.5686468482017517
                      ],
                      "raw_loss_parts": [
                        [
                          1.1980305910110474,
                          0.8222077488899231
                        ],
                        [
                          1.4644503593444824,
                          1.1764706373214722
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011286917884717695,
                        0.014909289340721443,
                        0.014057250169571489,
                        0.013597593206213787
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.62231283450593,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994897622810858,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09010899066925049,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.400940676531036,
                        1.7506894647691247,
                        8.866310944355593,
                        3.924842270841425
                      ],
                      "head_grad_cos": [
                        0.5318286456675572,
                        0.539822096562656,
                        0.5541150417571098
                      ],
                      "loss_by_route": [
                        1.4212350845336914,
                        1.428375244140625,
                        1.394073247909546,
                        1.4160065650939941
                      ],
                      "raw_loss_parts": [
                        [
                          2.8041224479675293,
                          2.855567693710327
                        ],
                        [
                          2.8041224479675293,
                          2.855567693710327
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009737883228808641,
                        0.010332293342798948,
                        0.010453231167048216,
                        0.010029773693531752
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.395237165749181,
                      "detail_logit_rms": 0.58555520429759,
                      "detail_rms": 0.9995457100160163,
                      "detail_weight": 0.5784159810548838,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.060764554888010025,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.455099113920516,
                        2.044374494930912,
                        7.987525385765493,
                        1.8969215816562617
                      ],
                      "head_grad_cos": [
                        0.3087271974438721,
                        0.4139969970920231,
                        0.3321126055476249
                      ],
                      "loss_by_route": [
                        0.968567430973053,
                        1.0402389764785767,
                        0.9330152273178101,
                        0.9933744668960571
                      ],
                      "raw_loss_parts": [
                        [
                          2.1214346885681152,
                          1.4819170236587524
                        ],
                        [
                          2.321220636367798,
                          1.9458198547363281
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012503848411142826,
                        0.013150322367437184,
                        0.013342068530619144,
                        0.012874034349806607
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.821229345774684,
                      "detail_logit_rms": 0.8550618577972092,
                      "detail_rms": 0.9993038492179471,
                      "detail_weight": 1.1086597629004153,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04991937801241875,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.665437634305334,
                        2.19250010906689,
                        10.739672294204713,
                        1.9420921466882046
                      ],
                      "head_grad_cos": [
                        0.2789493628001877,
                        0.293929394504438,
                        0.3858338462404395
                      ],
                      "loss_by_route": [
                        0.7638855576515198,
                        0.7741469144821167,
                        0.9060742855072021,
                        0.6328495740890503
                      ],
                      "raw_loss_parts": [
                        [
                          1.9444661140441895,
                          1.050334095954895
                        ],
                        [
                          1.8812172412872314,
                          1.277895212173462
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01427689880352645,
                        0.012894087354652584,
                        0.01542828396335949,
                        0.013823879649862647
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.034178849733315,
                      "detail_logit_rms": 0.9184251605753634,
                      "detail_rms": 0.9992524632413491,
                      "detail_weight": 1.2105855912581285,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03923846036195755,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.66963242816631,
                        1.3854678982948572,
                        10.85862404828755,
                        1.228506136986415
                      ],
                      "head_grad_cos": [
                        0.45930211888491035,
                        0.40301613953536913,
                        0.5174837031608321
                      ],
                      "loss_by_route": [
                        0.6560460329055786,
                        0.5962253212928772,
                        0.6216894388198853,
                        0.6057246923446655
                      ],
                      "raw_loss_parts": [
                        [
                          1.4096425771713257,
                          0.6794984936714172
                        ],
                        [
                          1.868530035018921,
                          1.0017000436782837
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012900334753794596,
                        0.014315844513475895,
                        0.014926664371159859,
                        0.01492438034620136
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.538419513290627,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995160742596659,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09043020009994507,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.693262897259096,
                        1.6799927083444064,
                        8.415344868108368,
                        3.7291728480247976
                      ],
                      "head_grad_cos": [
                        0.5023069128458837,
                        0.4955420788090944,
                        0.5281491099757433
                      ],
                      "loss_by_route": [
                        1.4238876104354858,
                        1.4413131475448608,
                        1.3954691886901855,
                        1.415794849395752
                      ],
                      "raw_loss_parts": [
                        [
                          2.805798053741455,
                          2.870666742324829
                        ],
                        [
                          2.805798053741455,
                          2.870666742324829
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009732212871313095,
                        0.010273253079503775,
                        0.010420046048238873,
                        0.010041158413514495
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.534455270107678,
                      "detail_logit_rms": 0.5632116766538215,
                      "detail_rms": 0.9995123286711535,
                      "detail_weight": 0.5733757998973781,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05627928674221039,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.454540266101815,
                        1.7705457537264542,
                        11.498491554191085,
                        2.320387447772859
                      ],
                      "head_grad_cos": [
                        0.2911704495705182,
                        0.3348055857721369,
                        0.3729870152096213
                      ],
                      "loss_by_route": [
                        0.901293933391571,
                        0.9360878467559814,
                        0.8923486471176147,
                        0.9230561256408691
                      ],
                      "raw_loss_parts": [
                        [
                          1.9186136722564697,
                          1.3477675914764404
                        ],
                        [
                          2.1362438201904297,
                          1.9029481410980225
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012617426924407482,
                        0.013583103194832802,
                        0.012878021225333214,
                        0.012606570962816477
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.5962342951014246,
                      "detail_logit_rms": 0.8754799227932514,
                      "detail_rms": 0.9992422147643074,
                      "detail_weight": 1.0885466009116187,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.050789494067430496,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.647474093779064,
                        2.3292885964677943,
                        9.385690238872488,
                        1.9046779548443382
                      ],
                      "head_grad_cos": [
                        0.40244158040880007,
                        0.4401374747059741,
                        0.3733822086743108
                      ],
                      "loss_by_route": [
                        0.6805367469787598,
                        0.7633891105651855,
                        0.819179356098175,
                        0.6096609234809875
                      ],
                      "raw_loss_parts": [
                        [
                          1.526476502418518,
                          1.0912013053894043
                        ],
                        [
                          1.7673074007034302,
                          1.3605470657348633
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014342366160789766,
                        0.013211191166192293,
                        0.01443919805205951,
                        0.013414949688900446
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8631669823399704,
                      "detail_logit_rms": 1.003740121944385,
                      "detail_rms": 0.999203507076779,
                      "detail_weight": 1.192437386485566,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04820225387811661,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.398994292383263,
                        0.9373814833662163,
                        14.636297123469642,
                        1.2045297608225671
                      ],
                      "head_grad_cos": [
                        0.3886220451009444,
                        0.4289323807040072,
                        0.28970911291994017
                      ],
                      "loss_by_route": [
                        0.5618427991867065,
                        0.5347660779953003,
                        0.5646917819976807,
                        0.6196979284286499
                      ],
                      "raw_loss_parts": [
                        [
                          1.023468017578125,
                          0.9493901133537292
                        ],
                        [
                          1.3999946117401123,
                          1.1891446113586426
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012118406011722982,
                        0.01279822108335793,
                        0.012354056913864042,
                        0.014585285447537899
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.598334538921813,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.999519122185567,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.090251125395298,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.649158209680701,
                        1.717017585035278,
                        8.389174459462762,
                        3.7052907823586945
                      ],
                      "head_grad_cos": [
                        0.4891886135359882,
                        0.4965206472463524,
                        0.5257081549019336
                      ],
                      "loss_by_route": [
                        1.4253149032592773,
                        1.4338698387145996,
                        1.398876667022705,
                        1.4147639274597168
                      ],
                      "raw_loss_parts": [
                        [
                          2.810458183288574,
                          2.8623673915863037
                        ],
                        [
                          2.810458183288574,
                          2.8623673915863037
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009723490104079247,
                        0.010328253265470266,
                        0.010452899616211653,
                        0.010020729852840304
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.381505737496621,
                      "detail_logit_rms": 0.5938526681392421,
                      "detail_rms": 0.9996352668419993,
                      "detail_weight": 0.560974636434771,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06500618159770966,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.439730582528941,
                        1.896321360990827,
                        9.42096102683438,
                        2.205653639946396
                      ],
                      "head_grad_cos": [
                        0.30476724024436197,
                        0.39793427595721004,
                        0.35164972499232594
                      ],
                      "loss_by_route": [
                        1.0081126689910889,
                        1.044291615486145,
                        1.019672155380249,
                        1.0612684488296509
                      ],
                      "raw_loss_parts": [
                        [
                          2.0428261756896973,
                          1.6745884418487549
                        ],
                        [
                          2.3382108211517334,
                          2.211064100265503
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012885227566584945,
                        0.012727889465168118,
                        0.012652049248572439,
                        0.012067197123542428
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.4626102022021383,
                      "detail_logit_rms": 0.8014993394462671,
                      "detail_rms": 0.9993023869844846,
                      "detail_weight": 1.0477221679168178,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.050426483154296875,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.398073217131009,
                        1.8565627990597764,
                        8.601312795108564,
                        1.5637952599913654
                      ],
                      "head_grad_cos": [
                        0.2588683560374688,
                        0.3193549436988851,
                        0.3215514038103258
                      ],
                      "loss_by_route": [
                        0.7342979907989502,
                        0.750434935092926,
                        0.7804659605026245,
                        0.6571370959281921
                      ],
                      "raw_loss_parts": [
                        [
                          1.6106396913528442,
                          1.0944288969039917
                        ],
                        [
                          1.7738374471664429,
                          1.365765929222107
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013513868601876311,
                        0.012765063584083691,
                        0.013716375862713903,
                        0.01406215074005246
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.14073239436318,
                      "detail_logit_rms": 0.9827993223990327,
                      "detail_rms": 0.9993264348805388,
                      "detail_weight": 1.1661971547961134,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04948446527123451,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        11.055497295725862,
                        1.1442998860480529,
                        11.68058422676481,
                        1.478502010846397
                      ],
                      "head_grad_cos": [
                        0.5054892377206504,
                        0.5088834744446202,
                        0.5127823034826284
                      ],
                      "loss_by_route": [
                        0.7676324248313904,
                        0.6671241521835327,
                        0.707994282245636,
                        0.7879701256752014
                      ],
                      "raw_loss_parts": [
                        [
                          1.4690157175064087,
                          1.0338574647903442
                        ],
                        [
                          1.9240992069244385,
                          1.4344695806503296
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01285708438808797,
                        0.014532059846715129,
                        0.013049555127508938,
                        0.015589828719384968
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.689316632257123,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994980681311938,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09028025716543198,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.280871170918017,
                        1.651557251526374,
                        8.173749333631559,
                        3.2765905731646945
                      ],
                      "head_grad_cos": [
                        0.41584757324621735,
                        0.4049089347419057,
                        0.46128137915082046
                      ],
                      "loss_by_route": [
                        1.427231788635254,
                        1.4206370115280151,
                        1.4058282375335693,
                        1.4127635955810547
                      ],
                      "raw_loss_parts": [
                        [
                          2.802100896835327,
                          2.8643598556518555
                        ],
                        [
                          2.802100896835327,
                          2.8643598556518555
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009665720630437136,
                        0.010253245243802667,
                        0.01039164257235825,
                        0.009943444281816483
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.228823171944353,
                      "detail_logit_rms": 0.5728324287690122,
                      "detail_rms": 0.999523869345712,
                      "detail_weight": 0.5704799053140739,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06496228277683258,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.484327369558636,
                        1.921472015153354,
                        8.093766072213523,
                        2.313671670445913
                      ],
                      "head_grad_cos": [
                        0.3355861052171683,
                        0.38497683993891585,
                        0.39561147594608587
                      ],
                      "loss_by_route": [
                        0.9573605060577393,
                        1.029595136642456,
                        0.9697481989860535,
                        1.0109184980392456
                      ],
                      "raw_loss_parts": [
                        [
                          1.8993829488754272,
                          1.6906745433807373
                        ],
                        [
                          2.1663451194763184,
                          2.178842067718506
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012219686526805162,
                        0.011327508371323347,
                        0.012111496180295944,
                        0.011583551182411611
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.651620599159372,
                      "detail_logit_rms": 0.7678379144319585,
                      "detail_rms": 0.9993798639221537,
                      "detail_weight": 1.0424764138464697,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05389445275068283,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.483244103006141,
                        2.1618589519092453,
                        11.81306048344067,
                        2.1790383834710587
                      ],
                      "head_grad_cos": [
                        0.4330746500989375,
                        0.43398849392283667,
                        0.32661390951446234
                      ],
                      "loss_by_route": [
                        0.7912589311599731,
                        0.7466318011283875,
                        0.8490779399871826,
                        0.7426121234893799
                      ],
                      "raw_loss_parts": [
                        [
                          1.6752327680587769,
                          1.2320128679275513
                        ],
                        [
                          1.90910804271698,
                          1.4428080320358276
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014459028752753511,
                        0.013524373360269237,
                        0.013137876645942015,
                        0.01523103292569241
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.005151232040057,
                      "detail_logit_rms": 0.9499364950888743,
                      "detail_rms": 0.9992835919728568,
                      "detail_weight": 1.1524660245856937,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04959307983517647,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.692790383089713,
                        1.158104880925473,
                        13.677648638086927,
                        1.5938743505495176
                      ],
                      "head_grad_cos": [
                        0.45373349639667626,
                        0.5798666844736156,
                        0.3342206189455993
                      ],
                      "loss_by_route": [
                        0.618490993976593,
                        0.6762518882751465,
                        0.5932031869888306,
                        0.784784197807312
                      ],
                      "raw_loss_parts": [
                        [
                          1.2844611406326294,
                          0.9738270044326782
                        ],
                        [
                          1.8307559490203857,
                          1.2564163208007812
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013413491251412779,
                        0.014680423075333238,
                        0.012482376187108457,
                        0.015510222994978062
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.531941249499285,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994852531407761,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08956222236156464,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.074337391059586,
                        1.5348892816222854,
                        8.759684326384189,
                        3.2318266825093755
                      ],
                      "head_grad_cos": [
                        0.3945179218144152,
                        0.3830146089223772,
                        0.44125030716446245
                      ],
                      "loss_by_route": [
                        1.4188714027404785,
                        1.4201995134353638,
                        1.4017869234085083,
                        1.4069504737854004
                      ],
                      "raw_loss_parts": [
                        [
                          2.8173511028289795,
                          2.8304572105407715
                        ],
                        [
                          2.8173511028289795,
                          2.8304572105407715
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009671411477029324,
                        0.01019853982143104,
                        0.010395173216238618,
                        0.009970617713406682
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.319842678166796,
                      "detail_logit_rms": 0.5315101715693124,
                      "detail_rms": 0.9994989743224487,
                      "detail_weight": 0.5549003163877371,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06533683836460114,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.614687078188193,
                        1.722555556168111,
                        7.631557186178313,
                        2.2753455825397637
                      ],
                      "head_grad_cos": [
                        0.3406196655273728,
                        0.41233990857762953,
                        0.39020676714488156
                      ],
                      "loss_by_route": [
                        1.0167638063430786,
                        1.0745079517364502,
                        1.0039663314819336,
                        1.0474696159362793
                      ],
                      "raw_loss_parts": [
                        [
                          2.0398569107055664,
                          1.710518479347229
                        ],
                        [
                          2.2632336616516113,
                          2.271806001663208
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012098571751266718,
                        0.013168857316486537,
                        0.012967341463081539,
                        0.01237786840647459
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.4343042332059075,
                      "detail_logit_rms": 0.8166398920176087,
                      "detail_rms": 0.9992416992009792,
                      "detail_weight": 1.0821886057966132,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.052599433809518814,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.663766996251036,
                        2.0979289903175244,
                        11.066157858042452,
                        1.5764659931557918
                      ],
                      "head_grad_cos": [
                        0.4545735844557753,
                        0.41493772641179294,
                        0.4093274664701426
                      ],
                      "loss_by_route": [
                        0.7520484924316406,
                        0.6780507564544678,
                        0.7619779109954834,
                        0.7100015878677368
                      ],
                      "raw_loss_parts": [
                        [
                          1.6828161478042603,
                          1.1276237964630127
                        ],
                        [
                          1.747833490371704,
                          1.2458837032318115
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01483556954190135,
                        0.014252569060772657,
                        0.014670722011942416,
                        0.015495075486162357
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.1675733148872043,
                      "detail_logit_rms": 0.9638738610800826,
                      "detail_rms": 0.9991659109084123,
                      "detail_weight": 1.1955584670835355,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.046212468296289444,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.9408239511527,
                        1.1542964533898248,
                        10.881244969587247,
                        1.4290016177125568
                      ],
                      "head_grad_cos": [
                        0.46970343056336683,
                        0.4346395132819184,
                        0.4380818756572614
                      ],
                      "loss_by_route": [
                        0.6462055444717407,
                        0.602668285369873,
                        0.6491981744766235,
                        0.6816492676734924
                      ],
                      "raw_loss_parts": [
                        [
                          1.334149956703186,
                          0.888393759727478
                        ],
                        [
                          1.6982314586639404,
                          1.2386674880981445
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014489688444882631,
                        0.014267057180404663,
                        0.01296535599976778,
                        0.015333672985434532
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.498378074425105,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994751626825925,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08931006491184235,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        4.757854158628986,
                        1.5655916549498132,
                        8.226160628389032,
                        2.8117147957614486
                      ],
                      "head_grad_cos": [
                        0.3497058878880851,
                        0.3247060789763092,
                        0.3715073661192551
                      ],
                      "loss_by_route": [
                        1.415043592453003,
                        1.4196946620941162,
                        1.388182282447815,
                        1.4099512100219727
                      ],
                      "raw_loss_parts": [
                        [
                          2.8153390884399414,
                          2.817532539367676
                        ],
                        [
                          2.8153390884399414,
                          2.817532539367676
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009185659233480692,
                        0.010342443129047751,
                        0.010522636002860963,
                        0.010092225857079029
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.070997815350519,
                      "detail_logit_rms": 0.5718265914967924,
                      "detail_rms": 0.9996862452933203,
                      "detail_weight": 0.5848735944930281,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06481947004795074,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.582370516144701,
                        1.9802860777835452,
                        7.895698298714683,
                        2.307707443639147
                      ],
                      "head_grad_cos": [
                        0.39823638555017227,
                        0.40072468942013195,
                        0.3836600090587786
                      ],
                      "loss_by_route": [
                        0.9720979928970337,
                        1.0471247434616089,
                        1.0274889469146729,
                        1.0223075151443481
                      ],
                      "raw_loss_parts": [
                        [
                          2.0883541107177734,
                          1.678519368171692
                        ],
                        [
                          2.239044189453125,
                          2.1321206092834473
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011072597932070494,
                        0.012505068094469607,
                        0.011619680793955922,
                        0.012085030786693096
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.766612752881322,
                      "detail_logit_rms": 0.8316996743828665,
                      "detail_rms": 0.9993324249591934,
                      "detail_weight": 1.0765166441939047,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05310631915926933,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.862167391798527,
                        1.8653925829631568,
                        15.659804112458477,
                        1.7745174008128135
                      ],
                      "head_grad_cos": [
                        0.30590353382977264,
                        0.30298911191241323,
                        0.23524390707495207
                      ],
                      "loss_by_route": [
                        0.6922357082366943,
                        0.7417890429496765,
                        0.8392483592033386,
                        0.7675421237945557
                      ],
                      "raw_loss_parts": [
                        [
                          1.6818687915802002,
                          1.2568269968032837
                        ],
                        [
                          1.7738699913024902,
                          1.3690648078918457
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01493278899579309,
                        0.012902806978672743,
                        0.013755636115092784,
                        0.01478023040908738
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.145002201782113,
                      "detail_logit_rms": 0.9602619437712494,
                      "detail_rms": 0.99929102665097,
                      "detail_weight": 1.1727176654827276,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05298827216029167,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.892003525466418,
                        1.4450986045554826,
                        13.027219058691726,
                        1.590466315750529
                      ],
                      "head_grad_cos": [
                        0.37354995654857315,
                        0.45334490283683804,
                        0.4037829765183091
                      ],
                      "loss_by_route": [
                        0.653579592704773,
                        0.6318104863166809,
                        0.6929160952568054,
                        0.8250141143798828
                      ],
                      "raw_loss_parts": [
                        [
                          1.2858418226242065,
                          1.162414312362671
                        ],
                        [
                          1.831251621246338,
                          1.3271328210830688
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013491770398104563,
                        0.015093991853063926,
                        0.014714030810864642,
                        0.015359076962340623
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer6": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.715882970228159,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994656032210937,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08950874954462051,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.7869970276601155,
                        1.5589353067168688,
                        8.518518738877543,
                        3.0665828362533247
                      ],
                      "head_grad_cos": [
                        0.38464289231806276,
                        0.37091289149107026,
                        0.4158033488940467
                      ],
                      "loss_by_route": [
                        1.4173641204833984,
                        1.4142913818359375,
                        1.3952703475952148,
                        1.4168742895126343
                      ],
                      "raw_loss_parts": [
                        [
                          2.8163137435913086,
                          2.827486038208008
                        ],
                        [
                          2.8163137435913086,
                          2.827486038208008
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009366680402308702,
                        0.01022684806957841,
                        0.010429294779896736,
                        0.010232540778815746
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.35498734780804,
                      "detail_logit_rms": 0.505851831874864,
                      "detail_rms": 0.9995018212946295,
                      "detail_weight": 0.5597089371372462,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06912893056869507,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.095424005574556,
                        1.9428547715497027,
                        9.428356315764676,
                        2.063895518265367
                      ],
                      "head_grad_cos": [
                        0.3068277848266794,
                        0.34307937829935714,
                        0.3486180554756308
                      ],
                      "loss_by_route": [
                        1.0468815565109253,
                        1.0985934734344482,
                        1.0317012071609497,
                        1.0793325901031494
                      ],
                      "raw_loss_parts": [
                        [
                          2.1705234050750732,
                          1.8499350547790527
                        ],
                        [
                          2.310762882232666,
                          2.181796073913574
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01096062851138413,
                        0.0134225869551301,
                        0.011475011939182878,
                        0.013323269900865853
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.597739293677237,
                      "detail_logit_rms": 0.857735817852278,
                      "detail_rms": 0.9992716789121966,
                      "detail_weight": 1.0797317328632514,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.060073256492614746,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.776186334197845,
                        2.1240601058364783,
                        11.891160337052023,
                        1.8070552278651968
                      ],
                      "head_grad_cos": [
                        0.3908265419666057,
                        0.40128436396222306,
                        0.3816029989983229
                      ],
                      "loss_by_route": [
                        0.8071798086166382,
                        0.7136898040771484,
                        0.8206254243850708,
                        0.8046863079071045
                      ],
                      "raw_loss_parts": [
                        [
                          1.6319493055343628,
                          1.4715216159820557
                        ],
                        [
                          1.734211802482605,
                          1.4546799659729004
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01490899795317091,
                        0.013530226307921112,
                        0.014861030666850183,
                        0.015103233734407695
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.256905330326143,
                      "detail_logit_rms": 0.9191502363833876,
                      "detail_rms": 0.9991758363100234,
                      "detail_weight": 1.1709045375903735,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05210354924201965,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.339010705336012,
                        1.3269242294365993,
                        13.950466044980487,
                        1.7153815164827222
                      ],
                      "head_grad_cos": [
                        0.5268793873694175,
                        0.44388198937837336,
                        0.556889578085129
                      ],
                      "loss_by_route": [
                        0.5915412902832031,
                        0.6691906452178955,
                        0.6414039134979248,
                        0.717788815498352
                      ],
                      "raw_loss_parts": [
                        [
                          1.0961956977844238,
                          1.1877951622009277
                        ],
                        [
                          1.63908851146698,
                          1.3167699575424194
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00917602761182934,
                        0.013989540981128812,
                        0.015290140498109395,
                        0.012307090713875368
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer7": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.96027496859587,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995048567811337,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08913790434598923,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.761577687197006,
                        1.7163171701278825,
                        8.802735036503297,
                        3.2342898891586844
                      ],
                      "head_grad_cos": [
                        0.42030133691347205,
                        0.4175403118072244,
                        0.4603743637317693
                      ],
                      "loss_by_route": [
                        1.4171160459518433,
                        1.4159975051879883,
                        1.4024529457092285,
                        1.4107062816619873
                      ],
                      "raw_loss_parts": [
                        [
                          2.8373491764068604,
                          2.8089232444763184
                        ],
                        [
                          2.8373491764068604,
                          2.8089232444763184
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009425548603758216,
                        0.010327470256015658,
                        0.010448679444380105,
                        0.01024960563518107
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.260481175174589,
                      "detail_logit_rms": 0.6001693669880405,
                      "detail_rms": 0.999539629057608,
                      "detail_weight": 0.5984069818351313,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0691685825586319,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.281010159731984,
                        2.9112385649516894,
                        12.289431696234198,
                        1.890544692047297
                      ],
                      "head_grad_cos": [
                        0.42300550499349143,
                        0.4701850827326734,
                        0.44724218300587826
                      ],
                      "loss_by_route": [
                        1.0183523893356323,
                        1.1153827905654907,
                        1.0811107158660889,
                        1.045698642730713
                      ],
                      "raw_loss_parts": [
                        [
                          2.318021297454834,
                          1.8408093452453613
                        ],
                        [
                          2.3150389194488525,
                          2.0472195148468018
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011123103089630604,
                        0.011510891374200583,
                        0.012317039305344224,
                        0.012503263191320002
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.717988558079073,
                      "detail_logit_rms": 0.8380807116596687,
                      "detail_rms": 0.9992724717486072,
                      "detail_weight": 1.0617917473481668,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05492604896426201,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        11.192806008082497,
                        2.1744073204107375,
                        12.141964552223802,
                        1.8264568001480852
                      ],
                      "head_grad_cos": [
                        0.3915369482295435,
                        0.43267938056803623,
                        0.44079064532587237
                      ],
                      "loss_by_route": [
                        0.7095649242401123,
                        0.7389297485351562,
                        0.8375371694564819,
                        0.8373203277587891
                      ],
                      "raw_loss_parts": [
                        [
                          1.7158219814300537,
                          1.3236496448516846
                        ],
                        [
                          1.7430042028427124,
                          1.4642285108566284
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013684466335689649,
                        0.010905758943408728,
                        0.01509570648704539,
                        0.015364329401904797
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.608519097090438,
                      "detail_logit_rms": 0.9172667521718041,
                      "detail_rms": 0.9992828662481167,
                      "detail_weight": 1.1333509640828787,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.055089447647333145,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.142255051916454,
                        1.3384621115455297,
                        12.950934153270271,
                        1.7208227000565597
                      ],
                      "head_grad_cos": [
                        0.5048971706877394,
                        0.5326545608504669,
                        0.5245628477348979
                      ],
                      "loss_by_route": [
                        0.7001286745071411,
                        0.7600831985473633,
                        0.7573939561843872,
                        0.6575965881347656
                      ],
                      "raw_loss_parts": [
                        [
                          1.2551095485687256,
                          1.2825525999069214
                        ],
                        [
                          1.7349194288253784,
                          1.477823257446289
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01395752839744091,
                        0.015318646153900772,
                        0.014537325714627514,
                        0.012473801034502685
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer8": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.873242401222131,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995160619432426,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08937693387269974,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.400602550374988,
                        1.6504051216390354,
                        8.804059149735668,
                        3.337029680545925
                      ],
                      "head_grad_cos": [
                        0.43617081839792876,
                        0.4395710064552846,
                        0.469022740448662
                      ],
                      "loss_by_route": [
                        1.4134697914123535,
                        1.409079670906067,
                        1.4057090282440186,
                        1.4118540287017822
                      ],
                      "raw_loss_parts": [
                        [
                          2.8187472820281982,
                          2.8213651180267334
                        ],
                        [
                          2.8187472820281982,
                          2.8213651180267334
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009480791632086039,
                        0.009943532873876393,
                        0.009831033181399107,
                        0.010427883826196194
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.746234156897656,
                      "detail_logit_rms": 0.5682338560295831,
                      "detail_rms": 0.9995884350470996,
                      "detail_weight": 0.5962296268608884,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06955854594707489,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.714232040098448,
                        2.5915385878718764,
                        10.127196611188909,
                        2.1793707235647566
                      ],
                      "head_grad_cos": [
                        0.4349756630013485,
                        0.371233256135828,
                        0.4577642754668926
                      ],
                      "loss_by_route": [
                        1.0987849235534668,
                        1.1538453102111816,
                        1.1141406297683716,
                        1.1343679428100586
                      ],
                      "raw_loss_parts": [
                        [
                          2.497710943222046,
                          1.8479573726654053
                        ],
                        [
                          2.4813790321350098,
                          2.1752307415008545
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013318209850694984,
                        0.014959987514885142,
                        0.012970669427886605,
                        0.015214317565551028
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.056548639466086,
                      "detail_logit_rms": 0.8948944947869236,
                      "detail_rms": 0.9993902282795687,
                      "detail_weight": 1.0664140331154477,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04966047778725624,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.303387570435081,
                        1.364200009904544,
                        8.832694967220261,
                        1.2185296046335279
                      ],
                      "head_grad_cos": [
                        0.2965831554008786,
                        0.36384310728250624,
                        0.2602803307682461
                      ],
                      "loss_by_route": [
                        0.6640567779541016,
                        0.695972204208374,
                        0.7154563665390015,
                        0.6455762982368469
                      ],
                      "raw_loss_parts": [
                        [
                          1.4581537246704102,
                          1.0228127241134644
                        ],
                        [
                          1.6561017036437988,
                          1.3050551414489746
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014165318738378119,
                        0.015000153332948685,
                        0.01469058240763843,
                        0.012788477819412947
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.839247686637045,
                      "detail_logit_rms": 0.9689496425129553,
                      "detail_rms": 0.9992450552704383,
                      "detail_weight": 1.1217145211552502,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04522331431508064,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.4506695690186,
                        1.2833744013000241,
                        15.366068275845468,
                        1.4063879585183863
                      ],
                      "head_grad_cos": [
                        0.5579501389599757,
                        0.5204825958647494,
                        0.5056665600616288
                      ],
                      "loss_by_route": [
                        0.5607573986053467,
                        0.6466431617736816,
                        0.6781944036483765,
                        0.5948024988174438
                      ],
                      "raw_loss_parts": [
                        [
                          1.0243240594863892,
                          0.8559436798095703
                        ],
                        [
                          1.5135397911071777,
                          1.56698739528656
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012340343557298183,
                        0.013978485018014908,
                        0.015155319822952151,
                        0.01142653333954513
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 8.700153233326429,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995693887103632,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08958547562360764,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.499921131253068,
                        1.65460281811162,
                        10.724096812953773,
                        3.0219228684851123
                      ],
                      "head_grad_cos": [
                        0.4191726025763626,
                        0.42226993174779537,
                        0.441700442710783
                      ],
                      "loss_by_route": [
                        1.4154365062713623,
                        1.386972427368164,
                        1.4182049036026,
                        1.391986608505249
                      ],
                      "raw_loss_parts": [
                        [
                          2.7844996452331543,
                          2.8281006813049316
                        ],
                        [
                          2.7844996452331543,
                          2.8281006813049316
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009616712108254433,
                        0.010542616015300155,
                        0.009954223409295082,
                        0.009643624071031809
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.470976979929935,
                      "detail_logit_rms": 0.6322410680667817,
                      "detail_rms": 0.9995799268666877,
                      "detail_weight": 0.6326043210774737,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.073152557015419,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.201497883382289,
                        1.9870278600415372,
                        19.834322516267765,
                        2.442627555328248
                      ],
                      "head_grad_cos": [
                        0.38952091304633585,
                        0.3958131568901746,
                        0.42379784635992523
                      ],
                      "loss_by_route": [
                        1.1472052335739136,
                        1.1199440956115723,
                        1.0976394414901733,
                        1.111541986465454
                      ],
                      "raw_loss_parts": [
                        [
                          2.3943634033203125,
                          2.0420525074005127
                        ],
                        [
                          2.4741930961608887,
                          2.3308322429656982
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012592248618602753,
                        0.011085394769906998,
                        0.012099782470613718,
                        0.012545936740934849
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.677455582274495,
                      "detail_logit_rms": 1.1390950318488346,
                      "detail_rms": 0.9993694344956285,
                      "detail_weight": 1.1979669848381322,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04637879878282547,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.199155962959528,
                        1.5160042179079551,
                        8.823142814945847,
                        1.2594386268008284
                      ],
                      "head_grad_cos": [
                        0.17471856632587374,
                        0.2227767699287681,
                        0.2981720983250198
                      ],
                      "loss_by_route": [
                        0.7671506404876709,
                        0.7334160804748535,
                        0.5585595369338989,
                        0.6106146574020386
                      ],
                      "raw_loss_parts": [
                        [
                          1.6702848672866821,
                          0.9120205044746399
                        ],
                        [
                          1.8451560735702515,
                          1.4559646844863892
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012993495911359787,
                        0.014767337590456009,
                        0.013542209315346554,
                        0.01281389148789458
                      ],
                      "route_gradient_error": 1.988837539101951e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.214790854002147,
                      "detail_logit_rms": 1.1339488200530046,
                      "detail_rms": 0.9992419788239914,
                      "detail_weight": 1.3470661724505206,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.038514964282512665,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.404262559092935,
                        1.543861452759507,
                        13.078963645333522,
                        0.879601394860693
                      ],
                      "head_grad_cos": [
                        0.17390745373951577,
                        0.11118312264766515,
                        0.331256173917844
                      ],
                      "loss_by_route": [
                        0.6759567260742188,
                        0.5415536165237427,
                        0.7472916841506958,
                        0.66363924741745
                      ],
                      "raw_loss_parts": [
                        [
                          1.8065963983535767,
                          0.6825848817825317
                        ],
                        [
                          2.085116386413574,
                          1.312103509902954
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015353588736616075,
                        0.015195287647657096,
                        0.015591775299981236,
                        0.015522934394539334
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 8.679153319908831,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995980119172385,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08962290734052658,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.4925105668173,
                        1.6742883213150455,
                        10.876366111765602,
                        3.08248602307394
                      ],
                      "head_grad_cos": [
                        0.428381207288089,
                        0.42582427190591965,
                        0.45557331700435216
                      ],
                      "loss_by_route": [
                        1.4124724864959717,
                        1.3801605701446533,
                        1.4163849353790283,
                        1.3947968482971191
                      ],
                      "raw_loss_parts": [
                        [
                          2.7728679180145264,
                          2.830946922302246
                        ],
                        [
                          2.7728679180145264,
                          2.830946922302246
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009614423383027315,
                        0.01050666393712163,
                        0.009919836884364486,
                        0.009604361839592457
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.019666067305312,
                      "detail_logit_rms": 0.6431890871249594,
                      "detail_rms": 0.9996523481311668,
                      "detail_weight": 0.6147292257684848,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07063845545053482,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.851562082172562,
                        2.5339470089208285,
                        27.610347489672908,
                        2.423560281999187
                      ],
                      "head_grad_cos": [
                        0.38422430621982795,
                        0.4272123127314629,
                        0.4359963722288066
                      ],
                      "loss_by_route": [
                        1.057652473449707,
                        1.0939713716506958,
                        1.0761661529541016,
                        1.119102954864502
                      ],
                      "raw_loss_parts": [
                        [
                          2.4144325256347656,
                          1.9260566234588623
                        ],
                        [
                          2.4272401332855225,
                          2.3468637466430664
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013480727793648839,
                        0.012755827512592077,
                        0.012543444754555821,
                        0.01286351215094328
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.556159092632799,
                      "detail_logit_rms": 1.0436936296993478,
                      "detail_rms": 0.9992878374388503,
                      "detail_weight": 1.1382399125735703,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04404139518737793,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.611320862348806,
                        1.3022663798184855,
                        9.804421985959829,
                        1.1511543531703679
                      ],
                      "head_grad_cos": [
                        0.13035111783647346,
                        0.07933118424993055,
                        0.18164864104373463
                      ],
                      "loss_by_route": [
                        0.6172685623168945,
                        0.5985034704208374,
                        0.4994755983352661,
                        0.5796817541122437
                      ],
                      "raw_loss_parts": [
                        [
                          1.3384606838226318,
                          0.8496447801589966
                        ],
                        [
                          1.5521085262298584,
                          1.3232121467590332
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013327436987310648,
                        0.01485949382185936,
                        0.012898057233542204,
                        0.01412486145272851
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.9967747161719687,
                      "detail_logit_rms": 1.0833778763718587,
                      "detail_rms": 0.9992314930974264,
                      "detail_weight": 1.285257453741433,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03911714628338814,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.195384903316974,
                        1.6983841857567727,
                        9.058351738798327,
                        0.7815417023161237
                      ],
                      "head_grad_cos": [
                        0.4570180427722805,
                        0.2864429822209413,
                        0.41426650335818355
                      ],
                      "loss_by_route": [
                        0.6111363768577576,
                        0.5537786483764648,
                        0.623233437538147,
                        0.6206473112106323
                      ],
                      "raw_loss_parts": [
                        [
                          1.5801377296447754,
                          0.652567982673645
                        ],
                        [
                          1.9323177337646484,
                          1.0979911088943481
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015380972254718017,
                        0.011228827759623528,
                        0.014026594115421176,
                        0.015475964755751193
                      ],
                      "route_gradient_error": 1.8917489796876907e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 8.950794639444007,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996045546119134,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08970877528190613,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.156608466944705,
                        1.685353954287381,
                        10.193297237602952,
                        3.0173597809083517
                      ],
                      "head_grad_cos": [
                        0.42805813526536074,
                        0.4161869393019314,
                        0.450329335970884
                      ],
                      "loss_by_route": [
                        1.4162343740463257,
                        1.3816807270050049,
                        1.4183778762817383,
                        1.3925981521606445
                      ],
                      "raw_loss_parts": [
                        [
                          2.773362398147583,
                          2.835528612136841
                        ],
                        [
                          2.773362398147583,
                          2.835528612136841
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009641074808314443,
                        0.010539619950577617,
                        0.009968492668122053,
                        0.009614820592105389
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.827501526682008,
                      "detail_logit_rms": 0.5747005044083644,
                      "detail_rms": 0.9996898381662187,
                      "detail_weight": 0.5948387710859052,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0781717523932457,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.550511211362743,
                        2.5876571285686247,
                        21.5358915290552,
                        2.6005995266456092
                      ],
                      "head_grad_cos": [
                        0.41337961928873435,
                        0.4261357323170844,
                        0.4126715505519116
                      ],
                      "loss_by_route": [
                        1.1942245960235596,
                        1.167482852935791,
                        1.186946153640747,
                        1.2477736473083496
                      ],
                      "raw_loss_parts": [
                        [
                          2.4184513092041016,
                          2.3299155235290527
                        ],
                        [
                          2.5145719051361084,
                          2.6102192401885986
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011085416190326214,
                        0.011490213219076395,
                        0.011932734632864594,
                        0.01248124591074884
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.628946885571319,
                      "detail_logit_rms": 1.0652144982918512,
                      "detail_rms": 0.9993700618615504,
                      "detail_weight": 1.131806711842491,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0465104840695858,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.723848060556607,
                        1.5482055263266414,
                        9.94954153055803,
                        1.1712789969659656
                      ],
                      "head_grad_cos": [
                        0.3225234233785473,
                        0.2719103890320767,
                        0.32210735633113063
                      ],
                      "loss_by_route": [
                        0.7054479718208313,
                        0.6066141128540039,
                        0.533706545829773,
                        0.6107063889503479
                      ],
                      "raw_loss_parts": [
                        [
                          1.405959129333496,
                          0.9476134181022644
                        ],
                        [
                          1.6117641925811768,
                          1.5309820175170898
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012419821228832006,
                        0.01258489559404552,
                        0.010876642540097237,
                        0.015391955501399934
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.0180633230871665,
                      "detail_logit_rms": 1.1432704549149764,
                      "detail_rms": 0.9992544583965229,
                      "detail_weight": 1.2832038583154552,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.040352270007133484,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.47845145366581,
                        1.1454884325953647,
                        11.425949326048915,
                        0.9958020799357356
                      ],
                      "head_grad_cos": [
                        0.24187248063421157,
                        0.15274903026290187,
                        0.20270585924172274
                      ],
                      "loss_by_route": [
                        0.6705774068832397,
                        0.5085698962211609,
                        0.6190637350082397,
                        0.39550262689590454
                      ],
                      "raw_loss_parts": [
                        [
                          1.242746353149414,
                          0.7224212288856506
                        ],
                        [
                          1.699838399887085,
                          1.3877077102661133
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01344830822199583,
                        0.012125478799134726,
                        0.015308861495213932,
                        0.010756019968539476
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.58955078900722,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995760620877028,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08898817747831345,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.808723815917811,
                        1.6822205880967054,
                        9.399483176952529,
                        3.052953384325614
                      ],
                      "head_grad_cos": [
                        0.4167095072577303,
                        0.4430137666999987,
                        0.4507782553102931
                      ],
                      "loss_by_route": [
                        1.4020705223083496,
                        1.379902720451355,
                        1.4042481184005737,
                        1.3832776546478271
                      ],
                      "raw_loss_parts": [
                        [
                          2.7693119049072266,
                          2.800187349319458
                        ],
                        [
                          2.7693119049072266,
                          2.800187349319458
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009529069066047668,
                        0.01040669740177691,
                        0.009818435180932283,
                        0.00952993519604206
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.448057245208728,
                      "detail_logit_rms": 0.5528014302231727,
                      "detail_rms": 0.9996150050719453,
                      "detail_weight": 0.6051175590497399,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.075661800801754,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.608514806960853,
                        2.5944528631293675,
                        15.178357129987004,
                        2.537643855850271
                      ],
                      "head_grad_cos": [
                        0.4028755758367099,
                        0.384368474319339,
                        0.4196226871302346
                      ],
                      "loss_by_route": [
                        1.1651681661605835,
                        1.0830061435699463,
                        1.1488585472106934,
                        1.1829442977905273
                      ],
                      "raw_loss_parts": [
                        [
                          2.378237009048462,
                          2.174483299255371
                        ],
                        [
                          2.4327502250671387,
                          2.544698715209961
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011055070906877518,
                        0.011949301697313786,
                        0.012381379958242178,
                        0.012763520702719688
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.488116884289574,
                      "detail_logit_rms": 1.0936989341991175,
                      "detail_rms": 0.9993004119419407,
                      "detail_weight": 1.161200557080684,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04631838575005531,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.757246937691585,
                        1.4959633483990908,
                        12.229728988244137,
                        1.2000617018188497
                      ],
                      "head_grad_cos": [
                        0.1856968711430011,
                        0.3055429070419398,
                        0.30393976851778315
                      ],
                      "loss_by_route": [
                        0.5984642505645752,
                        0.555514931678772,
                        0.5843946933746338,
                        0.5407707095146179
                      ],
                      "raw_loss_parts": [
                        [
                          1.1329156160354614,
                          0.9493886828422546
                        ],
                        [
                          1.5265963077545166,
                          1.340929627418518
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.00974550429964438,
                        0.011976375011727214,
                        0.0125104369572,
                        0.013257108083053026
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.9362930651855987,
                      "detail_logit_rms": 1.080134529279882,
                      "detail_rms": 0.9992638662954108,
                      "detail_weight": 1.307182378422378,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03698067367076874,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.378416194883426,
                        1.1693980363529268,
                        9.19713274801788,
                        0.8579654731103465
                      ],
                      "head_grad_cos": [
                        0.3933132530981869,
                        0.002995274432719866,
                        0.09361376092582127
                      ],
                      "loss_by_route": [
                        0.6304278373718262,
                        0.5503721833229065,
                        0.5029825568199158,
                        0.6326919198036194
                      ],
                      "raw_loss_parts": [
                        [
                          1.6155345439910889,
                          0.6110879778862
                        ],
                        [
                          1.7952384948730469,
                          1.2871639728546143
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015012445393949747,
                        0.01383831212297082,
                        0.015112185705220327,
                        0.015218802262097597
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.69260888688967,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995589219776911,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08841973543167114,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.314274284641524,
                        1.789995302468411,
                        11.84219276265536,
                        3.0431136044475044
                      ],
                      "head_grad_cos": [
                        0.43391643835900584,
                        0.4433089685000975,
                        0.461986512331932
                      ],
                      "loss_by_route": [
                        1.3979742527008057,
                        1.381687879562378,
                        1.394885540008545,
                        1.3872019052505493
                      ],
                      "raw_loss_parts": [
                        [
                          2.7879085540771484,
                          2.7738406658172607
                        ],
                        [
                          2.7879085540771484,
                          2.7738406658172607
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009514621226117015,
                        0.010391549440100789,
                        0.009784922935068607,
                        0.009917167946696281
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.429861384686706,
                      "detail_logit_rms": 0.48963147946693497,
                      "detail_rms": 0.999630364113002,
                      "detail_weight": 0.6046465683595155,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07640726119279861,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        4.844321701127067,
                        2.3698061309967327,
                        10.995882710844592,
                        2.325169888588485
                      ],
                      "head_grad_cos": [
                        0.34002734158646886,
                        0.3452745332037408,
                        0.3830204951327223
                      ],
                      "loss_by_route": [
                        1.0747425556182861,
                        1.1127185821533203,
                        1.184672474861145,
                        1.1830499172210693
                      ],
                      "raw_loss_parts": [
                        [
                          2.2606983184814453,
                          2.241466760635376
                        ],
                        [
                          2.3667349815368652,
                          2.5239906311035156
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011608480475842953,
                        0.01105200033634901,
                        0.01210458343848586,
                        0.012534983223304152
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.724634382381912,
                      "detail_logit_rms": 1.0474739061053755,
                      "detail_rms": 0.9991984227128387,
                      "detail_weight": 1.1739381320241653,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.048099443316459656,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.75500543993844,
                        1.3083074969759005,
                        10.277625178971206,
                        0.9783733105072072
                      ],
                      "head_grad_cos": [
                        0.17703466482938024,
                        0.23425863289667462,
                        0.16967047116713013
                      ],
                      "loss_by_route": [
                        0.5076135396957397,
                        0.642911970615387,
                        0.4699757397174835,
                        0.5779359340667725
                      ],
                      "raw_loss_parts": [
                        [
                          1.1171497106552124,
                          0.9490572214126587
                        ],
                        [
                          1.3816101551055908,
                          1.4660284519195557
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013341509271413088,
                        0.014771023765206337,
                        0.0106166010373272,
                        0.012275983346626163
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.379796833451062,
                      "detail_logit_rms": 1.0607582323167752,
                      "detail_rms": 0.9991312399660542,
                      "detail_weight": 1.31061401177571,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.051762230694293976,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.18213738677207,
                        1.283345150357904,
                        12.176472969197645,
                        1.1461884157328333
                      ],
                      "head_grad_cos": [
                        0.2759984623466063,
                        0.08544474572927677,
                        0.26249321045000684
                      ],
                      "loss_by_route": [
                        0.7099848985671997,
                        0.5786590576171875,
                        0.5603782534599304,
                        0.6905532479286194
                      ],
                      "raw_loss_parts": [
                        [
                          1.429404377937317,
                          1.0752019882202148
                        ],
                        [
                          1.499342679977417,
                          1.619126796722412
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014789781799663615,
                        0.012984014058019966,
                        0.012931380770169199,
                        0.015541609143838286
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.646612872134604,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995772151129058,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08749599009752274,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.679523117343693,
                        1.8286883200340163,
                        10.479970661115756,
                        2.914818512149959
                      ],
                      "head_grad_cos": [
                        0.4292441258214541,
                        0.4313932396193926,
                        0.451140158761926
                      ],
                      "loss_by_route": [
                        1.3849513530731201,
                        1.379781723022461,
                        1.3920875787734985,
                        1.3714544773101807
                      ],
                      "raw_loss_parts": [
                        [
                          2.7996912002563477,
                          2.728583812713623
                        ],
                        [
                          2.7996912002563477,
                          2.728583812713623
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009633555542677641,
                        0.010563414078205824,
                        0.009976795176044106,
                        0.010028496384620667
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.189873898800627,
                      "detail_logit_rms": 0.5281579551177418,
                      "detail_rms": 0.9997032497234791,
                      "detail_weight": 0.5830837492220586,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07040420174598694,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.404956121511223,
                        3.055545172379264,
                        9.187827252893596,
                        2.1377666863751905
                      ],
                      "head_grad_cos": [
                        0.4096063406928776,
                        0.48445435008891147,
                        0.46087984591735404
                      ],
                      "loss_by_route": [
                        1.0681970119476318,
                        1.0444297790527344,
                        1.1151244640350342,
                        1.109607219696045
                      ],
                      "raw_loss_parts": [
                        [
                          2.293713092803955,
                          1.9394981861114502
                        ],
                        [
                          2.5020077228546143,
                          2.422515392303467
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011286566383205354,
                        0.011996961082331836,
                        0.013221565634012222,
                        0.012024471070617437
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.701821870979328,
                      "detail_logit_rms": 1.085967508720628,
                      "detail_rms": 0.9992467302043362,
                      "detail_weight": 1.166186901402602,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0471763089299202,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.202844555637224,
                        1.5877437262889564,
                        11.134896044133127,
                        1.004814351389575
                      ],
                      "head_grad_cos": [
                        0.33502559346569355,
                        0.328772637986837,
                        0.3133934984885075
                      ],
                      "loss_by_route": [
                        0.6457154750823975,
                        0.573957085609436,
                        0.5069283246994019,
                        0.5614814758300781
                      ],
                      "raw_loss_parts": [
                        [
                          1.217064619064331,
                          0.9119269847869873
                        ],
                        [
                          1.5352461338043213,
                          1.2493499517440796
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014511917252093554,
                        0.014164557680487633,
                        0.014184555038809776,
                        0.012365694856271148
                      ],
                      "route_gradient_error": 2.3283064365386963e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.271070416821984,
                      "detail_logit_rms": 1.1790827671111852,
                      "detail_rms": 0.9991939504415897,
                      "detail_weight": 1.3059507727977244,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04353576526045799,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.452876718879212,
                        1.003666030080908,
                        10.669515255276881,
                        1.0244174777700787
                      ],
                      "head_grad_cos": [
                        0.21885746072105905,
                        0.1843965920137687,
                        0.3700081277178942
                      ],
                      "loss_by_route": [
                        0.6164435148239136,
                        0.4634253680706024,
                        0.5750406980514526,
                        0.47955453395843506
                      ],
                      "raw_loss_parts": [
                        [
                          1.2797937393188477,
                          0.8128505945205688
                        ],
                        [
                          1.3634333610534668,
                          1.5637469291687012
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013417362861218862,
                        0.013910966234050193,
                        0.015169098492540556,
                        0.011350350920110941
                      ],
                      "route_gradient_error": 1.9063008949160576e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer6": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.623656727436895,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995764805870072,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08735670894384384,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.271925183263405,
                        1.8260011918490122,
                        9.693506258923291,
                        2.8474921674639884
                      ],
                      "head_grad_cos": [
                        0.4098162815064746,
                        0.4137666570310635,
                        0.43867808009475584
                      ],
                      "loss_by_route": [
                        1.3739665746688843,
                        1.3836380243301392,
                        1.3896753787994385,
                        1.366918683052063
                      ],
                      "raw_loss_parts": [
                        [
                          2.7921054363250732,
                          2.722093105316162
                        ],
                        [
                          2.7921054363250732,
                          2.722093105316162
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009565477026626468,
                        0.010502278804779053,
                        0.009892011759802699,
                        0.009985605720430613
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.305419176046215,
                      "detail_logit_rms": 0.5225500465950855,
                      "detail_rms": 0.9995516625588556,
                      "detail_weight": 0.5909443624079005,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07302893698215485,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        4.741595559641381,
                        2.6752783803429327,
                        12.390362962684955,
                        2.1696548109912395
                      ],
                      "head_grad_cos": [
                        0.3574921008596748,
                        0.3798962877911227,
                        0.38781662106583925
                      ],
                      "loss_by_route": [
                        1.0988411903381348,
                        1.0794309377670288,
                        1.1515851020812988,
                        1.1001569032669067
                      ],
                      "raw_loss_parts": [
                        [
                          2.2697243690490723,
                          2.0461387634277344
                        ],
                        [
                          2.4980263710021973,
                          2.470587968826294
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012598797678947449,
                        0.011679291725158691,
                        0.012909686425700784,
                        0.011287531815469265
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.811815365910891,
                      "detail_logit_rms": 1.058718300137135,
                      "detail_rms": 0.9992059639373904,
                      "detail_weight": 1.134664922813526,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.050230108201503754,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.078664009404489,
                        1.4123020738891048,
                        9.407197906138808,
                        1.2730941254484844
                      ],
                      "head_grad_cos": [
                        0.14881433975644717,
                        0.24102394967279805,
                        0.2219566150836474
                      ],
                      "loss_by_route": [
                        0.6343702077865601,
                        0.5106250643730164,
                        0.5820701122283936,
                        0.5432416200637817
                      ],
                      "raw_loss_parts": [
                        [
                          1.0955991744995117,
                          1.0144200325012207
                        ],
                        [
                          1.4161750078201294,
                          1.470188856124878
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012356779538094997,
                        0.013135449029505253,
                        0.01198367215692997,
                        0.012152218376286328
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.562984783542543,
                      "detail_logit_rms": 1.0261008201845996,
                      "detail_rms": 0.9990935409309799,
                      "detail_weight": 1.2824724045031435,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04853742942214012,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.54737055072344,
                        1.1659699177691059,
                        12.79146914156255,
                        1.2582913721866682
                      ],
                      "head_grad_cos": [
                        0.41356909690852395,
                        0.31995261337085196,
                        0.4741395696039345
                      ],
                      "loss_by_route": [
                        0.7374612092971802,
                        0.5064364671707153,
                        0.6916669607162476,
                        0.553246021270752
                      ],
                      "raw_loss_parts": [
                        [
                          1.396881341934204,
                          1.033456563949585
                        ],
                        [
                          1.513826608657837,
                          1.6126717329025269
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012493440764956176,
                        0.012691650539636612,
                        0.015286304280380136,
                        0.012392167700454593
                      ],
                      "route_gradient_error": 2.0081643015146255e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer7": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.451057927060553,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996012133231683,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08835472911596298,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.954628758881048,
                        1.853977662033095,
                        8.479639759234775,
                        2.763839567233676
                      ],
                      "head_grad_cos": [
                        0.38623644557768716,
                        0.391727264763035,
                        0.39934686660900415
                      ],
                      "loss_by_route": [
                        1.386742353439331,
                        1.3943774700164795,
                        1.391850471496582,
                        1.3919153213500977
                      ],
                      "raw_loss_parts": [
                        [
                          2.797278881072998,
                          2.7676072120666504
                        ],
                        [
                          2.797278881072998,
                          2.7676072120666504
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009207326918840408,
                        0.010618315543979406,
                        0.009861475322395563,
                        0.010060480795800686
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 7.602033652030322,
                      "detail_logit_rms": 0.5551557268987878,
                      "detail_rms": 0.9996099342492804,
                      "detail_weight": 0.6212916413820605,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0665614902973175,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.1998135918912505,
                        2.2980286366923752,
                        10.722769910138377,
                        2.637748649139508
                      ],
                      "head_grad_cos": [
                        0.4077210755588472,
                        0.40688064652788514,
                        0.44492885989047565
                      ],
                      "loss_by_route": [
                        1.0055668354034424,
                        1.0146371126174927,
                        1.0219398736953735,
                        1.0209981203079224
                      ],
                      "raw_loss_parts": [
                        [
                          2.0997347831726074,
                          1.7770034074783325
                        ],
                        [
                          2.4725427627563477,
                          2.489388942718506
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013052474125288427,
                        0.013879154110327363,
                        0.011748682241886854,
                        0.011528697796165943
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.4110855983494925,
                      "detail_logit_rms": 1.1446070323475779,
                      "detail_rms": 0.999242825221349,
                      "detail_weight": 1.1475199678737564,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.051144152879714966,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.584579205955926,
                        1.4749257205245943,
                        10.277215801142031,
                        1.4617954899641747
                      ],
                      "head_grad_cos": [
                        0.26288315343041024,
                        0.2103137509172519,
                        0.28644248013078855
                      ],
                      "loss_by_route": [
                        0.5771018266677856,
                        0.5704473257064819,
                        0.6363691687583923,
                        0.778943657875061
                      ],
                      "raw_loss_parts": [
                        [
                          1.2628926038742065,
                          1.1484990119934082
                        ],
                        [
                          1.5658334493637085,
                          1.9683377742767334
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011158071458339691,
                        0.013743095099925995,
                        0.014870447106659412,
                        0.014837043225838897
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.499909102298098,
                      "detail_logit_rms": 1.1588852228198545,
                      "detail_rms": 0.9991671726713849,
                      "detail_weight": 1.2826237609838367,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04831456020474434,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.557652295433889,
                        0.8643947606651613,
                        12.937793388960513,
                        1.260595612063316
                      ],
                      "head_grad_cos": [
                        0.37303468830411013,
                        0.397972768185879,
                        0.3873302040554021
                      ],
                      "loss_by_route": [
                        0.5559706687927246,
                        0.6024743318557739,
                        0.4977307915687561,
                        0.6090540289878845
                      ],
                      "raw_loss_parts": [
                        [
                          1.1926214694976807,
                          0.9699332118034363
                        ],
                        [
                          1.3979718685150146,
                          1.8232598304748535
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014078422915190458,
                        0.013897008553612977,
                        0.013447600416839123,
                        0.011310168425552547
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed14-outer8": [
                    {
                      "affine_l2": [],
                      "detail_grad": 8.977298868453046,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995951095696977,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08867983520030975,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.055245700153526,
                        1.8536326922849056,
                        8.167594264034955,
                        2.8290667540733803
                      ],
                      "head_grad_cos": [
                        0.39223071801557186,
                        0.40151332826903885,
                        0.3964268222501982
                      ],
                      "loss_by_route": [
                        1.4045432806015015,
                        1.387183666229248,
                        1.3711514472961426,
                        1.4005290269851685
                      ],
                      "raw_loss_parts": [
                        [
                          2.7788660526275635,
                          2.784541606903076
                        ],
                        [
                          2.7788660526275635,
                          2.784541606903076
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009424029383808374,
                        0.010204439051449299,
                        0.009888314874842763,
                        0.010150664020329714
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 7.4896341877328645,
                      "detail_logit_rms": 0.624266405989523,
                      "detail_rms": 0.9996559530231106,
                      "detail_weight": 0.6266154937018179,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06453408300876617,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.57316150049987,
                        3.404932037452597,
                        16.255838216131423,
                        2.516816890462356
                      ],
                      "head_grad_cos": [
                        0.6133305516449541,
                        0.6405157399864936,
                        0.60933145361467
                      ],
                      "loss_by_route": [
                        0.9458343386650085,
                        0.9436957836151123,
                        0.9832024574279785,
                        0.9529317617416382
                      ],
                      "raw_loss_parts": [
                        [
                          2.017941951751709,
                          1.6520004272460938
                        ],
                        [
                          2.329385757446289,
                          2.2865641117095947
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012159444682765752,
                        0.013633052818477154,
                        0.011984308017417789,
                        0.011612073634751141
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.974224186203554,
                      "detail_logit_rms": 1.0994712284962922,
                      "detail_rms": 0.9991589759224577,
                      "detail_weight": 1.121345537547268,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.047348324209451675,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.980613048969985,
                        1.3376839257438602,
                        11.024695919999989,
                        1.1276088898466679
                      ],
                      "head_grad_cos": [
                        0.2551494341973684,
                        0.2722848176126034,
                        0.28054351478092365
                      ],
                      "loss_by_route": [
                        0.5567112565040588,
                        0.4905705451965332,
                        0.7083721160888672,
                        0.6246877908706665
                      ],
                      "raw_loss_parts": [
                        [
                          1.3388121128082275,
                          0.9147868752479553
                        ],
                        [
                          1.5922975540161133,
                          1.8234163522720337
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014843607088550925,
                        0.014217507559806108,
                        0.015121012460440397,
                        0.013589132577180862
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.373361298771335,
                      "detail_logit_rms": 1.137951140811868,
                      "detail_rms": 0.9990764949101475,
                      "detail_weight": 1.250546829818196,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04041215404868126,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.12450383474472,
                        1.0322742014880621,
                        11.18470967768472,
                        0.9121685367483778
                      ],
                      "head_grad_cos": [
                        0.3313317494346835,
                        0.3968848027473037,
                        0.2943596847812035
                      ],
                      "loss_by_route": [
                        0.5401284694671631,
                        0.5700657367706299,
                        0.4654034674167633,
                        0.53485107421875
                      ],
                      "raw_loss_parts": [
                        [
                          1.2052106857299805,
                          0.7569398880004883
                        ],
                        [
                          1.5018072128295898,
                          1.3484829664230347
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012993052136152983,
                        0.014811299042776227,
                        0.012094639241695404,
                        0.01249353215098381
                      ],
                      "route_gradient_error": 1.949956640601158e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.439732147128229,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994897622810858,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09010899066925049,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.400940676531036,
                        1.7506894647691247,
                        8.866310944355593,
                        3.924842270841425
                      ],
                      "head_grad_cos": [
                        0.5318286474976999,
                        0.5398220941644418,
                        0.5541150391195873
                      ],
                      "loss_by_route": [
                        1.4212350845336914,
                        1.428375244140625,
                        1.394073247909546,
                        1.4160065650939941
                      ],
                      "raw_loss_parts": [
                        [
                          2.8041224479675293,
                          2.855567693710327
                        ],
                        [
                          2.8041224479675293,
                          2.855567693710327
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009737882995977998,
                        0.010332293109968305,
                        0.010453231865540147,
                        0.010029774159193039
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.996237590872505,
                      "detail_logit_rms": 0.7076257582803079,
                      "detail_rms": 0.9995696402566515,
                      "detail_weight": 0.6329584415195812,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.059961963444948196,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.791061625006385,
                        1.9277029664797245,
                        13.635691419922022,
                        2.3225834407173207
                      ],
                      "head_grad_cos": [
                        0.4594373092348554,
                        0.5258786402302346,
                        0.4470438443079885
                      ],
                      "loss_by_route": [
                        0.9175340533256531,
                        0.9672455191612244,
                        0.9118360280990601,
                        0.981776237487793
                      ],
                      "raw_loss_parts": [
                        [
                          2.2649855613708496,
                          1.476340413093567
                        ],
                        [
                          2.3391172885894775,
                          2.1597707271575928
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011926332022994757,
                        0.013388168066740036,
                        0.012846251018345356,
                        0.01246553985401988
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.465082400372942,
                      "detail_logit_rms": 1.1705280663274293,
                      "detail_rms": 0.9992009251205816,
                      "detail_weight": 1.197242218354593,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.052899789065122604,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.065385378092447,
                        2.173528539586602,
                        12.71181708084792,
                        1.74973869557582
                      ],
                      "head_grad_cos": [
                        0.14113297404251368,
                        0.20465699073607035,
                        0.16179884967292552
                      ],
                      "loss_by_route": [
                        0.754887580871582,
                        0.8242655992507935,
                        0.8430544137954712,
                        0.695117712020874
                      ],
                      "raw_loss_parts": [
                        [
                          1.8761248588562012,
                          1.1522482633590698
                        ],
                        [
                          2.0540294647216797,
                          1.4850425720214844
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014115986766171318,
                        0.013600685459095985,
                        0.013572223164374009,
                        0.015214616468178122
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.8505644240462997,
                      "detail_logit_rms": 1.2695535186525957,
                      "detail_rms": 0.9991738638135477,
                      "detail_weight": 1.3499192363491768,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03962121158838272,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.648820096066425,
                        1.0906058878731926,
                        9.979228218143575,
                        1.2979555171913895
                      ],
                      "head_grad_cos": [
                        0.3412820361864206,
                        0.3594973321675178,
                        0.46674373281032316
                      ],
                      "loss_by_route": [
                        0.5120947360992432,
                        0.5023173689842224,
                        0.5145910382270813,
                        0.4775445759296417
                      ],
                      "raw_loss_parts": [
                        [
                          1.1682569980621338,
                          0.6369534730911255
                        ],
                        [
                          1.5709314346313477,
                          1.2174967527389526
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010519515257328749,
                        0.01396426372230053,
                        0.013197256252169609,
                        0.012940108077600598
                      ],
                      "route_gradient_error": 1.9208528101444244e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.155821661557733,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995160742596659,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09043020009994507,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.693262897259096,
                        1.6799927083444064,
                        8.415344868108368,
                        3.7291728480247976
                      ],
                      "head_grad_cos": [
                        0.5023069012068515,
                        0.49554206952760943,
                        0.5281490971881533
                      ],
                      "loss_by_route": [
                        1.4238876104354858,
                        1.4413131475448608,
                        1.3954691886901855,
                        1.415794849395752
                      ],
                      "raw_loss_parts": [
                        [
                          2.805798053741455,
                          2.870666742324829
                        ],
                        [
                          2.805798053741455,
                          2.870666742324829
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009732212871313095,
                        0.010273252381011844,
                        0.010420046281069517,
                        0.010041158879175782
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 7.059565040779484,
                      "detail_logit_rms": 0.6696155813776865,
                      "detail_rms": 0.9996005659394496,
                      "detail_weight": 0.6092763192210935,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05739116668701172,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.555202711364725,
                        1.8968462965407373,
                        13.637195263701106,
                        2.2377361155974307
                      ],
                      "head_grad_cos": [
                        0.4012005674156891,
                        0.4383263711793899,
                        0.42889160572541724
                      ],
                      "loss_by_route": [
                        0.8340864181518555,
                        0.8848789930343628,
                        0.8214986324310303,
                        0.9285505414009094
                      ],
                      "raw_loss_parts": [
                        [
                          1.9635158777236938,
                          1.369983196258545
                        ],
                        [
                          2.2345471382141113,
                          2.1335740089416504
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011836015619337559,
                        0.012918863678351045,
                        0.01246480131521821,
                        0.013422189746052027
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.362677304610047,
                      "detail_logit_rms": 1.0562509127947173,
                      "detail_rms": 0.9991880868951871,
                      "detail_weight": 1.1639853420392545,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04995783418416977,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.571583004662445,
                        2.019283127013363,
                        10.887061827869712,
                        1.7361486696272213
                      ],
                      "head_grad_cos": [
                        0.25840418957898653,
                        0.24484635876432,
                        0.3037805902167129
                      ],
                      "loss_by_route": [
                        0.7199527025222778,
                        0.6767629384994507,
                        0.7467290163040161,
                        0.49632471799850464
                      ],
                      "raw_loss_parts": [
                        [
                          1.4812356233596802,
                          1.0499470233917236
                        ],
                        [
                          1.698409080505371,
                          1.393147349357605
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015392888337373734,
                        0.013182127382606268,
                        0.014467543922364712,
                        0.013754760407595601
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.418410229250278,
                      "detail_logit_rms": 1.2884674326124912,
                      "detail_rms": 0.9992231591608152,
                      "detail_weight": 1.3142262050303037,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.045910365879535675,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        11.284043278409689,
                        1.0118357201305581,
                        15.888743229570213,
                        1.4686789081106055
                      ],
                      "head_grad_cos": [
                        0.3104326626414279,
                        0.45367137618488007,
                        0.38893330822693384
                      ],
                      "loss_by_route": [
                        0.5705227851867676,
                        0.5487279891967773,
                        0.4958016872406006,
                        0.6688755750656128
                      ],
                      "raw_loss_parts": [
                        [
                          1.256359338760376,
                          0.9018874168395996
                        ],
                        [
                          1.5077219009399414,
                          1.5266566276550293
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013145001605153084,
                        0.013320228550583124,
                        0.013182441936805844,
                        0.015561981825158
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.327412814773103,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.999519122185567,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.090251125395298,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.649158209680701,
                        1.717017585035278,
                        8.389174459462762,
                        3.7052907823586945
                      ],
                      "head_grad_cos": [
                        0.48918861402388647,
                        0.4965206596871724,
                        0.5257081575064845
                      ],
                      "loss_by_route": [
                        1.4253149032592773,
                        1.4338698387145996,
                        1.398876667022705,
                        1.4147639274597168
                      ],
                      "raw_loss_parts": [
                        [
                          2.810458183288574,
                          2.8623673915863037
                        ],
                        [
                          2.810458183288574,
                          2.8623673915863037
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.00972348963841796,
                        0.010328253265470266,
                        0.010452899616211653,
                        0.010020730085670948
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.724257405000465,
                      "detail_logit_rms": 0.5952616746706512,
                      "detail_rms": 0.9996816147767074,
                      "detail_weight": 0.5938026930559189,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06439676880836487,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.047861285338836,
                        1.857174076021462,
                        10.107140022008867,
                        1.864355906516026
                      ],
                      "head_grad_cos": [
                        0.29778354906868043,
                        0.3964250123579236,
                        0.32355058632905687
                      ],
                      "loss_by_route": [
                        0.9618183374404907,
                        0.9924848079681396,
                        0.9637501239776611,
                        0.9647659063339233
                      ],
                      "raw_loss_parts": [
                        [
                          2.076181173324585,
                          1.6540396213531494
                        ],
                        [
                          2.381377935409546,
                          2.289875030517578
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012071004137396812,
                        0.0127574666403234,
                        0.011982884025201201,
                        0.011596852913498878
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.826844190498934,
                      "detail_logit_rms": 1.0084390170128028,
                      "detail_rms": 0.9993048952985737,
                      "detail_weight": 1.1339527425246474,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05135728046298027,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.707807163124363,
                        2.348924944383952,
                        15.642094889275171,
                        1.5884509138064677
                      ],
                      "head_grad_cos": [
                        0.2746431505561881,
                        0.3102776076004223,
                        0.24020131408748707
                      ],
                      "loss_by_route": [
                        0.6989080905914307,
                        0.7976533770561218,
                        0.7745723724365234,
                        0.6606321930885315
                      ],
                      "raw_loss_parts": [
                        [
                          1.6826533079147339,
                          1.173163652420044
                        ],
                        [
                          1.834551453590393,
                          1.7681831121444702
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01351704215630889,
                        0.014883479812056066,
                        0.01414968847208442,
                        0.012814654037356377
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.6349739177873515,
                      "detail_logit_rms": 1.2442535447401177,
                      "detail_rms": 0.9992523064888016,
                      "detail_weight": 1.2839851752345233,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0482793003320694,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.326279556691343,
                        1.0770930396460334,
                        12.801295648375536,
                        1.330034397917456
                      ],
                      "head_grad_cos": [
                        0.4406221416365996,
                        0.48042180779187715,
                        0.3993476966406682
                      ],
                      "loss_by_route": [
                        0.5411888360977173,
                        0.6254618167877197,
                        0.6600232720375061,
                        0.6816549301147461
                      ],
                      "raw_loss_parts": [
                        [
                          1.307174801826477,
                          0.9752638339996338
                        ],
                        [
                          1.758955478668213,
                          1.593619704246521
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011134746484458447,
                        0.013870743845927791,
                        0.010995009681209922,
                        0.015133124077692628
                      ],
                      "route_gradient_error": 1.979060471057892e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.434470883240527,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994980681311938,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09028025716543198,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.280871170918017,
                        1.651557251526374,
                        8.173749333631559,
                        3.2765905731646945
                      ],
                      "head_grad_cos": [
                        0.4158475723312174,
                        0.4049089320667371,
                        0.4612813785786959
                      ],
                      "loss_by_route": [
                        1.427231788635254,
                        1.4206370115280151,
                        1.4058282375335693,
                        1.4127635955810547
                      ],
                      "raw_loss_parts": [
                        [
                          2.802100896835327,
                          2.8643598556518555
                        ],
                        [
                          2.802100896835327,
                          2.8643598556518555
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009665720164775848,
                        0.010253245243802667,
                        0.010391642688773572,
                        0.009943444048985839
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.989500875782594,
                      "detail_logit_rms": 0.6562490964794601,
                      "detail_rms": 0.9995893643302188,
                      "detail_weight": 0.625118308247659,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05819245055317879,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.1446779957255275,
                        1.7861343723164709,
                        9.137227082377951,
                        1.7503459156785854
                      ],
                      "head_grad_cos": [
                        0.34172308979420934,
                        0.3916389744218033,
                        0.36527449589137195
                      ],
                      "loss_by_route": [
                        0.8392781019210815,
                        0.8785630464553833,
                        0.902389407157898,
                        0.8697547912597656
                      ],
                      "raw_loss_parts": [
                        [
                          1.922429084777832,
                          1.3987398147583008
                        ],
                        [
                          2.2600619792938232,
                          2.2078065872192383
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012596521293744445,
                        0.012565680779516697,
                        0.012238976079970598,
                        0.011543081607669592
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.258923959299678,
                      "detail_logit_rms": 1.0494704403143718,
                      "detail_rms": 0.9992028016869422,
                      "detail_weight": 1.1525265408346785,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.046534162014722824,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.592229518837913,
                        2.595837844760646,
                        11.58707060259174,
                        1.3390445551567305
                      ],
                      "head_grad_cos": [
                        0.4977944886629844,
                        0.5060349364365657,
                        0.4178580854218611
                      ],
                      "loss_by_route": [
                        0.6257600784301758,
                        0.6761137843132019,
                        0.7848223447799683,
                        0.6381433010101318
                      ],
                      "raw_loss_parts": [
                        [
                          1.8266032934188843,
                          0.8867750763893127
                        ],
                        [
                          1.8495256900787354,
                          1.3654661178588867
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013583054882474244,
                        0.014774990958699163,
                        0.01484222072000918,
                        0.015459817775990814
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.517749633733493,
                      "detail_logit_rms": 1.1879657478954866,
                      "detail_rms": 0.999180924756997,
                      "detail_weight": 1.3011010824904865,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.046892885118722916,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.453989240563004,
                        1.2498973023469002,
                        14.040898213999396,
                        1.343735017492811
                      ],
                      "head_grad_cos": [
                        0.4502104931590222,
                        0.5024300628334126,
                        0.3138736092974329
                      ],
                      "loss_by_route": [
                        0.6568864583969116,
                        0.5755060911178589,
                        0.6663289070129395,
                        0.6753562092781067
                      ],
                      "raw_loss_parts": [
                        [
                          1.3647147417068481,
                          0.9273511171340942
                        ],
                        [
                          1.9287385940551758,
                          1.5378245115280151
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013562752755660767,
                        0.014396500347629626,
                        0.01282943444675766,
                        0.015578941304738692
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.267139458976036,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994852531407761,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08956222236156464,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.074337391059586,
                        1.5348892816222854,
                        8.759684326384189,
                        3.2318266825093755
                      ],
                      "head_grad_cos": [
                        0.39451791569826566,
                        0.38301460551844635,
                        0.44125030144488825
                      ],
                      "loss_by_route": [
                        1.4188714027404785,
                        1.4201995134353638,
                        1.4017869234085083,
                        1.4069504737854004
                      ],
                      "raw_loss_parts": [
                        [
                          2.8173511028289795,
                          2.8304572105407715
                        ],
                        [
                          2.8173511028289795,
                          2.8304572105407715
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009671411477029324,
                        0.010198540985584259,
                        0.010395172983407974,
                        0.009970617946237326
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.399483937249599,
                      "detail_logit_rms": 0.6424419900373096,
                      "detail_rms": 0.9996208558428884,
                      "detail_weight": 0.599664558908291,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06551740318536758,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.7971436261317635,
                        1.6854984018740706,
                        11.58812987350636,
                        1.9148949185723383
                      ],
                      "head_grad_cos": [
                        0.2618722468456484,
                        0.35569703079560144,
                        0.3836504000324863
                      ],
                      "loss_by_route": [
                        0.9623721837997437,
                        1.0067579746246338,
                        0.9717365503311157,
                        0.9727151393890381
                      ],
                      "raw_loss_parts": [
                        [
                          2.129831552505493,
                          1.6935055255889893
                        ],
                        [
                          2.310321092605591,
                          2.3772640228271484
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01229848898947239,
                        0.012468901462852955,
                        0.012738521210849285,
                        0.012337086722254753
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.048125271659175,
                      "detail_logit_rms": 0.9952527455542554,
                      "detail_rms": 0.9991452873926465,
                      "detail_weight": 1.1435117810919315,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.055261485278606415,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.952333088530496,
                        2.002371638294483,
                        17.314227249942377,
                        1.9743002751099594
                      ],
                      "head_grad_cos": [
                        0.356430633028196,
                        0.3301500114328423,
                        0.30545886652185483
                      ],
                      "loss_by_route": [
                        0.732928991317749,
                        0.708854079246521,
                        0.715203046798706,
                        0.7343571186065674
                      ],
                      "raw_loss_parts": [
                        [
                          1.5540540218353271,
                          1.2096514701843262
                        ],
                        [
                          1.8093295097351074,
                          1.4182705879211426
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014594154548831284,
                        0.014780207071453333,
                        0.015102128392661562,
                        0.015373052447102964
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.727251123432243,
                      "detail_logit_rms": 1.2153618485146886,
                      "detail_rms": 0.9990860355348539,
                      "detail_weight": 1.2992640561640565,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03731744736433029,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.914410872531782,
                        1.2414763895442174,
                        8.085389081724685,
                        0.8582874122728622
                      ],
                      "head_grad_cos": [
                        0.5081075815380149,
                        0.2622049141218898,
                        0.33075179638905794
                      ],
                      "loss_by_route": [
                        0.6245576739311218,
                        0.5389911532402039,
                        0.4917721748352051,
                        0.5180248022079468
                      ],
                      "raw_loss_parts": [
                        [
                          1.3166258335113525,
                          0.6499055027961731
                        ],
                        [
                          1.7302546501159668,
                          1.535926342010498
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012592521496117115,
                        0.012421068968251348,
                        0.010862398659810424,
                        0.015472717757802457
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.410704978679606,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994751626825925,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08931006491184235,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        4.757854158628986,
                        1.5655916549498132,
                        8.226160628389032,
                        2.8117147957614486
                      ],
                      "head_grad_cos": [
                        0.34970589401361357,
                        0.3247060894515603,
                        0.3715073680505425
                      ],
                      "loss_by_route": [
                        1.415043592453003,
                        1.4196946620941162,
                        1.388182282447815,
                        1.4099512100219727
                      ],
                      "raw_loss_parts": [
                        [
                          2.8153390884399414,
                          2.817532539367676
                        ],
                        [
                          2.8153390884399414,
                          2.817532539367676
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009185658767819405,
                        0.01034244429320097,
                        0.010522636584937572,
                        0.010092226089909673
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.404853965363558,
                      "detail_logit_rms": 0.6396060893374014,
                      "detail_rms": 0.9996605965160867,
                      "detail_weight": 0.6241915181443354,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0638987272977829,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.467316879138087,
                        1.8643328559871784,
                        10.92828489802019,
                        1.990826064323903
                      ],
                      "head_grad_cos": [
                        0.3945837886443979,
                        0.3921783982542425,
                        0.3751405571631345
                      ],
                      "loss_by_route": [
                        0.9266237616539001,
                        0.999690592288971,
                        0.9913709163665771,
                        1.0095694065093994
                      ],
                      "raw_loss_parts": [
                        [
                          2.2172656059265137,
                          1.6307804584503174
                        ],
                        [
                          2.375682830810547,
                          2.3344247341156006
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011919133365154266,
                        0.013175426982343197,
                        0.012496184557676315,
                        0.011851689778268337
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.253352439030311,
                      "detail_logit_rms": 1.0987491998638126,
                      "detail_rms": 0.9992333042034316,
                      "detail_weight": 1.1545819032326423,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.054059550166130066,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.658994444700093,
                        1.3232512711170334,
                        17.785315362933126,
                        1.697115514540931
                      ],
                      "head_grad_cos": [
                        0.37845911407951377,
                        0.13097490992247568,
                        0.15918885837370816
                      ],
                      "loss_by_route": [
                        0.7064827084541321,
                        0.6682369709014893,
                        0.6969935894012451,
                        0.7799854874610901
                      ],
                      "raw_loss_parts": [
                        [
                          1.679286003112793,
                          1.1588492393493652
                        ],
                        [
                          1.7064130306243896,
                          1.388861060142517
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014786504178253779,
                        0.014000049093738198,
                        0.013924520695582032,
                        0.015296225130441599
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.007575209118235,
                      "detail_logit_rms": 1.27343052517535,
                      "detail_rms": 0.9991776984933477,
                      "detail_weight": 1.3070364974956206,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04970996081829071,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.106860160552802,
                        1.6140489615305371,
                        17.200906305598696,
                        1.9491386049205839
                      ],
                      "head_grad_cos": [
                        0.40674128776958973,
                        0.48621534083082774,
                        0.48528859442685
                      ],
                      "loss_by_route": [
                        0.5780380964279175,
                        0.6003528237342834,
                        0.6660301685333252,
                        0.7333459854125977
                      ],
                      "raw_loss_parts": [
                        [
                          1.3236712217330933,
                          1.0308326482772827
                        ],
                        [
                          1.7701973915100098,
                          1.686765432357788
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.010653076460584998,
                        0.014183838502503932,
                        0.013060706667602062,
                        0.015616753258787447
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer6": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.56518959052004,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994656032210937,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08950874954462051,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.7869970276601155,
                        1.5589353067168688,
                        8.518518738877543,
                        3.0665828362533247
                      ],
                      "head_grad_cos": [
                        0.38464288646786693,
                        0.3709128829039025,
                        0.41580333925955637
                      ],
                      "loss_by_route": [
                        1.4173641204833984,
                        1.4142913818359375,
                        1.3952703475952148,
                        1.4168742895126343
                      ],
                      "raw_loss_parts": [
                        [
                          2.8163137435913086,
                          2.827486038208008
                        ],
                        [
                          2.8163137435913086,
                          2.827486038208008
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00936668086796999,
                        0.01022684806957841,
                        0.010429294779896736,
                        0.010232541244477034
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.518651299588389,
                      "detail_logit_rms": 0.6011895685155888,
                      "detail_rms": 0.9995527494140204,
                      "detail_weight": 0.5918140453627466,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06368661671876907,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.747189579691583,
                        1.7190213009594788,
                        13.13599891835752,
                        2.0097565304946303
                      ],
                      "head_grad_cos": [
                        0.36368228326714147,
                        0.35745146544885165,
                        0.36093985929891126
                      ],
                      "loss_by_route": [
                        0.9520697593688965,
                        1.0164850950241089,
                        0.9444049596786499,
                        0.9722565412521362
                      ],
                      "raw_loss_parts": [
                        [
                          2.157668352127075,
                          1.6340835094451904
                        ],
                        [
                          2.344597101211548,
                          2.322129011154175
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010738159762695432,
                        0.012774121016263962,
                        0.01180678466334939,
                        0.012175942305475473
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.829053236408185,
                      "detail_logit_rms": 1.038895933410441,
                      "detail_rms": 0.9992327282059956,
                      "detail_weight": 1.1532095044488042,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0577378086745739,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.766864407421572,
                        2.489586917877159,
                        13.927178605752816,
                        1.9018561323073937
                      ],
                      "head_grad_cos": [
                        0.4571923613333754,
                        0.44401426821156775,
                        0.4352634525892229
                      ],
                      "loss_by_route": [
                        0.7940831184387207,
                        0.7844305038452148,
                        0.7910932302474976,
                        0.7560935616493225
                      ],
                      "raw_loss_parts": [
                        [
                          1.7315165996551514,
                          1.337689757347107
                        ],
                        [
                          1.844504952430725,
                          1.4957267045974731
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014375624246895313,
                        0.014032771345227957,
                        0.01540317743729247,
                        0.01518519250337036
                      ],
                      "route_gradient_error": 3.725290298461914e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.84171134081094,
                      "detail_logit_rms": 1.2121570815148603,
                      "detail_rms": 0.9991701910800619,
                      "detail_weight": 1.3040597008171824,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04689238965511322,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.42852990916434,
                        1.2782843881534882,
                        17.482496107292,
                        1.3559488607985875
                      ],
                      "head_grad_cos": [
                        0.5121277795355645,
                        0.3275013032158015,
                        0.3540648886605958
                      ],
                      "loss_by_route": [
                        0.5733975172042847,
                        0.5975626111030579,
                        0.7039890885353088,
                        0.5704033970832825
                      ],
                      "raw_loss_parts": [
                        [
                          1.1188606023788452,
                          0.9597617387771606
                        ],
                        [
                          1.8523211479187012,
                          1.6293325424194336
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010806427453644574,
                        0.014725145883858204,
                        0.012679553707130253,
                        0.013679448078619316
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer7": [
                    {
                      "affine_l2": [],
                      "detail_grad": 9.810927613956112,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995048567811337,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08913790434598923,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.761577687197006,
                        1.7163171701278825,
                        8.802735036503297,
                        3.2342898891586844
                      ],
                      "head_grad_cos": [
                        0.42030133982030704,
                        0.41754031929369406,
                        0.4603743620013696
                      ],
                      "loss_by_route": [
                        1.4171160459518433,
                        1.4159975051879883,
                        1.4024529457092285,
                        1.4107062816619873
                      ],
                      "raw_loss_parts": [
                        [
                          2.8373491764068604,
                          2.8089232444763184
                        ],
                        [
                          2.8373491764068604,
                          2.8089232444763184
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009425547905266285,
                        0.010327470488846302,
                        0.010448679327964783,
                        0.010249606566503644
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.714035723575806,
                      "detail_logit_rms": 0.7033496903214461,
                      "detail_rms": 0.9996429574830533,
                      "detail_weight": 0.6275528097796681,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06713713705539703,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.140837557977775,
                        1.8004262368976693,
                        17.194951293509984,
                        1.7901431667361913
                      ],
                      "head_grad_cos": [
                        0.27065091400985997,
                        0.306368638557598,
                        0.2669107874827579
                      ],
                      "loss_by_route": [
                        0.9628095626831055,
                        1.045842170715332,
                        1.0255130529403687,
                        0.9911393523216248
                      ],
                      "raw_loss_parts": [
                        [
                          2.2375078201293945,
                          1.7595601081848145
                        ],
                        [
                          2.293980121612549,
                          2.279585361480713
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012575617292895913,
                        0.012127000372856855,
                        0.011796653270721436,
                        0.012341579422354698
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.756466503898148,
                      "detail_logit_rms": 1.093699813880904,
                      "detail_rms": 0.9992327711593018,
                      "detail_weight": 1.1397933613606677,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05631342902779579,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.409876082921077,
                        1.9847681308285785,
                        12.057696595912356,
                        1.7362813771972383
                      ],
                      "head_grad_cos": [
                        0.3394471239413317,
                        0.4407702642388555,
                        0.4216964830214858
                      ],
                      "loss_by_route": [
                        0.7714207172393799,
                        0.7151257991790771,
                        0.7449116110801697,
                        0.8411932587623596
                      ],
                      "raw_loss_parts": [
                        [
                          1.699863076210022,
                          1.3099721670150757
                        ],
                        [
                          1.8254952430725098,
                          1.3928570747375488
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013259735656902194,
                        0.013144818129148916,
                        0.013859619502909482,
                        0.01346760624437593
                      ],
                      "route_gradient_error": 2.7939677238464355e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.3141951681069495,
                      "detail_logit_rms": 1.224015241977116,
                      "detail_rms": 0.9992057952280928,
                      "detail_weight": 1.2734933555543755,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0541994608938694,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.409265967533408,
                        1.52128774701788,
                        18.054267079621948,
                        1.4000008191706588
                      ],
                      "head_grad_cos": [
                        0.5483404005206505,
                        0.3827857181385464,
                        0.5107906428095944
                      ],
                      "loss_by_route": [
                        0.672745943069458,
                        0.7048193216323853,
                        0.6887502670288086,
                        0.6989012956619263
                      ],
                      "raw_loss_parts": [
                        [
                          1.3917068243026733,
                          1.1598676443099976
                        ],
                        [
                          1.8189915418624878,
                          1.9080009460449219
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01374978106468916,
                        0.013841228594174027,
                        0.015515330946072936,
                        0.015251271368470043
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-G-BNCI2014001-seed15-outer8": [
                    {
                      "affine_l2": [],
                      "detail_grad": 10.042174938509593,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995160619432426,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08937693387269974,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.400602550374988,
                        1.6504051216390354,
                        8.804059149735668,
                        3.337029680545925
                      ],
                      "head_grad_cos": [
                        0.43617081130458335,
                        0.43957100060266563,
                        0.46902273354955926
                      ],
                      "loss_by_route": [
                        1.4134697914123535,
                        1.409079670906067,
                        1.4057090282440186,
                        1.4118540287017822
                      ],
                      "raw_loss_parts": [
                        [
                          2.8187472820281982,
                          2.8213651180267334
                        ],
                        [
                          2.8187472820281982,
                          2.8213651180267334
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009480791632086039,
                        0.009943531709723175,
                        0.00983103271573782,
                        0.010427883360534906
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 7.509783731074338,
                      "detail_logit_rms": 0.6803795232857401,
                      "detail_rms": 0.9996557332018784,
                      "detail_weight": 0.6248351817557016,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0690113827586174,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.551774676982639,
                        2.4517233998354877,
                        11.333724398030665,
                        2.4094595892717456
                      ],
                      "head_grad_cos": [
                        0.48922208728876804,
                        0.43581130582619887,
                        0.46479154106955367
                      ],
                      "loss_by_route": [
                        1.1237273216247559,
                        1.1480759382247925,
                        1.0750765800476074,
                        1.0874170064926147
                      ],
                      "raw_loss_parts": [
                        [
                          2.582226037979126,
                          1.8588731288909912
                        ],
                        [
                          2.5686216354370117,
                          2.310178518295288
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012433241005055606,
                        0.014228373765945435,
                        0.013037852477282286,
                        0.01358736027032137
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.1983863602785165,
                      "detail_logit_rms": 1.0893457662606332,
                      "detail_rms": 0.9993655128580281,
                      "detail_weight": 1.1085207963863957,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05002276599407196,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        11.389136722418963,
                        1.4149409715384058,
                        10.736954041987175,
                        1.4900394403877155
                      ],
                      "head_grad_cos": [
                        0.50577313547822,
                        0.4177035796799491,
                        0.46798218893314225
                      ],
                      "loss_by_route": [
                        0.6952210664749146,
                        0.7098749876022339,
                        0.6137334704399109,
                        0.7145755887031555
                      ],
                      "raw_loss_parts": [
                        [
                          1.6843012571334839,
                          1.0089998245239258
                        ],
                        [
                          1.7645094394683838,
                          1.4899312257766724
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014541213400661945,
                        0.015391503926366568,
                        0.014579216833226383,
                        0.013565962261054665
                      ],
                      "route_gradient_error": 2.2628228180110455e-09,
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.976739194274661,
                      "detail_logit_rms": 1.2343970007680907,
                      "detail_rms": 0.9991741883906932,
                      "detail_weight": 1.2247522048479835,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04991081729531288,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.019383928476046,
                        1.4368427693210526,
                        16.1645386034486,
                        1.2106724612678021
                      ],
                      "head_grad_cos": [
                        0.5320280856376582,
                        0.4280630532214419,
                        0.47375092027467036
                      ],
                      "loss_by_route": [
                        0.5501245260238647,
                        0.5840214490890503,
                        0.6364173889160156,
                        0.5313211679458618
                      ],
                      "raw_loss_parts": [
                        [
                          1.0147823095321655,
                          1.0031657218933105
                        ],
                        [
                          1.5826555490493774,
                          2.2032275199890137
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01345997437601909,
                        0.013578717751443037,
                        0.012593002524226904,
                        0.010216536931693554
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-M4-BNCI2014001-seed14-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        6.499921131253068,
                        1.65460281811162,
                        10.724096812953773,
                        3.0219228684851123
                      ],
                      "head_grad_cos": [
                        0.4191725973209105,
                        0.4222699311356962,
                        0.4417004369832235
                      ],
                      "loss_by_route": [
                        1.4154365062713623,
                        1.386972427368164,
                        1.4182049036026,
                        1.391986608505249
                      ],
                      "raw_loss_parts": [
                        [
                          2.7844996452331543,
                          2.8281006813049316
                        ],
                        [
                          2.7844996452331543,
                          2.8281006813049316
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00961671257391572,
                        0.010542615782469511,
                        0.009954222245141864,
                        0.009643624071031809
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        4.45142709698493,
                        2.386691884313227,
                        7.307986321969368,
                        2.9506285708374693
                      ],
                      "head_grad_cos": [
                        0.40037207004332087,
                        0.3763046440884915,
                        0.4080697185051172
                      ],
                      "loss_by_route": [
                        1.1984738111495972,
                        1.1530189514160156,
                        1.174989938735962,
                        1.152940273284912
                      ],
                      "raw_loss_parts": [
                        [
                          2.493990659713745,
                          2.185432195663452
                        ],
                        [
                          2.493990659713745,
                          2.185432195663452
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013473772443830967,
                        0.012916404753923416,
                        0.014598574140109122,
                        0.013646889943629503
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        6.767892322202155,
                        1.5405969525437295,
                        7.544452970164466,
                        1.3702509125600513
                      ],
                      "head_grad_cos": [
                        0.19059720121012902,
                        0.15284273664045017,
                        0.2089404681744677
                      ],
                      "loss_by_route": [
                        0.745377779006958,
                        0.7228574752807617,
                        0.7119691371917725,
                        0.7190039157867432
                      ],
                      "raw_loss_parts": [
                        [
                          1.7493562698364258,
                          1.1498520374298096
                        ],
                        [
                          1.7493562698364258,
                          1.1498520374298096
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011814987985417247,
                        0.015606740124894714,
                        0.015312639801209116,
                        0.013821164902765304
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        12.639829138585359,
                        1.6078260619583158,
                        6.997556975013247,
                        1.0366857515818508
                      ],
                      "head_grad_cos": [
                        0.3627686609061548,
                        0.1757167365662935,
                        0.2711232464611322
                      ],
                      "loss_by_route": [
                        0.8329946398735046,
                        0.7135387063026428,
                        0.6820058822631836,
                        0.7341917753219604
                      ],
                      "raw_loss_parts": [
                        [
                          2.017765522003174,
                          0.9449653625488281
                        ],
                        [
                          2.017765522003174,
                          0.9449653625488281
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015499205905143754,
                        0.014658038831839804,
                        0.014545619327691384,
                        0.015573641685477924
                      ],
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-M4-BNCI2014001-seed14-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        6.4925105668173,
                        1.6742883213150455,
                        10.876366111765602,
                        3.08248602307394
                      ],
                      "head_grad_cos": [
                        0.4283812069264015,
                        0.42582427530801503,
                        0.45557331926061684
                      ],
                      "loss_by_route": [
                        1.4124724864959717,
                        1.3801605701446533,
                        1.4163849353790283,
                        1.3947968482971191
                      ],
                      "raw_loss_parts": [
                        [
                          2.7728679180145264,
                          2.830946922302246
                        ],
                        [
                          2.7728679180145264,
                          2.830946922302246
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009614423383027315,
                        0.010506663704290986,
                        0.009919837350025773,
                        0.009604361839592457
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        5.316859767488353,
                        2.54949449344229,
                        8.700901769481547,
                        3.148231636496926
                      ],
                      "head_grad_cos": [
                        0.4014742454221023,
                        0.38840337073403663,
                        0.3939492930727519
                      ],
                      "loss_by_route": [
                        1.1997301578521729,
                        1.2076928615570068,
                        1.1947839260101318,
                        1.1921312808990479
                      ],
                      "raw_loss_parts": [
                        [
                          2.4485926628112793,
                          2.34574556350708
                        ],
                        [
                          2.4485926628112793,
                          2.34574556350708
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013086531253065914,
                        0.01451405556872487,
                        0.014437261430430226,
                        0.013452786079142243
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        6.603701301791285,
                        1.4502526819481318,
                        7.013393833509082,
                        1.221900042204945
                      ],
                      "head_grad_cos": [
                        0.2176170462131934,
                        0.2524840601905236,
                        0.30867152007315846
                      ],
                      "loss_by_route": [
                        0.6563745737075806,
                        0.6845512390136719,
                        0.5460025668144226,
                        0.549659013748169
                      ],
                      "raw_loss_parts": [
                        [
                          1.437410593032837,
                          0.9991768002510071
                        ],
                        [
                          1.437410593032837,
                          0.9991768002510071
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014981590837123804,
                        0.015587743577725632,
                        0.012982373125851154,
                        0.011449330486357212
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        9.267346639888324,
                        1.5392442699005222,
                        8.691233503517639,
                        1.3833092791486192
                      ],
                      "head_grad_cos": [
                        0.38754879111882257,
                        0.376212286920228,
                        0.35200184534816753
                      ],
                      "loss_by_route": [
                        0.6581144332885742,
                        0.5472077131271362,
                        0.6625949740409851,
                        0.6603260636329651
                      ],
                      "raw_loss_parts": [
                        [
                          1.5859253406524658,
                          0.94231778383255
                        ],
                        [
                          1.5859253406524658,
                          0.94231778383255
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013938522490207106,
                        0.01195769252262835,
                        0.014444296757574193,
                        0.01523024675771012
                      ],
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-M4-BNCI2014001-seed14-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        7.156608466944705,
                        1.685353954287381,
                        10.193297237602952,
                        3.0173597809083517
                      ],
                      "head_grad_cos": [
                        0.4280581403386592,
                        0.4161869440503323,
                        0.45032933754848714
                      ],
                      "loss_by_route": [
                        1.4162343740463257,
                        1.3816807270050049,
                        1.4183778762817383,
                        1.3925981521606445
                      ],
                      "raw_loss_parts": [
                        [
                          2.773362398147583,
                          2.835528612136841
                        ],
                        [
                          2.773362398147583,
                          2.835528612136841
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00964107527397573,
                        0.01053962018340826,
                        0.009968492202460766,
                        0.009614820592105389
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        5.143790163103973,
                        2.6761810346102055,
                        8.16659046957466,
                        3.0675850850502333
                      ],
                      "head_grad_cos": [
                        0.43372500970637295,
                        0.4688679194066949,
                        0.46065326560976805
                      ],
                      "loss_by_route": [
                        1.255409598350525,
                        1.23568594455719,
                        1.2625515460968018,
                        1.2255277633666992
                      ],
                      "raw_loss_parts": [
                        [
                          2.558305263519287,
                          2.4208693504333496
                        ],
                        [
                          2.558305263519287,
                          2.4208693504333496
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01384191308170557,
                        0.012558852438814938,
                        0.013836651618476026,
                        0.011378530878573656
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        7.097323341488074,
                        1.5100128489759694,
                        8.113101170192575,
                        1.281607976457684
                      ],
                      "head_grad_cos": [
                        0.27592526909364556,
                        0.2643859691946149,
                        0.26708497996667746
                      ],
                      "loss_by_route": [
                        0.6248092651367188,
                        0.6972737312316895,
                        0.6081571578979492,
                        0.5977010726928711
                      ],
                      "raw_loss_parts": [
                        [
                          1.4514760971069336,
                          1.0764652490615845
                        ],
                        [
                          1.4514760971069336,
                          1.0764652490615845
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01165220735128969,
                        0.015578525606542826,
                        0.013242641701026514,
                        0.012807310806238092
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        8.841898509880014,
                        1.4816296967738454,
                        5.999904046943579,
                        0.8980684489201635
                      ],
                      "head_grad_cos": [
                        0.394311877320635,
                        0.25615984389318264,
                        0.2405079433263089
                      ],
                      "loss_by_route": [
                        0.6583495140075684,
                        0.5391541719436646,
                        0.6408529877662659,
                        0.5954740643501282
                      ],
                      "raw_loss_parts": [
                        [
                          1.6049668788909912,
                          0.8288639187812805
                        ],
                        [
                          1.6049668788909912,
                          0.8288639187812805
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015220853994833305,
                        0.013377261580899358,
                        0.014276681293267757,
                        0.01498709096267703
                      ],
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-M4-BNCI2014001-seed14-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        6.808723815917811,
                        1.6822205880967054,
                        9.399483176952529,
                        3.052953384325614
                      ],
                      "head_grad_cos": [
                        0.4167095135440215,
                        0.44301377001481584,
                        0.45077825611947464
                      ],
                      "loss_by_route": [
                        1.4020705223083496,
                        1.379902720451355,
                        1.4042481184005737,
                        1.3832776546478271
                      ],
                      "raw_loss_parts": [
                        [
                          2.7693119049072266,
                          2.800187349319458
                        ],
                        [
                          2.7693119049072266,
                          2.800187349319458
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009529069066047668,
                        0.010406697168946266,
                        0.009818435180932283,
                        0.009529935661703348
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        5.304499795930446,
                        2.2803775916715145,
                        7.30188910455606,
                        3.1387936191054293
                      ],
                      "head_grad_cos": [
                        0.44914429595342753,
                        0.4489097076227191,
                        0.45235472677007826
                      ],
                      "loss_by_route": [
                        1.1703195571899414,
                        1.1524603366851807,
                        1.2221596240997314,
                        1.2322561740875244
                      ],
                      "raw_loss_parts": [
                        [
                          2.383211612701416,
                          2.393984317779541
                        ],
                        [
                          2.383211612701416,
                          2.393984317779541
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.0115503896959126,
                        0.012034775107167661,
                        0.013628229731693864,
                        0.012740363832563162
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        8.414982908610915,
                        1.872816908645703,
                        9.075077946294781,
                        1.3656384358561073
                      ],
                      "head_grad_cos": [
                        0.40788579666637304,
                        0.4428511295753505,
                        0.4619687423743065
                      ],
                      "loss_by_route": [
                        0.6067337393760681,
                        0.725951075553894,
                        0.5674623250961304,
                        0.5394184589385986
                      ],
                      "raw_loss_parts": [
                        [
                          1.4934977293014526,
                          0.9460678100585938
                        ],
                        [
                          1.4934977293014526,
                          0.9460678100585938
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014145027787776598,
                        0.015611390641424805,
                        0.012153965421020985,
                        0.01293313612404745
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        9.754669278241208,
                        1.2705730076134947,
                        6.5682070488607645,
                        1.0836018403138663
                      ],
                      "head_grad_cos": [
                        0.3609307973385555,
                        0.2301420632448791,
                        0.35276885132964203
                      ],
                      "loss_by_route": [
                        0.7260381579399109,
                        0.5219190120697021,
                        0.5692799091339111,
                        0.706055223941803
                      ],
                      "raw_loss_parts": [
                        [
                          1.6486482620239258,
                          0.8746440410614014
                        ],
                        [
                          1.6486482620239258,
                          0.8746440410614014
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014564236858859658,
                        0.01406025339383632,
                        0.014881592593155801,
                        0.015576281934045255
                      ],
                      "within_coarse_share": 0.0
                    }
                  ],
                  "fit-M4-BNCI2014001-seed14-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        7.314274284641524,
                        1.789995302468411,
                        11.84219276265536,
                        3.0431136044475044
                      ],
                      "head_grad_cos": [
                        0.4339164438884339,
                        0.4433089731279127,
                        0.46198651828114967
                      ],
                      "loss_by_route": [
                        1.3979742527008057,
                        1.381687879562378,
                        1.394885540008545,
                        1.3872019052505493
                      ],
                      "raw_loss_parts": [
                        [
                          2.7879085540771484,
                          2.7738406658172607
                        ],
                        [
                          2.7879085540771484,
                          2.7738406658172607
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009514620993286371,
                        0.010391549672931433,
                        0.009784922702237964,
                        0.009917167481034994
                      ],
                      "within_coarse_share": 0.0
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_coarse_share": 0.0,
                      "group_within_grad_l2": [
                        5.270294429436422,
                        2.5708553934608585,
                        6.3766870299800225,
                        2.6601039292299014
                      ],
                      "head_grad_cos": [
                        0.3931233972816961,
                        0.41011685295870404,
                        0.42278134683915736
                      ],
                      "loss_by_route": [
                        1.1538095474243164,
                        1.1695817708969116,
                        1.208756446838379,
                        1.1892571449279785
                      ],
                      "raw_loss_parts": [
                        [
                          2.3631372451782227,
                          2.3582680225372314
                        ],
                        [
                          2.3631372451782227,
                          2.3582680225372314
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013308306690305471,
                        0.012327311851549894,
                        0.01385288976598531,
                      
```
