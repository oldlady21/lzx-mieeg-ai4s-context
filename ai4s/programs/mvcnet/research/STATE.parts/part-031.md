# State 阅读分段 31

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`7c315624b8cf0f601da66494188d66d33a5c1417602eb73a787431970652b0e1`。UTF-8 字节范围：[15000000, 15500000) / 15999915。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
      "right_hits": 83,
                      "true_hand_direct": 82.98611111111111,
                      "within_auc": 95.94425154320987,
                      "within_blocked": 59,
                      "within_correct": 506,
                      "within_errors_saved": -56
                    },
                    "macro_f1_pct": 77.38578180224967,
                    "minimum_count_errors": 58,
                    "nll": 0.5972236936232656,
                    "pairwise_auc": {
                      "0-1": 0.9405864197530864,
                      "0-2": 0.9762249228395061,
                      "0-3": 0.9795524691358025,
                      "1-2": 0.9810956790123457,
                      "1-3": 0.9814332561728395,
                      "2-3": 0.9782986111111112
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 57.638888888888886,
                      "2": 85.41666666666667,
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
                    "brier": 0.32813831541599525,
                    "confusion": [
                      [
                        109,
                        7,
                        24,
                        4
                      ],
                      [
                        12,
                        84,
                        41,
                        7
                      ],
                      [
                        2,
                        3,
                        137,
                        2
                      ],
                      [
                        6,
                        11,
                        11,
                        116
                      ]
                    ],
                    "correct": 446,
                    "counts": [
                      129,
                      105,
                      213,
                      129
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.375,
                      "cross_errors_saved": -98,
                      "feet_tongue_direct": 93.75,
                      "foot_tongue_auc": 98.72685185185185,
                      "group_accuracy": 82.98611111111111,
                      "group_errors": 98,
                      "hand_auc": 93.59085648148148,
                      "hand_pred_pct": 40.625,
                      "hand_to_other": 76,
                      "left_hits": 109,
                      "nll_group": 0.378936789201144,
                      "nll_within": 0.24892443498362557,
                      "other_to_hand": 22,
                      "right_hits": 84,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 96.15885416666667,
                      "within_blocked": 72,
                      "within_correct": 518,
                      "within_errors_saved": -32
                    },
                    "macro_f1_pct": 77.2639361583373,
                    "minimum_count_errors": 69,
                    "nll": 0.6278612241847694,
                    "pairwise_auc": {
                      "0-1": 0.9359085648148148,
                      "0-2": 0.9765625,
                      "0-3": 0.9768036265432098,
                      "1-2": 0.9470968364197531,
                      "1-3": 0.970679012345679,
                      "2-3": 0.9872685185185185
                    },
                    "recall_pct": {
                      "0": 75.69444444444444,
                      "1": 58.333333333333336,
                      "2": 95.13888888888889,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed12-outer3": {
                  "F": {
                    "brier": 0.6069305391903526,
                    "confusion": [
                      [
                        81,
                        20,
                        43,
                        0
                      ],
                      [
                        17,
                        90,
                        35,
                        2
                      ],
                      [
                        15,
                        28,
                        97,
                        4
                      ],
                      [
                        17,
                        47,
                        38,
                        42
                      ]
                    ],
                    "correct": 310,
                    "counts": [
                      130,
                      185,
                      213,
                      48
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "cross_errors_saved": -187,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 88.89853395061728,
                      "group_accuracy": 67.53472222222223,
                      "group_errors": 187,
                      "hand_auc": 87.0949074074074,
                      "hand_pred_pct": 54.6875,
                      "hand_to_other": 80,
                      "left_hits": 81,
                      "nll_group": 0.6054158705519634,
                      "nll_within": 0.5364552715349791,
                      "other_to_hand": 107,
                      "right_hits": 90,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 87.99672067901234,
                      "within_blocked": 134,
                      "within_correct": 444,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 52.98176762163166,
                    "minimum_count_errors": 110,
                    "nll": 1.1418711420869425,
                    "pairwise_auc": {
                      "0-1": 0.8709490740740741,
                      "0-2": 0.8440875771604939,
                      "0-3": 0.9365837191358025,
                      "1-2": 0.8218557098765432,
                      "1-3": 0.8551311728395061,
                      "2-3": 0.8889853395061729
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 62.5,
                      "2": 67.36111111111111,
                      "3": 29.166666666666668
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5988502693367953,
                    "confusion": [
                      [
                        63,
                        30,
                        48,
                        3
                      ],
                      [
                        13,
                        88,
                        39,
                        4
                      ],
                      [
                        14,
                        23,
                        100,
                        7
                      ],
                      [
                        6,
                        42,
                        47,
                        49
                      ]
                    ],
                    "correct": 300,
                    "counts": [
                      96,
                      183,
                      234,
                      63
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 73.26388888888889,
                      "foot_tongue_auc": 86.1496913580247,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_auc": 83.42496141975309,
                      "hand_pred_pct": 48.4375,
                      "hand_to_other": 94,
                      "left_hits": 63,
                      "nll_group": 0.5564993394404184,
                      "nll_within": 0.5285932056751562,
                      "other_to_hand": 85,
                      "right_hits": 88,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 84.78732638888889,
                      "within_blocked": 128,
                      "within_correct": 428,
                      "within_errors_saved": -97
                    },
                    "macro_f1_pct": 51.6439195121385,
                    "minimum_count_errors": 129,
                    "nll": 1.0850925451155744,
                    "pairwise_auc": {
                      "0-1": 0.8342496141975309,
                      "0-2": 0.8097993827160493,
                      "0-3": 0.9294945987654321,
                      "1-2": 0.8411940586419753,
                      "1-3": 0.8888406635802469,
                      "2-3": 0.8614969135802469
                    },
                    "recall_pct": {
                      "0": 43.75,
                      "1": 61.111111111111114,
                      "2": 69.44444444444444,
                      "3": 34.02777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5917755979358268,
                    "confusion": [
                      [
                        90,
                        14,
                        40,
                        0
                      ],
                      [
                        37,
                        69,
                        33,
                        5
                      ],
                      [
                        19,
                        20,
                        102,
                        3
                      ],
                      [
                        31,
                        22,
                        36,
                        55
                      ]
                    ],
                    "correct": 316,
                    "counts": [
                      177,
                      125,
                      211,
                      63
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "cross_errors_saved": -170,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 90.0511188271605,
                      "group_accuracy": 70.48611111111111,
                      "group_errors": 170,
                      "hand_auc": 85.98090277777777,
                      "hand_pred_pct": 52.43055555555556,
                      "hand_to_other": 78,
                      "left_hits": 90,
                      "nll_group": 0.5706486242506714,
                      "nll_within": 0.5141569379644806,
                      "other_to_hand": 92,
                      "right_hits": 69,
                      "true_hand_direct": 76.73611111111111,
                      "within_auc": 88.01601080246914,
                      "within_blocked": 130,
                      "within_correct": 446,
                      "within_errors_saved": -90
                    },
                    "macro_f1_pct": 54.495191736881935,
                    "minimum_count_errors": 100,
                    "nll": 1.084805562215152,
                    "pairwise_auc": {
                      "0-1": 0.8598090277777778,
                      "0-2": 0.843798225308642,
                      "0-3": 0.9376929012345679,
                      "1-2": 0.8287519290123457,
                      "1-3": 0.8858989197530864,
                      "2-3": 0.9005111882716049
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 47.916666666666664,
                      "2": 70.83333333333333,
                      "3": 38.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed12-outer4": {
                  "F": {
                    "brier": 0.5766642780367001,
                    "confusion": [
                      [
                        131,
                        10,
                        0,
                        3
                      ],
                      [
                        9,
                        127,
                        0,
                        8
                      ],
                      [
                        50,
                        52,
                        38,
                        4
                      ],
                      [
                        56,
                        67,
                        0,
                        21
                      ]
                    ],
                    "correct": 317,
                    "counts": [
                      246,
                      256,
                      38,
                      36
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 37.15277777777778,
                      "cross_errors_saved": -236,
                      "feet_tongue_direct": 84.375,
                      "foot_tongue_auc": 91.54610339506173,
                      "group_accuracy": 59.02777777777778,
                      "group_errors": 236,
                      "hand_auc": 97.93595679012346,
                      "hand_pred_pct": 87.15277777777777,
                      "hand_to_other": 11,
                      "left_hits": 131,
                      "nll_group": 0.8046855518617028,
                      "nll_within": 0.30873718108913084,
                      "other_to_hand": 225,
                      "right_hits": 127,
                      "true_hand_direct": 92.70833333333333,
                      "within_auc": 94.7410300925926,
                      "within_blocked": 193,
                      "within_correct": 510,
                      "within_errors_saved": -23
                    },
                    "macro_f1_pct": 48.94276556776557,
                    "minimum_count_errors": 214,
                    "nll": 1.1134227329508335,
                    "pairwise_auc": {
                      "0-1": 0.9793595679012346,
                      "0-2": 0.9342689043209876,
                      "0-3": 0.8904320987654321,
                      "1-2": 0.9305555555555556,
                      "1-3": 0.8082079475308642,
                      "2-3": 0.9154610339506173
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 88.19444444444444,
                      "2": 26.38888888888889,
                      "3": 14.583333333333334
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6503755612281069,
                    "confusion": [
                      [
                        135,
                        9,
                        0,
                        0
                      ],
                      [
                        27,
                        115,
                        0,
                        2
                      ],
                      [
                        70,
                        48,
                        25,
                        1
                      ],
                      [
                        74,
                        64,
                        0,
                        6
                      ]
                    ],
                    "correct": 281,
                    "counts": [
                      306,
                      236,
                      25,
                      9
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 44.09722222222222,
                      "cross_errors_saved": -258,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 89.36149691358025,
                      "group_accuracy": 55.208333333333336,
                      "group_errors": 258,
                      "hand_auc": 94.78202160493827,
                      "hand_pred_pct": 94.09722222222223,
                      "hand_to_other": 2,
                      "left_hits": 135,
                      "nll_group": 0.8830944855217092,
                      "nll_within": 0.40007646449494494,
                      "other_to_hand": 256,
                      "right_hits": 115,
                      "true_hand_direct": 87.5,
                      "within_auc": 92.07175925925925,
                      "within_blocked": 198,
                      "within_correct": 479,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 39.48881296523592,
                    "minimum_count_errors": 254,
                    "nll": 1.2831709500166542,
                    "pairwise_auc": {
                      "0-1": 0.9478202160493827,
                      "0-2": 0.9321469907407407,
                      "0-3": 0.8043499228395061,
                      "1-2": 0.91015625,
                      "1-3": 0.8030960648148148,
                      "2-3": 0.8936149691358025
                    },
                    "recall_pct": {
                      "0": 93.75,
                      "1": 79.86111111111111,
                      "2": 17.36111111111111,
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
                    "brier": 0.5373225672277282,
                    "confusion": [
                      [
                        132,
                        7,
                        2,
                        3
                      ],
                      [
                        14,
                        114,
                        3,
                        13
                      ],
                      [
                        43,
                        38,
                        56,
                        7
                      ],
                      [
                        53,
                        57,
                        3,
                        31
                      ]
                    ],
                    "correct": 333,
                    "counts": [
                      242,
                      216,
                      64,
                      54
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 29.51388888888889,
                      "cross_errors_saved": -212,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 92.07658179012346,
                      "group_accuracy": 63.19444444444444,
                      "group_errors": 212,
                      "hand_auc": 97.8346836419753,
                      "hand_pred_pct": 79.51388888888889,
                      "hand_to_other": 21,
                      "left_hits": 132,
                      "nll_group": 0.7208803170690399,
                      "nll_within": 0.31932270466481755,
                      "other_to_hand": 191,
                      "right_hits": 114,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.95563271604938,
                      "within_blocked": 169,
                      "within_correct": 502,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 54.221600219009545,
                    "minimum_count_errors": 170,
                    "nll": 1.0402030217338574,
                    "pairwise_auc": {
                      "0-1": 0.9783468364197531,
                      "0-2": 0.9345100308641975,
                      "0-3": 0.8785686728395061,
                      "1-2": 0.9240451388888888,
                      "1-3": 0.7986111111111112,
                      "2-3": 0.9207658179012346
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 79.16666666666667,
                      "2": 38.888888888888886,
                      "3": 21.52777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed12-outer5": {
                  "F": {
                    "brier": 0.8401759026981321,
                    "confusion": [
                      [
                        54,
                        4,
                        21,
                        65
                      ],
                      [
                        6,
                        15,
                        38,
                        85
                      ],
                      [
                        5,
                        4,
                        85,
                        50
                      ],
                      [
                        6,
                        1,
                        9,
                        128
                      ]
                    ],
                    "correct": 282,
                    "counts": [
                      71,
                      24,
                      153,
                      328
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.50694444444444,
                      "cross_errors_saved": -225,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 85.23823302469135,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_auc": 91.14101080246914,
                      "hand_pred_pct": 16.493055555555557,
                      "hand_to_other": 209,
                      "left_hits": 54,
                      "nll_group": 1.6947616209917666,
                      "nll_within": 0.7270630405616224,
                      "other_to_hand": 16,
                      "right_hits": 15,
                      "true_hand_direct": 84.375,
                      "within_auc": 88.18962191358025,
                      "within_blocked": 180,
                      "within_correct": 462,
                      "within_errors_saved": -69
                    },
                    "macro_f1_pct": 44.891511592832046,
                    "minimum_count_errors": 193,
                    "nll": 2.421824661553389,
                    "pairwise_auc": {
                      "0-1": 0.9114101080246914,
                      "0-2": 0.8620756172839507,
                      "0-3": 0.876977237654321,
                      "1-2": 0.8126446759259259,
                      "1-3": 0.816358024691358,
                      "2-3": 0.8523823302469136
                    },
                    "recall_pct": {
                      "0": 37.5,
                      "1": 10.416666666666666,
                      "2": 59.02777777777778,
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
                    "brier": 0.833644375283319,
                    "confusion": [
                      [
                        33,
                        9,
                        41,
                        61
                      ],
                      [
                        6,
                        31,
                        42,
                        65
                      ],
                      [
                        6,
                        3,
                        90,
                        45
                      ],
                      [
                        7,
                        3,
                        23,
                        111
                      ]
                    ],
                    "correct": 265,
                    "counts": [
                      52,
                      46,
                      196,
                      282
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.986111111111114,
                      "cross_errors_saved": -228,
                      "feet_tongue_direct": 74.30555555555556,
                      "foot_tongue_auc": 80.08777006172839,
                      "group_accuracy": 60.416666666666664,
                      "group_errors": 228,
                      "hand_auc": 85.11284722222223,
                      "hand_pred_pct": 17.01388888888889,
                      "hand_to_other": 209,
                      "left_hits": 33,
                      "nll_group": 1.4178170119288294,
                      "nll_within": 0.79521832841835,
                      "other_to_hand": 19,
                      "right_hits": 31,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 82.6003086419753,
                      "within_blocked": 168,
                      "within_correct": 433,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 42.839725215512445,
                    "minimum_count_errors": 190,
                    "nll": 2.213035340347179,
                    "pairwise_auc": {
                      "0-1": 0.8511284722222222,
                      "0-2": 0.8559992283950617,
                      "0-3": 0.8387827932098766,
                      "1-2": 0.8045428240740741,
                      "1-3": 0.7924382716049383,
                      "2-3": 0.8008777006172839
                    },
                    "recall_pct": {
                      "0": 22.916666666666668,
                      "1": 21.52777777777778,
                      "2": 62.5,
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
                    "brier": 0.8339581892675588,
                    "confusion": [
                      [
                        39,
                        4,
                        26,
                        75
                      ],
                      [
                        4,
                        22,
                        47,
                        71
                      ],
                      [
                        5,
                        5,
                        88,
                        46
                      ],
                      [
                        5,
                        1,
                        13,
                        125
                      ]
                    ],
                    "correct": 274,
                    "counts": [
                      53,
                      32,
                      174,
                      317
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.24305555555556,
                      "cross_errors_saved": -235,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 86.12557870370371,
                      "group_accuracy": 59.201388888888886,
                      "group_errors": 235,
                      "hand_auc": 92.52025462962963,
                      "hand_pred_pct": 14.756944444444445,
                      "hand_to_other": 219,
                      "left_hits": 39,
                      "nll_group": 1.8540512849765958,
                      "nll_within": 0.6273179424939865,
                      "other_to_hand": 16,
                      "right_hits": 22,
                      "true_hand_direct": 85.76388888888889,
                      "within_auc": 89.32291666666667,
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
    }
  ],
  "continuation_history": [
    {
      "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-01T03:28:33.011537+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-2",
      "contract": "research/mvcnet-lab10-l2-seed910-fixed1024-v1.0.yaml",
      "created_at": "2026-09-01T03:26:02.352786+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-01T03:27:18.782335+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l1-seed78-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l1-seed78-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0",
      "parent_verified_intake": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024_r1b-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "round_slot": 2,
      "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-01T12:13:26.525251+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-3",
      "contract": "research/mvcnet-lab10-l3-seed1112-fixed1024-v1.0.yaml",
      "created_at": "2026-09-01T12:10:11.359621+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-01T12:10:59.539889+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l2-seed910-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "round_slot": 3,
      "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-01T16:09:04.732950+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-4",
      "contract": "research/mvcnet-lab10-l4-seed1314-fixed1024-v1.0.yaml",
      "created_at": "2026-09-01T16:08:11.743329+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-01T16:09:01.873963+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l3-seed1112-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "round_slot": 4,
      "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-01T22:11:00.611170+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-5",
      "contract": "research/mvcnet-lab10-l5-seed1516-fixed1024-v1.0.yaml",
      "created_at": "2026-09-01T20:11:41.403350+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-01T22:10:57.751739+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l4-seed1314-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "round_slot": 5,
      "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-02T04:16:01.581269+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-6",
      "contract": "research/mvcnet-lab10-l6-seed1718-fixed1024-v1.0.yaml",
      "created_at": "2026-09-02T04:15:09.169557+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-02T04:15:58.633356+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l5-seed1516-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "round_slot": 6,
      "run_prefix": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-02T08:15:38.984875+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-7",
      "contract": "research/mvcnet-lab10-l7-seed1920-fixed1024-v1.0.yaml",
      "created_at": "2026-09-02T08:14:58.498902+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-02T08:15:36.334393+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l6-seed1718-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l7-seed1920-fixed1024-v1.0",
      "round_slot": 7,
      "run_prefix": "2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    }
  ],
  "discovery_history": [
    {
      "decision": "DISCOVER_NEXT",
      "execution_authorized": false,
      "next_design": {
        "arms": [
          "S0",
          "P0",
          "N0",
          "C0"
        ],
        "contrast": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "data_scope_id": "seven-source-fresh-split63-64-developmental",
        "intervention_id": "source-class-mean-alignment-v01",
        "next_stage": "source_class_mean_alignment_screen",
        "next_transition": "SCREEN_NEW",
        "question_id": "source-class-feature-centroid-alignment",
        "source_evidence_ids": [
          "AI4S-MVCNET-mvcnet-source-class-relation-screen-ccmu-r6",
          "AI4S-MVCNET-mvcnet-source-excluded-distillation-screen-lab10-r4",
          "AI4S-MVCNET-mvcnet-source-factorized-head-screen-lab10-r2",
          "AI4S-MVCNET-mvcnet-source-risk-screen-lab10-r1",
          "AI4S-MVCNET-mvcnet-cross-objective-collision-screen-lab10-r8",
          "AI4S-MVCNET-mvcnet-vogr-d0-diagnostic-lab10-r1"
        ]
      },
      "record": "ai4s/programs/mvcnet/research/discover_next_20261006/DESIGN_TRANSITION.json",
      "recorded_at": "2026-10-06T09:28:43.591618+00:00",
      "research_brief": {
        "path": "ai4s/programs/mvcnet/research/discover_next_20261006/RESEARCH_BRIEF.md",
        "sha256": "d0d8dbb792e3b8efd8b76169cbded97c93db9aac2918864a222208d8c1384d9a"
      },
      "run_action": "DESIGN_ONLY",
      "runtime_status_preserved": "COMPLETE_MAX_ROUNDS",
      "sha256": "e2ec1a8b50b278b5d90c4a89d81023e902dda747a862fe678a6ae8130c770fb1",
      "status": "DESIGN_READY"
    },
    {
      "decision": "DISCOVER_NEXT",
      "execution_authorized": false,
      "next_design": {
        "arms": [
          "S0",
          "P0",
          "N0",
          "C0"
        ],
        "contrast": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "data_scope_id": "seven-source-prospective-split65-66-developmental",
        "eligible_for_training": false,
        "intervention_id": "source-disjoint-head-meta-v01",
        "method_originality": "known MLDG(FC)/ANIL mechanism; no originality claim",
        "next_stage": "source_disjoint_head_meta_screen",
        "next_transition": "SCREEN_NEW",
        "qualification_state": "INCOMPLETE; strict profile-source occupancy unproven",
        "question_id": "source-shared-readout-update-compatibility",
        "source_evidence_ids": [
          "AI4S-MVCNET-mvcnet-source-class-mean-alignment-screen-ccmu-r1",
          "AI4S-MVCNET-mvcnet-source-class-relation-screen-ccmu-r6",
          "AI4S-MVCNET-mvcnet-source-excluded-distillation-screen-lab10-r4",
          "AI4S-MVCNET-mvcnet-source-factorized-head-screen-lab10-r2",
          "AI4S-MVCNET-mvcnet-source-risk-screen-lab10-r1",
          "AI4S-MVCNET-mvcnet-vogr-d0-diagnostic-lab10-r1",
          "AI4S-MVCNET-mvcnet-conv-sam-screen-lab10-r7",
          "AI4S-MVCNET-mvcnet-srtd-d0-diagnostic-lab10-r1"
        ]
      },
      "record": "ai4s/programs/mvcnet/research/discover_next_20261007/DESIGN_TRANSITION.json",
      "recorded_at": "2026-10-07T10:49:47.296083+00:00",
      "research_brief": {
        "path": "ai4s/programs/mvcnet/research/discover_next_20261007/RESEARCH_BRIEF.md",
        "sha256": "8b12d317fb3432f2bcf6602d561ce2bdefb08ef5f7c7504d239d2360208e4ddf"
      },
      "run_action": "DESIGN_ONLY",
      "runtime_status_preserved": "COMPLETE_MAX_ROUNDS",
      "sha256": "259851ae3385f4244ca19a4405355d272ee6a42af33d72ac4e78a4dc2056e0b9",
      "status": "DESIGN_READY_QUALIFICATION_PENDING",
      "superseded_as_current_design_at": "2026-10-09T14:03:40.583171+08:00",
      "superseded_reason": "consumed by head-meta campaign and closed by r4; preserve historical qualification snapshot"
    }
  ],
  "discovery_transition": {
    "decision": "DISCOVER_NEXT",
    "execution_authorized": false,
    "governance_chain_id": "mvcnet-transaction-v3.1",
    "next_design": {
      "arms": [
        "S0",
        "N0",
        "P0",
        "C0"
      ],
      "data_scope_id": "prospective-seven-source-developmental-not-frozen",
      "eligible_for_training": false,
      "execution_authorized": false,
      "intervention_id": "augmentation-readout-separation-v01",
      "mechanism_contrasts": [
        "P0-N0",
        "P0-C0"
      ],
      "method_originality": "known-mechanism-adaptation; novelty-unverified",
      "primary_contrast": "P0-S0",
      "qualification_state": "synthetic_only; actual_runner_GPU_and_frozen_contract_pending",
      "question_id": "augmentation-specific-training-readout",
      "review_verdict": "ACCEPT_WITH_LIMITS"
    },
    "record": "ai4s/programs/mvcnet/research/discover_next_20261009/DESIGN_TRANSITION.json",
    "recorded_at": "2026-10-09T14:03:40.583171+08:00",
    "research_brief": {
      "path": "ai4s/programs/mvcnet/research/discover_next_20261009/RESEARCH_BRIEF.md",
      "sha256": "fc9529a2a4223cd65c9e4d3f90d986e79e26c85d5a04a03d9a5e1ff8817e4b34"
    },
    "run_action": "DESIGN_ONLY",
    "runtime_status_preserved": "COMPLETE_MAX_ROUNDS",
    "sha256": "b0b279bfddc7484bc0828df87e355423f84b23bea418cbfe585f55c6573d9cfd",
    "status": "DESIGN_READY_QUALIFICATION_PENDING"
  },
  "engineering_diagnosis": {
    "contract": "programs\\mvcnet\\research\\conv_sam\\gpu_diagnosis_r3_20260928\\diagnosis_contract.json",
    "role": "bounded_engineering_fault_reproduction_no_scientific_intake",
    "run_id": "2026-09-28_conv_sam_r3_gpu_trace",
    "status": "COMPLETE_TECHNICAL_ONLY",
    "verification": "programs\\mvcnet\\research\\conv_sam\\GPU_DIAGNOSIS_VERIFY.json"
  },
  "engineering_state_repairs": [
    {
      "at": "2026-09-28T09:51:15.225883+00:00",
      "budget_check": {
        "allowed": true,
        "estimate_basis": "runtime_anchor",
        "expected_training_hours": 7.0,
        "reason": "fits remaining budget",
        "remaining_hours": 8.372
      },
      "reason": "extend-campaign preserves BUDGET_EXHAUSTED despite sufficient newly authorized budget; restore already authorized r4 READY without resetting clocks or authorization"
    }
  ],
  "evidence_status": "campaign_active_with_archived_evidence_only_no_claim_release",
  "external_interruption_recovery": {
    "failed_run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
    "reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
    "recorded_at": "2026-12-18T18:29:34.787226+00:00",
    "replacement_round_id": "mvcnet-002-utility-auxiliary-removal-v1-r2",
    "report": "ai4s/programs/mvcnet/research/auxiliary_removal_002_20261218/shared_r2/REDEPLOYMENT.json",
    "research_gate": {
      "hypothesis_id": "mvcnet-auxiliary-removal-002-v1",
      "module_id": "src.models.ai4s.mvcnet.auxiliary_removal",
      "paired_seed_cap": 5,
      "paired_seeds_after_freeze": [
        0,
        4
      ],
      "transition": "SCREEN_NEW"
    }
  },
  "failed_attempts": [
    {
      "detail": "entrypoint exit=1",
      "failed_run_id": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1-check",
      "failed_status": "failed",
      "reason": "missing_DBConformer_import_dependency_before_P1_check",
      "recorded_at": "2026-08-30T05:40:20.694905+00:00",
      "repaired_by_bundle_id": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1_bundle_r1b",
      "repaired_by_run_prefix": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1b",
      "round_id": "mvcnet-r01-vcn-p1-new-seed-stability-v0.1"
    },
    {
      "detail": "entrypoint exit=1",
      "failed_run_id": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024-full-w1",
      "failed_status": "failed",
      "reason": "scheduler-only_priority_field_violated_strict_frozen_task_schema_before_training",
      "recorded_at": "2026-08-31T17:18:35.803010+00:00",
      "repaired_by_bundle_id": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_bundle_fixed1024_r1b",
      "repaired_by_run_prefix": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024_r1b",
      "round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0"
    },
    {
      "evidence_status": "user_terminal_report_not_verified_intake",
      "failed_run_id": "2026-09-06_mvcnet_tapr_lab10_r2-full-w1",
      "failed_status": "FAILED_USER_REPORTED",
      "reason": "Adam post-step hook API unavailable",
      "recorded_at": "2026-09-06T10:27:20.341324+00:00",
      "repaired_by_bundle_id": "2026-09-06_mvcnet_tapr_lab10_bundle_r3",
      "repaired_by_run_prefix": "2026-09-06_mvcnet_tapr_lab10_r3",
      "round_id": "mvcnet-tapr-v0.1-screen-lab10-r1",
      "source_report_sha256": "21ee877f98f9878be48728f7167c0d1106849f8eb1357e5f0cee2b9155d7e37e"
    },
    {
      "failed_run_id": "2026-09-06_mvcnet_tapr_lab10_r3-full-w1",
      "reason": "resource queue consumed legacy 1800 second smoke timeout",
      "repaired_by_run_prefix": "2026-09-07_mvcnet_tapr_lab10_r4",
      "scientific_result": false,
      "source_ledger_sha256": "78f06469f4096fb5f18d7c29e8df6ebe310d2d87f7b3813f3929c8d69f35b9cb"
    },
    {
      "failed_run_id": "2026-09-07_mvcnet_tapr_lab10_r4-full-w1",
      "reason": "eight nonfinite parameter failures, all on GPU2",
      "repaired_by_run_prefix": "2026-09-07_mvcnet_tapr_lab10_r5",
      "source_archive_sha256": "8356e71140d237b4dcc7c7f478d9243239fca5928f4b7f5716f8594f335c3bef"
    },
    {
      "failed_run_id": "2026-09-07_mvcnet_vogr_lab10_r2-full-w1",
      "reason": "seven nonfinite parameter failures, all on GPU2",
      "repaired_by_run_prefix": "2026-09-07_mvcnet_vogr_lab10_r3",
      "source_archive_sha256": "e73a39c872bbd595770614da736c6a093c2e772ff03226d2c6738cac001812aa"
    },
    {
      "attempt_class": "user_authorized_scheduler_repair_before_any_fit",
      "failed_run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
      "failure_ledger_sha256": "32fb9bcef382f746672b28ad816ee5a0994e599d4969b9ae77fa157f12ae690e",
      "partial_artifacts_eligible": false,
      "reason": "whole-account lock blocked independent GPUs",
      "recorded_at": "2026-09-07T18:29:28.029390+00:00",
      "repaired_by_run_prefix": "2026-09-08_mvcnet_ocst_lab10_r2",
      "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1",
      "scientific_result": false,
      "source_run": {
        "bundle_id": "2026-09-08_mvcnet_ocst_lab10_bundle_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T17:56:46.319278+00:00",
          "path": "ai4s/_work/ocst_20260908/remote_launch/transaction_status.json",
          "sha256": "5c7935f528cf792fdb9b00b62774f32e06e50dd674fded64cebf3092a63b2f79",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.917,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-09-07T17:55:37.115168+00:00",
        "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1",
        "run_prefix": "2026-09-08_mvcnet_ocst_lab10_r1",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-07T17:56:46.319278+00:00",
            "result": {
              "action": "UPLOADED_VERIFIED",
              "receipt": "ai4s/programs/mvcnet/research/OCST_UPLOAD_RECEIPT_20260908.json"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-07T17:56:46.319278+00:00",
            "result": {
              "action": "REMOTE_ACCEPTED",
              "pid": "[REDACTED_MACHINE]",
              "receipt_sha256": "5c7935f528cf792fdb9b00b62774f32e06e50dd674fded64cebf3092a63b2f79",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T17:56:47.797768+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d622d22d7074801c3ce8aea9c5cd28a912a51869edc8c1e200e1724baee65555",
                "execution_seconds": 3.4682133197784424,
                "queue_seconds": 44.229721546173096,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r1",
                "waiting_for_resources": true,
                "wall_seconds": 47.69793486595154
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T17:57:44.666044+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d622d22d7074801c3ce8aea9c5cd28a912a51869edc8c1e200e1724baee65555",
                "execution_seconds": 3.4672019481658936,
                "queue_seconds": 101.10063004493713,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r1",
                "waiting_for_resources": true,
                "wall_seconds": 104.56783199310303
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T18:07:03.281334+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d622d22d7074801c3ce8aea9c5cd28a912a51869edc8c1e200e1724baee65555",
                "execution_seconds": 3.467240810394287,
                "queue_seconds": 659.9768307209015,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r1",
                "waiting_for_resources": true,
                "wall_seconds": 663.4440715312958
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T18:20:00.195072+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d622d22d7074801c3ce8aea9c5cd28a912a51869edc8c1e200e1724baee65555",
                "execution_seconds": 3.4663069248199463,
                "queue_seconds": 1044.9685266017914,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r1",
                "waiting_for_resources": false,
                "wall_seconds": 1048.4348335266113
              }
            }
          }
        ]
      },
      "zero_fit_tasks_verified": true
    },
    {
      "attempt_class": "actual_execution_timeout_with_oom_partial_results",
      "failed_run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
      "partial_failure_capture_sha256": "0742ff38c2a3fe77ebd4920c9eed22e00caef00a454c1eefec958a34553073f8",
      "partial_successes": 34,
      "recorded_at": "2026-09-08T04:46:53.855070+00:00",
      "repaired_by_run_prefix": "2026-09-08_mvcnet_ocst_lab10_r3",
      "scientific_result": false,
      "source_run": {
        "bundle_id": "2026-09-08_mvcnet_ocst_lab10_bundle_r2",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T18:30:46.997431+00:00",
          "path": "ai4s/_work/ocst_20260908/r2_launch/transaction_status.json",
          "sha256": "8fa286812d4f2863ac39111570698b74811986f06829d23e33d4a45b987843e2",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.917,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-09-07T18:29:28.029390+00:00",
        "retry_of": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
        "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1-repair1",
        "run_prefix": "2026-09-08_mvcnet_ocst_lab10_r2",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-07T18:30:46.997431+00:00",
            "result": {
              "action": "UPLOADED_VERIFIED",
              "receipt": "ai4s/programs/mvcnet/research/OCST_R2_UPLOAD_RECEIPT_20260908.json"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-07T18:30:46.997431+00:00",
            "result": {
              "action": "REMOTE_ACCEPTED",
              "pid": "[REDACTED_MACHINE]",
              "receipt_sha256": "8fa286812d4f2863ac39111570698b74811986f06829d23e33d4a45b987843e2",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T18:31:38.377396+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "14c6996542e8156d2317325a109d21d9c8962c551d8a21983b2ccc861024081c",
                "execution_seconds": 83.15452837944031,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r2",
                "waiting_for_resources": false,
                "wall_seconds": 83.15452837944031
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T04:36:58.762237+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "14c6996542e8156d2317325a109d21d9c8962c551d8a21983b2ccc861024081c",
                "execution_seconds": 27072.47567009926,
                "queue_seconds": 3115.0681054592133,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r2",
                "waiting_for_resources": false,
                "wall_seconds": 30187.54377555847
              }
            }
          }
        ]
      }
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "engineering_reason": "User instructed no concurrency-count caps; planned scheduler-only interruption and immutable recovery",
      "failed_run_id": "2026-09-10_mvcnet_sfh_lab10_r1-full-w1",
      "partial_artifacts_eligible": "engineering_reuse_until_verified_intake",
      "recorded_at": "2026-09-10T07:34:27.292111+00:00",
      "recovery_manifest": "ai4s/programs/mvcnet/staging/2026-09-10_mvcnet_sfh_lab10_bundle_r2/recovery_source/manifest.json",
      "rerun_task_ids": [
        "N0-seed31-subject2",
        "S0-seed31-subject3",
        "P0-seed31-subject3",
        "N0-seed31-subject3",
        "S0-seed31-subject4",
        "P0-seed31-subject4",
        "N0-seed31-subject4",
        "S0-seed31-subject5",
        "P0-seed31-subject5",
        "N0-seed31-subject5",
        "S0-seed31-subject6",
        "P0-seed31-subject6",
        "N0-seed31-subject6",
        "S0-seed31-subject7",
        "P0-seed31-subject7",
        "N0-seed31-subject7",
        "S0-seed31-subject8",
        "P0-seed31-subject8",
        "N0-seed31-subject8",
        "S0-seed32-subject0",
        "P0-seed32-subject0",
        "N0-seed32-subject0",
        "S0-seed32-subject1",
        "P0-seed32-subject1",
        "N0-seed32-subject1",
        "S0-seed32-subject2",
        "P0-seed32-subject2",
        "N0-seed32-subject2",
        "S0-seed32-subject3",
        "P0-seed32-subject3",
        "N0-seed32-subject3",
        "S0-seed32-subject4",
        "P0-seed32-subject4",
        "N0-seed32-subject4",
        "S0-seed32-subject5",
        "P0-seed32-subject5",
        "N0-seed32-subject5",
        "S0-seed32-subject6",
        "P0-seed32-subject6",
        "N0-seed32-subject6",
        "S0-seed32-subject7",
        "P0-seed32-subject7",
        "N0-seed32-subject7",
        "S0-seed32-subject8",
        "P0-seed32-subject8",
        "N0-seed32-subject8"
      ],
      "reused_task_ids": [
        "N0-seed31-subject0",
        "N0-seed31-subject1",
        "P0-seed31-subject0",
        "P0-seed31-subject1",
        "P0-seed31-subject2",
        "S0-seed31-subject0",
        "S0-seed31-subject1",
        "S0-seed31-subject2"
      ],
      "round_id": "mvcnet-source-factorized-head-screen-lab10-r1",
      "scientific_decision": false,
      "source_ledger": "ai4s/programs/mvcnet/research/source_factorized_head/repair_r2/capture/run/transaction_status.json"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-energy-complementarity-20260910",
      "engineering_reason": "authorized energy device diagnostic recovery after nonfinite on GPU2 and scheduler family OOM",
      "failed_run_id": "2026-09-10_mvcnet_energy_lab10_r1-full-w1",
      "partial_artifacts_eligible": "engineering_reuse_until_verified_intake",
      "recorded_at": "2026-09-11T09:01:05.901282+00:00",
      "recovery_manifest": "ai4s/programs/mvcnet/staging/2026-09-11_mvcnet_energy_lab10_bundle_r2/recovery_source/manifest.json",
      "rerun_task_ids": [
        "C0-seed33-subject7",
        "C0-seed34-subject2",
        "C0-seed34-subject4",
        "S0-seed34-subject5",
        "S0-seed34-subject8",
        "C0-seed34-subject8",
        "P0-seed34-subject8"
      ],
      "reused_task_ids": [
        "C0-seed33-subject0",
        "C0-seed33-subject1",
        "C0-seed33-subject2",
        "C0-seed33-subject3",
        "C0-seed33-subject4",
        "C0-seed33-subject5",
        "C0-seed33-subject6",
        "C0-seed33-subject8",
        "C0-seed34-subject0",
        "C0-seed34-subject1",
        "C0-seed34-subject3",
        "C0-seed34-subject5",
        "C0-seed34-subject6",
        "C0-seed34-subject7",
        "P0-seed33-subject0",
        "P0-seed33-subject1",
        "P0-seed33-subject2",
        "P0-seed33-subject3",
        "P0-seed33-subject4",
        "P0-seed33-subject5",
        "P0-seed33-subject6",
        "P0-seed33-subject7",
        "P0-seed33-subject8",
        "P0-seed34-subject0",
        "P0-seed34-subject1",
        "P0-seed34-subject2",
        "P0-seed34-subject3",
        "P0-seed34-subject4",
        "P0-seed34-subject5",
        "P0-seed34-subject6",
        "P0-seed34-subject7",
        "S0-seed33-subject0",
        "S0-seed33-subject1",
        "S0-seed33-subject2",
        "S0-seed33-subject3",
        "S0-seed33-subject4",
        "S0-seed33-subject5",
        "S0-seed33-subject6",
        "S0-seed33-subject7",
        "S0-seed33-subject8",
        "S0-seed34-subject0",
        "S0-seed34-subject1",
        "S0-seed34-subject2",
        "S0-seed34-subject3",
        "S0-seed34-subject4",
        "S0-seed34-subject6",
        "S0-seed34-subject7"
      ],
      "round_id": "mvcnet-energy-complementarity-screen-lab10-r1",
      "scientific_decision": false,
      "source_ledger": "ai4s/programs/mvcnet/research/energy_complementarity/failure_capture_r1/run/transaction_status.json"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-energy-complementarity-20260910",
      "engineering_reason": "bounded operational retry after nonfinite diagnostic was not reproduced; original scheduler OOM remains; root cause unresolved",
      "failed_run_id": "2026-09-11_mvcnet_energy_lab10_r2-full-w1",
      "partial_artifacts_eligible": "engineering_reuse_until_verified_intake",
      "recorded_at": "2026-09-11T09:10:36.901187+00:00",
      "recovery_manifest": "ai4s/programs/mvcnet/staging/2026-09-11_mvcnet_energy_lab10_bundle_r3/recovery_source/manifest.json",
      "rerun_task_ids": [
        "C0-seed33-subject7",
        "C0-seed34-subject2",
        "C0-seed34-subject4",
        "S0-seed34-subject5",
        "S0-seed34-subject8",
        "C0-seed34-subject8",
        "P0-seed34-subject8"
      ],
      "reused_task_ids": [
        "C0-seed33-subject0",
        "C0-seed33-subject1",
        "C0-seed33-subject2",
        "C0-seed33-subject3",
        "C0-seed33-subject4",
        "C0-seed33-subject5",
        "C0-seed33-subject6",
        "C0-seed33-subject8",
        "C0-seed34-subject0",
        "C0-seed34-subject1",
        "C0-seed34-subject3",
        "C0-seed34-subject5",
        "C0-seed34-subject6",
        "C0-seed34-subject7",
        "P0-seed33-subject0",
        "P0-seed33-subject1",
        "P0-seed33-subject2",
        "P0-seed33-subject3",
        "P0-seed33-subject4",
        "P0-seed33-subject5",
        "P0-seed33-subject6",
        "P0-seed33-subject7",
        "P0-seed33-subject8",
        "P0-seed34-subject0",
        "P0-seed34-subject1",
        "P0-seed34-subject2",
        "P0-seed34-subject3",
        "P0-seed34-subject4",
        "P0-seed34-subject5",
        "P0-seed34-subject6",
        "P0-seed34-subject7",
        "S0-seed33-subject0",
        "S0-seed33-subject1",
        "S0-seed33-subject2",
        "S0-seed33-subject3",
        "S0-seed33-subject4",
        "S0-seed33-subject5",
        "S0-seed33-subject6",
        "S0-seed33-subject7",
        "S0-seed33-subject8",
        "S0-seed34-subject0",
        "S0-seed34-subject1",
        "S0-seed34-subject2",
        "S0-seed34-subject3",
        "S0-seed34-subject4",
        "S0-seed34-subject6",
        "S0-seed34-subject7"
      ],
      "round_id": "mvcnet-energy-complementarity-screen-lab10-r2",
      "scientific_decision": false,
      "source_ledger": "ai4s/programs/mvcnet/research/energy_complementarity/recovery_r2/capture/run/transaction_status.json"
    },
    {
      "attempt_class": "user_authorized_scheduler_repair_before_any_fit",
      "campaign_id": "mvcnet-source-selection-transfer-d0-20260911",
      "failed_run_id": "2026-09-11_mvcnet_sstd0_lab10_r1-full-w1",
      "failure_ledger_sha256": "3729b7e29f156e399a816bb4703c1cc045e54277e5428c05d499297b8d7034be",
      "partial_artifacts_eligible": false,
      "reason": "r1 smoke timeout during resource admission; no scientific task started",
      "recorded_at": "2026-09-12T08:37:33.697491+00:00",
      "repaired_by_bundle_id": "2026-09-12_mvcnet_sstd0_lab10_bundle_r2",
      "repaired_by_run_prefix": "2026-09-12_mvcnet_sstd0_lab10_r2",
      "round_id": "mvcnet-source-selection-transfer-d0-lab10-r1",
      "scientific_result": false,
      "source_contract_sha256": "6af4a173b4d12a501527c4c96b66efb679273f0f71a0c5a9cc594da5bd75f68e",
      "zero_fit_tasks_verified": true
    },
    {
      "reason": "USER_RESOURCE_REVISION_7680_TOTAL",
      "recorded_at": "2026-09-13T01:04:10.603742+00:00",
      "repaired_by_run_prefix": "2026-09-13_mvcnet_sstd0_lab10_r3",
      "round_id": "mvcnet-source-selection-transfer-d0-lab10-r2",
      "scientific_result": false,
      "source_contract_sha256": "444a985cef226691e75e0243814f5e7d6ca7f726098341c349ab46395f87423a",
      "source_ledger_sha256": "89bc814a3633e69991809e4148a41533e75093994a1c0824a10a22aed07807fa",
      "source_run_id": "2026-09-12_mvcnet_sstd0_lab10_r2-full-w1",
      "source_smoke_preserved": true,
      "stop_receipt_sha256": "6433b3d7942caf18ef8fdec6429784ad04f998b90940e3a4fffa55e101491810"
    },
    {
      "contract_sha256": "da616313867f0097ab132b750c141554ed09e125fa6ebc4cfad32bdb1f3fa2eb",
      "reason": "execution_budget_stop_extended_by_user",
      "recorded_at": "2026-09-13T05:29:12.094452+00:00",
      "remaining_tasks": [
        "train-seed36-outer0",
        "train-seed36-outer1",
        "train-seed36-outer2",
        "train-seed36-outer3",
        "train-seed36-outer4",
        "train-seed36-outer5",
        "train-seed36-outer6",
        "train-seed36-outer7",
        "train-seed36-outer8"
      ],
      "replacement_run_id": "2026-09-13_mvcnet_sstd0_lab10_r4-full-w1",
      "reused_tasks": [
        "train-seed35-outer0",
        "train-seed35-outer1",
        "train-seed35-outer2",
        "train-seed35-outer3",
        "train-seed35-outer4",
        "train-seed35-outer5",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed35-outer8"
      ],
      "run_id": "2026-09-13_mvcnet_sstd0_lab10_r3-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260913-r3"
    },
    {
      "contract_sha256": "8e6bb74ef9c449bcf5d1599eb41574184421ea3a5d68156fe1e271033a644a60",
      "reason": "cuda_oom_bounded_missing_only_recovery",
      "recorded_at": "2026-09-13T16:55:24.642375+00:00",
      "remaining_tasks": [
        "train-seed36-outer4",
        "train-seed36-outer5",
        "train-seed36-outer6",
        "train-seed36-outer7",
        "train-seed36-outer8"
      ],
      "replacement_run_id": "2026-09-14_mvcnet_sstd0_lab10_r5-full-w1",
      "reused_tasks": [
        "train-seed35-outer5",
        "train-seed35-outer0",
        "train-seed35-outer3",
        "train-seed35-outer8",
        "train-seed35-outer1",
        "train-seed35-outer2",
        "train-seed35-outer4",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed36-outer3",
        "train-seed36-outer0",
        "train-seed36-outer2",
        "train-seed36-outer1"
      ],
      "run_id": "2026-09-13_mvcnet_sstd0_lab10_r4-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260913-r4"
    },
    {
      "contract_sha256": "e2a567a1d84a706ebb04b028f1218ea269ea10375b78bbb0aeb2f11ded245ca3",
      "reason": "cuda_oom_bounded_missing_only_recovery",
      "recorded_at": "2026-09-14T04:22:27.235564+00:00",
      "remaining_tasks": [
        "train-seed36-outer8"
      ],
      "replacement_run_id": "2026-09-14_mvcnet_sstd0_lab10_r6-full-w1",
      "reused_tasks": [
        "train-seed35-outer5",
        "train-seed36-outer3",
        "train-seed35-outer0",
        "train-seed36-outer0",
        "train-seed35-outer3",
        "train-seed36-outer2",
        "train-seed35-outer8",
        "train-seed35-outer1",
        "train-seed36-outer1",
        "train-seed35-outer2",
        "train-seed35-outer4",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed36-outer7",
        "train-seed36-outer4",
        "train-seed36-outer5",
        "train-seed36-outer6"
      ],
      "run_id": "2026-09-14_mvcnet_sstd0_lab10_r5-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260914-r5"
    },
    {
      "contract_sha256": "42e57443ab22da82bd686dbedae420bf404581ba2c2e1830b5229e0385cb6664",
      "reason": "cuda_oom_bounded_missing_only_recovery",
      "recorded_at": "2026-09-14T14:46:08.342240+00:00",
      "remaining_tasks": [
        "train-seed36-outer8"
      ],
      "replacement_run_id": "2026-09-14_mvcnet_sstd0_lab10_r7-full-w1",
      "reused_tasks": [
        "train-seed35-outer5",
        "train-seed36-outer3",
        "train-seed35-outer0",
        "train-seed36-outer0",
        "train-seed35-outer3",
        "train-seed36-outer2",
        "train-seed35-outer8",
        "train-seed35-outer1",
        "train-seed36-outer1",
        "train-seed35-outer2",
        "train-seed35-outer4",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed36-outer7",
        "train-seed36-outer4",
        "train-seed36-outer5",
        "train-seed36-outer6"
      ],
      "run_id": "2026-09-14_mvcnet_sstd0_lab10_r6-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260914-r6"
    },
    {
      "contract_sha256": "f0f463f54dc2186e0bfca5d728c497f5a92f2adbe1fb546eeca44548de756242",
      "reason": "cross_check_model_return_interface_repair_no_training",
      "recorded_at": "2026-09-14T15:28:04.530324+00:00",
      "remaining_tasks": [],
      "replacement_run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
      "reused_tasks": [
        "train-seed36-outer7",
        "train-seed35-outer5",
        "train-seed36-outer3",
        "train-seed35-outer0",
        "train-seed36-outer0",
        "train-seed35-outer3",
        "train-seed36-outer2",
        "train-seed36-outer4",
        "train-seed35-outer8",
        "train-seed35-outer1",
        "train-seed36-outer1",
        "train-seed35-outer2",
        "train-seed36-outer5",
        "train-seed35-outer4",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed36-outer6",
        "train-seed36-outer8"
      ],
      "run_id": "2026-09-14_mvcnet_sstd0_lab10_r7-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260914-r7"
    },
    {
      "attempt_class": "planned_capacity_adjustment",
      "contract_sha256": "38b88c774f9c2349edbeb7e5b492c2ed81ccad420ee2456afeed2ed93696acb0",
      "evidence_ref": "ai4s/programs/mvcnet/research/shared_subnetwork/resource_r2/STOP_EVIDENCE.json",
      "reason": "user requests measured-peak plus512MiB reserve; no tasks started",
      "recorded_at": "2026-09-14T17:51:35.500045+00:00",
      "replacement_run_id": "2026-09-15_mvcnet_ssn_lab10_r2-full-w1",
      "run_id": "2026-09-15_mvcnet_ssn_lab10_r1-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r1"
    },
    {
      "attempt_class": "bounded_oom_missing_only_recovery",
      "contract_sha256": "fd497d056abc9cdacb39fc6627d28dee3a1df632f16599c0d301bec43649d5d0",
      "evidence_ref": "ai4s/programs/mvcnet/research/shared_subnetwork/recovery_r3/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-15T07:06:13.012664+00:00",
      "remaining_training": 42,
      "replacement_run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
      "reused_training": 12,
      "run_id": "2026-09-15_mvcnet_ssn_lab10_r2-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r2"
    },
    {
      "attempt_class": "bounded_oom_missing_smoke_recovery",
      "contract_sha256": "836317c6e1e20d6cd7a1e3afbf63344f6073b0fb89c2a627a681190e006c0913",
      "evidence_ref": "ai4s/programs/mvcnet/research/contrastive_factorial/recovery_r2/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-15T17:26:41.540391+00:00",
      "replacement_run_id": "2026-09-15_mvcnet_ccf_lab10_r2-full-w1",
      "run_id": "2026-09-15_mvcnet_ccf_lab10_r1-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r1"
    },
    {
      "attempt_class": "bounded_oom_missing_training_recovery",
      "contract_sha256": "5edad2203718cffb02d1cba9d5476388b7665ee4bfe750b58d6bc728fa304ec5",
      "evidence_ref": "ai4s/programs/mvcnet/research/contrastive_factorial/recovery_r3/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-16T04:01:08.957913+00:00",
      "replacement_run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
      "run_id": "2026-09-15_mvcnet_ccf_lab10_r2a-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r2a"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "7951dede3c3d527306f68c8bc38433ea18629e851efe35af71fc350f0b96107a",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r2/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-17T05:44:14.865920+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r2-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r1-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 0,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r1"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "afa7aa5a347e5e5489dcd78ffd63d9fda87f4b869928750699c0ff26f98e9ebe",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r3/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-17T05:51:26.834512+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r3-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r2-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 0,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r2"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "c28be88306c78e28ba4abdcb6cfbc6bc457ed2cd1bda88f060e1ec2dfb2a910c",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r4/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r4/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R4.md",
      "explicit_user_authorization_sha256": "3ab071b65584650c799c9a3df5ad0f1a054b5dba384101dd169be12aa14b4750",
      "manual_extra_repair": true,
      "recorded_at": "2026-09-17T09:15:01.550182+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r4-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r3-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 2,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r3"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "287d183c7af5f8efc5698b3d8f67c37f22da5425d8268679afc0a1e00a1037d6",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r5/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r5/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R5.md",
      "explicit_user_authorization_sha256": "a0a901235d26ef53bd1a0b08f27e54ca14f13492ea7c7fb1bd709463654e958e",
      "manual_extra_repair": true,
      "recorded_at": "2026-09-17T13:01:54.981952+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r5-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r4-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 5,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r4",
      "unstarted_tasks": 51
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "546201575438b4c1a2922996313bc01410a049b33971d952647e873528501199",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r6/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r6/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R6.md",
      "explicit_user_authorization_sha256": "3885dc0b11099d4d1b7040f95284ec3ddd460df6d6e8d14947f575606e3d8470",
      "manual_extra_repair": true,
      "recorded_at": "2026-09-18T06:56:01.504893+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r6-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r5-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 13,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r5",
      "unstarted_tasks": 43
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "3bbdf04f094bb2dab326513a49939bc53fc8608c28a20ab3142cd12a76db5a3e",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r7/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r7/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R7.md",
      "explicit_user_authorization_sha256": "044183dc4b92c48aac1a02f4c1ae0ff77c14429e4536467be3d87b9e6b52988e",
      "incomplete_train": 13,
      "manual_extra_repair": true,
      "recorded_at": "2026-09-19T02:21:52.463417+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r7-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r6-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 44,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r6"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "2b4e683ca16eb48ead0a004ba5a3148b6622a67d0a44aa9a2c08b05949892028",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r8/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r8/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R8.md",
      "explicit_user_authorization_sha256": "d3ee0cfef52ca1669951610d25ca3efc662e24f4b66d4efe3e0164e55130a492",
      "incomplete_train": 1,
      "manual_extra_repair": true,
      "recorded_at": "2026-09-19T07:43:26.307662+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r7-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 56,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r7"
    },
    {
      "attempt_class": "engineering_missing_check_recovery",
      "authorization_ref": "ai4s/programs/mvcnet/research/dual_atom/repair3/AUTHORIZATION.md",
      "campaign_id": "mvcnet-dual-atom-20260920",
      "reason": "one terminal cuDNN backend check failure, oom=false",
      "recorded_at": "2026-09-23T06:40:11.911056+00:00",
      "remaining_check": [
        "check-N0-seed44-outer8"
      ],
      "replacement_run_id": "2026-09-23_mvcnet_mv03_lab10_r3-full-w1",
      "reused_check": 71,
      "reused_train": 72,
      "scientific_result": false,
      "source_contract_sha256": "446be208600284dfc3041a39f603463770fd63f7020632f8a4ff421dc64dc0fe",
      "source_inventory_sha256": "ca7a223b4dd5f853baf8df22d6b1a8f571e27f82bd21a1e609df335ff370b15f",
      "source_ledger_sha256": "57dc5695ac7155132bd4dcc84749d3cecb6cadc0052b5f7dedae3d2393da3b33",
      "source_run_id": "2026-09-21_mvcnet_mv03_lab10_r2-full-w1",
      "source_transaction_id": "mvcnet-dual-atom-tx-20260921-r2"
    },
    {
      "attempt_class": "engineering_technical_telemetry_recovery",
      "authorization_ref": "ai4s/programs/mvcnet/research/dual_atom/repair4/AUTHORIZATION.md",
      "campaign_id": "mvcnet-dual-atom-20260920",
      "reason": "r3 smoke execution complete but P0/C0 full-process-memory telemetry absent",
      "recorded_at": "2026-09-24T01:40:59.804767+00:00",
      "remaining_check": [
        "check-N0-seed44-outer8"
      ],
      "replacement_run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
      "reused_check": 71,
      "reused_smoke": 4,
      "reused_train": 72,
      "scientific_result": false,
      "source_contract_sha256": "f2e720a332d8d995978f763066c55abc793100f2aaa1aa016bc33cf879b53f26",
      "source_inventory_sha256": "1733b6955353f05394cbbd6db62bdca936d0dd3233a70374235b8cf29c446cfb",
      "source_ledger_sha256": "ec6d998194b98c8801ad64d5e0299cffd69396a56f5dd660a337d59d44362824",
      "source_run_id": "2026-09-23_mvcnet_mv03_lab10_r3-full-w1",
      "source_transaction_id": "mvcnet-dual-atom-tx-20260923-r3"
    },
    {
      "attempt_class": "engineering_finite_cudnn_retry",
      "authorization_ref": "ai4s/programs/mvcnet/research/ordered_pool/repair2/AUTHORIZATION.md",
      "campaign_id": "mvcnet-ordered-pool-20260925",
      "recorded_at": "2026-09-25T15:11:53.754479+00:00",
      "remaining_check": 54,
      "remaining_train": [
        "train-P0-seed49-outer2"
      ],
      "replacement_run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
      "reused_train": 53,
      "scientific_result": false,
      "source_contract_sha256": "0c0f1a6c505b02d3273c60a67dc550739761e0c709e5a65257fbbb349822f92e",
      "source_inventory_sha256": "06ec9ce028fbf92fa3c50b2c8156f46652e685555396225d8873b22e5f47b35a",
      "source_run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r1-full-w1",
      "source_transaction_id": "mvcnet-ordered-pool-tx-20260925-r1"
    },
    {
      "attempt_class": "engineering_post_training_seal_metadata_recovery",
      "authorization_ref": "ai4s/programs/mvcnet/research/source_head_meta/recovery_r3/AUTHORIZATION.md",
      "budget_clock_preserved": true,
      "campaign_id": "mvcnet-source-head-meta-20261008",
      "failed_run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
      "new_dispatch_training_equivalent_units": 9,
      "reason": "all 72 training fits succeeded; global seal metadata identity mismatch",
      "recorded_at": "2026-10-08T09:04:34.507439+00:00",
      "remaining_tasks": 73,
      "replacement_run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
      "reused_technical": 23,
      "reused_train": 72,
      "round_id": "mvcnet-source-head-meta-screen-ccmu-r2",
      "scientific_result": false,
      "source_contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
      "source_ledger_sha256": "be285b3f5e70650ecd07eafd3500913865501e3f66c124a4bac4951c13f568b6",
      "source_manifest_sha256": "e055dfd5152b81a6a00c65a4f36906921aedd2efddfd6302fb1c5553aa804d22",
      "source_report_sha256": "f05a6bc75a28c68ca5cef1b92fb1953016b3b03a8a5b0e46f3a6734886a58c17",
      "source_run": {
        "bundle_id": "2026-10-08_mvcnet_source_head_meta_ccmu_bundle_r2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 81,
        "estimated_training_hours": 16.667,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 168,
        "recorded_at": "2026-10-07T17:37:46.338352+00:00",
        "round_id": "mvcnet-source-head-meta-screen-ccmu-r2",
        "run_prefix": "2026-10-08_mvcnet_source_head_meta_ccmu_r2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-07T17:38:26.550237+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-07T17:38:28.337643+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-07T17:38:41.338575+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "coverage",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
                "execution_seconds": 12.424733638763428,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r2",
                "waiting_for_resources": false,
                "wall_seconds": 12.424733638763428
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-07T17:39:33.209612+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
                "execution_seconds": 64.29411888122559,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r2",
                "waiting_for_resources": false,
                "wall_seconds": 64.29411888122559
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T02:46:27.130840+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
                "execution_seconds": 32878.373270750046,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r2",
                "waiting_for_resources": false,
                "wall_seconds": 32878.373270750046
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T05:31:12.906424+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
                "execution_seconds": 42764.852850437164,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r2",
                "waiting_for_resources": false,
                "wall_seconds": 42764.852850437164
              }
            }
          }
        ]
      }
    },
    {
      "attempt_class": "engineering_post_training_seal_metadata_recovery",
      "authorization_ref": "ai4s/programs/mvcnet/research/source_head_meta/recovery_r4/AUTHORIZATION.md",
      "budget_clock_preserved": true,
      "campaign_id": "mvcnet-source-head-meta-20261008",
      "failed_run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
      "new_dispatch_training_equivalent_units": 9,
      "reason": "r3 check entry rejected seal_summary missing operative/finite/shape/identity; all 72 failures occurred before check-data reads; GPU peak 0",
      "recorded_at": "2026-10-08T09:28:27.036406+00:00",
      "remaining_tasks": 73,
      "replacement_run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
      "reused_technical": 23,
      "reused_train": 72,
      "round_id": "mvcnet-source-head-meta-screen-ccmu-r3",
      "scientific_result": false,
      "source_contract_sha256": "6f24e4ee7de261ef02e8720dfa03e51019d28b000994f21fc2283c2bb97fe983",
      "source_ledger_sha256": "36951ac48d4ad59d84ba62b98ad78e2e6f6364c736de60dd338df4e39a5df179",
      "source_manifest_sha256": "5da3f176f4c049af586767bce033eda15a584c7dcf2b04cf60bc4e2289b3dfea",
      "source_report_sha256": "3518cef9b9a3967b36d076477c046620db45dfa43f688e7a5229dd2b1dee2534",
      "source_run": {
        "bundle_id": "2026-10-08_mvcnet_source_head_meta_ccmu_bundle_r3",
        "contract": "ai4s/programs/mvcnet/research/mvcnet-source-head-meta-screen-ccmu-r3.yaml",
        "contract_sha256": "6f24e4ee7de261ef02e8720dfa03e51019d28b000994f21fc2283c2bb97fe983",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 9,
        "estimated_training_hours": 1.852,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 168,
        "recorded_at": "2026-10-08T09:04:34.507439+00:00",
        "recovery_of": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
        "round_id": "mvcnet-source-head-meta-screen-ccmu-r3",
        "run_prefix": "2026-10-08_mvcnet_source_head_meta_ccmu_r3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-08T09:05:27.949051+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-08T09:05:29.730497+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T09:05:42.063651+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6f24e4ee7de261ef02e8720dfa03e51019d28b000994f21fc2283c2bb97fe983",
                "execution_seconds": 11.654631853103638,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r3",
                "waiting_for_resources": false,
                "wall_seconds": 11.654631853103638
              }
            }
          }
        ]
      }
    },
    {
      "attempt_class": "user_confirmed_redeployment_waiting_resources",
      "engineering_reason": "The original R5 formal Run failed at science node validation before task creation; preserved the failed Run evidence and registered the exact same-round repair1 contract without reusing partial artifacts.",
      "failed_run": {
        "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.89,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-12-02T12:28:12.170854+00:00",
        "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
        "run_prefix": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-02T12:29:30.595455+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-02T12:29:34.654294+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T12:31:44.270306+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "70a2034ab918dcb6d8fc51f62963686f3d27c970030a5853b706b67d45898dde",
                "execution_seconds": 3.9108216762542725,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1",
                "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3.9108216762542725
              }
            }
          }
        ]
      },
      "failed_run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1",
      "partial_artifacts_eligible": false,
      "recorded_at": "2026-12-02T12:43:45.361131+00:00",
      "redeployment_report": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_launch_repair1/REDEPLOYMENT_REPORT.json",
      "round_id": "mvcnet-paired-temporal-binding-001-development-v1"
    },
    {
      "attempt_class": "user_authorized_mvcnet_r5_two_oom_fit_recovery",
      "budget_admission": {
        "billable_elapsed_hours": 25.8339935001742,
        "campaign_cap_hours": 36.0,
        "check_count": 54,
        "completed_fit_count": 18,
        "expected_training_hours": 6.37363551875,
        "fresh_fit_count": 36,
        "parent_manifest_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/PARENT_RECOVERY_MANIFEST.json",
        "parent_manifest_sha256": "78ca61fa76a5d9c991ba8bc96a4160f66e7c9721d677565d6cdf8386fe3ea04f",
        "projected_total_hours": 35.207629018924194,
        "qualification_cost_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/COST_SIZING_RECOVERY5.json",
        "qualification_cost_sha256": "ddb666df16ec8a2d03b60d326e648d927b0130653fb6c75d04030ec3bf48bca7",
        "recovery_cost_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/RECOVERY_COST.json",
        "recovery_cost_sha256": "b4050fd435d20e573b9c4624264db6c72c145289b9041d4a1ea0365666b20de2",
        "reserve_hours": 3.0,
        "within_cap": true
      },
      "checks_started": 0,
      "engineering_reason": "User authorized repair2 for the exact terminal repair1 Run: reuse only the 18 fully completed C fits, rerun the two OOM fits and 34 unstarted fits under the frozen replacement contract, then perform the 54 checks. Independent remote probe confirmed FAILED terminal, no live Run process, and the source manifest/scheduler hashes match the parent manifest.",
      "failed_run": {
        "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-bundle",
        "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_launch_repair1/SCIENCE_RECOVERY5_REPAIR1_CONTRACT.yaml",
        "contract_sha256": "178edb1417426af35cd79787928b27881abfb38dd15669accb54aef44765d228",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.89,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-12-02T12:43:45.362026+00:00",
        "replacement_reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
        "replaces_interrupted_run": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1",
        "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
        "run_prefix": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-02T12:46:55.057471+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-02T12:47:07.859242+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T12:47:23.506098+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "178edb1417426af35cd79787928b27881abfb38dd15669accb54aef44765d228",
                "execution_seconds": 8.100057363510132,
                "queue_seconds": 5.604743957519531,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
                "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.704801321029663
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T14:39:25.091347+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "178edb1417426af35cd79787928b27881abfb38dd15669accb54aef44765d228",
                "execution_seconds": 6564.5286338329315,
                "queue_seconds": 8.268731355667114,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
                "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6572.797365188599
              }
            }
          }
        ]
      },
      "failed_run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
      "oom_fit_attempts": 2,
      "parent_recovery_manifest": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/PARENT_RECOVERY_MANIFEST.json",
      "parent_recovery_manifest_sha256": "78ca61fa76a5d9c991ba8bc96a4160f66e7c9721d677565d6cdf8386fe3ea04f",
      "partial_artifacts_eligible": false,
      "recorded_at": "2026-12-02T15:55:14.404891+00:00",
      "recovery_cost": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/RECOVERY_COST.json",
      "recovery_cost_sha256": "b4050fd435d20e573b9c4624264db6c72c145289b9041d4a1ea0365666b20de2",
      "redeployment_report": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/REDEPLOYMENT_REPORT.json",
      "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
      "scientific_fits": 18,
      "task_attempts": 20,
      "unstarted_fit_tasks": 34
    },
    {
      "attempt_class": "user_confirmed_redeployment_waiting_resources",
      "engineering_reason": "User authorized shared GPU scheduling, GPU 2 and no fixed reserve. Zero attempted tasks on original Run. Keep campaign, measured-cost safeguards and remaining cumulative limits.",
      "failed_run": {
        "bundle_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 30.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-18T14:27:43.416590+00:00",
        "round_id": "mvcnet-002-utility-auxiliary-removal-v1-r1",
        "run_prefix": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-18T14:29:17.095995+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-18T14:29:43.156473+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T14:29:57.892216+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "27af76f601aceb106d2c823a8c021ba4e25379c4830b00ef71e025f5fd647004",
                "execution_seconds": 3.6378183364868164,
                "queue_seconds": 8.202528238296509,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 11.840346574783325
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T18:15:44.302417+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "27af76f601aceb106d2c823a8c021ba4e25379c4830b00ef71e025f5fd647004",
                "execution_seconds": 65.32725787162781,
                "queue_seconds": 13492.61728477478,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 13557.944542646408
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T18:24:36.510990+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "27af76f601aceb106d2c823a8c021ba4e25379c4830b00ef71e025f5fd647004",
                "execution_seconds": 67.50675678253174,
                "queue_seconds": 13952.361799001694,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 14019.868555784225
              }
            }
          }
        ]
      },
      "failed_run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
      "partial_artifacts_eligible": false,
      "recorded_at": "2026-12-18T18:29:34.787226+00:00",
      "redeployment_report": "ai4s/programs/mvcnet/research/auxiliary_removal_002_20261218/shared_r2/REDEPLOYMENT.json",
      "round_id": "mvcnet-002-utility-auxiliary-removal-v1-r1"
    }
  ],
  "frozen_modules": [
    {
      "evidence_record": "ai4s/programs/mvcnet/research/vbr-r1/execution/repair3/analysis_20261029/PRECISE_CLOSURE.json",
      "frozen_at": "2026-10-28T18:31:35.458828+00:00",
      "module_id": "vcn-view-batch-renorm-v01",
      "prohibited_follow_up": [
        "Extra seeds, reruns or gate changes to rescue the exact v01 configuration",
        "Post-result tuning or rebranding of the same v01 BRN schedule, clipping or recipe",
        "Promoting N0 or secondary contrasts to new training or paper Claim without separate authorization"
      ],
      "reason": "Frozen VBR-R1 screen NO_SIGNAL: P0-S0 +0.019290pp, one negative seed,4/9 positive subjects; close only this fixed developmental instance",
      "status": "FROZEN_EVIDENCE_ONLY"
    },
    {
      "evidence_record": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/PRECISE_CLOSURE.json",
      "frozen_at": "2026-11-04T13:06:08.408292+00:00",
      "module_id": "xsn-cross-source-same-class-negative-protection-v01",
      "prohibited_follow_up": [
        "No extra seeds, changed thresholds, masks, temperature or rescue reruns for this exact configuration",
        "No automatic promotion of control arms, recombinations or ACM training"
      ],
      "reason": "Frozen XSN NO_SIGNAL: P0-S0 -0.192901pp, both seeds negative,5/9positive subjects; exact developmental instance only",
      "status": "FROZEN_EVIDENCE_ONLY"
    }
  ],
  "frozen_output_correction_boundary": {
    "basis": "user direction after verified SRTD-C1",
    "next_design": "ai4s/programs/mvcnet/research/source_factorized_head/PREPARATION.md",
    "preserve": "D0 labeled correctability; prior decisions and VCN-P1 anchor",
    "scope": "current SRTD frozen-logit donor/affine/condition/regularization search",
    "status": "PAUSED_BY_USER"
  },
  "handoff": {
    "completed_at": "2026-08-30",
    "confirmed_by_user": true,
    "note": "MVCNet evidence is imported as anchor, route boundary, or reference only; no proposed-research state transfers.",
    "record": "ai4s/archive/programs/mvcnet/research/PROPOSED_HANDOFF_2026-08-30.md"
  },
  "invalid_repair_authorizations": [
    {
      "authorized_at": "2026-09-03T01:07:08.856607+00:00",
      "reason": "v0.1 的 SCVA 投影未进入官方 MVCNet_LOSO 的优化器与 CVC 损失路径；v0.2 已以 release-owned IFNet 动态回归测试验证投影被优化且仅选择 CVC 表征。",
      "repair_contract": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.2.yaml",
      "repair_round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "source_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.1_decision.yaml",
      "source_round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.1",
      "source_run_id": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-09T16:30:48.401183+00:00",
      "reason": "CPU generator CUDA smoke mismatch; technical operative field and task data hash binding; no scientific tasks executed",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-srtd-t1-diagnostic-lab10-r2.yaml",
      "repair_round_id": "mvcnet-srtd-t1-diagnostic-lab10-r2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-srtd-t1-diagnostic-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-srtd-t1-diagnostic-lab10-r1",
      "source_run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-21T07:34:58.130254+00:00",
      "reason": "Fix duplicate reserve_mib in admission status merge before first GPU task; no scientific changes or reused partial outputs",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-dual-atom-screen-lab10-r2.yaml",
      "repair_round_id": "mvcnet-dual-atom-screen-lab10-r2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-dual-atom-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-dual-atom-screen-lab10-r1",
      "source_run_id": "2026-09-21_mvcnet_mv03_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-28T06:13:29.441832+00:00",
      "reason": "Explicitly include unchanged dynamically loaded DBConformer source; validate final package initialization; zero science started in r1.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r2.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r1",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-28T06:22:38.629197+00:00",
      "reason": "Second and final bounded engineering repair: retry exact cuDNN initialization failures per task with existing capped attempts/cooldowns; original algorithm and scientific matrix unchanged.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r3.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r3",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r2_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r2",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r2-full-w1"
    },
    {
      "authorized_at": "2026-09-28T08:57:49.289112+00:00",
      "reason": "User authorized one further engineering recovery after idle-GPU original-source replay passed; failed task retries require coordinated peers; add error-only step telemetry; no scientific design change.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r4.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r4",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r3_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r3",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r3-full-w1"
    },
    {
      "authorized_at": "2026-09-29T03:13:11.961502+00:00",
      "reason": "User-authorized engineering recovery after independent source-artifact qualification; six failures rerun from seed on alternative GPUs, mandatory finite 16-step production prefix; no nonfinite repair or automatic scientific error retry.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r5.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r5",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r4_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r4",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r4-full-w1"
    },
    {
      "authorized_at": "2026-09-29T08:32:04.144924+00:00",
      "reason": "User-authorized bounded technical repair: missing positive driver-memory sample retries only technical smoke up to existing three-attempt limit, never scientific training; preserve r4 qualified 48 plus six recovery tasks.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r6.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r6",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r5_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r5",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r5-full-w1"
    },
    {
      "authorized_at": "2026-09-29T13:32:17.147385+00:00",
      "reason": "User-authorized memory-only retry admission on any GPU. Preserve 54 training, 53 successful checks and original seal; execute only the remaining N0 check. Idle source scheduler intentionally stopped; no scientific change.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r7.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r7",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r6_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r6",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r6-full-w1"
    },
    {
      "authorized_at": "2026-09-30T04:20:48.738372+00:00",
      "reason": "User-authorized bounded engineering retry: preserve 32 independently validated teachers; four failed teachers restart from seed after a finite 16-update prefix. No loss, gradient, precision, data, GPU eligibility, or science matrix change.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r2.yaml",
      "repair_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r1",
      "source_run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-30T05:19:44.796843+00:00",
      "reason": "User confirmed temporary GPU2 exclusion after repeated finite-gradient failures. Rerun all three technical smokes, then retain the same qualified 32 R1 teachers and retry the same four. No hardware-fault claim; no algorithm or gradient-rule change.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r3.yaml",
      "repair_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r3",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r2_decision.yaml",
      "source_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r2",
      "source_run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r2-full-w1"
    },
    {
      "authorized_at": "2026-10-03T13:30:25.826480+00:00",
      "reason": "User requested repair and rerun; qualify 36 teachers, 18 caches, 53 students independently; retry only train-N0-seed59-outer1, then seal and all 54 checks. No scientific change or cuDNN-error automatic retry.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r4.yaml",
      "repair_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r4",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r3_decision.yaml",
      "source_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r3",
      "source_run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r3-full-w1"
    },
    {
      "authorized_at": "2026-10-05T13:17:43.794392+00:00",
      "reason": "Bounded technical repair of the R4 global Q-seal/node-result filename collision and Q file-hash comparison; same scientific screen, no reuse of R4 Q seal, students, checks, or GPU-smoke outputs.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r5.yaml",
      "repair_round_id": "mvcnet-source-class-relation-screen-ccmu-r5",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r4_decision.yaml",
      "source_round_id": "mvcnet-source-class-relation-screen-ccmu-r4",
      "source_run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r4-full-w1"
    },
    {
      "authorized_at": "2026-10-05T13:36:09.179082+00:00",
      "reason": "Final bounded technical repair of the R5 C0 GPU-smoke device-routing failure; same scientific screen and frozen matrix, with no reuse of any R5 Q/seal/smoke output or student/check artifact.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r6.yaml",
      "repair_round_id": "mvcnet-source-class-relation-screen-ccmu-r6",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r5_decision.yaml",
      "source_round_id": "mvcnet-source-class-relation-screen-ccmu-r5",
      "source_run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r5-full-w1"
    },
    {
      "authorized_at": "2026-10-11T05:20:28.358391+00:00",
      "reason": "same zero-training scientific screen; explicitly authorized new permissive deployment and storage-only memory repair",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-permissive-redeploy1.yaml",
      "repair_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-permissive-redeploy1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-augmentation-readout-screen-lab10-r1",
      "source_run_id": "2026-10-09_mvcnet_augmentation_readout_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-10-17T05:17:47.373855+00:00",
      "reason": "2026-10-17 user-authorized engineering recovery: verified exact3 complete students; remaining69 original fits; original72 seal before72 checks; same campaign cumulative300h.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair1.yaml",
      "repair_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-permissive-redeploy1_decision.yaml",
      "source_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-permissive-redeploy1",
      "source_run_id": "2026-10-11_mvcnet_augmentation_readout_lab10_r1_permissive_redeploy1-full-w1"
    },
    {
      "authorized_at": "2026-10-18T04:11:15.478517+00:00",
      "reason": "2026-10-18 authorized shared-GPU admission margin and bounded OOM recovery; original three students and scientific configuration preserved",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2.yaml",
      "repair_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair1_decision.yaml",
      "source_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair1",
      "source_run_id": "2026-10-17_mvcnet_augmentation_readout_lab10_r1_resume69_repair1-full-w1"
    },
    {
      "authorized_at": "2026-10-30T04:05:05.300245+00:00",
      "reason": "Isolated lazy package exports prevent unrelated DBConformer eager import; no scientific task started in failed Run",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1-repair1.yaml",
      "repair_round_id": "mvcnet-xsn-r1-screen-lab10-r1-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-xsn-r1-screen-lab10-r1",
      "source_run_id": "2026-10-29_mvcnet_xsn_r1_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-10-30T20:52:22.854460+00:00",
      "reason": "Explicit cumulative480h extension after frozen cost stop; reuse ten remotely verified completed technical qualifications, same science and fresh scientific fits only",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1-budget480.yaml",
      "repair_round_id": "mvcnet-xsn-r1-screen-lab10-r1-budget480",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1-repair1_decision.yaml",
      "source_round_id": "mvcnet-xsn-r1-screen-lab10-r1-repair1",
      "source_run_id": "2026-10-30_mvcnet_xsn_r1_lab10_r1_repair1-full-w1"
    },
    {
      "authorized_at": "2026-11-04T15:41:10.382694+00:00",
      "budget_reset": false,
      "queue_credit_seconds": 0,
      "reason": "non-operative implementation repair",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/repair1/AUTHORIZATION.json",
      "repair_authorization_sha256": "401affd9c0ff0ca62878e3ca440f43d88e206e4de03cd3cf2b8d65077ff82cfe",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-r1-repair1.yaml",
      "repair_contract_sha256": "c67eb18a7d6915267d13dab4380e4a743fd0d47dc0c8216ec1c3b77c86478286",
      "repair_round_id": "mvcnet-acm-r1-screen-lab10-r1-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-acm-r1-screen-lab10-r1",
      "source_run_id": "2026-11-04_mvcnet_acm_r1_lab10_r1-full-w1",
      "stopped_time_credit": false
    },
    {
      "authorized_at": "2026-11-05T13:14:49.287654+00:00",
      "budget_reset": false,
      "provenance_correction": {
        "backup_path": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/packfix1/PROVENANCE_CORRECTION_BEFORE.json",
        "contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
        "corrected_at": "2026-11-05T13:20:09.233911+00:00",
        "correction_id": "acm-r1-checkrepair2-packfix1-authref-20261105",
        "new_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/packfix1/AUTHORIZATION.json",
        "new_authorization_sha256": "1f366eb28c3b316cd442dc33d06d78661abe2e18157a20278b9fd34d73475f6a",
        "old_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/AUTHORIZATION.json",
        "old_authorization_sha256": "1f366eb28c3b316cd442dc33d06d78661abe2e18157a20278b9fd34d73475f6a",
        "reason": "packfix1 AUTH SHA was recorded with the pre-packfix1 path"
      },
      "queue_credit_seconds": 0,
      "reason": "non-operative implementation repair",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/packfix1/AUTHORIZATION.json",
      "repair_authorization_sha256": "1f366eb28c3b316cd442dc33d06d78661abe2e18157a20278b9fd34d73475f6a",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-checkrepair2.yaml",
      "repair_contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
      "repair_round_id": "mvcnet-acm-r1-screen-lab10-checkrepair2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-r1-repair1_decision.yaml",
      "source_round_id": "mvcnet-acm-r1-screen-lab10-r1-repair1",
      "source_run_id": "2026-11-04_mvcnet_acm_r1_lab10_r1_repair1-full-w1",
      "stopped_time_credit": false
    },
    {
      "authorized_at": "2026-11-06T05:39:46.331383+00:00",
      "reason": "Python 3.9 Path.write_text compatibility before any scheduler task dispatch",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1.yaml",
      "repair_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1",
      "source_run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1-full-w1"
    },
    {
      "authorized_at": "2026-11-08T11:29:07.476976+00:00",
      "reason": "reuse 36 immutable fits; restore original qualification definitions and run only sealed checks",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix1.yaml",
      "repair_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1_decision.yaml",
      "source_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1",
      "source_run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1-full-w1"
    },
    {
      "authorized_at": "2026-11-08T11:33:19.088227+00:00",
      "reason": "check-only 3h Transaction cap; same original 36 fits, matrix and stopped accounting",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2.yaml",
      "repair_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix1_decision.yaml",
      "source_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix1",
      "source_run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1_sealfix1-full-w1"
    },
    {
      "authorized_at": "2026-11-29T17:32:09.502343+00:00",
      "budget_reset": false,
      "queue_credit_seconds": 0,
      "reason": "user-authorized one-time GPU retry of the sole technical failure; original INVALID and 31 source assets retained",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/REPAIR_AUTHORIZATION.md",
      "repair_authorization_sha256": "fd55773826df17765fe75090cfa3e93a372e31520bd92c315ec00e8d3bce49af",
      "repair_contract": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/runtime/repair2/transaction_contract.yaml",
      "repair_contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
      "repair_round_id": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
      "repair_run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
      "source_capture_sha256": "40a4dd5beffd919c04d0c3f8f23d2e7013ec01f72833efecb6aa1cdd57b835f7",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-pseudotarget-001-004-diagnostic-v1_decision.yaml",
      "source_decision_record_sha256": "d37a583463fa4e8bcb2906a08449c183abdaddcd6be3b78f4fde67ef933b9414",
      "source_preservation_manifest_sha256": "2145342291a118fbf2814504c9f66d9b2bc6116d16d7278354bfddedc0f7afa0",
      "source_round_id": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
      "source_run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_r1-full-w1",
      "stopped_time_credit": false
    },
    {
      "authorized_at": "2026-11-30T15:54:20.163416+00:00",
      "budget_reset": false,
      "queue_credit_seconds": 0,
      "reason": "user-authorized 31 verified imports, 19 first starts and 4 switch-card retries",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_recovery1/RECOVERY_AUTHORITY.md",
      "repair_authorization_sha256": "6e794fee3dc0fd84184b6c9f62d9e988fad5b33367fdd86aab9309b1438fd0b6",
      "repair_contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_recovery1/transaction_contract.yaml",
      "repair_contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
      "repair_round_id": "mvcnet-session-covariance-augmentation-001-development-v1",
      "repair_run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-session-covariance-augmentation-001-development-v1_decision.yaml",
      "source_decision_record_sha256": "b4a80f04bdc07040254066d94adf28fccbef61ce2990a16ca030fe6d09bae79e",
      "source_manifest_sha256": "a8f1786ee711cca8fe92ead37fedb3b31c58bed48e8f6ab6074de43ca7c36ec2",
      "source_round_id": "mvcnet-session-covariance-augmentation-001-development-v1",
      "source_run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10-full-w1"
    },
    {
      "authorized_at": "2026-12-03T16:14:37.796089+00:00",
      "budget_reset": false,
      "reason": "repair CUDA telemetry startup before repeating three source-only qualifications",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair1/RECOVERY_AUTHORITY.md",
      "repair_authorization_sha256": "65fcb6fb1c4061d0cc4a2339bd1f0d58903ecfffa0232741ee31c6d921b67414",
      "repair_contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair1/REPAIR1_CONTRACT.yaml",
      "repair_contract_sha256": "a2e813e0287abab044b36be964f44497221b2474368465796f42efe46c2dfe03",
      "repair_round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "repair_run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair1-full-w1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-paired-trial-difference-001-development-v1_decision.yaml",
      "source_decision_record_sha256": "753a87c0117ad0b98d0f37be9adda1ad1c49f4ad23aa718e11deda4761a486d5",
      "source_execution_seconds": 32.9691698551178,
      "source_queue_seconds": 12.512935161590576,
      "source_round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "source_run_id": "2026-12-03_mvcnet_paired_trial_difference_001_lab10-full-w1"
    },
    {
      "authorized_at": "2026-12-04T06:25:30.070295+00:00",
      "budget_reset": false,
      "parent_53_hash_audit": {
        "path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/PARENT_53_HASH_AUDIT.json",
        "sha256": "1a6392d9fc4a95478b4c1303b96888e8bc97712478da462cc0b15acc59f5595b"
      },
      "parent_checkpoint_inspection_sha256": "93a4e3bcb698e686da5b373b0c91c84204630670be4139c7326d5ca8949bce7a",
      "reason": "repeat only the failed R seed0/outer3 fit and check, reuse the 53 audited pairs",
      "remaining_hours_at_authorization": 19.187,
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/RECOVERY_AUTHORITY.md",
      "repair_authorization_sha256": "ecded4eda5c6e848ffb10b7577f80c16f366eb70983a250f4e577d9d4c26ffb9",
      "repair_contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/REPAIR2_CONTRACT.yaml",
      "repair_contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
      "repair_round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "repair_run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-paired-trial-difference-001-development-v1_repair1_decision.yaml",
      "source_decision_record_sha256": "1085c0b2d0bb45a85c480fe16e312b21c1759c5a80de60adc2040ad513cf5dff",
      "source_execution_seconds": 13991.029628276825,
      "source_queue_seconds": 3.3741908073425293,
      "source_round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "source_run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair1-full-w1"
    },
    {
      "authorized_at": "2026-12-05T05:08:41.540008+00:00",
      "reason": "non-operative implementation repair",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-cross-person-neighbor-mix-002-development-v1-repair1.yaml",
      "repair_round_id": "mvcnet-cross-person-neighbor-mix-002-development-v1-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-person-neighbor-mix-002-development-v1_decision.yaml",
      "source_round_id": "mvcnet-cross-person-neighbor-mix-002-development-v1",
      "source_run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10-full-w1"
    }
  ],
  "last_decision": {
    "claim_status": "no_paper_claim",
    "decision": "NO_SIGNAL",
    "mvcnet_signed_detail_analysis": {
      "arm_pass": {
        "S": false
      },
      "check_count": 54,
      "contract_sha256": "6208b7898c64468e3dea64990349125319e9161ab47d6d930d97d79e820e524d",
      "datasets": {
        "BNCI2014001": {
          "arm_accuracy_pct": {
            "F": 60.48418209876543,
            "M4": 59.866898148148145,
            "S": 61.902006172839506
          },
          "arm_pass": {
            "S": false
          },
          "contrasts_pp": {
            "F-M4": {
              "by_person": {
                "0": 2.170138888888889,
                "1": 0.08680555555555555,
                "2": -5.642361111111111,
                "3": -1.7361111111111112,
                "4": 5.46875,
                "5": 5.121527777777778,
                "6": 1.9097222222222223,
                "7": -1.0416666666666667,
                "8": -0.78125
              },
              "by_seed": {
                "12": 0.9452160493827161,
                "13": 0.28935185185185186
              },
              "largest_gain_person": 4,
              "mean": 0.6172839506172839,
              "mean_excluding_largest_gain_person": 0.010850694444444444,
              "new_correct": 1138,
              "new_wrong": 1074
            },
            "S-F": {
              "by_person": {
                "0": -2.2569444444444446,
                "1": 4.340277777777778,
                "2": 3.6458333333333335,
                "3": 5.381944444444445,
                "4": 2.4305555555555554,
                "5": -2.170138888888889,
                "6": 1.6493055555555556,
                "7": 0.5208333333333334,
                "8": -0.78125
              },
              "by_seed": {
                "12": 0.7330246913580247,
                "13": 2.1026234567901234
              },
              "checks": {
                "harm_guard": true,
                "loo_positive": true,
                "minimum": true,
                "people_positive": true,
                "seed_positive": true,
                "severe_guard": true
              },
              "largest_gain_person": 3,
              "leave_one_out_pp": {
                "0": 1.8771701388888888,
                "1": 1.0525173611111112,
                "2": 1.1393229166666667,
                "3": 0.9223090277777778,
                "4": 1.2912326388888888,
                "5": 1.8663194444444444,
                "6": 1.3888888888888888,
                "7": 1.5299479166666667,
                "8": 1.6927083333333333
              },
              "mean": 1.4178240740740742,
              "mean_excluding_largest_gain_person": 0.9223090277777778,
              "new_correct": 943,
              "new_wrong": 796,
              "people_harmed_10": [],
              "people_harmed_5": [],
              "person_bootstrap95": [
                -0.29899691358024705,
                3.10570987654321
              ],
              "positive_people": 6,
              "threshold_pp": 0.6
            },
            "S-M4": {
              "by_person": {
                "0": -0.08680555555555555,
                "1": 4.427083333333333,
                "2": -1.9965277777777777,
                "3": 3.6458333333333335,
                "4": 7.899305555555555,
                "5": 2.951388888888889,
                "6": 3.5590277777777777,
                "7": -0.5208333333333334,
                "8": -1.5625
              },
              "by_seed": {
                "12": 1.6782407407407407,
                "13": 2.3919753086419755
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
                "0": 2.3003472222222223,
                "1": 1.7361111111111112,
                "2": 2.5390625,
                "3": 1.8337673611111112,
                "4": 1.3020833333333333,
                "5": 1.9205729166666667,
                "6": 1.8446180555555556,
                "7": 2.3546006944444446,
                "8": 2.4848090277777777
              },
              "mean": 2.035108024691358,
              "mean_excluding_largest_gain_person": 1.3020833333333333,
              "new_correct": 1212,
              "new_wrong": 1001,
              "people_harmed_10": [],
              "people_harmed_5": [],
              "person_bootstrap95": [
                0.06751543209876544,
                4.060570987654321
              ],
              "positive_people": 5,
              "threshold_pp": 1.0
            }
          },
          "dataset": "BNCI2014001",
          "descriptive_timing": {
            "F": {
              "median_seconds": 179.1535,
              "observed_without_contention": 0
            },
            "M4": {
              "median_seconds": 163.236,
              "observed_without_contention": 0
            },
            "S": {
              "median_seconds": 142.1485,
              "observed_without_contention": 1
            }
          },
          "development_review": {
            "flags": [],
            "scope": "CURRENT_ONLY",
            "single_class": [],
            "source_probes": {
              "fit-F-BNCI2014001-seed12-outer0": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.499806303404679,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997009335993076,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.337992520628869,
                    2.3202449380821903,
                    7.4265196807978855,
                    3.1430301974615937
                  ],
                  "head_grad_cos": [
                    0.4986770314133267,
                    0.48397332110466823,
                    0.4788387334175658
                  ],
                  "loss_by_route": [
                    1.3876906633377075,
                    1.4022862911224365,
                    1.3689930438995361,
                    1.4067798852920532
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010450809262692928,
                    0.009942924603819847,
                    0.010160770267248154,
                    0.009950561448931694
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.563719216431508,
                  "detail_logit_rms": 0.6408985695332007,
                  "detail_rms": 0.9998155984534656,
                  "detail_weight": 0.6870350093290156,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.22382425458514,
                    3.046794761915306,
                    13.327148215686806,
                    3.243518489717407
                  ],
                  "head_grad_cos": [
                    0.6319689118751175,
                    0.6421455480357929,
                    0.644331177425933
                  ],
                  "loss_by_route": [
                    0.9436718225479126,
                    0.9688463807106018,
                    1.0345818996429443,
                    0.9863905906677246
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.012011428363621235,
                    0.012706463923677802,
                    0.012758620316162705,
                    0.011523117558681406
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.193692453291576,
                  "detail_logit_rms": 1.1750979002926285,
                  "detail_rms": 0.9996784920658922,
                  "detail_weight": 1.521522174522621,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.533776439756663,
                    1.462600376864328,
                    9.582207069271409,
                    1.4860704308409907
                  ],
                  "head_grad_cos": [
                    0.44244734630229976,
                    0.38300717320809363,
                    0.5846228285876365
                  ],
                  "loss_by_route": [
                    0.40959009528160095,
                    0.4865957498550415,
                    0.4810488224029541,
                    0.44223448634147644
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012076908977178391,
                    0.014583486830815673,
                    0.01351435463038797,
                    0.014356411003973335
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.47952933841609,
                  "detail_logit_rms": 1.5286573453858354,
                  "detail_rms": 0.9993000226117044,
                  "detail_weight": 1.8159738861658865,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.62151599421587,
                    1.2407392518966571,
                    14.539769453364592,
                    1.0529202564699691
                  ],
                  "head_grad_cos": [
                    0.19105498894800027,
                    0.23132275359576798,
                    0.2692680539334205
                  ],
                  "loss_by_route": [
                    0.6028575301170349,
                    0.5272612571716309,
                    0.7974255084991455,
                    0.6211337447166443
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014360140266944654,
                    0.014194081770256162,
                    0.014837626753433142,
                    0.014713926150761836
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed12-outer1": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.795980426069482,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997140933178319,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.49529043265368,
                    2.157155069842422,
                    7.260702257376112,
                    3.3226893508940973
                  ],
                  "head_grad_cos": [
                    0.5041280059613504,
                    0.4989246871694557,
                    0.4771320110209417
                  ],
                  "loss_by_route": [
                    1.380375623703003,
                    1.4010100364685059,
                    1.370349407196045,
                    1.408159613609314
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010454659117385745,
                    0.010014437837526202,
                    0.009554157964885235,
                    0.010081796906888485
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.778244834186745,
                  "detail_logit_rms": 0.6154097398996701,
                  "detail_rms": 0.999796473453213,
                  "detail_weight": 0.6806760720110206,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.305744469122159,
                    2.9441951105959143,
                    11.099309532914354,
                    3.036249221735554
                  ],
                  "head_grad_cos": [
                    0.5448264781074139,
                    0.5920477165582774,
                    0.6447005479887337
                  ],
                  "loss_by_route": [
                    0.9456915855407715,
                    0.9513595104217529,
                    0.9822059869766235,
                    0.9694667458534241
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01229555020108819,
                    0.01235929410904646,
                    0.011589949310291559,
                    0.012100696563720703
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.643250215445592,
                  "detail_logit_rms": 1.2229041100227755,
                  "detail_rms": 0.9996929696772436,
                  "detail_weight": 1.5388073356691205,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.088550323962846,
                    1.4870879485853912,
                    16.42917581703733,
                    1.4589435377524849
                  ],
                  "head_grad_cos": [
                    0.1659204806819073,
                    0.16855655176455095,
                    0.21607636301286795
                  ],
                  "loss_by_route": [
                    0.4600120186805725,
                    0.5654639005661011,
                    0.629632830619812,
                    0.5590086579322815
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01501851822831668,
                    0.015446091349936353,
                    0.01484079914246017,
                    0.01378474896773696
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.263001511306808,
                  "detail_logit_rms": 1.4705689128451593,
                  "detail_rms": 0.9992165865610201,
                  "detail_weight": 1.801326230909749,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.587840736512298,
                    1.000122597028008,
                    12.613564081651152,
                    1.1674175390991073
                  ],
                  "head_grad_cos": [
                    0.40850452122716596,
                    0.39800778044667684,
                    0.38967260143143745
                  ],
                  "loss_by_route": [
                    0.5394253134727478,
                    0.4474415183067322,
                    0.4805496335029602,
                    0.3792993724346161
                  ],
                  "reconstructed_loss_error": 1.1920928955078125e-07,
                  "route_common_abs": [
                    0.013633574877961685,
                    0.014610538550186902,
                    0.014731766888871789,
                    0.013996145455166698
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed12-outer2": [
                {
                  "affine_l2": [],
                  "detail_grad": 12.097461655929736,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997184477641682,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.70505226993891,
                    2.104057433822689,
                    7.231838929794137,
                    3.4455428357857967
                  ],
                  "head_grad_cos": [
                    0.5172704631401764,
                    0.5130620948432804,
                    0.49162409850751565
                  ],
                  "loss_by_route": [
                    1.379352331161499,
                    1.406794548034668,
                    1.3697320222854614,
                    1.4027583599090576
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01052191760390997,
                    0.010059926891699433,
                    0.009586428524926305,
                    0.010108191287145019
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.367641978355309,
                  "detail_logit_rms": 0.59133646373512,
                  "detail_rms": 0.9997932907719517,
                  "detail_weight": 0.6391403995478736,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.124168712718953,
                    2.749181969125904,
                    11.952427139336537,
                    2.4182881416970075
                  ],
                  "head_grad_cos": [
                    0.46715920138438005,
                    0.5221734510131706,
                    0.43697242423496085
                  ],
                  "loss_by_route": [
                    0.9844720959663391,
                    0.9735404253005981,
                    1.0049805641174316,
                    0.962330162525177
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.012903783470392227,
                    0.012042696122080088,
                    0.012666460126638412,
                    0.012212160509079695
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.986473354114312,
                  "detail_logit_rms": 1.1519632378827984,
                  "detail_rms": 0.999629401059216,
                  "detail_weight": 1.523562561600284,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.868451060850044,
                    1.4593461952306286,
                    19.97143550115486,
                    1.7501629109052648
                  ],
                  "head_grad_cos": [
                    0.3092519384735447,
                    0.3763194223817711,
                    0.2956456004357284
                  ],
                  "loss_by_route": [
                    0.8206030130386353,
                    0.7776587009429932,
                    0.7252384424209595,
                    0.8080281615257263
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012696346268057823,
                    0.015477949887099385,
                    0.012543218210339546,
                    0.015347630716860294
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.266349614044497,
                  "detail_logit_rms": 1.4956218806335202,
                  "detail_rms": 0.9993140561512712,
                  "detail_weight": 1.7946220336135812,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.886618729472529,
                    1.0001501641893018,
                    14.969870909087229,
                    0.8623532361670396
                  ],
                  "head_grad_cos": [
                    0.2707969816894475,
                    0.2717495876011099,
                    0.3769630722434621
                  ],
                  "loss_by_route": [
                    0.5355270504951477,
                    0.5112214088439941,
                    0.5201908349990845,
                    0.46969074010849
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013098993978928775,
                    0.014486594795016572,
                    0.013965231133624911,
                    0.014915573796315584
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed12-outer3": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.785253727804625,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.999715808696378,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.804970021575382,
                    2.0270209529476,
                    7.074957988854339,
                    3.4769674751442254
                  ],
                  "head_grad_cos": [
                    0.5141054810137771,
                    0.5195657625460336,
                    0.4936303463218714
                  ],
                  "loss_by_route": [
                    1.3867920637130737,
                    1.4051915407180786,
                    1.3681490421295166,
                    1.3971529006958008
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010508384555578232,
                    0.01003858563490212,
                    0.009550581220537424,
                    0.01007842575199902
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.697180494330967,
                  "detail_logit_rms": 0.6210580096238959,
                  "detail_rms": 0.9997938483028097,
                  "detail_weight": 0.6441442359366656,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.863475462821494,
                    2.557518311221956,
                    13.933128772535646,
                    2.8529109001082964
                  ],
                  "head_grad_cos": [
                    0.5116258682525388,
                    0.5082758375791758,
                    0.4808702938120416
                  ],
                  "loss_by_route": [
                    0.9806615710258484,
                    0.9269529581069946,
                    1.030874490737915,
                    0.9805763363838196
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.011993501568213105,
                    0.012666498078033328,
                    0.010683447355404496,
                    0.012872944585978985
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.7030675050443715,
                  "detail_logit_rms": 1.1101483933878415,
                  "detail_rms": 0.9996709041089707,
                  "detail_weight": 1.5156314320923552,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.16972133194793,
                    1.3352768641873511,
                    15.341561729099274,
                    1.6647240376700039
                  ],
                  "head_grad_cos": [
                    0.11982716710123163,
                    0.264839639496946,
                    0.43945141859881637
                  ],
                  "loss_by_route": [
                    0.6967175006866455,
                    0.5940355062484741,
                    0.6334549188613892,
                    0.6304901242256165
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014667671464849263,
                    0.013686190824955702,
                    0.015125395799259422,
                    0.015382268683424627
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.120930631185695,
                  "detail_logit_rms": 1.5036000096268718,
                  "detail_rms": 0.9995444802297317,
                  "detail_weight": 1.8150242763298736,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.036237818383105,
                    1.1544461111322708,
                    10.50006248190501,
                    0.7983485219718488
                  ],
                  "head_grad_cos": [
                    0.19816751844399444,
                    0.3899998628314718,
                    0.33161151914984904
                  ],
                  "loss_by_route": [
                    0.4825279116630554,
                    0.5292237997055054,
                    0.4693533480167389,
                    0.5127195119857788
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.01525778477662243,
                    0.015511502060689963,
                    0.014822136887232773,
                    0.014579512178897858
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed12-outer4": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.816208856177045,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997124502770205,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.9132522066589495,
                    1.9794158903402421,
                    7.314956905527376,
                    3.5341190476207904
                  ],
                  "head_grad_cos": [
                    0.5143181545770179,
                    0.5222949866795024,
                    0.5021546708330396
                  ],
                  "loss_by_route": [
                    1.3888272047042847,
                    1.4048595428466797,
                    1.369315505027771,
                    1.399261474609375
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010521725751459599,
                    0.010043218033388257,
                    0.009564678184688091,
                    0.010080079082399607
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.19147197773992,
                  "detail_logit_rms": 0.5835569158133262,
                  "detail_rms": 0.9997782146870675,
                  "detail_weight": 0.6306966955215392,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    8.555451701047375,
                    2.1782441227947227,
                    12.872564897468077,
                    2.5846294063816075
                  ],
                  "head_grad_cos": [
                    0.5020657150268284,
                    0.5210616409570659,
                    0.5088547918319755
                  ],
                  "loss_by_route": [
                    0.9125411510467529,
                    0.9106072187423706,
                    0.9353063702583313,
                    0.9274216890335083
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011623133905231953,
                    0.012137715704739094,
                    0.011735151172615588,
                    0.012942274566739798
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.983159268282983,
                  "detail_logit_rms": 1.1605348066380887,
                  "detail_rms": 0.9996092736858422,
                  "detail_weight": 1.5296321483433901,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    13.387162061340657,
                    1.7619333600433484,
                    15.917421258708579,
                    1.5407141823903168
                  ],
                  "head_grad_cos": [
                    0.37565904135779704,
                    0.41309763640378216,
                    0.3097961706588587
                  ],
                  "loss_by_route": [
                    0.7377077341079712,
                    0.5308778285980225,
                    0.6158091425895691,
                    0.7112762331962585
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.01545775322817633,
                    0.012904582149531052,
                    0.015048818458126334,
                    0.015481635398828075
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.564919329355013,
                  "detail_logit_rms": 1.3813238935162395,
                  "detail_rms": 0.9992594330575542,
                  "detail_weight": 1.7995149163819135,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    13.934351278159935,
                    1.0192850812314653,
                    13.601178624831098,
                    0.9205709069695589
                  ],
                  "head_grad_cos": [
                    0.21801284469782978,
                    0.25706624859269983,
                    0.41879744231487215
                  ],
                  "loss_by_route": [
                    0.4858767092227936,
                    0.4461311101913452,
                    0.43472570180892944,
                    0.5582950115203857
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.015349026012700051,
                    0.015135752008063719,
                    0.013221452361904085,
                    0.014668600168079138
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed12-outer5": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.094705987189874,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997142822734822,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.420915716526886,
                    2.029692847803503,
                    8.540867861839432,
                    3.548587548029934
                  ],
                  "head_grad_cos": [
                    0.5222418893020839,
                    0.5257154182714243,
                    0.5039492590762644
                  ],
                  "loss_by_route": [
                    1.3779016733169556,
                    1.387404441833496,
                    1.3546159267425537,
                    1.385969638824463
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010625289287418127,
                    0.010205639409832656,
                    0.00967562384903431,
                    0.010228291619569063
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.670654485924462,
                  "detail_logit_rms": 0.6183703947583317,
                  "detail_rms": 0.9997925003600538,
                  "detail_weight": 0.69166250366234,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.9985237329688,
                    1.9874939623425176,
                    16.933424120024586,
                    3.1653752468012337
                  ],
                  "head_grad_cos": [
                    0.4328751852369646,
                    0.48445055313398977,
                    0.4890110615908401
                  ],
                  "loss_by_route": [
                    1.0228378772735596,
                    0.9957634210586548,
                    1.0483533143997192,
                    0.9539308547973633
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013084566249744967,
                    0.014181473758071661,
                    0.012960509862750769,
                    0.013032165355980396
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.611438699203568,
                  "detail_logit_rms": 1.1992720783860253,
                  "detail_rms": 0.9996622840033571,
                  "detail_weight": 1.531335154621986,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    13.987446146769365,
                    1.6042522654164433,
                    15.433649070852997,
                    1.4160400785023257
                  ],
                  "head_grad_cos": [
                    0.3459946359937225,
                    0.4392750827179507,
                    0.33821443101271587
                  ],
                  "loss_by_route": [
                    0.6125842332839966,
                    0.5478265285491943,
                    0.6424227952957153,
                    0.599719226360321
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014454449266025904,
                    0.015417494848594115,
                    0.01356596959521994,
                    0.013026508269831538
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.1137938190681265,
                  "detail_logit_rms": 1.5505580275562583,
                  "detail_rms": 0.9994700091868638,
                  "detail_weight": 1.8288813669587753,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.589408693516996,
                    1.174955214204584,
                    10.057059554981015,
                    0.8875523873229798
                  ],
                  "head_grad_cos": [
                    0.36882634593719127,
                    0.4175685602333852,
                    0.4674524870485571
                  ],
                  "loss_by_route": [
                    0.4280199110507965,
                    0.3790120482444763,
                    0.4851420521736145,
                    0.38454580307006836
                  ],
                  "reconstructed_loss_error": 1.1920928955078125e-07,
                  "route_common_abs": [
                    0.014753040042705834,
                    0.014677477258373983,
                    0.01451039285166189,
                    0.014877196488669142
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed12-outer6": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.230889408291418,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997143424198033,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.565036359994845,
                    2.071839576308063,
                    7.160257084577786,
                    3.124813070832613
                  ],
                  "head_grad_cos": [
                    0.48211957268745237,
                    0.48235741867688137,
                    0.46144028477428445
                  ],
                  "loss_by_route": [
                    1.3734139204025269,
                    1.3818981647491455,
                    1.359893798828125,
                    1.3690130710601807
                  ],
                  "reconstructed_loss_error": 9.5367431640625e-07,
                  "route_common_abs": [
                    0.00977703370153904,
                    0.010429907822981477,
                    0.009579481091350317,
                    0.010061012231744826
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.298222720794609,
                  "detail_logit_rms": 0.6207069739918317,
                  "detail_rms": 0.9997942239741897,
                  "detail_weight": 0.6719817391253357,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    9.629492022698315,
                    2.6519517405847925,
                    15.796413451835358,
                    2.549907788667784
                  ],
                  "head_grad_cos": [
                    0.4945157228227196,
                    0.517120527452652,
                    0.4904933522943681
                  ],
                  "loss_by_route": [
                    1.0374916791915894,
                    1.075582504272461,
                    1.1489278078079224,
                    1.1025387048721313
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.013343776408873964,
                    0.012382391840219498,
                    0.013681535143405199,
                    0.013180808920878917
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.477757356672029,
                  "detail_logit_rms": 1.2111848031926338,
                  "detail_rms": 0.9996471539406635,
                  "detail_weight": 1.5163072435626286,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.532293797785405,
                    1.4686436455642533,
                    13.528877016298503,
                    1.4896240692366303
                  ],
                  "head_grad_cos": [
                    0.39886684413895634,
                    0.42310713717722814,
                    0.2941182866001607
                  ],
                  "loss_by_route": [
                    0.5581968426704407,
                    0.6741695404052734,
                    0.6327757239341736,
                    0.5846353769302368
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013570531735240365,
                    0.015372554818767942,
                    0.013190776920964709,
                    0.01440647739218548
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.371215388142899,
                  "detail_logit_rms": 1.452340109189546,
                  "detail_rms": 0.9994451372514818,
                  "detail_weight": 1.7958567119464612,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.720970600597813,
                    1.3341651647754753,
                    9.218951864685666,
                    0.9506804322076532
                  ],
                  "head_grad_cos": [
                    0.4019367772021828,
                    0.40345150183680895,
                    0.5572470497042163
                  ],
                  "loss_by_route": [
                    0.45295250415802,
                    0.5337380170822144,
                    0.3379479944705963,
                    0.5072721838951111
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014271544408984482,
                    0.012303385883569717,
                    0.014302686882729176,
                    0.015347182372352108
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed12-outer7": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.049983229288141,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997332178464264,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.799359937047544,
                    2.4375813407970495,
                    7.091939437183405,
                    2.9817841134614653
                  ],
                  "head_grad_cos": [
                    0.4479164861976719,
                    0.4737964377764279,
                    0.44922548008305324
                  ],
                  "loss_by_route": [
                    1.3735668659210205,
                    1.366464614868164,
                    1.3489084243774414,
                    1.3605341911315918
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.009491806500591338,
                    0.01077384827658534,
                    0.009576388401910663,
                    0.010485888458788395
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.389421301121267,
                  "detail_logit_rms": 0.6228791944576737,
                  "detail_rms": 0.9997875012458929,
                  "detail_weight": 0.6646782786418785,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    7.992580328547678,
                    2.992819671842272,
                    14.90505978064983,
                    2.1975023115594565
                  ],
                  "head_grad_cos": [
                    0.4668042091472205,
                    0.47052619237385696,
                    0.4702456804525946
                  ],
                  "loss_by_route": [
                    0.9883664846420288,
                    1.025305986404419,
                    1.1455457210540771,
                    1.0519952774047852
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01425080893386621,
                    0.012910364253912121,
                    0.013310494075994939,
                    0.012613245053216815
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.095936971560007,
                  "detail_logit_rms": 1.2304501002252433,
                  "detail_rms": 0.9996663700806119,
                  "detail_weight": 1.5567019414438505,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.30779817832596,
                    1.3700043609906478,
                    14.580436200205375,
                    1.410294724103848
                  ],
                  "head_grad_cos": [
                    0.15548532094081324,
                    0.3327113085463467,
                    0.40538383493765656
                  ],
                  "loss_by_route": [
                    0.6234886646270752,
                    0.5177862644195557,
                    0.6792463064193726,
                    0.5682788491249084
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.015341677471951698,
                    0.014851262429147027,
                    0.014847869664663449,
                    0.015128264183658757
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 4.1163269927895,
                  "detail_logit_rms": 1.4829180699194005,
                  "detail_rms": 0.9994821652853045,
                  "detail_weight": 1.8243433213117164,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    9.255043294424969,
                    0.7797102723430529,
                    9.522669123452724,
                    0.8800039729323321
                  ],
                  "head_grad_cos": [
                    0.32751208312023006,
                    0.273059886268126,
                    0.5014431877763936
                  ],
                  "loss_by_route": [
                    0.359742671251297,
                    0.3908727169036865,
                    0.3613775372505188,
                    0.4578636884689331
                  ],
                  "reconstructed_loss_error": 1.1920928955078125e-07,
                  "route_common_abs": [
                    0.014540696982294321,
                    0.01206611634552246,
                    0.01237026514718309,
                    0.013525393354939297
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed12-outer8": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.419111502870512,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997194994097243,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.329793770293114,
                    2.3320873951303933,
                    7.580419650874079,
                    3.5212115210983286
                  ],
                  "head_grad_cos": [
                    0.4665419309948972,
                    0.5114332917434499,
                    0.4854282695390569
                  ],
                  "loss_by_route": [
                    1.4098758697509766,
                    1.4080952405929565,
                    1.3888204097747803,
                    1.375848412513733
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.009589013177901506,
                    0.011904038023203611,
                    0.010258657624945045,
                    0.009569985326379538
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.080258745822817,
                  "detail_logit_rms": 0.5950856867198225,
                  "detail_rms": 0.9998141529740787,
                  "detail_weight": 0.6476335297664295,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    8.800851569563717,
                    3.111071187708591,
                    17.96335575471087,
                    2.9659751011655584
                  ],
                  "head_grad_cos": [
                    0.6090776806559828,
                    0.6039838582688197,
                    0.5914180324485447
                  ],
                  "loss_by_route": [
                    0.9824052453041077,
                    1.0056918859481812,
                    1.0064841508865356,
                    1.0017434358596802
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.012967705959454179,
                    0.01313995651435107,
                    0.013142327137757093,
                    0.014095001388341188
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 7.254555663604026,
                  "detail_logit_rms": 1.312903569012014,
                  "detail_rms": 0.9995962858690115,
                  "detail_weight": 1.5020827077306347,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.108082479929047,
                    1.4202177366402984,
                    14.481507210919828,
                    1.4271337633809733
                  ],
                  "head_grad_cos": [
                    0.35459848453362663,
                    0.26470271846245186,
                    0.2223609450101363
                  ],
                  "loss_by_route": [
                    0.6069692373275757,
                    0.5868008136749268,
                    0.6561676263809204,
                    0.6424509882926941
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014617651111620944,
                    0.012142022314947098,
                    0.012253791559487581,
                    0.015218364404972817
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.231393820190857,
                  "detail_logit_rms": 1.4272998200619773,
                  "detail_rms": 0.9971602904254439,
                  "detail_weight": 1.7840177461369704,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    18.967936559492788,
                    1.1238885299192407,
                    11.853150902927506,
                    0.8882837631960374
                  ],
                  "head_grad_cos": [
                    0.3933929334875339,
                    0.29353374399058424,
                    0.3869980514916461
                  ],
                  "loss_by_route": [
                    0.5019813776016235,
                    0.5106032490730286,
                    0.5547380447387695,
                    0.35561075806617737
                  ],
                  "reconstructed_loss_error": 1.1920928955078125e-07,
                  "route_common_abs": [
                    0.013523639878258109,
                    0.013755083666183054,
                    0.015039201753097586,
                    0.014332205813843757
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer0": [
                {
                  "affine_l2": [],
                  "detail_grad": 12.092786919678549,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997491579107787,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.31864486380144,
                    1.929184259252447,
                    9.698300046707217,
                    3.1206190331663874
                  ],
                  "head_grad_cos": [
                    0.4525874747574242,
                    0.4618272035647023,
                    0.49330589120423174
                  ],
                  "loss_by_route": [
                    1.3736953735351562,
                    1.3439252376556396,
                    1.3974515199661255,
                    1.387972354888916
                  ],
                  "reconstructed_loss_error": 9.5367431640625e-07,
                  "route_common_abs": [
                    0.011240030988119543,
                    0.010285991709679365,
                    0.01105821318924427,
                    0.011637282092124224
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.788832766589065,
                  "detail_logit_rms": 0.6930690442580547,
                  "detail_rms": 0.9997996100999204,
                  "detail_weight": 0.6951362103126826,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.488050118048026,
                    2.2996181512075746,
                    23.928280854248026,
                    3.95260662022936
                  ],
                  "head_grad_cos": [
                    0.6556889165845972,
                    0.6461849778659162,
                    0.6928475517251778
                  ],
                  "loss_by_route": [
                    1.0298737287521362,
                    1.0440680980682373,
                    1.1366302967071533,
                    0.9320372343063354
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011690329993143678,
                    0.01298037136439234,
                    0.013054252674919553,
                    0.012427941313944757
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.491047943542238,
                  "detail_logit_rms": 1.3414637241250764,
                  "detail_rms": 0.9996565699523038,
                  "detail_weight": 1.5501996162903646,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.945146842977822,
                    1.5863657235988846,
                    11.094829242595953,
                    1.1144436192806595
                  ],
                  "head_grad_cos": [
                    0.4282667932135943,
                    0.3636488122687085,
                    0.27130881793003775
                  ],
                  "loss_by_route": [
                    0.44836413860321045,
                    0.5177404880523682,
                    0.45880311727523804,
                    0.5569674372673035
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.012485431681852788,
                    0.015235491512612498,
                    0.015339556710387114,
                    0.015078859660206945
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.229671943703513,
                  "detail_logit_rms": 1.5385730626945577,
                  "detail_rms": 0.9989158744328216,
                  "detail_weight": 1.8069266826328743,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.646989612556986,
                    1.1100720989107509,
                    10.605721602351958,
                    0.6684105452124233
                  ],
                  "head_grad_cos": [
                    0.32583014999873117,
                    0.39860880862426684,
                    0.31380863794684577
                  ],
                  "loss_by_route": [
                    0.5720428228378296,
                    0.5812023878097534,
                    0.6130554676055908,
                    0.5473113059997559
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.015492136513298504,
                    0.014580250018298102,
                    0.015448560917846521,
                    0.01537275987357134
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer1": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.575916717098146,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997656996268637,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.128416376940965,
                    1.8848147785825466,
                    10.864597374731993,
                    3.1453735364590822
                  ],
                  "head_grad_cos": [
                    0.44045441813586994,
                    0.45272053668732115,
                    0.4862506469064856
                  ],
                  "loss_by_route": [
                    1.3662352561950684,
                    1.3349647521972656,
                    1.3950858116149902,
                    1.3832310438156128
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010776592884212732,
                    0.010320741683244705,
                    0.011102799326181412,
                    0.01167379249818623
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.31748703282529,
                  "detail_logit_rms": 0.6576739470324078,
                  "detail_rms": 0.9998102098377083,
                  "detail_weight": 0.6959513794536235,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    8.79791950275174,
                    2.161683618118489,
                    15.553734341782064,
                    4.4256806773741735
                  ],
                  "head_grad_cos": [
                    0.6637875286246842,
                    0.6629997908434748,
                    0.6643579541716929
                  ],
                  "loss_by_route": [
                    0.9674860835075378,
                    0.9767728447914124,
                    1.148290753364563,
                    0.9981167912483215
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.012296258544665761,
                    0.011352085624821484,
                    0.01260649184405338,
                    0.012965834292117506
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.606635739045285,
                  "detail_logit_rms": 1.3057853505199803,
                  "detail_rms": 0.999655563253955,
                  "detail_weight": 1.5276855422566684,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    13.214622902145912,
                    1.4319476900109678,
                    9.145899383450757,
                    1.1844678700918005
                  ],
                  "head_grad_cos": [
                    0.5368853390220736,
                    0.48079293275553425,
                    0.33630559921862946
                  ],
                  "loss_by_route": [
                    0.45591527223587036,
                    0.5483710169792175,
                    0.39707815647125244,
                    0.3783721327781677
                  ],
                  "reconstructed_loss_error": 1.1920928955078125e-07,
                  "route_common_abs": [
                    0.014458013116382062,
                    0.015295976612833329,
                    0.014730740891536698,
                    0.013970269355922937
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.205411652379819,
                  "detail_logit_rms": 1.5284968851655059,
                  "detail_rms": 0.999448262782509,
                  "detail_weight": 1.816665469084174,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    9.347040894521696,
                    0.7960281138008974,
                    11.056784226245876,
                    1.2941087201566746
                  ],
                  "head_grad_cos": [
                    0.16301987057211617,
                    0.4294816766130163,
                    0.35399766365968
                  ],
                  "loss_by_route": [
                    0.524491548538208,
                    0.4344070851802826,
                    0.46978962421417236,
                    0.5344542264938354
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01501655381071032,
                    0.012337910942733288,
                    0.015527855008258484,
                    0.015522969355060923
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer2": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.532001487674085,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.999757223052775,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.772705214612678,
                    1.9154585346740498,
                    12.531389815669108,
                    3.227816884263599
                  ],
                  "head_grad_cos": [
                    0.46322249257090975,
                    0.47031151518402736,
                    0.502883552440086
                  ],
                  "loss_by_route": [
                    1.379682183265686,
                    1.354555368423462,
                    1.4149541854858398,
                    1.3992403745651245
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010768193053081632,
                    0.010832084575667977,
                    0.011422278126701713,
                    0.011619649361819029
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.381002574518872,
                  "detail_logit_rms": 0.6571129575112963,
                  "detail_rms": 0.9998015295457079,
                  "detail_weight": 0.6701870597785671,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    9.420162331112488,
                    1.968037759143181,
                    13.53072565503646,
                    4.268927699256766
                  ],
                  "head_grad_cos": [
                    0.606833306329942,
                    0.6149665105284277,
                    0.6463638877316349
                  ],
                  "loss_by_route": [
                    0.9975991249084473,
                    1.0680549144744873,
                    1.1002675294876099,
                    1.0276119709014893
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01311173487920314,
                    0.012480960169341415,
                    0.01217530298163183,
                    0.011431954801082611
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.0110045727088535,
                  "detail_logit_rms": 1.3704953888508262,
                  "detail_rms": 0.999659949879003,
                  "detail_weight": 1.5362090305563347,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.054984249127205,
                    1.6303572778473483,
                    9.579329956802761,
                    1.0212785960968498
                  ],
                  "head_grad_cos": [
                    0.4355135366565378,
                    0.4595409494841652,
                    0.3017056353534783
                  ],
                  "loss_by_route": [
                    0.5251350402832031,
                    0.5445985794067383,
                    0.5044955015182495,
                    0.6593161225318909
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01511659030802548,
                    0.012685066903941333,
                    0.013824992813169956,
                    0.01543230935304507
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.564531042492859,
                  "detail_logit_rms": 1.4945986082174252,
                  "detail_rms": 0.9995107650749894,
                  "detail_weight": 1.7734168228502303,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    9.65676852216104,
                    1.4084039679965243,
                    13.351357841696771,
                    1.0872370292719644
                  ],
                  "head_grad_cos": [
                    0.3810790989709,
                    0.5493218437022793,
                    0.4637241762335104
                  ],
                  "loss_by_route": [
                    0.6029478311538696,
                    0.575950562953949,
                    0.5268927812576294,
                    0.6118519306182861
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01438437766955758,
                    0.012607734533958137,
                    0.014495136303594336,
                    0.014605160571662168
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer3": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.204976036654221,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997527729129244,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.838978124324899,
                    1.7796651845928744,
                    11.614750512656931,
                    3.157473789481407
                  ],
                  "head_grad_cos": [
                    0.43628845690998,
                    0.4303717700196789,
                    0.4651040146537423
                  ],
                  "loss_by_route": [
                    1.3692443370819092,
                    1.3504074811935425,
                    1.4065470695495605,
                    1.4001696109771729
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01069423626177013,
                    0.010772179812192917,
                    0.011353654554113746,
                    0.011563880369067192
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.40023658785024,
                  "detail_logit_rms": 0.6133248133670332,
                  "detail_rms": 0.9998135307778411,
                  "detail_weight": 0.6683411918864666,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    13.630263098923843,
                    2.405415804423456,
                    23.305032351331093,
                    4.190249198512905
                  ],
                  "head_grad_cos": [
                    0.6591039484668507,
                    0.6370287184237577,
                    0.5976827903607052
                  ],
                  "loss_by_route": [
                    0.9334985017776489,
                    1.045134425163269,
                    1.0920562744140625,
                    0.9989184141159058
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011257518082857132,
                    0.013154374901205301,
                    0.014623697468778118,
                    0.012955045502167195
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.653722793769415,
                  "detail_logit_rms": 1.272218348791074,
                  "detail_rms": 0.9996528803481161,
                  "detail_weight": 1.4929247116925364,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.324112546181468,
                    1.599791873934464,
                    9.150840732759173,
                    0.8951979982025026
                  ],
                  "head_grad_cos": [
                    0.2919204046754241,
                    0.3447508899837193,
                    0.28589229527033017
                  ],
                  "loss_by_route": [
                    0.467274010181427,
                    0.6067962050437927,
                    0.5693651437759399,
                    0.5407194495201111
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011709164595231414,
                    0.015273300094122533,
                    0.014031696186066256,
                    0.014183172187085646
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 4.479315164222098,
                  "detail_logit_rms": 1.4440149628514427,
                  "detail_rms": 0.9994435954899805,
                  "detail_weight": 1.7542184439552526,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.842552479106675,
                    0.7253173476364837,
                    12.258887713309274,
                    1.0174279193531708
                  ],
                  "head_grad_cos": [
                    0.10667357341174236,
                    0.2641674136153561,
                    0.4396865489845786
                  ],
                  "loss_by_route": [
                    0.3410488963127136,
                    0.25458598136901855,
                    0.47313588857650757,
                    0.35397273302078247
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.009032097900671943,
                    0.011130091188533697,
                    0.015383014215331059,
                    0.0127247920318041
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer4": [
                {
                  "affine_l2": [],
                  "detail_grad": 10.762658455905967,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997511880196389,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.8770355423886,
                    1.5792235663487677,
                    9.359320996211512,
                    3.1846072578679614
                  ],
                  "head_grad_cos": [
                    0.4296347715130281,
                    0.4082084918350509,
                    0.43798104977268487
                  ],
                  "loss_by_route": [
                    1.3626248836517334,
                    1.343653678894043,
                    1.3873634338378906,
                    1.385693073272705
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010629654745571315,
                    0.010732049588114023,
                    0.011296960292384028,
                    0.01149994507431984
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.327649729907995,
                  "detail_logit_rms": 0.6547126188580145,
                  "detail_rms": 0.9997985798114531,
                  "detail_weight": 0.6603723336138767,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.02488311768749,
                    1.9307081445670424,
                    14.998264891426361,
                    3.9086957885720173
                  ],
                  "head_grad_cos": [
                    0.5852746431503142,
                    0.5582457386197688,
                    0.566198384238544
                  ],
                  "loss_by_route": [
                    1.000895380973816,
                    0.9956040382385254,
                    1.0885188579559326,
                    1.052484154701233
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.011954343412071466,
                    0.012188155931653455,
                    0.01333812226948794,
                    0.012197903590276837
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.629777873949105,
                  "detail_logit_rms": 1.2202523062837733,
                  "detail_rms": 0.999666316154896,
                  "detail_weight": 1.492750247959972,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    17.208813663519475,
                    1.8593921164553386,
                    9.792385746228222,
                    1.0504443161923587
                  ],
                  "head_grad_cos": [
                    0.4222245402876895,
                    0.49339460496486404,
                    0.36401662425744563
                  ],
                  "loss_by_route": [
                    0.6674986481666565,
                    0.6843037605285645,
                    0.6956972479820251,
                    0.6727738380432129
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014676532518933527,
                    0.014997309073805809,
                    0.01548187339881224,
                    0.013803339563310146
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 4.101831098102176,
                  "detail_logit_rms": 1.4963831709794781,
                  "detail_rms": 0.9994330462378869,
                  "detail_weight": 1.7772387666715466,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.1775215674015085,
                    0.7113729671982966,
                    10.952148536371318,
                    0.9730165607353671
                  ],
                  "head_grad_cos": [
                    0.23639952544663326,
                    0.37640403745494966,
                    0.4496546628586478
                  ],
                  "loss_by_route": [
                    0.3017260730266571,
                    0.2453707605600357,
                    0.3336503505706787,
                    0.4015452265739441
                  ],
                  "reconstructed_loss_error": 1.1920928955078125e-07,
                  "route_common_abs": [
                    0.01315387238825072,
                    0.008171918569132686,
                    0.01061281026341021,
                    0.009997082972546423
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer5": [
                {
                  "affine_l2": [],
                  "detail_grad": 10.75144159101059,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997512688251273,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.399194426351443,
                    1.7184442562532527,
                    9.080752027423753,
                    3.362391962030805
                  ],
                  "head_grad_cos": [
                    0.4677131330084566,
                    0.46328389731057557,
                    0.4941963776751996
                  ],
                  "loss_by_route": [
                    1.3662409782409668,
                    1.353621006011963,
                    1.3951513767242432,
                    1.3857760429382324
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010735936230048537,
                    0.01082627521827817,
                    0.011438097571954131,
                    0.011629710905253887
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.000980860354135,
                  "detail_logit_rms": 0.6539902829864516,
                  "detail_rms": 0.9998108670806445,
                  "detail_weight": 0.6781658188325336,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    13.178185734850304,
                    2.6336189868645645,
                    20.053331344239364,
                    3.5559879072132556
                  ],
                  "head_grad_cos": [
                    0.6652995984869444,
                    0.6466265235443495,
                    0.6484304689525417
                  ],
                  "loss_by_route": [
                    0.8728823065757751,
                    0.9307237863540649,
                    1.0074503421783447,
                    0.9218263030052185
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.013012565730605274,
                    0.013483943599567283,
                    0.012130511895520613,
                    0.014275120840466116
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.544976381106685,
                  "detail_logit_rms": 1.3528574014431762,
                  "detail_rms": 0.999705544406728,
                  "detail_weight": 1.555621765687649,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.36451651781361,
                    1.7585974871532573,
                    9.433334922458764,
                    0.9621728460678327
                  ],
                  "head_grad_cos": [
                    0.4994795608068797,
                    0.504076536982083,
                    0.535463093889433
                  ],
                  "loss_by_route": [
                    0.5087472200393677,
                    0.5267161130905151,
                    0.44702163338661194,
                    0.5857021808624268
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014270035522713442,
                    0.012957570562321052,
                    0.012946176273544552,
                    0.015221804613247514
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 4.686863861397917,
                  "detail_logit_rms": 1.4903722184001835,
                  "detail_rms": 0.9994864248901114,
                  "detail_weight": 1.8338913998272115,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    7.530685090901685,
                    0.7664464859282568,
                    13.050777913454901,
                    1.3778713822339281
                  ],
                  "head_grad_cos": [
                    0.4642250416559818,
                    0.4259863708807153,
                    0.4298988889059242
                  ],
                  "loss_by_route": [
                    0.408899188041687,
                    0.34689974784851074,
                    0.3349323272705078,
                    0.32898080348968506
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013409965205937624,
                    0.010079116342240013,
                    0.01029061758890748,
                    0.011967428028583527
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer6": [
                {
                  "affine_l2": [],
                  "detail_grad": 10.112127354339894,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997570868075013,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.363985364975017,
                    1.9292294775669951,
                    8.430068137465998,
                    3.37870810088373
                  ],
                  "head_grad_cos": [
                    0.5068226052058841,
                    0.4924980269380994,
                    0.5288061653998768
                  ],
                  "loss_by_route": [
                    1.3677351474761963,
                    1.3696706295013428,
                    1.4020757675170898,
                    1.3868708610534668
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011260366532951593,
                    0.010730028850957751,
                    0.01127732777968049,
                    0.011482200352475047
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.571777138098684,
                  "detail_logit_rms": 0.6303368594280976,
                  "detail_rms": 0.9998104286822229,
                  "detail_weight": 0.6651485308230681,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.687789279899441,
                    2.286010432888989,
                    13.443685440964495,
                    4.041862659513242
                  ],
                  "head_grad_cos": [
                    0.6793236888284132,
                    0.6679926456768315,
                    0.6770090804942843
                  ],
                  "loss_by_route": [
                    0.9351975917816162,
                    1.0125690698623657,
                    1.0656031370162964,
                    0.9988335967063904
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.012476857053115964,
                    0.012752732029184699,
                    0.014751033973880112,
                    0.01468006195500493
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.6674053431039155,
                  "detail_logit_rms": 1.271269656568893,
                  "detail_rms": 0.9996926193145278,
                  "detail_weight": 1.5015850190161244,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.04391358422914,
                    1.6881058706511816,
                    9.31354605116094,
                    1.0192324456551323
                  ],
                  "head_grad_cos": [
                    0.3607512087552339,
                    0.44386763130096984,
                    0.42976765269828565
                  ],
                  "loss_by_route": [
                    0.5588280558586121,
                    0.6705895662307739,
                    0.730502188205719,
                    0.5306130051612854
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.015571009367704391,
                    0.015176434346358292,
                    0.015600311301113834,
                    0.01514209778906661
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.52412999996128,
                  "detail_logit_rms": 1.3398436770173137,
                  "detail_rms": 0.9993622319127958,
                  "detail_weight": 1.7610681113673414,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.321352571631309,
                    1.2261910811721553,
                    11.779779809589783,
                    1.3028311935838854
                  ],
                  "head_grad_cos": [
                    0.49079391509579495,
                    0.37703265423219856,
                    0.5549555142868356
                  ],
                  "loss_by_route": [
                    0.6277964115142822,
                    0.49662062525749207,
                    0.5129961967468262,
                    0.42983612418174744
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014585015887860209,
                    0.014118283870629966,
                    0.014373285259352997,
                    0.011558002908714116
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer7": [
                {
                  "affine_l2": [],
                  "detail_grad": 10.37202633024476,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997639872698937,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.223031828255862,
                    1.8824808910861366,
                    10.349695473793195,
                    3.248777329100014
                  ],
                  "head_grad_cos": [
                    0.4426269775860029,
                    0.4659803097385715,
                    0.48247864857388933
                  ],
                  "loss_by_route": [
                    1.3722288608551025,
                    1.3750972747802734,
                    1.4077894687652588,
                    1.3868227005004883
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011441988870501518,
                    0.011108343955129385,
                    0.01152567332610488,
                    0.011644483543932438
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.154009805749459,
                  "detail_logit_rms": 0.6094525430745946,
                  "detail_rms": 0.9998222944422763,
                  "detail_weight": 0.6678927382626019,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.403710213244306,
                    2.366026041266743,
                    15.797082239089297,
                    4.5778933023957125
                  ],
                  "head_grad_cos": [
                    0.6869225552866991,
                    0.6843434098778571,
                    0.6999411019640123
                  ],
                  "loss_by_route": [
                    0.984075129032135,
                    1.0468566417694092,
                    1.080326795578003,
                    1.0786912441253662
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01359488652087748,
                    0.013685102574527264,
                    0.014392853765457403,
                    0.01387349737342447
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.553986047168851,
                  "detail_logit_rms": 1.366647831947382,
                  "detail_rms": 0.9996410924633065,
                  "detail_weight": 1.5437119009229665,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    9.979352304686842,
                    1.221561002363566,
                    10.409796907917842,
                    1.282720224735566
                  ],
                  "head_grad_cos": [
                    0.46219384438693356,
                    0.4459900517837679,
                    0.502940958238604
                  ],
                  "loss_by_route": [
                    0.628006100654602,
                    0.5010257959365845,
                    0.5635979175567627,
                    0.5583070516586304
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.015499151610129047,
                    0.014072021236643195,
                    0.01545439290930517,
                    0.01398423092905432
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.343534837440787,
                  "detail_logit_rms": 1.4291142503838055,
                  "detail_rms": 0.9994133861494945,
                  "detail_weight": 1.7901379282185488,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.345624813078887,
                    0.962001137760334,
                    8.879079108907083,
                    1.2281796231573738
                  ],
                  "head_grad_cos": [
                    0.5728540191709042,
                    0.2875898712672915,
                    0.5116407416709037
                  ],
                  "loss_by_route": [
                    0.42537957429885864,
                    0.4856129586696625,
                    0.570415735244751,
                    0.46995168924331665
                  ],
                  "reconstructed_loss_error": 1.1920928955078125e-07,
                  "route_common_abs": [
                    0.014642339296187856,
                    0.015303781630791491,
                    0.014740819211169764,
                    0.011517393635585904
                  ]
                }
              ],
              "fit-F-BNCI2014001-seed13-outer8": [
                {
                  "affine_l2": [],
                  "detail_grad": 9.969801803400829,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9997629495272629,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.586371382401561,
                    1.7040798621193667,
                    11.11937561792878,
                    3.2099408735281423
                  ],
                  "head_grad_cos": [
                    0.4132673686045082,
                    0.4335350108486191,
                    0.43471823785255037
                  ],
                  "loss_by_route": [
                    1.3801864385604858,
                    1.377003788948059,
                    1.4117095470428467,
                    1.371595859527588
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011524591129273176,
                    0.011328372405841947,
                    0.01159105240367353,
                    0.010321723762899637
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.26666588551215,
                  "detail_logit_rms": 0.6179294449451305,
                  "detail_rms": 0.999841078475815,
                  "detail_weight": 0.6657669171150362,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.18251791186816,
                    2.554619586634937,
                    20.76947294441283,
                    4.154818549169766
                  ],
                  "head_grad_cos": [
                    0.631156689851336,
                    0.6678775746615406,
                    0.6380709941134135
                  ],
                  "loss_by_route": [
                    0.9269325137138367,
                    1.015285849571228,
                    1.0189647674560547,
                    1.0730899572372437
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013980988878756762,
                    0.01361954580352176,
                    0.014749882247997448,
                    0.014511216897517443
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.566110654685031,
                  "detail_logit_rms": 1.3222174843196042,
                  "detail_rms": 0.9996257084132794,
                  "detail_weight": 1.484731943961634,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.562212819262607,
                    1.8517522253331533,
                    10.14749468142373,
                    1.2680151479999038
                  ],
                  "head_grad_cos": [
                    0.3811995198315369,
                    0.45621131962126554,
                    0.5142653751845757
                  ],
                  "loss_by_route": [
                    0.6355175971984863,
                    0.5362955331802368,
                    0.6035821437835693,
                    0.6324830651283264
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014844242125036544,
                    0.0135305046569556,
                    0.013611630798550323,
                    0.015170580008998513
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.560911823233307,
                  "detail_logit_rms": 1.4689660367928943,
                  "detail_rms": 0.9991924767237775,
                  "detail_weight": 1.7362664202375448,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.794604620662318,
                    1.0475858617654001,
                    11.146564752701035,
                    1.0351227996132941
                  ],
                  "head_grad_cos": [
                    0.42722907273170385,
                    0.42287967136424864,
                    0.4159490212240279
                  ],
                  "loss_by_route": [
                    0.48303309082984924,
                    0.5360097289085388,
                    0.426538348197937,
                    0.43321672081947327
                  ],
                  "reconstructed_loss_error": 1.1920928955078125e-07,
                  "route_common_abs": [
                    0.013101934222504497,
                    0.014335632309666835,
                    0.01334252255037427,
                    0.011405679186282214
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer0": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.337992520628869,
                    2.3202449380821903,
                    7.4265196807978855,
                    3.1430301974615937
                  ],
                  "head_grad_cos": [
                    0.4986770314133267,
                    0.48397332110466823,
                    0.4788387334175658
                  ],
                  "loss_by_route": [
                    1.3876906633377075,
                    1.4022862911224365,
                    1.3689930438995361,
                    1.4067798852920532
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010450809262692928,
                    0.009942924603819847,
                    0.010160770267248154,
                    0.009950561448931694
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
                    5.64696036031701,
                    2.4164022912097898,
                    6.132596810681963,
                    2.5050555013370097
                  ],
                  "head_grad_cos": [
                    0.35909988900153905,
                    0.41267765147378044,
                    0.35364478943508304
                  ],
                  "loss_by_route": [
                    1.085310697555542,
                    1.047628402709961,
                    1.1123089790344238,
                    1.0201982259750366
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01349304523319006,
                    0.013580253173131496,
                    0.012464239378459752,
                    0.012898847198812291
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
                    7.892122513827058,
                    1.4753891240270374,
                    13.291688519125751,
                    1.7764713835643788
                  ],
                  "head_grad_cos": [
                    0.3484743651774133,
                    0.4388890827804247,
                    0.44082841524016303
                  ],
                  "loss_by_route": [
                    0.5756642818450928,
                    0.597093939781189,
                    0.7713394165039062,
                    0.6125425100326538
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013702972326427698,
                    0.013187152741011232,
                    0.01556194947013939,
                    0.013831644784659147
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
                    9.279095990184263,
                    1.2731702070569733,
                    12.316813669890319,
                    1.8245383145827003
                  ],
                  "head_grad_cos": [
                    0.5067757913698453,
                    0.4257656479372489,
                    0.41762305549631706
                  ],
                  "loss_by_route": [
                    0.8110619783401489,
                    0.7407635450363159,
                    0.7726426124572754,
                    0.7849670648574829
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014538427471734394,
                    0.014444604981690645,
                    0.013138809939846396,
                    0.013736918946960941
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer1": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.49529043265368,
                    2.157155069842422,
                    7.260702257376112,
                    3.3226893508940973
                  ],
                  "head_grad_cos": [
                    0.5041280059613504,
                    0.4989246871694557,
                    0.4771320110209417
                  ],
                  "loss_by_route": [
                    1.380375623703003,
                    1.4010100364685059,
                    1.370349407196045,
                    1.408159613609314
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010454659117385745,
                    0.010014437837526202,
                    0.009554157964885235,
                    0.010081796906888485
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
                    7.084126959968306,
                    2.6995051028383545,
                    6.755809083070983,
                    2.5268219367168894
                  ],
                  "head_grad_cos": [
                    0.4431120232013217,
                    0.47995516223720236,
                    0.4504704986855468
                  ],
                  "loss_by_route": [
                    1.0127323865890503,
                    1.0009384155273438,
                    0.9889280796051025,
                    1.0178533792495728
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.013414232060313225,
                    0.013829584058839828,
                    0.01251632149796933,
                    0.014186007698299363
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
                    9.000434788684114,
                    1.5213959796982925,
                    12.964524003101932,
                    2.054960636588573
                  ],
                  "head_grad_cos": [
                    0.34819785130233044,
                    0.4310287306549295,
                    0.4686420388918854
                  ],
                  "loss_by_route": [
                    0.691253125667572,
                    0.6513819694519043,
                    0.6812024116516113,
                    0.6825034022331238
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.015129988856415366,
                    0.01461491181210417,
                    0.015029244590550661,
                    0.01131199529007132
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
                    8.40502957976551,
                    1.2354622783019853,
                    11.36622053241038,
                    1.4412146250457296
                  ],
                  "head_grad_cos": [
                    0.28760178192436325,
                    0.40195110299084924,
                    0.5336594046334496
                  ],
                  "loss_by_route": [
                    0.6924835443496704,
                    0.5678393840789795,
                    0.6030080318450928,
                    0.5953885912895203
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013110498315654695,
                    0.011106419173302129,
                    0.014342161361128092,
                    0.012378150332017057
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer2": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.70505226993891,
                    2.104057433822689,
                    7.231838929794137,
                    3.4455428357857967
                  ],
                  "head_grad_cos": [
                    0.5172704631401764,
                    0.5130620948432804,
                    0.49162409850751565
                  ],
                  "loss_by_route": [
                    1.379352331161499,
                    1.406794548034668,
                    1.3697320222854614,
                    1.4027583599090576
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01052191760390997,
                    0.010059926891699433,
                    0.009586428524926305,
                    0.010108191287145019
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
                    6.615269783398849,
                    2.8979369025587336,
                    5.774067608699553,
                    2.5542577838637968
                  ],
                  "head_grad_cos": [
                    0.48376621448150736,
                    0.4638937311173845,
                    0.4433430705584269
                  ],
                  "loss_by_route": [
                    1.1054022312164307,
                    1.0981110334396362,
                    1.0807578563690186,
                    1.1342874765396118
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.012351360521279275,
                    0.013634969945997,
                    0.012900115689262748,
                    0.012912756064906716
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
                    7.063914518986072,
                    1.739270280608768,
                    11.379551280807304,
                    1.7526787762003877
                  ],
                  "head_grad_cos": [
                    0.3879747862253506,
                    0.3650975074365559,
                    0.3816439522635309
                  ],
                  "loss_by_route": [
                    0.7229191064834595,
                    0.8384766578674316,
                    0.7757867574691772,
                    0.7365788221359253
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.015006337622850197,
                    0.015270171032170765,
                    0.014899525289365556,
                    0.011082762386649847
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
                    8.19807332807725,
                    1.1413237584705953,
                    7.476487990433706,
                    1.0546613058450212
                  ],
                  "head_grad_cos": [
                    0.3092028155647494,
                    0.40172937754560645,
                    0.35619885345841285
                  ],
                  "loss_by_route": [
                    0.8618823289871216,
                    0.6803098917007446,
                    0.6526209115982056,
                    0.7320292592048645
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014809473403147422,
                    0.015279012906830758,
                    0.013367617269977927,
                    0.012089012656360865
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer3": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.804970021575382,
                    2.0270209529476,
                    7.074957988854339,
                    3.4769674751442254
                  ],
                  "head_grad_cos": [
                    0.5141054810137771,
                    0.5195657625460336,
                    0.4936303463218714
                  ],
                  "loss_by_route": [
                    1.3867920637130737,
                    1.4051915407180786,
                    1.3681490421295166,
                    1.3971529006958008
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010508384555578232,
                    0.01003858563490212,
                    0.009550581220537424,
                    0.01007842575199902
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
                    6.314696323960358,
                    2.5126768572032785,
                    7.40936849474931,
                    2.2667171887438244
                  ],
                  "head_grad_cos": [
                    0.41088460382966374,
                    0.436948516477104,
                    0.3972808534291594
                  ],
                  "loss_by_route": [
                    1.0579676628112793,
                    1.0594731569290161,
                    1.0285639762878418,
                    1.1041769981384277
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012784573715180159,
                    0.012333257589489222,
                    0.013334226794540882,
                    0.012595364358276129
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
                    8.544064251374996,
                    2.0883165700524664,
                    12.899648665790291,
                    1.8065026437729372
                  ],
                  "head_grad_cos": [
                    0.44767537238648136,
                    0.43522475225463847,
                    0.4478518689860225
                  ],
                  "loss_by_route": [
                    0.8481321334838867,
                    0.7189865112304688,
                    0.8311863541603088,
                    0.751667320728302
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.01536677907279052,
                    0.014600949576561106,
                    0.014281754525995005,
                    0.013634475588332862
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
                    8.952717700128044,
                    1.1895545396265992,
                    12.399901966268883,
                    1.4411393569641349
                  ],
                  "head_grad_cos": [
                    0.4509527667960603,
                    0.4082015044307422,
                    0.37301307461284294
                  ],
                  "loss_by_route": [
                    0.8412020206451416,
                    0.6273029446601868,
                    0.6714634895324707,
                    0.6890881657600403
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014969258510973305,
                    0.015221370096696774,
                    0.014301258197519928,
                    0.015392476067063399
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer4": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.9132522066589495,
                    1.9794158903402421,
                    7.314956905527376,
                    3.5341190476207904
                  ],
                  "head_grad_cos": [
                    0.5143181545770179,
                    0.5222949866795024,
                    0.5021546708330396
                  ],
                  "loss_by_route": [
                    1.3888272047042847,
                    1.4048595428466797,
                    1.369315505027771,
                    1.399261474609375
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010521725751459599,
                    0.010043218033388257,
                    0.009564678184688091,
                    0.010080079082399607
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
                    7.526296236247896,
                    2.7538466321837682,
                    6.35397879694714,
                    2.6645030849735476
                  ],
                  "head_grad_cos": [
                    0.46688489105708786,
                    0.5050484266304971,
                    0.44546590493341287
                  ],
                  "loss_by_route": [
                    1.0582966804504395,
                    1.0750956535339355,
                    1.0167620182037354,
                    1.080420970916748
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013073825044557452,
                    0.011679446790367365,
                    0.013159110443666577,
                    0.012200627475976944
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
                    9.95277011475018,
                    2.1608538341358217,
                    11.82279017292236,
                    1.611117891083596
                  ],
                  "head_grad_cos": [
                    0.45217694451001067,
                    0.40277717939494756,
                    0.5151385056560696
                  ],
                  "loss_by_route": [
                    0.7547383308410645,
                    0.7931393980979919,
                    0.7167729139328003,
                    0.8229462504386902
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014520546534185996,
                    0.01398559952940559,
                    0.013880563201382756,
                    0.015300162566243586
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
                    8.270459543427666,
                    1.0645835026283237,
                    8.296596767132325,
                    1.2970300433981048
                  ],
                  "head_grad_cos": [
                    0.35654040534812104,
                    0.3721324619241918,
                    0.4565910311200839
                  ],
                  "loss_by_route": [
                    0.6527159214019775,
                    0.7437800168991089,
                    0.5433283448219299,
                    0.5502505302429199
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012530412059277296,
                    0.015068668963067466,
                    0.013644409249536693,
                    0.013135492336004972
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer5": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.420915716526886,
                    2.029692847803503,
                    8.540867861839432,
                    3.548587548029934
                  ],
                  "head_grad_cos": [
                    0.5222418893020839,
                    0.5257154182714243,
                    0.5039492590762644
                  ],
                  "loss_by_route": [
                    1.3779016733169556,
                    1.387404441833496,
                    1.3546159267425537,
                    1.385969638824463
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010625289287418127,
                    0.010205639409832656,
                    0.00967562384903431,
                    0.010228291619569063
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
                    6.974435074837538,
                    2.814953394720522,
                    8.875346246072976,
                    2.493200347794198
                  ],
                  "head_grad_cos": [
                    0.4650873079263391,
                    0.4750148860536538,
                    0.4334669152439228
                  ],
                  "loss_by_route": [
                    1.1186115741729736,
                    1.056928038597107,
                    1.0905498266220093,
                    1.1022303104400635
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013397957547567785,
                    0.012521532597020268,
                    0.01174948108382523,
                    0.011852987692691386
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
                    10.791887146347875,
                    1.6472505092298904,
                    11.185817666319052,
                    1.500235385391201
                  ],
                  "head_grad_cos": [
                    0.3570620262153689,
                    0.42816980468609506,
                    0.4842274305255829
                  ],
                  "loss_by_route": [
                    0.613196849822998,
                    0.6284047365188599,
                    0.6796201467514038,
                    0.64312744140625
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013528196141123772,
                    0.013941846322268248,
                    0.01309513277374208,
                    0.012464531231671572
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
                    15.200654421880751,
                    1.716867634936773,
                    11.002340579557728,
                    1.5456287151389416
                  ],
                  "head_grad_cos": [
                    0.46135508741030573,
                    0.5250667475308608,
                    0.6374252548034589
                  ],
                  "loss_by_route": [
                    0.6944401264190674,
                    0.5496236085891724,
                    0.5554168224334717,
                    0.6966087818145752
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014729819520148624,
                    0.013923893422543188,
                    0.013496726285666227,
                    0.014788680770642285
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer6": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.565036359994845,
                    2.071839576308063,
                    7.160257084577786,
                    3.124813070832613
                  ],
                  "head_grad_cos": [
                    0.48211957268745237,
                    0.48235741867688137,
                    0.46144028477428445
                  ],
                  "loss_by_route": [
                    1.3734139204025269,
                    1.3818981647491455,
                    1.359893798828125,
                    1.3690130710601807
                  ],
                  "reconstructed_loss_error": 9.5367431640625e-07,
                  "route_common_abs": [
                    0.00977703370153904,
                    0.010429907822981477,
                    0.009579481091350317,
                    0.010061012231744826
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
                    5.398180274425434,
                    3.142124707095898,
                    6.260300453628213,
                    2.7125611483667385
                  ],
                  "head_grad_cos": [
                    0.5169828277635378,
                    0.5149591038662295,
                    0.5068310701908608
                  ],
                  "loss_by_route": [
                    1.097374439239502,
                    1.0748012065887451,
                    1.116804838180542,
                    1.0969080924987793
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.012958250241354108,
                    0.012780047953128815,
                    0.012201055767945945,
                    0.011769677512347698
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
                    8.657174792617738,
                    1.3955556476489093,
                    18.240002107126244,
                    2.0235727115220925
                  ],
                  "head_grad_cos": [
                    0.16459798399348188,
                    0.24566907508432656,
                    0.2151543280051739
                  ],
                  "loss_by_route": [
                    0.7165049314498901,
                    0.7686884999275208,
                    0.8207821846008301,
                    0.7123990654945374
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013175337691791356,
                    0.012966535054147243,
                    0.01362646883353591,
                    0.013895623851567507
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
                    10.411717307470758,
                    1.0513022340074007,
                    12.895485300628716,
                    1.6030041604324634
                  ],
                  "head_grad_cos": [
                    0.5613923468719166,
                    0.5453307034121442,
                    0.5711888462489607
                  ],
                  "loss_by_route": [
                    0.7037471532821655,
                    0.5483464002609253,
                    0.5785622596740723,
                    0.5757865309715271
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013227913703303784,
                    0.012100590422051027,
                    0.013925002422183752,
                    0.014672243341919966
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer7": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.799359937047544,
                    2.4375813407970495,
                    7.091939437183405,
                    2.9817841134614653
                  ],
                  "head_grad_cos": [
                    0.4479164861976719,
                    0.4737964377764279,
                    0.44922548008305324
                  ],
                  "loss_by_route": [
                    1.3735668659210205,
                    1.366464614868164,
                    1.3489084243774414,
                    1.3605341911315918
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.009491806500591338,
                    0.01077384827658534,
                    0.009576388401910663,
                    0.010485888458788395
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
                    5.410950165648818,
                    3.2543038336478847,
                    7.107991179050209,
                    2.7795424005519207
                  ],
                  "head_grad_cos": [
                    0.5005034141459757,
                    0.44719149209467307,
                    0.5324580760033877
                  ],
                  "loss_by_route": [
                    1.1603093147277832,
                    1.1214872598648071,
                    1.1880645751953125,
                    1.1583740711212158
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01279136718949303,
                    0.012341087334789336,
                    0.01278529642149806,
                    0.011627530679106712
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
                    6.7441508070245995,
                    1.6186117546578844,
                    11.986805858026502,
                    2.1715019030025626
                  ],
                  "head_grad_cos": [
                    0.3091830382627405,
                    0.4496338336972404,
                    0.5540687218125226
                  ],
                  "loss_by_route": [
                    0.80511474609375,
                    0.8008700609207153,
                    0.8111364841461182,
                    0.7633098363876343
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014290443068603054,
                    0.01258402549137827,
                    0.013626354048028588,
                    0.013037667144089937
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
                    11.816005972226009,
                    1.1287633823975793,
                    12.171770658771976,
                    1.6563542717768394
                  ],
                  "head_grad_cos": [
                    0.44046068622938106,
                    0.46233147299925925,
                    0.46650647256809546
                  ],
                  "loss_by_route": [
                    0.809726893901825,
                    0.7190455198287964,
                    0.6431486010551453,
                    0.685592770576477
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014870427185087465,
                    0.013674753485247493,
                    0.013354854425415397,
                    0.013668567364220507
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed12-outer8": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.329793770293114,
                    2.3320873951303933,
                    7.580419650874079,
                    3.5212115210983286
                  ],
                  "head_grad_cos": [
                    0.4665419309948972,
                    0.5114332917434499,
                    0.4854282695390569
                  ],
                  "loss_by_route": [
                    1.4098758697509766,
                    1.4080952405929565,
                    1.3888204097747803,
                    1.375848412513733
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.009589013177901506,
                    0.011904038023203611,
                    0.010258657624945045,
                    0.009569985326379538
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
                    7.1840607522239255,
                    3.1299508420424074,
                    9.059435500320197,
                    3.0118537634820273
                  ],
                  "head_grad_cos": [
                    0.5221283589677763,
                    0.5051689573499359,
                    0.5000705243124348
                  ],
                  "loss_by_route": [
                    1.123431921005249,
                    1.1134151220321655,
                    1.1638095378875732,
                    1.1250941753387451
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012245736666955054,
                    0.01159445894882083,
                    0.011458551074611023,
                    0.012359663378447294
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
                    8.394557898129754,
                    1.2244826392954458,
                    13.489747563523267,
                    2.1785067352012306
                  ],
                  "head_grad_cos": [
                    0.48414688624135954,
                    0.32689212925329725,
                    0.4907337782336199
                  ],
                  "loss_by_route": [
                    0.7053879499435425,
                    0.6578772068023682,
                    0.8174676299095154,
                    0.8498395681381226
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01312577340286225,
                    0.012528182269306853,
                    0.013054428825853392,
                    0.014808858977630734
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
                    11.5096531469304,
                    1.0703755887113637,
                    8.807472183531962,
                    1.2199491001242182
                  ],
                  "head_grad_cos": [
                    0.29947131354535717,
                    0.4055366988500272,
                    0.473557959735452
                  ],
                  "loss_by_route": [
                    0.6692965030670166,
                    0.8026714324951172,
                    0.6946194767951965,
                    0.5621259212493896
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014453039053478278,
                    0.015016843492048793,
                    0.013943824917078018,
                    0.010793276713229716
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer0": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.31864486380144,
                    1.929184259252447,
                    9.698300046707217,
                    3.1206190331663874
                  ],
                  "head_grad_cos": [
                    0.4525874747574242,
                    0.4618272035647023,
                    0.49330589120423174
                  ],
                  "loss_by_route": [
                    1.3736953735351562,
                    1.3439252376556396,
                    1.3974515199661255,
                    1.387972354888916
                  ],
                  "reconstructed_loss_error": 9.5367431640625e-07,
                  "route_common_abs": [
                    0.011240030988119543,
                    0.010285991709679365,
                    0.01105821318924427,
                    0.011637282092124224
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
                    8.80693471144958,
                    2.736683827736828,
                    9.609656705094531,
                    4.023556092505129
                  ],
                  "head_grad_cos": [
                    0.6784516265332503,
                    0.6655447980935685,
                    0.6990133083730089
                  ],
                  "loss_by_route": [
                    1.025219202041626,
                    1.0285613536834717,
                    1.0799270868301392,
                    1.04844069480896
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.01221681950846687,
                    0.012253659893758595,
                    0.014498693912173621,
                    0.014457902580033988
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
                    8.121870570840303,
                    1.3996659218685146,
                    7.52627555503298,
                    1.6036905207568384
                  ],
                  "head_grad_cos": [
                    0.4677595506306479,
                    0.4686367474321729,
                    0.46876917498593895
                  ],
                  "loss_by_route": [
                    0.5916598439216614,
                    0.7005321979522705,
                    0.6191462278366089,
                    0.590927004814148
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013230659838882275,
                    0.012563338692416437,
                    0.012427797948475927,
                    0.0118095851862563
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
                    9.55966264650565,
                    1.1243452956247482,
                    7.915196494670117,
                    1.2506029481187024
                  ],
                  "head_grad_cos": [
                    0.3596377048320518,
                    0.36046257689981315,
                    0.24552661856209834
                  ],
                  "loss_by_route": [
                    0.8260806798934937,
                    0.7764023542404175,
                    0.7460156083106995,
                    0.687486469745636
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.011708086589351296,
                    0.015331732982303947,
                    0.015595612536088765,
                    0.015497135027544573
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer1": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.128416376940965,
                    1.8848147785825466,
                    10.864597374731993,
                    3.1453735364590822
                  ],
                  "head_grad_cos": [
                    0.44045441813586994,
                    0.45272053668732115,
                    0.4862506469064856
                  ],
                  "loss_by_route": [
                    1.3662352561950684,
                    1.3349647521972656,
                    1.3950858116149902,
                    1.3832310438156128
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010776592884212732,
                    0.010320741683244705,
                    0.011102799326181412,
                    0.01167379249818623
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
                    6.688082720868108,
                    2.2694530184269404,
                    7.218167484289032,
                    4.287738657552022
                  ],
                  "head_grad_cos": [
                    0.6374985562661297,
                    0.6203478443461041,
                    0.6237045685052406
                  ],
                  "loss_by_route": [
                    1.0131475925445557,
                    1.0117459297180176,
                    1.090011477470398,
                    1.038947582244873
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013184167735744268,
                    0.01221394445747137,
                    0.01416467924718745,
                    0.014411576354177669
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
                    9.64981724296435,
                    1.6684297961845493,
                    8.925519930547134,
                    1.5624412079224006
                  ],
                  "head_grad_cos": [
                    0.40759913109617074,
                    0.435834627164039,
                    0.48270056555700486
                  ],
                  "loss_by_route": [
                    0.5906832218170166,
                    0.5611218214035034,
                    0.5990219116210938,
                    0.5689451098442078
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013296119923325023,
                    0.014018586138263345,
                    0.015351909332821378,
                    0.013520539680030197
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
                    8.06409968594065,
                    1.0360496868835254,
                    7.593833484017508,
                    1.1300793903650757
                  ],
                  "head_grad_cos": [
                    0.2309451712338267,
                    0.35437249914016394,
                    0.27791669541568376
                  ],
                  "loss_by_route": [
                    0.6547488570213318,
                    0.5562033653259277,
                    0.7003731727600098,
                    0.6379671692848206
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012071777135133743,
                    0.012272642168682069,
                    0.015238273044815287,
                    0.015527535608271137
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer2": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.772705214612678,
                    1.9154585346740498,
                    12.531389815669108,
                    3.227816884263599
                  ],
                  "head_grad_cos": [
                    0.46322249257090975,
                    0.47031151518402736,
                    0.502883552440086
                  ],
                  "loss_by_route": [
                    1.379682183265686,
                    1.354555368423462,
                    1.4149541854858398,
                    1.3992403745651245
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010768193053081632,
                    0.010832084575667977,
                    0.011422278126701713,
                    0.011619649361819029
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
                    5.313243692241299,
                    2.1941846676371948,
                    6.146170817089062,
                    4.430384082914912
                  ],
                  "head_grad_cos": [
                    0.6234816886159573,
                    0.6040337267100703,
                    0.6416904584262972
                  ],
                  "loss_by_route": [
                    1.0464917421340942,
                    1.0674552917480469,
                    1.1647326946258545,
                    1.151878833770752
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.011499230982735753,
                    0.012924370705150068,
                    0.014089542208239436,
                    0.014362266476382501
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
                    7.082945113453337,
                    1.5838883690087484,
                    12.033425123174489,
                    1.752734995094827
                  ],
                  "head_grad_cos": [
                    0.5117356320121935,
                    0.5383344895766033,
                    0.5670942658451823
                  ],
                  "loss_by_route": [
                    0.6350176334381104,
                    0.7141046524047852,
                    0.628803551197052,
                    0.6536092758178711
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011230984353460371,
                    0.012844322714954615,
                    0.01489174631080914,
                    0.01477797093684785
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
                    7.774917939377487,
                    1.1424394754415548,
                    10.247057246952005,
                    1.3884476962938632
                  ],
                  "head_grad_cos": [
                    0.436285511118886,
                    0.4419501887963728,
                    0.42725805561581887
                  ],
                  "loss_by_route": [
                    0.6960406303405762,
                    0.6451056003570557,
                    0.8028573393821716,
                    0.7592035531997681
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014895534466631943,
                    0.011199554719496518,
                    0.013885620362998452,
                    0.015518238149525132
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer3": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.838978124324899,
                    1.7796651845928744,
                    11.614750512656931,
                    3.157473789481407
                  ],
                  "head_grad_cos": [
                    0.43628845690998,
                    0.4303717700196789,
                    0.4651040146537423
                  ],
                  "loss_by_route": [
                    1.3692443370819092,
                    1.3504074811935425,
                    1.4065470695495605,
                    1.4001696109771729
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01069423626177013,
                    0.010772179812192917,
                    0.011353654554113746,
                    0.011563880369067192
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
                    6.4707702080762095,
                    2.5645141715851443,
                    8.421073509238806,
                    4.460251867628408
                  ],
                  "head_grad_cos": [
                    0.6014855593676034,
                    0.6199023461120567,
                    0.6263226909627839
                  ],
                  "loss_by_route": [
                    1.091472864151001,
                    1.0835397243499756,
                    1.1067090034484863,
                    1.1260099411010742
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.013525937683880329,
                    0.012344414368271828,
                    0.011920690187253058,
                    0.014524875601637177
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
                    10.454257212689148,
                    1.8954470968405637,
                    12.15703112498145,
                    1.6502272769284896
                  ],
                  "head_grad_cos": [
                    0.4573089979871291,
                    0.47979891477371234,
                    0.5595704409152324
                  ],
                  "loss_by_route": [
                    0.6416918039321899,
                    0.6116549968719482,
                    0.7379245758056641,
                    0.628073513507843
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014838322884955346,
                    0.013576853390986798,
                    0.014557176502421498,
                    0.015068654896367661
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
                    8.14985292480162,
                    1.2413474531693205,
                    10.2103320207691,
                    1.4500597556956425
                  ],
                  "head_grad_cos": [
                    0.4168331033056195,
                    0.4680470053966284,
                    0.5105414492840874
                  ],
                  "loss_by_route": [
                    0.6204560995101929,
                    0.6055675745010376,
                    0.7637819051742554,
                    0.6688288450241089
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.013082303579722065,
                    0.01225005992455408,
                    0.014140194572973996,
                    0.014978410792537034
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer4": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.8770355423886,
                    1.5792235663487677,
                    9.359320996211512,
                    3.1846072578679614
                  ],
                  "head_grad_cos": [
                    0.4296347715130281,
                    0.4082084918350509,
                    0.43798104977268487
                  ],
                  "loss_by_route": [
                    1.3626248836517334,
                    1.343653678894043,
                    1.3873634338378906,
                    1.385693073272705
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010629654745571315,
                    0.010732049588114023,
                    0.011296960292384028,
                    0.01149994507431984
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
                    8.654964650682844,
                    2.645262919978627,
                    6.357103823719123,
                    4.491732597445478
                  ],
                  "head_grad_cos": [
                    0.6116590011911318,
                    0.640212149384159,
                    0.6535116066462753
                  ],
                  "loss_by_route": [
                    1.102651834487915,
                    1.135919213294983,
                    1.1912696361541748,
                    1.152390718460083
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011221781838685274,
                    0.012852633255533874,
                    0.013084185309708118,
                    0.013882815255783498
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
                    8.655633458233897,
                    1.808125476765001,
                    12.188880921052567,
                    1.8208484650549308
                  ],
                  "head_grad_cos": [
                    0.531790366566304,
                    0.5163281079850617,
                    0.5420020355222306
                  ],
                  "loss_by_route": [
                    0.6175158023834229,
                    0.7080227732658386,
                    0.6561311483383179,
                    0.7238644361495972
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013414995977655053,
                    0.014015765496878885,
                    0.012606993317604065,
                    0.01538561162226415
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
                    5.954659427000502,
                    1.0581011868846077,
                    8.036930779450099,
                    1.0704763230165084
                  ],
                  "head_grad_cos": [
                    0.2976190835208966,
                    0.37277870167925165,
                    0.3646743741455573
                  ],
                  "loss_by_route": [
                    0.6652964353561401,
                    0.48395034670829773,
                    0.6767153739929199,
                    0.5865887999534607
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012689825845882297,
                    0.010605063987895846,
                    0.013157593784853816,
                    0.015527249182923697
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer5": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.399194426351443,
                    1.7184442562532527,
                    9.080752027423753,
                    3.362391962030805
                  ],
                  "head_grad_cos": [
                    0.4677131330084566,
                    0.46328389731057557,
                    0.4941963776751996
                  ],
                  "loss_by_route": [
                    1.3662409782409668,
                    1.353621006011963,
                    1.3951513767242432,
                    1.3857760429382324
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010735936230048537,
                    0.01082627521827817,
                    0.011438097571954131,
                    0.011629710905253887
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
                    7.842716641034145,
                    2.8499253818369366,
                    6.576699294370863,
                    3.6894876670256904
                  ],
                  "head_grad_cos": [
                    0.6336297020018714,
                    0.6212472687379968,
                    0.6438585902295562
                  ],
                  "loss_by_route": [
                    0.9945836067199707,
                    1.05324387550354,
                    1.1081223487854004,
                    1.056512475013733
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012571238941745833,
                    0.01370900438632816,
                    0.012428903835825622,
                    0.01428327699250076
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
                    11.43867311914349,
                    1.7748680180804177,
                    7.9944708073071045,
                    1.3004552734873975
                  ],
                  "head_grad_cos": [
                    0.36562371517621395,
                    0.3860608006971833,
                    0.42827037263530526
                  ],
                  "loss_by_route": [
                    0.5924962162971497,
                    0.6082348227500916,
                    0.6841925382614136,
                    0.6150548458099365
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013885404565371573,
                    0.012816672155167907,
                    0.012799807574737088,
                    0.014648760267846228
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
                    6.963702554355457,
                    0.87998079681157,
                    8.204284746463006,
                    1.0769075725379031
                  ],
                  "head_grad_cos": [
                    0.36018129459103315,
                    0.3788757089304513,
                    0.3555486460850792
                  ],
                  "loss_by_route": [
                    0.4842063784599304,
                    0.5436112880706787,
                    0.545539379119873,
                    0.4361799955368042
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.011607289721723646,
                    0.013199730950873345,
                    0.012465436710044742,
                    0.012488464242778718
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer6": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.363985364975017,
                    1.9292294775669951,
                    8.430068137465998,
                    3.37870810088373
                  ],
                  "head_grad_cos": [
                    0.5068226052058841,
                    0.4924980269380994,
                    0.5288061653998768
                  ],
                  "loss_by_route": [
                    1.3677351474761963,
                    1.3696706295013428,
                    1.4020757675170898,
                    1.3868708610534668
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011260366532951593,
                    0.010730028850957751,
                    0.01127732777968049,
                    0.011482200352475047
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
                    7.1955665260076405,
                    2.876541537680333,
                    7.594978855463948,
                    4.435106216928372
                  ],
                  "head_grad_cos": [
                    0.6445236270710013,
                    0.6431756762724974,
                    0.6467025797587758
                  ],
                  "loss_by_route": [
                    1.1177494525909424,
                    1.1688523292541504,
                    1.2071452140808105,
                    1.180497646331787
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01329233602155,
                    0.012576089706271887,
                    0.012506844010204077,
                    0.013101226184517145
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
                    9.21414613041786,
                    1.6502108448396036,
                    7.616820155696041,
                    1.1859861280843624
                  ],
                  "head_grad_cos": [
                    0.26220086464022924,
                    0.28483403068113966,
                    0.2863747440751063
                  ],
                  "loss_by_route": [
                    0.6216254830360413,
                    0.7128257751464844,
                    0.7083603143692017,
                    0.6640216112136841
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013940681179519743,
                    0.014392586890608072,
                    0.01441832771524787,
                    0.014641538484283956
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
                    7.513266898454338,
                    0.9163027517300475,
                    8.966792500624033,
                    1.2347219215400684
                  ],
                  "head_grad_cos": [
                    0.24002329765834501,
                    0.28920747457938717,
                    0.33986925015676717
                  ],
                  "loss_by_route": [
                    0.7773368954658508,
                    0.5778391361236572,
                    0.6692553758621216,
                    0.6027714014053345
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.015504340641200542,
                    0.013950477470643818,
                    0.013096168447418677,
                    0.013606126129161566
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer7": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    6.223031828255862,
                    1.8824808910861366,
                    10.349695473793195,
                    3.248777329100014
                  ],
                  "head_grad_cos": [
                    0.4426269775860029,
                    0.4659803097385715,
                    0.48247864857388933
                  ],
                  "loss_by_route": [
                    1.3722288608551025,
                    1.3750972747802734,
                    1.4077894687652588,
                    1.3868227005004883
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011441988870501518,
                    0.011108343955129385,
                    0.01152567332610488,
                    0.011644483543932438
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
                    4.873976735638513,
                    2.723702622621877,
                    8.342515765536017,
                    4.985218621736983
                  ],
                  "head_grad_cos": [
                    0.6418435250574641,
                    0.6261216322199443,
                    0.6477531963764068
                  ],
                  "loss_by_route": [
                    1.1532413959503174,
                    1.2144616842269897,
                    1.2032580375671387,
                    1.230215311050415
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.012291063845623285,
                    0.013447719160467386,
                    0.012072738725692034,
                    0.012098163220798597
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
                    5.874417734894951,
                    1.3308706071903076,
                    9.419441325583351,
                    1.374783133192251
                  ],
                  "head_grad_cos": [
                    0.2361546772595535,
                    0.23422481398663428,
                    0.21209103843400084
                  ],
                  "loss_by_route": [
                    0.7150309681892395,
                    0.6644994020462036,
                    0.6790167093276978,
                    0.7064846754074097
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.014739864534931257,
                    0.01520014344714582,
                    0.013757727399934083,
                    0.01448852167231962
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
                    6.853645073739632,
                    0.9220578436083904,
                    9.656982050978641,
                    1.2339662204225479
                  ],
                  "head_grad_cos": [
                    0.42524110334509047,
                    0.23417504993939697,
                    0.41986219815004555
                  ],
                  "loss_by_route": [
                    0.5763823390007019,
                    0.6790434122085571,
                    0.6889163255691528,
                    0.6831210255622864
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010996430180966854,
                    0.014516092371195555,
                    0.015549502471913002,
                    0.013511376426322386
                  ]
                }
              ],
              "fit-M4-BNCI2014001-seed13-outer8": [
                {
                  "affine_l2": [],
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.586371382401561,
                    1.7040798621193667,
                    11.11937561792878,
                    3.2099408735281423
                  ],
                  "head_grad_cos": [
                    0.4132673686045082,
                    0.4335350108486191,
                    0.43471823785255037
                  ],
                  "loss_by_route": [
                    1.3801864385604858,
                    1.377003788948059,
                    1.4117095470428467,
                    1.371595859527588
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.011524591129273176,
                    0.011328372405841947,
                    0.01159105240367353,
                    0.010321723762899637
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
                    5.187250575389331,
                    2.9285189088213266,
                    11.83247290844667,
                    6.321456502888963
                  ],
                  "head_grad_cos": [
                    0.7713365225917554,
                    0.7468713246086656,
                    0.7532196418298085
                  ],
                  "loss_by_route": [
                    1.1506850719451904,
                    1.2016044855117798,
                    1.1836869716644287,
                    1.1708526611328125
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01356314675649628,
                    0.012084131129086018,
                    0.012822604388929904,
                    0.01253130566328764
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
                    8.212602866615589,
                    1.7267854804394736,
                    8.748266261988617,
                    1.534131394843805
                  ],
                  "head_grad_cos": [
                    0.3756299164217769,
                    0.28748910090361607,
                    0.365232687617434
                  ],
                  "loss_by_route": [
                    0.7245920896530151,
                    0.6917058229446411,
                    0.6808136701583862,
                    0.7309763431549072
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014511008630506694,
                    0.01397814555093646,
                    0.01336579688359052,
                    0.01518495479831472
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
                    10.743199194495691,
                    1.1521042292666928,
                    8.511784572441469,
                    1.2498199723036627
                  ],
                  "head_grad_cos": [
                    0.3878252751129014,
                    0.3580119630798818,
                    0.35868624838367413
                  ],
                  "loss_by_route": [
                    0.6636834740638733,
                    0.8136014938354492,
                    0.7141294479370117,
                    0.6786717176437378
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.014162172141368501,
                    0.014737534735104418,
                    0.013240414671599865,
                    0.01342297343944665
                  ]
                }
              ],
              "fit-S-BNCI2014001-seed12-outer0": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.589568870678201,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9994636705517954,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.337992520628869,
                    2.3202449380821903,
                    7.4265196807978855,
                    3.1430301974615937
                  ],
                  "head_grad_cos": [
                    0.4986770314133267,
                    0.48397332110466823,
                    0.4788387334175658
                  ],
                  "loss_by_route": [
                    1.3876906633377075,
                    1.4022862911224365,
                    1.3689930438995361,
                    1.4067798852920532
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010450809262692928,
                    0.009942924603819847,
                    0.010160770267248154,
                    0.009950561448931694
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.20169305875616,
                  "detail_logit_rms": 0.6923063595184703,
                  "detail_rms": 0.9996145028819106,
                  "detail_weight": 0.642607008987559,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.43982609465434,
                    3.2177842145453948,
                    12.814965502065196,
                    2.7873739456879543
                  ],
                  "head_grad_cos": [
                    0.586859990081195,
                    0.5784071593955511,
                    0.5570485697237435
                  ],
                  "loss_by_route": [
                    0.9909192323684692,
                    1.0461788177490234,
                    1.0421226024627686,
                    0.9531419277191162
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.013603214407339692,
                    0.013945904211141169,
                    0.011760134133510292,
                    0.013155295047909021
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.017097394492075,
                  "detail_logit_rms": 1.164887339358421,
                  "detail_rms": 0.9992740631684511,
                  "detail_weight": 1.2390636432314692,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.103410695428792,
                    1.255451720584041,
                    13.134327573989236,
                    1.6260460256546894
                  ],
                  "head_grad_cos": [
                    0.43018346302875776,
                    0.2964210582626621,
                    0.5055097614303685
                  ],
                  "loss_by_route": [
                    0.5275905132293701,
                    0.558417558670044,
                    0.5971890091896057,
                    0.4964810609817505
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012664885700360173,
                    0.012462888262234628,
                    0.01514810327375812,
                    0.014197356314980425
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 7.120107441523664,
                  "detail_logit_rms": 1.2253501919723089,
                  "detail_rms": 0.9990562809024154,
                  "detail_weight": 1.3873395068271783,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    15.748921201945734,
                    1.412269969783391,
                    14.09869758998976,
                    1.4589014451527813
                  ],
                  "head_grad_cos": [
                    0.296732570336375,
                    0.3594292434010165,
                    0.5426188443432962
                  ],
                  "loss_by_route": [
                    0.6744283437728882,
                    0.7568280696868896,
                    0.6311025619506836,
                    0.7256199717521667
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013891583541408181,
                    0.015536680899685962,
                    0.01468185747944517,
                    0.01524364869328565
                  ]
                }
              ],
              "fit-S-BNCI2014001-seed12-outer1": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.88896424390448,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9994910851636735,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.49529043265368,
                    2.157155069842422,
                    7.260702257376112,
                    3.3226893508940973
                  ],
                  "head_grad_cos": [
                    0.5041280059613504,
                    0.4989246871694557,
                    0.4771320110209417
                  ],
                  "loss_by_route": [
                    1.380375623703003,
                    1.4010100364685059,
                    1.370349407196045,
                    1.408159613609314
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010454659117385745,
                    0.010014437837526202,
                    0.009554157964885235,
                    0.010081796906888485
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.931076623449227,
                  "detail_logit_rms": 0.6434081791732674,
                  "detail_rms": 0.9995468549744413,
                  "detail_weight": 0.6281922712820444,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    9.952233039537209,
                    2.914048754730741,
                    11.126963240493014,
                    2.5236424357221665
                  ],
                  "head_grad_cos": [
                    0.5593692067164555,
                    0.5425739976874138,
                    0.5290087089474097
                  ],
                  "loss_by_route": [
                    0.9476722478866577,
                    0.9989973306655884,
                    0.9741209149360657,
                    0.8972892761230469
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.012945437803864479,
                    0.01355045021045953,
                    0.013162066461518407,
                    0.013086601160466671
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.806495910670285,
                  "detail_logit_rms": 1.1471655890127328,
                  "detail_rms": 0.9991783075806571,
                  "detail_weight": 1.2313137021742,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.153570751054621,
                    1.403674379867013,
                    13.822482077931125,
                    1.819137224325348
                  ],
                  "head_grad_cos": [
                    0.2547218664900373,
                    0.19959219181581458,
                    0.21272752988813365
                  ],
                  "loss_by_route": [
                    0.606715977191925,
                    0.6154388189315796,
                    0.6724210977554321,
                    0.6087938547134399
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.015391391803859733,
                    0.014575784386209989,
                    0.01427788520231843,
                    0.01329611917026341
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.447692157546436,
                  "detail_logit_rms": 1.3117003716245736,
                  "detail_rms": 0.9990731870804227,
                  "detail_weight": 1.385697272741905,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    15.173459711339417,
                    1.1467194939209187,
                    15.133461254333374,
                    1.2166744907463183
                  ],
                  "head_grad_cos": [
                    0.389661224321166,
                    0.12540065502553904,
                    0.39130736119840337
                  ],
                  "loss_by_route": [
                    0.6278705596923828,
                    0.6001962423324585,
                    0.567630410194397,
                    0.6424636244773865
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.01399630619562231,
                    0.01387143469764851,
                    0.015263733919709921,
                    0.013940548480604775
                  ]
                }
              ],
              "fit-S-BNCI2014001-seed12-outer2": [
                {
                  "affine_l2": [],
                  "detail_grad": 12.39445543344601,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.999494222840544,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.70505226993891,
                    2.104057433822689,
                    7.231838929794137,
                    3.4455428357857967
                  ],
                  "head_grad_cos": [
                    0.5172704631401764,
                    0.5130620948432804,
                    0.49162409850751565
                  ],
                  "loss_by_route": [
                    1.379352331161499,
                    1.406794548034668,
                    1.3697320222854614,
                    1.4027583599090576
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01052191760390997,
                    0.010059926891699433,
                    0.009586428524926305,
                    0.010108191287145019
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.638625069636772,
                  "detail_logit_rms": 0.5936572597415684,
                  "detail_rms": 0.9996060079020944,
                  "detail_weight": 0.5986622887625015,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    11.29896566939374,
                    2.614763600535801,
                    13.550673358553853,
                    2.5188860399820245
                  ],
                  "head_grad_cos": [
                    0.48513119841123886,
                    0.49138782133259434,
                    0.470124628658281
                  ],
                  "loss_by_route": [
                    0.9784976243972778,
                    1.0380738973617554,
                    1.0467891693115234,
                    0.9619311690330505
                  ],
                  "reconstructed_loss_error": 9.5367431640625e-07,
                  "route_common_abs": [
                    0.01200336660258472,
                    0.012665850576013327,
                    0.011743820738047361,
                    0.013452831655740738
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.408086750697998,
                  "detail_logit_rms": 1.0983236616205538,
                  "detail_rms": 0.999212468989046,
                  "detail_weight": 1.2008994258572556,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.221609543725696,
                    1.6786708700322235,
                    12.341769141440109,
                    1.2236809234208403
                  ],
                  "head_grad_cos": [
                    0.3217264998430497,
                    0.389490421089942,
                    0.3037885984757983
                  ],
                  "loss_by_route": [
                    0.7111769914627075,
                    0.6245630383491516,
                    0.6969800591468811,
                    0.7479990124702454
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.01420840178616345,
                    0.014151648327242583,
                    0.013710958417505026,
                    0.013483168828315684
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 5.583840624813828,
                  "detail_logit_rms": 1.2833983636743507,
                  "detail_rms": 0.9991226475990971,
                  "detail_weight": 1.3691603633796845,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    13.316241715522233,
                    0.9312975600934916,
                    6.905619566659004,
                    0.8438737540196561
                  ],
                  "head_grad_cos": [
                    0.40378660991501203,
                    0.2228836294673008,
                    0.16825594121625548
                  ],
                  "loss_by_route": [
                    0.6036665439605713,
                    0.44165855646133423,
                    0.5079143047332764,
                    0.5538196563720703
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.013733420986682177,
                    0.012244135257788002,
                    0.013824114124872722,
                    0.014372153673321009
                  ]
                }
              ],
              "fit-S-BNCI2014001-seed12-outer3": [
                {
                  "affine_l2": [],
                  "detail_grad": 12.01108415716095,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.999489020886205,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.804970021575382,
                    2.0270209529476,
                    7.074957988854339,
                    3.4769674751442254
                  ],
                  "head_grad_cos": [
                    0.5141054810137771,
                    0.5195657625460336,
                    0.4936303463218714
                  ],
                  "loss_by_route": [
                    1.3867920637130737,
                    1.4051915407180786,
                    1.3681490421295166,
                    1.3971529006958008
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.010508384555578232,
                    0.01003858563490212,
                    0.009550581220537424,
                    0.01007842575199902
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 9.109823808654985,
                  "detail_logit_rms": 0.6368597301574216,
                  "detail_rms": 0.9995476499143112,
                  "detail_weight": 0.6225618944720176,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.484522816523683,
                    2.6685297734135096,
                    16.437548725246785,
                    2.795828193977102
                  ],
                  "head_grad_cos": [
                    0.5144791834505172,
                    0.5386071712760898,
                    0.5410598188052271
                  ],
                  "loss_by_route": [
                    1.0504380464553833,
                    1.0656558275222778,
                    1.0963069200515747,
                    1.0313570499420166
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.013064364611636847,
                    0.013806288450723514,
                    0.012817335897125304,
                    0.012179013720015064
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.849173779334455,
                  "detail_logit_rms": 1.1185534953639098,
                  "detail_rms": 0.999255878808274,
                  "detail_weight": 1.2218415203915254,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    12.353173618160499,
                    1.9474212437243625,
                    11.580447516794992,
                    1.3251943183485084
                  ],
                  "head_grad_cos": [
                    0.48202832944128315,
                    0.16530560133973282,
                    0.23123540212515192
                  ],
                  "loss_by_route": [
                    0.6887919902801514,
                    0.603574275970459,
                    0.6008603572845459,
                    0.6019206643104553
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.015197111679299269,
                    0.015209261329246703,
                    0.013299737882334739,
                    0.012440729653462768
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 4.9855273406044365,
                  "detail_logit_rms": 1.3489526051954928,
                  "detail_rms": 0.9991902589015149,
                  "detail_weight": 1.3752187639313451,
                  "epoch": 100,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    10.728743106159628,
                    0.9541770396852914,
                    9.122917647524773,
                    0.5706070513763437
                  ],
                  "head_grad_cos": [
                    0.33153560166828033,
                    0.2751688303835178,
                    0.3809452772439014
                  ],
                  "loss_by_route": [
                    0.4525836706161499,
                    0.4200739562511444,
                    0.4636232256889343,
                    0.41640445590019226
                  ],
                  "reconstructed_loss_error": 2.384185791015625e-07,
                  "route_common_abs": [
                    0.014098822546657175,
                    0.01534913189971121,
                    0.013364121317863464,
                    0.014879904716508463
                  ]
                }
              ],
              "fit-S-BNCI2014001-seed12-outer4": [
                {
                  "affine_l2": [],
                  "detail_grad": 11.98363578628222,
                  "detail_logit_rms": 0.0,
                  "detail_rms": 0.9994791367850016,
                  "detail_weight": 0.0,
                  "epoch": 1,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    5.9132522066589495,
                    1.9794158903402421,
                    7.314956905527376,
                    3.5341190476207904
                  ],
                  "head_grad_cos": [
                    0.5143181545770179,
                    0.5222949866795024,
                    0.5021546708330396
                  ],
                  "loss_by_route": [
                    1.3888272047042847,
                    1.4048595428466797,
                    1.369315505027771,
                    1.399261474609375
                  ],
                  "reconstructed_loss_error": 0.0,
                  "route_common_abs": [
                    0.010521725751459599,
                    0.010043218033388257,
                    0.009564678184688091,
                    0.010080079082399607
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 8.6505362103791,
                  "detail_logit_rms": 0.6275495722911582,
                  "detail_rms": 0.9995364376984311,
                  "detail_weight": 0.603598746637108,
                  "epoch": 5,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    9.437938774864852,
                    2.7916526447347216,
                    15.149733075771703,
                    2.4986859617434165
                  ],
                  "head_grad_cos": [
                    0.5577930130400364,
                    0.5516331440815175,
                    0.5388533001830337
                  ],
                  "loss_by_route": [
                    0.9898970723152161,
                    1.010499358177185,
                    1.0063517093658447,
                    0.979817271232605
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.013707466248888522,
                    0.012295775581151247,
                    0.012239136383868754,
                    0.012892418541014194
                  ]
                },
                {
                  "affine_l2": [],
                  "detail_grad": 6.7827456763112535,
                  "detail_logit_rms": 1.0079168336084936,
                  "detail_rms": 0.9992001835003678,
                  "detail_weight": 1.1999388908408934,
                  "epoch": 50,
                  "feature_rel_l2": [
                    0.0,
                    0.0,
                    0.0
                  ],
                  "group_within_grad_l2": [
                    14.874152939982995,
                    1.9285376650633133,
                    11.755019448378238,
                    0.9741043801120682
                  ],
                  "head_grad_cos": [
                    0.4023853156215852,
                    0.518264706065214,
                    0.2211640460547168
                  ],
                  "loss_by_route": [
                    0.7086585164070129,
                    0.5773802995681763,
                    0.6468611359596252,
                    0.637725293636322
                  ],
                  "reconstructed_loss_error": 4.76837158203125e-07,
                  "route_common_abs": [
                    0.01559530102
```
