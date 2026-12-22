# State 阅读分段 25

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`7c315624b8cf0f601da66494188d66d33a5c1417602eb73a787431970652b0e1`。UTF-8 字节范围：[12000000, 12500000) / 15999915。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
          "0-1": 0.960985725308642,
                      "0-2": 0.9459876543209876,
                      "0-3": 0.8474633487654321,
                      "1-2": 0.9119405864197531,
                      "1-3": 0.8014564043209876,
                      "2-3": 0.9142071759259259
                    },
                    "recall_pct": {
                      "0": 97.22222222222223,
                      "1": 74.30555555555556,
                      "2": 11.805555555555555,
                      "3": 1.3888888888888888
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.6661279560863291,
                    "confusion": [
                      [
                        137,
                        7,
                        0,
                        0
                      ],
                      [
                        30,
                        112,
                        1,
                        1
                      ],
                      [
                        83,
                        40,
                        20,
                        1
                      ],
                      [
                        100,
                        40,
                        0,
                        4
                      ]
                    ],
                    "correct": 273,
                    "counts": [
                      350,
                      199,
                      21,
                      6
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 45.3125,
                      "cross_errors_saved": -265,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 53.99305555555556,
                      "group_errors": 265,
                      "hand_pred_pct": 95.3125,
                      "hand_to_other": 2,
                      "left_hits": 137,
                      "nll_group": 0.8617721690359247,
                      "nll_within": 0.3991175779818898,
                      "other_to_hand": 263,
                      "right_hits": 112,
                      "true_hand_direct": 86.80555555555556,
                      "within_auc": 93.23640046296296,
                      "within_blocked": 214,
                      "within_correct": 487,
                      "within_errors_saved": -38
                    },
                    "macro_f1_pct": 37.586866767317886,
                    "minimum_count_errors": 261,
                    "nll": 1.2608897470178146,
                    "pairwise_auc": {
                      "0-1": 0.9440104166666666,
                      "0-2": 0.9424189814814815,
                      "0-3": 0.8456307870370371,
                      "1-2": 0.9186921296296297,
                      "1-3": 0.7999131944444444,
                      "2-3": 0.9207175925925926
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 77.77777777777777,
                      "2": 13.88888888888889,
                      "3": 2.7777777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed7-outer5": {
                  "M4": {
                    "brier": 0.8124257525781059,
                    "confusion": [
                      [
                        34,
                        12,
                        30,
                        68
                      ],
                      [
                        7,
                        33,
                        39,
                        65
                      ],
                      [
                        3,
                        7,
                        85,
                        49
                      ],
                      [
                        6,
                        8,
                        14,
                        116
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      50,
                      60,
                      168,
                      298
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.90277777777778,
                      "cross_errors_saved": -226,
                      "feet_tongue_direct": 76.04166666666667,
                      "group_accuracy": 60.763888888888886,
                      "group_errors": 226,
                      "hand_pred_pct": 19.09722222222222,
                      "hand_to_other": 202,
                      "left_hits": 34,
                      "nll_group": 1.4316627960670691,
                      "nll_within": 0.679934784256087,
                      "other_to_hand": 24,
                      "right_hits": 33,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 85.03327546296296,
                      "within_blocked": 175,
                      "within_correct": 443,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 43.59508870955202,
                    "minimum_count_errors": 178,
                    "nll": 2.1115975803231564,
                    "pairwise_auc": {
                      "0-1": 0.8689236111111112,
                      "0-2": 0.8755304783950617,
                      "0-3": 0.8429783950617284,
                      "1-2": 0.8282696759259259,
                      "1-3": 0.8041087962962963,
                      "2-3": 0.8317418981481481
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 22.916666666666668,
                      "2": 59.02777777777778,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.8421840220789691,
                    "confusion": [
                      [
                        26,
                        8,
                        55,
                        55
                      ],
                      [
                        7,
                        24,
                        53,
                        60
                      ],
                      [
                        4,
                        2,
                        102,
                        36
                      ],
                      [
                        6,
                        1,
                        37,
                        100
                      ]
                    ],
                    "correct": 252,
                    "counts": [
                      43,
                      35,
                      247,
                      251
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.458333333333336,
                      "cross_errors_saved": -236,
                      "feet_tongue_direct": 72.56944444444444,
                      "group_accuracy": 59.02777777777778,
                      "group_errors": 236,
                      "hand_pred_pct": 13.541666666666666,
                      "hand_to_other": 223,
                      "left_hits": 26,
                      "nll_group": 1.5499465707943676,
                      "nll_within": 0.6167432315240337,
                      "other_to_hand": 13,
                      "right_hits": 24,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 83.71190200617283,
                      "within_blocked": 183,
                      "within_correct": 435,
                      "within_errors_saved": -88
                    },
                    "macro_f1_pct": 39.357488381249986,
                    "minimum_count_errors": 210,
                    "nll": 2.1666898023184014,
                    "pairwise_auc": {
                      "0-1": 0.8755787037037037,
                      "0-2": 0.8909625771604939,
                      "0-3": 0.8423996913580247,
                      "1-2": 0.8505979938271605,
                      "1-3": 0.8048321759259259,
                      "2-3": 0.7986593364197531
                    },
                    "recall_pct": {
                      "0": 18.055555555555557,
                      "1": 16.666666666666668,
                      "2": 70.83333333333333,
                      "3": 69.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.8472110537359462,
                    "confusion": [
                      [
                        22,
                        10,
                        46,
                        66
                      ],
                      [
                        6,
                        24,
                        48,
                        66
                      ],
                      [
                        4,
                        4,
                        99,
                        37
                      ],
                      [
                        8,
                        4,
                        31,
                        101
                      ]
                    ],
                    "correct": 246,
                    "counts": [
                      40,
                      42,
                      224,
                      270
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.763888888888886,
                      "cross_errors_saved": -246,
                      "feet_tongue_direct": 74.30555555555556,
                      "group_accuracy": 57.291666666666664,
                      "group_errors": 246,
                      "hand_pred_pct": 14.23611111111111,
                      "hand_to_other": 226,
                      "left_hits": 22,
                      "nll_group": 1.5800848585918192,
                      "nll_within": 0.6743336300566409,
                      "other_to_hand": 20,
                      "right_hits": 24,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 83.93614969135803,
                      "within_blocked": 187,
                      "within_correct": 433,
                      "within_errors_saved": -84
                    },
                    "macro_f1_pct": 38.079028362163,
                    "minimum_count_errors": 206,
                    "nll": 2.2544184886484597,
                    "pairwise_auc": {
                      "0-1": 0.8679591049382716,
                      "0-2": 0.8838734567901234,
                      "0-3": 0.8285590277777778,
                      "1-2": 0.8457754629629629,
                      "1-3": 0.8042052469135802,
                      "2-3": 0.8107638888888888
                    },
                    "recall_pct": {
                      "0": 15.277777777777779,
                      "1": 16.666666666666668,
                      "2": 68.75,
                      "3": 70.13888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.8164064239531521,
                    "confusion": [
                      [
                        24,
                        12,
                        55,
                        53
                      ],
                      [
                        3,
                        30,
                        55,
                        56
                      ],
                      [
                        2,
                        4,
                        112,
                        26
                      ],
                      [
                        6,
                        2,
                        40,
                        96
                      ]
                    ],
                    "correct": 262,
                    "counts": [
                      35,
                      48,
                      262,
                      231
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.59027777777778,
                      "cross_errors_saved": -233,
                      "feet_tongue_direct": 75.69444444444444,
                      "group_accuracy": 59.548611111111114,
                      "group_errors": 233,
                      "hand_pred_pct": 14.409722222222221,
                      "hand_to_other": 219,
                      "left_hits": 24,
                      "nll_group": 1.452416938186979,
                      "nll_within": 0.6288769766862333,
                      "other_to_hand": 14,
                      "right_hits": 30,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 85.59027777777777,
                      "within_blocked": 174,
                      "within_correct": 436,
                      "within_errors_saved": -81
                    },
                    "macro_f1_pct": 41.109514062801,
                    "minimum_count_errors": 205,
                    "nll": 2.081293914873212,
                    "pairwise_auc": {
                      "0-1": 0.875,
                      "0-2": 0.8871045524691358,
                      "0-3": 0.8384934413580247,
                      "1-2": 0.8464506172839507,
                      "1-3": 0.8215663580246914,
                      "2-3": 0.8368055555555556
                    },
                    "recall_pct": {
                      "0": 16.666666666666668,
                      "1": 20.833333333333332,
                      "2": 77.77777777777777,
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
                "seed7-outer6": {
                  "M4": {
                    "brier": 0.448174954928757,
                    "confusion": [
                      [
                        125,
                        8,
                        7,
                        4
                      ],
                      [
                        22,
                        101,
                        5,
                        16
                      ],
                      [
                        40,
                        17,
                        80,
                        7
                      ],
                      [
                        33,
                        15,
                        10,
                        86
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      220,
                      141,
                      102,
                      113
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.67361111111111,
                      "cross_errors_saved": -137,
                      "feet_tongue_direct": 87.15277777777777,
                      "group_accuracy": 76.21527777777777,
                      "group_errors": 137,
                      "hand_pred_pct": 62.673611111111114,
                      "hand_to_other": 32,
                      "left_hits": 125,
                      "nll_group": 0.5139708241998113,
                      "nll_within": 0.3187927913014914,
                      "other_to_hand": 105,
                      "right_hits": 101,
                      "true_hand_direct": 87.5,
                      "within_auc": 94.7386188271605,
                      "within_blocked": 111,
                      "within_correct": 503,
                      "within_errors_saved": -47
                    },
                    "macro_f1_pct": 67.88130802729734,
                    "minimum_count_errors": 76,
                    "nll": 0.8327636155013027,
                    "pairwise_auc": {
                      "0-1": 0.9532696759259259,
                      "0-2": 0.9130497685185185,
                      "0-3": 0.9286747685185185,
                      "1-2": 0.9458912037037037,
                      "1-3": 0.9034047067901234,
                      "2-3": 0.9415027006172839
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 70.13888888888889,
                      "2": 55.55555555555556,
                      "3": 59.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.4944021848825451,
                    "confusion": [
                      [
                        118,
                        13,
                        10,
                        3
                      ],
                      [
                        10,
                        122,
                        5,
                        7
                      ],
                      [
                        45,
                        37,
                        60,
                        2
                      ],
                      [
                        36,
                        36,
                        8,
                        64
                      ]
                    ],
                    "correct": 364,
                    "counts": [
                      209,
                      208,
                      83,
                      76
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.395833333333332,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 86.45833333333333,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_pred_pct": 72.39583333333333,
                      "hand_to_other": 25,
                      "left_hits": 118,
                      "nll_group": 0.5664760451051097,
                      "nll_within": 0.34761500195998346,
                      "other_to_hand": 154,
                      "right_hits": 122,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 94.49025848765432,
                      "within_blocked": 145,
                      "within_correct": 509,
                      "within_errors_saved": -33
                    },
                    "macro_f1_pct": 61.80474005066703,
                    "minimum_count_errors": 129,
                    "nll": 0.914091047065093,
                    "pairwise_auc": {
                      "0-1": 0.9485435956790124,
                      "0-2": 0.871141975308642,
                      "0-3": 0.9181134259259259,
                      "1-2": 0.9170524691358025,
                      "1-3": 0.9364872685185185,
                      "2-3": 0.9412615740740741
                    },
                    "recall_pct": {
                      "0": 81.94444444444444,
                      "1": 84.72222222222223,
                      "2": 41.666666666666664,
                      "3": 44.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.4622673531254069,
                    "confusion": [
                      [
                        128,
                        9,
                        5,
                        2
                      ],
                      [
                        19,
                        114,
                        4,
                        7
                      ],
                      [
                        45,
                        26,
                        68,
                        5
                      ],
                      [
                        37,
                        26,
                        7,
                        74
                      ]
                    ],
                    "correct": 384,
                    "counts": [
                      229,
                      175,
                      84,
                      88
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 20.13888888888889,
                      "cross_errors_saved": -152,
                      "feet_tongue_direct": 87.15277777777777,
                      "group_accuracy": 73.61111111111111,
                      "group_errors": 152,
                      "hand_pred_pct": 70.13888888888889,
                      "hand_to_other": 18,
                      "left_hits": 128,
                      "nll_group": 0.5634589533249563,
                      "nll_within": 0.2956398316985648,
                      "other_to_hand": 134,
                      "right_hits": 114,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 95.86467978395062,
                      "within_blocked": 121,
                      "within_correct": 505,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 65.8870720655168,
                    "minimum_count_errors": 116,
                    "nll": 0.859098785023521,
                    "pairwise_auc": {
                      "0-1": 0.966820987654321,
                      "0-2": 0.8915895061728395,
                      "0-3": 0.9279031635802469,
                      "1-2": 0.9408275462962963,
                      "1-3": 0.9262635030864198,
                      "2-3": 0.9504726080246914
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 79.16666666666667,
                      "2": 47.22222222222222,
                      "3": 51.388888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.45433162139491007,
                    "confusion": [
                      [
                        124,
                        9,
                        8,
                        3
                      ],
                      [
                        14,
                        118,
                        5,
                        7
                      ],
                      [
                        44,
                        25,
                        70,
                        5
                      ],
                      [
                        37,
                        24,
                        6,
                        77
                      ]
                    ],
                    "correct": 389,
                    "counts": [
                      219,
                      176,
                      89,
                      92
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 18.57638888888889,
                      "cross_errors_saved": -153,
                      "feet_tongue_direct": 87.5,
                      "group_accuracy": 73.4375,
                      "group_errors": 153,
                      "hand_pred_pct": 68.57638888888889,
                      "hand_to_other": 23,
                      "left_hits": 124,
                      "nll_group": 0.5449754985694728,
                      "nll_within": 0.3044772270857377,
                      "other_to_hand": 130,
                      "right_hits": 118,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 95.1123649691358,
                      "within_blocked": 123,
                      "within_correct": 512,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 66.85240835666426,
                    "minimum_count_errors": 107,
                    "nll": 0.8494527256552105,
                    "pairwise_auc": {
                      "0-1": 0.9548128858024691,
                      "0-2": 0.8888888888888888,
                      "0-3": 0.9210069444444444,
                      "1-2": 0.9408275462962963,
                      "1-3": 0.9244309413580247,
                      "2-3": 0.9474344135802469
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 81.94444444444444,
                      "2": 48.611111111111114,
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
                "seed7-outer7": {
                  "M4": {
                    "brier": 0.4186183610891494,
                    "confusion": [
                      [
                        91,
                        15,
                        14,
                        24
                      ],
                      [
                        0,
                        132,
                        3,
                        9
                      ],
                      [
                        9,
                        46,
                        58,
                        31
                      ],
                      [
                        0,
                        16,
                        8,
                        120
                      ]
                    ],
                    "correct": 401,
                    "counts": [
                      100,
                      209,
                      83,
                      184
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -121,
                      "feet_tongue_direct": 80.55555555555556,
                      "group_accuracy": 78.99305555555556,
                      "group_errors": 121,
                      "hand_pred_pct": 53.645833333333336,
                      "hand_to_other": 50,
                      "left_hits": 91,
                      "nll_group": 0.4410487394409341,
                      "nll_within": 0.3409398128438498,
                      "other_to_hand": 71,
                      "right_hits": 132,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 95.14130015432099,
                      "within_blocked": 90,
                      "within_correct": 491,
                      "within_errors_saved": -54
                    },
                    "macro_f1_pct": 68.4124381596028,
                    "minimum_count_errors": 105,
                    "nll": 0.7819885522847838,
                    "pairwise_auc": {
                      "0-1": 0.9798418209876543,
                      "0-2": 0.9249614197530864,
                      "0-3": 0.9773823302469136,
                      "1-2": 0.9325327932098766,
                      "1-3": 0.9636381172839507,
                      "2-3": 0.9229841820987654
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 91.66666666666667,
                      "2": 40.27777777777778,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.3902262582598204,
                    "confusion": [
                      [
                        89,
                        10,
                        16,
                        29
                      ],
                      [
                        1,
                        119,
                        2,
                        22
                      ],
                      [
                        2,
                        40,
                        74,
                        28
                      ],
                      [
                        0,
                        11,
                        4,
                        129
                      ]
                    ],
                    "correct": 411,
                    "counts": [
                      92,
                      180,
                      96,
                      208
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.7777777777777777,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_pred_pct": 47.22222222222222,
                      "hand_to_other": 69,
                      "left_hits": 89,
                      "nll_group": 0.4403420793500456,
                      "nll_within": 0.2913769594954663,
                      "other_to_hand": 53,
                      "right_hits": 119,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 97.03173225308642,
                      "within_blocked": 94,
                      "within_correct": 505,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 70.96066003728433,
                    "minimum_count_errors": 100,
                    "nll": 0.7317190388455119,
                    "pairwise_auc": {
                      "0-1": 0.9849054783950617,
                      "0-2": 0.9332561728395061,
                      "0-3": 0.9776234567901234,
                      "1-2": 0.9481095679012346,
                      "1-3": 0.9668692129629629,
                      "2-3": 0.9557291666666666
                    },
                    "recall_pct": {
                      "0": 61.80555555555556,
                      "1": 82.63888888888889,
                      "2": 51.388888888888886,
                      "3": 89.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.40890444142718196,
                    "confusion": [
                      [
                        89,
                        14,
                        15,
                        26
                      ],
                      [
                        1,
                        130,
                        3,
                        10
                      ],
                      [
                        4,
                        45,
                        69,
                        26
                      ],
                      [
                        0,
                        16,
                        7,
                        121
                      ]
                    ],
                    "correct": 409,
                    "counts": [
                      94,
                      205,
                      94,
                      183
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.9097222222222223,
                      "cross_errors_saved": -119,
                      "feet_tongue_direct": 84.375,
                      "group_accuracy": 79.34027777777777,
                      "group_errors": 119,
                      "hand_pred_pct": 51.90972222222222,
                      "hand_to_other": 54,
                      "left_hits": 89,
                      "nll_group": 0.4365581316326299,
                      "nll_within": 0.3270341949896998,
                      "other_to_hand": 65,
                      "right_hits": 130,
                      "true_hand_direct": 88.88888888888889,
                      "within_auc": 95.98765432098766,
                      "within_blocked": 90,
                      "within_correct": 499,
                      "within_errors_saved": -48
                    },
                    "macro_f1_pct": 70.31944819672302,
                    "minimum_count_errors": 100,
                    "nll": 0.7635923266223297,
                    "pairwise_auc": {
                      "0-1": 0.9814332561728395,
                      "0-2": 0.9322434413580247,
                      "0-3": 0.9768518518518519,
                      "1-2": 0.9489776234567902,
                      "1-3": 0.9618055555555556,
                      "2-3": 0.9383198302469136
                    },
                    "recall_pct": {
                      "0": 61.80555555555556,
                      "1": 90.27777777777777,
                      "2": 47.916666666666664,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.3445290569143512,
                    "confusion": [
                      [
                        102,
                        8,
                        16,
                        18
                      ],
                      [
                        2,
                        124,
                        5,
                        13
                      ],
                      [
                        7,
                        34,
                        81,
                        22
                      ],
                      [
                        1,
                        10,
                        13,
                        120
                      ]
                    ],
                    "correct": 427,
                    "counts": [
                      112,
                      176,
                      115,
                      173
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.0,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 85.41666666666667,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_pred_pct": 50.0,
                      "hand_to_other": 52,
                      "left_hits": 102,
                      "nll_group": 0.3794912319008284,
                      "nll_within": 0.26840567220762324,
                      "other_to_hand": 52,
                      "right_hits": 124,
                      "true_hand_direct": 91.66666666666667,
                      "within_auc": 96.01176697530865,
                      "within_blocked": 83,
                      "within_correct": 510,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 73.86138543201832,
                    "minimum_count_errors": 61,
                    "nll": 0.6478969041084517,
                    "pairwise_auc": {
                      "0-1": 0.9817226080246914,
                      "0-2": 0.9439621913580247,
                      "0-3": 0.9780092592592593,
                      "1-2": 0.9563078703703703,
                      "1-3": 0.9636381172839507,
                      "2-3": 0.9385127314814815
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 86.11111111111111,
                      "2": 56.25,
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
                "seed7-outer8": {
                  "M4": {
                    "brier": 0.6052481561043154,
                    "confusion": [
                      [
                        67,
                        67,
                        7,
                        3
                      ],
                      [
                        2,
                        92,
                        27,
                        23
                      ],
                      [
                        9,
                        24,
                        63,
                        48
                      ],
                      [
                        3,
                        3,
                        13,
                        125
                      ]
                    ],
                    "correct": 347,
                    "counts": [
                      81,
                      186,
                      110,
                      199
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -99,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 82.8125,
                      "group_errors": 99,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 60,
                      "left_hits": 67,
                      "nll_group": 0.6658456541869152,
                      "nll_within": 0.7386255040279458,
                      "other_to_hand": 39,
                      "right_hits": 92,
                      "true_hand_direct": 72.56944444444444,
                      "within_auc": 89.16859567901234,
                      "within_blocked": 77,
                      "within_correct": 424,
                      "within_errors_saved": -130
                    },
                    "macro_f1_pct": 59.45143197545575,
                    "minimum_count_errors": 97,
                    "nll": 1.404471158214861,
                    "pairwise_auc": {
                      "0-1": 0.8995949074074074,
                      "0-2": 0.9501350308641975,
                      "0-3": 0.9968653549382716,
                      "1-2": 0.806616512345679,
                      "1-3": 0.9447337962962963,
                      "2-3": 0.8837770061728395
                    },
                    "recall_pct": {
                      "0": 46.52777777777778,
                      "1": 63.888888888888886,
                      "2": 43.75,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.5277850136666086,
                    "confusion": [
                      [
                        75,
                        63,
                        5,
                        1
                      ],
                      [
                        1,
                        95,
                        34,
                        14
                      ],
                      [
                        8,
                        25,
                        89,
                        22
                      ],
                      [
                        1,
                        2,
                        17,
                        124
                      ]
                    ],
                    "correct": 383,
                    "counts": [
                      85,
                      185,
                      145,
                      161
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.125,
                      "cross_errors_saved": -90,
                      "feet_tongue_direct": 84.72222222222223,
                      "group_accuracy": 84.375,
                      "group_errors": 90,
                      "hand_pred_pct": 46.875,
                      "hand_to_other": 54,
                      "left_hits": 75,
                      "nll_group": 0.5533688103929878,
                      "nll_within": 0.5861825135653148,
                      "other_to_hand": 36,
                      "right_hits": 95,
                      "true_hand_direct": 73.61111111111111,
                      "within_auc": 91.28086419753086,
                      "within_blocked": 73,
                      "within_correct": 456,
                      "within_errors_saved": -103
                    },
                    "macro_f1_pct": 66.53902854902479,
                    "minimum_count_errors": 59,
                    "nll": 1.1395513239583026,
                    "pairwise_auc": {
                      "0-1": 0.9178240740740741,
                      "0-2": 0.9671103395061729,
                      "0-3": 0.9959972993827161,
                      "1-2": 0.8411458333333334,
                      "1-3": 0.9527874228395061,
                      "2-3": 0.9077932098765432
                    },
                    "recall_pct": {
                      "0": 52.083333333333336,
                      "1": 65.97222222222223,
                      "2": 61.80555555555556,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.5244647417974059,
                    "confusion": [
                      [
                        73,
                        62,
                        8,
                        1
                      ],
                      [
                        2,
                        91,
                        36,
                        15
                      ],
                      [
                        8,
                        25,
                        87,
                        24
                      ],
                      [
                        1,
                        3,
                        19,
                        121
                      ]
                    ],
                    "correct": 372,
                    "counts": [
                      84,
                      181,
                      150,
                      161
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.9930555555555554,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_pred_pct": 46.00694444444444,
                      "hand_to_other": 60,
                      "left_hits": 73,
                      "nll_group": 0.550822017557925,
                      "nll_within": 0.5738280548928544,
                      "other_to_hand": 37,
                      "right_hits": 91,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 90.92881944444444,
                      "within_blocked": 79,
                      "within_correct": 451,
                      "within_errors_saved": -107
                    },
                    "macro_f1_pct": 64.64075587094199,
                    "minimum_count_errors": 60,
                    "nll": 1.1246500724507795,
                    "pairwise_auc": {
                      "0-1": 0.9116994598765432,
                      "0-2": 0.9673032407407407,
                      "0-3": 0.9974440586419753,
                      "1-2": 0.8344907407407407,
                      "1-3": 0.9496045524691358,
                      "2-3": 0.9068769290123457
                    },
                    "recall_pct": {
                      "0": 50.69444444444444,
                      "1": 63.19444444444444,
                      "2": 60.416666666666664,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.5503124409213633,
                    "confusion": [
                      [
                        76,
                        61,
                        5,
                        2
                      ],
                      [
                        2,
                        89,
                        32,
                        21
                      ],
                      [
                        7,
                        24,
                        83,
                        30
                      ],
                      [
                        1,
                        2,
                        19,
                        122
                      ]
                    ],
                    "correct": 370,
                    "counts": [
                      86,
                      176,
                      139,
                      175
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.513888888888889,
                      "cross_errors_saved": -94,
                      "feet_tongue_direct": 80.20833333333333,
                      "group_accuracy": 83.68055555555556,
                      "group_errors": 94,
                      "hand_pred_pct": 45.486111111111114,
                      "hand_to_other": 60,
                      "left_hits": 76,
                      "nll_group": 0.5982517223784047,
                      "nll_within": 0.6160348268943254,
                      "other_to_hand": 34,
                      "right_hits": 89,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 90.39834104938272,
                      "within_blocked": 75,
                      "within_correct": 445,
                      "within_errors_saved": -112
                    },
                    "macro_f1_pct": 64.21455713778992,
                    "minimum_count_errors": 63,
                    "nll": 1.2142865492727302,
                    "pairwise_auc": {
                      "0-1": 0.9169560185185185,
                      "0-2": 0.9638310185185185,
                      "0-3": 0.9970582561728395,
                      "1-2": 0.8269193672839507,
                      "1-3": 0.9507619598765432,
                      "2-3": 0.8910108024691358
                    },
                    "recall_pct": {
                      "0": 52.77777777777778,
                      "1": 61.80555555555556,
                      "2": 57.638888888888886,
                      "3": 84.72222222222223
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
                "Q-M4": false,
                "Q-P": true,
                "Q-W": false,
                "W-M4": false,
                "W-P": true
              },
              "interpretation": {
                "W_descriptive_utility": false,
                "W_mechanism": false,
                "additional_vs_W": false,
                "left_cost_review": false,
                "mechanism": true,
                "specific_support": false,
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "M4": 1333,
                "P": 1593,
                "Q": 1593,
                "W": 1593
              },
              "secondary_differences": {
                "abs_hand_bias_pp_Q-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.4340277777777778,
                    "1": 1.7361111111111112,
                    "2": -0.4340277777777778,
                    "3": -0.08680555555555555,
                    "4": 0.4340277777777778,
                    "5": 2.6909722222222223,
                    "6": 2.8645833333333335,
                    "7": 1.0416666666666667,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "6": 0.7908950617283951,
                    "7": 0.8680555555555556
                  },
                  "mean": 0.8294753086419753
                },
                "abs_hand_bias_pp_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.4756944444444444,
                    "1": 1.4756944444444444,
                    "2": -0.2604166666666667,
                    "3": -6.423611111111111,
                    "4": -0.78125,
                    "5": -1.1284722222222223,
                    "6": -4.774305555555555,
                    "7": 1.2152777777777777,
                    "8": -1.0416666666666667
                  },
                  "by_seed": {
                    "6": -0.8873456790123457,
                    "7": -1.3888888888888888
                  },
                  "mean": -1.1381172839506173
                },
                "abs_hand_bias_pp_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.170138888888889,
                    "1": 0.1736111111111111,
                    "2": 0.08680555555555555,
                    "3": -0.6944444444444444,
                    "4": 1.2152777777777777,
                    "5": -0.9548611111111112,
                    "6": 1.8229166666666667,
                    "7": 2.6909722222222223,
                    "8": -0.8680555555555556
                  },
                  "by_seed": {
                    "6": -0.5401234567901234,
                    "7": 0.8294753086419753
                  },
                  "mean": 0.14467592592592593
                },
                "abs_hand_bias_pp_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.6041666666666665,
                    "1": 1.5625,
                    "2": -0.5208333333333334,
                    "3": 0.6076388888888888,
                    "4": -0.78125,
                    "5": 3.6458333333333335,
                    "6": 1.0416666666666667,
                    "7": -1.6493055555555556,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "6": 1.3310185185185186,
                    "7": 0.038580246913580245
                  },
                  "mean": 0.6847993827160493
                },
                "abs_hand_bias_pp_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.6458333333333335,
                    "1": 1.3020833333333333,
                    "2": -0.3472222222222222,
                    "3": -5.729166666666667,
                    "4": -1.9965277777777777,
                    "5": -0.1736111111111111,
                    "6": -6.597222222222222,
                    "7": -1.4756944444444444,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "6": -0.3472222222222222,
                    "7": -2.2183641975308643
                  },
                  "mean": -1.282793209876543
                },
                "cross_errors_saved_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 15.5,
                    "1": -10.0,
                    "2": 9.5,
                    "3": 4.5,
                    "4": -4.5,
                    "5": -14.5,
                    "6": -2.5,
                    "7": 4.0,
                    "8": 3.0
                  },
                  "by_seed": {
                    "6": 1.2222222222222223,
                    "7": -0.1111111111111111
                  },
                  "mean": 0.5555555555555556
                },
                "cross_errors_saved_Q-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.5,
                    "1": 0.5,
                    "2": 2.5,
                    "3": 7.0,
                    "4": 2.5,
                    "5": -3.5,
                    "6": 26.5,
                    "7": 1.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "6": 4.444444444444445,
                    "7": 2.888888888888889
                  },
                  "mean": 3.6666666666666665
                },
                "cross_errors_saved_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.5,
                    "1": -11.0,
                    "2": 1.5,
                    "3": 4.0,
                    "4": -8.0,
                    "5": -4.5,
                    "6": -6.5,
                    "7": -5.5,
                    "8": 10.0
                  },
                  "by_seed": {
                    "6": 1.1111111111111112,
                    "7": -4.333333333333333
                  },
                  "mean": -1.6111111111111112
                },
                "cross_errors_saved_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 10.0,
                    "1": 1.0,
                    "2": 8.0,
                    "3": 0.5,
                    "4": 3.5,
                    "5": -10.0,
                    "6": 4.0,
                    "7": 9.5,
                    "8": -7.0
                  },
                  "by_seed": {
                    "6": 0.1111111111111111,
                    "7": 4.222222222222222
                  },
                  "mean": 2.1666666666666665
                },
                "cross_errors_saved_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -4.0,
                    "1": 11.5,
                    "2": 1.0,
                    "3": 3.0,
                    "4": 10.5,
                    "5": 1.0,
                    "6": 33.0,
                    "7": 6.5,
                    "8": -15.0
                  },
                  "by_seed": {
                    "6": 3.3333333333333335,
                    "7": 7.222222222222222
                  },
                  "mean": 5.277777777777778
                },
                "feet_tongue_direct_Q-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": 2.7777777777777777,
                    "2": -0.3472222222222222,
                    "3": 0.8680555555555556,
                    "4": 1.0416666666666667,
                    "5": 0.1736111111111111,
                    "6": 1.7361111111111112,
                    "7": 1.7361111111111112,
                    "8": 3.298611111111111
                  },
                  "by_seed": {
                    "6": 0.8873456790123457,
                    "7": 1.5432098765432098
                  },
                  "mean": 1.2152777777777777
                },
                "feet_tongue_direct_Q-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.6944444444444444,
                    "1": 0.5208333333333334,
                    "2": 0.0,
                    "3": 3.298611111111111,
                    "4": 0.8680555555555556,
                    "5": 3.8194444444444446,
                    "6": 1.9097222222222223,
                    "7": -1.3888888888888888,
                    "8": -1.5625
                  },
                  "by_seed": {
                    "6": 1.4660493827160495,
                    "7": 0.038580246913580245
                  },
                  "mean": 0.7523148148148148
                },
                "feet_tongue_direct_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5625,
                    "1": -0.5208333333333334,
                    "2": -0.3472222222222222,
                    "3": 2.0833333333333335,
                    "4": -0.3472222222222222,
                    "5": 1.0416666666666667,
                    "6": -0.5208333333333334,
                    "7": 0.6944444444444444,
                    "8": 3.298611111111111
                  },
                  "by_seed": {
                    "6": 1.4274691358024691,
                    "7": -0.5787037037037037
                  },
                  "mean": 0.4243827160493827
                },
                "feet_tongue_direct_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.2152777777777777,
                    "1": 3.298611111111111,
                    "2": 0.0,
                    "3": -1.2152777777777777,
                    "4": 1.3888888888888888,
                    "5": -0.8680555555555556,
                    "6": 2.2569444444444446,
                    "7": 1.0416666666666667,
                    "8": 0.0
                  },
                  "by_seed": {
                    "6": -0.5401234567901234,
                    "7": 2.121913580246914
                  },
                  "mean": 0.7908950617283951
                },
                "feet_tongue_direct_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.8680555555555556,
                    "1": 1.0416666666666667,
                    "2": 0.3472222222222222,
                    "3": 1.2152777777777777,
                    "4": 1.2152777777777777,
                    "5": 2.7777777777777777,
                    "6": 2.4305555555555554,
                    "7": -2.0833333333333335,
                    "8": -4.861111111111111
                  },
                  "by_seed": {
                    "6": 0.038580246913580245,
                    "7": 0.6172839506172839
                  },
                  "mean": 0.3279320987654321
                },
                "group_accuracy_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.6909722222222223,
                    "1": -1.7361111111111112,
                    "2": 1.6493055555555556,
                    "3": 0.78125,
                    "4": -0.78125,
                    "5": -2.517361111111111,
                    "6": -0.4340277777777778,
                    "7": 0.6944444444444444,
                    "8": 0.5208333333333334
                  },
                  "by_seed": {
                    "6": 0.21219135802469136,
                    "7": -0.019290123456790122
                  },
                  "mean": 0.09645061728395062
                },
                "group_accuracy_Q-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.2604166666666667,
                    "1": 0.08680555555555555,
                    "2": 0.4340277777777778,
                    "3": 1.2152777777777777,
                    "4": 0.4340277777777778,
                    "5": -0.6076388888888888,
                    "6": 4.600694444444445,
                    "7": 0.1736111111111111,
                    "8": -0.8680555555555556
                  },
                  "by_seed": {
                    "6": 0.7716049382716049,
                    "7": 0.5015432098765432
                  },
                  "mean": 0.6365740740740741
                },
                "group_accuracy_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.9548611111111112,
                    "1": -1.9097222222222223,
                    "2": 0.2604166666666667,
                    "3": 0.6944444444444444,
                    "4": -1.3888888888888888,
                    "5": -0.78125,
                    "6": -1.1284722222222223,
                    "7": -0.9548611111111112,
                    "8": 1.7361111111111112
                  },
                  "by_seed": {
                    "6": 0.19290123456790123,
                    "7": -0.7523148148148148
                  },
                  "mean": -0.2797067901234568
                },
                "group_accuracy_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.7361111111111112,
                    "1": 0.1736111111111111,
                    "2": 1.3888888888888888,
                    "3": 0.08680555555555555,
                    "4": 0.6076388888888888,
                    "5": -1.7361111111111112,
                    "6": 0.6944444444444444,
                    "7": 1.6493055555555556,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "6": 0.019290123456790122,
                    "7": 0.7330246913580247
                  },
                  "mean": 0.3761574074074074
                },
                "group_accuracy_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.6944444444444444,
                    "1": 1.9965277777777777,
                    "2": 0.1736111111111111,
                    "3": 0.5208333333333334,
                    "4": 1.8229166666666667,
                    "5": 0.1736111111111111,
                    "6": 5.729166666666667,
                    "7": 1.1284722222222223,
                    "8": -2.6041666666666665
                  },
                  "by_seed": {
                    "6": 0.5787037037037037,
                    "7": 1.253858024691358
                  },
                  "mean": 0.9162808641975309
                },
                "group_errors_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -15.5,
                    "1": 10.0,
                    "2": -9.5,
                    "3": -4.5,
                    "4": 4.5,
                    "5": 14.5,
                    "6": 2.5,
                    "7": -4.0,
                    "8": -3.0
                  },
                  "by_seed": {
                    "6": -1.2222222222222223,
                    "7": 0.1111111111111111
                  },
                  "mean": -0.5555555555555556
                },
                "group_errors_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5,
                    "1": -0.5,
                    "2": -2.5,
                    "3": -7.0,
                    "4": -2.5,
                    "5": 3.5,
                    "6": -26.5,
                    "7": -1.0,
                    "8": 5.0
                  },
                  "by_seed": {
                    "6": -4.444444444444445,
                    "7": -2.888888888888889
                  },
                  "mean": -3.6666666666666665
                },
                "group_errors_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": 11.0,
                    "2": -1.5,
                    "3": -4.0,
                    "4": 8.0,
                    "5": 4.5,
                    "6": 6.5,
                    "7": 5.5,
                    "8": -10.0
                  },
                  "by_seed": {
                    "6": -1.1111111111111112,
                    "7": 4.333333333333333
                  },
                  "mean": 1.6111111111111112
                },
                "group_errors_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -10.0,
                    "1": -1.0,
                    "2": -8.0,
                    "3": -0.5,
                    "4": -3.5,
                    "5": 10.0,
                    "6": -4.0,
                    "7": -9.5,
                    "8": 7.0
                  },
                  "by_seed": {
                    "6": -0.1111111111111111,
                    "7": -4.222222222222222
                  },
                  "mean": -2.1666666666666665
                },
                "group_errors_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.0,
                    "1": -11.5,
                    "2": -1.0,
                    "3": -3.0,
                    "4": -10.5,
                    "5": -1.0,
                    "6": -33.0,
                    "7": -6.5,
                    "8": 15.0
                  },
                  "by_seed": {
                    "6": -3.3333333333333335,
                    "7": -7.222222222222222
                  },
                  "mean": -5.277777777777778
                },
                "hand_pred_pct_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.6909722222222223,
                    "1": -1.7361111111111112,
                    "2": 0.6076388888888888,
                    "3": 0.08680555555555555,
                    "4": 0.4340277777777778,
                    "5": -2.6909722222222223,
                    "6": 2.8645833333333335,
                    "7": -2.7777777777777777,
                    "8": 1.2152777777777777
                  },
                  "by_seed": {
                    "6": -0.6365740740740741,
                    "7": 0.7908950617283951
                  },
                  "mean": 0.07716049382716049
                },
                "hand_pred_pct_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.4756944444444444,
                    "1": -1.4756944444444444,
                    "2": 0.4340277777777778,
                    "3": 6.423611111111111,
                    "4": -0.78125,
                    "5": 1.1284722222222223,
                    "6": -4.774305555555555,
                    "7": -3.6458333333333335,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "6": -1.5817901234567902,
                    "7": 1.5432098765432098
                  },
                  "mean": -0.019290123456790122
                },
                "hand_pred_pct_Q-W": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.079861111111111,
                    "1": -0.1736111111111111,
                    "2": -2.170138888888889,
                    "3": 0.6944444444444444,
                    "4": 1.2152777777777777,
                    "5": 0.9548611111111112,
                    "6": 1.8229166666666667,
                    "7": -0.78125,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "6": 0.8873456790123457,
                    "7": 0.5594135802469136
                  },
                  "mean": 0.7233796296296297
                },
                "hand_pred_pct_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.3888888888888888,
                    "1": -1.5625,
                    "2": 2.7777777777777777,
                    "3": -0.6076388888888888,
                    "4": -0.78125,
                    "5": -3.6458333333333335,
                    "6": 1.0416666666666667,
                    "7": -1.9965277777777777,
                    "8": 0.3472222222222222
                  },
                  "by_seed": {
                    "6": -1.5239197530864197,
                    "7": 0.23148148148148148
                  },
                  "mean": -0.6462191358024691
                },
                "hand_pred_pct_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.6041666666666665,
                    "1": -1.3020833333333333,
                    "2": 2.6041666666666665,
                    "3": 5.729166666666667,
                    "4": -1.9965277777777777,
                    "5": 0.1736111111111111,
                    "6": -6.597222222222222,
                    "7": -2.8645833333333335,
                    "8": 0.1736111111111111
                  },
                  "by_seed": {
                    "6": -2.4691358024691357,
                    "7": 0.9837962962962963
                  },
                  "mean": -0.7426697530864198
                },
                "hand_to_other_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -15.5,
                    "1": 10.0,
                    "2": -6.5,
                    "3": -2.5,
                    "4": 1.0,
                    "5": 15.0,
                    "6": -7.0,
                    "7": 6.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "6": 1.2222222222222223,
                    "7": -2.2222222222222223
                  },
                  "mean": -0.5
                },
                "hand_to_other_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.0,
                    "1": 4.0,
                    "2": -2.5,
                    "3": -22.0,
                    "4": 1.0,
                    "5": -1.5,
                    "6": 0.5,
                    "7": 10.0,
                    "8": -0.5
                  },
                  "by_seed": {
                    "6": 2.3333333333333335,
                    "7": -5.888888888888889
                  },
                  "mean": -1.7777777777777777
                },
                "hand_to_other_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": -14.5,
                    "1": 6.0,
                    "2": 5.5,
                    "3": -4.0,
                    "4": 0.5,
                    "5": -0.5,
                    "6": -2.0,
                    "7": 5.0,
                    "8": -7.5
                  },
                  "by_seed": {
                    "6": -3.111111111111111,
                    "7": 0.5555555555555556
                  },
                  "mean": -1.2777777777777777
                },
                "hand_to_other_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0,
                    "1": 4.0,
                    "2": -12.0,
                    "3": 1.5,
                    "4": 0.5,
                    "5": 15.5,
                    "6": -5.0,
                    "7": 1.0,
                    "8": 2.5
                  },
                  "by_seed": {
                    "6": 4.333333333333333,
                    "7": -2.7777777777777777
                  },
                  "mean": 0.7777777777777778
                },
                "hand_to_other_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 9.5,
                    "1": -2.0,
                    "2": -8.0,
                    "3": -18.0,
                    "4": 0.5,
                    "5": -1.0,
                    "6": 2.5,
                    "7": 5.0,
                    "8": 7.0
                  },
                  "by_seed": {
                    "6": 5.444444444444445,
                    "7": -6.444444444444445
                  },
                  "mean": -0.5
                },
                "left_hits_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.0,
                    "1": -7.0,
                    "2": 0.0,
                    "3": -8.0,
                    "4": 8.0,
                    "5": -7.5,
                    "6": 2.0,
                    "7": 1.5,
                    "8": 7.0
                  },
                  "by_seed": {
                    "6": -0.7777777777777778,
                    "7": 0.5555555555555556
                  },
                  "mean": -0.1111111111111111
                },
                "left_hits_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -10.0,
                    "1": -0.5,
                    "2": 6.5,
                    "3": 3.0,
                    "4": -2.0,
                    "5": 8.5,
                    "6": 8.5,
                    "7": -10.5,
                    "8": -2.0
                  },
                  "by_seed": {
                    "6": 1.7777777777777777,
                    "7": -1.4444444444444444
                  },
                  "mean": 0.16666666666666666
                },
                "left_hits_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": 7.0,
                    "1": -10.0,
                    "2": 2.0,
                    "3": -7.0,
                    "4": 2.0,
                    "5": 5.5,
                    "6": 0.0,
                    "7": -11.0,
                    "8": 0.5
                  },
                  "by_seed": {
                    "6": 2.4444444444444446,
                    "7": -4.888888888888889
                  },
                  "mean": -1.2222222222222223
                },
                "left_hits_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.0,
                    "1": 3.0,
                    "2": -2.0,
                    "3": -1.0,
                    "4": 6.0,
                    "5": -13.0,
                    "6": 2.0,
                    "7": 12.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "6": -3.2222222222222223,
                    "7": 5.444444444444445
                  },
                  "mean": 1.1111111111111112
                },
                "left_hits_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -17.0,
                    "1": 9.5,
                    "2": 4.5,
                    "3": 10.0,
                    "4": -4.0,
                    "5": 3.0,
                    "6": 8.5,
                    "7": 0.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "6": -0.6666666666666666,
                    "7": 3.4444444444444446
                  },
                  "mean": 1.3888888888888888
                },
                "nll_group_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.009075770500018232,
                    "1": 0.0068886708800402485,
                    "2": -0.021522548158559973,
                    "3": 0.003889073120876052,
                    "4": 0.007379144036187779,
                    "5": 0.05988821574874592,
                    "6": 0.027950290771256936,
                    "7": -0.005729567459359652,
                    "8": -0.07461548650319771
                  },
                  "by_seed": {
                    "6": -0.0015644310308818607,
                    "7": 0.00046488034998660847
                  },
                  "mean": -0.0005497753404476261
                },
                "nll_group_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.007537612088930612,
                    "1": -0.01263217695327068,
                    "2": -0.024678697817382994,
                    "3": -0.02814156601309792,
                    "4": 0.04517162683860371,
                    "5": 0.019904948404118605,
                    "6": -0.017571156450735592,
                    "7": 0.00230022735354965,
                    "8": 0.008662621217398414
                  },
                  "by_seed": {
                    "6": -0.0024838995096036673,
                    "7": -0.0007431639370068707
                  },
                  "mean": -0.0016135317233052688
                },
                "nll_group_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.008133220326309226,
                    "1": 0.0029751053548505157,
                    "2": -0.023775521814072942,
                    "3": -0.01428055993260613,
                    "4": 0.0681639604615491,
                    "5": 0.041331936634178446,
                    "6": 0.023376580297775285,
                    "7": 0.031731727169578866,
                    "8": -0.037754680147085384
                  },
                  "by_seed": {
                    "6": -0.004107362475540444,
                    "7": 0.022692990852842338
                  },
                  "mean": 0.009292814188650947
                },
                "nll_group_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.0009425501737090058,
                    "1": 0.003913565525189733,
                    "2": 0.0022529736555129687,
                    "3": 0.01816963305348218,
                    "4": -0.06078481642536132,
                    "5": 0.018556279114567475,
                    "6": 0.004573710473481651,
                    "7": -0.03746129462893852,
                    "8": -0.03686080635611233
                  },
                  "by_seed": {
                    "6": 0.002542931444658583,
                    "7": -0.02222811050285573
                  },
                  "mean": -0.009842589529098575
                },
                "nll_group_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0005956082373786142,
                    "1": -0.015607282308121195,
                    "2": -0.0009031760033100522,
                    "3": -0.013861006080491789,
                    "4": -0.022992333622945393,
                    "5": -0.02142698823005984,
                    "6": -0.04094773674851088,
                    "7": -0.029431499816029216,
                    "8": 0.0464173013644838
                  },
                  "by_seed": {
                    "6": 0.0016234629659367765,
                    "7": -0.02343615478984921
                  },
                  "mean": -0.010906345911956217
                },
                "nll_within_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.03415197749447052,
                    "1": -0.007976674303575182,
                    "2": -0.006244521796980457,
                    "3": 0.015299087006677703,
                    "4": 0.004028601191765513,
                    "5": -0.03988030795796732,
                    "6": -0.01522375867266304,
                    "7": -0.009406530217379583,
                    "8": -0.09047348015243795
                  },
                  "by_seed": {
                    "6": -0.009914058687577073,
                    "7": -0.030981399622874224
                  },
                  "mean": -0.02044772915522565
                },
                "nll_within_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.009023239386329707,
                    "1": -0.004522352347263892,
                    "2": 0.005242327447416595,
                    "3": 0.008704120212305655,
                    "4": -0.047557384667398006,
                    "5": -0.0097680888377632,
                    "6": -0.05316868166090219,
                    "7": 0.04445742095621896,
                    "8": 0.019461913973475353
                  },
                  "by_seed": {
                    "6": -0.006423797016020891,
                    "7": 0.000173244674336221
                  },
                  "mean": -0.003125276170842335
                },
                "nll_within_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.017288109618296188,
                    "1": 0.007205321162194578,
                    "2": 0.003966077964056791,
                    "3": 0.011541959596704787,
                    "4": -0.009308671315891387,
                    "5": -0.009255636194413441,
                    "6": -0.010082522707934416,
                    "7": 0.02576605653178282,
                    "8": -0.028028148330554004
                  },
                  "by_seed": {
                    "6": -0.008655444164528995,
                    "7": 0.0029924057395622266
                  },
                  "mean": -0.0028315192124833844
                },
                "nll_within_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.016863867876174332,
                    "1": -0.01518199546576976,
                    "2": -0.010210599761037248,
                    "3": 0.0037571274099729157,
                    "4": 0.0133372725076569,
                    "5": -0.03062467176355388,
                    "6": -0.005141235964728624,
                    "7": -0.035172586749162404,
                    "8": -0.06244533182188394
                  },
                  "by_seed": {
                    "6": -0.0012586145230480776,
                    "7": -0.03397380536243645
                  },
                  "mean": -0.017616209942742263
                },
                "nll_within_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.026311349004625895,
                    "1": -0.01172767350945847,
                    "2": 0.0012762494833598037,
                    "3": -0.0028378393843991323,
                    "4": -0.03824871335150662,
                    "5": -0.0005124526433497589,
                    "6": -0.043086158952967774,
                    "7": 0.01869136442443614,
                    "8": 0.04749006230402936
                  },
                  "by_seed": {
                    "6": 0.002231647148508104,
                    "7": -0.0028191610652260057
                  },
                  "mean": -0.0002937569583589508
                },
                "other_to_hand_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": -3.0,
                    "3": -2.0,
                    "4": 3.5,
                    "5": -0.5,
                    "6": 9.5,
                    "7": -10.0,
                    "8": 2.0
                  },
                  "by_seed": {
                    "6": -2.4444444444444446,
                    "7": 2.3333333333333335
                  },
                  "mean": -0.05555555555555555
                },
                "other_to_hand_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.5,
                    "1": -4.5,
                    "2": 0.0,
                    "3": 15.0,
                    "4": -3.5,
                    "5": 5.0,
                    "6": -27.0,
                    "7": -11.0,
                    "8": 5.5
                  },
                  "by_seed": {
                    "6": -6.777777777777778,
                    "7": 3.0
                  },
                  "mean": -1.8888888888888888
                },
                "other_to_hand_Q-W": {
                  "both_positive": true,
                  "by_person": {
                    "0": 9.0,
                    "1": 5.0,
                    "2": -7.0,
                    "3": 0.0,
                    "4": 7.5,
                    "5": 5.0,
                    "6": 8.5,
                    "7": 0.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "6": 2.0,
                    "7": 3.7777777777777777
                  },
                  "mean": 2.888888888888889
                },
                "other_to_hand_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -9.0,
                    "1": -5.0,
                    "2": 4.0,
                    "3": -2.0,
                    "4": -4.0,
                    "5": -5.5,
                    "6": 1.0,
                    "7": -10.5,
                    "8": 4.5
                  },
                  "by_seed": {
                    "6": -4.444444444444445,
                    "7": -1.4444444444444444
                  },
                  "mean": -2.9444444444444446
                },
                "other_to_hand_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": -9.5,
                    "2": 7.0,
                    "3": 15.0,
                    "4": -11.0,
                    "5": 0.0,
                    "6": -35.5,
                    "7": -11.5,
                    "8": 8.0
                  },
                  "by_seed": {
                    "6": -8.777777777777779,
                    "7": -0.7777777777777778
                  },
                  "mean": -4.777777777777778
                },
                "right_hits_Q-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.5,
                    "1": 6.5,
                    "2": 6.5,
                    "3": 11.5,
                    "4": -19.0,
                    "5": -5.5,
                    "6": 7.0,
                    "7": -6.0,
                    "8": 1.0
                  },
                  "by_seed": {
                    "6": 0.8888888888888888,
                    "7": 0.7777777777777778
                  },
                  "mean": 0.8333333333333334
                },
                "right_hits_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.5,
                    "1": 2.0,
                    "2": -15.0,
                    "3": 11.0,
                    "4": 16.0,
                    "5": -6.0,
                    "6": -10.5,
                    "7": -2.0,
                    "8": 0.5
                  },
                  "by_seed": {
                    "6": -3.5555555555555554,
                    "7": 3.6666666666666665
                  },
                  "mean": 0.05555555555555555
                },
                "right_hits_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.5,
                    "1": 6.5,
                    "2": -11.0,
                    "3": 10.0,
                    "4": -9.0,
                    "5": -5.5,
                    "6": 0.5,
                    "7": 2.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "6": -0.7777777777777778,
                    "7": 2.111111111111111
                  },
                  "mean": 0.6666666666666666
                },
                "right_hits_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 17.5,
                    "3": 1.5,
                    "4": -10.0,
                    "5": 0.0,
                    "6": 6.5,
                    "7": -8.5,
                    "8": -5.5
                  },
                  "by_seed": {
                    "6": 1.6666666666666667,
                    "7": -1.3333333333333333
                  },
                  "mean": 0.16666666666666666
                },
                "right_hits_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0,
                    "1": -4.5,
                    "2": -4.0,
                    "3": 1.0,
                    "4": 25.0,
                    "5": -0.5,
                    "6": -11.0,
                    "7": -4.5,
                    "8": -6.0
                  },
                  "by_seed": {
                    "6": -2.7777777777777777,
                    "7": 1.5555555555555556
                  },
                  "mean": -0.6111111111111112
                },
                "true_hand_direct_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.1736111111111111,
                    "1": -1.2152777777777777,
                    "2": -0.3472222222222222,
                    "3": -2.4305555555555554,
                    "4": -3.6458333333333335,
                    "5": -0.5208333333333334,
                    "6": 0.6944444444444444,
                    "7": 0.0,
                    "8": 1.2152777777777777
                  },
                  "by_seed": {
                    "6": -0.6558641975308642,
                    "7": -0.6944444444444444
                  },
                  "mean": -0.6751543209876543
                },
                "true_hand_direct_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.298611111111111,
                    "1": -1.9097222222222223,
                    "2": -3.9930555555555554,
                    "3": -3.4722222222222223,
                    "4": 5.034722222222222,
                    "5": 1.9097222222222223,
                    "6": -0.8680555555555556,
                    "7": -2.6041666666666665,
                    "8": 0.0
                  },
                  "by_seed": {
                    "6": -0.038580246913580245,
                    "7": -2.006172839506173
                  },
                  "mean": -1.0223765432098766
                },
                "true_hand_direct_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.8680555555555556,
                    "1": -1.5625,
                    "2": -1.5625,
                    "3": -2.4305555555555554,
                    "4": -2.2569444444444446,
                    "5": 2.0833333333333335,
                    "6": -0.8680555555555556,
                    "7": -2.0833333333333335,
                    "8": 0.3472222222222222
                  },
                  "by_seed": {
                    "6": -0.46296296296296297,
                    "7": -1.1959876543209877
                  },
                  "mean": -0.8294753086419753
                },
                "true_hand_direct_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.6944444444444444,
                    "1": 0.3472222222222222,
                    "2": 1.2152777777777777,
                    "3": 0.0,
                    "4": -1.3888888888888888,
                    "5": -2.6041666666666665,
                    "6": 1.5625,
                    "7": 2.0833333333333335,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "6": -0.19290123456790123,
                    "7": 0.5015432098765432
                  },
                  "mean": 0.15432098765432098
                },
                "true_hand_direct_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.166666666666667,
                    "1": -0.3472222222222222,
                    "2": -2.4305555555555554,
                    "3": -1.0416666666666667,
                    "4": 7.291666666666667,
                    "5": -0.1736111111111111,
                    "6": 0.0,
                    "7": -0.5208333333333334,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "6": 0.4243827160493827,
                    "7": -0.8101851851851852
                  },
                  "mean": -0.19290123456790123
                },
                "within_auc_Q-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.6806520061728396,
                    "1": 0.7004726080246914,
                    "2": 0.25679976851851855,
                    "3": -0.040991512345679014,
                    "4": 1.0633680555555556,
                    "5": 0.07113233024691358,
                    "6": 0.8439429012345679,
                    "7": 0.34239969135802467,
                    "8": 1.2104552469135803
                  },
                  "by_seed": {
                    "6": 0.4894868827160494,
                    "7": 0.8723422496570644
                  },
                  "mean": 0.6809145661865569
                },
                "within_auc_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.1742862654320987,
                    "1": 0.10247878086419752,
                    "2": -0.5063657407407407,
                    "3": 0.5437403549382716,
                    "4": 0.17119984567901234,
                    "5": 1.490162037037037,
                    "6": 1.4359085648148149,
                    "7": -1.2478298611111112,
                    "8": -0.4955150462962963
                  },
                  "by_seed": {
                    "6": 0.18941829561042525,
                    "7": -0.11841992455418382
                  },
                  "mean": 0.035499185528120716
                },
                "within_auc_Q-W": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.17722800925925927,
                    "1": 0.05787037037037037,
                    "2": 0.11332947530864197,
                    "3": 0.09403935185185185,
                    "4": 0.3146701388888889,
                    "5": -0.045814043209876545,
                    "6": 0.3556616512345679,
                    "7": -0.33878279320987653,
                    "8": 1.2164834104938271
                  },
                  "by_seed": {
                    "6": 0.3014081790123457,
                    "7": 0.13074417009602196
                  },
                  "mean": 0.21607617455418382
                },
                "within_auc_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.5034239969135803,
                    "1": 0.642602237654321,
                    "2": 0.14347029320987653,
                    "3": -0.13503086419753085,
                    "4": 0.7486979166666666,
                    "5": 0.11694637345679013,
                    "6": 0.48828125,
                    "7": 0.6811824845679012,
                    "8": -0.0060281635802469135
                  },
                  "by_seed": {
                    "6": 0.1880787037037037,
                    "7": 0.7415980795610425
                  },
                  "mean": 0.4648383916323731
                },
                "within_auc_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.351514274691358,
                    "1": 0.04460841049382716,
                    "2": -0.6196952160493827,
                    "3": 0.44970100308641975,
                    "4": -0.14347029320987653,
                    "5": 1.5359760802469136,
                    "6": 1.0802469135802468,
                    "7": -0.9090470679012346,
                    "8": -1.7119984567901234
                  },
                  "by_seed": {
                    "6": -0.11198988340192044,
                    "7": -0.24916409465020575
                  },
                  "mean": -0.1805769890260631
                },
                "within_blocked_Q-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -7.0,
                    "1": 3.5,
                    "2": -11.0,
                    "3": -9.5,
                    "4": 6.0,
                    "5": 10.0,
                    "6": 6.0,
                    "7": -2.5,
                    "8": 0.5
                  },
                  "by_seed": {
                    "6": -1.0,
                    "7": 0.1111111111111111
                  },
                  "mean": -0.4444444444444444
                },
                "within_blocked_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": -9.0,
                    "2": -1.0,
                    "3": -10.5,
                    "4": 0.0,
                    "5": 7.5,
                    "6": -21.5,
                    "7": -3.0,
                    "8": 4.5
                  },
                  "by_seed": {
                    "6": -1.0,
                    "7": -6.333333333333333
                  },
                  "mean": -3.6666666666666665
                },
                "within_blocked_Q-W": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.5,
                    "1": 4.0,
                    "2": -3.0,
                    "3": -9.0,
                    "4": 6.5,
                    "5": 9.0,
                    "6": 5.5,
                    "7": 3.0,
                    "8": -7.5
                  },
                  "by_seed": {
                    "6": 0.1111111111111111,
                    "7": 1.0
                  },
                  "mean": 0.5555555555555556
                },
                "within_blocked_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.5,
                    "1": -0.5,
                    "2": -8.0,
                    "3": -0.5,
                    "4": -0.5,
                    "5": 1.0,
                    "6": 0.5,
                    "7": -5.5,
                    "8": 8.0
                  },
                  "by_seed": {
                    "6": -1.1111111111111112,
                    "7": -0.8888888888888888
                  },
                  "mean": -1.0
                },
                "within_blocked_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.5,
                    "1": -13.0,
                    "2": 2.0,
                    "3": -1.5,
                    "4": -6.5,
                    "5": -1.5,
                    "6": -27.0,
                    "7": -6.0,
                    "8": 12.0
                  },
                  "by_seed": {
                    "6": -1.1111111111111112,
                    "7": -7.333333333333333
                  },
                  "mean": -4.222222222222222
                },
                "within_correct_Q-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.5,
                    "1": 4.5,
                    "2": -2.0,
                    "3": -4.5,
                    "4": -7.5,
                    "5": -1.0,
                    "6": 7.0,
                    "7": 5.0,
                    "8": 13.0
                  },
                  "by_seed": {
                    "6": 0.6666666666666666,
                    "7": 2.4444444444444446
                  },
                  "mean": 1.5555555555555556
                },
                "within_correct_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -11.5,
                    "1": -4.0,
                    "2": -11.5,
                    "3": -0.5,
                    "4": 17.0,
                    "5": 16.5,
                    "6": 3.0,
                    "7": -11.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "6": 4.111111111111111,
                    "7": -5.666666666666667
                  },
                  "mean": -0.7777777777777778
                },
                "within_correct_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0,
                    "1": -6.0,
                    "2": -5.5,
                    "3": -1.0,
                    "4": -7.5,
                    "5": 9.0,
                    "6": -4.0,
                    "7": -4.0,
                    "8": 10.5
                  },
                  "by_seed": {
                    "6": 2.7777777777777777,
                    "7": -5.111111111111111
                  },
                  "mean": -1.1666666666666667
                },
                "within_correct_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.5,
                    "1": 10.5,
                    "2": 3.5,
                    "3": -3.5,
                    "4": 0.0,
                    "5": -10.0,
                    "6": 11.0,
                    "7": 9.0,
                    "8": 2.5
                  },
                  "by_seed": {
                    "6": -2.111111111111111,
                    "7": 7.555555555555555
                  },
                  "mean": 2.7222222222222223
                },
                "within_correct_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -9.5,
                    "1": 2.0,
                    "2": -6.0,
                    "3": 0.5,
                    "4": 24.5,
                    "5": 7.5,
                    "6": 7.0,
                    "7": -7.5,
                    "8": -15.0
                  },
                  "by_seed": {
                    "6": 1.3333333333333333,
                    "7": -0.5555555555555556
                  },
                  "mean": 0.3888888888888889
                },
                "within_errors_saved_Q-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -9.0,
                    "1": 11.0,
                    "2": -0.5,
                    "3": 0.5,
                    "4": -9.0,
                    "5": 3.5,
                    "6": 3.5,
                    "7": 3.5,
                    "8": 9.5
                  },
                  "by_seed": {
                    "6": 0.4444444444444444,
                    "7": 2.4444444444444446
                  },
                  "mean": 1.4444444444444444
                },
                "within_errors_saved_Q-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -13.0,
                    "1": 4.5,
                    "2": -13.0,
                    "3": 3.0,
                    "4": 14.5,
                    "5": 12.5,
                    "6": -2.0,
                    "7": -9.5,
                    "8": -4.0
                  },
                  "by_seed": {
                    "6": 0.6666666666666666,
                    "7": -2.2222222222222223
                  },
                  "mean": -0.7777777777777778
                },
                "within_errors_saved_Q-W": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.0,
                    "1": 1.0,
                    "2": -4.0,
                    "3": 4.0,
                    "4": -6.0,
                    "5": 4.5,
                    "6": -3.0,
                    "7": -1.5,
                    "8": 8.0
                  },
                  "by_seed": {
                    "6": 1.5555555555555556,
                    "7": -1.7777777777777777
                  },
                  "mean": -0.1111111111111111
                },
                "within_errors_saved_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.0,
                    "1": 10.0,
                    "2": 3.5,
                    "3": -3.5,
                    "4": -3.0,
                    "5": -1.0,
                    "6": 6.5,
                    "7": 5.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "6": -1.1111111111111112,
                    "7": 4.222222222222222
                  },
                  "mean": 1.5555555555555556
                },
                "within_errors_saved_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -9.0,
                    "1": 3.5,
                    "2": -9.0,
                    "3": -1.0,
                    "4": 20.5,
                    "5": 8.0,
                    "6": 1.0,
                    "7": -8.0,
                    "8": -12.0
                  },
                  "by_seed": {
                    "6": -0.8888888888888888,
                    "7": -0.4444444444444444
                  },
                  "mean": -0.6666666666666666
                }
              },
              "selection_or_promotion": false
            }
          },
          "fit_count": 72,
          "fit_seal_sha256": "1033f1490a087104e3e1e05de4135c245eb4585fac890fd7308199bb01e9f38c",
          "hosts_sha256": "fc4228f7097a349a5f579b0e11cb16cfbc777f11786a28054009cb9d07c3c714",
          "intake_proof": {
            "analysis_receipt_sha256": "01c6228ec89ecfeab8f7d5a4421e134106db2e23f0fd522145bde736262e22af",
            "artifact_manifest_sha256": "0bd1e231cd733fb5bbd11607c977c264d9384f44da081223600f55eb4b967015",
            "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
            "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
            "transfer_bytes": 22916872,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-mixture-supervision-001-v1",
          "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "STOP_NO_WHOLE_UTILITY",
        "round_id": "mvcnet-mixture-supervision-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-mixture-supervision-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-mixture-supervision-001-v1",
      "round_id": "mvcnet-mixture-supervision-001-v1",
      "run": {
        "bundle_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-20T10:47:38.213055+00:00",
        "round_id": "mvcnet-mixture-supervision-001-v1",
        "run_prefix": "2026-12-20_mvcnet_mixture_supervision_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-20T10:50:14.865218+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-20T10:50:29.523212+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T10:50:46.556987+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
                "execution_seconds": 6.191163778305054,
                "queue_seconds": 7.635357141494751,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 13.826520919799805
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T10:52:00.454076+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
                "execution_seconds": 72.32651877403259,
                "queue_seconds": 15.374245166778564,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 87.70076394081116
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T15:01:27.069779+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
                "execution_seconds": 403.6395854949951,
                "queue_seconds": 15.374245166778564,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 419.0138306617737
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T15:12:10.755515+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
                "execution_seconds": 418.3049750328064,
                "queue_seconds": 25.355814695358276,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 443.6607897281647
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T15:13:28.889610+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
                "execution_seconds": 485.04625487327576,
                "queue_seconds": 36.74022054672241,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 521.7864754199982
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T17:22:01.625047+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
                "execution_seconds": 8197.986186504364,
                "queue_seconds": 36.74022054672241,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8234.726407051086
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T03:05:56.352561+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
                "execution_seconds": 43199.6300034523,
                "queue_seconds": 70.63918733596802,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 43270.26919078827
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T09:48:52.559430+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
                "execution_seconds": 52208.33565235138,
                "queue_seconds": 89.72881364822388,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 52298.0644659996
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-21T09:54:06.721135+00:00",
            "result": {
              "analysis_receipt_sha256": "01c6228ec89ecfeab8f7d5a4421e134106db2e23f0fd522145bde736262e22af",
              "artifact_manifest_sha256": "0bd1e231cd733fb5bbd11607c977c264d9384f44da081223600f55eb4b967015",
              "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
              "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
              "transfer_bytes": 22916872,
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
        "mvcnet_factorial_supervision_analysis": {
          "arm_pass": {
            "W": false
          },
          "check_count": 90,
          "contract_sha256": "0ed5a269ffbd23153e16072b428c6b0c7d45f77800571bc253613d9d04be5606",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "C": 58.82523148148148,
                "Cw": 59.92476851851852,
                "M4": 59.780092592592595,
                "P": 58.24652777777778,
                "W": 59.558256172839506
              },
              "arm_pass": {
                "W": false
              },
              "contrasts_pp": {
                "Cw-C": {
                  "by_person": {
                    "0": -4.774305555555555,
                    "1": 0.6076388888888888,
                    "2": -0.08680555555555555,
                    "3": 0.0,
                    "4": 14.23611111111111,
                    "5": -0.6076388888888888,
                    "6": 0.6944444444444444,
                    "7": -1.0416666666666667,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "8": 3.10570987654321,
                    "9": -0.9066358024691358
                  },
                  "largest_gain_person": 4,
                  "mean": 1.099537037037037,
                  "mean_excluding_largest_gain_person": -0.5425347222222222,
                  "new_correct": 625,
                  "new_wrong": 511
                },
                "P-C": {
                  "by_person": {
                    "0": 3.2118055555555554,
                    "1": -2.951388888888889,
                    "2": 2.2569444444444446,
                    "3": -2.0833333333333335,
                    "4": 3.90625,
                    "5": -3.5590277777777777,
                    "6": -11.71875,
                    "7": 2.2569444444444446,
                    "8": 3.4722222222222223
                  },
                  "by_seed": {
                    "8": 0.7908950617283951,
                    "9": -1.9483024691358024
                  },
                  "largest_gain_person": 4,
                  "mean": -0.5787037037037037,
                  "mean_excluding_largest_gain_person": -1.1393229166666667,
                  "new_correct": 885,
                  "new_wrong": 945
                },
                "W-C": {
                  "by_person": {
                    "0": -0.2604166666666667,
                    "1": 0.0,
                    "2": 0.4340277777777778,
                    "3": -1.9097222222222223,
                    "4": 12.413194444444445,
                    "5": -0.6076388888888888,
                    "6": -5.381944444444445,
                    "7": -0.5208333333333334,
                    "8": 2.4305555555555554
                  },
                  "by_seed": {
                    "8": 1.871141975308642,
                    "9": -0.4050925925925926
                  },
                  "largest_gain_person": 4,
                  "mean": 0.7330246913580247,
                  "mean_excluding_largest_gain_person": -0.7269965277777778,
                  "new_correct": 691,
                  "new_wrong": 615
                },
                "W-Cw": {
                  "by_person": {
                    "0": 4.513888888888889,
                    "1": -0.6076388888888888,
                    "2": 0.5208333333333334,
                    "3": -1.9097222222222223,
                    "4": -1.8229166666666667,
                    "5": 0.0,
                    "6": -6.076388888888889,
                    "7": 0.5208333333333334,
                    "8": 1.5625
                  },
                  "by_seed": {
                    "8": -1.2345679012345678,
                    "9": 0.5015432098765432
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 0,
                  "leave_one_out_pp": {
                    "0": -0.9765625,
                    "1": -0.3363715277777778,
                    "2": -0.4774305555555556,
                    "3": -0.1736111111111111,
                    "4": -0.18446180555555555,
                    "5": -0.4123263888888889,
                    "6": 0.3472222222222222,
                    "7": -0.4774305555555556,
                    "8": -0.6076388888888888
                  },
                  "mean": -0.36651234567901236,
                  "mean_excluding_largest_gain_person": -0.9765625,
                  "new_correct": 604,
                  "new_wrong": 642,
                  "people_harmed_10": [],
                  "people_harmed_5": [
                    6
                  ],
                  "person_bootstrap95": [
                    -2.2376543209876547,
                    1.3503086419753088
                  ],
                  "threshold_pp": 0.6
                },
                "W-M4": {
                  "by_person": {
                    "0": 3.5590277777777777,
                    "1": -0.9548611111111112,
                    "2": 0.8680555555555556,
                    "3": -1.5625,
                    "4": -1.1284722222222223,
                    "5": 0.6076388888888888,
                    "6": -4.340277777777778,
                    "7": 0.1736111111111111,
                    "8": 0.78125
                  },
                  "by_seed": {
                    "8": -0.5208333333333334,
                    "9": 0.07716049382716049
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 0,
                  "leave_one_out_pp": {
                    "0": -0.6944444444444444,
                    "1": -0.13020833333333334,
                    "2": -0.3580729166666667,
                    "3": -0.054253472222222224,
                    "4": -0.10850694444444445,
                    "5": -0.3255208333333333,
                    "6": 0.29296875,
                    "7": -0.2712673611111111,
                    "8": -0.3472222222222222
                  },
                  "mean": -0.22183641975308643,
                  "mean_excluding_largest_gain_person": -0.6944444444444444,
                  "new_correct": 550,
                  "new_wrong": 573,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -1.60108024691358,
                    1.099537037037037
                  ],
                  "threshold_pp": 1.0
                },
                "W-P": {
                  "by_person": {
                    "0": -3.4722222222222223,
                    "1": 2.951388888888889,
                    "2": -1.8229166666666667,
                    "3": 0.1736111111111111,
                    "4": 8.506944444444445,
                    "5": 2.951388888888889,
                    "6": 6.336805555555555,
                    "7": -2.7777777777777777,
                    "8": -1.0416666666666667
                  },
                  "by_seed": {
                    "8": 1.0802469135802468,
                    "9": 1.5432098765432098
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": true,
                    "minimum": true,
                    "seed_positive": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 4,
                  "leave_one_out_pp": {
                    "0": 1.9097222222222223,
                    "1": 1.1067708333333333,
                    "2": 1.7035590277777777,
                    "3": 1.4539930555555556,
                    "4": 0.4123263888888889,
                    "5": 1.1067708333333333,
                    "6": 0.68359375,
                    "7": 1.8229166666666667,
                    "8": 1.6059027777777777
                  },
                  "mean": 1.3117283950617284,
                  "mean_excluding_largest_gain_person": 0.4123263888888889,
                  "new_correct": 727,
                  "new_wrong": 591,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -1.109182098765432,
                    3.9544753086419746
                  ],
                  "threshold_pp": 0.0
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "C": {
                  "median_seconds": 494.56100000000004,
                  "observed_without_contention": 0
                },
                "Cw": {
                  "median_seconds": 510.95550000000003,
                  "observed_without_contention": 0
                },
                "M4": {
                  "median_seconds": 403.21500000000003,
                  "observed_without_contention": 0
                },
                "P": {
                  "median_seconds": 801.663,
                  "observed_without_contention": 0
                },
                "W": {
                  "median_seconds": 792.421,
                  "observed_without_contention": 0
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [
                  [
                    "fit-C-BNCI2014001-seed8-outer4",
                    1
                  ]
                ],
                "source_probes": {
                  "fit-C-BNCI2014001-seed8-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        4.759808507017506,
                        1.6068133894345438,
                        9.479014543458076,
                        3.1729320776808367
                      ],
                      "head_grad_cos": [
                        0.4066748889218164,
                        0.4554336934453349,
                        0.4695729276164373
                      ],
                      "loss_by_route": [
                        1.4456813335418701,
                        1.4293591976165771,
                        1.4340600967407227,
                        1.4031805992126465
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010633663507178426,
                        0.010851301020011306,
                        0.010387801099568605,
                        0.010850282153114676
                      ]
                    },
                    {
                      "affine_l2": [
                        0.259350448846817,
                        0.25221434235572815,
                        0.26993072032928467
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.028695356100797653,
                        0.03470601141452789,
                        0.03306113928556442
                      ],
                      "group_within_grad_l2": [
                        4.8769547680111005,
                        3.65529608250765,
                        5.781019458304449,
                        3.0201402831440136
                      ],
                      "head_grad_cos": [
                        0.5853564644063756,
                        0.5822369971017538,
                        0.5499871680743373
                      ],
                      "loss_by_route": [
                        1.0798259973526,
                        1.0760338306427002,
                        1.1355892419815063,
                        1.1144163608551025
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013607236323878169,
                        0.013869922142475843,
                        0.014387570030521601,
                        0.012396004516631365
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8369017243385315,
                        0.8012068867683411,
                        0.7989481687545776
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04468410462141037,
                        0.052834052592515945,
                        0.04042768105864525
                      ],
                      "group_within_grad_l2": [
                        8.274347094382737,
                        1.5136613784049606,
                        11.997000919423552,
                        1.7619852866900718
                      ],
                      "head_grad_cos": [
                        0.38921299198275017,
                        0.4741664270636626,
                        0.5090061556758705
                      ],
                      "loss_by_route": [
                        0.8119643926620483,
                        0.7516803741455078,
                        0.7966058254241943,
                        0.8213988542556763
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01370889731333591,
                        0.013128970575053245,
                        0.013759431429207325,
                        0.013079830838250928
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9168440699577332,
                        0.9150071144104004,
                        1.050108790397644
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.051919687539339066,
                        0.05693793296813965,
                        0.057575758546590805
                      ],
                      "group_within_grad_l2": [
                        8.525924534637502,
                        1.1396227539408341,
                        12.61931336878076,
                        1.3164671130332202
                      ],
                      "head_grad_cos": [
                        0.34901714096566583,
                        0.3338670069952183,
                        0.2857640475311883
                      ],
                      "loss_by_route": [
                        0.7408048510551453,
                        0.7271400094032288,
                        0.6956644058227539,
                        0.6032387018203735
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01472857518820092,
                        0.014656100538559258,
                        0.012355397222563624,
                        0.013826135778799653
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed8-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.43598203162389,
                        1.7203972508979137,
                        9.605174157262187,
                        3.119020610119489
                      ],
                      "head_grad_cos": [
                        0.41331799864656854,
                        0.4613588001482498,
                        0.4628371026575385
                      ],
                      "loss_by_route": [
                        1.4481182098388672,
                        1.4359501600265503,
                        1.4336903095245361,
                        1.3996963500976562
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010614791652187705,
                        0.01086449483409524,
                        0.010380644351243973,
                        0.010864539770409465
                      ]
                    },
                    {
                      "affine_l2": [
                        0.29217422008514404,
                        0.2833772301673889,
                        0.2944657504558563
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03377240523695946,
                        0.038150593638420105,
                        0.03480576351284981
                      ],
                      "group_within_grad_l2": [
                        4.481606463271857,
                        3.6462063446871023,
                        5.712162286262097,
                        2.922331092706109
                      ],
                      "head_grad_cos": [
                        0.597790970481836,
                        0.600048032136203,
                        0.6164390297209117
                      ],
                      "loss_by_route": [
                        1.0168254375457764,
                        0.9652568101882935,
                        1.0315861701965332,
                        1.025707721710205
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012703505111858249,
                        0.01272901869378984,
                        0.014513975533191115,
                        0.013790796045213938
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8378647565841675,
                        0.8516745567321777,
                        0.7643640041351318
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.052996911108493805,
                        0.058972474187612534,
                        0.053879398852586746
                      ],
                      "group_within_grad_l2": [
                        8.11009217725527,
                        1.2770434398169974,
                        11.184459674471062,
                        1.859009783365153
                      ],
                      "head_grad_cos": [
                        0.42929231895077186,
                        0.36810391832188205,
                        0.4568813888069997
                      ],
                      "loss_by_route": [
                        0.7539925575256348,
                        0.7252762913703918,
                        0.7853842973709106,
                        0.6977145671844482
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01262014708481729,
                        0.011189485841896385,
                        0.012311783619225025,
                        0.012529315543361008
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8215360045433044,
                        0.7733333706855774,
                        0.7769449353218079
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05676627531647682,
                        0.059846196323633194,
                        0.0568777360022068
                      ],
                      "group_within_grad_l2": [
                        7.0374915374927225,
                        1.033772955705188,
                        9.915119144100125,
                        1.1409561376485946
                      ],
                      "head_grad_cos": [
                        0.25414172049810335,
                        0.25703986005352686,
                        0.27358805040468637
                      ],
                      "loss_by_route": [
                        0.6110149621963501,
                        0.6406959891319275,
                        0.6395254731178284,
                        0.5791821479797363
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012236516355187632,
                        0.01261192187666893,
                        0.012777229072526097,
                        0.01470840798356221
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed8-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.499013509399286,
                        1.701262714788931,
                        9.791556083283117,
                        2.918391244944756
                      ],
                      "head_grad_cos": [
                        0.3794522030530013,
                        0.4187675806649309,
                        0.43478432419839624
                      ],
                      "loss_by_route": [
                        1.4346320629119873,
                        1.4269222021102905,
                        1.4287959337234497,
                        1.4057512283325195
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010665850946679711,
                        0.010918290354311466,
                        0.010428781621158123,
                        0.010924697970040143
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2513618767261505,
                        0.2814265191555023,
                        0.2940725088119507
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03392685949802399,
                        0.044023677706718445,
                        0.04057924076914787
                      ],
                      "group_within_grad_l2": [
                        5.401172968366016,
                        2.9946744259284137,
                        7.730006242373263,
                        3.0677222684781134
                      ],
                      "head_grad_cos": [
                        0.5593693383806402,
                        0.5489630942014257,
                        0.5553268648507719
                      ],
                      "loss_by_route": [
                        1.0743024349212646,
                        1.021331548690796,
                        1.0874558687210083,
                        1.0784943103790283
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013419169466942549,
                        0.013496624073013663,
                        0.01410770625807345,
                        0.013494999730028212
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7828673720359802,
                        0.8281295895576477,
                        0.735069990158081
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06212049350142479,
                        0.06316737085580826,
                        0.058348093181848526
                      ],
                      "group_within_grad_l2": [
                        7.72066818057386,
                        1.4835988549969468,
                        9.765878941544106,
                        1.5903289830789231
                      ],
                      "head_grad_cos": [
                        0.40533646803644674,
                        0.43837940472584985,
                        0.4720729529117434
                      ],
                      "loss_by_route": [
                        0.8310526609420776,
                        0.8147163391113281,
                        0.8030110597610474,
                        0.8016861081123352
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012715240503894165,
                        0.012818891904316843,
                        0.014626069460064173,
                        0.011960169395024423
                      ]
                    },
                    {
                      "affine_l2": [
                        0.797820508480072,
                        0.899146318435669,
                        0.8889405131340027
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06153497472405434,
                        0.06413765251636505,
                        0.06786399334669113
                      ],
                      "group_within_grad_l2": [
                        9.745963638717045,
                        1.0413588702406142,
                        9.541984032018046,
                        1.1935502039094237
                      ],
                      "head_grad_cos": [
                        0.3208222556937603,
                        0.3889331198560364,
                        0.3739319952914404
                      ],
                      "loss_by_route": [
                        0.6649175882339478,
                        0.6698154211044312,
                        0.6678836345672607,
                        0.6788744926452637
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014378513267729431,
                        0.012034098152071238,
                        0.014315631532554107,
                        0.01240548007262987
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed8-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.205806969516736,
                        1.8275346070582008,
                        10.67426216799912,
                        3.1719320765752377
                      ],
                      "head_grad_cos": [
                        0.409052954170302,
                        0.4689622917318866,
                        0.47568181507349644
                      ],
                      "loss_by_route": [
                        1.430670976638794,
                        1.4277477264404297,
                        1.427780032157898,
                        1.3886404037475586
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010650714277289808,
                        0.010873786406591535,
                        0.010382157051935792,
                        0.010871145990677178
                      ]
                    },
                    {
                      "affine_l2": [
                        0.27465298771858215,
                        0.29871171712875366,
                        0.2932021915912628
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.031130298972129822,
                        0.03851830214262009,
                        0.03615988790988922
                      ],
                      "group_within_grad_l2": [
                        6.312258278000816,
                        3.3849311725890567,
                        6.667933552837942,
                        2.778658109182722
                      ],
                      "head_grad_cos": [
                        0.5896730943011171,
                        0.5522109645287936,
                        0.5801646056119756
                      ],
                      "loss_by_route": [
                        0.9731436371803284,
                        1.0111587047576904,
                        1.0507670640945435,
                        1.0134257078170776
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011517831706441939,
                        0.013321508304215968,
                        0.014327950775623322,
                        0.013851496230927296
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7248684167861938,
                        0.7815022468566895,
                        0.7352238297462463
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05061686784029007,
                        0.05361081287264824,
                        0.05207620561122894
                      ],
                      "group_within_grad_l2": [
                        7.409933052735525,
                        1.25452481629106,
                        8.737212522654797,
                        1.5092385291839578
                      ],
                      "head_grad_cos": [
                        0.27940468893620307,
                        0.25537867400037717,
                        0.34905399265478076
                      ],
                      "loss_by_route": [
                        0.7378233075141907,
                        0.7162526249885559,
                        0.6609652638435364,
                        0.6072563529014587
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010738841316197067,
                        0.012263215729035437,
                        0.012226855556946248,
                        0.012557828798890114
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8330774307250977,
                        0.8181095719337463,
                        0.7882475256919861
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05328606814146042,
                        0.047291647642850876,
                        0.04591674357652664
                      ],
                      "group_within_grad_l2": [
                        7.227336977134978,
                        0.8907626400328446,
                        6.575979027153635,
                        0.7953830033794628
                      ],
                      "head_grad_cos": [
                        0.21955953590488803,
                        0.22848957270712783,
                        0.22584010265937998
                      ],
                      "loss_by_route": [
                        0.5287220478057861,
                        0.500128448009491,
                        0.5806155204772949,
                        0.5148888826370239
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013218809734098613,
                        0.014602558687329292,
                        0.013946210965514183,
                        0.014115613885223866
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed8-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        337988011777685.7,
                        1.833819297730413,
                        716987709048.525,
                        3.300559904298746
                      ],
                      "head_grad_cos": [
                        0.43222397483066605,
                        0.4917228767206899,
                        0.4715970927070284
                      ],
                      "loss_by_route": [
                        1.4305040836334229,
                        1.4256895780563354,
                        1.426546335220337,
                        1.3886513710021973
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01059455773793161,
                        0.010814841603860259,
                        0.010342215653508902,
                        0.010852324543520808
                      ]
                    },
                    {
                      "affine_l2": [
                        0.23831696808338165,
                        0.247501939535141,
                        0.2566346824169159
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.4359896183013916,
                        0.15961961448192596,
                        0.16056346893310547
                      ],
                      "group_within_grad_l2": [
                        1.8516320172135405,
                        1.751329212450594,
                        2.0397292499003576,
                        2.2200164566214022
                      ],
                      "head_grad_cos": [
                        0.4473087645803795,
                        0.48622737252840903,
                        0.450513892647185
                      ],
                      "loss_by_route": [
                        1.3898277282714844,
                        1.3862524032592773,
                        1.4132230281829834,
                        1.3856990337371826
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01014365116134286,
                        0.007930702529847622,
                        0.013049814384430647,
                        0.009853154886513948
                      ]
                    },
                    {
                      "affine_l2": [
                        0.858195424079895,
                        0.8862770795822144,
                        0.9048246145248413
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.40408775210380554,
                        0.42201778292655945,
                        0.38918304443359375
                      ],
                      "group_within_grad_l2": [
                        0.3633898718658202,
                        0.85293878293296,
                        0.9423724855268837,
                        2.695705745878708
                      ],
                      "head_grad_cos": [
                        0.6049697274123729,
                        0.5779829641703008,
                        0.6235453475528602
                      ],
                      "loss_by_route": [
                        1.3792985677719116,
                        1.3879761695861816,
                        1.3728383779525757,
                        1.393759846687317
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.008079359773546457,
                        0.008211938664317131,
                        0.008141907397657633,
                        0.008191368542611599
                      ]
                    },
                    {
                      "affine_l2": [
                        1.1657084226608276,
                        1.1747190952301025,
                        1.220866322517395
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.22133700549602509,
                        0.22554835677146912,
                        0.21943990886211395
                      ],
                      "group_within_grad_l2": [
                        0.29027065155254,
                        1.3836076090121319,
                        0.11721032654153087,
                        0.9340614601907624
                      ],
                      "head_grad_cos": [
                        0.3753715628792432,
                        0.46606592369946415,
                        0.41422579814839117
                      ],
                      "loss_by_route": [
                        1.384284257888794,
                        1.39585280418396,
                        1.3729510307312012,
                        1.3781224489212036
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.0106541559798643,
                        0.010097237303853035,
                        0.008282518945634365,
                        0.008147084154188633
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed8-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.458167313047828,
                        1.7345951413060339,
                        11.234489602385052,
                        3.3632257952296696
                      ],
                      "head_grad_cos": [
                        0.4204634392943042,
                        0.48344741962484783,
                        0.44913411074984094
                      ],
                      "loss_by_route": [
                        1.425719976425171,
                        1.421919584274292,
                        1.4252381324768066,
                        1.3833633661270142
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010687536327168345,
                        0.010898144915699959,
                        0.010409895330667496,
                        0.01091816439293325
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2618364989757538,
                        0.298913836479187,
                        0.28752124309539795
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.031169896945357323,
                        0.03989001363515854,
                        0.03502889722585678
                      ],
                      "group_within_grad_l2": [
                        5.971594937433746,
                        2.822619467345627,
                        7.118041697490663,
                        2.662134381523016
                      ],
                      "head_grad_cos": [
                        0.4901908705844324,
                        0.4906846120442657,
                        0.5205760213017269
                      ],
                      "loss_by_route": [
                        0.9825141429901123,
                        0.9954065084457397,
                        0.9915175437927246,
                        0.9810104966163635
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013595311436802149,
                        0.014186436077579856,
                        0.014372889185324311,
                        0.014242830511648208
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6959564089775085,
                        0.7281168103218079,
                        0.7348081469535828
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05467265099287033,
                        0.0551469661295414,
                        0.0557902455329895
                      ],
                      "group_within_grad_l2": [
                        12.277541663752139,
                        1.2882003798363506,
                        7.78462081757344,
                        1.0198590412583444
                      ],
                      "head_grad_cos": [
                        0.43669369490113275,
                        0.34781811043393446,
                        0.3083107388307136
                      ],
                      "loss_by_route": [
                        0.6497220396995544,
                        0.6006487607955933,
                        0.5873211622238159,
                        0.583967924118042
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013684526202268898,
                        0.012632887810468674,
                        0.013041276019066572,
                        0.014547323322403827
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8116883635520935,
                        0.8324453234672546,
                        0.7567422389984131
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.04944135993719101,
                        0.05020451173186302,
                        0.05332111939787865
                      ],
                      "group_within_grad_l2": [
                        12.714085327738967,
                        1.1970769393534462,
                        11.330175911820584,
                        1.0698057778919214
                      ],
                      "head_grad_cos": [
                        0.2769684987561385,
                        0.3399704043365897,
                        0.3171160166539459
                      ],
                      "loss_by_route": [
                        0.4835525155067444,
                        0.4571988582611084,
                        0.5448549389839172,
                        0.46845173835754395
                      ],
                      "reconstructed_loss_error": 1.1920928955078125e-07,
                      "route_common_abs": [
                        0.013645540209836327,
                        0.011501824716106057,
                        0.012004740070551634,
                        0.014500024881272111
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed8-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.418760870912278,
                        1.7140740324765082,
                        10.595773603770727,
                        3.151997896266472
                      ],
                      "head_grad_cos": [
                        0.3815706896119847,
                        0.45895356274390775,
                        0.4264591026355649
                      ],
                      "loss_by_route": [
                        1.4068453311920166,
                        1.424006700515747,
                        1.4296047687530518,
                        1.3874645233154297
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01105167344212532,
                        0.010777011048048735,
                        0.010271447710692883,
                        0.010772752575576305
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2866940498352051,
                        0.27077144384384155,
                        0.3058307468891144
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.032737571746110916,
                        0.03801526501774788,
                        0.043099138885736465
                      ],
                      "group_within_grad_l2": [
                        5.052087437302062,
                        2.834375661050374,
                        7.555001482393469,
                        3.079618189587712
                      ],
                      "head_grad_cos": [
                        0.5716412525701458,
                        0.5626279362191169,
                        0.5608971796747233
                      ],
                      "loss_by_route": [
                        1.037323236465454,
                        1.0461270809173584,
                        1.0647366046905518,
                        1.0611470937728882
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011692977277562022,
                        0.012111340183764696,
                        0.012894176761619747,
                        0.013327493099495769
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8623559474945068,
                        0.8527635931968689,
                        0.7976763844490051
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.055705685168504715,
                        0.05454259365797043,
                        0.05344121530652046
                      ],
                      "group_within_grad_l2": [
                        6.785044373246282,
                        1.2293065486630932,
                        6.989698544028518,
                        1.1628339803714478
                      ],
                      "head_grad_cos": [
                        0.3823671885630052,
                        0.36998235029577553,
                        0.35528962455405916
                      ],
                      "loss_by_route": [
                        0.6231497526168823,
                        0.6913089752197266,
                        0.5951429605484009,
                        0.5877244472503662
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01421271392609924,
                        0.014499777957098559,
                        0.011970684263360454,
                        0.01458504781476222
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9573508501052856,
                        0.9860861301422119,
                        0.8670443296432495
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05045735090970993,
                        0.04987514391541481,
                        0.05084451287984848
                      ],
                      "group_within_grad_l2": [
                        6.1635079222548175,
                        0.9837188067849348,
                        5.118946806426443,
                        0.777995255610319
                      ],
                      "head_grad_cos": [
                        0.3279324477289832,
                        0.36169134965500316,
                        0.27320522496778765
                      ],
                      "loss_by_route": [
                        0.48928186297416687,
                        0.5773397088050842,
                        0.612004280090332,
                        0.47796666622161865
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011982142314082012,
                        0.012062402591709542,
                        0.015496503066970035,
                        0.012365910923108459
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed8-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.812037364228501,
                        1.6384980467154735,
                        11.210604583158373,
                        3.2067727762954537
                      ],
                      "head_grad_cos": [
                        0.39167752280014095,
                        0.4465140488441744,
                        0.4012126811872052
                      ],
                      "loss_by_route": [
                        1.3966681957244873,
                        1.4170446395874023,
                        1.4336196184158325,
                        1.372957706451416
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011117716319859028,
                        0.01084629725664854,
                        0.010307155316695571,
                        0.010829701786860824
                      ]
                    },
                    {
                      "affine_l2": [
                        0.30629220604896545,
                        0.28138238191604614,
                        0.28848305344581604
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03630191460251808,
                        0.04034581780433655,
                        0.04326514154672623
                      ],
                      "group_within_grad_l2": [
                        5.92567694189388,
                        2.8810234436974422,
                        7.4632296511217975,
                        3.328003999119613
                      ],
                      "head_grad_cos": [
                        0.583737920756531,
                        0.5529990624263568,
                        0.537662203386339
                      ],
                      "loss_by_route": [
                        1.0915852785110474,
                        1.0275993347167969,
                        1.0560053586959839,
                        1.0604947805404663
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011861737933941185,
                        0.010908029042184353,
                        0.011196089908480644,
                        0.012463451130315661
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8781703114509583,
                        0.7258586883544922,
                        0.7310585975646973
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.047830164432525635,
                        0.057322874665260315,
                        0.05653485283255577
                      ],
                      "group_within_grad_l2": [
                        6.124645222326723,
                        1.4915438684834825,
                        7.085218486934279,
                        1.3465668146647878
                      ],
                      "head_grad_cos": [
                        0.3926848256558103,
                        0.38863182006850705,
                        0.42606705257325256
                      ],
                      "loss_by_route": [
                        0.6785906553268433,
                        0.696640133857727,
                        0.6321998834609985,
                        0.543432354927063
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01249495625961572,
                        0.014119451603619382,
                        0.013167997123673558,
                        0.012345600640401244
                      ]
                    },
                    {
                      "affine_l2": [
                        1.0165272951126099,
                        0.8147525191307068,
                        0.7992590069770813
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.04770638421177864,
                        0.04778683930635452,
                        0.04904445633292198
                      ],
                      "group_within_grad_l2": [
                        10.980738903872513,
                        1.3443152345556504,
                        7.786743709979177,
                        0.9235201745688265
                      ],
                      "head_grad_cos": [
                        0.24085943507989083,
                        0.20895814951177621,
                        0.28988511879653167
                      ],
                      "loss_by_route": [
                        0.6208751201629639,
                        0.6398748159408569,
                        0.8552578687667847,
                        0.5351000428199768
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013514512218534946,
                        0.015422425820247554,
                        0.01562493006071243,
                        0.013019688823987963
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed8-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.288857074595038,
                        1.6132278937484903,
                        11.556590076541957,
                        3.3306813641833806
                      ],
                      "head_grad_cos": [
                        0.41550271358204816,
                        0.4720248442691658,
                        0.44298090132863893
                      ],
                      "loss_by_route": [
                        1.3905088901519775,
                        1.4081224203109741,
                        1.4293231964111328,
                        1.371589183807373
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011380958836525679,
                        0.010542532661929727,
                        0.010275974636897445,
                        0.011206967756152153
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2953403890132904,
                        0.272965669631958,
                        0.25890955328941345
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03631521016359329,
                        0.042520809918642044,
                        0.03685751557350159
                      ],
                      "group_within_grad_l2": [
                        5.479898798391701,
                        3.921084992881023,
                        8.148097189089741,
                        3.448113266176915
                      ],
                      "head_grad_cos": [
                        0.6863217405550233,
                        0.603498824505196,
                        0.6246978249350981
                      ],
                      "loss_by_route": [
                        1.0819634199142456,
                        1.0809929370880127,
                        1.0980298519134521,
                        1.1113464832305908
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010677616694010794,
                        0.009669529856182635,
                        0.013116782443830743,
                        0.011793964426033199
                      ]
                    },
                    {
                      "affine_l2": [
                        0.870891273021698,
                        0.8698314428329468,
                        0.7380390763282776
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06043374910950661,
                        0.06287103146314621,
                        0.058708298951387405
                      ],
                      "group_within_grad_l2": [
                        12.445457574779022,
                        1.7572696957650946,
                        7.804616005624861,
                        1.2206273499263371
                      ],
                      "head_grad_cos": [
                        0.4284296339291042,
                        0.38174255530932943,
                        0.3857965645497452
                      ],
                      "loss_by_route": [
                        0.6430136561393738,
                        0.6188755035400391,
                        0.6431694030761719,
                        0.603499174118042
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015292800288079889,
                        0.01355579774826765,
                        0.014136587498796871,
                        0.012504135724157095
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7543188333511353,
                        0.9069889187812805,
                        0.780997633934021
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.04896096885204315,
                        0.05092131718993187,
                        0.049014829099178314
                      ],
                      "group_within_grad_l2": [
                        11.223919213928482,
                        1.4337313037552082,
                        13.277161495074385,
                        1.2668494223990787
                      ],
                      "head_grad_cos": [
                        0.22180992332664626,
                        0.20417396358989387,
                        0.14376210667396533
                      ],
                      "loss_by_route": [
                        0.6923049688339233,
                        0.6368842124938965,
                        0.626882791519165,
                        0.7168089151382446
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015070540190208703,
                        0.012070643715560436,
                        0.015003929380327463,
                        0.015200358531728853
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.039479687374956,
                        4.859177462060896,
                        8.932655707149328,
                        3.13332150861742
                      ],
                      "head_grad_cos": [
                        0.7146737455298768,
                        0.7241261244606886,
                        0.7328013141518352
                      ],
                      "loss_by_route": [
                        1.4532402753829956,
                        1.4837737083435059,
                        1.438840627670288,
                        1.467156171798706
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01140880724415183,
                        0.010509186889976263,
                        0.010039178421720862,
                        0.01079701678827405
                      ]
                    },
                    {
                      "affine_l2": [
                        0.26604682207107544,
                        0.26195916533470154,
                        0.26966166496276855
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03888270631432533,
                        0.03462373465299606,
                        0.037621717900037766
                      ],
                      "group_within_grad_l2": [
                        8.261897702239434,
                        3.058239778635662,
                        10.64475099166299,
                        3.2016611927179848
                      ],
                      "head_grad_cos": [
                        0.5957912807381771,
                        0.5721896557626236,
                        0.5910799999359847
                      ],
                      "loss_by_route": [
                        1.1963340044021606,
                        1.183976650238037,
                        1.0813233852386475,
                        1.1197954416275024
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010915198363363743,
                        0.01137841446325183,
                        0.012067149888025597,
                        0.012352817226201296
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7947232723236084,
                        0.6967292428016663,
                        0.8217043280601501
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.056255947798490524,
                        0.05267483741044998,
                        0.06266871094703674
                      ],
                      "group_within_grad_l2": [
                        9.488272816083093,
                        1.8822581311437507,
                        11.71815600040625,
                        2.330956573369888
                      ],
                      "head_grad_cos": [
                        0.4402424594693725,
                        0.5359114571635544,
                        0.46755001021571785
                      ],
                      "loss_by_route": [
                        0.6989085674285889,
                        0.7634224891662598,
                        0.7849773168563843,
                        0.8009471893310547
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010976661695167422,
                        0.01533082439266309,
                        0.01417121371923713,
                        0.012886609882116318
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8185924291610718,
                        0.7891315817832947,
                        0.7701392769813538
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05469493940472603,
                        0.05109654366970062,
                        0.056086644530296326
                      ],
                      "group_within_grad_l2": [
                        6.470296096290546,
                        1.315355078616241,
                        7.608544552882306,
                        1.326083211014556
                      ],
                      "head_grad_cos": [
                        0.3889848675655967,
                        0.46203219402675366,
                        0.4199452560936304
                      ],
                      "loss_by_route": [
                        0.7581475973129272,
                        0.6965007781982422,
                        0.6134175062179565,
                        0.6056731939315796
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014257489703595638,
                        0.014750183094292879,
                        0.013480992754921317,
                        0.013402846176177263
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.100312591760954,
                        4.41900512821496,
                        8.904404281255948,
                        3.2951500556482856
                      ],
                      "head_grad_cos": [
                        0.6847096665986545,
                        0.7001746360166585,
                        0.7055347511202716
                      ],
                      "loss_by_route": [
                        1.4478373527526855,
                        1.4895238876342773,
                        1.442692518234253,
                        1.4718554019927979
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010622152127325535,
                        0.010517913615331054,
                        0.010051647434011102,
                        0.010832339525222778
                      ]
                    },
                    {
                      "affine_l2": [
                        0.30730384588241577,
                        0.27870622277259827,
                        0.2780090570449829
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04607626423239708,
                        0.03706919774413109,
                        0.04101124033331871
                      ],
                      "group_within_grad_l2": [
                        6.667839220453898,
                        3.222801979762166,
                        10.373643946770622,
                        3.0181361125081625
                      ],
                      "head_grad_cos": [
                        0.565329164372145,
                        0.5390838758795182,
                        0.6087389380857235
                      ],
                      "loss_by_route": [
                        1.1262459754943848,
                        1.174638032913208,
                        1.1149702072143555,
                        1.1330249309539795
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011259138584136963,
                        0.011321741621941328,
                        0.012734388466924429,
                        0.01269355759723112
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7747290134429932,
                        0.744177520275116,
                        0.7898767590522766
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.060049694031476974,
                        0.06088707968592644,
                        0.05716283619403839
                      ],
                      "group_within_grad_l2": [
                        10.038084814687533,
                        1.9303485321782403,
                        12.06944337401042,
                        2.429072306825703
                      ],
                      "head_grad_cos": [
                        0.41972614808607567,
                        0.5351037888331611,
                        0.5116714685699104
                      ],
                      "loss_by_route": [
                        0.7481080293655396,
                        0.9069541692733765,
                        0.7590475082397461,
                        0.8138346672058105
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01318070141132921,
                        0.015442185325809987,
                        0.014973293524235487,
                        0.01222450181376189
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8104625940322876,
                        0.8827999830245972,
                        0.9002673029899597
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0566117949783802,
                        0.05586915835738182,
                        0.056130245327949524
                      ],
                      "group_within_grad_l2": [
                        6.89529923818849,
                        1.2080733270584723,
                        9.591304514060463,
                        1.6154483590400968
                      ],
                      "head_grad_cos": [
                        0.37023222906905195,
                        0.4615492763621534,
                        0.35355911109489707
                      ],
                      "loss_by_route": [
                        0.5852672457695007,
                        0.6111717820167542,
                        0.5587743520736694,
                        0.6992830038070679
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013523651286959648,
                        0.014827274077106267,
                        0.012526000384241343,
                        0.015137816894110756
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.425770403969523,
                        4.6603229683281,
                        9.704197439690864,
                        3.584667143274903
                      ],
                      "head_grad_cos": [
                        0.7217089623801419,
                        0.7368122133781108,
                        0.7351223114714646
                      ],
                      "loss_by_route": [
                        1.4449362754821777,
                        1.4846365451812744,
                        1.4286444187164307,
                        1.4661242961883545
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009840168990194798,
                        0.010617690393701196,
                        0.010124416556209326,
                        0.010914961341768503
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2693004906177521,
                        0.2785884439945221,
                        0.2601224482059479
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04094981402158737,
                        0.035458315163850784,
                        0.03440503776073456
                      ],
                      "group_within_grad_l2": [
                        4.926499529105997,
                        2.607455320502226,
                        7.857549173736811,
                        2.755974682578949
                      ],
                      "head_grad_cos": [
                        0.46572239321066655,
                        0.4420833773940903,
                        0.4419525061121183
                      ],
                      "loss_by_route": [
                        1.1274242401123047,
                        1.2237958908081055,
                        1.1513729095458984,
                        1.1505365371704102
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010454821167513728,
                        0.011346716899424791,
                        0.012657776474952698,
                        0.0117236272781156
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7735126614570618,
                        0.7227383255958557,
                        0.7658096551895142
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05754929780960083,
                        0.06159374490380287,
                        0.05837548151612282
                      ],
                      "group_within_grad_l2": [
                        9.994683452295707,
                        2.247085448683529,
                        8.131565760027591,
                        1.7296762240273444
                      ],
                      "head_grad_cos": [
                        0.3744154138616274,
                        0.3681865976911928,
                        0.40471087863762206
                      ],
                      "loss_by_route": [
                        0.7749546766281128,
                        0.8443918228149414,
                        0.7631852626800537,
                        0.7766297459602356
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01362080122999032,
                        0.01364175381604582,
                        0.012714464799501002,
                        0.013385106110945344
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9052527546882629,
                        0.8870749473571777,
                        0.8968807458877563
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06131920590996742,
                        0.0542248971760273,
                        0.06058155372738838
                      ],
                      "group_within_grad_l2": [
                        7.183803364270212,
                        1.4332455397867494,
                        9.305704731248186,
                        1.4554592507010387
                      ],
                      "head_grad_cos": [
                        0.27563775181859046,
                        0.2745226407139407,
                        0.39373718332762053
                      ],
                      "loss_by_route": [
                        0.6556259989738464,
                        0.6743435263633728,
                        0.590056300163269,
                        0.6906729936599731
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01382993464358151,
                        0.015126453014090657,
                        0.015171767133447034,
                        0.015345417972071118
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.418776991657241,
                        4.487691118686622,
                        11.254070684163338,
                        3.4487060917696826
                      ],
                      "head_grad_cos": [
                        0.703999126451128,
                        0.7229628194379354,
                        0.7205471999365349
                      ],
                      "loss_by_route": [
                        1.4494709968566895,
                        1.4838451147079468,
                        1.4363555908203125,
                        1.4668588638305664
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009805482113733888,
                        0.010534349363297224,
                        0.01029056217521429,
                        0.010856136213988066
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2773696780204773,
                        0.2704917788505554,
                        0.25824955105781555
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.040432583540678024,
                        0.03334634751081467,
                        0.03250906616449356
                      ],
                      "group_within_grad_l2": [
                        4.4817910939413546,
                        2.647359839105733,
                        12.011648825363585,
                        2.822061330639125
                      ],
                      "head_grad_cos": [
                        0.46365693579004313,
                        0.4166222298116498,
                        0.4818143264873125
                      ],
                      "loss_by_route": [
                        1.1124651432037354,
                        1.1997357606887817,
                        1.119272232055664,
                        1.1307048797607422
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011599596589803696,
                        0.011916350806131959,
                        0.011887817759998143,
                        0.011969774728640914
                      ]
                    },
                    {
                      "affine_l2": [
                        0.905149519443512,
                        0.8118268251419067,
                        0.7822760343551636
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06116161495447159,
                        0.0660022646188736,
                        0.05511859804391861
                      ],
                      "group_within_grad_l2": [
                        8.873730418891773,
                        2.1385672918434153,
                        7.412875211924515,
                        1.488711383395147
                      ],
                      "head_grad_cos": [
                        0.45974649212923974,
                        0.5521753172980407,
                        0.4431246877325379
                      ],
                      "loss_by_route": [
                        0.7204731702804565,
                        0.7063655257225037,
                        0.7064924240112305,
                        0.7021648287773132
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013341408368432894,
                        0.01428818580461666,
                        0.01314818294486031,
                        0.013727798475883901
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7825236916542053,
                        0.9646963477134705,
                        0.8811449408531189
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.056412484496831894,
                        0.048665616661310196,
                        0.05889228358864784
                      ],
                      "group_within_grad_l2": [
                        7.942804379564132,
                        1.5115103907968779,
                        10.082372536569958,
                        1.6342846217622495
                      ],
                      "head_grad_cos": [
                        0.4685953866993585,
                        0.398503842033462,
                        0.46298071173212674
                      ],
                      "loss_by_route": [
                        0.6366663575172424,
                        0.6267362833023071,
                        0.5414215922355652,
                        0.726003885269165
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014588073710910976,
                        0.014666127448435873,
                        0.014149996917694807,
                        0.015526979164860677
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.649814810274222,
                        4.3028442139114516,
                        9.176034781884379,
                        3.329091628542398
                      ],
                      "head_grad_cos": [
                        0.6883071532979196,
                        0.705173254287233,
                        0.7047077019562318
                      ],
                      "loss_by_route": [
                        1.4362059831619263,
                        1.4677937030792236,
                        1.4354581832885742,
                        1.457033634185791
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.0097695286385715,
                        0.010499199386686087,
                        0.010245035402476788,
                        0.010809413623064756
                      ]
                    },
                    {
                      "affine_l2": [
                        0.28101062774658203,
                        0.26501157879829407,
                        0.2426503449678421
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04233027249574661,
                        0.034781280905008316,
                        0.031120408326387405
                      ],
                      "group_within_grad_l2": [
                        4.539879697958028,
                        2.5236523091305045,
                        6.27725491518557,
                        2.7250900044325688
                      ],
                      "head_grad_cos": [
                        0.4269795411955946,
                        0.4247350969552238,
                        0.4295911410667349
                      ],
                      "loss_by_route": [
                        1.1151281595230103,
                        1.2246832847595215,
                        1.1463878154754639,
                        1.1495399475097656
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010948517126962543,
                        0.01245500857476145,
                        0.012312368722632527,
                        0.011231729527935386
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7666986584663391,
                        0.7886618375778198,
                        0.7707253694534302
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06464070826768875,
                        0.06717658042907715,
                        0.060085661709308624
                      ],
                      "group_within_grad_l2": [
                        9.697562437256702,
                        2.0360620595266052,
                        9.54996944208378,
                        1.4684727109158866
                      ],
                      "head_grad_cos": [
                        0.2917544082008082,
                        0.34521523516936076,
                        0.4018035331574456
                      ],
                      "loss_by_route": [
                        0.8105539083480835,
                        0.7641185522079468,
                        0.7233302593231201,
                        0.9480701684951782
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015235036950528524,
                        0.0153437379603929,
                        0.012993017342523672,
                        0.01461344436120271
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8482021689414978,
                        0.9296785593032837,
                        0.8906190395355225
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05616924539208412,
                        0.05176842212677002,
                        0.05938740819692612
                      ],
                      "group_within_grad_l2": [
                        8.922989291610422,
                        1.0293286936971602,
                        8.850696660479175,
                        1.4099263182146395
                      ],
                      "head_grad_cos": [
                        0.3389934590500422,
                        0.28026533592006664,
                        0.4491105521429938
                      ],
                      "loss_by_route": [
                        0.5886080265045166,
                        0.5943316221237183,
                        0.5331823229789734,
                        0.5947824120521545
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01286335670738481,
                        0.011211122386157513,
                        0.013071216206299141,
                        0.012762922844558489
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.213298585842881,
                        4.252647234903474,
                        10.133661248068353,
                        3.1879480351409155
                      ],
                      "head_grad_cos": [
                        0.6640927709335471,
                        0.6798288829311736,
                        0.6822986831659161
                      ],
                      "loss_by_route": [
                        1.4301114082336426,
                        1.4545009136199951,
                        1.428342342376709,
                        1.44551682472229
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009873834438621998,
                        0.010628552176058292,
                        0.010339386761188507,
                        0.011006962740793824
                      ]
                    },
                    {
                      "affine_l2": [
                        0.29149794578552246,
                        0.2741190195083618,
                        0.2513309717178345
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04091927781701088,
                        0.03460848331451416,
                        0.031197398900985718
                      ],
                      "group_within_grad_l2": [
                        6.903787537311829,
                        2.287214814511182,
                        6.693271907880994,
                        2.512787935351086
                      ],
                      "head_grad_cos": [
                        0.4069995157715469,
                        0.3574711561529754,
                        0.4160319704202745
                      ],
                      "loss_by_route": [
                        1.0529377460479736,
                        1.1618212461471558,
                        1.1083149909973145,
                        1.1008013486862183
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011388447717763484,
                        0.012036895146593451,
                        0.0114621187094599,
                        0.011069718282669783
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8618091344833374,
                        0.8202583193778992,
                        0.7439059615135193
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05553615465760231,
                        0.060961201786994934,
                        0.05370431765913963
                      ],
                      "group_within_grad_l2": [
                        14.853223603538517,
                        2.370458797439356,
                        10.656378778978004,
                        1.9319414463759605
                      ],
                      "head_grad_cos": [
                        0.41874305475919243,
                        0.5571710085191641,
                        0.5649315175357892
                      ],
                      "loss_by_route": [
                        0.8945008516311646,
                        0.9472701549530029,
                        0.7396907806396484,
                        0.9245873093605042
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015591590899957042,
                        0.015608479479169546,
                        0.012526004109531641,
                        0.01561598834572231
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7487486004829407,
                        0.8252734541893005,
                        0.7069743275642395
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.049029432237148285,
                        0.04244941845536232,
                        0.0536700002849102
                      ],
                      "group_within_grad_l2": [
                        7.20504534540155,
                        1.4112435148307487,
                        8.922236047139776,
                        1.676827015994711
                      ],
                      "head_grad_cos": [
                        0.42474048869617376,
                        0.5082998727640073,
                        0.5215064816094938
                      ],
                      "loss_by_route": [
                        0.5289828777313232,
                        0.605912446975708,
                        0.608006477355957,
                        0.6102277040481567
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.00994927913416177,
                        0.01401541365692438,
                        0.012717743054963648,
                        0.014468205936282175
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.564247372711283,
                        4.119778569842965,
                        9.243406537780073,
                        2.85172179756676
                      ],
                      "head_grad_cos": [
                        0.6331420359571347,
                        0.6570166982712319,
                        0.6583067170218633
                      ],
                      "loss_by_route": [
                        1.428267002105713,
                        1.4525034427642822,
                        1.4271842241287231,
                        1.4415168762207031
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009823208209127188,
                        0.011390582309104502,
                        0.010283837793394923,
                        0.01090147066861391
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2572915256023407,
                        0.24170726537704468,
                        0.24570561945438385
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04008522629737854,
                        0.033104464411735535,
                        0.031315531581640244
                      ],
                      "group_within_grad_l2": [
                        4.288278882810523,
                        2.972397900968208,
                        7.142882210999673,
                        2.665692616666292
                      ],
                      "head_grad_cos": [
                        0.4012383960897693,
                        0.42611156150415946,
                        0.45019442663589765
                      ],
                      "loss_by_route": [
                        1.1878080368041992,
                        1.3022222518920898,
                        1.212117314338684,
                        1.243173360824585
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013420225586742163,
                        0.013002763036638498,
                        0.012131970492191613,
                        0.012247376143932343
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7257242798805237,
                        0.798413097858429,
                        0.7869685292243958
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05259649083018303,
                        0.05437628552317619,
                        0.0564727745950222
                      ],
                      "group_within_grad_l2": [
                        9.988228080106929,
                        1.8645144385064938,
                        10.44975535543259,
                        2.49603860740778
                      ],
                      "head_grad_cos": [
                        0.563677037278684,
                        0.5610306483928857,
                        0.5125564355103089
                      ],
                      "loss_by_route": [
                        0.8108808994293213,
                        0.8754712343215942,
                        0.7377158403396606,
                        0.8727580308914185
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015323685149269295,
                        0.014101674700214062,
                        0.01244514063000679,
                        0.014751068535485246
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8625122308731079,
                        0.840959370136261,
                        0.8621004223823547
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.047967780381441116,
                        0.05159297585487366,
                        0.05193612724542618
                      ],
                      "group_within_grad_l2": [
                        6.157717397232574,
                        1.5256620873319173,
                        7.464994215552339,
                        1.452296553792787
                      ],
                      "head_grad_cos": [
                        0.5351579128281123,
                        0.3666333947116346,
                        0.45942211993794035
                      ],
                      "loss_by_route": [
                        0.6321744918823242,
                        0.6274453401565552,
                        0.6082439422607422,
                        0.6133668422698975
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012583571951836348,
                        0.014494444243609905,
                        0.010894252322032116,
                        0.015091279055923223
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.868478606712403,
                        3.8834930163831123,
                        10.616549218313665,
                        3.0586103574855805
                      ],
                      "head_grad_cos": [
                        0.5962426558256805,
                        0.6212687728818469,
                        0.6287089320901127
                      ],
                      "loss_by_route": [
                        1.4570858478546143,
                        1.468634843826294,
                        1.4420175552368164,
                        1.4542601108551025
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009878515731543303,
                        0.011569107184186578,
                        0.010495799593627453,
                        0.010982441250234842
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2689879238605499,
                        0.2640147805213928,
                        0.2721322178840637
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.038675084710121155,
                        0.03161315619945526,
                        0.030517956241965294
                      ],
                      "group_within_grad_l2": [
                        5.3357001574815,
                        2.8610543826381267,
                        6.5297200032748455,
                        2.6992014321250735
                      ],
                      "head_grad_cos": [
                        0.43572296269561966,
                        0.41543965655050735,
                        0.4607073313020622
                      ],
                      "loss_by_route": [
                        1.275780439376831,
                        1.276332139968872,
                        1.2175452709197998,
                        1.2268309593200684
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014693547040224075,
                        0.01186360651627183,
                        0.012192592315841466,
                        0.012101776839699596
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7280377149581909,
                        0.7552580237388611,
                        0.788107693195343
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05532294139266014,
                        0.06404107064008713,
                        0.06138068065047264
                      ],
                      "group_within_grad_l2": [
                        10.698144740887328,
                        1.8249039037138304,
                        10.814052771478025,
                        2.098401652189637
                      ],
                      "head_grad_cos": [
                        0.4919537867720518,
                        0.5208925310774056,
                        0.527777454394408
                      ],
                      "loss_by_route": [
                        0.8609644174575806,
                        0.8594442009925842,
                        0.7558821439743042,
                        0.8019144535064697
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01547771134028153,
                        0.013126500882208347,
                        0.012998891063034534,
                        0.014128518872894347
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7966140508651733,
                        0.8340103626251221,
                        0.8072113990783691
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05086556449532509,
                        0.05570713058114052,
                        0.05231865495443344
                      ],
                      "group_within_grad_l2": [
                        10.025657117960279,
                        2.0640557211632427,
                        9.260637599464983,
                        1.3230198389019927
                      ],
                      "head_grad_cos": [
                        0.5830837678313339,
                        0.30618410413517905,
                        0.6650573393239337
                      ],
                      "loss_by_route": [
                        0.6761760711669922,
                        0.8124558329582214,
                        0.7478275299072266,
                        0.6578483581542969
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015361729445430683,
                        0.015073047376063187,
                        0.015343282653020651,
                        0.015071078390917592
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed9-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.359131850206621,
                        3.8781564966194524,
                        12.007984410304388,
                        3.083358429335722
                      ],
                      "head_grad_cos": [
                        0.5995024486942714,
                        0.6322016175899365,
                        0.6397065191202496
                      ],
                      "loss_by_route": [
                        1.462017297744751,
                        1.4971309900283813,
                        1.4660526514053345,
                        1.4734132289886475
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009855507872998714,
                        0.011598598212003708,
                        0.010486083570867777,
                        0.011042567202821374
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2637794315814972,
                        0.2679153084754944,
                        0.2663789391517639
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03539241850376129,
                        0.033392712473869324,
                        0.0303528793156147
                      ],
                      "group_within_grad_l2": [
                        5.742868703786362,
                        2.733727762556559,
                        6.448977715357175,
                        3.0907823888247665
                      ],
                      "head_grad_cos": [
                        0.45960296749787216,
                        0.3990441172200595,
                        0.4309117634848837
                      ],
                      "loss_by_route": [
                        1.2468538284301758,
                        1.2674922943115234,
                        1.2351628541946411,
                        1.2415413856506348
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013393053610343486,
                        0.011698777205310762,
                        0.012941787019371986,
                        0.012666329392232
                      ]
                    },
                    {
                      "affine_l2": [
                        0.870427131652832,
                        0.780998945236206,
                        0.8155471682548523
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06640772521495819,
                        0.06763603538274765,
                        0.06336008757352829
                      ],
                      "group_within_grad_l2": [
                        9.940866157093614,
                        2.04270924101806,
                        12.774685425129134,
                        2.2611041627397004
                      ],
                      "head_grad_cos": [
                        0.46742589317299194,
                        0.5425148528781951,
                        0.43337300438255355
                      ],
                      "loss_by_route": [
                        0.7963618040084839,
                        0.9642289280891418,
                        0.8976898789405823,
                        0.8354828357696533
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014589221653295681,
                        0.015615891851325614,
                        0.015624122490407899,
                        0.014217393738363171
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8194636702537537,
                        0.9489637613296509,
                        0.8188578486442566
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05239657312631607,
                        0.0670914277434349,
                        0.06218012049794197
                      ],
                      "group_within_grad_l2": [
                        9.330590041669387,
                        1.5871926815532291,
                        10.800016214792553,
                        1.7569037819826518
                      ],
                      "head_grad_cos": [
                        0.6744252189880615,
                        0.5553032365518789,
                        0.552995576677088
                      ],
                      "loss_by_route": [
                        0.8165650367736816,
                        0.7257144451141357,
                        0.7024890184402466,
                        0.703761637210846
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014037803550309036,
                        0.015157553913013544,
                        0.014708494561368468,
                        0.01362459962547291
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        4.9326125451063305,
                        1.8389994208496818,
                        10.509738538415323,
                        3.467335698397335
                      ],
                      "head_grad_cos": [
                        0.40667488680564445,
                        0.4554336900805638,
                        0.4695729232778929
                      ],
                      "loss_by_route": [
                        3.614203453063965,
                        0.7146795988082886,
                        0.7170300483703613,
                        0.7015902996063232
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.026584158884361386,
                        0.005425650510005653,
                        0.005193900549784303,
                        0.005425141076557338
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2744028568267822,
                        0.2966500520706177,
                        0.2861981689929962
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03325336053967476,
                        0.040014345198869705,
                        0.03274758905172348
                      ],
                      "group_within_grad_l2": [
                        7.2691243636346226,
                        3.68539915286716,
                        7.567475429135894,
                        3.1338066675710183
                      ],
                      "head_grad_cos": [
                        0.5577629143574365,
                        0.5393598832743753,
                        0.5682178255051217
                      ],
                      "loss_by_route": [
                        2.72843074798584,
                        0.5297486186027527,
                        0.5537775754928589,
                        0.5621684193611145
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03711633966304362,
                        0.007051960099488497,
                        0.006787852558773011,
                        0.006904971116455272
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8186318278312683,
                        0.770007848739624,
                        0.7021897435188293
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0517413355410099,
                        0.052507951855659485,
                        0.0486302450299263
                      ],
                      "group_within_grad_l2": [
                        8.06534152762359,
                        1.470582423831247,
                        11.346975054645709,
                        2.0152359545874448
                      ],
                      "head_grad_cos": [
                        0.2837780977361201,
                        0.40488118635893844,
                        0.3971153997510478
                      ],
                      "loss_by_route": [
                        2.0940136909484863,
                        0.35739049315452576,
                        0.36299988627433777,
                        0.38953930139541626
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03238105261698365,
                        0.006778263016049353,
                        0.005916712776524946,
                        0.006530443326482782
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7543792724609375,
                        0.7526103854179382,
                        0.7855745553970337
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05746639147400856,
                        0.058584656566381454,
                        0.05505983158946037
                      ],
                      "group_within_grad_l2": [
                        8.8421631110756,
                        1.5508569672419832,
                        17.909209579145198,
                        1.5689521300546188
                      ],
                      "head_grad_cos": [
                        0.41681581804735757,
                        0.5363688673232635,
                        0.4217903539656654
                      ],
                      "loss_by_route": [
                        1.9247632026672363,
                        0.35504668951034546,
                        0.389043927192688,
                        0.343864381313324
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.03405978242881247,
                        0.007101025199517608,
                        0.006660879892365301,
                        0.007027752610156313
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.504528200643399,
                        1.9407117160174592,
                        10.510220673074866,
                        3.4096575209557045
                      ],
                      "head_grad_cos": [
                        0.4133179989057961,
                        0.4613587998062134,
                        0.46283710198419337
                      ],
                      "loss_by_route": [
                        3.620295524597168,
                        0.7179750800132751,
                        0.7168451547622681,
                        0.6998481750488281
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.026536978781223297,
                        0.00543224741704762,
                        0.005190322175621986,
                        0.005432269885204732
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2828485071659088,
                        0.2810833752155304,
                        0.30699267983436584
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.030762283131480217,
                        0.03602687641978264,
                        0.03403851017355919
                      ],
                      "group_within_grad_l2": [
                        7.196112306987715,
                        3.1670082534286963,
                        6.490096228566015,
                        3.1153843741169025
                      ],
                      "head_grad_cos": [
                        0.5231842266151816,
                        0.5454554905747226,
                        0.579890773612926
                      ],
                      "loss_by_route": [
                        2.552396535873413,
                        0.4779333770275116,
                        0.5143572688102722,
                        0.5107314586639404
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.034605710476171225,
                        0.006767402868717909,
                        0.006986769498325884,
                        0.006849330406112131
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8697148561477661,
                        0.8447564244270325,
                        0.680982768535614
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04601047560572624,
                        0.05742328613996506,
                        0.04762306436896324
                      ],
                      "group_within_grad_l2": [
                        7.550433345774053,
                        1.2219849138391041,
                        8.9790860743176,
                        2.014736323180539
                      ],
                      "head_grad_cos": [
                        0.45028193978067654,
                        0.34126116122950384,
                        0.37918208061827
                      ],
                      "loss_by_route": [
                        1.7523058652877808,
                        0.3558748960494995,
                        0.37286731600761414,
                        0.3753432333469391
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.028272682102397084,
                        0.005612310022115707,
                        0.007645505615073489,
                        0.006699803219817113
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7929258942604065,
                        0.7804259657859802,
                        0.7850380539894104
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05610647797584534,
                        0.05699225142598152,
                        0.05315256491303444
                      ],
                      "group_within_grad_l2": [
                        7.248979420169051,
                        1.0937485770593844,
                        9.299185220193637,
                        1.2377281156000584
                      ],
                      "head_grad_cos": [
                        0.30277813848577584,
                        0.36330143302317885,
                        0.33474789118420045
                      ],
                      "loss_by_route": [
                        1.393692970275879,
                        0.32393115758895874,
                        0.33895087242126465,
                        0.32148611545562744
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03181595052592456,
                        0.00734021796961315,
                        0.006956412551517133,
                        0.006138327473308891
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.768948850746363,
                        1.9494441776374,
                        11.284449445029788,
                        3.22253990697092
                      ],
                      "head_grad_cos": [
                        0.3794522032261819,
                        0.4187675786981019,
                        0.43478432201358297
                      ],
                      "loss_by_route": [
                        3.586580276489258,
                        0.7134611010551453,
                        0.7143979668617249,
                        0.7028756141662598
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.02666462818160653,
                        0.005459145177155733,
                        0.0052143908105790615,
                        0.005462348985020071
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2651647627353668,
                        0.29171261191368103,
                        0.2886374294757843
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.033424973487854004,
                        0.041403595358133316,
                        0.03647659346461296
                      ],
                      "group_within_grad_l2": [
                        5.416050401000393,
                        3.0619813416873773,
                        5.610449628521168,
                        3.137527135498022
                      ],
                      "head_grad_cos": [
                        0.5182992737147989,
                        0.5283559577322698,
                        0.5280569417988752
                      ],
                      "loss_by_route": [
                        2.6317977905273438,
                        0.5041361451148987,
                        0.5243052840232849,
                        0.536236584186554
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.030307049630209804,
                        0.006740051801898517,
                        0.006965692591620609,
                        0.006998774741077796
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8227481842041016,
                        0.843675971031189,
                        0.7257332801818848
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05159799009561539,
                        0.05395468696951866,
                        0.05281100049614906
                      ],
                      "group_within_grad_l2": [
                        10.592947136014253,
                        1.8281699356621366,
                        10.017544533137814,
                        2.2572766412154612
                      ],
                      "head_grad_cos": [
                        0.4197599070598426,
                        0.4685736988366289,
                        0.39889002904181015
                      ],
                      "loss_by_route": [
                        2.2650022506713867,
                        0.4054562747478485,
                        0.4345771074295044,
                        0.4197258949279785
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03415913390927017,
                        0.006439385124394903,
                        0.007100071921048112,
                        0.006484871089924127
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7940050959587097,
                        0.8347756862640381,
                        0.795453667640686
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05836757272481918,
                        0.05853130295872688,
                        0.061826590448617935
                      ],
                      "group_within_grad_l2": [
                        8.264178498745267,
                        1.1789719259156832,
                        12.433964506096276,
                        1.4393367390222835
                      ],
                      "head_grad_cos": [
                        0.3515949157688991,
                        0.36577311190355954,
                        0.3557708867616479
                      ],
                      "loss_by_route": [
                        1.7749390602111816,
                        0.3502352833747864,
                        0.34963637590408325,
                        0.3634912967681885
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.030600364319980145,
                        0.005653985543176532,
                        0.004997458308935165,
                        0.006543018809679779
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.32253259957586,
                        2.0641763640008897,
                        12.43519799103379,
                        3.4810264870079095
                      ],
                      "head_grad_cos": [
                        0.4090529544054402,
                        0.4689622924586117,
                        0.4756818158416411
                      ],
                      "loss_by_route": [
                        3.5766775608062744,
                        0.7138738632202148,
                        0.713890016078949,
                        0.6943202018737793
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.026626785285770893,
                        0.005436893203295767,
                        0.005191078525967896,
                        0.005435572995338589
                      ]
                    },
                    {
                      "affine_l2": [
                        0.28222161531448364,
                        0.29805976152420044,
                        0.28071290254592896
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03475343808531761,
                        0.04397019371390343,
                        0.03670170158147812
                      ],
                      "group_within_grad_l2": [
                        5.3516856397398005,
                        3.229200711053307,
                        6.328463512480773,
                        3.2043344901508894
                      ],
                      "head_grad_cos": [
                        0.5977122106409871,
                        0.5481661339745867,
                        0.5753705941563392
                      ],
                      "loss_by_route": [
                        2.4197874069213867,
                        0.48215073347091675,
                        0.49444741010665894,
                        0.5003939270973206
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.0316173261962831,
                        0.006481632459326647,
                        0.006739196425769478,
                        0.006669214286375791
                      ]
                    },
                    {
                      "affine_l2": [
                        0.807611346244812,
                        0.780837893486023,
                        0.8355833292007446
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.049098845571279526,
                        0.05871106684207916,
                        0.05636245757341385
                      ],
                      "group_within_grad_l2": [
                        6.545973553540123,
                        1.421304394015617,
                        8.863148235796878,
                        1.805763668357286
                      ],
                      "head_grad_cos": [
                        0.37898367924967913,
                        0.3379708174723061,
                        0.42739614066931697
                      ],
                      "loss_by_route": [
                        1.7334109544754028,
                        0.3066714406013489,
                        0.34562525153160095,
                        0.31169331073760986
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.030283580534160137,
                        0.006181967095471919,
                        0.006467104627517983,
                        0.006709702487569302
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9583771824836731,
                        0.794308602809906,
                        0.7839103937149048
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05575723946094513,
                        0.05994897335767746,
                        0.050888314843177795
                      ],
                      "group_within_grad_l2": [
                        10.527193760221246,
                        0.916789503727099,
                        9.811582551461392,
                        1.004051082484969
                      ],
                      "head_grad_cos": [
                        0.24368794819712303,
                        0.1575917354036132,
                        0.34078848176218973
                      ],
                      "loss_by_route": [
                        1.2207822799682617,
                        0.2566792368888855,
                        0.33420461416244507,
                        0.24292084574699402
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03219426021678373,
                        0.006772225257009268,
                        0.007758589381410275,
                        0.006215931607584935
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.058841040108611,
                        2.117599793969671,
                        14.324218347356505,
                        3.5909552092475674
                      ],
                      "head_grad_cos": [
                        0.4322239731747508,
                        0.49172287523189984,
                        0.471597090867294
                      ],
                      "loss_by_route": [
                        3.5762600898742676,
                        0.7128447890281677,
                        0.7132731676101685,
                        0.6943256855010986
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.026486393995583057,
                        0.0054074208019301295,
                        0.005171107826754451,
                        0.005426162271760404
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2648284137248993,
                        0.3110826015472412,
                        0.2899835407733917
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.036184173077344894,
                        0.04571922868490219,
                        0.03687317669391632
                      ],
                      "group_within_grad_l2": [
                        4.7180526652337855,
                        3.28707676604381,
                        5.214485982834588,
                        2.767277789494397
                      ],
                      "head_grad_cos": [
                        0.5238950514836478,
                        0.5445945997107364,
                        0.5504176154780415
                      ],
                      "loss_by_route": [
                        2.5782432556152344,
                        0.5238064527511597,
                        0.5206567049026489,
                        0.5172943472862244
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.033388957381248474,
                        0.006686360866297036,
                        0.006740817872923799,
                        0.007104253279976547
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6931775212287903,
                        0.8715949058532715,
                        0.8130820989608765
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05203288793563843,
                        0.0576385036110878,
                        0.05691226199269295
                      ],
                      "group_within_grad_l2": [
                        7.202366777120133,
                        1.460099607077927,
                        9.141312074162741,
                        1.533439257503883
                      ],
                      "head_grad_cos": [
                        0.3033187268138557,
                        0.22920180017455521,
                        0.34630159872119176
                      ],
                      "loss_by_route": [
                        1.6750924587249756,
                        0.3079543113708496,
                        0.3301074504852295,
                        0.3150498867034912
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03077804995700717,
                        0.005657585308654234,
                        0.006190979540406261,
                        0.006994279858190566
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9238734841346741,
                        0.9877678751945496,
                        0.9706117510795593
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05702217295765877,
                        0.045917708426713943,
                        0.05453790724277496
                      ],
                      "group_within_grad_l2": [
                        8.2292158992675,
                        0.8560528730507729,
                        29.611498056240926,
                        2.631665018402381
                      ],
                      "head_grad_cos": [
                        0.49109739843988187,
                        0.5290324060926617,
                        0.31189568174329485
                      ],
                      "loss_by_route": [
                        1.1099340915679932,
                        0.3393133282661438,
                        0.2650250196456909,
                        0.24489635229110718
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.029688875190913677,
                        0.007151686935685575,
                        0.006783420540159568,
                        0.005185786591027863
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.00267876913877,
                        2.0486746591242118,
                        14.399747587957627,
                        3.6553926762702273
                      ],
                      "head_grad_cos": [
                        0.42046344070303626,
                        0.48344742145565495,
                        0.44913411122783053
                      ],
                      "loss_by_route": [
                        3.564300060272217,
                        0.710959792137146,
                        0.7126190662384033,
                        0.6916816830635071
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.026718840934336185,
                        0.005449072457849979,
                        0.005204947665333748,
                        0.005459082196466625
                      ]
                    },
                    {
                      "affine_l2": [
                        0.26656797528266907,
                        0.31654536724090576,
                        0.2993027865886688
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03238841891288757,
                        0.04086017236113548,
                        0.038512345403432846
                      ],
                      "group_within_grad_l2": [
                        5.297298674322828,
                        3.0612205860085484,
                        9.04187448136076,
                        3.420682849103371
                      ],
                      "head_grad_cos": [
                        0.5532047087799346,
                        0.5529532247193762,
                        0.5464969995952964
                      ],
                      "loss_by_route": [
                        2.577890634536743,
                        0.5125850439071655,
                        0.5097991228103638,
                        0.5248731374740601
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03252886119298637,
                        0.006643628585152328,
                        0.00723796067177318,
                        0.006996998505201191
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8643791079521179,
                        0.7685961723327637,
                        0.7535299062728882
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04821650683879852,
                        0.05271958187222481,
                        0.04973571375012398
                      ],
                      "group_within_grad_l2": [
                        11.650863237759149,
                        1.3843896039296628,
                        8.919109963677954,
                        1.3991156324309
                      ],
                      "head_grad_cos": [
                        0.5262382963640965,
                        0.44766979891418723,
                        0.42695954023636684
                      ],
                      "loss_by_route": [
                        1.489004135131836,
                        0.2970637083053589,
                        0.31864017248153687,
                        0.27722886204719543
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03258761949837208,
                        0.006225306773558259,
                        0.006241673632757738,
                        0.0058893796522170305
                      ]
                    },
                    {
                      "affine_l2": [
                        0.868899941444397,
                        0.7975905537605286,
                        0.9186697006225586
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.044029589742422104,
                        0.045838385820388794,
                        0.0490979440510273
                      ],
                      "group_within_grad_l2": [
                        36.17517709317716,
                        2.457950926912229,
                        12.413910517989104,
                        1.5365451555305418
                      ],
                      "head_grad_cos": [
                        0.1067843636164912,
                        0.33389468962021074,
                        0.26770058096556015
                      ],
                      "loss_by_route": [
                        1.6647133827209473,
                        0.2510640323162079,
                        0.32332414388656616,
                        0.3212682008743286
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.039024020714805374,
                        0.005132659571245313,
                        0.007799125139172247,
                        0.007161462648403338
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.89278099860494,
                        1.9760807980294446,
                        12.221020627369484,
                        3.3901702035614614
                      ],
                      "head_grad_cos": [
                        0.3815706904062628,
                        0.45895356296373213,
                        0.42645910441314294
                      ],
                      "loss_by_route": [
                        3.517113208770752,
                        0.7120033502578735,
                        0.7148023843765259,
                        0.6937322616577148
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.0276291836053133,
                        0.005388505524024367,
                        0.005135723855346441,
                        0.005386376287788153
                      ]
                    },
                    {
                      "affine_l2": [
                        0.25753849744796753,
                        0.27474522590637207,
                        0.2937396764755249
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03233470767736435,
                        0.03807583078742027,
                        0.03945205733180046
                      ],
                      "group_within_grad_l2": [
                        5.15612632037499,
                        3.476269780803187,
                        5.943795796020048,
                        3.1386243357916457
                      ],
                      "head_grad_cos": [
                        0.5729321895656148,
                        0.5940218664820127,
                        0.6137761546449807
                      ],
                      "loss_by_route": [
                        2.59102463722229,
                        0.537588357925415,
                        0.5303186178207397,
                        0.5520347356796265
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.028578882105648518,
                        0.006173843052238226,
                        0.007160501590988133,
                        0.007101942435838282
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8737343549728394,
                        0.8254735469818115,
                        0.9141654968261719
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0536377988755703,
                        0.05070982873439789,
                        0.05720959231257439
                      ],
                      "group_within_grad_l2": [
                        6.419493447399735,
                        1.4286889260827667,
                        6.203451658326614,
                        1.2304999544058144
                      ],
                      "head_grad_cos": [
                        0.4223545540115433,
                        0.35225787418633003,
                        0.3680632417740524
                      ],
                      "loss_by_route": [
                        1.6029510498046875,
                        0.354748010635376,
                        0.32460588216781616,
                        0.30776578187942505
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.03460100176744163,
                        0.007444270344421966,
                        0.0058520074817352,
                        0.006985182000789791
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9663724899291992,
                        0.8910697102546692,
                        0.9098179936408997
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05479732155799866,
                        0.0477483868598938,
                        0.05366216599941254
                      ],
                      "group_within_grad_l2": [
                        5.386610088751246,
                        1.0774482614158944,
                        6.638516943268644,
                        1.0325441885080964
                      ],
                      "head_grad_cos": [
                        0.3484475718488824,
                        0.3734990755968476,
                        0.32037952952190235
                      ],
                      "loss_by_route": [
                        1.3943147659301758,
                        0.2880682945251465,
                        0.31106019020080566,
                        0.2797727882862091
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03722491703229025,
                        0.006934088043635711,
                        0.007681801100261509,
                        0.006715208764944691
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.58696564257231,
                        1.916384341726421,
                        12.809252215755635,
                        3.412253116462645
                      ],
                      "head_grad_cos": [
                        0.39167752726260313,
                        0.44651405359585133,
                        0.4012126853280908
                      ],
                      "loss_by_route": [
                        3.4916703701019287,
                        0.7085223197937012,
                        0.7168098092079163,
                        0.686478853225708
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.027794291265308857,
                        0.00542314862832427,
                        0.0051535776583477855,
                        0.005414850893430412
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2875271439552307,
                        0.297939270734787,
                        0.29593273997306824
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.035559169948101044,
                        0.03859091177582741,
                        0.04270632937550545
                      ],
                      "group_within_grad_l2": [
                        5.523239959194694,
                        3.7578222616373793,
                        8.386743925970405,
                        3.4104573719499127
                      ],
                      "head_grad_cos": [
                        0.6105666031429883,
                        0.5944458780689255,
                        0.6072278571873806
                      ],
                      "loss_by_route": [
                        2.8147122859954834,
                        0.541668176651001,
                        0.5426727533340454,
                        0.564860463142395
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.028654782567173243,
                        0.005445452407002449,
                        0.005094595660921186,
                        0.006416074582375586
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9171439409255981,
                        0.8393563628196716,
                        0.8472651839256287
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0515500083565712,
                        0.04921660199761391,
                        0.0551251620054245
                      ],
                      "group_within_grad_l2": [
                        6.635620197200055,
                        1.6394956856312777,
                        6.579021207027128,
                        1.6350428592062909
                      ],
                      "head_grad_cos": [
                        0.48699759646305374,
                        0.3706300392377583,
                        0.44755698023862067
                      ],
                      "loss_by_route": [
                        1.6746561527252197,
                        0.3794041872024536,
                        0.3486356735229492,
                        0.31846529245376587
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03226905991323292,
                        0.007279569050297141,
                        0.0066922241530846804,
                        0.006510548759251833
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9491615891456604,
                        0.8941076397895813,
                        0.7419922947883606
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.04927326366305351,
                        0.04948612302541733,
                        0.05260694772005081
                      ],
                      "group_within_grad_l2": [
                        9.252845452362665,
                        1.5003803847947788,
                        8.515471849152446,
                        0.9067508803799692
                      ],
                      "head_grad_cos": [
                        0.12871014224940136,
                        0.30057380526326055,
                        0.2936241442280978
                      ],
                      "loss_by_route": [
                        1.6896519660949707,
                        0.35369396209716797,
                        0.3162299394607544,
                        0.29366225004196167
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.036626116023398936,
                        0.0076647091409540735,
                        0.007660457529709674,
                        0.0059943166343146
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed8-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.136926057595561,
                        1.8940858210324876,
                        13.144289417893926,
                        3.4575896440417395
                      ],
                      "head_grad_cos": [
                        0.41550271231121594,
                        0.472024843457335,
                        0.4429808995489206
                      ],
                      "loss_by_route": [
                        3.4762723445892334,
                        0.7040612101554871,
                        0.7146615982055664,
                        0.6857945919036865
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.02845239546149969,
                        0.005271266330964863,
                        0.005137987318448722,
                        0.0056034838780760765
                      ]
                    },
                    {
                      "affine_l2": [
                        0.29776379466056824,
                        0.2842554748058319,
                        0.25512632727622986
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03868299350142479,
                        0.041864827275276184,
                        0.040259815752506256
                      ],
                      "group_within_grad_l2": [
                        6.346394967023353,
                        3.6594783363242875,
                        8.73161604490824,
                        4.013317054411087
                      ],
                      "head_grad_cos": [
                        0.5891130994182584,
                        0.5819633119979282,
                        0.6324557698126869
                      ],
                      "loss_by_route": [
                        2.7313919067382812,
                        0.5485186576843262,
                        0.5295069217681885,
                        0.5377416610717773
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.024541637860238552,
                        0.00491649005562067,
                        0.005810884176753461,
                        0.005511960131116211
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8454815745353699,
                        0.8016822934150696,
                        0.7925790548324585
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.057997673749923706,
                        0.06181975081562996,
                        0.048209626227617264
                      ],
                      "group_within_grad_l2": [
                        7.39050474204606,
                        1.612840799456667,
                        6.815168801172704,
                        1.264053426858144
                      ],
                      "head_grad_cos": [
                        0.3831339621708421,
                        0.33550261557542604,
                        0.36991161295919883
                      ],
                      "loss_by_route": [
                        1.576022744178772,
                        0.32408607006073,
                        0.29168087244033813,
                        0.30358704924583435
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03839070629328489,
                        0.006708607397740707,
                        0.006597818806767464,
                        0.0077105415002733935
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9234026074409485,
                        0.8657004833221436,
                        0.7713952660560608
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.04914464056491852,
                        0.050194669514894485,
                        0.049163032323122025
                      ],
                      "group_within_grad_l2": [
                        9.210493539448755,
                        1.4450235609933202,
                        13.15375984721932,
                        1.259714075934101
                      ],
                      "head_grad_cos": [
                        0.34123195592576944,
                        0.19264257480846658,
                        0.31706956975922795
                      ],
                      "loss_by_route": [
                        1.8636500835418701,
                        0.30990785360336304,
                        0.36814942955970764,
                        0.33067575097084045
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.036540146567858756,
                        0.006742642668541521,
                        0.007756265695206821,
                        0.007734243961749598
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.954019387105034,
                        4.979342120753793,
                        9.80778357410778,
                        3.508480246645308
                      ],
                      "head_grad_cos": [
                        0.7146737431849688,
                        0.7241261219258687,
                        0.7328013127570513
                      ],
                      "loss_by_route": [
                        3.6331005096435547,
                        0.7418868541717529,
                        0.719420313835144,
                        0.733578085899353
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.02852201834321022,
                        0.0052545934449881315,
                        0.005019589210860431,
                        0.005398508394137025
                      ]
                    },
                    {
                      "affine_l2": [
                        0.257617712020874,
                        0.2511861324310303,
                        0.264013409614563
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.038398269563913345,
                        0.03127318620681763,
                        0.0380643755197525
                      ],
                      "group_within_grad_l2": [
                        7.016959739936491,
                        2.7089078620348337,
                        9.109425822290916,
                        3.05707214753906
                      ],
                      "head_grad_cos": [
                        0.45812946575069635,
                        0.49395859864437547,
                        0.430466760048573
                      ],
                      "loss_by_route": [
                        2.890763282775879,
                        0.5713655948638916,
                        0.5441716909408569,
                        0.5649690628051758
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.026201618369668722,
                        0.005786617461126298,
                        0.005067755817435682,
                        0.006014639919158071
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7652114033699036,
                        0.7871578931808472,
                        0.8547967076301575
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05336420610547066,
                        0.05915192887187004,
                        0.05593152716755867
                      ],
                      "group_within_grad_l2": [
                        10.137844672094047,
                        2.036125597604726,
                        11.405334533273473,
                        2.7018139552055227
                      ],
                      "head_grad_cos": [
                        0.37774739337562874,
                        0.5298097861384381,
                        0.5249679751975005
                      ],
                      "loss_by_route": [
                        2.0076229572296143,
                        0.43356600403785706,
                        0.42644739151000977,
                        0.43001607060432434
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.029731244219476594,
                        0.007745864775188238,
                        0.006251879734918475,
                        0.007269429246662185
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9203014373779297,
                        0.930178701877594,
                        1.008609414100647
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05594119802117348,
                        0.05389755964279175,
                        0.053765613585710526
                      ],
                      "group_within_grad_l2": [
                        8.137031441265886,
                        1.765463161268711,
                        7.843545914030729,
                        1.5643816870433773
                      ],
                      "head_grad_cos": [
                        0.5001605947100805,
                        0.3140510094882015,
                        0.4836712633451214
                      ],
                      "loss_by_route": [
                        1.853556513786316,
                        0.3853354752063751,
                        0.36539703607559204,
                        0.3633319139480591
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03266091737896204,
                        0.0065808589570224285,
                        0.00752476358320564,
                        0.006126444670371711
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.588683390259849,
                        4.544320476230992,
                        9.616507669016908,
                        3.6234824653574647
                      ],
                      "head_grad_cos": [
                        0.6847096644585382,
                        0.7001746337175347,
                        0.7055347474568973
                      ],
                      "loss_by_route": [
                        3.619593620300293,
                        0.7447619438171387,
                        0.7213462591171265,
                        0.7359277009963989
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.026555380783975124,
                        0.005258956807665527,
                        0.005025823717005551,
                        0.005416169762611389
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2754012644290924,
                        0.24835993349552155,
                        0.24765491485595703
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.037876494228839874,
                        0.031868912279605865,
                        0.03676840290427208
                      ],
                      "group_within_grad_l2": [
                        7.191218188789685,
                        3.146683232093406,
                        11.703630011981929,
                        3.495749514356625
                      ],
                      "head_grad_cos": [
                        0.5593265353177596,
                        0.5497447078304697,
                        0.5647790009716354
                      ],
                      "loss_by_route": [
                        2.898390293121338,
                        0.6010755896568298,
                        0.5652496814727783,
                        0.5634852051734924
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.029238961986266077,
                        0.005477371159940958,
                        0.005983108247164637,
                        0.005744959926232696
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7618588805198669,
                        0.7047004699707031,
                        0.8064092993736267
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06574280560016632,
                        0.056862205266952515,
                        0.05084385350346565
                      ],
                      "group_within_grad_l2": [
                        12.715446495205489,
                        2.1577799851890367,
                        11.921029207379839,
                        2.2186402029993344
                      ],
                      "head_grad_cos": [
                        0.351768551549575,
                        0.4347393469942402,
                        0.4864437710262898
                      ],
                      "loss_by_route": [
                        1.959018349647522,
                        0.3740473985671997,
                        0.3912798762321472,
                        0.3805893063545227
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03799737000372261,
                        0.007434553241182584,
                        0.006986550841247663,
                        0.007008683685853612
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8901453018188477,
                        0.8909832835197449,
                        0.8440033793449402
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05220689997076988,
                        0.05598830431699753,
                        0.05326097831130028
                      ],
                      "group_within_grad_l2": [
                        8.583685587665737,
                        1.2825220097081338,
                        8.231332298278152,
                        1.5619556729548552
                      ],
                      "head_grad_cos": [
                        0.3935558153760423,
                        0.29617552488435656,
                        0.42888147362558127
                      ],
                      "loss_by_route": [
                        1.5227384567260742,
                        0.3043254017829895,
                        0.25329187512397766,
                        0.29654937982559204
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.03484336147084832,
                        0.007576578995847072,
                        0.007153556915000081,
                        0.007341680815443397
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.768711898272205,
                        4.7466410916340545,
                        10.690046982074756,
                        3.871579969808102
                      ],
                      "head_grad_cos": [
                        0.7217089649699238,
                        0.7368122158104331,
                        0.7351223136801641
                      ],
                      "loss_by_route": [
                        3.6123409271240234,
                        0.7423182725906372,
                        0.7143222093582153,
                        0.7330621480941772
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.024600422009825706,
                        0.005308845196850598,
                        0.005062208278104663,
                        0.005457480670884252
                      ]
                    },
                    {
                      "affine_l2": [
                        0.23936519026756287,
                        0.2599946856498718,
                        0.23766647279262543
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03415577858686447,
                        0.03064148686826229,
                        0.03310617804527283
                      ],
                      "group_within_grad_l2": [
                        4.669148718008106,
                        2.8404025254406524,
                        7.965767093763142,
                        3.0842370972119353
                      ],
                      "head_grad_cos": [
                        0.4411654077028127,
                        0.45068601250968854,
                        0.44829749275082226
                      ],
                      "loss_by_route": [
                        2.886589288711548,
                        0.626097559928894,
                        0.5950583815574646,
                        0.587713360786438
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.027756723575294018,
                        0.005309643573127687,
                        0.006565523624885827,
                        0.005872413923498243
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8884251713752747,
                        0.8171535134315491,
                        0.7955770492553711
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06078273802995682,
                        0.06010878458619118,
                        0.06026582419872284
                      ],
                      "group_within_grad_l2": [
                        9.94332530936173,
                        2.1149594653907333,
                        8.275012599736241,
                        1.8843457231642657
                      ],
                      "head_grad_cos": [
                        0.31663239970218837,
                        0.3576307829583151,
                        0.32656898928196143
                      ],
                      "loss_by_route": [
                        1.9821466207504272,
                        0.43834003806114197,
                        0.42961275577545166,
                        0.405768483877182
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.03513672514236532,
                        0.007664829881377955,
                        0.00728572893422097,
                        0.007549459225856481
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7317395210266113,
                        0.8078821301460266,
                        0.9084994792938232
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05808963626623154,
                        0.060916122049093246,
                        0.066914863884449
                      ],
                      "group_within_grad_l2": [
                        7.049113701683852,
                        1.4810394384998686,
                        9.177288651390079,
                        1.5583961885597357
                      ],
                      "head_grad_cos": [
                        0.4475694653918705,
                        0.3687891186821941,
                        0.3642870581821763
                      ],
                      "loss_by_route": [
                        1.5632336139678955,
                        0.362181156873703,
                        0.33296215534210205,
                        0.32579106092453003
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03368297452107072,
                        0.007537000492447987,
                        0.0076410947142449,
                        0.006707767024636269
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.657744148970261,
                        4.578272875629205,
                        12.500068398957621,
                        3.752478863961518
                      ],
                      "head_grad_cos": [
                        0.7039991249473423,
                        0.7229628178065333,
                        0.7205471976019775
                      ],
                      "loss_by_route": [
                        3.6236777305603027,
                        0.7419225573539734,
                        0.7181777954101562,
                        0.7334294319152832
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.024513706099241972,
                        0.005267174681648612,
                        0.005145281087607145,
                        0.005428068106994033
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2861880362033844,
                        0.3006998896598816,
                        0.25679683685302734
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03844081982970238,
                        0.032775670289993286,
                        0.0313970185816288
                      ],
                      "group_within_grad_l2": [
                        6.429587998129211,
                        2.58595453935288,
                        11.621474086262884,
                        3.0230002319436537
                      ],
                      "head_grad_cos": [
                        0.3928227673597299,
                        0.35808881654558844,
                        0.42926141628130365
                      ],
                      "loss_by_route": [
                        2.765692710876465,
                        0.6149588823318481,
                        0.5823079347610474,
                        0.554017186164856
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.026934673194773495,
                        0.0066857197671197355,
                        0.00603420399420429,
                        0.00582343153655529
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7065646052360535,
                        0.7266431450843811,
                        0.7951987981796265
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06657887250185013,
                        0.06134083494544029,
                        0.05919302999973297
                      ],
                      "group_within_grad_l2": [
                        9.595340029812101,
                        2.536958523028491,
                        9.230599599305227,
                        2.0007661425254617
                      ],
                      "head_grad_cos": [
                        0.4511238746142301,
                        0.6004611418304918,
                        0.49374959345094804
                      ],
                      "loss_by_route": [
                        1.8853570222854614,
                        0.40987828373908997,
                        0.3863322138786316,
                        0.39441218972206116
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.031340925954282284,
                        0.0077400759801093955,
                        0.006858590786578134,
                        0.006964292607335665
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9180114269256592,
                        1.0394737720489502,
                        0.8419196605682373
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.054439347237348557,
                        0.06126384809613228,
                        0.06276898086071014
                      ],
                      "group_within_grad_l2": [
                        7.207434353511474,
                        1.3359203627200738,
                        9.139273525188544,
                        1.8709131363893006
                      ],
                      "head_grad_cos": [
                        0.3605990772839079,
                        0.3672743915168381,
                        0.3733115259807779
                      ],
                      "loss_by_route": [
                        1.5582706928253174,
                        0.34318363666534424,
                        0.26417872309684753,
                        0.30232101678848267
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03348998725414276,
                        0.007749818138464093,
                        0.005850324174389243,
                        0.006702974555082619
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.470870138952347,
                        4.419164640886642,
                        10.45467977783162,
                        3.629167094077111
                      ],
                      "head_grad_cos": [
                        0.6883071554293091,
                        0.7051732571757482,
                        0.7047077043087961
                      ],
                      "loss_by_route": [
                        3.590514898300171,
                        0.7338968515396118,
                        0.7177290916442871,
                        0.7285168170928955
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.024423821829259396,
                        0.005249599693343043,
                        0.005122517701238394,
                        0.005404706811532378
                      ]
                    },
                    {
                      "affine_l2": [
                        0.26776835322380066,
                        0.25958603620529175,
                        0.25188809633255005
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04265604168176651,
                        0.03454769775271416,
                        0.03307101130485535
                      ],
                      "group_within_grad_l2": [
                        4.87336619359657,
                        2.465408182672015,
                        6.607396272490646,
                        2.8349783886716082
                      ],
                      "head_grad_cos": [
                        0.41169101750066767,
                        0.38401918421414905,
                        0.4190269073079586
                      ],
                      "loss_by_route": [
                        2.794980525970459,
                        0.598324179649353,
                        0.5833806991577148,
                        0.5600049495697021
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.02677225018851459,
                        0.006165959290228784,
                        0.006466463208198547,
                        0.005695552099496126
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7401582598686218,
                        0.7690598368644714,
                        0.793204128742218
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05238725244998932,
                        0.05742710828781128,
                        0.05385787785053253
                      ],
                      "group_within_grad_l2": [
                        9.462651386976875,
                        2.2874322220386896,
                        7.5063140784442295,
                        1.6850084536296972
                      ],
                      "head_grad_cos": [
                        0.3370232994960861,
                        0.5552985369349562,
                        0.44320910595971236
                      ],
                      "loss_by_route": [
                        2.0186820030212402,
                        0.3923550546169281,
                        0.4310339093208313,
                        0.4118165373802185
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03803163474367466,
                        0.00667693108698586,
                        0.006963890278711915,
                        0.006518785303342156
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7781411409378052,
                        0.8696997761726379,
                        0.8986688256263733
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.053644970059394836,
                        0.05849104002118111,
                        0.04921558126807213
                      ],
                      "group_within_grad_l2": [
                        11.401179839064682,
                        1.4996950244608316,
                        8.01595688799797,
                        1.5851043405158742
                      ],
                      "head_grad_cos": [
                        0.40421472703625155,
                        0.32131885129214666,
                        0.36171452933246
                      ],
                      "loss_by_route": [
                        1.5639681816101074,
                        0.3293818235397339,
                        0.32676368951797485,
                        0.30623847246170044
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03329340054187924,
                        0.006693682866171002,
                        0.006989018525928259,
                        0.007171803049459413
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.9670300601661745,
                        4.366447787464798,
                        12.028907928786357,
                        3.4690744118249044
                      ],
                      "head_grad_cos": [
                        0.6640927688633214,
                        0.6798288832048076,
                        0.6822986833377603
                      ],
                      "loss_by_route": [
                        3.5752782821655273,
                        0.7272504568099976,
                        0.7141711711883545,
                        0.722758412361145
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.024684585630893707,
                        0.005314276088029146,
                        0.0051696933805942535,
                        0.005503481370396912
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2976875603199005,
                        0.2750295102596283,
                        0.2653316855430603
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.045346539467573166,
                        0.03421642631292343,
                        0.03236749395728111
                      ],
                      "group_within_grad_l2": [
                        5.561040414299438,
                        2.7527917926976317,
                        7.373665427829629,
                        2.783906284985218
                      ],
                      "head_grad_cos": [
                        0.3977851351371341,
                        0.38925773811657743,
                        0.4018818528663416
                      ],
                      "loss_by_route": [
                        2.7578723430633545,
                        0.5813145041465759,
                        0.5731395483016968,
                        0.5552048683166504
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.02971190121024847,
                        0.0060709279496222734,
                        0.005775922036264092,
                        0.005345435347408056
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7923716902732849,
                        0.8246412873268127,
                        0.6610485911369324
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05492325872182846,
                        0.05491471663117409,
                        0.05410441756248474
                      ],
                      "group_within_grad_l2": [
                        13.456765146092613,
                        2.679621156339762,
                        9.539616707070504,
                        2.0761474889839215
                      ],
                      "head_grad_cos": [
                        0.4570556297125434,
                        0.5861382527905499,
                        0.5426874399496774
                      ],
                      "loss_by_route": [
                        2.0470290184020996,
                        0.4773824214935303,
                        0.33569902181625366,
                        0.42526233196258545
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03831118001835421,
                        0.007803436926984375,
                        0.006081040075514466,
                        0.00764125465034482
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9143743515014648,
                        0.8103235363960266,
                        0.7760810852050781
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.050071559846401215,
                        0.04652879759669304,
                        0.04488779976963997
                      ],
                      "group_within_grad_l2": [
                        8.418530407649216,
                        2.125021924922404,
                        12.592889562137666,
                        2.261437267372282
                      ],
                      "head_grad_cos": [
                        0.43982170973090323,
                        0.4167252763241293,
                        0.4259889010427313
                      ],
                      "loss_by_route": [
                        1.8040900230407715,
                        0.35309022665023804,
                        0.32414811849594116,
                        0.3149782121181488
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03651916910439468,
                        0.007447962978403666,
                        0.007317572842879372,
                        0.007195830588898389
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.033684558178809,
                        4.2207735173784595,
                        12.068001043656004,
                        3.1709511231833614
                      ],
                      "head_grad_cos": [
                        0.6331420371740074,
                        0.6570166973618279,
                        0.6583067169860665
                      ],
                      "loss_by_route": [
                        3.5706675052642822,
                        0.7262517213821411,
                        0.7135921120643616,
                        0.7207584381103516
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.024558020755648613,
                        0.005695291154552251,
                        0.005141918896697462,
                        0.005450735334306955
                      ]
                    },
                    {
                      "affine_l2": [
                        0.297272652387619,
                        0.254304975271225,
                        0.23724481463432312
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.044762831181287766,
                        0.03488880395889282,
                        0.02941776067018509
                      ],
                      "group_within_grad_l2": [
                        9.458886143082267,
                        2.786644889564141,
                        9.22683967189133,
                        2.93475657186993
                      ],
                      "head_grad_cos": [
                        0.35126798079460486,
                        0.3571611753480092,
                        0.40690191854030217
                      ],
                      "loss_by_route": [
                        2.955296039581299,
                        0.6190639734268188,
                        0.582481861114502,
                        0.5969394445419312
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03235311899334192,
                        0.006330116360913962,
                        0.006165669881738722,
                        0.006264241877943277
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6832922697067261,
                        0.8406335711479187,
                        0.6870548129081726
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05152004957199097,
                        0.05562378466129303,
                        0.05568986386060715
                      ],
                      "group_within_grad_l2": [
                        7.408230969133623,
                        1.8965962313025961,
                        9.05518415851858,
                        2.27250706504899
                      ],
                      "head_grad_cos": [
                        0.4018846429067827,
                        0.5732499116485397,
                        0.44247296234036826
                      ],
                      "loss_by_route": [
                        1.8855026960372925,
                        0.48742395639419556,
                        0.38669341802597046,
                        0.40509623289108276
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.03530533732555341,
                        0.006957713971356805,
                        0.0064246602123603225,
                        0.007237740122945979
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8812131285667419,
                        0.858295202255249,
                        0.7886278629302979
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0556025393307209,
                        0.049067914485931396,
                        0.0477597638964653
                      ],
                      "group_within_grad_l2": [
                        8.449609724765182,
                        1.7593501602796897,
                        6.838002064182654,
                        1.4705803682247245
                      ],
                      "head_grad_cos": [
                        0.5604643043010256,
                        0.3837729462922517,
                        0.39855438238759067
                      ],
                      "loss_by_route": [
                        1.5309555530548096,
                        0.35810714960098267,
                        0.2908628582954407,
                        0.30912601947784424
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.03263813955709338,
                        0.00740855459832801,
                        0.007563626405090673,
                        0.0071431578835472465
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.182862119256798,
                        3.9254647355124144,
                        13.253794230964598,
                        3.3522933966485833
                      ],
                      "head_grad_cos": [
                        0.5962426554907068,
                        0.6212687732670111,
                        0.6287089336272638
                      ],
                      "loss_by_route": [
                        3.642714738845825,
                        0.734317421913147,
                        0.7210087776184082,
                        0.7271300554275513
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.024696288630366325,
                        0.005784553592093289,
                        0.005247899796813726,
                        0.005491220625117421
                      ]
                    },
                    {
                      "affine_l2": [
                        0.27292361855506897,
                        0.2663422226905823,
                        0.2710162401199341
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0389469675719738,
                        0.03131583333015442,
                        0.028974032029509544
                      ],
                      "group_within_grad_l2": [
                        4.61787302849023,
                        2.9175575846390878,
                        7.464223782682664,
                        3.0588630689908327
                      ],
                      "head_grad_cos": [
                        0.42750301920884,
                        0.38068484782132783,
                        0.42210838256967187
                      ],
                      "loss_by_route": [
                        3.1831374168395996,
                        0.628208577632904,
                        0.6085023880004883,
                        0.6188921928405762
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.03315376956015825,
                        0.0055591578129678965,
                        0.006218783906660974,
                        0.005546077387407422
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8335981369018555,
                        0.7708789110183716,
                        0.6748108863830566
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.055203355848789215,
                        0.06077419966459274,
                        0.05958902835845947
                      ],
                      "group_within_grad_l2": [
                        9.675741161897475,
                        2.023396989475945,
                        13.415767979335993,
                        2.512979860490318
                      ],
                      "head_grad_cos": [
                        0.39324754327283107,
                        0.49276498412595965,
                        0.5288758291114382
                      ],
                      "loss_by_route": [
                        2.1830530166625977,
                        0.47613978385925293,
                        0.41191428899765015,
                        0.44477927684783936
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.038639507387415506,
                        0.006443667632993311,
                        0.006605907761695562,
                        0.007171411794843152
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8852669596672058,
                        0.8192615509033203,
                        0.7655383348464966
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05797770619392395,
                        0.05855853110551834,
                        0.06133278086781502
                      ],
                      "group_within_grad_l2": [
                        5.7996249051119415,
                        1.4242535631062665,
                        10.44904165707869,
                        1.5784700470337933
                      ],
                      "head_grad_cos": [
                        0.4024478160297724,
                        0.37963250645034635,
                        0.4395056918583754
                      ],
                      "loss_by_route": [
                        1.4503118991851807,
                        0.367623507976532,
                        0.3286955952644348,
                        0.33813637495040894
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.026465374045073986,
                        0.006874804159536119,
                        0.006703504361212254,
                        0.00735038551283651
                      ]
                    }
                  ],
                  "fit-Cw-BNCI2014001-seed9-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.994402109719564,
                        3.9169599790182765,
                        13.82483050999873,
                        3.291224794591835
                      ],
                      "head_grad_cos": [
                        0.599502450787973,
                        0.6322016186159765,
                        0.6397065204462123
                      ],
                      "loss_by_route": [
                        3.655043125152588,
                        0.7485654950141907,
                        0.7330263257026672,
                        0.7367066144943237
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.024638768285512924,
                        0.005799299106001854,
                        0.0052430417854338884,
                        0.005521283601410687
                      ]
                    },
                    {
                      "affine_l2": [
                        0.29066088795661926,
                        0.29386594891548157,
                        0.27191001176834106
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.039289992302656174,
                        0.03450218588113785,
                        0.033017683774232864
                      ],
                      "group_within_grad_l2": [
                        4.758139607770379,
                        2.4672832733173298,
                        7.11177324597671,
                        3.4667848589793997
                      ],
                      "head_grad_cos": [
                        0.4135554278047553,
                        0.3832656818779525,
                        0.38733112452169105
                      ],
                      "loss_by_route": [
                        3.1185262203216553,
                        0.6499454975128174,
                        0.6421170234680176,
                        0.6202695369720459
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.03019118309020996,
                        0.0064183748327195644,
                        0.005787784932181239,
                        0.005607905579381622
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8040617108345032,
                        0.7867902517318726,
                        0.7491917014122009
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.07014188915491104,
                        0.07229355722665787,
                        0.05922882631421089
                      ],
                      "group_within_grad_l2": [
                        9.830927432311427,
                        2.051177970390896,
                        13.133326343063757,
                        2.838961239239491
                      ],
                      "head_grad_cos": [
                        0.550945722373467,
                        0.4453779314600861,
                        0.5488834849309912
                      ],
                      "loss_by_route": [
                        2.19333553314209,
                        0.5113897323608398,
                        0.4379572868347168,
                        0.5186763405799866
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.03584921080619097,
                        0.0078091815958032385,
                        0.007811761126575334,
                        0.007796448044246063
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8203104734420776,
                        0.9022399187088013,
                        0.7683135271072388
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06123962253332138,
                        0.06640681624412537,
                        0.06178741529583931
                      ],
                      "group_within_grad_l2": [
                        8.747047966788097,
                        1.6769129578371549,
                        11.041866101962096,
                        1.9659360855855148
                      ],
                      "head_grad_cos": [
                        0.6001634328603707,
                        0.533661621900337,
                        0.5988153473704796
                      ],
                      "loss_by_route": [
                        1.8751394748687744,
                        0.33211570978164673,
                        0.3545444905757904,
                        0.37033945322036743
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.03750927489454625,
                        0.007461502381374885,
                        0.00755432276105239,
                        0.007263274950673804
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        4.759808318547142,
                        1.6068133894345438,
                        9.479015580016345,
                        3.1729320776808367
                      ],
                      "head_grad_cos": [
                        0.4066748889218164,
                        0.4554336934453349,
                        0.4695729276164373
                      ],
                      "loss_by_route": [
                        1.4456813335418701,
                        1.4293591976165771,
                        1.4340600967407227,
                        1.4031805992126465
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010633663507178426,
                        0.010851301020011306,
                        0.010387801099568605,
                        0.010850282153114676
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.761118238899399,
                        3.5443487821780395,
                        7.720868017488234,
                        3.267209759096182
                      ],
                      "head_grad_cos": [
                        0.5609889969649506,
                        0.5753386389454227,
                        0.5649455543921322
                      ],
                      "loss_by_route": [
                        1.069843053817749,
                        1.065391182899475,
                        1.1378774642944336,
                        1.099318265914917
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014219345524907112,
                        0.01400570195983164,
                        0.014473070768872276,
                        0.012375902384519577
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.634350052791742,
                        1.5290315034272213,
                        12.610080933727147,
                        1.816134357364612
                      ],
                      "head_grad_cos": [
                        0.4285095464467737,
                        0.5159051199761687,
                        0.5160480744628121
                      ],
                      "loss_by_route": [
                        0.8193227052688599,
                        0.7555687427520752,
                        0.7932977676391602,
                        0.8087934255599976
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014600490714656189,
                        0.012511152133811265,
                        0.01294874114682898,
                        0.013354047696338966
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.199152533506549,
                        1.0343162859443034,
                        15.665718186887865,
                        1.3226959276246417
                      ],
                      "head_grad_cos": [
                        0.3304619889135755,
                        0.30127897154989763,
                        0.26592780489796874
                      ],
                      "loss_by_route": [
                        0.6804697513580322,
                        0.7787795662879944,
                        0.7150700688362122,
                        0.6335892677307129
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014732671930687502,
                        0.015021161641925573,
                        0.01166339439805597,
                        0.014400315674720332
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.435981969587497,
                        1.7203972508979137,
                        9.605174863817105,
                        3.119020610119489
                      ],
                      "head_grad_cos": [
                        0.41331799864656854,
                        0.4613588001482498,
                        0.4628371026575385
                      ],
                      "loss_by_route": [
                        1.4481182098388672,
                        1.4359501600265503,
                        1.4336903095245361,
                        1.3996963500976562
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010614791652187705,
                        0.01086449483409524,
                        0.010380644351243973,
                        0.010864539770409465
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.264060290679034,
                        3.686544259785347,
                        6.747293152116207,
                        2.776417721282551
                      ],
                      "head_grad_cos": [
                        0.599007002343932,
                        0.5712482932543698,
                        0.6129940794438302
                      ],
                      "loss_by_route": [
                        1.0167922973632812,
                        1.0005930662155151,
                        1.0413498878479004,
                        1.0277632474899292
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012962240260094404,
                        0.013311650138348341,
                        0.014650728087872267,
                        0.014330917416373268
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.109165900352913,
                        1.1966021587542501,
                        11.072077954784712,
                        1.7489025088845906
                      ],
                      "head_grad_cos": [
                        0.46294768949407616,
                        0.35062975825913123,
                        0.4777657502390123
                      ],
                      "loss_by_route": [
                        0.6994622945785522,
                        0.6748027801513672,
                        0.7527885437011719,
                        0.6954439878463745
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012697568628937006,
                        0.010926038259640336,
                        0.010004536868791547,
                        0.011367296800017357
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.9853872148022935,
                        1.0634444095733173,
                        10.670784896959393,
                        1.2570071712350066
                      ],
                      "head_grad_cos": [
                        0.318840809640844,
                        0.3145693729739535,
                        0.32485586293075
                      ],
                      "loss_by_route": [
                        0.6080403923988342,
                        0.7040303945541382,
                        0.615478515625,
                        0.5909571647644043
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012669104617089033,
                        0.015004562825197354,
                        0.013588385714683682,
                        0.013362461875658482
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.499013943782893,
                        1.701262714788931,
                        9.791557085429769,
                        2.918391244944756
                      ],
                      "head_grad_cos": [
                        0.3794522030530013,
                        0.4187675806649309,
                        0.43478432419839624
                      ],
                      "loss_by_route": [
                        1.4346320629119873,
                        1.4269222021102905,
                        1.4287959337234497,
                        1.4057512283325195
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010665850946679711,
                        0.010918290354311466,
                        0.010428781621158123,
                        0.010924697970040143
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.502105192813521,
                        3.099076195032685,
                        8.094840709554243,
                        3.0688586073152866
                      ],
                      "head_grad_cos": [
                        0.552087167494297,
                        0.5390389567646832,
                        0.5644710424058779
                      ],
                      "loss_by_route": [
                        1.0540611743927002,
                        1.0229984521865845,
                        1.074643850326538,
                        1.0870678424835205
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013297467667143792,
                        0.013384054822381586,
                        0.014116086647845805,
                        0.013767608208581805
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        9.322206129205561,
                        1.570929021100715,
                        9.612383739056654,
                        1.5224671754619785
                      ],
                      "head_grad_cos": [
                        0.40185899301092687,
                        0.4577298336357236,
                        0.48928020928188887
                      ],
                      "loss_by_route": [
                        0.8427835702896118,
                        0.7971500754356384,
                        0.7871054410934448,
                        0.7952101230621338
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013684540143003687,
                        0.011509651900269091,
                        0.013415065801495984,
                        0.012953773903063848
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.916359131623437,
                        1.0564639137591836,
                        12.188534579515956,
                        1.1822998912127198
                      ],
                      "head_grad_cos": [
                        0.31711755895669896,
                        0.4145890873921493,
                        0.40398778146591685
                      ],
                      "loss_by_route": [
                        0.6894586086273193,
                        0.6882551908493042,
                        0.6724388003349304,
                        0.6545923352241516
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014137073361780494,
                        0.012052648002281785,
                        0.013221376306773891,
                        0.01379639602964744
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.205806477991226,
                        1.8275346070582008,
                        10.674260768602423,
                        3.1719320765752377
                      ],
                      "head_grad_cos": [
                        0.409052954170302,
                        0.4689622917318866,
                        0.47568181507349644
                      ],
                      "loss_by_route": [
                        1.430670976638794,
                        1.4277477264404297,
                        1.427780032157898,
                        1.3886404037475586
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010650714277289808,
                        0.010873786406591535,
                        0.010382157051935792,
                        0.010871145990677178
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.346365538171208,
                        3.5554517771204384,
                        10.365490079308556,
                        2.7720853489481847
                      ],
                      "head_grad_cos": [
                        0.5908554072583565,
                        0.5568530959557714,
                        0.5789305461734622
                      ],
                      "loss_by_route": [
                        0.9752792716026306,
                        0.9967528581619263,
                        1.023000955581665,
                        1.0273847579956055
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012079062988050282,
                        0.013400121504673734,
                        0.014539157520630397,
                        0.014332812381326221
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.959253407228681,
                        1.3213419191169968,
                        8.960848867807043,
                        1.5032709725986928
                      ],
                      "head_grad_cos": [
                        0.37494712323308477,
                        0.2940299830720731,
                        0.42174452522688693
                      ],
                      "loss_by_route": [
                        0.7296342849731445,
                        0.7154132723808289,
                        0.6826032400131226,
                        0.655684769153595
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012118609622120857,
                        0.012581927003338933,
                        0.011272511561401188,
                        0.013398735434748232
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.585809140737269,
                        0.8335155203674284,
                        11.231861660609905,
                        0.9633924856312022
                      ],
                      "head_grad_cos": [
                        0.09073657240654216,
                        0.19984722758008547,
                        0.2546276474200734
                      ],
                      "loss_by_route": [
                        0.554431676864624,
                        0.5454509854316711,
                        0.554601788520813,
                        0.48830297589302063
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01292672120325733,
                        0.013320713769644499,
                        0.012096989124984248,
                        0.012386992937535979
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.544727213943854,
                        1.833819297730413,
                        11.273795517636227,
                        3.300559904298746
                      ],
                      "head_grad_cos": [
                        0.43222397483066605,
                        0.4917228767206899,
                        0.4715970927070284
                      ],
                      "loss_by_route": [
                        1.4305040836334229,
                        1.4256895780563354,
                        1.426546335220337,
                        1.3886513710021973
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01059455773793161,
                        0.010814841603860259,
                        0.010342215653508902,
                        0.010852324543520808
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.539785455365382,
                        3.2005123627193153,
                        4.971553565910227,
                        2.70258380476447
                      ],
                      "head_grad_cos": [
                        0.551049293521666,
                        0.5426214916162979,
                        0.5650890801233354
                      ],
                      "loss_by_route": [
                        0.9966418147087097,
                        1.0605360269546509,
                        1.031313419342041,
                        1.0539253950119019
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011915703886188567,
                        0.013230814598500729,
                        0.013224792899563909,
                        0.0130371575942263
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        12.90926236562914,
                        1.3244522717537515,
                        10.040109335780937,
                        1.1682947667088617
                      ],
                      "head_grad_cos": [
                        0.2644641579743041,
                        0.3751844632167817,
                        0.3839830020697509
                      ],
                      "loss_by_route": [
                        0.6586089134216309,
                        0.6473389863967896,
                        0.6418765783309937,
                        0.5967035889625549
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014002006384544075,
                        0.012715738732367754,
                        0.01384883574792184,
                        0.0145371469843667
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        14.080893912314384,
                        1.0559379773089135,
                        12.449115686442795,
                        1.1946714799612446
                      ],
                      "head_grad_cos": [
                        0.20562236071836631,
                        0.22143666545265814,
                        0.27103041165913344
                      ],
                      "loss_by_route": [
                        0.5183228254318237,
                        0.5955747365951538,
                        0.532364010810852,
                        0.4898083806037903
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010940136038698256,
                        0.015156522014876828,
                        0.013178380555473268,
                        0.011114158667623997
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.4581671762575334,
                        1.7345951413060339,
                        11.234489373714153,
                        3.3632257952296696
                      ],
                      "head_grad_cos": [
                        0.4204634392943042,
                        0.48344741962484783,
                        0.44913411074984094
                      ],
                      "loss_by_route": [
                        1.425719976425171,
                        1.421919584274292,
                        1.4252381324768066,
                        1.3833633661270142
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010687536327168345,
                        0.010898144915699959,
                        0.010409895330667496,
                        0.01091816439293325
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.693646754512456,
                        2.9781055587862224,
                        7.028683603727177,
                        2.6935211145033624
                      ],
                      "head_grad_cos": [
                        0.5118316094080854,
                        0.5220635879533493,
                        0.5262229264541601
                      ],
                      "loss_by_route": [
                        0.9624283313751221,
                        0.9623806476593018,
                        0.9606934785842896,
                        0.9809098243713379
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013259770086733624,
                        0.013657252304255962,
                        0.01404794049449265,
                        0.014456876309850486
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        10.707484322925819,
                        1.2199079702194546,
                        8.733847520466922,
                        1.0949311812426208
                      ],
                      "head_grad_cos": [
                        0.433534782640463,
                        0.3254220472102196,
                        0.31346481262120474
                      ],
                      "loss_by_route": [
                        0.63838791847229,
                        0.5900510549545288,
                        0.5904475450515747,
                        0.5614030957221985
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013259492239285464,
                        0.01223184826085344,
                        0.013204870920162648,
                        0.014249392799683847
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        16.571781516716804,
                        1.4353348287789405,
                        21.55216971359289,
                        1.6146636269619936
                      ],
                      "head_grad_cos": [
                        0.18905871081697295,
                        0.3171498596943378,
                        0.2687519223099706
                      ],
                      "loss_by_route": [
                        0.45784419775009155,
                        0.5085869431495667,
                        0.591062068939209,
                        0.5383473634719849
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013616102041851263,
                        0.011414245789637789,
                        0.013451662322040647,
                        0.014454975782427937
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.418761111456647,
                        1.7140740324765082,
                        10.595774345425689,
                        3.151997896266472
                      ],
                      "head_grad_cos": [
                        0.3815706896119847,
                        0.45895356274390775,
                        0.4264591026355649
                      ],
                      "loss_by_route": [
                        1.4068453311920166,
                        1.424006700515747,
                        1.4296047687530518,
                        1.3874645233154297
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01105167344212532,
                        0.010777011048048735,
                        0.010271447710692883,
                        0.010772752575576305
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.25799251492801,
                        2.928241412977218,
                        7.354464221422214,
                        3.159823723394192
                      ],
                      "head_grad_cos": [
                        0.5875739245689071,
                        0.5775468302654286,
                        0.5615160802312686
                      ],
                      "loss_by_route": [
                        1.0228562355041504,
                        1.0505644083023071,
                        1.0532641410827637,
                        1.0719084739685059
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010858525056391954,
                        0.012390424963086843,
                        0.013314663839992136,
                        0.013561148691223934
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.630646418103322,
                        1.3012817401880332,
                        6.984338727818667,
                        1.140818559896521
                      ],
                      "head_grad_cos": [
                        0.2682600955235672,
                        0.3287086420441349,
                        0.3189518291393526
                      ],
                      "loss_by_route": [
                        0.6503002047538757,
                        0.7044329047203064,
                        0.6310411095619202,
                        0.6012526154518127
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014407513750484213,
                        0.014463173429248855,
                        0.013547436203225516,
                        0.014542781089403434
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.787393322506569,
                        1.028025769396471,
                        5.932704282786406,
                        0.7756723916628676
                      ],
                      "head_grad_cos": [
                        0.37039357071282764,
                        0.38517397444675705,
                        0.26341607296392516
                      ],
                      "loss_by_route": [
                        0.4736264944076538,
                        0.6068114042282104,
                        0.6352195739746094,
                        0.51161789894104
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011772340629249811,
                        0.014305113733598773,
                        0.015411698434036225,
                        0.01389278587885201
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.812037556664592,
                        1.6384980467154735,
                        11.21060398334278,
                        3.2067727762954537
                      ],
                      "head_grad_cos": [
                        0.39167752280014095,
                        0.4465140488441744,
                        0.4012126811872052
                      ],
                      "loss_by_route": [
                        1.3966681957244873,
                        1.4170446395874023,
                        1.4336196184158325,
                        1.372957706451416
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011117716319859028,
                        0.01084629725664854,
                        0.010307155316695571,
                        0.010829701786860824
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.113384145807776,
                        3.248587630311201,
                        6.691643353530399,
                        3.0883879741644336
                      ],
                      "head_grad_cos": [
                        0.5897348407201715,
                        0.5797669463617803,
                        0.5799630912003967
                      ],
                      "loss_by_route": [
                        1.1105477809906006,
                        1.0430057048797607,
                        1.0621258020401,
                        1.0713491439819336
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011787006631493568,
                        0.00994900381192565,
                        0.011070354841649532,
                        0.012709151953458786
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.091627941544537,
                        1.4544010677128463,
                        6.676416969848073,
                        1.1627395648917682
                      ],
                      "head_grad_cos": [
                        0.3844774857043768,
                        0.3930435142241486,
                        0.37948613497529204
                      ],
                      "loss_by_route": [
                        0.6581814289093018,
                        0.6940377354621887,
                        0.6231986284255981,
                        0.5770292282104492
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012840665585827082,
                        0.014815584843745455,
                        0.012859395006671548,
                        0.013410059800662566
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        12.863619482826309,
                        1.1739292105836892,
                        7.912432213157822,
                        1.0226559568762597
                      ],
                      "head_grad_cos": [
                        0.2153480664479607,
                        0.20907352881278649,
                        0.23423228829062748
                      ],
                      "loss_by_route": [
                        0.7011033892631531,
                        0.6566992998123169,
                        0.6642593145370483,
                        0.5568181276321411
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014057927299290895,
                        0.015590480164973997,
                        0.0154277367364557,
                        0.012596003944054246
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed8-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.288856572530842,
                        1.6132278937484903,
                        11.556588058564934,
                        3.3306813641833806
                      ],
                      "head_grad_cos": [
                        0.41550271358204816,
                        0.4720248442691658,
                        0.44298090132863893
                      ],
                      "loss_by_route": [
                        1.3905088901519775,
                        1.4081224203109741,
                        1.4293231964111328,
                        1.371589183807373
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011380958836525679,
                        0.010542532661929727,
                        0.010275974636897445,
                        0.011206967756152153
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.3048358542738026,
                        3.508639747160146,
                        10.069584394881,
                        3.287386599205982
                      ],
                      "head_grad_cos": [
                        0.6561524061200059,
                        0.5785815157328951,
                        0.5917652632823486
                      ],
                      "loss_by_route": [
                        1.0616812705993652,
                        1.0702908039093018,
                        1.0646238327026367,
                        1.1014404296875
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010781853052321821,
                        0.010188219021074474,
                        0.013577988080214709,
                        0.012483216938562691
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        13.518557736718108,
                        1.7141227597449256,
                        7.203124328775626,
                        1.1430259961267395
                      ],
                      "head_grad_cos": [
                        0.39853403283545963,
                        0.40616081330838527,
                        0.34920282349195947
                      ],
                      "loss_by_route": [
                        0.6686480641365051,
                        0.5863995552062988,
                        0.6439015865325928,
                        0.5663589835166931
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015276321895726142,
                        0.013343115409952588,
                        0.014215998255167506,
                        0.012267317506484687
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.815606694553297,
                        1.2933763611889584,
                        13.74074397368189,
                        1.3415131050028977
                      ],
                      "head_grad_cos": [
                        0.20630287372760175,
                        0.3224174044040935,
                        0.16078161634813476
                      ],
                      "loss_by_route": [
                        0.6243653297424316,
                        0.6376197338104248,
                        0.6083686947822571,
                        0.7067142724990845
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014342542737722397,
                        0.013634059578180313,
                        0.015280624385923147,
                        0.015322268445743248
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.039479744651357,
                        4.859177462060896,
                        8.932655841741568,
                        3.13332150861742
                      ],
                      "head_grad_cos": [
                        0.7146737455298768,
                        0.7241261244606886,
                        0.7328013141518352
                      ],
                      "loss_by_route": [
                        1.4532402753829956,
                        1.4837737083435059,
                        1.438840627670288,
                        1.467156171798706
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01140880724415183,
                        0.010509186889976263,
                        0.010039178421720862,
                        0.01079701678827405
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.844092891505442,
                        3.03395128066765,
                        18.861021073953147,
                        3.3099371455730893
                      ],
                      "head_grad_cos": [
                        0.5741322458647721,
                        0.5570863861021881,
                        0.5925410167335643
                      ],
                      "loss_by_route": [
                        1.2006728649139404,
                        1.1855120658874512,
                        1.0596216917037964,
                        1.118652105331421
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011212316807359457,
                        0.011597318574786186,
                        0.011326178864692338,
                        0.011603455059230328
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        9.917164517500412,
                        1.7869732196936883,
                        11.270895779146576,
                        2.2088764856548524
                      ],
                      "head_grad_cos": [
                        0.42782878636326527,
                        0.519306416373964,
                        0.4480762981395421
                      ],
                      "loss_by_route": [
                        0.7350286245346069,
                        0.8140042424201965,
                        0.7914000749588013,
                        0.8382614850997925
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012945788534125313,
                        0.015507171151170951,
                        0.01395911126746796,
                        0.014632638776674867
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.024633002139094,
                        1.3896094639856151,
                        8.042531325694249,
                        1.5674773905077855
                      ],
                      "head_grad_cos": [
                        0.4111358648372736,
                        0.4713802518744896,
                        0.4708295133605399
                      ],
                      "loss_by_route": [
                        0.808775007724762,
                        0.7381671667098999,
                        0.6832451224327087,
                        0.6328566074371338
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014102739049121737,
                        0.014276995905674994,
                        0.014681265223771334,
                        0.014446757966652513
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.10031186362161,
                        4.41900512821496,
                        8.904404451702037,
                        3.2951500556482856
                      ],
                      "head_grad_cos": [
                        0.6847096665986545,
                        0.7001746360166585,
                        0.7055347511202716
                      ],
                      "loss_by_route": [
                        1.4478373527526855,
                        1.4895238876342773,
                        1.442692518234253,
                        1.4718554019927979
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010622152127325535,
                        0.010517913615331054,
                        0.010051647434011102,
                        0.010832339525222778
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.67948953371655,
                        3.43040361067911,
                        13.112936487954377,
                        3.170227521723755
                      ],
                      "head_grad_cos": [
                        0.605736755699201,
                        0.5750099724224391,
                        0.6167240737798434
                      ],
                      "loss_by_route": [
                        1.156277060508728,
                        1.1612130403518677,
                        1.1316840648651123,
                        1.14342200756073
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011517648817971349,
                        0.012052848003804684,
                        0.01276877406053245,
                        0.012124784348998219
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        9.79269999688426,
                        1.834375568014988,
                        12.520152729497637,
                        2.3323149459934744
                      ],
                      "head_grad_cos": [
                        0.42763848900263157,
                        0.5092907322912632,
                        0.48257416377829676
                      ],
                      "loss_by_route": [
                        0.7584257125854492,
                        0.9230514764785767,
                        0.7540744543075562,
                        0.7998191118240356
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01373101957142353,
                        0.015453821572577908,
                        0.01491734862793237,
                        0.010864533949643373
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.580211125445437,
                        1.154660649260845,
                        10.594399033114572,
                        1.6575365320639326
                      ],
                      "head_grad_cos": [
                        0.4063118514721935,
                        0.4041073586076743,
                        0.40457904621528684
                      ],
                      "loss_by_route": [
                        0.6102383732795715,
                        0.6815084218978882,
                        0.5810041427612305,
                        0.652977705001831
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014021666487678885,
                        0.015124828758416697,
                        0.012927133007906377,
                        0.015043248189613223
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.425772709277924,
                        4.6603229683281,
                        9.704198958591494,
                        3.584667143274903
                      ],
                      "head_grad_cos": [
                        0.7217089623801419,
                        0.7368122133781108,
                        0.7351223114714646
                      ],
                      "loss_by_route": [
                        1.4449362754821777,
                        1.4846365451812744,
                        1.4286444187164307,
                        1.4661242961883545
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009840168990194798,
                        0.010617690393701196,
                        0.010124416556209326,
                        0.010914961341768503
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        4.708346590423477,
                        2.5378067004210685,
                        8.208542540970688,
                        2.9438391195873415
                      ],
                      "head_grad_cos": [
                        0.4810752361275781,
                        0.44769134001051253,
                        0.4634586654381395
                      ],
                      "loss_by_route": [
                        1.1644468307495117,
                        1.2367923259735107,
                        1.1724498271942139,
                        1.1725642681121826
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010866031749173999,
                        0.010743954684585333,
                        0.01287560909986496,
                        0.010751677211374044
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        9.301430911862631,
                        2.0178169466015996,
                        7.80886559174007,
                        1.6596518684971742
                      ],
                      "head_grad_cos": [
                        0.3595700112406778,
                        0.3573031029955631,
                        0.3940886514050271
                      ],
                      "loss_by_route": [
                        0.7789961099624634,
                        0.8003579378128052,
                        0.7538434863090515,
                        0.7559789419174194
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01388182071968913,
                        0.014351099760460784,
                        0.01217511820141226,
                        0.0120962536893785
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.561203349578425,
                        1.472294213779439,
                        8.420662506548979,
                        1.4933423404746622
                      ],
                      "head_grad_cos": [
                        0.3489208653287731,
                        0.38659124889230645,
                        0.399940782102417
                      ],
                      "loss_by_route": [
                        0.685001790523529,
                        0.7026875019073486,
                        0.6518155336380005,
                        0.7172995805740356
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013237168546766043,
                        0.01501797093078494,
                        0.015544045068281775,
                        0.014496113577024516
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.418776217380439,
                        4.487691118686622,
                        11.25406835527719,
                        3.4487060917696826
                      ],
                      "head_grad_cos": [
                        0.703999126451128,
                        0.7229628194379354,
                        0.7205471999365349
                      ],
                      "loss_by_route": [
                        1.4494709968566895,
                        1.4838451147079468,
                        1.4363555908203125,
                        1.4668588638305664
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009805482113733888,
                        0.010534349363297224,
                        0.01029056217521429,
                        0.010856136213988066
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        3.9865403426394934,
                        2.6084536151227695,
                        11.248369498702516,
                        2.6340830249375538
                      ],
                      "head_grad_cos": [
                        0.3962217345837733,
                        0.36773104261661904,
                        0.4187123742422675
                      ],
                      "loss_by_route": [
                        1.1120388507843018,
                        1.2067242860794067,
                        1.1155028343200684,
                        1.1272919178009033
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011777550913393497,
                        0.012758305645547807,
                        0.012374596670269966,
                        0.011743116192519665
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.11760812078627,
                        2.0596042973941597,
                        7.601133638543345,
                        1.5744164942996746
                      ],
                      "head_grad_cos": [
                        0.44943294488215024,
                        0.4901177432452708,
                        0.4108325086135354
                      ],
                      "loss_by_route": [
                        0.7919753789901733,
                        0.7052737474441528,
                        0.7481551170349121,
                        0.67901611328125
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013775520492345095,
                        0.013997715868754312,
                        0.01388165439129807,
                        0.01375688856933266
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.410118540039572,
                        1.2585460553931702,
                        9.771643618521873,
                        1.5865501836561176
                      ],
                      "head_grad_cos": [
                        0.44614610119656545,
                        0.33465013894317014,
                        0.4488673573341536
                      ],
                      "loss_by_route": [
                        0.6613317728042603,
                        0.6314288377761841,
                        0.5301063060760498,
                        0.649154543876648
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013631687965244055,
                        0.015109663479961455,
                        0.013416172005236149,
                        0.01492776654777117
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.64981465523554,
                        4.3028442139114516,
                        9.176035505342373,
                        3.329091628542398
                      ],
                      "head_grad_cos": [
                        0.6883071532979196,
                        0.705173254287233,
                        0.7047077019562318
                      ],
                      "loss_by_route": [
                        1.4362059831619263,
                        1.4677937030792236,
                        1.4354581832885742,
                        1.457033634185791
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.0097695286385715,
                        0.010499199386686087,
                        0.010245035402476788,
                        0.010809413623064756
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.093264092299338,
                        2.4926697216061675,
                        7.423301107662062,
                        2.701116765137642
                      ],
                      "head_grad_cos": [
                        0.4237222218491523,
                        0.42719279136928423,
                        0.4357929970463263
                      ],
                      "loss_by_route": [
                        1.121936321258545,
                        1.2118775844573975,
                        1.1319698095321655,
                        1.1481573581695557
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011543112806975842,
                        0.011747262673452497,
                        0.012461347272619605,
                        0.011767257237806916
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        9.665191991442763,
                        2.061809705671527,
                        7.583376596581571,
                        1.558185900955942
                      ],
                      "head_grad_cos": [
                        0.4176585544274542,
                        0.45685864800433706,
                        0.4767569438613386
                      ],
                      "loss_by_route": [
                        0.8729342222213745,
                        0.7906747460365295,
                        0.7319843769073486,
                        0.9095203280448914
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014853631058940664,
                        0.015109625644981861,
                        0.011391234816983342,
                        0.014241861179471016
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.711500538982678,
                        1.1980558370973857,
                        8.273503527979896,
                        1.3992714535625788
                      ],
                      "head_grad_cos": [
                        0.34920848612877825,
                        0.290189874431195,
                        0.4458019633838549
                      ],
                      "loss_by_route": [
                        0.5619434714317322,
                        0.5775806307792664,
                        0.5545550584793091,
                        0.5787914991378784
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01388921361649409,
                        0.014812045432336163,
                        0.014694956090352207,
                        0.014822784873103956
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.213298320493439,
                        4.252647234903474,
                        10.13366141163268,
                        3.1879480351409155
                      ],
                      "head_grad_cos": [
                        0.6640927709335471,
                        0.6798288829311736,
                        0.6822986831659161
                      ],
                      "loss_by_route": [
                        1.4301114082336426,
                        1.4545009136199951,
                        1.428342342376709,
                        1.44551682472229
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009873834438621998,
                        0.010628552176058292,
                        0.010339386761188507,
                        0.011006962740793824
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.527650900487618,
                        2.362227507789951,
                        7.909206001265662,
                        2.482980704285662
                      ],
                      "head_grad_cos": [
                        0.38386352646918953,
                        0.36043678013060065,
                        0.41824983377492997
                      ],
                      "loss_by_route": [
                        1.0499536991119385,
                        1.1947863101959229,
                        1.1043992042541504,
                        1.1125569343566895
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011269684182479978,
                        0.012260290561243892,
                        0.012028547818772495,
                        0.011546611785888672
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        12.997082502781607,
                        2.3847377350219388,
                        9.945646472879037,
                        1.7793831194823089
                      ],
                      "head_grad_cos": [
                        0.30025410283359044,
                        0.49286827631143576,
                        0.544241975910652
                      ],
                      "loss_by_route": [
                        0.8810787200927734,
                        0.9421719312667847,
                        0.6728721261024475,
                        0.858697235584259
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.0155569218738138,
                        0.01559581370389651,
                        0.011602787082923782,
                        0.01553559581088848
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.052520921226396,
                        1.4887350690505052,
                        9.35651634365968,
                        1.776030965986835
                      ],
                      "head_grad_cos": [
                        0.4685063166446549,
                        0.4304339633132487,
                        0.4175388656178001
                      ],
                      "loss_by_route": [
                        0.5781008005142212,
                        0.6133749485015869,
                        0.6589713096618652,
                        0.5727752447128296
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012936993189214263,
                        0.014001240953803062,
                        0.012940378743223846,
                        0.014139245100523112
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.56424765986666,
                        4.119778569842965,
                        9.243406300278824,
                        2.85172179756676
                      ],
                      "head_grad_cos": [
                        0.6331420359571347,
                        0.6570166982712319,
                        0.6583067170218633
                      ],
                      "loss_by_route": [
                        1.428267002105713,
                        1.4525034427642822,
                        1.4271842241287231,
                        1.4415168762207031
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009823208209127188,
                        0.011390582309104502,
                        0.010283837793394923,
                        0.01090147066861391
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.20970824655439,
                        2.9732058699054518,
                        6.998797580775183,
                        2.501164794264666
                      ],
                      "head_grad_cos": [
                        0.42164426137415234,
                        0.39948144495451887,
                        0.47172727018514354
                      ],
                      "loss_by_route": [
                        1.141197681427002,
                        1.229029655456543,
                        1.146669626235962,
                        1.1959409713745117
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013540939573431388,
                        0.013024324085563421,
                        0.011638953117653728,
                        0.012357497646007687
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        9.709579953084003,
                        1.780014121513525,
                        9.430678550961149,
                        2.2470369227677396
                      ],
                      "head_grad_cos": [
                        0.5191005355874478,
                        0.5387861538654373,
                        0.476523205591137
                      ],
                      "loss_by_route": [
                        0.7822586297988892,
                        0.8247352838516235,
                        0.7046220302581787,
                        0.8303097486495972
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014944204813975404,
                        0.012911552337754983,
                        0.012723867897875607,
                        0.014247705432353541
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.9725822823085,
                        1.5261129166928316,
                        6.961205272193747,
                        1.268934643701431
                      ],
                      "head_grad_cos": [
                        0.5543213109151057,
                        0.3116028677434025,
                        0.45950939996998486
                      ],
                      "loss_by_route": [
                        0.623015284538269,
                        0.5677497386932373,
                        0.5819863080978394,
                        0.6133657693862915
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013913563685491681,
                        0.014326851000078022,
                        0.01309737455449067,
                        0.015368236433005222
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.868477288383673,
                        3.8834930163831123,
                        10.616550280982256,
                        3.0586103574855805
                      ],
                      "head_grad_cos": [
                        0.5962426558256805,
                        0.6212687728818469,
                        0.6287089320901127
                      ],
                      "loss_by_route": [
                        1.4570858478546143,
                        1.468634843826294,
                        1.4420175552368164,
                        1.4542601108551025
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009878515731543303,
                        0.011569107184186578,
                        0.010495799593627453,
                        0.010982441250234842
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.374264554642463,
                        2.8345674885890655,
                        7.470824108490589,
                        2.5938698674470873
                      ],
                      "head_grad_cos": [
                        0.4329294701690042,
                        0.40460164949217264,
                        0.44888359841453396
                      ],
                      "loss_by_route": [
                        1.2661845684051514,
                        1.2509547472000122,
                        1.195895791053772,
                        1.245734691619873
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01451048394665122,
                        0.011618763906881213,
                        0.011941127479076385,
                        0.012210248038172722
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.21404155024065,
                        1.5938449173474618,
                        10.499972127718918,
                        1.9174877543513507
                      ],
                      "head_grad_cos": [
                        0.43891600343519643,
                        0.44374644610488057,
                        0.4743987354440943
                      ],
                      "loss_by_route": [
                        0.845078706741333,
                        0.8634247779846191,
                        0.7407388687133789,
                        0.7937226295471191
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.015350654124631546,
                        0.013903423037845641,
                        0.013950390974059701,
                        0.014129745948594064
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.532186328531752,
                        2.0143946843135074,
                        9.695115656903015,
                        1.2980757785156727
                      ],
                      "head_grad_cos": [
                        0.6084781818750684,
                        0.3578978021099092,
                        0.6395357039525131
                      ],
                      "loss_by_route": [
                        0.6780627965927124,
                        0.7668269872665405,
                        0.721991777420044,
                        0.6520434021949768
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014910602767486125,
                        0.015381162005766669,
                        0.014655329564902786,
                        0.015103815123438835
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed9-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.359132320754954,
                        3.8781564966194524,
                        12.007985055274796,
                        3.083358429335722
                      ],
                      "head_grad_cos": [
                        0.5995024486942714,
                        0.6322016175899365,
                        0.6397065191202496
                      ],
                      "loss_by_route": [
                        1.462017297744751,
                        1.4971309900283813,
                        1.4660526514053345,
                        1.4734132289886475
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009855507872998714,
                        0.011598598212003708,
                        0.010486083570867777,
                        0.011042567202821374
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.930418786259516,
                        2.2223467026250603,
                        9.008409432840486,
                        3.2946437925307754
                      ],
                      "head_grad_cos": [
                        0.4426591657800959,
                        0.38651792316640254,
                        0.4273315327046627
                      ],
                      "loss_by_route": [
                        1.2639366388320923,
                        1.2933213710784912,
                        1.243394374847412,
                        1.2464427947998047
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012602879200130701,
                        0.01230287691578269,
                        0.012938349042087793,
                        0.012785587343387306
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        10.670076212100165,
                        1.8807906112418562,
                        10.686741315884182,
                        2.048859562851329
                      ],
                      "head_grad_cos": [
                        0.42697163112382347,
                        0.5044161306095019,
                        0.4265446685146417
                      ],
                      "loss_by_route": [
                        0.7657161951065063,
                        0.9181521534919739,
                        0.8391143679618835,
                        0.7547221183776855
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014092041470576078,
                        0.015608808089041304,
                        0.015621783067786055,
                        0.014300706330686808
                      ]
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.893221325379704,
                        1.4853008894733915,
                        10.492708419675989,
                        1.6538337521115083
                      ],
                      "head_grad_cos": [
                        0.6009249355844499,
                        0.5249154415514011,
                        0.6094559400638502
                      ],
                      "loss_by_route": [
                        0.8188281059265137,
                        0.6524101495742798,
                        0.6808210611343384,
                        0.7149804830551147
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01412817370146513,
                        0.015171701574217877,
                        0.013779685998088098,
                        0.014158892910927534
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9292171001434326,
                        0.4885082244873047,
                        0.35048794746398926
                      ],
                      "group_within_grad_l2": [
                        3.4354604403774798,
                        1.2960804367133476,
                        7.390280143011102,
                        2.3735236683775836
                      ],
                      "head_grad_cos": [
                        0.13572466271399147,
                        0.36688852793628735,
                        0.1648525860712369
                      ],
                      "loss_by_route": [
                        1.4456813335418701,
                        1.3568236827850342,
                        1.4205580949783325,
                        1.398964285850525
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010633663507178426,
                        0.0118982526473701,
                        0.011027292348444462,
                        0.010617463383823633
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7166759371757507,
                        0.5528431534767151,
                        0.332180917263031
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9560163021087646,
                        0.5706261992454529,
                        0.4472663402557373
                      ],
                      "group_within_grad_l2": [
                        3.5090496893405527,
                        3.4819988346972712,
                        3.9009757240547254,
                        2.1742382034985464
                      ],
                      "head_grad_cos": [
                        0.4045517029982198,
                        0.5234842681488909,
                        0.4596351018615733
                      ],
                      "loss_by_route": [
                        1.215133547782898,
                        1.230191707611084,
                        1.2275035381317139,
                        1.2412371635437012
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01255842053797096,
                        0.013518910156562924,
                        0.014964298345148563,
                        0.01477799634449184
                      ]
                    },
                    {
                      "affine_l2": [
                        5.783421516418457,
                        4.645709037780762,
                        2.903083324432373
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.902834415435791,
                        0.8638554215431213,
                        0.7357585430145264
                      ],
                      "group_within_grad_l2": [
                        7.843649006931521,
                        1.3345276201676632,
                        11.070795192983253,
                        1.3986157630568992
                      ],
                      "head_grad_cos": [
                        0.1613705788633187,
                        0.09233082871149573,
                        0.25863339237836414
                      ],
                      "loss_by_route": [
                        0.832757830619812,
                        0.9314476251602173,
                        0.8025127649307251,
                        0.9297263622283936
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01263481587102433,
                        0.012054726714268327,
                        0.011665341543562135,
                        0.015367022089776583
                      ]
                    },
                    {
                      "affine_l2": [
                        7.19216251373291,
                        6.394179821014404,
                        4.388602256774902
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8183547854423523,
                        0.709801435470581,
                        0.7378501296043396
                      ],
                      "group_within_grad_l2": [
                        5.9608279443175975,
                        1.0154262206616382,
                        6.803631296597329,
                        0.9532997789081283
                      ],
                      "head_grad_cos": [
                        0.2428979400362477,
                        0.24746973587767965,
                        0.17759050108214555
                      ],
                      "loss_by_route": [
                        0.7825992107391357,
                        0.7901701927185059,
                        0.7344303131103516,
                        0.8554109334945679
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011803541263361694,
                        0.011088209226727486,
                        0.013208784977905452,
                        0.014421935346035752
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9507686495780945,
                        0.4955284297466278,
                        0.3522628843784332
                      ],
                      "group_within_grad_l2": [
                        3.632269674277281,
                        1.3113969838950028,
                        7.7040164005338845,
                        2.333373951124911
                      ],
                      "head_grad_cos": [
                        0.08748882723360367,
                        0.366873887501976,
                        0.2106905931270308
                      ],
                      "loss_by_route": [
                        1.4481182098388672,
                        1.3611106872558594,
                        1.4156547784805298,
                        1.4074037075042725
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010614791652187705,
                        0.011910187546163797,
                        0.011050633387640119,
                        0.010625871829688549
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8285704255104065,
                        0.5613648295402527,
                        0.2999938428401947
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9334293603897095,
                        0.5689659118652344,
                        0.49868109822273254
                      ],
                      "group_within_grad_l2": [
                        3.5105810982414454,
                        3.4906011536195103,
                        4.375485325676814,
                        1.928661054539934
                      ],
                      "head_grad_cos": [
                        0.3790049804881863,
                        0.5192584245625412,
                        0.3525901660412398
                      ],
                      "loss_by_route": [
                        1.0646092891693115,
                        1.1621538400650024,
                        1.1089205741882324,
                        1.1394211053848267
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01270325033692643,
                        0.013584790722234175,
                        0.015394620597362518,
                        0.015075023518875241
                      ]
                    },
                    {
                      "affine_l2": [
                        5.653506278991699,
                        4.871906757354736,
                        2.661432981491089
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9062483906745911,
                        0.780805230140686,
                        0.7178097367286682
                      ],
                      "group_within_grad_l2": [
                        7.740865542725611,
                        1.2321592986527792,
                        8.761339758442281,
                        1.3168486762966078
                      ],
                      "head_grad_cos": [
                        0.08764938104001874,
                        0.08664646582307088,
                        0.30414543998598864
                      ],
                      "loss_by_route": [
                        0.7891775965690613,
                        0.9273562431335449,
                        0.8023886680603027,
                        0.8193923234939575
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011588789988309145,
                        0.012799797047819084,
                        0.011576815391890705,
                        0.014266633515944704
                      ]
                    },
                    {
                      "affine_l2": [
                        7.078249931335449,
                        6.432304859161377,
                        3.8505561351776123
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8338944911956787,
                        0.6770185828208923,
                        0.7849737405776978
                      ],
                      "group_within_grad_l2": [
                        5.9547812072397885,
                        0.9692700018917189,
                        6.958748215269466,
                        0.9035694940310739
                      ],
                      "head_grad_cos": [
                        0.12207669165833035,
                        0.2274535962636339,
                        0.1666407442037003
                      ],
                      "loss_by_route": [
                        0.6419919729232788,
                        0.7702130675315857,
                        0.6286231279373169,
                        0.7059316635131836
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012106968555599451,
                        0.012521364144049585,
                        0.012156981596490368,
                        0.011949511681450531
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9389986395835876,
                        0.5084686279296875,
                        0.35874199867248535
                      ],
                      "group_within_grad_l2": [
                        4.16189588232666,
                        1.3289282030304697,
                        7.775967476055929,
                        2.2132616584165192
                      ],
                      "head_grad_cos": [
                        0.04215340231844245,
                        0.31943774678167586,
                        0.232734411335
                      ],
                      "loss_by_route": [
                        1.4346320629119873,
                        1.3712592124938965,
                        1.4091930389404297,
                        1.4157207012176514
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010665850946679711,
                        0.01198804983869195,
                        0.011139841750264168,
                        0.010720761958509684
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7399508953094482,
                        0.5640504360198975,
                        0.27448198199272156
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9547210931777954,
                        0.5708744525909424,
                        0.4751805067062378
                      ],
                      "group_within_grad_l2": [
                        3.9441697595802205,
                        3.0668222028580274,
                        4.084656858116042,
                        2.2205420794140274
                      ],
                      "head_grad_cos": [
                        0.3763924132745523,
                        0.4762734146227657,
                        0.25980680093255043
                      ],
                      "loss_by_route": [
                        1.1298282146453857,
                        1.2448666095733643,
                        1.1623413562774658,
                        1.2011992931365967
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011235182173550129,
                        0.01369446498574689,
                        0.014988250564783812,
                        0.015065119601786137
                      ]
                    },
                    {
                      "affine_l2": [
                        5.874310493469238,
                        4.747670650482178,
                        2.5803592205047607
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9495880603790283,
                        0.858098566532135,
                        0.7154574990272522
                      ],
                      "group_within_grad_l2": [
                        8.386220650281166,
                        1.2833963345371289,
                        6.429687724961718,
                        0.9525633385011437
                      ],
                      "head_grad_cos": [
                        0.1581269905087853,
                        0.15611293881134292,
                        0.14058959037052468
                      ],
                      "loss_by_route": [
                        0.7604987621307373,
                        0.9158098101615906,
                        0.848962664604187,
                        0.9785486459732056
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012652484234422445,
                        0.012249584891833365,
                        0.014452201314270496,
                        0.015403519647861685
                      ]
                    },
                    {
                      "affine_l2": [
                        7.54114294052124,
                        6.471611976623535,
                        3.6537134647369385
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8843720555305481,
                        0.766379714012146,
                        0.7669121623039246
                      ],
                      "group_within_grad_l2": [
                        6.207509097805487,
                        0.7776877546265958,
                        8.175301334876746,
                        0.9376935408091223
                      ],
                      "head_grad_cos": [
                        0.04602999332262889,
                        0.0809838815720286,
                        0.02664565584074174
                      ],
                      "loss_by_route": [
                        0.7584056854248047,
                        0.8050152063369751,
                        0.7294541001319885,
                        0.7447711229324341
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01246060780249536,
                        0.011695710942149162,
                        0.013055242015980184,
                        0.012998925667488948
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9413438439369202,
                        0.500427782535553,
                        0.35052818059921265
                      ],
                      "group_within_grad_l2": [
                        4.533036153102031,
                        1.3876454199933304,
                        8.441858936892706,
                        2.2672844608950107
                      ],
                      "head_grad_cos": [
                        0.0216174029682863,
                        0.3721813525729187,
                        0.21942857301955132
                      ],
                      "loss_by_route": [
                        1.430670976638794,
                        1.3614474534988403,
                        1.4060778617858887,
                        1.4074636697769165
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010650714277289808,
                        0.01192060299217701,
                        0.011076719500124454,
                        0.010661025764420629
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6921857595443726,
                        0.5634607076644897,
                        0.3036384880542755
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.923808753490448,
                        0.558150589466095,
                        0.48158660531044006
                      ],
                      "group_within_grad_l2": [
                        4.655499396247007,
                        2.912256651021804,
                        5.16971989112218,
                        2.2426844041412357
                      ],
                      "head_grad_cos": [
                        0.34987425288084884,
                        0.4731766323278349,
                        0.3488365349248481
                      ],
                      "loss_by_route": [
                        1.0587363243103027,
                        1.1358773708343506,
                        1.0674549341201782,
                        1.1261104345321655
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010917001694906503,
                        0.013921291334554553,
                        0.01521077670622617,
                        0.014973837765865028
                      ]
                    },
                    {
                      "affine_l2": [
                        5.3258843421936035,
                        4.761066436767578,
                        2.388357162475586
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8815817832946777,
                        0.819753885269165,
                        0.6523412466049194
                      ],
                      "group_within_grad_l2": [
                        10.08534966257938,
                        1.573353014704478,
                        7.613762229436381,
                        0.9757902152005988
                      ],
                      "head_grad_cos": [
                        0.12781656031115207,
                        0.23082157743352696,
                        0.21779449278108573
                      ],
                      "loss_by_route": [
                        0.7081959247589111,
                        0.850830078125,
                        0.7729851007461548,
                        0.9374801516532898
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014266329817473888,
                        0.01515102192570339,
                        0.014525952574331313,
                        0.015381695237010717
                      ]
                    },
                    {
                      "affine_l2": [
                        7.264570236206055,
                        6.429708480834961,
                        3.735914945602417
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8524934649467468,
                        0.81020188331604,
                        0.6659714579582214
                      ],
                      "group_within_grad_l2": [
                        9.35499245492463,
                        0.962924576443513,
                        13.033536114673753,
                        1.0449018060154829
                      ],
                      "head_grad_cos": [
                        0.09616548788647816,
                        0.07110424007907878,
                        0.1383251422063369
                      ],
                      "loss_by_route": [
                        0.6139705777168274,
                        0.740110456943512,
                        0.724108874797821,
                        0.6331523656845093
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012144415290094912,
                        0.011722881172318012,
                        0.013989021364977816,
                        0.011758278371416964
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9583982825279236,
                        0.5001475214958191,
                        0.3427414894104004
                      ],
                      "group_within_grad_l2": [
                        5.245754171567846,
                        1.4017563782037727,
                        9.077991286055852,
                        2.3110947341544987
                      ],
                      "head_grad_cos": [
                        0.055713064011045886,
                        0.3972548811867391,
                        0.19180391825980042
                      ],
                      "loss_by_route": [
                        1.4305040836334229,
                        1.3757660388946533,
                        1.391535758972168,
                        1.3925144672393799
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.01059455773793161,
                        0.011889191344380379,
                        0.011029153829440475,
                        0.010618191445246339
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5968539118766785,
                        0.5227509140968323,
                        0.3230331838130951
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9300591945648193,
                        0.5612234473228455,
                        0.42622190713882446
                      ],
                      "group_within_grad_l2": [
                        3.750811358399425,
                        2.834346662220134,
                        6.1172318739587865,
                        2.1289279754206736
                      ],
                      "head_grad_cos": [
                        0.3185901413329765,
                        0.46664163669926906,
                        0.2996609658234043
                      ],
                      "loss_by_route": [
                        1.033043384552002,
                        1.1315747499465942,
                        1.0471608638763428,
                        1.1380925178527832
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011378131457604468,
                        0.014199126046150923,
                        0.015227711144689238,
                        0.015000295476056635
                      ]
                    },
                    {
                      "affine_l2": [
                        5.56712532043457,
                        4.765716075897217,
                        2.8779056072235107
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9058490991592407,
                        0.8283354043960571,
                        0.67714524269104
                      ],
                      "group_within_grad_l2": [
                        7.916765499033105,
                        1.1426121211934088,
                        6.9809862480048706,
                        1.16883405341002
                      ],
                      "head_grad_cos": [
                        0.12896874277340944,
                        0.17092104381127735,
                        0.08805768873778157
                      ],
                      "loss_by_route": [
                        0.6473801136016846,
                        0.7424067258834839,
                        0.7052552700042725,
                        0.7482044100761414
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011965139303356409,
                        0.012811033404432237,
                        0.01265643909573555,
                        0.012382541928673163
                      ]
                    },
                    {
                      "affine_l2": [
                        7.015885829925537,
                        6.34050989151001,
                        4.288801193237305
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8605688214302063,
                        0.7797871232032776,
                        0.7144432067871094
                      ],
                      "group_within_grad_l2": [
                        8.161929350616662,
                        0.7541047389578001,
                        6.918437079497674,
                        0.9936280503319999
                      ],
                      "head_grad_cos": [
                        0.12549563380329193,
                        0.1274768857626427,
                        0.12786265129945784
                      ],
                      "loss_by_route": [
                        0.5833941698074341,
                        0.7738984823226929,
                        0.601115345954895,
                        0.6420932412147522
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013959150994196534,
                        0.01149224218170275,
                        0.012009744328679517,
                        0.012551146326586604
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9657810926437378,
                        0.49520576000213623,
                        0.3441082239151001
                      ],
                      "group_within_grad_l2": [
                        5.09532232924102,
                        1.3691466971586956,
                        9.623953115145985,
                        2.3238273103049085
                      ],
                      "head_grad_cos": [
                        0.02984574591749468,
                        0.3961293010003316,
                        0.16204705263976782
                      ],
                      "loss_by_route": [
                        1.425719976425171,
                        1.391270637512207,
                        1.3942784070968628,
                        1.3868950605392456
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010687536327168345,
                        0.011979905422776937,
                        0.011104656150564551,
                        0.010712290648370981
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5850436687469482,
                        0.545242965221405,
                        0.3323477506637573
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.935978353023529,
                        0.5570182204246521,
                        0.4800634980201721
                      ],
                      "group_within_grad_l2": [
                        3.7090123149253365,
                        2.9594461838594786,
                        5.6607872692801156,
                        2.2731961566143464
                      ],
                      "head_grad_cos": [
                        0.37300028551806796,
                        0.5161675847128262,
                        0.3316722083572997
                      ],
                      "loss_by_route": [
                        1.0758507251739502,
                        1.15484619140625,
                        1.1213128566741943,
                        1.1328046321868896
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010751524707302451,
                        0.014083723770454526,
                        0.015234163030982018,
                        0.01528661124757491
                      ]
                    },
                    {
                      "affine_l2": [
                        5.543543815612793,
                        4.961028099060059,
                        2.933053970336914
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.839778482913971,
                        0.8236085176467896,
                        0.7007590532302856
                      ],
                      "group_within_grad_l2": [
                        7.420793598766903,
                        1.0033610044333456,
                        8.989361088499207,
                        1.1995962604518648
                      ],
                      "head_grad_cos": [
                        0.0818838047847418,
                        0.12814135389186726,
                        0.0902773260702259
                      ],
                      "loss_by_route": [
                        0.6303080916404724,
                        0.6885223388671875,
                        0.7379188537597656,
                        0.7755060195922852
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011270977789536119,
                        0.011384151177480817,
                        0.01178924459964037,
                        0.014966366346925497
                      ]
                    },
                    {
                      "affine_l2": [
                        7.318031311035156,
                        6.721611022949219,
                        4.417631149291992
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7997930645942688,
                        0.749101996421814,
                        0.7486928701400757
                      ],
                      "group_within_grad_l2": [
                        9.233626389605071,
                        0.8688305953733829,
                        5.623653409806706,
                        0.8038703541549836
                      ],
                      "head_grad_cos": [
                        0.22634312172789905,
                        0.08698561251602824,
                        0.11060947077556943
                      ],
                      "loss_by_route": [
                        0.5462024211883545,
                        0.6042125225067139,
                        0.6024652719497681,
                        0.6265413761138916
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012215495109558105,
                        0.0139564024284482,
                        0.014649343669589143,
                        0.013023612089455128
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9454385638237,
                        0.49788567423820496,
                        0.3461902141571045
                      ],
                      "group_within_grad_l2": [
                        4.858386941613706,
                        1.3264230655585862,
                        8.795475362770441,
                        2.3725632689757457
                      ],
                      "head_grad_cos": [
                        0.020135109436730445,
                        0.375927585531769,
                        0.22398717056164602
                      ],
                      "loss_by_route": [
                        1.4068453311920166,
                        1.4058562517166138,
                        1.4069421291351318,
                        1.4069223403930664
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01105167344212532,
                        0.011796853505074978,
                        0.010951329953968525,
                        0.010583947412669659
                      ]
                    },
                    {
                      "affine_l2": [
                        0.45423632860183716,
                        0.4533595144748688,
                        0.3169938623905182
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.923601508140564,
                        0.5828324556350708,
                        0.43011605739593506
                      ],
                      "group_within_grad_l2": [
                        3.634082961143625,
                        2.8831471594569367,
                        3.858402961402415,
                        2.146590857202354
                      ],
                      "head_grad_cos": [
                        0.3820569373550381,
                        0.5007814176858176,
                        0.3510974567450367
                      ],
                      "loss_by_route": [
                        1.0692108869552612,
                        1.109851598739624,
                        1.0996270179748535,
                        1.1221262216567993
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012495862785726786,
                        0.014134627068415284,
                        0.015048559987917542,
                        0.015049305744469166
                      ]
                    },
                    {
                      "affine_l2": [
                        5.513932704925537,
                        4.659016132354736,
                        2.7265396118164062
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8468208312988281,
                        0.8256833553314209,
                        0.6926302909851074
                      ],
                      "group_within_grad_l2": [
                        6.583985643466987,
                        1.3327055759824442,
                        5.013730718567267,
                        1.1252176894532022
                      ],
                      "head_grad_cos": [
                        0.15846421378521705,
                        0.24418406443084012,
                        0.09888210234547531
                      ],
                      "loss_by_route": [
                        0.6603795289993286,
                        0.708274781703949,
                        0.6699639558792114,
                        0.8796971440315247
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.010497827781364322,
                        0.011978136826655827,
                        0.01360200042836368,
                        0.015293508491595276
                      ]
                    },
                    {
                      "affine_l2": [
                        7.256448268890381,
                        6.415472507476807,
                        4.067961692810059
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8071320056915283,
                        0.8086117506027222,
                        0.6954048275947571
                      ],
                      "group_within_grad_l2": [
                        7.3802021898649794,
                        0.9168009066795952,
                        11.16237902330756,
                        1.0589212682621172
                      ],
                      "head_grad_cos": [
                        0.10339752146916573,
                        0.17199771122172497,
                        0.03439592428150163
                      ],
                      "loss_by_route": [
                        0.599623441696167,
                        0.6846719980239868,
                        0.6968806385993958,
                        0.6625398397445679
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011039780278224498,
                        0.013118462084094062,
                        0.0145653533982113,
                        0.010860659182071686
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9679374098777771,
                        0.5022876858711243,
                        0.3400992155075073
                      ],
                      "group_within_grad_l2": [
                        4.678688118957346,
                        1.3338179650586923,
                        9.798061100216051,
                        2.379193350844885
                      ],
                      "head_grad_cos": [
                        0.04033270194808529,
                        0.34827697096799815,
                        0.20355647651118092
                      ],
                      "loss_by_route": [
                        1.3966681957244873,
                        1.4146713018417358,
                        1.4130523204803467,
                        1.4025638103485107
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011117716319859028,
                        0.011858555488288403,
                        0.011012747883796692,
                        0.010655413381755352
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6265019774436951,
                        0.5194700956344604,
                        0.3179273307323456
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9970337748527527,
                        0.5903300642967224,
                        0.40546923875808716
                      ],
                      "group_within_grad_l2": [
                        4.073633371297434,
                        2.6649450401289436,
                        3.907827293819877,
                        2.151769915627051
                      ],
                      "head_grad_cos": [
                        0.2340716825869577,
                        0.4376093067961039,
                        0.2522064708532338
                      ],
                      "loss_by_route": [
                        1.1167811155319214,
                        1.1527113914489746,
                        1.1049665212631226,
                        1.1706880331039429
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012121951440349221,
                        0.011928820051252842,
                        0.01196612004423514,
                        0.011417267844080925
                      ]
                    },
                    {
                      "affine_l2": [
                        6.350407600402832,
                        5.043282508850098,
                        2.8456227779388428
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9981300830841064,
                        0.7882208228111267,
                        0.6739269495010376
                      ],
                      "group_within_grad_l2": [
                        8.939049050933372,
                        1.3061237017838636,
                        5.101022901133947,
                        1.0141161834432495
                      ],
                      "head_grad_cos": [
                        0.19778256283854023,
                        0.14726479900645206,
                        0.11104315838130574
                      ],
                      "loss_by_route": [
                        0.6538020372390747,
                        0.7249587774276733,
                        0.6799409985542297,
                        0.8316792249679565
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01310919621028006,
                        0.01308317537768744,
                        0.01289976213593036,
                        0.015547695686109364
                      ]
                    },
                    {
                      "affine_l2": [
                        8.058060646057129,
                        6.657395362854004,
                        3.9215950965881348
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9308688044548035,
                        0.7968341112136841,
                        0.7187734246253967
                      ],
                      "group_within_grad_l2": [
                        6.408290971396412,
                        0.8934085619342089,
                        12.715771846781056,
                        1.2506640255179213
                      ],
                      "head_grad_cos": [
                        0.16237913761365103,
                        0.16990358678981596,
                        -0.03299416321757949
                      ],
                      "loss_by_route": [
                        0.6796761751174927,
                        0.8851866722106934,
                        0.6518387794494629,
                        0.691359281539917
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013386090489802882,
                        0.014946947238058783,
                        0.015059136552736163,
                        0.011781035223975778
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed8-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9980315566062927,
                        0.5045811533927917,
                        0.3620269000530243
                      ],
                      "group_within_grad_l2": [
                        5.313248317399358,
                        1.2621770495870117,
                        9.621858355793576,
                        2.4101581118362576
                      ],
                      "head_grad_cos": [
                        0.01318624728529238,
                        0.35982352780442006,
                        0.21333232653515655
                      ],
                      "loss_by_route": [
                        1.3905088901519775,
                        1.419694423675537,
                        1.4053032398223877,
                        1.3797327280044556
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011380958836525679,
                        0.011184033937752247,
                        0.010585775598883629,
                        0.011092966422438622
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6546798348426819,
                        0.5733563303947449,
                        0.30089980363845825
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0093071460723877,
                        0.609413206577301,
                        0.44679519534111023
                      ],
                      "group_within_grad_l2": [
                        3.7072438393549825,
                        2.9808236165550506,
                        4.955223781047292,
                        2.13657695503352
                      ],
                      "head_grad_cos": [
                        0.2736780454155693,
                        0.5100394779721127,
                        0.28020187104023997
                      ],
                      "loss_by_route": [
                        1.1080868244171143,
                        1.1087671518325806,
                        1.100917935371399,
                        1.092473030090332
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012421699706465006,
                        0.012968203634954989,
                        0.01114265585783869,
                        0.0105821518227458
                      ]
                    },
                    {
                      "affine_l2": [
                        6.508056640625,
                        5.045403003692627,
                        2.0963308811187744
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        1.0223252773284912,
                        0.8679099082946777,
                        0.6579671502113342
                      ],
                      "group_within_grad_l2": [
                        8.233442682815094,
                        1.1498806267809412,
                        6.964187550447102,
                        1.0212051018972423
                      ],
                      "head_grad_cos": [
                        0.15454459512356966,
                        0.22631416452191103,
                        -0.03572663644785441
                      ],
                      "loss_by_route": [
                        0.6450438499450684,
                        0.6988319158554077,
                        0.6669087409973145,
                        0.7753233313560486
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013299480604473501,
                        0.012428452289896086,
                        0.011756917927414179,
                        0.013336611678823829
                      ]
                    },
                    {
                      "affine_l2": [
                        8.091544151306152,
                        6.515843868255615,
                        3.406128168106079
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        1.0131306648254395,
                        0.9247917532920837,
                        0.6567460298538208
                      ],
                      "group_within_grad_l2": [
                        8.248841130739173,
                        1.468718181555622,
                        10.517599985617938,
                        0.9451948715510953
                      ],
                      "head_grad_cos": [
                        0.18567368425186329,
                        0.21137540139152583,
                        0.12300867405879527
                      ],
                      "loss_by_route": [
                        0.7521830797195435,
                        0.7953497767448425,
                        0.7518876791000366,
                        0.768538236618042
                      ],
                      "reconstructed_loss_error": 7.152557373046875e-07,
                      "route_common_abs": [
                        0.015250220676307435,
                        0.013397691771388054,
                        0.015293781382752059,
                        0.01331996126100421
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed9-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9212703704833984,
                        0.4845027029514313,
                        0.3641151189804077
                      ],
                      "group_within_grad_l2": [
                        4.969330074392117,
                        4.776068918686717,
                        7.172478450802934,
                        2.7668346252283813
                      ],
                      "head_grad_cos": [
                        0.5872301639973779,
                        0.6971933990117979,
                        0.5793708366975223
                      ],
                      "loss_by_route": [
                        1.4532402753829956,
                        1.5084052085876465,
                        1.450343132019043,
                        1.4612928628921509
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01140880724415183,
                        0.010776924435049295,
                        0.010143746389076114,
                        0.010907638585194945
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5656987428665161,
                        0.48420268297195435,
                        0.3157840073108673
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0020064115524292,
                        0.5901967883110046,
                        0.4214720129966736
                      ],
                      "group_within_grad_l2": [
                        3.2330833396095358,
                        1.5274670966233477,
                        5.738115904136449,
                        2.316761159648931
                      ],
                      "head_grad_cos": [
                        0.08752292314306127,
                        0.23255661308911524,
                        0.32825221484482814
                      ],
                      "loss_by_route": [
                        1.2365107536315918,
                        1.246232271194458,
                        1.162048101425171,
                        1.2254581451416016
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012673205696046352,
                        0.0138989994302392,
                        0.013058198121143505,
                        0.011677502421662211
                      ]
                    },
                    {
                      "affine_l2": [
                        5.693732261657715,
                        5.202242374420166,
                        3.105363130569458
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8530693054199219,
                        0.7798752784729004,
                        0.6655081510543823
                      ],
                      "group_within_grad_l2": [
                        8.028517269583187,
                        1.408970945066177,
                        6.66527869351072,
                        1.3194808916320815
                      ],
                      "head_grad_cos": [
                        0.1582222110270492,
                        0.36574030436619476,
                        -0.15553046630938464
                      ],
                      "loss_by_route": [
                        0.7010070085525513,
                        0.886027455329895,
                        0.7603261470794678,
                        0.9484898447990417
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013247630053626835,
                        0.015452669116712059,
                        0.0127921795938164,
                        0.015039688809622476
                      ]
                    },
                    {
                      "affine_l2": [
                        7.223826885223389,
                        6.839338779449463,
                        4.442194938659668
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.778266191482544,
                        0.7426484823226929,
                        0.6968496441841125
                      ],
                      "group_within_grad_l2": [
                        5.570585407683998,
                        1.0363735553412843,
                        7.217211879590939,
                        1.1903469289515531
                      ],
                      "head_grad_cos": [
                        0.20110670513366813,
                        0.24069953745220724,
                        0.18120976025970112
                      ],
                      "loss_by_route": [
                        0.7955619096755981,
                        0.9811558723449707,
                        0.7651669383049011,
                        0.8897815942764282
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01343050878494978,
                        0.015567333615763346,
                        0.014300004200777039,
                        0.013361468765651807
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed9-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9317148923873901,
                        0.4923536777496338,
                        0.36487704515457153
                      ],
                      "group_within_grad_l2": [
                        5.2029912489094565,
                        4.309958235478664,
                        7.785151310586742,
                        3.0174597251397666
                      ],
                      "head_grad_cos": [
                        0.5421426455949454,
                        0.6569785288558448,
                        0.5740665047642414
                      ],
                      "loss_by_route": [
                        1.4478373527526855,
                        1.505863070487976,
                        1.4609122276306152,
                        1.4537639617919922
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010622152127325535,
                        0.010759581811726093,
                        0.010109480004757643,
                        0.010931383352726698
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6626313328742981,
                        0.4985009729862213,
                        0.31655633449554443
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9952049851417542,
                        0.5742576122283936,
                        0.4061669111251831
                      ],
                      "group_within_grad_l2": [
                        2.9910945589938986,
                        1.3874052252170883,
                        4.184328710869462,
                        2.4193612524653565
                      ],
                      "head_grad_cos": [
                        0.13146659914017236,
                        0.2641233237114135,
                        0.3594179768468483
                      ],
                      "loss_by_route": [
                        1.2062894105911255,
                        1.2272592782974243,
                        1.1001911163330078,
                        1.1946077346801758
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013705420773476362,
                        0.014212747104465961,
                        0.013772967271506786,
                        0.013076012663077563
                      ]
                    },
                    {
                      "affine_l2": [
                        5.408981800079346,
                        4.91723108291626,
                        2.5056419372558594
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8506017923355103,
                        0.7527109980583191,
                        0.6987027525901794
                      ],
                      "group_within_grad_l2": [
                        11.151081728718744,
                        1.3359730938658516,
                        7.5700820514668505,
                        1.3895812491431572
                      ],
                      "head_grad_cos": [
                        0.2749983254109314,
                        0.4224064096018224,
                        -0.025125662327500742
                      ],
                      "loss_by_route": [
                        0.7756710052490234,
                        0.7300715446472168,
                        0.7586978077888489,
                        0.8136247396469116
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015014448094554211,
                        0.014959676354919793,
                        0.012847671285271645,
                        0.01086764490173664
                      ]
                    },
                    {
                      "affine_l2": [
                        6.9884033203125,
                        6.32744026184082,
                        3.75943922996521
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7940992712974548,
                        0.7313559055328369,
                        0.7367269396781921
                      ],
                      "group_within_grad_l2": [
                        5.231836624229061,
                        0.8684577431955715,
                        7.799863691560862,
                        0.9756222879253812
                      ],
                      "head_grad_cos": [
                        0.1885623914757056,
                        0.17789839619387374,
                        0.07552501628786298
                      ],
                      "loss_by_route": [
                        0.6328901052474976,
                        0.8354194164276123,
                        0.6607636213302612,
                        0.7981595993041992
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014778453361941501,
                        0.015576756237805967,
                        0.01414501469116658,
                        0.01406988288363209
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed9-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9184393286705017,
                        0.5025647878646851,
                        0.37275078892707825
                      ],
                      "group_within_grad_l2": [
                        6.118821948956991,
                        4.5703670463317945,
                        7.888903382900348,
                        3.1902790993359202
                      ],
                      "head_grad_cos": [
                        0.5530583086711818,
                        0.6936845947256558,
                        0.5587425613054262
                      ],
                      "loss_by_route": [
                        1.4449362754821777,
                        1.5171937942504883,
                        1.4546542167663574,
                        1.448746681213379
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009840168990194798,
                        0.0108254156075418,
                        0.010158696444705129,
                        0.01103285513818264
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5795260667800903,
                        0.4985736310482025,
                        
```
