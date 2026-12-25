# State 阅读分段 42

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`db2dfa1378078f9dcf39c50493f137fc6647613552c933a5163cde6a3645ff96`。UTF-8 字节范围：[20500000, 21000000) / 31639365。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
333333334,
                      "cross_errors_saved": -126,
                      "feet_tongue_direct": 81.25,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_pred_pct": 38.541666666666664,
                      "hand_to_other": 96,
                      "left_hits": 77,
                      "nll_group": 0.4487806984565715,
                      "nll_within": 0.3291758238053488,
                      "other_to_hand": 30,
                      "right_hits": 105,
                      "true_hand_direct": 90.625,
                      "within_auc": 94.76273148148148,
                      "within_blocked": 99,
                      "within_correct": 495,
                      "within_errors_saved": -54
                    },
                    "macro_f1_pct": 68.66006177352007,
                    "minimum_count_errors": 86,
                    "nll": 0.7779565222619202,
                    "pairwise_auc": {
                      "0-1": 0.9754533179012346,
                      "0-2": 0.923852237654321,
                      "0-3": 0.9751157407407407,
                      "1-2": 0.9377893518518519,
                      "1-3": 0.9617091049382716,
                      "2-3": 0.9198013117283951
                    },
                    "recall_pct": {
                      "0": 53.47222222222222,
                      "1": 72.91666666666667,
                      "2": 59.72222222222222,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.4051937539381245,
                    "confusion": [
                      [
                        96,
                        7,
                        15,
                        26
                      ],
                      [
                        1,
                        115,
                        7,
                        21
                      ],
                      [
                        7,
                        31,
                        71,
                        35
                      ],
                      [
                        0,
                        8,
                        9,
                        127
                      ]
                    ],
                    "correct": 409,
                    "counts": [
                      104,
                      161,
                      102,
                      209
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.9930555555555554,
                      "cross_errors_saved": -115,
                      "feet_tongue_direct": 80.90277777777777,
                      "group_accuracy": 80.03472222222223,
                      "group_errors": 115,
                      "hand_pred_pct": 46.00694444444444,
                      "hand_to_other": 69,
                      "left_hits": 96,
                      "nll_group": 0.42515159864935304,
                      "nll_within": 0.3360940491569082,
                      "other_to_hand": 46,
                      "right_hits": 115,
                      "true_hand_direct": 90.625,
                      "within_auc": 95.07378472222223,
                      "within_blocked": 85,
                      "within_correct": 494,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 70.62686059025475,
                    "minimum_count_errors": 82,
                    "nll": 0.7612456478062614,
                    "pairwise_auc": {
                      "0-1": 0.9755497685185185,
                      "0-2": 0.9306037808641975,
                      "0-3": 0.9767071759259259,
                      "1-2": 0.9310378086419753,
                      "1-3": 0.9626736111111112,
                      "2-3": 0.9259259259259259
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 79.86111111111111,
                      "2": 49.30555555555556,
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
                    "brier": 0.413070750095662,
                    "confusion": [
                      [
                        87,
                        5,
                        16,
                        36
                      ],
                      [
                        4,
                        108,
                        8,
                        24
                      ],
                      [
                        11,
                        26,
                        74,
                        33
                      ],
                      [
                        1,
                        7,
                        9,
                        127
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      103,
                      146,
                      107,
                      220
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.770833333333333,
                      "cross_errors_saved": -129,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 77.60416666666667,
                      "group_errors": 129,
                      "hand_pred_pct": 43.229166666666664,
                      "hand_to_other": 84,
                      "left_hits": 87,
                      "nll_group": 0.4428279110368564,
                      "nll_within": 0.3289375663926828,
                      "other_to_hand": 45,
                      "right_hits": 108,
                      "true_hand_direct": 92.01388888888889,
                      "within_auc": 95.09307484567901,
                      "within_blocked": 106,
                      "within_correct": 502,
                      "within_errors_saved": -51
                    },
                    "macro_f1_pct": 68.41811648918971,
                    "minimum_count_errors": 78,
                    "nll": 0.7717654774295393,
                    "pairwise_auc": {
                      "0-1": 0.9755015432098766,
                      "0-2": 0.9201871141975309,
                      "0-3": 0.9724151234567902,
                      "1-2": 0.9390914351851852,
                      "1-3": 0.9620466820987654,
                      "2-3": 0.9263599537037037
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 75.0,
                      "2": 51.388888888888886,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.37057968831769156,
                    "confusion": [
                      [
                        107,
                        6,
                        10,
                        21
                      ],
                      [
                        1,
                        114,
                        4,
                        25
                      ],
                      [
                        5,
                        32,
                        78,
                        29
                      ],
                      [
                        1,
                        5,
                        5,
                        133
                      ]
                    ],
                    "correct": 432,
                    "counts": [
                      114,
                      157,
                      97,
                      208
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.951388888888889,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 84.72222222222223,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_pred_pct": 47.048611111111114,
                      "hand_to_other": 60,
                      "left_hits": 107,
                      "nll_group": 0.41192672146600373,
                      "nll_within": 0.2786945370723426,
                      "other_to_hand": 43,
                      "right_hits": 114,
                      "true_hand_direct": 93.75,
                      "within_auc": 96.80266203703704,
                      "within_blocked": 82,
                      "within_correct": 514,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 74.74792925359243,
                    "minimum_count_errors": 77,
                    "nll": 0.6906212585383463,
                    "pairwise_auc": {
                      "0-1": 0.9847125771604939,
                      "0-2": 0.9405381944444444,
                      "0-3": 0.9782986111111112,
                      "1-2": 0.9416473765432098,
                      "1-3": 0.9709201388888888,
                      "2-3": 0.9513406635802469
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 79.16666666666667,
                      "2": 54.166666666666664,
                      "3": 92.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.40855211506136335,
                    "confusion": [
                      [
                        79,
                        10,
                        19,
                        36
                      ],
                      [
                        1,
                        111,
                        6,
                        26
                      ],
                      [
                        4,
                        28,
                        79,
                        33
                      ],
                      [
                        0,
                        4,
                        7,
                        133
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      84,
                      153,
                      111,
                      228
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.854166666666666,
                      "cross_errors_saved": -123,
                      "feet_tongue_direct": 83.68055555555556,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_pred_pct": 41.145833333333336,
                      "hand_to_other": 87,
                      "left_hits": 79,
                      "nll_group": 0.4475664586316673,
                      "nll_within": 0.31430093349419086,
                      "other_to_hand": 36,
                      "right_hits": 111,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 96.05999228395062,
                      "within_blocked": 96,
                      "within_correct": 498,
                      "within_errors_saved": -51
                    },
                    "macro_f1_pct": 69.37797025483034,
                    "minimum_count_errors": 93,
                    "nll": 0.7618673921258581,
                    "pairwise_auc": {
                      "0-1": 0.9756944444444444,
                      "0-2": 0.9327739197530864,
                      "0-3": 0.9749228395061729,
                      "1-2": 0.9403935185185185,
                      "1-3": 0.9639756944444444,
                      "2-3": 0.9455054012345679
                    },
                    "recall_pct": {
                      "0": 54.861111111111114,
                      "1": 77.08333333333333,
                      "2": 54.861111111111114,
                      "3": 92.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed8-outer8": {
                  "C": {
                    "brier": 0.5096673390896129,
                    "confusion": [
                      [
                        88,
                        46,
                        8,
                        2
                      ],
                      [
                        2,
                        85,
                        36,
                        21
                      ],
                      [
                        8,
                        22,
                        90,
                        24
                      ],
                      [
                        3,
                        3,
                        16,
                        122
                      ]
                    ],
                    "correct": 385,
                    "counts": [
                      101,
                      156,
                      150,
                      169
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.381944444444445,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_pred_pct": 44.61805555555556,
                      "hand_to_other": 67,
                      "left_hits": 88,
                      "nll_group": 0.6310606612542338,
                      "nll_within": 0.5452126511913905,
                      "other_to_hand": 36,
                      "right_hits": 85,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 90.2174961419753,
                      "within_blocked": 73,
                      "within_correct": 458,
                      "within_errors_saved": -88
                    },
                    "macro_f1_pct": 66.92079068048945,
                    "minimum_count_errors": 43,
                    "nll": 1.1762733124456244,
                    "pairwise_auc": {
                      "0-1": 0.8960744598765432,
                      "0-2": 0.9618055555555556,
                      "0-3": 0.9946952160493827,
                      "1-2": 0.8194444444444444,
                      "1-3": 0.9435763888888888,
                      "2-3": 0.9082754629629629
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 59.02777777777778,
                      "2": 62.5,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.5254993957984961,
                    "confusion": [
                      [
                        96,
                        39,
                        8,
                        1
                      ],
                      [
                        2,
                        80,
                        45,
                        17
                      ],
                      [
                        10,
                        19,
                        89,
                        26
                      ],
                      [
                        3,
                        2,
                        20,
                        119
                      ]
                    ],
                    "correct": 384,
                    "counts": [
                      111,
                      140,
                      162,
                      163
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.423611111111111,
                      "cross_errors_saved": -105,
                      "feet_tongue_direct": 80.20833333333333,
                      "group_accuracy": 81.77083333333333,
                      "group_errors": 105,
                      "hand_pred_pct": 43.576388888888886,
                      "hand_to_other": 71,
                      "left_hits": 96,
                      "nll_group": 0.6544677859213676,
                      "nll_within": 0.5693206878865701,
                      "other_to_hand": 34,
                      "right_hits": 80,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 88.81172839506173,
                      "within_blocked": 73,
                      "within_correct": 457,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 66.83162760600563,
                    "minimum_count_errors": 37,
                    "nll": 1.2237884738079376,
                    "pairwise_auc": {
                      "0-1": 0.8989679783950617,
                      "0-2": 0.9636863425925926,
                      "0-3": 0.9948398919753086,
                      "1-2": 0.8050733024691358,
                      "1-3": 0.9468074845679012,
                      "2-3": 0.8772665895061729
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 55.55555555555556,
                      "2": 61.80555555555556,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5130459960091689,
                    "confusion": [
                      [
                        81,
                        54,
                        7,
                        2
                      ],
                      [
                        2,
                        92,
                        32,
                        18
                      ],
                      [
                        8,
                        25,
                        89,
                        22
                      ],
                      [
                        3,
                        4,
                        20,
                        117
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      94,
                      175,
                      148,
                      159
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.298611111111111,
                      "cross_errors_saved": -99,
                      "feet_tongue_direct": 81.94444444444444,
                      "group_accuracy": 82.8125,
                      "group_errors": 99,
                      "hand_pred_pct": 46.701388888888886,
                      "hand_to_other": 59,
                      "left_hits": 81,
                      "nll_group": 0.5738456094395574,
                      "nll_within": 0.5598842949867184,
                      "other_to_hand": 40,
                      "right_hits": 92,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 90.75520833333333,
                      "within_blocked": 75,
                      "within_correct": 454,
                      "within_errors_saved": -98
                    },
                    "macro_f1_pct": 65.98352613908041,
                    "minimum_count_errors": 50,
                    "nll": 1.1337299044262759,
                    "pairwise_auc": {
                      "0-1": 0.912085262345679,
                      "0-2": 0.9645061728395061,
                      "0-3": 0.9958043981481481,
                      "1-2": 0.8229166666666666,
                      "1-3": 0.9427083333333334,
                      "2-3": 0.9030189043209876
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 63.888888888888886,
                      "2": 61.80555555555556,
                      "3": 81.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.4670402848946906,
                    "confusion": [
                      [
                        96,
                        41,
                        6,
                        1
                      ],
                      [
                        3,
                        87,
                        43,
                        11
                      ],
                      [
                        9,
                        24,
                        95,
                        16
                      ],
                      [
                        7,
                        3,
                        16,
                        118
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      115,
                      155,
                      160,
                      146
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.125,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 87.5,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_pred_pct": 46.875,
                      "hand_to_other": 61,
                      "left_hits": 96,
                      "nll_group": 0.5252781959311784,
                      "nll_within": 0.46614604517290015,
                      "other_to_hand": 43,
                      "right_hits": 87,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 92.01147762345678,
                      "within_blocked": 88,
                      "within_correct": 484,
                      "within_errors_saved": -76
                    },
                    "macro_f1_pct": 69.05114110230302,
                    "minimum_count_errors": 29,
                    "nll": 0.9914242411040785,
                    "pairwise_auc": {
                      "0-1": 0.9165702160493827,
                      "0-2": 0.9679783950617284,
                      "0-3": 0.9954668209876543,
                      "1-2": 0.843701774691358,
                      "1-3": 0.9512924382716049,
                      "2-3": 0.9236593364197531
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 60.416666666666664,
                      "2": 65.97222222222223,
                      "3": 81.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.5123450632835487,
                    "confusion": [
                      [
                        88,
                        50,
                        5,
                        1
                      ],
                      [
                        2,
                        90,
                        35,
                        17
                      ],
                      [
                        9,
                        26,
                        86,
                        23
                      ],
                      [
                        6,
                        4,
                        18,
                        116
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      105,
                      170,
                      144,
                      157
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 83.33333333333333,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_pred_pct": 47.74305555555556,
                      "hand_to_other": 58,
                      "left_hits": 88,
                      "nll_group": 0.5417648510008584,
                      "nll_within": 0.5620031474162913,
                      "other_to_hand": 45,
                      "right_hits": 90,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 90.8154899691358,
                      "within_blocked": 84,
                      "within_correct": 464,
                      "within_errors_saved": -93
                    },
                    "macro_f1_pct": 66.20155146759528,
                    "minimum_count_errors": 39,
                    "nll": 1.1037679984171498,
                    "pairwise_auc": {
                      "0-1": 0.9122781635802469,
                      "0-2": 0.9656635802469136,
                      "0-3": 0.9968171296296297,
                      "1-2": 0.8443769290123457,
                      "1-3": 0.9493152006172839,
                      "2-3": 0.9040316358024691
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 62.5,
                      "2": 59.72222222222222,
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
                "seed9-outer0": {
                  "C": {
                    "brier": 0.5065987183033503,
                    "confusion": [
                      [
                        91,
                        14,
                        28,
                        11
                      ],
                      [
                        45,
                        82,
                        11,
                        6
                      ],
                      [
                        5,
                        8,
                        106,
                        25
                      ],
                      [
                        7,
                        2,
                        47,
                        88
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      148,
                      106,
                      192,
                      130
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.902777777777778,
                      "cross_errors_saved": -78,
                      "feet_tongue_direct": 72.56944444444444,
                      "group_accuracy": 86.45833333333333,
                      "group_errors": 78,
                      "hand_pred_pct": 44.09722222222222,
                      "hand_to_other": 56,
                      "left_hits": 91,
                      "nll_group": 0.3387457852949837,
                      "nll_within": 0.5697179407857758,
                      "other_to_hand": 22,
                      "right_hits": 82,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 80.64477237654322,
                      "within_blocked": 56,
                      "within_correct": 423,
                      "within_errors_saved": -131
                    },
                    "macro_f1_pct": 63.81439546521539,
                    "minimum_count_errors": 52,
                    "nll": 0.9084637260807595,
                    "pairwise_auc": {
                      "0-1": 0.826195987654321,
                      "0-2": 0.9475308641975309,
                      "0-3": 0.9378858024691358,
                      "1-2": 0.9505690586419753,
                      "1-3": 0.9737654320987654,
                      "2-3": 0.7866994598765432
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 56.94444444444444,
                      "2": 73.61111111111111,
                      "3": 61.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.567469438319938,
                    "confusion": [
                      [
                        83,
                        10,
                        46,
                        5
                      ],
                      [
                        54,
                        57,
                        28,
                        5
                      ],
                      [
                        4,
                        3,
                        117,
                        20
                      ],
                      [
                        5,
                        1,
                        73,
                        65
                      ]
                    ],
                    "correct": 322,
                    "counts": [
                      146,
                      71,
                      264,
                      95
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.32638888888889,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 66.31944444444444,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_pred_pct": 37.673611111111114,
                      "hand_to_other": 84,
                      "left_hits": 83,
                      "nll_group": 0.3609067572275953,
                      "nll_within": 0.634762236379332,
                      "other_to_hand": 13,
                      "right_hits": 57,
                      "true_hand_direct": 68.40277777777777,
                      "within_auc": 79.43190586419753,
                      "within_blocked": 66,
                      "within_correct": 388,
                      "within_errors_saved": -157
                    },
                    "macro_f1_pct": 55.50272043502487,
                    "minimum_count_errors": 122,
                    "nll": 0.9956689936069273,
                    "pairwise_auc": {
                      "0-1": 0.8098476080246914,
                      "0-2": 0.9452160493827161,
                      "0-3": 0.9409722222222222,
                      "1-2": 0.9582851080246914,
                      "1-3": 0.9748263888888888,
                      "2-3": 0.7787905092592593
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 39.583333333333336,
                      "2": 81.25,
                      "3": 45.138888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5448501103595892,
                    "confusion": [
                      [
                        91,
                        5,
                        40,
                        8
                      ],
                      [
                        56,
                        63,
                        21,
                        4
                      ],
                      [
                        4,
                        2,
                        114,
                        24
                      ],
                      [
                        6,
                        1,
                        69,
                        68
                      ]
                    ],
                    "correct": 336,
                    "counts": [
                      157,
                      71,
                      244,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.416666666666666,
                      "cross_errors_saved": -86,
                      "feet_tongue_direct": 66.66666666666667,
                      "group_accuracy": 85.06944444444444,
                      "group_errors": 86,
                      "hand_pred_pct": 39.583333333333336,
                      "hand_to_other": 73,
                      "left_hits": 91,
                      "nll_group": 0.3439968187429817,
                      "nll_within": 0.6147190823436346,
                      "other_to_hand": 13,
                      "right_hits": 63,
                      "true_hand_direct": 70.48611111111111,
                      "within_auc": 80.50250771604938,
                      "within_blocked": 59,
                      "within_correct": 395,
                      "within_errors_saved": -154
                    },
                    "macro_f1_pct": 58.16784092930449,
                    "minimum_count_errors": 113,
                    "nll": 0.9587159010866162,
                    "pairwise_auc": {
                      "0-1": 0.8247010030864198,
                      "0-2": 0.9536072530864198,
                      "0-3": 0.9392843364197531,
                      "1-2": 0.9656153549382716,
                      "1-3": 0.9760320216049383,
                      "2-3": 0.7853491512345679
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 43.75,
                      "2": 79.16666666666667,
                      "3": 47.22222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.4634094025338824,
                    "confusion": [
                      [
                        106,
                        25,
                        12,
                        1
                      ],
                      [
                        28,
                        111,
                        5,
                        0
                      ],
                      [
                        11,
                        13,
                        97,
                        23
                      ],
                      [
                        14,
                        3,
                        51,
                        76
                      ]
                    ],
                    "correct": 390,
                    "counts": [
                      159,
                      152,
                      165,
                      100
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.9930555555555554,
                      "cross_errors_saved": -59,
                      "feet_tongue_direct": 71.18055555555556,
                      "group_accuracy": 89.75694444444444,
                      "group_errors": 59,
                      "hand_pred_pct": 53.99305555555556,
                      "hand_to_other": 18,
                      "left_hits": 106,
                      "nll_group": 0.3250092509463878,
                      "nll_within": 0.5380873723768177,
                      "other_to_hand": 41,
                      "right_hits": 111,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 83.95061728395062,
                      "within_blocked": 46,
                      "within_correct": 436,
                      "within_errors_saved": -127
                    },
                    "macro_f1_pct": 67.51131254697967,
                    "minimum_count_errors": 44,
                    "nll": 0.8630966233232056,
                    "pairwise_auc": {
                      "0-1": 0.8915412808641975,
                      "0-2": 0.9600694444444444,
                      "0-3": 0.9477719907407407,
                      "1-2": 0.9605999228395061,
                      "1-3": 0.9710648148148148,
                      "2-3": 0.7874710648148148
                    },
                    "recall_pct": {
                      "0": 73.61111111111111,
                      "1": 77.08333333333333,
                      "2": 67.36111111111111,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.4997030504641362,
                    "confusion": [
                      [
                        90,
                        17,
                        32,
                        5
                      ],
                      [
                        39,
                        88,
                        12,
                        5
                      ],
                      [
                        5,
                        6,
                        111,
                        22
                      ],
                      [
                        14,
                        2,
                        55,
                        73
                      ]
                    ],
                    "correct": 362,
                    "counts": [
                      148,
                      113,
                      210,
                      105
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "cross_errors_saved": -81,
                      "feet_tongue_direct": 71.18055555555556,
                      "group_accuracy": 85.9375,
                      "group_errors": 81,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 54,
                      "left_hits": 90,
                      "nll_group": 0.3242813670946273,
                      "nll_within": 0.580017729895238,
                      "other_to_hand": 27,
                      "right_hits": 88,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 82.04089506172839,
                      "within_blocked": 61,
                      "within_correct": 423,
                      "within_errors_saved": -133
                    },
                    "macro_f1_pct": 62.8681821120505,
                    "minimum_count_errors": 70,
                    "nll": 0.9042990969898652,
                    "pairwise_auc": {
                      "0-1": 0.8537808641975309,
                      "0-2": 0.9484953703703703,
                      "0-3": 0.9445891203703703,
                      "1-2": 0.960985725308642,
                      "1-3": 0.9689429012345679,
                      "2-3": 0.7870370370370371
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 61.111111111111114,
                      "2": 77.08333333333333,
                      "3": 50.69444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer1": {
                  "C": {
                    "brier": 0.6545510802702361,
                    "confusion": [
                      [
                        32,
                        14,
                        57,
                        41
                      ],
                      [
                        12,
                        50,
                        45,
                        37
                      ],
                      [
                        9,
                        11,
                        93,
                        31
                      ],
                      [
                        9,
                        22,
                        24,
                        89
                      ]
                    ],
                    "correct": 264,
                    "counts": [
                      62,
                      97,
                      219,
                      198
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.395833333333332,
                      "cross_errors_saved": -231,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 59.895833333333336,
                      "group_errors": 231,
                      "hand_pred_pct": 27.604166666666668,
                      "hand_to_other": 180,
                      "left_hits": 32,
                      "nll_group": 0.6920779421853478,
                      "nll_within": 0.5420563929960652,
                      "other_to_hand": 51,
                      "right_hits": 50,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 80.41087962962963,
                      "within_blocked": 158,
                      "within_correct": 422,
                      "within_errors_saved": -81
                    },
                    "macro_f1_pct": 43.96204753646927,
                    "minimum_count_errors": 129,
                    "nll": 1.2341343351814131,
                    "pairwise_auc": {
                      "0-1": 0.7644675925925926,
                      "0-2": 0.7534239969135802,
                      "0-3": 0.7661072530864198,
                      "1-2": 0.8019868827160493,
                      "1-3": 0.7487943672839507,
                      "2-3": 0.84375
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 34.72222222222222,
                      "2": 64.58333333333333,
                      "3": 61.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.6594165688169669,
                    "confusion": [
                      [
                        36,
                        19,
                        42,
                        47
                      ],
                      [
                        9,
                        59,
                        35,
                        41
                      ],
                      [
                        10,
                        18,
                        84,
                        32
                      ],
                      [
                        9,
                        27,
                        19,
                        89
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      64,
                      123,
                      180,
                      209
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.53472222222222,
                      "cross_errors_saved": -229,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 60.24305555555556,
                      "group_errors": 229,
                      "hand_pred_pct": 32.46527777777778,
                      "hand_to_other": 165,
                      "left_hits": 36,
                      "nll_group": 0.6773387613787024,
                      "nll_within": 0.5663275465941828,
                      "other_to_hand": 64,
                      "right_hits": 59,
                      "true_hand_direct": 70.13888888888889,
                      "within_auc": 78.60001929012346,
                      "within_blocked": 150,
                      "within_correct": 418,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 45.27173055000346,
                    "minimum_count_errors": 101,
                    "nll": 1.243666307972885,
                    "pairwise_auc": {
                      "0-1": 0.7424768518518519,
                      "0-2": 0.7537615740740741,
                      "0-3": 0.7707368827160493,
                      "1-2": 0.7769579475308642,
                      "1-3": 0.7362075617283951,
                      "2-3": 0.8295235339506173
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 40.97222222222222,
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
                  "M4": {
                    "brier": 0.6548015137446063,
                    "confusion": [
                      [
                        32,
                        21,
                        51,
                        40
                      ],
                      [
                        10,
                        55,
                        35,
                        44
                      ],
                      [
                        7,
                        11,
                        90,
                        36
                      ],
                      [
                        8,
                        26,
                        19,
                        91
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      57,
                      113,
                      195,
                      211
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 20.48611111111111,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 75.34722222222223,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_pred_pct": 29.51388888888889,
                      "hand_to_other": 170,
                      "left_hits": 32,
                      "nll_group": 0.6809229446626985,
                      "nll_within": 0.5552874182335278,
                      "other_to_hand": 52,
                      "right_hits": 55,
                      "true_hand_direct": 70.13888888888889,
                      "within_auc": 79.78877314814815,
                      "within_blocked": 151,
                      "within_correct": 419,
                      "within_errors_saved": -86
                    },
                    "macro_f1_pct": 44.75182580167004,
                    "minimum_count_errors": 118,
                    "nll": 1.2362103628962262,
                    "pairwise_auc": {
                      "0-1": 0.7567997685185185,
                      "0-2": 0.7565586419753086,
                      "0-3": 0.7573302469135802,
                      "1-2": 0.8055073302469136,
                      "1-3": 0.7522183641975309,
                      "2-3": 0.8389756944444444
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 38.19444444444444,
                      "2": 62.5,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6983836896974626,
                    "confusion": [
                      [
                        26,
                        11,
                        66,
                        41
                      ],
                      [
                        3,
                        41,
                        54,
                        46
                      ],
                      [
                        5,
                        10,
                        101,
                        28
                      ],
                      [
                        16,
                        18,
                        28,
                        82
                      ]
                    ],
                    "correct": 250,
                    "counts": [
                      50,
                      80,
                      249,
                      197
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 27.430555555555557,
                      "cross_errors_saved": -256,
                      "feet_tongue_direct": 73.95833333333333,
                      "group_accuracy": 55.55555555555556,
                      "group_errors": 256,
                      "hand_pred_pct": 22.569444444444443,
                      "hand_to_other": 207,
                      "left_hits": 26,
                      "nll_group": 0.7422085549311517,
                      "nll_within": 0.5686614486075325,
                      "other_to_hand": 49,
                      "right_hits": 41,
                      "true_hand_direct": 64.23611111111111,
                      "within_auc": 78.10088734567901,
                      "within_blocked": 148,
                      "within_correct": 398,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 40.726149826214844,
                    "minimum_count_errors": 158,
                    "nll": 1.3108700035386844,
                    "pairwise_auc": {
                      "0-1": 0.7374614197530864,
                      "0-2": 0.7074170524691358,
                      "0-3": 0.6326678240740741,
                      "1-2": 0.7682773919753086,
                      "1-3": 0.6996527777777778,
                      "2-3": 0.8245563271604939
                    },
                    "recall_pct": {
                      "0": 18.055555555555557,
                      "1": 28.47222222222222,
                      "2": 70.13888888888889,
                      "3": 56.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.6602710307943452,
                    "confusion": [
                      [
                        30,
                        13,
                        54,
                        47
                      ],
                      [
                        12,
                        43,
                        39,
                        50
                      ],
                      [
                        4,
                        9,
                        101,
                        30
                      ],
                      [
                        11,
                        17,
                        22,
                        94
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      57,
                      82,
                      216,
                      221
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.868055555555557,
                      "cross_errors_saved": -231,
                      "feet_tongue_direct": 76.04166666666667,
                      "group_accuracy": 59.895833333333336,
                      "group_errors": 231,
                      "hand_pred_pct": 24.131944444444443,
                      "hand_to_other": 190,
                      "left_hits": 30,
                      "nll_group": 0.6974386068504186,
                      "nll_within": 0.5311479263611439,
                      "other_to_hand": 41,
                      "right_hits": 43,
                      "true_hand_direct": 70.83333333333333,
                      "within_auc": 81.41155478395062,
                      "within_blocked": 155,
                      "within_correct": 423,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 43.880451009992264,
                    "minimum_count_errors": 149,
                    "nll": 1.2285865332115629,
                    "pairwise_auc": {
                      "0-1": 0.7824074074074074,
                      "0-2": 0.7627314814814815,
                      "0-3": 0.7437789351851852,
                      "1-2": 0.7995756172839507,
                      "1-3": 0.7455150462962963,
                      "2-3": 0.8458236882716049
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 29.86111111111111,
                      "2": 70.13888888888889,
                      "3": 65.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer2": {
                  "C": {
                    "brier": 0.335885088478634,
                    "confusion": [
                      [
                        131,
                        3,
                        2,
                        8
                      ],
                      [
                        44,
                        83,
                        13,
                        4
                      ],
                      [
                        15,
                        3,
                        120,
                        6
                      ],
                      [
                        12,
                        7,
                        13,
                        112
                      ]
                    ],
                    "correct": 446,
                    "counts": [
                      202,
                      96,
                      148,
                      130
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "cross_errors_saved": -64,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 88.88888888888889,
                      "group_errors": 64,
                      "hand_pred_pct": 51.736111111111114,
                      "hand_to_other": 27,
                      "left_hits": 131,
                      "nll_group": 0.32284920871986816,
                      "nll_within": 0.31656618050346275,
                      "other_to_hand": 37,
                      "right_hits": 83,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 95.44270833333333,
                      "within_blocked": 50,
                      "within_correct": 496,
                      "within_errors_saved": -66
                    },
                    "macro_f1_pct": 77.20820391467596,
                    "minimum_count_errors": 62,
                    "nll": 0.639415389223331,
                    "pairwise_auc": {
                      "0-1": 0.9363908179012346,
                      "0-2": 0.9741512345679012,
                      "0-3": 0.9708719135802469,
                      "1-2": 0.9733796296296297,
                      "1-3": 0.9745370370370371,
                      "2-3": 0.9724633487654321
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 57.638888888888886,
                      "2": 83.33333333333333,
                      "3": 77.77777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.3507240545766599,
                    "confusion": [
                      [
                        131,
                        2,
                        6,
                        5
                      ],
                      [
                        53,
                        68,
                        15,
                        8
                      ],
                      [
                        14,
                        3,
                        119,
                        8
                      ],
                      [
                        11,
                        4,
                        10,
                        119
                      ]
                    ],
                    "correct": 437,
                    "counts": [
                      209,
                      77,
                      150,
                      140
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -66,
                      "feet_tongue_direct": 91.66666666666667,
                      "group_accuracy": 88.54166666666667,
                      "group_errors": 66,
                      "hand_pred_pct": 49.65277777777778,
                      "hand_to_other": 34,
                      "left_hits": 131,
                      "nll_group": 0.3251966778878018,
                      "nll_within": 0.33750967653524416,
                      "other_to_hand": 32,
                      "right_hits": 68,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 95.64766589506173,
                      "within_blocked": 51,
                      "within_correct": 488,
                      "within_errors_saved": -73
                    },
                    "macro_f1_pct": 75.12865564126386,
                    "minimum_count_errors": 71,
                    "nll": 0.662706354423046,
                    "pairwise_auc": {
                      "0-1": 0.9386574074074074,
                      "0-2": 0.98046875,
                      "0-3": 0.9778645833333334,
                      "1-2": 0.9727527006172839,
                      "1-3": 0.9729938271604939,
                      "2-3": 0.9742959104938271
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 47.22222222222222,
                      "2": 82.63888888888889,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.3305149944624597,
                    "confusion": [
                      [
                        127,
                        7,
                        6,
                        4
                      ],
                      [
                        32,
                        88,
                        20,
                        4
                      ],
                      [
                        16,
                        5,
                        118,
                        5
                      ],
                      [
                        12,
                        8,
                        11,
                        113
                      ]
                    ],
                    "correct": 446,
                    "counts": [
                      187,
                      108,
                      155,
                      126
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "cross_errors_saved": -75,
                      "feet_tongue_direct": 92.70833333333333,
                      "group_accuracy": 86.97916666666667,
                      "group_errors": 75,
                      "hand_pred_pct": 51.21527777777778,
                      "hand_to_other": 34,
                      "left_hits": 127,
                      "nll_group": 0.3304202901885738,
                      "nll_within": 0.29947423180102944,
                      "other_to_hand": 41,
                      "right_hits": 88,
                      "true_hand_direct": 82.29166666666667,
                      "within_auc": 95.42582947530865,
                      "within_blocked": 58,
                      "within_correct": 504,
                      "within_errors_saved": -55
                    },
                    "macro_f1_pct": 77.30297488802678,
                    "minimum_count_errors": 54,
                    "nll": 0.6298945219896032,
                    "pairwise_auc": {
                      "0-1": 0.931616512345679,
                      "0-2": 0.9713541666666666,
                      "0-3": 0.9686053240740741,
                      "1-2": 0.9717881944444444,
                      "1-3": 0.9713541666666666,
                      "2-3": 0.9769000771604939
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 61.111111111111114,
                      "2": 81.94444444444444,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.3161728021951004,
                    "confusion": [
                      [
                        125,
                        6,
                        9,
                        4
                      ],
                      [
                        29,
                        99,
                        12,
                        4
                      ],
                      [
                        10,
                        2,
                        126,
                        6
                      ],
                      [
                        11,
                        6,
                        14,
                        113
                      ]
                    ],
                    "correct": 463,
                    "counts": [
                      175,
                      113,
                      161,
                      127
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.0,
                      "cross_errors_saved": -58,
                      "feet_tongue_direct": 90.625,
                      "group_accuracy": 89.93055555555556,
                      "group_errors": 58,
                      "hand_pred_pct": 50.0,
                      "hand_to_other": 29,
                      "left_hits": 125,
                      "nll_group": 0.3148453002933419,
                      "nll_within": 0.29026076810604057,
                      "other_to_hand": 29,
                      "right_hits": 99,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.80266203703704,
                      "within_blocked": 47,
                      "within_correct": 510,
                      "within_errors_saved": -55
                    },
                    "macro_f1_pct": 80.35762307013619,
                    "minimum_count_errors": 48,
                    "nll": 0.6051060683993824,
                    "pairwise_auc": {
                      "0-1": 0.9642650462962963,
                      "0-2": 0.9819637345679012,
                      "0-3": 0.9788290895061729,
                      "1-2": 0.9877025462962963,
                      "1-3": 0.9760320216049383,
                      "2-3": 0.9717881944444444
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 68.75,
                      "2": 87.5,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.33064354166993937,
                    "confusion": [
                      [
                        133,
                        3,
                        4,
                        4
                      ],
                      [
                        37,
                        85,
                        20,
                        2
                      ],
                      [
                        13,
                        2,
                        125,
                        4
                      ],
                      [
                        15,
                        4,
                        13,
                        112
                      ]
                    ],
                    "correct": 455,
                    "counts": [
                      198,
                      94,
                      162,
                      122
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "cross_errors_saved": -64,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 88.88888888888889,
                      "group_errors": 64,
                      "hand_pred_pct": 50.69444444444444,
                      "hand_to_other": 30,
                      "left_hits": 133,
                      "nll_group": 0.32456949997969836,
                      "nll_within": 0.298676954500528,
                      "other_to_hand": 34,
                      "right_hits": 85,
                      "true_hand_direct": 82.63888888888889,
                      "within_auc": 96.4795524691358,
                      "within_blocked": 48,
                      "within_correct": 503,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 78.77905548184185,
                    "minimum_count_errors": 72,
                    "nll": 0.6232464544802263,
                    "pairwise_auc": {
                      "0-1": 0.9494598765432098,
                      "0-2": 0.976514274691358,
                      "0-3": 0.9748746141975309,
                      "1-2": 0.9845679012345679,
                      "1-3": 0.9789255401234568,
                      "2-3": 0.9801311728395061
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 59.02777777777778,
                      "2": 86.80555555555556,
                      "3": 77.77777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer3": {
                  "C": {
                    "brier": 0.6345606524307243,
                    "confusion": [
                      [
                        62,
                        27,
                        54,
                        1
                      ],
                      [
                        11,
                        87,
                        43,
                        3
                      ],
                      [
                        13,
                        25,
                        100,
                        6
                      ],
                      [
                        10,
                        45,
                        46,
                        43
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      96,
                      184,
                      243,
                      53
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -194,
                      "feet_tongue_direct": 72.22222222222223,
                      "group_accuracy": 66.31944444444444,
                      "group_errors": 194,
                      "hand_pred_pct": 48.611111111111114,
                      "hand_to_other": 101,
                      "left_hits": 62,
                      "nll_group": 0.5963920073271461,
                      "nll_within": 0.5492348563944882,
                      "other_to_hand": 93,
                      "right_hits": 87,
                      "true_hand_direct": 75.0,
                      "within_auc": 83.86381172839506,
                      "within_blocked": 132,
                      "within_correct": 424,
                      "within_errors_saved": -90
                    },
                    "macro_f1_pct": 50.01246401320111,
                    "minimum_count_errors": 139,
                    "nll": 1.1456268637216342,
                    "pairwise_auc": {
                      "0-1": 0.8292824074074074,
                      "0-2": 0.7907021604938271,
                      "0-3": 0.9209104938271605,
                      "1-2": 0.8226755401234568,
                      "1-3": 0.8644868827160493,
                      "2-3": 0.8479938271604939
                    },
                    "recall_pct": {
                      "0": 43.05555555555556,
                      "1": 60.416666666666664,
                      "2": 69.44444444444444,
                      "3": 29.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.6185784064275085,
                    "confusion": [
                      [
                        68,
                        30,
                        46,
                        0
                      ],
                      [
                        18,
                        86,
                        38,
                        2
                      ],
                      [
                        15,
                        24,
                        101,
                        4
                      ],
                      [
                        13,
                        36,
                        52,
                        43
                      ]
                    ],
                    "correct": 298,
                    "counts": [
                      114,
                      176,
                      237,
                      49
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -174,
                      "feet_tongue_direct": 70.83333333333333,
                      "group_accuracy": 69.79166666666667,
                      "group_errors": 174,
                      "hand_pred_pct": 50.34722222222222,
                      "hand_to_other": 86,
                      "left_hits": 68,
                      "nll_group": 0.5682296710431705,
                      "nll_within": 0.5576828785876402,
                      "other_to_hand": 88,
                      "right_hits": 86,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 83.85416666666667,
                      "within_blocked": 123,
                      "within_correct": 421,
                      "within_errors_saved": -104
                    },
                    "macro_f1_pct": 51.01028412255343,
                    "minimum_count_errors": 125,
                    "nll": 1.1259125496308107,
                    "pairwise_auc": {
                      "0-1": 0.8259548611111112,
                      "0-2": 0.8094135802469136,
                      "0-3": 0.9142071759259259,
                      "1-2": 0.8458236882716049,
                      "1-3": 0.8748070987654321,
                      "2-3": 0.8511284722222222
                    },
                    "recall_pct": {
                      "0": 47.22222222222222,
                      "1": 59.72222222222222,
                      "2": 70.13888888888889,
                      "3": 29.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6416696754272356,
                    "confusion": [
                      [
                        51,
                        28,
                        63,
                        2
                      ],
                      [
                        11,
                        77,
                        52,
                        4
                      ],
                      [
                        11,
                        16,
                        109,
                        8
                      ],
                      [
                        8,
                        32,
                        51,
                        53
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      81,
                      153,
                      275,
                      67
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.375,
                      "cross_errors_saved": -188,
                      "feet_tongue_direct": 72.56944444444444,
                      "group_accuracy": 67.36111111111111,
                      "group_errors": 188,
                      "hand_pred_pct": 40.625,
                      "hand_to_other": 121,
                      "left_hits": 51,
                      "nll_group": 0.602358792088708,
                      "nll_within": 0.5426567440154998,
                      "other_to_hand": 67,
                      "right_hits": 77,
                      "true_hand_direct": 73.26388888888889,
                      "within_auc": 84.02054398148148,
                      "within_blocked": 130,
                      "within_correct": 420,
                      "within_errors_saved": -98
                    },
                    "macro_f1_pct": 49.86269790699204,
                    "minimum_count_errors": 140,
                    "nll": 1.145015536104208,
                    "pairwise_auc": {
                      "0-1": 0.8202160493827161,
                      "0-2": 0.7964891975308642,
                      "0-3": 0.9205246913580247,
                      "1-2": 0.8115837191358025,
                      "1-3": 0.8793402777777778,
                      "2-3": 0.8601948302469136
                    },
                    "recall_pct": {
                      "0": 35.416666666666664,
                      "1": 53.47222222222222,
                      "2": 75.69444444444444,
                      "3": 36.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6458334428803495,
                    "confusion": [
                      [
                        30,
                        19,
                        90,
                        5
                      ],
                      [
                        2,
                        72,
                        65,
                        5
                      ],
                      [
                        6,
                        13,
                        110,
                        15
                      ],
                      [
                        2,
                        18,
                        56,
                        68
                      ]
                    ],
                    "correct": 280,
                    "counts": [
                      40,
                      122,
                      321,
                      93
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 21.875,
                      "cross_errors_saved": -204,
                      "feet_tongue_direct": 72.56944444444444,
                      "group_accuracy": 64.58333333333333,
                      "group_errors": 204,
                      "hand_pred_pct": 28.125,
                      "hand_to_other": 165,
                      "left_hits": 30,
                      "nll_group": 0.6283547077302626,
                      "nll_within": 0.5343387487061961,
                      "other_to_hand": 39,
                      "right_hits": 72,
                      "true_hand_direct": 75.0,
                      "within_auc": 84.61853780864197,
                      "within_blocked": 145,
                      "within_correct": 425,
                      "within_errors_saved": -92
                    },
                    "macro_f1_pct": 47.859957049938394,
                    "minimum_count_errors": 177,
                    "nll": 1.1626934564364584,
                    "pairwise_auc": {
                      "0-1": 0.8493923611111112,
                      "0-2": 0.7408854166666666,
                      "0-3": 0.9177758487654321,
                      "1-2": 0.8339120370370371,
                      "1-3": 0.9042245370370371,
                      "2-3": 0.8429783950617284
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 50.0,
                      "2": 76.38888888888889,
                      "3": 47.22222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.6165526559416951,
                    "confusion": [
                      [
                        45,
                        18,
                        77,
                        4
                      ],
                      [
                        12,
                        75,
                        54,
                        3
                      ],
                      [
                        6,
                        14,
                        115,
                        9
                      ],
                      [
                        7,
                        22,
                        53,
                        62
                      ]
                    ],
                    "correct": 297,
                    "counts": [
                      70,
                      129,
                      299,
                      78
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.45138888888889,
                      "cross_errors_saved": -187,
                      "feet_tongue_direct": 73.61111111111111,
                      "group_accuracy": 67.53472222222223,
                      "group_errors": 187,
                      "hand_pred_pct": 34.548611111111114,
                      "hand_to_other": 138,
                      "left_hits": 45,
                      "nll_group": 0.5830097308772475,
                      "nll_within": 0.521441401776183,
                      "other_to_hand": 49,
                      "right_hits": 75,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 85.20206404320987,
                      "within_blocked": 133,
                      "within_correct": 430,
                      "within_errors_saved": -92
                    },
                    "macro_f1_pct": 51.193930364728445,
                    "minimum_count_errors": 155,
                    "nll": 1.1044511326534305,
                    "pairwise_auc": {
                      "0-1": 0.8422550154320988,
                      "0-2": 0.7941261574074074,
                      "0-3": 0.9255883487654321,
                      "1-2": 0.8457754629629629,
                      "1-3": 0.8967978395061729,
                      "2-3": 0.8617862654320988
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 52.083333333333336,
                      "2": 79.86111111111111,
                      "3": 43.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer4": {
                  "C": {
                    "brier": 0.6393148181840984,
                    "confusion": [
                      [
                        128,
                        15,
                        0,
                        1
                      ],
                      [
                        15,
                        126,
                        0,
                        3
                      ],
                      [
                        54,
                        64,
                        25,
                        1
                      ],
                      [
                        54,
                        81,
                        0,
                        9
                      ]
                    ],
                    "correct": 288,
                    "counts": [
                      251,
                      286,
                      25,
                      14
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 43.229166666666664,
                      "cross_errors_saved": -257,
                      "feet_tongue_direct": 82.63888888888889,
                      "group_accuracy": 55.38194444444444,
                      "group_errors": 257,
                      "hand_pred_pct": 93.22916666666667,
                      "hand_to_other": 4,
                      "left_hits": 128,
                      "nll_group": 0.8727112386611182,
                      "nll_within": 0.3714748118574894,
                      "other_to_hand": 253,
                      "right_hits": 126,
                      "true_hand_direct": 88.88888888888889,
                      "within_auc": 93.04108796296296,
                      "within_blocked": 206,
                      "within_correct": 494,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 41.098245406232095,
                    "minimum_count_errors": 249,
                    "nll": 1.2441860505186075,
                    "pairwise_auc": {
                      "0-1": 0.9502314814814815,
                      "0-2": 0.9405864197530864,
                      "0-3": 0.8415798611111112,
                      "1-2": 0.9157503858024691,
                      "1-3": 0.7738233024691358,
                      "2-3": 0.9105902777777778
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 87.5,
                      "2": 17.36111111111111,
                      "3": 6.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.6407095125885885,
                    "confusion": [
                      [
                        131,
                        12,
                        0,
                        1
                      ],
                      [
                        12,
                        131,
                        0,
                        1
                      ],
                      [
                        57,
                        57,
                        30,
                        0
                      ],
                      [
                        62,
                        78,
                        0,
                        4
                      ]
                    ],
                    "correct": 296,
                    "counts": [
                      262,
                      278,
                      30,
                      6
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 43.75,
                      "cross_errors_saved": -256,
                      "feet_tongue_direct": 80.20833333333333,
                      "group_accuracy": 55.55555555555556,
                      "group_errors": 256,
                      "hand_pred_pct": 93.75,
                      "hand_to_other": 2,
                      "left_hits": 131,
                      "nll_group": 0.8760751551229935,
                      "nll_within": 0.36757930159837365,
                      "other_to_hand": 254,
                      "right_hits": 131,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 93.34972993827161,
                      "within_blocked": 198,
                      "within_correct": 494,
                      "within_errors_saved": -24
                    },
                    "macro_f1_pct": 41.60835492883213,
                    "minimum_count_errors": 252,
                    "nll": 1.243654456721367,
                    "pairwise_auc": {
                      "0-1": 0.955102237654321,
                      "0-2": 0.9356674382716049,
                      "0-3": 0.8381558641975309,
                      "1-2": 0.9199942129629629,
                      "1-3": 0.7942226080246914,
                      "2-3": 0.9118923611111112
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 90.97222222222223,
                      "2": 20.833333333333332,
                      "3": 2.7777777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6249277295692246,
                    "confusion": [
                      [
                        126,
                        17,
                        0,
                        1
                      ],
                      [
                        16,
                        127,
                        0,
                        1
                      ],
                      [
                        52,
                        63,
                        28,
                        1
                      ],
                      [
                        55,
                        77,
                        0,
                        12
                      ]
                    ],
                    "correct": 293,
                    "counts": [
                      249,
                      284,
                      28,
                      15
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 42.53472222222222,
                      "cross_errors_saved": -249,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 56.770833333333336,
                      "group_errors": 249,
                      "hand_pred_pct": 92.53472222222223,
                      "hand_to_other": 2,
                      "left_hits": 126,
                      "nll_group": 0.8464028502770424,
                      "nll_within": 0.37165678459713725,
                      "other_to_hand": 247,
                      "right_hits": 127,
                      "true_hand_direct": 88.54166666666667,
                      "within_auc": 93.08207947530865,
                      "within_blocked": 201,
                      "within_correct": 494,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 42.78010273865719,
                    "minimum_count_errors": 245,
                    "nll": 1.2180596348741797,
                    "pairwise_auc": {
                      "0-1": 0.9490740740740741,
                      "0-2": 0.9385609567901234,
                      "0-3": 0.8328510802469136,
                      "1-2": 0.9037422839506173,
                      "1-3": 0.7947530864197531,
                      "2-3": 0.9125675154320988
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 88.19444444444444,
                      "2": 19.444444444444443,
                      "3": 8.333333333333334
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.7561773366293648,
                    "confusion": [
                      [
                        142,
                        2,
                        0,
                        0
                      ],
                      [
                        59,
                        84,
                        0,
                        1
                      ],
                      [
                        117,
                        19,
                        8,
                        0
                      ],
                      [
                        126,
                        17,
                        0,
                        1
                      ]
                    ],
                    "correct": 235,
                    "counts": [
                      444,
                      122,
                      8,
                      2
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 48.263888888888886,
                      "cross_errors_saved": -280,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 51.388888888888886,
                      "group_errors": 280,
                      "hand_pred_pct": 98.26388888888889,
                      "hand_to_other": 1,
                      "left_hits": 142,
                      "nll_group": 0.9909156919046644,
                      "nll_within": 0.4465609400108624,
                      "other_to_hand": 279,
                      "right_hits": 84,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 92.94463734567901,
                      "within_blocked": 230,
                      "within_correct": 465,
                      "within_errors_saved": -61
                    },
                    "macro_f1_pct": 30.838348316976393,
                    "minimum_count_errors": 300,
                    "nll": 1.437476631915527,
                    "pairwise_auc": {
                      "0-1": 0.9483024691358025,
                      "0-2": 0.9400559413580247,
                      "0-3": 0.7921489197530864,
                      "1-2": 0.9125192901234568,
                      "1-3": 0.8188175154320988,
                      "2-3": 0.9105902777777778
                    },
                    "recall_pct": {
                      "0": 98.61111111111111,
                      "1": 58.333333333333336,
                      "2": 5.555555555555555,
                      "3": 0.6944444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.6681774525624787,
                    "confusion": [
                      [
                        135,
                        8,
                        0,
                        1
                      ],
                      [
                        26,
                        116,
                        0,
                        2
                      ],
                      [
                        79,
                        44,
                        20,
                        1
                      ],
                      [
                        91,
                        50,
                        0,
                        3
                      ]
                    ],
                    "correct": 274,
                    "counts": [
                      331,
                      218,
                      20,
                      7
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 45.3125,
                      "cross_errors_saved": -267,
                      "feet_tongue_direct": 83.33333333333333,
                      "group_accuracy": 53.645833333333336,
                      "group_errors": 267,
                      "hand_pred_pct": 95.3125,
                      "hand_to_other": 3,
                      "left_hits": 135,
                      "nll_group": 0.8936999881249679,
                      "nll_within": 0.37837874690036316,
                      "other_to_hand": 264,
                      "right_hits": 116,
                      "true_hand_direct": 87.84722222222223,
                      "within_auc": 93.68007330246914,
                      "within_blocked": 219,
                      "within_correct": 493,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 37.32356422235675,
                    "minimum_count_errors": 261,
                    "nll": 1.2720787350253309,
                    "pairwise_auc": {
                      "0-1": 0.9480613425925926,
                      "0-2": 0.9454571759259259,
                      "0-3": 0.8264371141975309,
                      "1-2": 0.9246238425925926,
                      "1-3": 0.8000096450617284,
                      "2-3": 0.9255401234567902
                    },
                    "recall_pct": {
                      "0": 93.75,
                      "1": 80.55555555555556,
                      "2": 13.88888888888889,
                      "3": 2.0833333333333335
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer5": {
                  "C": {
                    "brier": 0.827377304058897,
                    "confusion": [
                      [
                        40,
                        9,
                        30,
                        65
                      ],
                      [
                        7,
                        25,
                        44,
                        68
                      ],
                      [
                        4,
                        7,
                        84,
                        49
                      ],
                      [
                        7,
                        3,
                        19,
                        115
                      ]
                    ],
                    "correct": 264,
                    "counts": [
                      58,
                      44,
                      177,
                      297
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.291666666666664,
                      "cross_errors_saved": -228,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 60.416666666666664,
                      "group_errors": 228,
                      "hand_pred_pct": 17.708333333333332,
                      "hand_to_other": 207,
                      "left_hits": 40,
                      "nll_group": 1.5701974697688519,
                      "nll_within": 0.673534102234924,
                      "other_to_hand": 21,
                      "right_hits": 25,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 85.06221064814815,
                      "within_blocked": 184,
                      "within_correct": 448,
                      "within_errors_saved": -84
                    },
                    "macro_f1_pct": 42.672587171589846,
                    "minimum_count_errors": 186,
                    "nll": 2.2437315720037763,
                    "pairwise_auc": {
                      "0-1": 0.8666087962962963,
                      "0-2": 0.8705632716049383,
                      "0-3": 0.8427372685185185,
                      "1-2": 0.8088831018518519,
                      "1-3": 0.8073398919753086,
                      "2-3": 0.8346354166666666
                    },
                    "recall_pct": {
                      "0": 27.77777777777778,
                      "1": 17.36111111111111,
                      "2": 58.333333333333336,
                      "3": 79.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.8527422796592785,
                    "confusion": [
                      [
                        30,
                        8,
                        32,
                        74
                      ],
                      [
                        4,
                        25,
                        44,
                        71
                      ],
                      [
                        4,
                        3,
                        93,
                        44
                      ],
                      [
                        8,
                        3,
                        18,
                        115
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      46,
                      39,
                      187,
                      304
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.24305555555556,
                      "cross_errors_saved": -239,
                      "feet_tongue_direct": 76.73611111111111,
                      "group_accuracy": 58.50694444444444,
                      "group_errors": 239,
                      "hand_pred_pct": 14.756944444444445,
                      "hand_to_other": 221,
                      "left_hits": 30,
                      "nll_group": 1.6635120537340615,
                      "nll_within": 0.6712238526098953,
                      "other_to_hand": 18,
                      "right_hits": 25,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 85.3346836419753,
                      "within_blocked": 189,
                      "within_correct": 452,
                      "within_errors_saved": -74
                    },
                    "macro_f1_pct": 41.60849773215293,
                    "minimum_count_errors": 203,
                    "nll": 2.334735906343957,
                    "pairwise_auc": {
                      "0-1": 0.8714795524691358,
                      "0-2": 0.8782310956790124,
                      "0-3": 0.8358410493827161,
                      "1-2": 0.8149594907407407,
                      "1-3": 0.8060378086419753,
                      "2-3": 0.8352141203703703
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 17.36111111111111,
                      "2": 64.58333333333333,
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
                    "brier": 0.8622663510860301,
                    "confusion": [
                      [
                        28,
                        13,
                        31,
                        72
                      ],
                      [
                        4,
                        29,
                        41,
                        70
                      ],
                      [
                        4,
                        6,
                        81,
                        53
                      ],
                      [
                        6,
                        3,
                        19,
                        116
                      ]
                    ],
                    "correct": 254,
                    "counts": [
                      42,
                      51,
                      172,
                      311
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.854166666666664,
                      "cross_errors_saved": -233,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 59.548611111111114,
                      "group_errors": 233,
                      "hand_pred_pct": 16.145833333333332,
                      "hand_to_other": 214,
                      "left_hits": 28,
                      "nll_group": 1.5629374982798245,
                      "nll_within": 0.748697356962878,
                      "other_to_hand": 19,
                      "right_hits": 29,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 84.31471836419753,
                      "within_blocked": 175,
                      "within_correct": 429,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 40.526487599782826,
                    "minimum_count_errors": 195,
                    "nll": 2.3116348552427026,
                    "pairwise_auc": {
                      "0-1": 0.8608699845679012,
                      "0-2": 0.867235725308642,
                      "0-3": 0.843701774691358,
                      "1-2": 0.8134645061728395,
                      "1-3": 0.8099440586419753,
                      "2-3": 0.8254243827160493
                    },
                    "recall_pct": {
                      "0": 19.444444444444443,
                      "1": 20.13888888888889,
                      "2": 56.25,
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
                    "brier": 0.8353805585853995,
                    "confusion": [
                      [
                        32,
                        6,
                        37,
                        69
                      ],
                      [
                        6,
                        21,
                        49,
                        68
                      ],
                      [
                        2,
                        2,
                        98,
                        42
                      ],
                      [
                        5,
                        3,
                        23,
                        113
                      ]
                    ],
                    "correct": 264,
                    "counts": [
                      45,
                      32,
                      207,
                      292
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.63194444444444,
                      "cross_errors_saved": -235,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 59.201388888888886,
                      "group_errors": 235,
                      "hand_pred_pct": 13.368055555555555,
                      "hand_to_other": 223,
                      "left_hits": 32,
                      "nll_group": 1.56603776687417,
                      "nll_within": 0.6026273180661103,
                      "other_to_hand": 12,
                      "right_hits": 21,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 83.40567129629629,
                      "within_blocked": 180,
                      "within_correct": 444,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 41.35034711296179,
                    "minimum_count_errors": 211,
                    "nll": 2.1686650849402804,
                    "pairwise_auc": {
                      "0-1": 0.8655960648148148,
                      "0-2": 0.8927469135802469,
                      "0-3": 0.8360339506172839,
                      "1-2": 0.8383969907407407,
                      "1-3": 0.8050250771604939,
                      "2-3": 0.8025173611111112
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 14.583333333333334,
                      "2": 68.05555555555556,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.8409770524092443,
                    "confusion": [
                      [
                        35,
                        7,
                        28,
                        74
                      ],
                      [
                        6,
                        24,
                        40,
                        74
                      ],
                      [
                        6,
                        4,
                        82,
                        52
                      ],
                      [
                        9,
                        2,
                        18,
                        115
                      ]
                    ],
                    "correct": 256,
                    "counts": [
                      56,
                      37,
                      168,
                      315
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.854166666666664,
                      "cross_errors_saved": -237,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 58.854166666666664,
                      "group_errors": 237,
                      "hand_pred_pct": 16.145833333333332,
                      "hand_to_other": 216,
                      "left_hits": 35,
                      "nll_group": 1.4820936513005705,
                      "nll_within": 0.6186578547273055,
                      "other_to_hand": 21,
                      "right_hits": 24,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 84.9657600308642,
                      "within_blocked": 187,
                      "within_correct": 443,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 41.0480930106377,
                    "minimum_count_errors": 195,
                    "nll": 2.1007515060278754,
                    "pairwise_auc": {
                      "0-1": 0.8734567901234568,
                      "0-2": 0.8797260802469136,
                      "0-3": 0.8359375,
                      "1-2": 0.8332368827160493,
                      "1-3": 0.812548225308642,
                      "2-3": 0.8258584104938271
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 16.666666666666668,
                      "2": 56.94444444444444,
                      "3": 79.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer6": {
                  "C": {
                    "brier": 0.43982902458809686,
                    "confusion": [
                      [
                        121,
                        9,
                        11,
                        3
                      ],
                      [
                        13,
                        122,
                        4,
                        5
                      ],
                      [
                        33,
                        19,
                        87,
                        5
                      ],
                      [
                        31,
                        42,
                        3,
                        68
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      198,
                      192,
                      105,
                      81
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.708333333333332,
                      "cross_errors_saved": -148,
                      "feet_tongue_direct": 87.84722222222223,
                      "group_accuracy": 74.30555555555556,
                      "group_errors": 148,
                      "hand_pred_pct": 67.70833333333333,
                      "hand_to_other": 23,
                      "left_hits": 121,
                      "nll_group": 0.5172422645560358,
                      "nll_within": 0.30630389183777085,
                      "other_to_hand": 125,
                      "right_hits": 122,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 95.31973379629629,
                      "within_blocked": 114,
                      "within_correct": 512,
                      "within_errors_saved": -30
                    },
                    "macro_f1_pct": 68.42581101347747,
                    "minimum_count_errors": 102,
                    "nll": 0.8235461563938067,
                    "pairwise_auc": {
                      "0-1": 0.9584780092592593,
                      "0-2": 0.9050925925925926,
                      "0-3": 0.9283371913580247,
                      "1-2": 0.9614679783950617,
                      "1-3": 0.9044174382716049,
                      "2-3": 0.9479166666666666
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 84.72222222222223,
                      "2": 60.416666666666664,
                      "3": 47.22222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.43682429655309596,
                    "confusion": [
                      [
                        115,
                        7,
                        14,
                        8
                      ],
                      [
                        11,
                        117,
                        8,
                        8
                      ],
                      [
                        25,
                        19,
                        96,
                        4
                      ],
                      [
                        23,
                        43,
                        4,
                        74
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      174,
                      186,
                      122,
                      94
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.5,
                      "cross_errors_saved": -148,
                      "feet_tongue_direct": 88.54166666666667,
                      "group_accuracy": 74.30555555555556,
                      "group_errors": 148,
                      "hand_pred_pct": 62.5,
                      "hand_to_other": 38,
                      "left_hits": 115,
                      "nll_group": 0.5095677989602435,
                      "nll_within": 0.302388833080618,
                      "other_to_hand": 110,
                      "right_hits": 117,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 95.5198688271605,
                      "within_blocked": 112,
                      "within_correct": 514,
                      "within_errors_saved": -26
                    },
                    "macro_f1_pct": 69.40036500291188,
                    "minimum_count_errors": 72,
                    "nll": 0.8119566320408614,
                    "pairwise_auc": {
                      "0-1": 0.9578510802469136,
                      "0-2": 0.8980999228395061,
                      "0-3": 0.9256365740740741,
                      "1-2": 0.9513406635802469,
                      "1-3": 0.904272762345679,
                      "2-3": 0.9525462962962963
                    },
                    "recall_pct": {
                      "0": 79.86111111111111,
                      "1": 81.25,
                      "2": 66.66666666666667,
                      "3": 51.388888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.44744461266227603,
                    "confusion": [
                      [
                        124,
                        9,
                        7,
                        4
                      ],
                      [
                        16,
                        118,
                        4,
                        6
                      ],
                      [
                        38,
                        22,
                        79,
                        5
                      ],
                      [
                        33,
                        38,
                        4,
                        69
                      ]
                    ],
                    "correct": 390,
                    "counts": [
                      211,
                      187,
                      94,
                      84
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.09722222222222,
                      "cross_errors_saved": -152,
                      "feet_tongue_direct": 87.15277777777777,
                      "group_accuracy": 73.61111111111111,
                      "group_errors": 152,
                      "hand_pred_pct": 69.09722222222223,
                      "hand_to_other": 21,
                      "left_hits": 124,
                      "nll_group": 0.5310340728998116,
                      "nll_within": 0.3076109653188678,
                      "other_to_hand": 131,
                      "right_hits": 118,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 95.08584104938272,
                      "within_blocked": 121,
                      "within_correct": 511,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 67.01777974912224,
                    "minimum_count_errors": 110,
                    "nll": 0.8386450382186793,
                    "pairwise_auc": {
                      "0-1": 0.957079475308642,
                      "0-2": 0.9061053240740741,
                      "0-3": 0.9249131944444444,
                      "1-2": 0.9594907407407407,
                      "1-3": 0.9134837962962963,
                      "2-3": 0.9446373456790124
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 81.94444444444444,
                      "2": 54.861111111111114,
                      "3": 47.916666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.5702573904561784,
                    "confusion": [
                      [
                        129,
                        13,
                        2,
                        0
                      ],
                      [
                        20,
                        122,
                        1,
                        1
                      ],
                      [
                        65,
                        43,
                        35,
                        1
                      ],
                      [
                        51,
                        59,
                        3,
                        31
                      ]
                    ],
                    "correct": 317,
                    "counts": [
                      265,
                      237,
                      41,
                      33
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 37.15277777777778,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_pred_pct": 87.15277777777777,
                      "hand_to_other": 4,
                      "left_hits": 129,
                      "nll_group": 0.7021193204583616,
                      "nll_within": 0.36030651025597005,
                      "other_to_hand": 218,
                      "right_hits": 122,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 93.72347608024691,
                      "within_blocked": 179,
                      "within_correct": 496,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 49.99719144316042,
                    "minimum_count_errors": 214,
                    "nll": 1.0624258307143317,
                    "pairwise_auc": {
                      "0-1": 0.9528356481481481,
                      "0-2": 0.8753375771604939,
                      "0-3": 0.8947723765432098,
                      "1-2": 0.9107831790123457,
                      "1-3": 0.9188850308641975,
                      "2-3": 0.9216338734567902
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 84.72222222222223,
                      "2": 24.305555555555557,
                      "3": 21.52777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.49457638327015285,
                    "confusion": [
                      [
                        128,
                        9,
                        5,
                        2
                      ],
                      [
                        20,
                        117,
                        2,
                        5
                      ],
                      [
                        53,
                        26,
                        62,
                        3
                      ],
                      [
                        39,
                        44,
                        3,
                        58
                      ]
                    ],
                    "correct": 365,
                    "counts": [
                      240,
                      196,
                      72,
                      68
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.694444444444443,
                      "cross_errors_saved": -176,
                      "feet_tongue_direct": 87.5,
                      "group_accuracy": 69.44444444444444,
                      "group_errors": 176,
                      "hand_pred_pct": 75.69444444444444,
                      "hand_to_other": 14,
                      "left_hits": 128,
                      "nll_group": 0.6075021091202131,
                      "nll_within": 0.30658830130441794,
                      "other_to_hand": 162,
                      "right_hits": 117,
                      "true_hand_direct": 89.58333333333333,
                      "within_auc": 95.64766589506173,
                      "within_blocked": 145,
                      "within_correct": 510,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 61.903646154478565,
                    "minimum_count_errors": 148,
                    "nll": 0.914090410424631,
                    "pairwise_auc": {
                      "0-1": 0.9626253858024691,
                      "0-2": 0.8748553240740741,
                      "0-3": 0.9204764660493827,
                      "1-2": 0.9297839506172839,
                      "1-3": 0.9176311728395061,
                      "2-3": 0.9503279320987654
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 81.25,
                      "2": 43.05555555555556,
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
                "seed9-outer7": {
                  "C": {
                    "brier": 0.3823691315363628,
                    "confusion": [
                      [
                        102,
                        10,
                        13,
                        19
                      ],
                      [
                        2,
                        118,
                        8,
                        16
                      ],
                      [
                        5,
                        37,
                        76,
                        26
                      ],
                      [
                        0,
                        11,
                        11,
                        122
                      ]
                    ],
                    "correct": 418,
                    "counts": [
                      109,
                      176,
                      108,
                      183
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.5208333333333334,
                      "cross_errors_saved": -109,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 81.07638888888889,
                      "group_errors": 109,
                      "hand_pred_pct": 49.479166666666664,
                      "hand_to_other": 56,
                      "left_hits": 102,
                      "nll_group": 0.4122424588108333,
                      "nll_within": 0.308642333200796,
                      "other_to_hand": 53,
                      "right_hits": 118,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 95.28356481481481,
                      "within_blocked": 90,
                      "within_correct": 508,
                      "within_errors_saved": -49
                    },
                    "macro_f1_pct": 72.32940209692804,
                    "minimum_count_errors": 71,
                    "nll": 0.7208847920116294,
                    "pairwise_auc": {
                      "0-1": 0.972608024691358,
                      "0-2": 0.9372106481481481,
                      "0-3": 0.9715952932098766,
                      "1-2": 0.9402970679012346,
                      "1-3": 0.9571759259259259,
                      "2-3": 0.9330632716049383
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 81.94444444444444,
                      "2": 52.77777777777778,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.4093372985385834,
                    "confusion": [
                      [
                        83,
                        12,
                        20,
                        29
                      ],
                      [
                        1,
                        119,
                        8,
                        16
                      ],
                      [
                        4,
                        41,
                        73,
                        26
                      ],
                      [
                        1,
                        12,
                        13,
                        118
                      ]
                    ],
                    "correct": 393,
                    "counts": [
                      89,
                      184,
                      114,
                      189
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "cross_errors_saved": -131,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 77.25694444444444,
                      "group_errors": 131,
                      "hand_pred_pct": 47.395833333333336,
                      "hand_to_other": 73,
                      "left_hits": 83,
                      "nll_group": 0.42484621410734386,
                      "nll_within": 0.33974598225608044,
                      "other_to_hand": 58,
                      "right_hits": 119,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 94.63252314814815,
                      "within_blocked": 101,
                      "within_correct": 494,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 67.81640724014542,
                    "minimum_count_errors": 85,
                    "nll": 0.7645921963634243,
                    "pairwise_auc": {
                      "0-1": 0.9719810956790124,
                      "0-2": 0.9276620370370371,
                      "0-3": 0.9761766975308642,
                      "1-2": 0.9349922839506173,
                      "1-3": 0.9640721450617284,
                      "2-3": 0.9206693672839507
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 82.63888888888889,
                      "2": 50.69444444444444,
                      "3": 81.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.3872346965056348,
                    "confusion": [
                      [
                        92,
                        12,
                        19,
                        21
                      ],
                      [
                        2,
                        119,
                        8,
                        15
                      ],
                      [
                        8,
                        36,
                        79,
                        21
                      ],
                      [
                        1,
                        9,
                        14,
                        120
                      ]
                    ],
                    "correct": 410,
                    "counts": [
                      103,
                      176,
                      120,
                      177
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "cross_errors_saved": -117,
                      "feet_tongue_direct": 85.76388888888889,
                      "group_accuracy": 79.6875,
                      "group_errors": 117,
                      "hand_pred_pct": 48.4375,
                      "hand_to_other": 63,
                      "left_hits": 92,
                      "nll_group": 0.41756675198858484,
                      "nll_within": 0.3103342452751314,
                      "other_to_hand": 54,
                      "right_hits": 119,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.55295138888889,
                      "within_blocked": 99,
                      "within_correct": 509,
                      "within_errors_saved": -49
                    },
                    "macro_f1_pct": 70.87094177854446,
                    "minimum_count_errors": 65,
                    "nll": 0.7279009972637164,
                    "pairwise_auc": {
                      "0-1": 0.9738618827160493,
                      "0-2": 0.927710262345679,
                      "0-3": 0.9740547839506173,
                      "1-2": 0.9361496913580247,
                      "1-3": 0.9565489969135802,
                      "2-3": 0.9171971450617284
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 82.63888888888889,
                      "2": 54.861111111111114,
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
                    "brier": 0.3865934625762826,
                    "confusion": [
                      [
                        110,
                        10,
                        8,
                        16
                      ],
                      [
                        1,
                        124,
                        3,
                        16
                      ],
                      [
                        11,
                        50,
                        55,
                        28
                      ],
                      [
                        2,
                        16,
                        7,
                        119
                      ]
                    ],
                    "correct": 408,
                    "counts": [
                      124,
                      200,
                      73,
                      179
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.25,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 82.63888888888889,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_pred_pct": 56.25,
                      "hand_to_other": 43,
                      "left_hits": 110,
                      "nll_group": 0.43074051902188315,
                      "nll_within": 0.2876192103648381,
                      "other_to_hand": 79,
                      "right_hits": 124,
                      "true_hand_direct": 92.70833333333333,
                      "within_auc": 96.49402006172839,
                      "within_blocked": 97,
                      "within_correct": 505,
                      "within_errors_saved": -46
                    },
                    "macro_f1_pct": 69.63950756514176,
                    "minimum_count_errors": 91,
                    "nll": 0.7183597293867213,
                    "pairwise_auc": {
                      "0-1": 0.9862557870370371,
                      "0-2": 0.9415509259259259,
                      "0-3": 0.9769483024691358,
                      "1-2": 0.9423225308641975,
                      "1-3": 0.9573206018518519,
                      "2-3": 0.9436246141975309
                    },
                    "recall_pct": {
                      "0": 76.38888888888889,
                      "1": 86.11111111111111,
                      "2": 38.19444444444444,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.4000765209146112,
                    "confusion": [
                      [
                        83,
                        14,
                        23,
                        24
                      ],
                      [
                        0,
                        119,
                        7,
                        18
                      ],
                      [
                        4,
                        34,
                        83,
                        23
                      ],
                      [
                        0,
                        10,
                        13,
                        121
                      ]
                    ],
                    "correct": 406,
                    "counts": [
                      87,
                      177,
                      126,
                      186
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.166666666666667,
                      "cross_errors_saved": -120,
                      "feet_tongue_direct": 85.76388888888889,
                      "group_accuracy": 79.16666666666667,
                      "group_errors": 120,
                      "hand_pred_pct": 45.833333333333336,
                      "hand_to_other": 72,
                      "left_hits": 83,
                      "nll_group": 0.43505617302114463,
                      "nll_within": 0.30993268248929007,
                      "other_to_hand": 48,
                      "right_hits": 119,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 95.62837577160494,
                      "within_blocked": 98,
                      "within_correct": 504,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 70.204897214243,
                    "minimum_count_errors": 75,
                    "nll": 0.7449888555104347,
                    "pairwise_auc": {
                      "0-1": 0.9760320216049383,
                      "0-2": 0.9307002314814815,
                      "0-3": 0.9769000771604939,
                      "1-2": 0.9499421296296297,
                      "1-3": 0.9595871913580247,
                      "2-3": 0.9365354938271605
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 82.63888888888889,
                      "2": 57.638888888888886,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer8": {
                  "C": {
                    "brier": 0.5227389248168426,
                    "confusion": [
                      [
                        79,
                        57,
                        7,
                        1
                      ],
                      [
                        2,
                        86,
                        37,
                        19
                      ],
                      [
                        8,
                        25,
                        88,
                        23
                      ],
                      [
                        2,
                        3,
                        23,
                        116
                      ]
                    ],
                    "correct": 369,
                    "counts": [
                      91,
                      171,
                      155,
                      159
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.513888888888889,
                      "cross_errors_saved": -102,
                      "feet_tongue_direct": 81.94444444444444,
                      "group_accuracy": 82.29166666666667,
                      "group_errors": 102,
                      "hand_pred_pct": 45.486111111111114,
                      "hand_to_other": 64,
                      "left_hits": 79,
                      "nll_group": 0.6004647030097661,
                      "nll_within": 0.5299943482666011,
                      "other_to_hand": 38,
                      "right_hits": 86,
                      "true_hand_direct": 74.65277777777777,
                      "within_auc": 91.33873456790124,
                      "within_blocked": 82,
                      "within_correct": 451,
                      "within_errors_saved": -105
                    },
                    "macro_f1_pct": 64.31693754405582,
                    "minimum_count_errors": 53,
                    "nll": 1.130459051276367,
                    "pairwise_auc": {
                      "0-1": 0.9206211419753086,
                      "0-2": 0.9655671296296297,
                      "0-3": 0.9972511574074074,
                      "1-2": 0.8241222993827161,
                      "1-3": 0.9432870370370371,
                      "2-3": 0.9061535493827161
                    },
                    "recall_pct": {
                      "0": 54.861111111111114,
                      "1": 59.72222222222222,
                      "2": 61.111111111111114,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.5034874953299575,
                    "confusion": [
                      [
                        74,
                        63,
                        5,
                        2
                      ],
                      [
                        1,
                        104,
                        25,
                        14
                      ],
                      [
                        6,
                        30,
                        83,
                        25
                      ],
                      [
                        2,
                        8,
                        15,
                        119
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      83,
                      205,
                      128,
                      160
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.0,
                      "cross_errors_saved": -92,
                      "feet_tongue_direct": 81.94444444444444,
                      "group_accuracy": 84.02777777777777,
                      "group_errors": 92,
                      "hand_pred_pct": 50.0,
                      "hand_to_other": 46,
                      "left_hits": 74,
                      "nll_group": 0.5096869601040231,
                      "nll_within": 0.5306005988650565,
                      "other_to_hand": 46,
                      "right_hits": 104,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 93.24363425925925,
                      "within_blocked": 73,
                      "within_correct": 453,
                      "within_errors_saved": -104
                    },
                    "macro_f1_pct": 66.02899430064345,
                    "minimum_count_errors": 77,
                    "nll": 1.0402875589690797,
                    "pairwise_auc": {
                      "0-1": 0.9332079475308642,
                      "0-2": 0.9740065586419753,
                      "0-3": 0.9976369598765432,
                      "1-2": 0.8422550154320988,
                      "1-3": 0.9490258487654321,
                      "2-3": 0.931664737654321
                    },
                    "recall_pct": {
                      "0": 51.388888888888886,
                      "1": 72.22222222222223,
                      "2": 57.638888888888886,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.47898536591642177,
                    "confusion": [
                      [
                        97,
                        42,
                        4,
                        1
                      ],
                      [
                        3,
                        84,
                        34,
                        23
                      ],
                      [
                        10,
                        21,
                        88,
                        25
                      ],
                      [
                        4,
                        2,
                        13,
                        125
                      ]
                    ],
                    "correct": 394,
                    "counts": [
                      114,
                      149,
                      139,
                      174
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -99,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 82.8125,
                      "group_errors": 99,
                      "hand_pred_pct": 45.65972222222222,
                      "hand_to_other": 62,
                      "left_hits": 97,
                      "nll_group": 0.6346971738408984,
                      "nll_within": 0.49877700398070346,
                      "other_to_hand": 37,
                      "right_hits": 84,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 91.2254050925926,
                      "within_blocked": 74,
                      "within_correct": 468,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 68.33471183269067,
                    "minimum_count_errors": 35,
                    "nll": 1.1334741778216018,
                    "pairwise_auc": {
                      "0-1": 0.9018132716049383,
                      "0-2": 0.9665798611111112,
                      "0-3": 0.9967689043209876,
                      "1-2": 0.8374324845679012,
                      "1-3": 0.9446855709876543,
                      "2-3": 0.9226948302469136
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 58.333333333333336,
                      "2": 61.111111111111114,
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
                    "brier": 0.46602761510511154,
                    "confusion": [
                      [
                        98,
                        39,
                        5,
                        2
                      ],
                      [
                        2,
                        85,
                        41,
                        16
                      ],
                      [
                        10,
                        24,
                        89,
                        21
                      ],
                      [
                        2,
                        1,
                        15,
                        126
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      112,
                      149,
                      150,
                      165
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "cross_errors_saved": -101,
                      "feet_tongue_direct": 86.11111111111111,
                      "group_accuracy": 82.46527777777777,
                      "group_errors": 101,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 64,
                      "left_hits": 98,
                      "nll_group": 0.5808443365431967,
                      "nll_within": 0.46640453900722334,
                      "other_to_hand": 37,
                      "right_hits": 85,
                      "true_hand_direct": 80.90277777777777,
                      "within_auc": 92.52748842592592,
                      "within_blocked": 83,
                      "within_correct": 481,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 69.17014839025673,
                    "minimum_count_errors": 32,
                    "nll": 1.0472488755504201,
                    "pairwise_auc": {
                      "0-1": 0.9240933641975309,
                      "0-2": 0.9671585648148148,
                      "0-3": 0.9961902006172839,
                      "1-2": 0.8451003086419753,
                      "1-3": 0.9461323302469136,
                      "2-3": 0.9264564043209876
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 59.02777777777778,
                      "2": 61.80555555555556,
                      "3": 87.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.45706017791077336,
                    "confusion": [
                      [
                        97,
                        42,
                        4,
                        1
                      ],
                      [
                        3,
                        94,
                        24,
                        23
                      ],
                      [
                        10,
                        24,
                        84,
                        26
                      ],
                      [
                        3,
                        3,
                        11,
                        127
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      113,
                      163,
                      123,
                      177
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -92,
                      "feet_tongue_direct": 84.72222222222223,
                      "group_accuracy": 84.02777777777777,
                      "group_errors": 92,
                      "hand_pred_pct": 47.916666666666664,
                      "hand_to_other": 52,
                      "left_hits": 97,
                      "nll_group": 0.541309732382939,
                      "nll_within": 0.45299727992427335,
                      "other_to_hand": 40,
                      "right_hits": 94,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 93.23640046296296,
                      "within_blocked": 73,
                      "within_correct": 475,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 69.6933101276371,
                    "minimum_count_errors": 52,
                    "nll": 0.9943070123072124,
                    "pairwise_auc": {
                      "0-1": 0.9231288580246914,
                      "0-2": 0.9681712962962963,
                      "0-3": 0.9977334104938271,
                      "1-2": 0.8532986111111112,
                      "1-3": 0.9487847222222222,
                      "2-3": 0.9415991512345679
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 65.27777777777777,
                      "2": 58.333333333333336,
                      "3": 88.19444444444444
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
                "W-Cw": false,
                "W-M4": false,
                "W-P": true
              },
              "interpretation": {
                "expansion_reviewable": false,
                "interaction_pp": {
                  "by_person": {
                    "0": 1.3020833333333333,
                    "1": 2.34375,
                    "2": -1.7361111111111112,
                    "3": 0.1736111111111111,
                    "4": -5.729166666666667,
                    "5": 3.5590277777777777,
                    "6": 5.642361111111111,
                    "7": -1.7361111111111112,
                    "8": -1.9097222222222223
                  },
                  "by_seed": {
                    "8": -2.025462962962963,
                    "9": 2.4498456790123457
                  },
                  "leave_one_out_pp": {
                    "0": 0.0759548611111111,
                    "1": -0.054253472222222224,
                    "2": 0.4557291666666667,
                    "3": 0.2170138888888889,
                    "4": 0.9548611111111112,
                    "5": -0.20616319444444445,
                    "6": -0.4665798611111111,
                    "7": 0.4557291666666667,
                    "8": 0.4774305555555556
                  },
                  "mean": 0.21219135802469136
                },
                "left_cost_review": false,
                "mechanism": false,
                "primary_gates": false,
                "simple_guard": true,
                "specific_support": false,
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "C": 1573,
                "Cw": 1573,
                "M4": 1333,
                "P": 1593,
                "W": 1593
              },
              "secondary_differences": {
                "abs_hand_bias_pp_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.555555555555555,
                    "1": 1.5625,
                    "2": 1.9965277777777777,
                    "3": 3.90625,
                    "4": -3.8194444444444446,
                    "5": 3.3854166666666665,
                    "6": -2.7777777777777777,
                    "7": -2.6909722222222223,
                    "8": -1.7361111111111112
                  },
                  "by_seed": {
                    "8": 1.7554012345679013,
                    "9": -0.5594135802469136
                  },
                  "mean": 0.5979938271604939
                },
                "abs_hand_bias_pp_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": 7.899305555555555,
                    "2": 0.8680555555555556,
                    "3": 16.319444444444443,
                    "4": 1.8229166666666667,
                    "5": 6.770833333333333,
                    "6": 17.881944444444443,
                    "7": -1.3888888888888888,
                    "8": -1.0416666666666667
                  },
                  "by_seed": {
                    "8": 4.552469135802469,
                    "9": 6.28858024691358
                  },
                  "mean": 5.4205246913580245
                },
                "abs_hand_bias_pp_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": 3.5590277777777777,
                    "2": 2.2569444444444446,
                    "3": 9.375,
                    "4": -4.166666666666667,
                    "5": 0.78125,
                    "6": 8.680555555555555,
                    "7": 0.5208333333333334,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "8": 0.8101851851851852,
                    "9": 3.125
                  },
                  "mean": 1.9675925925925926
                },
                "abs_hand_bias_pp_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": -6.076388888888889,
                    "1": 1.9965277777777777,
                    "2": 0.2604166666666667,
                    "3": 5.46875,
                    "4": -0.3472222222222222,
                    "5": -2.6041666666666665,
                    "6": 11.458333333333334,
                    "7": 3.2118055555555554,
                    "8": -1.0416666666666667
                  },
                  "by_seed": {
                    "8": -0.9452160493827161,
                    "9": 3.684413580246914
                  },
                  "mean": 1.3695987654320987
                },
                "abs_hand_bias_pp_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.5590277777777777,
                    "1": 4.079861111111111,
                    "2": 2.4305555555555554,
                    "3": 3.125,
                    "4": 0.78125,
                    "5": -0.5208333333333334,
                    "6": 6.770833333333333,
                    "7": 2.34375,
                    "8": -1.6493055555555556
                  },
                  "by_seed": {
                    "8": 1.408179012345679,
                    "9": 1.6589506172839505
                  },
                  "mean": 1.5335648148148149
                },
                "abs_hand_bias_pp_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.1736111111111111,
                    "1": -4.340277777777778,
                    "2": 1.3888888888888888,
                    "3": -6.944444444444445,
                    "4": -5.989583333333333,
                    "5": -5.989583333333333,
                    "6": -9.20138888888889,
                    "7": 1.9097222222222223,
                    "8": -1.7361111111111112
                  },
                  "by_seed": {
                    "8": -3.742283950617284,
                    "9": -3.1635802469135803
                  },
                  "mean": -3.452932098765432
                },
                "cross_errors_saved_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -13.0,
                    "1": 1.0,
                    "2": -3.5,
                    "3": 7.5,
                    "4": 19.0,
                    "5": -9.5,
                    "6": 3.0,
                    "7": -5.5,
                    "8": 4.0
                  },
                  "by_seed": {
                    "8": 3.0,
                    "9": -2.3333333333333335
                  },
                  "mean": 0.3333333333333333
                },
                "cross_errors_saved_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 11.0,
                    "1": -24.5,
                    "2": 4.0,
                    "3": -12.0,
                    "4": -7.5,
                    "5": -17.0,
                    "6": -67.0,
                    "7": 5.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "8": -10.0,
                    "9": -14.0
                  },
                  "mean": -12.0
                },
                "cross_errors_saved_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0,
                    "1": -5.5,
                    "2": -4.0,
                    "3": -2.0,
                    "4": 19.0,
                    "5": -7.5,
                    "6": -31.0,
                    "7": -4.0,
                    "8": 5.0
                  },
                  "by_seed": {
                    "8": -2.0,
                    "9": -4.888888888888889
                  },
                  "mean": -3.4444444444444446
                },
                "cross_errors_saved_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 12.0,
                    "1": -6.5,
                    "2": -0.5,
                    "3": -9.5,
                    "4": 0.0,
                    "5": 2.0,
                    "6": -34.0,
                    "7": 1.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "8": -5.0,
                    "9": -2.5555555555555554
                  },
                  "mean": -3.7777777777777777
                },
                "cross_errors_saved_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.5,
                    "1": -15.5,
                    "2": 3.0,
                    "3": -3.0,
                    "4": -4.5,
                    "5": -2.0,
                    "6": -26.0,
                    "7": 1.5,
                    "8": 1.5
                  },
                  "by_seed": {
                    "8": -5.888888888888889,
                    "9": -3.7777777777777777
                  },
                  "mean": -4.833333333333333
                },
                "cross_errors_saved_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -12.0,
                    "1": 19.0,
                    "2": -8.0,
                    "3": 10.0,
                    "4": 26.5,
                    "5": 9.5,
                    "6": 36.0,
                    "7": -9.0,
                    "8": 5.0
                  },
                  "by_seed": {
                    "8": 8.0,
                    "9": 9.11111111111111
                  },
                  "mean": 8.555555555555555
                },
                "feet_tongue_direct_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.2569444444444446,
                    "1": 0.6944444444444444,
                    "2": 0.0,
                    "3": -0.1736111111111111,
                    "4": 12.67361111111111,
                    "5": 1.7361111111111112,
                    "6": -2.2569444444444446,
                    "7": -1.0416666666666667,
                    "8": -1.3888888888888888
                  },
                  "by_seed": {
                    "8": 2.8549382716049383,
                    "9": -1.0802469135802468
                  },
                  "mean": 0.8873456790123457
                },
                "feet_tongue_direct_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.6944444444444444,
                    "1": 0.3472222222222222,
                    "2": -1.7361111111111112,
                    "3": -1.3888888888888888,
                    "4": 15.79861111111111,
                    "5": -3.298611111111111,
                    "6": -4.513888888888889,
                    "7": 1.0416666666666667,
                    "8": 4.340277777777778
                  },
                  "by_seed": {
                    "8": 2.970679012345679,
                    "9": -0.46296296296296297
                  },
                  "mean": 1.253858024691358
                },
                "feet_tongue_direct_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.1736111111111111,
                    "1": 1.2152777777777777,
                    "2": 0.3472222222222222,
                    "3": 0.1736111111111111,
                    "4": 17.36111111111111,
                    "5": -0.1736111111111111,
                    "6": -2.4305555555555554,
                    "7": 2.0833333333333335,
                    "8": 1.5625
                  },
                  "by_seed": {
                    "8": 3.9737654320987654,
                    "9": 0.46296296296296297
                  },
                  "mean": 2.2183641975308643
                },
                "feet_tongue_direct_W-Cw": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.0833333333333335,
                    "1": 0.5208333333333334,
                    "2": 0.3472222222222222,
                    "3": 0.3472222222222222,
                    "4": 4.6875,
                    "5": -1.9097222222222223,
                    "6": -0.1736111111111111,
                    "7": 3.125,
                    "8": 2.951388888888889
                  },
                  "by_seed": {
                    "8": 1.1188271604938271,
                    "9": 1.5432098765432098
                  },
                  "mean": 1.3310185185185186
                },
                "feet_tongue_direct_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.034722222222222,
                    "1": 0.8680555555555556,
                    "2": 0.6944444444444444,
                    "3": -1.0416666666666667,
                    "4": 2.4305555555555554,
                    "5": 0.1736111111111111,
                    "6": -0.3472222222222222,
                    "7": 0.6944444444444444,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "8": 1.3503086419753085,
                    "9": 0.7716049382716049
                  },
                  "mean": 1.060956790123457
                },
                "feet_tongue_direct_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.8680555555555556,
                    "1": 0.8680555555555556,
                    "2": 2.0833333333333335,
                    "3": 1.5625,
                    "4": 1.5625,
                    "5": 3.125,
                    "6": 2.0833333333333335,
                    "7": 1.0416666666666667,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "8": 1.0030864197530864,
                    "9": 0.9259259259259259
                  },
                  "mean": 0.9645061728395061
                },
                "group_accuracy_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.2569444444444446,
                    "1": 0.1736111111111111,
                    "2": -0.6076388888888888,
                    "3": 1.3020833333333333,
                    "4": 3.298611111111111,
                    "5": -1.6493055555555556,
                    "6": 0.5208333333333334,
                    "7": -0.9548611111111112,
                    "8": 0.6944444444444444
                  },
                  "by_seed": {
                    "8": 0.5208333333333334,
                    "9": -0.4050925925925926
                  },
                  "mean": 0.05787037037037037
                },
                "group_accuracy_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9097222222222223,
                    "1": -4.253472222222222,
                    "2": 0.6944444444444444,
                    "3": -2.0833333333333335,
                    "4": -1.3020833333333333,
                    "5": -2.951388888888889,
                    "6": -11.631944444444445,
                    "7": 0.8680555555555556,
                    "8": 0.0
                  },
                  "by_seed": {
                    "8": -1.7361111111111112,
                    "9": -2.4305555555555554
                  },
                  "mean": -2.0833333333333335
                },
                "group_accuracy_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.1736111111111111,
                    "1": -0.9548611111111112,
                    "2": -0.6944444444444444,
                    "3": -0.3472222222222222,
                    "4": 3.298611111111111,
                    "5": -1.3020833333333333,
                    "6": -5.381944444444445,
                    "7": -0.6944444444444444,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "8": -0.3472222222222222,
                    "9": -0.8487654320987654
                  },
                  "mean": -0.5979938271604939
                },
                "group_accuracy_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.0833333333333335,
                    "1": -1.1284722222222223,
                    "2": -0.08680555555555555,
                    "3": -1.6493055555555556,
                    "4": 0.0,
                    "5": 0.3472222222222222,
                    "6": -5.902777777777778,
                    "7": 0.2604166666666667,
                    "8": 0.1736111111111111
                  },
                  "by_seed": {
                    "8": -0.8680555555555556,
                    "9": -0.44367283950617287
                  },
                  "mean": -0.6558641975308642
                },
                "group_accuracy_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.2604166666666667,
                    "1": -2.6909722222222223,
                    "2": 0.5208333333333334,
                    "3": -0.5208333333333334,
                    "4": -0.78125,
                    "5": -0.3472222222222222,
                    "6": -4.513888888888889,
                    "7": 0.2604166666666667,
                    "8": 0.2604166666666667
                  },
                  "by_seed": {
                    "8": -1.0223765432098766,
                    "9": -0.6558641975308642
                  },
                  "mean": -0.8391203703703703
                },
                "group_accuracy_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.0833333333333335,
                    "1": 3.298611111111111,
                    "2": -1.3888888888888888,
                    "3": 1.7361111111111112,
                    "4": 4.600694444444445,
                    "5": 1.6493055555555556,
                    "6": 6.25,
                    "7": -1.5625,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "8": 1.3888888888888888,
                    "9": 1.5817901234567902
                  },
                  "mean": 1.4853395061728396
                },
                "group_errors_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 13.0,
                    "1": -1.0,
                    "2": 3.5,
                    "3": -7.5,
                    "4": -19.0,
                    "5": 9.5,
                    "6": -3.0,
                    "7": 5.5,
                    "8": -4.0
                  },
                  "by_seed": {
                    "8": -3.0,
                    "9": 2.3333333333333335
                  },
                  "mean": -0.3333333333333333
                },
                "group_errors_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -11.0,
                    "1": 24.5,
                    "2": -4.0,
                    "3": 12.0,
                    "4": 7.5,
                    "5": 17.0,
                    "6": 67.0,
                    "7": -5.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "8": 10.0,
                    "9": 14.0
                  },
                  "mean": 12.0
                },
                "group_errors_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0,
                    "1": 5.5,
                    "2": 4.0,
                    "3": 2.0,
                    "4": -19.0,
                    "5": 7.5,
                    "6": 31.0,
                    "7": 4.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "8": 2.0,
                    "9": 4.888888888888889
                  },
                  "mean": 3.4444444444444446
                },
                "group_errors_W-Cw": {
                  "both_positive": true,
                  "by_person": {
                    "0": -12.0,
                    "1": 6.5,
                    "2": 0.5,
                    "3": 9.5,
                    "4": 0.0,
                    "5": -2.0,
                    "6": 34.0,
                    "7": -1.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "8": 5.0,
                    "9": 2.5555555555555554
                  },
                  "mean": 3.7777777777777777
                },
                "group_errors_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.5,
                    "1": 15.5,
                    "2": -3.0,
                    "3": 3.0,
                    "4": 4.5,
                    "5": 2.0,
                    "6": 26.0,
                    "7": -1.5,
                    "8": -1.5
                  },
                  "by_seed": {
                    "8": 5.888888888888889,
                    "9": 3.7777777777777777
                  },
                  "mean": 4.833333333333333
                },
                "group_errors_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 12.0,
                    "1": -19.0,
                    "2": 8.0,
                    "3": -10.0,
                    "4": -26.5,
                    "5": -9.5,
                    "6": -36.0,
                    "7": 9.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "8": -8.0,
                    "9": -9.11111111111111
                  },
                  "mean": -8.555555555555555
                },
                "hand_pred_pct_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.902777777777778,
                    "1": -1.5625,
                    "2": -3.732638888888889,
                    "3": 7.552083333333333,
                    "4": -3.8194444444444446,
                    "5": -3.3854166666666665,
                    "6": -2.7777777777777777,
                    "7": 2.6909722222222223,
                    "8": 1.7361111111111112
                  },
                  "by_seed": {
                    "8": -1.253858024691358,
                    "9": -0.7908950617283951
                  },
                  "mean": -1.0223765432098766
                },
                "hand_pred_pct_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.9930555555555554,
                    "1": -7.899305555555555,
                    "2": -2.6041666666666665,
                    "3": -16.319444444444443,
                    "4": 1.8229166666666667,
                    "5": -6.770833333333333,
                    "6": 17.881944444444443,
                    "7": 7.638888888888889,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "8": -1.3117283950617284,
                    "9": 1.0416666666666667
                  },
                  "mean": -0.13503086419753085
                },
                "hand_pred_pct_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.6944444444444444,
                    "1": -3.5590277777777777,
                    "2": -3.298611111111111,
                    "3": -2.4305555555555554,
                    "4": -4.166666666666667,
                    "5": -0.78125,
                    "6": 8.680555555555555,
                    "7": -0.5208333333333334,
                    "8": 2.7777777777777777
                  },
                  "by_seed": {
                    "8": 0.5401234567901234,
                    "9": -1.1188271604938271
                  },
                  "mean": -0.28935185185185186
                },
                "hand_pred_pct_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 6.597222222222222,
                    "1": -1.9965277777777777,
                    "2": 0.4340277777777778,
                    "3": -9.98263888888889,
                    "4": -0.3472222222222222,
                    "5": 2.6041666666666665,
                    "6": 11.458333333333334,
                    "7": -3.2118055555555554,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "8": 1.7939814814814814,
                    "9": -0.3279320987654321
                  },
                  "mean": 0.7330246913580247
                },
                "hand_pred_pct_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.170138888888889,
                    "1": -4.079861111111111,
                    "2": -2.951388888888889,
                    "3": -2.951388888888889,
                    "4": 0.78125,
                    "5": 0.5208333333333334,
                    "6": 6.770833333333333,
                    "7": -2.34375,
                    "8": 1.6493055555555556
                  },
                  "by_seed": {
                    "8": -0.4050925925925926,
                    "9": 0.30864197530864196
                  },
                  "mean": -0.04822530864197531
                },
                "hand_pred_pct_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.298611111111111,
                    "1": 4.340277777777778,
                    "2": -0.6944444444444444,
                    "3": 13.88888888888889,
                    "4": -5.989583333333333,
                    "5": 5.989583333333333,
                    "6": -9.20138888888889,
                    "7": -8.159722222222221,
                    "8": 1.7361111111111112
                  },
                  "by_seed": {
                    "8": 1.8518518518518519,
                    "9": -2.1604938271604937
                  },
                  "mean": -0.15432098765432098
                },
                "hand_to_other_Cw-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 23.5,
                    "1": 4.0,
                    "2": 12.5,
                    "3": -25.5,
                    "4": 1.5,
                    "5": 14.5,
                    "6": 6.5,
                    "7": -5.0,
                    "8": -7.0
                  },
                  "by_seed": {
                    "8": 2.111111111111111,
                    "9": 3.4444444444444446
                  },
                  "mean": 2.7777777777777777
                },
                "hand_to_other_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -17.0,
                    "1": 35.0,
                    "2": 5.5,
                    "3": 53.0,
                    "4": -1.5,
                    "5": 28.0,
                    "6": -18.0,
                    "7": -24.5,
                    "8": -3.0
                  },
                  "by_seed": {
                    "8": 8.777777777777779,
                    "9": 4.0
                  },
                  "mean": 6.388888888888889
                },
                "hand_to_other_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5,
                    "1": 13.0,
                    "2": 11.5,
                    "3": 8.0,
                    "4": 2.5,
                    "5": 6.0,
                    "6": -9.5,
                    "7": 3.5,
                    "8": -10.5
                  },
                  "by_seed": {
                    "8": -0.5555555555555556,
                    "9": 5.666666666666667
                  },
                  "mean": 2.5555555555555554
                },
                "hand_to_other_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": -25.0,
                    "1": 9.0,
                    "2": -1.0,
                    "3": 33.5,
                    "4": 1.0,
                    "5": -8.5,
                    "6": -16.0,
                    "7": 8.5,
                    "8": -3.5
                  },
                  "by_seed": {
                    "8": -2.6666666666666665,
                    "9": 2.2222222222222223
                  },
                  "mean": -0.2222222222222222
                },
                "hand_to_other_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -7.0,
                    "1": 19.5,
                    "2": 7.0,
                    "3": 10.0,
                    "4": 0.0,
                    "5": -0.5,
                    "6": -6.5,
                    "7": 6.0,
                    "8": -5.5
                  },
                  "by_seed": {
                    "8": 4.111111111111111,
                    "9": 1.0
                  },
                  "mean": 2.5555555555555554
                },
                "hand_to_other_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 15.5,
                    "1": -22.0,
                    "2": 6.0,
                    "3": -45.0,
                    "4": 4.0,
                    "5": -22.0,
                    "6": 8.5,
                    "7": 28.0,
                    "8": -7.5
                  },
                  "by_seed": {
                    "8": -9.333333333333334,
                    "9": 1.6666666666666667
                  },
                  "mean": -3.8333333333333335
                },
                "left_hits_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -11.5,
                    "1": 0.0,
                    "2": -7.5,
                    "3": 8.5,
                    "4": 68.5,
                    "5": -11.5,
                    "6": -6.5,
                    "7": 0.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "8": 13.11111111111111,
                    "9": -3.888888888888889
                  },
                  "mean": 4.611111111111111
                },
                "left_hits_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 9.0,
                    "1": -10.5,
                    "2": -9.0,
                    "3": -31.0,
                    "4": 77.5,
                    "5": -18.5,
                    "6": 5.0,
                    "7": 19.0,
                    "8": 13.5
                  },
                  "by_seed": {
                    "8": 10.88888888888889,
                    "9": 1.3333333333333333
                  },
                  "mean": 6.111111111111111
                },
                "left_hits_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.5,
                    "1": 1.5,
                    "2": -3.0,
                    "3": -19.0,
                    "4": 71.0,
                    "5": -7.5,
                    "6": 0.5,
                    "7": -8.5,
                    "8": 9.0
                  },
                  "by_seed": {
                    "8": 11.666666666666666,
                    "9": -1.1111111111111112
                  },
                  "mean": 5.277777777777778
                },
                "left_hits_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 15.0,
                    "1": 1.5,
                    "2": 4.5,
                    "3": -27.5,
                    "4": 2.5,
                    "5": 4.0,
                    "6": 7.0,
                    "7": -8.5,
                    "8": 7.5
                  },
                  "by_seed": {
                    "8": -1.4444444444444444,
                    "9": 2.7777777777777777
                  },
                  "mean": 0.6666666666666666
                },
                "left_hits_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.5,
                    "1": -9.0,
                    "2": 1.5,
                    "3": -16.0,
                    "4": 6.0,
                    "5": 3.0,
                    "6": -3.0,
                    "7": -8.5,
                    "8": 3.5
                  },
                  "by_seed": {
                    "8": -5.333333333333333,
                    "9": 0.8888888888888888
                  },
                  "mean": -2.2222222222222223
                },
                "left_hits_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": 12.0,
                    "2": 6.0,
                    "3": 12.0,
                    "4": -6.5,
                    "5": 11.0,
                    "6": -4.5,
                    "7": -27.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "8": 0.7777777777777778,
                    "9": -2.4444444444444446
                  },
                  "mean": -0.8333333333333334
                },
                "nll_group_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.018781706580308838,
                    "1": -0.0010625535738182368,
                    "2": 0.007691541655614115,
                    "3": -0.008789984582517285,
                    "4": 0.06445183930922982,
                    "5": 0.108567463489599,
                    "6": -0.013007142200821775,
                    "7": -0.0055126722553539564,
                    "8": -0.03368530911930456
                  },
                  "by_seed": {
                    "8": 0.03138142304154306,
                    "9": -0.0008403365297795137
                  },
                  "mean": 0.015270543255881773
                },
                "nll_group_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.007208718139889769,
                    "1": 0.056333239121991896,
                    "2": 0.0023717304563606323,
                    "3": 0.02274732486140446,
                    "4": 0.22391922551130866,
                    "5": 0.10502345827458759,
                    "6": 0.15747400638484965,
                    "7": -0.009177958389758961,
                    "8": -0.06270141589481237
                  },
                  "by_seed": {
                    "8": 0.07202714295135265,
                    "9": 0.03979470781882985
                  },
                  "mean": 0.05591092538509125
                },
                "nll_group_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.0023722902421269842,
                    "1": 0.00750405926778458,
                    "2": 0.001903804979657031,
                    "3": -0.004431048825131789,
                    "4": 0.039174862419478484,
                    "5": -0.1032991287581233,
                    "6": 0.07354427096194283,
                    "7": 0.010799737192703551,
                    "8": -0.07422539044010124
                  },
                  "by_seed": {
                    "8": -0.007648891922856591,
                    "9": -0.0037735799535693736
                  },
                  "mean": -0.005711235938212982
                },
                "nll_group_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.021153996822435822,
                    "1": 0.008566612841602816,
                    "2": -0.005787736675957084,
                    "3": 0.004358935757385496,
                    "4": -0.025276976889751335,
                    "5": -0.2118665922477223,
                    "6": 0.0865514131627646,
                    "7": 0.016312409448057508,
                    "8": -0.04054008132079667
                  },
                  "by_seed": {
                    "8": -0.039030314964399654,
                    "9": -0.0029332434237898603
                  },
                  "mean": -0.020981779194094753
                },
                "nll_group_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.0037220030877181676,
                    "1": 0.022047350716844105,
                    "2": -0.002999549774832966,
                    "3": -0.011259013233439863,
                    "4": -0.002519900344507331,
                    "5": -0.09613861854524708,
                    "6": 0.06350500117795255,
                    "7": 0.011113984313685321,
                    "8": -0.06273409994832924
                  },
                  "by_seed": {
                    "8": -0.011559707025987583,
                    "9": -0.006819592690810789
                  },
                  "mean": -0.009189649858399186
                },
                "nll_group_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.009581008382016754,
                    "1": -0.048829179854207316,
                    "2": -0.0004679254767036012,
                    "3": -0.02717837368653625,
                    "4": -0.18474436309183018,
                    "5": -0.2083225870327109,
                    "6": -0.08392973542290683,
                    "7": 0.019977695582462512,
                    "8": -0.011523974545288862
                  },
                  "by_seed": {
                    "8": -0.07967603487420924,
                    "9": -0.043568287772399225
                  },
                  "mean": -0.06162216132330424
                },
                "nll_within_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0291073306890805,
                    "1": -1.1807866587720817e-05,
                    "2": -0.002072239430345041,
                    "3": 0.013821180141768447,
                    "4": -0.1553862168083866,
                    "5": -0.010179115790524884,
                    "6": 0.0020999532798514353,
                    "7": 0.019010937203421924,
                    "8": 0.012357143646817503
                  },
                  "by_seed": {
                    "8": -0.035866857588762076,
                    "9": 0.015588449825449978
                  },
                  "mean": -0.010139203881656048
                },
                "nll_within_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.06206959550059543,
                    "1": 0.022118102259468198,
                    "2": -0.014093968663185491,
                    "3": 0.011853940709312366,
                    "4": -0.09179113562967578,
                    "5": -0.06821259698952431,
                    "6": 0.039561497765934955,
                    "7": -0.035752204784482045,
                    "8": -0.07132820763893405
                  },
                  "by_seed": {
                    "8": -0.051863370485286775,
                    "9": -0.008073111397309133
                  },
                  "mean": -0.02996824094129795
                },
                "nll_within_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.012739012479043743,
                    "1": -0.015979621259203325,
                    "2": -0.02029437333294934,
                    "3": 0.015435112748475893,
                    "4": -0.14537242369128062,
                    "5": -0.05005230317564863,
                    "6": -0.0021178152820008345,
                    "7": -0.006792270511331938,
                    "8": -0.030103286058713458
                  },
                  "by_seed": {
                    "8": -0.040705111764973524,
                    "9": -0.018853997799847803
                  },
                  "mean": -0.029779554782410664
                },
                "nll_within_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.041846343168124245,
                    "1": -0.015967813392615604,
                    "2": -0.0182221339026043,
                    "3": 0.0016139326067074466,
                    "4": 0.010013793117105985,
                    "5": -0.03987318738512374,
                    "6": -0.00421776856185227,
                    "7": -0.025803207714753862,
                    "8": -0.04246042970553096
                  },
                  "by_seed": {
                    "8": -0.004838254176211452,
                    "9": -0.03444244762529778
                  },
                  "mean": -0.019640350900754618
                },
                "nll_within_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.047661222693049676,
                    "1": -0.01442792091324141,
                    "2": -0.011433441005057832,
                    "3": 0.021377474558805093,
                    "4": 0.00408393533119264,
                    "5": -0.08604589169162796,
                    "6": -0.009489573660059869,
                    "7": -0.007519097842166644,
                    "8": -0.02183043581342861
                  },
                  "by_seed": {
                    "8": -0.010501932534178008,
                    "9": -0.02793055051662961
                  },
                  "mean": -0.01921624152540381
                },
                "nll_within_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.04933058302155169,
                    "1": -0.03809772351867152,
                    "2": -0.006200404669763848,
                    "3": 0.003581172039163527,
                    "4": -0.05358128806160484,
                    "5": 0.018160293813875683,
                    "6": -0.04167931304793579,
                    "7": 0.028959934273150106,
                    "8": 0.04122492158022059
                  },
                  "by_seed": {
                    "8": 0.011158258720313249,
                    "9": -0.01078088640253867
                  },
                  "mean": 0.00018868615888728877
                },
                "other_to_hand_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -10.5,
                    "1": -5.0,
                    "2": -9.0,
                    "3": 18.0,
                    "4": -20.5,
                    "5": -5.0,
                    "6": -9.5,
                    "7": 10.5,
                    "8": 3.0
                  },
                  "by_seed": {
                    "8": -5.111111111111111,
                    "9": -1.1111111111111112
                  },
                  "mean": -3.111111111111111
                },
                "other_to_hand_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 6.0,
                    "1": -10.5,
                    "2": -9.5,
                    "3": -41.0,
                    "4": 9.0,
                    "5": -11.0,
                    "6": 85.0,
                    "7": 19.5,
                    "8": 3.0
                  },
                  "by_seed": {
                    "8": 1.2222222222222223,
                    "9": 10.0
                  },
                  "mean": 5.611111111111111
                },
                "other_to_hand_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.5,
                    "1": -7.5,
                    "2": -7.5,
                    "3": -6.0,
                    "4": -21.5,
                    "5": 1.5,
                    "6": 40.5,
                    "7": 0.5,
                    "8": 5.5
                  },
                  "by_seed": {
                    "8": 2.5555555555555554,
                    "9": -0.7777777777777778
                  },
                  "mean": 0.8888888888888888
                },
                "other_to_hand_W-Cw": {
                  "both_positive": true,
                  "by_person": {
                    "0": 13.0,
                    "1": -2.5,
                    "2": 1.5,
                    "3": -24.0,
                    "4": -1.0,
                    "5": 6.5,
                    "6": 50.0,
                    "7": -10.0,
                    "8": 2.5
                  },
                  "by_seed": {
                    "8": 7.666666666666667,
                    "9": 0.3333333333333333
                  },
                  "mean": 4.0
                },
                "other_to_hand_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.5,
                    "1": -4.0,
                    "2": -10.0,
                    "3": -7.0,
                    "4": 4.5,
                    "5": 2.5,
                    "6": 32.5,
                    "7": -7.5,
                    "8": 4.0
                  },
                  "by_seed": {
                    "8": 1.7777777777777777,
                    "9": 2.7777777777777777
                  },
                  "mean": 2.2777777777777777
                },
                "other_to_hand_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.5,
                    "1": 3.0,
                    "2": 2.0,
                    "3": 35.0,
                    "4": -30.5,
                    "5": 12.5,
                    "6": -44.5,
                    "7": -19.0,
                    "8": 2.5
                  },
                  "by_seed": {
                    "8": 1.3333333333333333,
                    "9": -10.777777777777779
                  },
                  "mean": -4.722222222222222
                },
                "right_hits_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -17.0,
                    "1": -1.5,
                    "2": -2.0,
                    "3": 7.5,
                    "4": -7.0,
                    "5": -1.0,
                    "6": 4.5,
                    "7": 5.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "8": 0.4444444444444444,
                    "9": -1.4444444444444444
                  },
                  "mean": -0.5
                },
                "right_hits_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 15.0,
                    "1": -15.0,
                    "2": 15.5,
                    "3": -8.5,
                    "4": -46.5,
                    "5": -4.5,
                    "6": 9.5,
                    "7": 7.5,
                    "8": 0.5
                  },
                  "by_seed": {
                    "8": -3.6666666666666665,
                    "9": -2.2222222222222223
                  },
                  "mean": -2.9444444444444446
                },
                "right_hits_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0,
                    "1": -10.5,
                    "2": -3.0,
                    "3": 5.0,
                    "4": -20.0,
                    "5": 3.5,
                    "6": 9.0,
                    "7": 3.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "8": 0.4444444444444444,
                    "9": -2.0
                  },
                  "mean": -0.7777777777777778
                },
                "right_hits_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 16.0,
                    "1": -9.0,
                    "2": -1.0,
                    "3": -2.5,
                    "4": -13.0,
                    "5": 4.5,
                    "6": 4.5,
                    "7": -2.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "8": 0.0,
                    "9": -0.5555555555555556
                  },
                  "mean": -0.2777777777777778
                },
                "right_hits_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 9.0,
                    "1": -4.0,
                    "2": -7.5,
                    "3": 5.5,
                    "4": -7.5,
                    "5": 0.0,
                    "6": 10.0,
                    "7": 1.5,
                    "8": 4.0
                  },
                  "by_seed": {
                    "8": 2.3333333333333335,
                    "9": 0.1111111111111111
                  },
                  "mean": 1.2222222222222223
                },
                "right_hits_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -16.0,
                    "1": 4.5,
                    "2": -18.5,
                    "3": 13.5,
                    "4": 26.5,
                    "5": 8.0,
                    "6": -0.5,
                    "7": -4.0,
                    "8": 6.0
                  },
                  "by_seed": {
                    "8": 4.111111111111111,
                    "9": 0.2222222222222222
                  },
                  "mean": 2.1666666666666665
                },
                "true_hand_direct_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.208333333333333,
                    "1": 0.6944444444444444,
                    "2": 0.6944444444444444,
                    "3": -0.5208333333333334,
                    "4": 21.875,
                    "5": -1.2152777777777777,
                    "6": 1.2152777777777777,
                    "7": -1.5625,
                    "8": 1.5625
                  },
                  "by_seed": {
                    "8": 4.976851851851852,
                    "9": -1.0802469135802468
                  },
                  "mean": 1.9483024691358024
                },
                "true_hand_direct_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.166666666666667,
                    "1": -4.166666666666667,
                    "2": 5.729166666666667,
                    "3": -2.951388888888889,
                    "4": 10.416666666666666,
                    "5": -0.3472222222222222,
                    "6": 1.0416666666666667,
                    "7": 1.7361111111111112,
                    "8": 5.381944444444445
                  },
                  "by_seed": {
                    "8": 4.8996913580246915,
                    "9": -0.23148148148148148
                  },
                  "mean": 2.334104938271605
                },
                "true_hand_direct_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.0,
                    "1": 1.5625,
                    "2": 1.2152777777777777,
                    "3": -4.6875,
                    "4": 18.57638888888889,
                    "5": 0.1736111111111111,
                    "6": 1.5625,
                    "7": -2.2569444444444446,
                    "8": 3.6458333333333335
                  },
                  "by_seed": {
                    "8": 3.8580246913580245,
                    "9": 0.5401234567901234
                  },
                  "mean": 2.199074074074074
                },
                "true_hand_direct_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.208333333333333,
                    "1": 0.8680555555555556,
                    "2": 0.5208333333333334,
                    "3": -4.166666666666667,
                    "4": -3.298611111111111,
                    "5": 1.3888888888888888,
                    "6": 0.3472222222222222,
                    "7": -0.6944444444444444,
                    "8": 2.0833333333333335
                  },
                  "by_seed": {
                    "8": -1.1188271604938271,
                    "9": 1.6203703703703705
                  },
                  "mean": 0.2507716049382716
                },
                "true_hand_direct_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.4305555555555554,
                    "1": 0.5208333333333334,
                    "2": 0.5208333333333334,
                    "3": -3.298611111111111,
                    "4": -0.6944444444444444,
                    "5": 3.4722222222222223,
                    "6": 0.6944444444444444,
                    "7": -2.2569444444444446,
                    "8": 1.9097222222222223
                  },
                  "by_seed": {
                    "8": -0.6172839506172839,
                    "9": 1.3503086419753085
                  },
                  "mean": 0.36651234567901236
                },
                "true_hand_direct_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.166666666666667,
                    "1": 5.729166666666667,
                    "2": -4.513888888888889,
                    "3": -1.7361111111111112,
                    "4": 8.159722222222221,
                    "5": 0.5208333333333334,
                    "6": 0.5208333333333334,
                    "7": -3.9930555555555554,
                    "8": -1.7361111111111112
                  },
                  "by_seed": {
                    "8": -1.0416666666666667,
                    "9": 0.7716049382716049
                  },
                  "mean": -0.13503086419753085
                },
                "within_auc_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0344328703703705,
                    "1": -0.07113233024691358,
                    "2": 0.30864197530864196,
                    "3": -0.7848668981481481,
                    "4": 4.130497685185185,
                    "5": 0.1470871913580247,
                    "6": 0.040991512345679014,
                    "7": -0.16999421296296297,
                    "8": 0.2495659722222222
                  },
                  "by_seed": {
                    "8": 0.7140024862825789,
                    "9": -0.0881451474622771
                  },
                  "mean": 0.3129286694101509
                },
                "within_auc_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.9388020833333335,
                    "1": -2.71508487654321,
                    "2": 1.1996045524691359,
                    "3": -0.5726755401234568,
                    "4": 4.405381944444445,
                    "5": -1.1996045524691359,
                    "6": -0.9343653549382716,
                    "7": 1.6251929012345678,
                    "8": 1.4913676697530864
                  },
                  "by_seed": {
                    "8": 1.3685270919067216,
                    "9": 0.24005486968449932
                  },
                  "mean": 0.8042909807956105
                },
                "within_auc_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.927806712962963,
                    "1": 0.6558641975308642,
                    "2": 0.8777006172839507,
                    "3": -0.08077739197530864,
                    "4": 4.524739583333333,
                    "5": 0.08198302469135803,
                    "6": 0.3568672839506173,
                    "7": 0.8210358796296297,
                    "8": 1.2478298611111112
                  },
                  "by_seed": {
                    "8": 1.437917952674897,
                    "9": 0.8760931069958847
                  },
                  "mean": 1.157005529835391
                },
                "within_auc_W-Cw": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.9622395833333335,
                    "1": 0.7269965277777778,
                    "2": 0.5690586419753086,
                    "3": 0.7040895061728395,
                    "4": 0.39424189814814814,
                    "5": -0.06510416666666667,
                    "6": 0.3158757716049383,
                    "7": 0.9910300925925926,
                    "8": 0.9982638888888888
                  },
                  "by_seed": {
                    "8": 0.7239154663923183,
                    "9": 0.9642382544581619
                  },
                  "mean": 0.8440768604252401
                },
                "within_auc_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.9012827932098766,
                    "1": 1.001880787037037,
                    "2": 0.8921682098765432,
                    "3": -0.4014756944444444,
                    "4": 0.6872106481481481,
                    "5": 0.6160783179012346,
                    "6": 0.6703317901234568,
                    "7": 1.0211709104938271,
                    "8": 1.0356385030864197
                  },
                  "by_seed": {
                    "8": 0.5060978223593965,
                    "9": 1.1437435699588476
                  },
                  "mean": 0.8249206961591221
                },
                "within_auc_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.0109953703703702,
                    "1": 3.370949074074074,
                    "2": -0.3219039351851852,
                    "3": 0.49189814814814814,
                    "4": 0.1193576388888889,
                    "5": 1.2815875771604939,
                    "6": 1.2912326388888888,
                    "7": -0.8041570216049383,
                    "8": -0.2435378086419753
                  },
                  "by_seed": {
                    "8": 0.06939086076817558,
                    "9": 0.6360382373113854
                  },
                  "mean": 0.3527145490397805
                },
                "within_blocked_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 6.0,
                    "1": 0.5,
                    "2": 2.5,
                    "3": -2.0,
                    "4": 17.5,
                    "5": 5.0,
                    "6": -7.0,
                    "7": -1.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "8": 4.666666666666667,
                    "9": -1.0
                  },
                  "mean": 1.8333333333333333
                },
                "within_blocked_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -4.5,
                    "1": 6.0,
                    "2": -1.5,
                    "3": -0.5,
                    "4": 53.0,
                    "5": 10.0,
                    "6": 57.5,
                    "7": -5.0,
                    "8": 8.0
                  },
                  "by_seed": {
                    "8": 18.11111111111111,
                    "9": 9.222222222222221
                  },
                  "mean": 13.666666666666666
                },
                "within_blocked_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0,
                    "1": 8.0,
                    "2": 2.0,
                    "3": -2.0,
                    "4": 32.0,
                    "5": 3.5,
                    "6": 28.5,
                    "7": 2.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "8": 11.777777777777779,
                    "9": 5.222222222222222
                  },
                  "mean": 8.5
                },
                "within_blocked_W-Cw": {
                  "both_positive": true,
                  "by_person": {
                    "0": -5.0,
                    "1": 7.5,
                    "2": -0.5,
                    "3": 0.0,
                    "4": 14.5,
                    "5": -1.5,
                    "6": 35.5,
                    "7": 4.0,
                    "8": 5.5
                  },
                  "by_seed": {
                    "8": 7.111111111111111,
                    "9": 6.222222222222222
                  },
                  "mean": 6.666666666666667
                },
                "within_blocked_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0,
                    "1": 9.5,
                    "2": -1.5,
                    "3": -3.5,
                    "4": 11.5,
                    "5": 7.0,
                    "6": 26.0,
                    "7": -5.5,
                    "8": 4.0
                  },
                  "by_seed": {
                    "8": 5.111111111111111,
                    "9": 5.666666666666667
                  },
                  "mean": 5.388888888888889
                },
                "within_blocked_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.5,
                    "1": 2.0,
                    "2": 3.5,
                    "3": -1.5,
                    "4": -21.0,
                    "5": -6.5,
                    "6": -29.0,
                    "7": 7.5,
                    "8": -7.0
                  },
                  "by_seed": {
                    "8": -6.333333333333333,
                    "9": -4.0
                  },
                  "mean": -5.166666666666667
                },
                "within_correct_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -21.5,
                    "1": 4.0,
                    "2": 2.0,
                    "3": -2.0,
                    "4": 99.5,
                    "5": 1.5,
                    "6": -3.0,
                    "7": -7.5,
                    "8": 0.5
                  },
                  "by_seed": {
                    "8": 22.555555555555557,
                    "9": -6.222222222222222
                  },
                  "mean": 8.166666666666666
                },
                "within_correct_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.0,
                    "1": -11.0,
                    "2": 11.5,
                    "3": -12.5,
                    "4": 75.5,
                    "5": -10.5,
                    "6": -10.0,
                    "7": 8.0,
                    "8": 28.0
                  },
                  "by_seed": {
                    "8": 22.666666666666668,
                    "9": -2.0
                  },
                  "mean": 10.333333333333334
                },
                "within_correct_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.5,
                    "1": 8.0,
                    "2": 4.5,
                    "3": -13.0,
                    "4": 103.5,
                    "5": 0.0,
                    "6": -2.5,
                    "7": -0.5,
                    "8": 15.0
                  },
                  "by_seed": {
                    "8": 22.555555555555557,
                    "9": 2.888888888888889
                  },
                  "mean": 12.722222222222221
                },
                "within_correct_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 21.0,
                    "1": 4.0,
                    "2": 2.5,
                    "3": -11.0,
                    "4": 4.0,
                    "5": -1.5,
                    "6": 0.5,
                    "7": 7.0,
                    "8": 14.5
                  },
                  "by_seed": {
                    "8": 0.0,
                    "9": 9.11111111111111
                  },
                  "mean": 4.555555555555555
                },
                "within_correct_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 21.5,
                    "1": 4.0,
                    "2": 3.5,
                    "3": -12.5,
                    "4": 5.0,
                    "5": 10.5,
                    "6": 1.0,
                    "7": -4.5,
                    "8": 8.5
                  },
                  "by_seed": {
                    "8": 2.111111111111111,
                    "9": 6.111111111111111
                  },
                  "mean": 4.111111111111111
                },
                "within_correct_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -14.5,
                    "1": 19.0,
                    "2": -7.0,
                    "3": -0.5,
                    "4": 28.0,
                    "5": 10.5,
                    "6": 7.5,
                    "7": -8.5,
                    "8": -13.0
                  },
                  "by_seed": {
                    "8": -0.1111111111111111,
                    "9": 4.888888888888889
                  },
                  "mean": 2.388888888888889
                },
                "within_errors_saved_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -14.5,
                    "1": 2.5,
                    "2": 3.0,
                    "3": -7.5,
                    "4": 63.0,
                    "5": 6.0,
                    "6": 1.0,
                    "7": -0.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "8": 14.88888888888889,
                    "9": -2.888888888888889
                  },
                  "mean": 6.0
                },
                "within_errors_saved_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 7.5,
                    "1": 7.5,
                    "2": 9.0,
                    "3": 0.0,
                    "4": 30.0,
                    "5": -3.5,
                    "6": -0.5,
                    "7": 8.0,
                    "8": 20.0
                  },
                  "by_seed": {
                    "8": 14.555555555555555,
                    "9": 2.7777777777777777
                  },
                  "mean": 8.666666666666666
                },
                "within_errors_saved_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.5,
                    "1": 5.5,
                    "2": 6.5,
                    "3": -9.0,
                    "4": 52.5,
                    "5": 4.0,
                    "6": 0.0,
                    "7": 1.0,
                    "8": 9.0
                  },
                  "by_seed": {
                    "8": 12.777777777777779,
                    "9": 2.5555555555555554
                  },
                  "mean": 7.666666666666667
                },
                "within_errors_saved_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.0,
                    "1": 3.0,
                    "2": 3.5,
                    "3": -1.5,
                    "4": -10.5,
                    "5": -2.0,
                    "6": -1.0,
                    "7": 1.5,
                    "8": 8.0
                  },
                  "by_seed": {
                    "8": -2.111111111111111,
                    "9": 5.444444444444445
                  },
                  "mean": 1.6666666666666667
                },
                "within_errors_saved_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 19.0,
                    "1": 10.0,
                    "2": 2.0,
                    "3": -6.0,
                    "4": -2.0,
                    "5": 5.5,
                    "6": 1.0,
                    "7": -0.5,
                    "8": 3.0
                  },
                  "by_seed": {
                    "8": 2.888888888888889,
                    "9": 4.222222222222222
                  },
                  "mean": 3.5555555555555554
                },
                "within_errors_saved_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -8.0,
                    "1": -2.0,
                    "2": -2.5,
                    "3": -9.0,
                    "4": 22.5,
                    "5": 7.5,
                    "6": 0.5,
                    "7": -7.0,
                    "8": -11.0
                  },
                  "by_seed": {
                    "8": -1.7777777777777777,
                    "9": -0.2222222222222222
                  },
                  "mean": -1.0
                }
              },
              "selection_or_promotion": false
            }
          },
          "fit_count": 90,
          "fit_seal_sha256": "009fb9c11951f0b192c4387b921d5512bbeccea9600aea87a2d0065c44cb6c65",
          "hosts_sha256": "31e4f6c1f0f56952cb5337a33a6634c2ae2fb3bde8d758d796914dc7c10e5acf",
          "intake_proof": {
            "analysis_receipt_sha256": "0f6c4fdd008dcb2503e1d5c0179d5036adfdb37ef5326f59f20a8a86f19ae43f",
            "artifact_manifest_sha256": "96a4317e439b5e6bb569db1bddf07c3c7af44c3abe5858d657a4aae295baa9ee",
            "contract_sha256": "0ed5a269ffbd23153e16072b428c6b0c7d45f77800571bc253613d9d04be5606",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1",
            "transaction_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-tx",
            "transfer_bytes": 28361203,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-factorial-supervision-001-v1",
          "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "M4",
              "outer": 8,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 90,
              "seed": 9,
              "source_only_shadow_epoch": 85,
              "task_id": "fit-M4-BNCI2014001-seed9-outer8"
            }
          ],
          "transaction_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "STOP_NO_WHOLE_UTILITY",
        "round_id": "mvcnet-factorial-supervision-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-factorial-supervision-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-factorial-supervision-001-v1",
      "round_id": "mvcnet-factorial-supervision-001-v1",
      "run": {
        "bundle_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 60.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 185,
        "recorded_at": "2026-12-21T10:36:52.326930+00:00",
        "round_id": "mvcnet-factorial-supervision-001-v1",
        "run_prefix": "2026-12-21_mvcnet_factorial_supervision_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-21T10:38:27.091375+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-21T10:38:44.143209+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T10:39:24.870534+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0ed5a269ffbd23153e16072b428c6b0c7d45f77800571bc253613d9d04be5606",
                "execution_seconds": 25.285964488983154,
                "queue_seconds": 12.55201506614685,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 37.837979555130005
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T14:14:22.496810+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "0ed5a269ffbd23153e16072b428c6b0c7d45f77800571bc253613d9d04be5606",
                "execution_seconds": 6580.882040739059,
                "queue_seconds": 27.94720482826233,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6608.829245567322
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-21T14:19:33.480880+00:00",
            "result": {
              "analysis_receipt_sha256": "0f6c4fdd008dcb2503e1d5c0179d5036adfdb37ef5326f59f20a8a86f19ae43f",
              "artifact_manifest_sha256": "96a4317e439b5e6bb569db1bddf07c3c7af44c3abe5858d657a4aae295baa9ee",
              "contract_sha256": "0ed5a269ffbd23153e16072b428c6b0c7d45f77800571bc253613d9d04be5606",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-full-w1",
              "transaction_id": "2026-12-21_mvcnet_factorial_supervision_001_lab10-tx",
              "transfer_bytes": 28361203,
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
        "mvcnet_reflection_factor_analysis": {
          "arm_pass": {
            "R": false
          },
          "check_count": 90,
          "contract_sha256": "ffc16419d8fe6bfbe6135d288a7196a1094db4cf8ed27be8da434da85a36659d",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "C": 59.654706790123456,
                "M4": 59.92476851851852,
                "P": 58.757716049382715,
                "R": 60.551697530864196,
                "T": 58.47800925925926
              },
              "arm_pass": {
                "R": false
              },
              "contrasts_pp": {
                "C-M4": {
                  "by_person": {
                    "0": 1.7361111111111112,
                    "1": -0.8680555555555556,
                    "2": -1.8229166666666667,
                    "3": -2.170138888888889,
                    "4": 0.9548611111111112,
                    "5": -0.08680555555555555,
                    "6": -2.0833333333333335,
                    "7": 1.4756944444444444,
                    "8": 0.4340277777777778
                  },
                  "by_seed": {
                    "10": 0.4243827160493827,
                    "11": -0.9645061728395061
                  },
                  "largest_gain_person": 0,
                  "mean": -0.2700617283950617,
                  "mean_excluding_largest_gain_person": -0.5208333333333334,
                  "new_correct": 417,
                  "new_wrong": 445
                },
                "P-C": {
                  "by_person": {
                    "0": 3.3854166666666665,
                    "1": -4.166666666666667,
                    "2": 3.298611111111111,
                    "3": 0.6076388888888888,
                    "4": -6.597222222222222,
                    "5": -4.079861111111111,
                    "6": -6.163194444444445,
                    "7": 1.9097222222222223,
                    "8": 3.732638888888889
                  },
                  "by_seed": {
                    "10": -1.408179012345679,
                    "11": -0.38580246913580246
                  },
                  "largest_gain_person": 8,
                  "mean": -0.8969907407407407,
                  "mean_excluding_largest_gain_person": -1.4756944444444444,
                  "new_correct": 794,
                  "new_wrong": 887
                },
                "P-M4": {
                  "by_person": {
                    "0": 5.121527777777778,
                    "1": -5.034722222222222,
                    "2": 1.4756944444444444,
                    "3": -1.5625,
                    "4": -5.642361111111111,
                    "5": -4.166666666666667,
                    "6": -8.246527777777779,
                    "7": 3.3854166666666665,
                    "8": 4.166666666666667
                  },
                  "by_seed": {
                    "10": -0.9837962962962963,
                    "11": -1.3503086419753085
                  },
                  "largest_gain_person": 0,
                  "mean": -1.1670524691358024,
                  "mean_excluding_largest_gain_person": -1.953125,
                  "new_correct": 806,
                  "new_wrong": 927
                },
                "P-T": {
                  "by_person": {
                    "0": 2.2569444444444446,
                    "1": 1.3020833333333333,
                    "2": 0.4340277777777778,
                    "3": 1.6493055555555556,
                    "4": -0.9548611111111112,
                    "5": -1.0416666666666667,
                    "6": -3.3854166666666665,
                    "7": 1.1284722222222223,
                    "8": 1.1284722222222223
                  },
                  "by_seed": {
                    "10": 0.0,
                    "11": 0.5594135802469136
                  },
                  "largest_gain_person": 0,
                  "mean": 0.2797067901234568,
                  "mean_excluding_largest_gain_person": 0.032552083333333336,
                  "new_correct": 593,
                  "new_wrong": 564
                },
                "R-C": {
                  "by_person": {
                    "0": -1.2152777777777777,
                    "1": 0.2604166666666667,
                    "2": 4.079861111111111,
                    "3": 2.4305555555555554,
                    "4": -1.9097222222222223,
                    "5": 1.0416666666666667,
                    "6": 1.9965277777777777,
                    "7": 0.4340277777777778,
                    "8": 0.9548611111111112
                  },
                  "by_seed": {
                    "10": -0.5208333333333334,
                    "11": 2.314814814814815
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": true,
                    "minimum": true,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 2,
                  "leave_one_out_pp": {
                    "0": 1.1610243055555556,
                    "1": 0.9765625,
                    "2": 0.4991319444444444,
                    "3": 0.7052951388888888,
                    "4": 1.2478298611111112,
                    "5": 0.87890625,
                    "6": 0.7595486111111112,
                    "7": 0.9548611111111112,
                    "8": 0.8897569444444444
                  },
                  "mean": 0.8969907407407407,
                  "mean_excluding_largest_gain_person": 0.4991319444444444,
                  "new_correct": 584,
                  "new_wrong": 491,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.22183641975308632,
                    2.035108024691358
                  ],
                  "threshold_pp": 0.6
                },
                "R-M4": {
                  "by_person": {
                    "0": 0.5208333333333334,
                    "1": -0.6076388888888888,
                    "2": 2.2569444444444446,
                    "3": 0.2604166666666667,
                    "4": -0.9548611111111112,
                    "5": 0.9548611111111112,
                    "6": -0.08680555555555555,
                    "7": 1.9097222222222223,
                    "8": 1.3888888888888888
                  },
                  "by_seed": {
                    "10": -0.09645061728395062,
                    "11": 1.3503086419753085
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": true,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 2,
                  "leave_one_out_pp": {
                    "0": 0.6401909722222222,
                    "1": 0.78125,
                    "2": 0.4231770833333333,
                    "3": 0.6727430555555556,
                    "4": 0.8246527777777778,
                    "5": 0.5859375,
                    "6": 0.7161458333333334,
                    "7": 0.4665798611111111,
                    "8": 0.5316840277777778
                  },
                  "mean": 0.626929012345679,
                  "mean_excluding_largest_gain_person": 0.4231770833333333,
                  "new_correct": 596,
                  "new_wrong": 531,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.04822530864197532,
                    1.3117283950617284
                  ],
                  "threshold_pp": 1.0
                },
                "R-P": {
                  "by_person": {
                    "0": -4.600694444444445,
                    "1": 4.427083333333333,
                    "2": 0.78125,
                    "3": 1.8229166666666667,
                    "4": 4.6875,
                    "5": 5.121527777777778,
                    "6": 8.159722222222221,
                    "7": -1.4756944444444444,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "10": 0.8873456790123457,
                    "11": 2.700617283950617
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": true,
                    "minimum": true,
                    "seed_positive": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 6,
                  "leave_one_out_pp": {
                    "0": 2.5933159722222223,
                    "1": 1.46484375,
                    "2": 1.9205729166666667,
                    "3": 1.7903645833333333,
                    "4": 1.4322916666666667,
                    "5": 1.3780381944444444,
                    "6": 0.9982638888888888,
                    "7": 2.2026909722222223,
                    "8": 2.365451388888889
                  },
                  "mean": 1.7939814814814814,
                  "mean_excluding_largest_gain_person": 0.9982638888888888,
                  "new_correct": 861,
                  "new_wrong": 675,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.80054012345679,
                    4.349922839506172
                  ],
                  "threshold_pp": 0.0
                },
                "R-T": {
                  "by_person": {
                    "0": -2.34375,
                    "1": 5.729166666666667,
                    "2": 1.2152777777777777,
                    "3": 3.4722222222222223,
                    "4": 3.732638888888889,
                    "5": 4.079861111111111,
                    "6": 4.774305555555555,
                    "7": -0.3472222222222222,
                    "8": -1.6493055555555556
                  },
                  "by_seed": {
                    "10": 0.8873456790123457,
                    "11": 3.260030864197531
                  },
                  "largest_gain_person": 1,
                  "mean": 2.0736882716049383,
                  "mean_excluding_largest_gain_person": 1.6167534722222223,
                  "new_correct": 882,
                  "new_wrong": 667
                },
                "T-C": {
                  "by_person": {
                    "0": 1.1284722222222223,
                    "1": -5.46875,
                    "2": 2.8645833333333335,
                    "3": -1.0416666666666667,
                    "4": -5.642361111111111,
                    "5": -3.0381944444444446,
                    "6": -2.7777777777777777,
                    "7": 0.78125,
                    "8": 2.6041666666666665
                  },
                  "by_seed": {
                    "10": -1.408179012345679,
                    "11": -0.9452160493827161
                  },
                  "largest_gain_person": 2,
                  "mean": -1.1766975308641976,
                  "mean_excluding_largest_gain_person": -1.6818576388888888,
                  "new_correct": 685,
                  "new_wrong": 807
                },
                "T-M4": {
                  "by_person": {
                    "0": 2.8645833333333335,
                    "1": -6.336805555555555,
                    "2": 1.0416666666666667,
                    "3": -3.2118055555555554,
                    "4": -4.6875,
                    "5": -3.125,
                    "6": -4.861111111111111,
                    "7": 2.2569444444444446,
                    "8": 3.0381944444444446
                  },
                  "by_seed": {
                    "10": -0.9837962962962963,
                    "11": -1.9097222222222223
                  },
                  "largest_gain_person": 8,
                  "mean": -1.4467592592592593,
                  "mean_excluding_largest_gain_person": -2.0073784722222223,
                  "new_correct": 688,
                  "new_wrong": 838
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "C": {
                  "median_seconds": 743.912,
                  "observed_without_contention": 0
                },
                "M4": {
                  "median_seconds": 586.401,
                  "observed_without_contention": 3
                },
                "P": {
                  "median_seconds": 687.6859999999999,
                  "observed_without_contention": 0
                },
                "R": {
                  "median_seconds": 717.2635,
                  "observed_without_contention": 0
                },
                "T": {
                  "median_seconds": 648.883,
                  "observed_without_contention": 0
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "source_probes": {
                  "fit-C-BNCI2014001-seed10-outer0": [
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
                        8.831759606057926,
                        2.5515798053601504,
                        8.859037077653891,
                        4.0759852563932295
                      ],
                      "head_grad_cos": [
                        0.5904599511508846,
                        0.605642025056811,
                        0.6259473516406668
                      ],
                      "loss_by_route": [
                        1.4066048860549927,
                        1.4209487438201904,
                        1.3993525505065918,
                        1.3933119773864746
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010281104128807783,
                        0.009686262346804142,
                        0.009725490817800164,
                        0.010033216793090105
                      ]
                    },
                    {
                      "affine_l2": [
                        0.25633344054222107,
                        0.28581875562667847,
                        0.281023234128952
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03432025387883186,
                        0.040909960865974426,
                        0.0373697467148304
                      ],
                      "group_within_grad_l2": [
                        4.206012902650208,
                        1.8103640836705093,
                        9.279615733435028,
                        2.8128179038090293
                      ],
                      "head_grad_cos": [
                        0.4962356681262952,
                        0.45805268842094804,
                        0.436724842262721
                      ],
                      "loss_by_route": [
                        1.0718615055084229,
                        1.0925788879394531,
                        1.0541934967041016,
                        1.0393692255020142
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012604841263964772,
                        0.011081401724368334,
                        0.011476792162284255,
                        0.012944588670507073
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7424883246421814,
                        0.7296202778816223,
                        0.7267306447029114
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.061292704194784164,
                        0.04967235401272774,
                        0.049875617027282715
                      ],
                      "group_within_grad_l2": [
                        10.506092764909988,
                        1.7681039293230927,
                        8.643339900552938,
                        1.700155825602833
                      ],
                      "head_grad_cos": [
                        0.4110481754677644,
                        0.38925262324197185,
                        0.47508056009507404
                      ],
                      "loss_by_route": [
                        0.7817543745040894,
                        0.790429949760437,
                        0.8102067112922668,
                        0.8490272760391235
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014807248066063039,
                        0.012252167565748096,
                        0.014766997657716274,
                        0.014673472614958882
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9042046070098877,
                        0.8388558626174927,
                        0.9945441484451294
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05417368933558464,
                        0.05601237714290619,
                        0.04486062005162239
                      ],
                      "group_within_grad_l2": [
                        9.353223539066619,
                        2.451642011796505,
                        9.64920684012841,
                        1.1581077154041213
                      ],
                      "head_grad_cos": [
                        0.4890409230346246,
                        0.5161158002363724,
                        0.5081644184566732
                      ],
                      "loss_by_route": [
                        0.7731800079345703,
                        0.6393477916717529,
                        0.8825534582138062,
                        0.7620042562484741
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015495061496039852,
                        0.013625698746182024,
                        0.015610248417942785,
                        0.015417774927300343
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed10-outer1": [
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
                        8.65934935780093,
                        2.5332612891935655,
                        8.993771649922207,
                        4.071171447992629
                      ],
                      "head_grad_cos": [
                        0.5925203993956989,
                        0.6059708110128323,
                        0.6260295949614547
                      ],
                      "loss_by_route": [
                        1.4077296257019043,
                        1.4227356910705566,
                        1.3953773975372314,
                        1.3908787965774536
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010280290618538857,
                        0.009683364070951939,
                        0.009723732247948647,
                        0.010029615368694067
                      ]
                    },
                    {
                      "affine_l2": [
                        0.26217925548553467,
                        0.27100223302841187,
                        0.2451115846633911
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03373796492815018,
                        0.03703765943646431,
                        0.03429403528571129
                      ],
                      "group_within_grad_l2": [
                        3.91354585582042,
                        2.095449290375461,
                        7.60661946111962,
                        2.8956023713445003
                      ],
                      "head_grad_cos": [
                        0.5380723805310735,
                        0.48052775975227624,
                        0.4304669472136936
                      ],
                      "loss_by_route": [
                        1.0392487049102783,
                        1.0536609888076782,
                        1.0607812404632568,
                        1.0182294845581055
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013200609188061208,
                        0.01175031834281981,
                        0.012400296051055193,
                        0.01186295342631638
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6563551425933838,
                        0.7327151894569397,
                        0.7180730104446411
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05737302079796791,
                        0.044141169637441635,
                        0.05115377530455589
                      ],
                      "group_within_grad_l2": [
                        6.233243561718643,
                        1.8930446436393995,
                        7.333229721060464,
                        1.809957565732731
                      ],
                      "head_grad_cos": [
                        0.35835921117057956,
                        0.49446367800239827,
                        0.4575931105932991
                      ],
                      "loss_by_route": [
                        0.7176151275634766,
                        0.6480001211166382,
                        0.6899731159210205,
                        0.7549552321434021
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014055526815354824,
                        0.013050193025264889,
                        0.012735174037516117,
                        0.014158172998577356
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8010460138320923,
                        0.7124855518341064,
                        0.9060314893722534
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05402373522520065,
                        0.044966213405132294,
                        0.04693426191806793
                      ],
                      "group_within_grad_l2": [
                        11.37066837261996,
                        2.2244090509473344,
                        8.192836811389396,
                        0.9924533576795488
                      ],
                      "head_grad_cos": [
                        0.13812795958876492,
                        0.23852141502830848,
                        0.18503465403106406
                      ],
                      "loss_by_route": [
                        0.6184298992156982,
                        0.5074083209037781,
                        0.6161704063415527,
                        0.6095752716064453
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015410101041197775,
                        0.013411439838819206,
                        0.01498755162394616,
                        0.01508901477791369
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed10-outer2": [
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
                        9.029543211313728,
                        2.457013844816634,
                        8.419837600755834,
                        3.7934675387844075
                      ],
                      "head_grad_cos": [
                        0.5551237170139386,
                        0.5723005865126098,
                        0.593441244952243
                      ],
                      "loss_by_route": [
                        1.4062111377716064,
                        1.4180458784103394,
                        1.3908629417419434,
                        1.3856525421142578
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010326874442398548,
                        0.00956960511393845,
                        0.009740142151713371,
                        0.009932124055922031
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2742682993412018,
                        0.2663235664367676,
                        0.25413674116134644
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03843626752495766,
                        0.03528403118252754,
                        0.03452075272798538
                      ],
                      "group_within_grad_l2": [
                        4.707112333527843,
                        2.0791653420673555,
                        7.113877209188524,
                        2.784727540894599
                      ],
                      "head_grad_cos": [
                        0.5254379958366482,
                        0.4384065967138874,
                        0.42553208783007895
                      ],
                      "loss_by_route": [
                        1.1130682229995728,
                        1.0758997201919556,
                        1.1034092903137207,
                        1.1305688619613647
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011436441214755177,
                        0.01157919317483902,
                        0.011887874454259872,
                        0.012152370531111956
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7640427350997925,
                        0.822342574596405,
                        0.7458899021148682
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05435333773493767,
                        0.04755193367600441,
                        0.06551654636859894
                      ],
                      "group_within_grad_l2": [
                        6.274034104043262,
                        1.4534696210704794,
                        7.700084796884089,
                        1.869436464014819
                      ],
                      "head_grad_cos": [
                        0.47323078404726376,
                        0.5371877336567082,
                        0.4689597119524641
                      ],
                      "loss_by_route": [
                        0.6820975542068481,
                        0.6666315197944641,
                        0.7108689546585083,
                        0.7659517526626587
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01511891550035216,
                        0.014275482881203061,
                        0.011770059369155206,
                        0.01267285249195993
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8959736824035645,
                        0.9095717072486877,
                        0.9059798717498779
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0456036776304245,
                        0.044336579740047455,
                        0.044739432632923126
                      ],
                      "group_within_grad_l2": [
                        9.380290047846035,
                        2.3176303584267077,
                        8.318902160963356,
                        0.9974572572260159
                      ],
                      "head_grad_cos": [
                        0.22164588995460208,
                        0.6819620976659937,
                        0.6126562626830305
                      ],
                      "loss_by_route": [
                        0.8311607837677002,
                        0.6877117156982422,
                        0.7944701910018921,
                        0.8182066679000854
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01521881981898332,
                        0.012818139279261231,
                        0.01538072456848738,
                        0.015580829607241498
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed10-outer3": [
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
                        8.703490747569816,
                        2.377989094218216,
                        8.225564487858978,
                        3.4391875833496814
                      ],
                      "head_grad_cos": [
                        0.5074407036129563,
                        0.5358256658916427,
                        0.559403298018657
                      ],
                      "loss_by_route": [
                        1.4238133430480957,
                        1.4293252229690552,
                        1.382315993309021,
                        1.38725745677948
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010335048427805305,
                        0.00964329275302589,
                        0.009705947013571858,
                        0.009865921689197421
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2507244348526001,
                        0.2742091119289398,
                        0.25531813502311707
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03684791922569275,
                        0.03428759053349495,
                        0.0352628268301487
                      ],
                      "group_within_grad_l2": [
                        5.223690595469957,
                        1.8614774710313042,
                        6.853140438660402,
                        2.439662287620263
                      ],
                      "head_grad_cos": [
                        0.4356054082699806,
                        0.37210338361750006,
                        0.4125376529001374
                      ],
                      "loss_by_route": [
                        0.9976210594177246,
                        0.9652706384658813,
                        1.0443518161773682,
                        0.9569627642631531
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011676955968141556,
                        0.012272583087906241,
                        0.012077477760612965,
                        0.01204175828024745
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9486408233642578,
                        0.80645751953125,
                        0.8045121431350708
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06114837899804115,
                        0.05619712918996811,
                        0.06628240644931793
                      ],
                      "group_within_grad_l2": [
                        6.898957569574748,
                        1.523110891985083,
                        6.790624689438902,
                        1.546698823331934
                      ],
                      "head_grad_cos": [
                        0.38836054591019653,
                        0.45260433905973996,
                        0.4737763829835111
                      ],
                      "loss_by_route": [
                        0.6081246137619019,
                        0.5665629506111145,
                        0.67838054895401,
                        0.7105699181556702
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01335359810036607,
                        0.013486872128851246,
                        0.011652812594547868,
                        0.013589372858405113
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8383784294128418,
                        0.917778730392456,
                        0.9147650599479675
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05697982758283615,
                        0.0496651753783226,
                        0.048312630504369736
                      ],
                      "group_within_grad_l2": [
                        10.66542955099358,
                        2.5553296843266518,
                        7.920346776501877,
                        1.1205445950657051
                      ],
                      "head_grad_cos": [
                        0.25421521386820684,
                        0.5924593617580591,
                        0.5639178210408964
                      ],
                      "loss_by_route": [
                        0.8659166097640991,
                        0.739352285861969,
                        0.7784378528594971,
                        0.8079475164413452
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015578482336422894,
                        0.015092142541107023,
                        0.014251474032789702,
                        0.015159607439500178
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed10-outer4": [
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
                        7.693092903106087,
                        2.5423497153592507,
                        7.859936730254348,
                        3.1753996192178002
                      ],
                      "head_grad_cos": [
                        0.49359490268191264,
                        0.5314104554643413,
                        0.5437615703145254
                      ],
                      "loss_by_route": [
                        1.4251465797424316,
                        1.4275870323181152,
                        1.3870880603790283,
                        1.3862873315811157
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010220097610726953,
                        0.00978811178356409,
                        0.009663200937211514,
                        0.009858043864369392
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2795005440711975,
                        0.29533398151397705,
                        0.2500004768371582
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.036966945976018906,
                        0.03510241582989693,
                        0.03228210285305977
                      ],
                      "group_within_grad_l2": [
                        5.086941328257115,
                        1.6927936729648312,
                        7.137144143907345,
                        2.550159616940352
                      ],
                      "head_grad_cos": [
                        0.433207000123505,
                        0.40509261691906445,
                        0.40189481258973775
                      ],
                      "loss_by_route": [
                        1.0367367267608643,
                        1.025169849395752,
                        1.0893847942352295,
                        1.0141892433166504
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011459080968052149,
                        0.010858799098059535,
                        0.01140672096516937,
                        0.011051029898226261
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7952340841293335,
                        0.856052815914154,
                        0.8645777702331543
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0535198338329792,
                        0.06173112615942955,
                        0.057776402682065964
                      ],
                      "group_within_grad_l2": [
                        6.780845314175405,
                        1.285396817104542,
                        7.362773515354637,
                        2.058510472716168
                      ],
                      "head_grad_cos": [
                        0.4776880964563203,
                        0.5474760696210648,
                        0.5240769750119229
                      ],
                      "loss_by_route": [
                        0.6906571388244629,
                        0.6529554128646851,
                        0.7496331930160522,
                        0.6484081745147705
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014880740149237681,
                        0.01527752517722547,
                        0.013678513118065894,
                        0.013282828964293003
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8836034536361694,
                        1.0046756267547607,
                        0.9229379296302795
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05103059113025665,
                        0.04503300040960312,
                        0.039575278759002686
                      ],
                      "group_within_grad_l2": [
                        9.922232821820499,
                        2.760002561691162,
                        9.75684612814015,
                        1.2503349910211041
                      ],
                      "head_grad_cos": [
                        0.5536861269984658,
                        0.6228339200894881,
                        0.6723592145174915
                      ],
                      "loss_by_route": [
                        0.8824827075004578,
                        0.7488826513290405,
                        0.857909083366394,
                        0.8463548421859741
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015593836880333722,
                        0.012877922505140305,
                        0.014559608066747387,
                        0.015604446482029743
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed10-outer5": [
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
                        7.071208912537277,
                        2.5522208475552493,
                        8.514424725266489,
                        3.4530195721447647
                      ],
                      "head_grad_cos": [
                        0.5119591646865034,
                        0.5535738545137338,
                        0.5630764708634246
                      ],
                      "loss_by_route": [
                        1.4377021789550781,
                        1.4343388080596924,
                        1.387052059173584,
                        1.3874143362045288
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010399538790807128,
                        0.009940664051100612,
                        0.009803763590753078,
                        0.010003467556089163
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2521818280220032,
                        0.3016887605190277,
                        0.24959561228752136
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03389661759138107,
                        0.03608482703566551,
                        0.030572503805160522
                      ],
                      "group_within_grad_l2": [
                        5.115371754805575,
                        1.7998285157215375,
                        7.961892197738806,
                        3.7365147980778124
                      ],
                      "head_grad_cos": [
                        0.606426494537503,
                        0.5877706344459077,
                        0.5508054999293541
                      ],
                      "loss_by_route": [
                        1.0716969966888428,
                        1.0990747213363647,
                        1.1239737272262573,
                        1.0684435367584229
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011894195340573788,
                        0.01234078174456954,
                        0.011557930149137974,
                        0.011043670703656971
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9132168292999268,
                        0.8355532288551331,
                        0.8412741422653198
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05851338058710098,
                        0.05487702041864395,
                        0.05863306671380997
                      ],
                      "group_within_grad_l2": [
                        7.659681521169821,
                        1.8294348795356867,
                        8.648739279941141,
                        1.489492780589963
                      ],
                      "head_grad_cos": [
                        0.3328176561443891,
                        0.44175352778516863,
                        0.3743313923195559
                      ],
                      "loss_by_route": [
                        0.584581732749939,
                        0.6244341135025024,
                        0.6187117695808411,
                        0.6507768630981445
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01505521184844838,
                        0.013244704854614042,
                        0.012581151677295566,
                        0.012079131323844194
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8825546503067017,
                        0.8039513230323792,
                        0.8433220982551575
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05001059174537659,
                        0.047900449484586716,
                        0.04666046425700188
                      ],
                      "group_within_grad_l2": [
                        11.703958203597342,
                        2.7101192687731914,
                        9.83989685894888,
                        1.011603891543541
                      ],
                      "head_grad_cos": [
                        0.40243984175936,
                        0.5157066786348232,
                        0.6039034790807336
                      ],
                      "loss_by_route": [
                        0.756801962852478,
                        0.7835584878921509,
                        0.8271998167037964,
                        0.8404762148857117
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013013319145102287,
                        0.015447767426014725,
                        0.015140285482630134,
                        0.015447182900516054
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed10-outer6": [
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
                        6.333863122239928,
                        2.48685119144688,
                        8.249546683019881,
                        3.2228183883847326
                      ],
                      "head_grad_cos": [
                        0.49763919897503445,
                        0.5393116160981208,
                        0.5598931838804273
                      ],
                      "loss_by_route": [
                        1.4249439239501953,
                        1.435551643371582,
                        1.3910136222839355,
                        1.393475890159607
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010294978972524405,
                        0.00987228355370462,
                        0.010349129792302847,
                        0.009955012472346425
                      ]
                    },
                    {
                      "affine_l2": [
                        0.229974627494812,
                        0.2979593575000763,
                        0.23742669820785522
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.028791189193725586,
                        0.03475766256451607,
                        0.031757064163684845
                      ],
                      "group_within_grad_l2": [
                        5.673908125320443,
                        2.575736836085524,
                        8.765195328047973,
                        3.7785528195213973
                      ],
                      "head_grad_cos": [
                        0.6182248138111377,
                        0.6102138737041298,
                        0.6006931006829255
                      ],
                      "loss_by_route": [
                        1.1492493152618408,
                        1.1372215747833252,
                        1.2100138664245605,
                        1.1758100986480713
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013422164251096547,
                        0.014048549928702414,
                        0.014136069570668042,
                        0.01232626847922802
                      ]
                    },
                    {
                      "affine_l2": [
                        0.841349184513092,
                        0.77130526304245,
                        0.7956838011741638
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06652157008647919,
                        0.06366710364818573,
                        0.06303223967552185
                      ],
                      "group_within_grad_l2": [
                        8.938127516735118,
                        1.7064123617645899,
                        9.514218785362372,
                        1.4594851982599832
                      ],
                      "head_grad_cos": [
                        0.22317231392722472,
                        0.38374554907769753,
                        0.3050088425160163
                      ],
                      "loss_by_route": [
                        0.7001509666442871,
                        0.6964357495307922,
                        0.7479972839355469,
                        0.6320087909698486
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.015107133249330218,
                        0.014357434585690498,
                        0.01399307674728334,
                        0.011888934532180429
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8300756216049194,
                        0.7911593317985535,
                        0.7210856676101685
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05740620195865631,
                        0.04899251088500023,
                        0.047112878412008286
                      ],
                      "group_within_grad_l2": [
                        8.872794274694458,
                        2.2077807784101484,
                        10.447890332935083,
                        1.5559671274853932
                      ],
                      "head_grad_cos": [
                        0.570527117943855,
                        0.4290296174353708,
                        0.5383227413817817
                      ],
                      "loss_by_route": [
                        0.9357057809829712,
                        0.9028744697570801,
                        0.8699629902839661,
                        0.9176672697067261
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01511105522509183,
                        0.015243157850720168,
                        0.013636941766890232,
                        0.015160107519477606
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed10-outer7": [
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
                        6.2145519046360045,
                        2.368987962091351,
                        8.4977376255664,
                        2.950856931038139
                      ],
                      "head_grad_cos": [
                        0.4325187008277751,
                        0.4880324511440992,
                        0.4970610470505553
                      ],
                      "loss_by_route": [
                        1.4355762004852295,
                        1.437731385231018,
                        1.399092674255371,
                        1.3957087993621826
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010307417251169682,
                        0.010011185193434358,
                        0.010367191629484296,
                        0.010108048329129815
                      ]
                    },
                    {
                      "affine_l2": [
                        0.26104438304901123,
                        0.30548378825187683,
                        0.24376033246517181
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03335583209991455,
                        0.03900671377778053,
                        0.03427302837371826
                      ],
                      "group_within_grad_l2": [
                        5.892808920545527,
                        2.6355545028787413,
                        7.14300950563804,
                        3.04511399710353
                      ],
                      "head_grad_cos": [
                        0.5616378416576627,
                        0.501380465119993,
                        0.5248721663800806
                      ],
                      "loss_by_route": [
                        1.1437650918960571,
                        1.132348895072937,
                        1.2204957008361816,
                        1.1685819625854492
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014204832550603896,
                        0.013824135676259175,
                        0.014433845819439739,
                        0.013674548536073416
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8052021265029907,
                        0.7178323864936829,
                        0.7888186573982239
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05703790485858917,
                        0.04698643088340759,
                        0.051470156759023666
                      ],
                      "group_within_grad_l2": [
                        7.630727909125124,
                        1.5159261155801225,
                        8.998625080214758,
                        1.4466566020334442
                      ],
                      "head_grad_cos": [
                        0.38285898299083176,
                        0.3816928608922202,
                        0.36631489720097876
                      ],
                      "loss_by_route": [
                        0.6637792587280273,
                        0.7246494889259338,
                        0.6524266004562378,
                        0.6403058767318726
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013355627772398293,
                        0.014017700537806377,
                        0.012516044080257416,
                        0.01419988356065005
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7421251535415649,
                        0.7867239117622375,
                        0.9333046674728394
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.047761593014001846,
                        0.04405417665839195,
                        0.04899274930357933
                      ],
                      "group_within_grad_l2": [
                        7.300124577516388,
                        1.7152378200554401,
                        8.983849336987799,
                        1.0959035655014422
                      ],
                      "head_grad_cos": [
                        0.47629830029477144,
                        0.5243753262461528,
                        0.4185161976905797
                      ],
                      "loss_by_route": [
                        0.7197552919387817,
                        0.8246959447860718,
                        0.8179599046707153,
                        0.8193809986114502
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012298265239223838,
                        0.01281779259443283,
                        0.013301105698701576,
                        0.014766997674863447
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed10-outer8": [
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
                        7.087832724513467,
                        2.440512326006756,
                        8.607323451199996,
                        2.6012200731196224
                      ],
                      "head_grad_cos": [
                        0.41087065128818256,
                        0.44375773244119326,
                        0.45822309099666997
                      ],
                      "loss_by_route": [
                        1.4338328838348389,
                        1.431374430656433,
                        1.3939236402511597,
                        1.3945214748382568
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01022650534287095,
                        0.010101110441610217,
                        0.01050517987459898,
                        0.01029026648029685
                      ]
                    },
                    {
                      "affine_l2": [
                        0.25548243522644043,
                        0.3052644431591034,
                        0.2591294050216675
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03385705128312111,
                        0.03251422569155693,
                        0.03442739322781563
                      ],
                      "group_within_grad_l2": [
                        6.1408903064929765,
                        2.7084000214910895,
                        10.227249003916919,
                        3.330962788649511
                      ],
                      "head_grad_cos": [
                        0.52706079618442,
                        0.5393047051463595,
                        0.5033165064598119
                      ],
                      "loss_by_route": [
                        1.1602524518966675,
                        1.138002634048462,
                        1.181584358215332,
                        1.1373910903930664
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01494000238017179,
                        0.014363736030645669,
                        0.014734921744093299,
                        0.013389746891334653
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8742038607597351,
                        0.862250566482544,
                        0.8699029684066772
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.057265978306531906,
                        0.05964777618646622,
                        0.06132373958826065
                      ],
                      "group_within_grad_l2": [
                        8.76916749084865,
                        1.4721746780283123,
                        7.92549133150884,
                        1.391271159643007
                      ],
                      "head_grad_cos": [
                        0.24035890648688912,
                        0.38094178369968,
                        0.32797733110628857
                      ],
                      "loss_by_route": [
                        0.6427290439605713,
                        0.6517698764801025,
                        0.6177084445953369,
                        0.6202722787857056
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014840824995189905,
                        0.014240751537727192,
                        0.01314837159588933,
                        0.013772892431006767
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9460347890853882,
                        0.8888259530067444,
                        0.9679954648017883
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05663584545254707,
                        0.04599437490105629,
                        0.04860362410545349
                      ],
                      "group_within_grad_l2": [
                        7.131808670769732,
                        1.2840633371173342,
                        7.31258840414429,
                        0.9964746551985361
                      ],
                      "head_grad_cos": [
                        0.3919318098536146,
                        0.4390717055823227,
                        0.4803511458769285
                      ],
                      "loss_by_route": [
                        0.7559090256690979,
                        0.877494215965271,
                        0.8930447101593018,
                        0.7904231548309326
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012829274055548012,
                        0.01367439585737884,
                        0.01414710923563689,
                        0.014422694686800241
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer0": [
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
                        4.810394165140151,
                        1.5494859253329059,
                        9.486843933539319,
                        2.146521700889654
                      ],
                      "head_grad_cos": [
                        0.2814283507435388,
                        0.29677735953181333,
                        0.21070789249369815
                      ],
                      "loss_by_route": [
                        1.3783221244812012,
                        1.4427168369293213,
                        1.3969268798828125,
                        1.3825221061706543
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009862875333055854,
                        0.010459149722009897,
                        0.01022425526753068,
                        0.010244545992463827
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2441188246011734,
                        0.24834153056144714,
                        0.2625901401042938
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.033426303416490555,
                        0.03726906701922417,
                        0.033438343554735184
                      ],
                      "group_within_grad_l2": [
                        4.808499504575741,
                        2.6827994336191936,
                        7.136701221407024,
                        3.138492412338486
                      ],
                      "head_grad_cos": [
                        0.4719364730974313,
                        0.46604545474519193,
                        0.4500663334142433
                      ],
                      "loss_by_route": [
                        1.2741271257400513,
                        1.1810052394866943,
                        1.2609050273895264,
                        1.1887434720993042
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01352789904922247,
                        0.014142365718726069,
                        0.013389539788477123,
                        0.013384382240474224
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8701039552688599,
                        0.8281161785125732,
                        0.6997663378715515
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05627136677503586,
                        0.05524679273366928,
                        0.050443775951862335
                      ],
                      "group_within_grad_l2": [
                        7.726784902720186,
                        1.332723515855077,
                        7.369800817970206,
                        1.9562742217110878
                      ],
                      "head_grad_cos": [
                        0.42495909924971575,
                        0.44472076114267234,
                        0.45935636204481906
                      ],
                      "loss_by_route": [
                        0.6105981469154358,
                        0.7020795941352844,
                        0.7166590690612793,
                        0.555683970451355
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013014153693802655,
                        0.01495184329132826,
                        0.011614618357270956,
                        0.010701051680371165
                      ]
                    },
                    {
                      "affine_l2": [
                        0.965176522731781,
                        0.8437244296073914,
                        0.8031128644943237
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06233997270464897,
                        0.06426113843917847,
                        0.05299268290400505
                      ],
                      "group_within_grad_l2": [
                        8.300528872510727,
                        1.4205919442324673,
                        11.103234477524415,
                        1.5853530776388716
                      ],
                      "head_grad_cos": [
                        0.3912144546886773,
                        0.42676458619908686,
                        0.35386852758594955
                      ],
                      "loss_by_route": [
                        0.8349030017852783,
                        0.7320317625999451,
                        0.8393473625183105,
                        0.7591580152511597
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015111304703168571,
                        0.013666025595739484,
                        0.015237676023389213,
                        0.014862789073958993
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer1": [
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
                        5.530435875181051,
                        1.7066902374879702,
                        8.802990174403634,
                        2.1978254294921795
                      ],
                      "head_grad_cos": [
                        0.30860512606330864,
                        0.3345218115124401,
                        0.23425828351765776
                      ],
                      "loss_by_route": [
                        1.3755686283111572,
                        1.4381206035614014,
                        1.4037744998931885,
                        1.3889168500900269
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010001993272453547,
                        0.010423978557810187,
                        0.010391036048531532,
                        0.01026654988527298
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2682788074016571,
                        0.27532538771629333,
                        0.2650081515312195
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03409893438220024,
                        0.04051946476101875,
                        0.03467928245663643
                      ],
                      "group_within_grad_l2": [
                        6.8196767231817015,
                        2.524702882183234,
                        6.426530399288962,
                        3.0719495684200506
                      ],
                      "head_grad_cos": [
                        0.4620969460029485,
                        0.44476738125421955,
                        0.38595782623847663
                      ],
                      "loss_by_route": [
                        1.1979279518127441,
                        1.0946464538574219,
                        1.1850887537002563,
                        1.1256181001663208
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012985242996364832,
                        0.013517294952180237,
                        0.013796440791338682,
                        0.013503012945875525
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9556023478507996,
                        0.8569537997245789,
                        0.7078542113304138
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.053602032363414764,
                        0.05395819991827011,
                        0.05697653070092201
                      ],
                      "group_within_grad_l2": [
                        8.289247864827196,
                        1.4191990035264654,
                        9.37297378446169,
                        1.8158444780235414
                      ],
                      "head_grad_cos": [
                        0.5340728895823232,
                        0.46536652086300245,
                        0.4723530416910553
                      ],
                      "loss_by_route": [
                        0.5724783539772034,
                        0.613208532333374,
                        0.6414573788642883,
                        0.6079072952270508
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012982187268789858,
                        0.012818164337659255,
                        0.010701308492571115,
                        0.011921161320060492
                      ]
                    },
                    {
                      "affine_l2": [
                        1.0256189107894897,
                        0.8397346138954163,
                        0.7440065145492554
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06311220675706863,
                        0.059441376477479935,
                        0.057652100920677185
                      ],
                      "group_within_grad_l2": [
                        10.494838884763498,
                        1.2615944636111944,
                        14.120823357542374,
                        1.6526116037710832
                      ],
                      "head_grad_cos": [
                        0.37086430529908593,
                        0.32633229964832167,
                        0.35505769197584325
                      ],
                      "loss_by_route": [
                        0.6378926038742065,
                        0.6716946959495544,
                        0.7453866004943848,
                        0.6977363228797913
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011492974852444604,
                        0.014964795029300149,
                        0.014921989873982966,
                        0.010037331958301365
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer2": [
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
                        6.355760054912569,
                        1.740444537717412,
                        8.835936516312957,
                        2.2574991755363207
                      ],
                      "head_grad_cos": [
                        0.3277192633241232,
                        0.312454508449656,
                        0.24276525462822368
                      ],
                      "loss_by_route": [
                        1.378028392791748,
                        1.4519323110580444,
                        1.4152605533599854,
                        1.3840360641479492
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.0098664709366858,
                        0.010711561655625701,
                        0.010113558731973171,
                        0.010254464694298804
                      ]
                    },
                    {
                      "affine_l2": [
                        0.30499210953712463,
                        0.24940180778503418,
                        0.30836525559425354
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03964998945593834,
                        0.03935196250677109,
                        0.03910328447818756
                      ],
                      "group_within_grad_l2": [
                        5.62898017769942,
                        2.834873129740402,
                        6.513902513882634,
                        2.8766902577753073
                      ],
                      "head_grad_cos": [
                        0.4807981662675618,
                        0.4660853828821343,
                        0.4585462823281184
                      ],
                      "loss_by_route": [
                        1.2606996297836304,
                        1.2215076684951782,
                        1.2194244861602783,
                        1.1892385482788086
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013690460473299026,
                        0.014089939068071544,
                        0.013577542849816382,
                        0.01404040033230558
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9251219034194946,
                        0.8005624413490295,
                        0.766696035861969
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05609260872006416,
                        0.04478248581290245,
                        0.054332200437784195
                      ],
                      "group_within_grad_l2": [
                        8.70514067655232,
                        1.5791741149439058,
                        8.696131386337912,
                        2.0653214057298013
                      ],
                      "head_grad_cos": [
                        0.5574437268924549,
                        0.5117851049473356,
                        0.4381004424015419
                      ],
                      "loss_by_route": [
                        0.7861847877502441,
                        0.8494402170181274,
                        0.7825782895088196,
                        0.783955991268158
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.0135797921102494,
                        0.013536907150410116,
                        0.01344565104227513,
                        0.011967807658948004
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9223763942718506,
                        0.82793128490448,
                        0.9492319226264954
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.056857042014598846,
                        0.05554857477545738,
                        0.061610836535692215
                      ],
                      "group_within_grad_l2": [
                        9.445681382121291,
                        1.3030836117621551,
                        10.14806240914363,
                        1.64257522344409
                      ],
                      "head_grad_cos": [
                        0.40328257666513295,
                        0.2273480776459697,
                        0.3204365826976203
                      ],
                      "loss_by_route": [
                        0.8463845252990723,
                        0.728253960609436,
                        0.8466710448265076,
                        0.7279428839683533
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013935584088528685,
                        0.013818937647101848,
                        0.015464660231373273,
                        0.013199981993238907
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer3": [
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
                        6.260139463280415,
                        1.7525258848211613,
                        10.068810870046896,
                        2.245332558414548
                      ],
                      "head_grad_cos": [
                        0.32581883748128504,
                        0.30108881500620377,
                        0.3051961442269804
                      ],
                      "loss_by_route": [
                        1.388179063796997,
                        1.4485008716583252,
                        1.4196580648422241,
                        1.386733889579773
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010046467185020447,
                        0.010672730393707752,
                        0.01044098730199039,
                        0.01018361933529377
                      ]
                    },
                    {
                      "affine_l2": [
                        0.30025720596313477,
                        0.2634078562259674,
                        0.26587235927581787
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04123713821172714,
                        0.0421217605471611,
                        0.041434384882450104
                      ],
                      "group_within_grad_l2": [
                        7.34817632635185,
                        2.6685695807945655,
                        7.133302982437252,
                        2.8883811534324533
                      ],
                      "head_grad_cos": [
                        0.4431838517539999,
                        0.4366689269955616,
                        0.38848249021329795
                      ],
                      "loss_by_route": [
                        1.2292697429656982,
                        1.1698940992355347,
                        1.2391399145126343,
                        1.1627075672149658
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014277704525738955,
                        0.014433381729759276,
                        0.013493966427631676,
                        0.014418861188460141
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9206849932670593,
                        0.8326312303543091,
                        0.8077181577682495
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05697541683912277,
                        0.06320963054895401,
                        0.0559520460665226
                      ],
                      "group_within_grad_l2": [
                        8.063684822547499,
                        1.4666368453473395,
                        11.058875778507472,
                        2.124050070759444
                      ],
                      "head_grad_cos": [
                        0.5421479416785158,
                        0.4843723965958424,
                        0.530444016975983
                      ],
                      "loss_by_route": [
                        0.6981350183486938,
                        0.7671841382980347,
                        0.7372332215309143,
                        0.6937235593795776
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012442469480447471,
                        0.015022025158941688,
                        0.012529450526926666,
                        0.011929495143704116
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9068194627761841,
                        0.9563777446746826,
                        0.9742404222488403
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.054236359894275665,
                        0.04655185341835022,
                        0.053273338824510574
                      ],
                      "group_within_grad_l2": [
                        8.680507619662702,
                        1.260522758375562,
                        13.410404714077714,
                        1.7691441203365996
                      ],
                      "head_grad_cos": [
                        0.4252440356464817,
                        0.3351357203568569,
                        0.2563208306252197
                      ],
                      "loss_by_route": [
                        0.6825309991836548,
                        0.7077357172966003,
                        0.7753051519393921,
                        0.6746219396591187
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013437357847578824,
                        0.01317731523886323,
                        0.012948262272402644,
                        0.013688884617295116
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer4": [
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
                        6.316936234752662,
                        1.7241481587344485,
                        10.006345749848636,
                        2.268117471522232
                      ],
                      "head_grad_cos": [
                        0.3237714786757099,
                        0.2789915307721565,
                        0.30946641383664364
                      ],
                      "loss_by_route": [
                        1.3879413604736328,
                        1.4522476196289062,
                        1.4275093078613281,
                        1.398726463317871
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010052407160401344,
                        0.010665022302418947,
                        0.01046246849000454,
                        0.010180102661252022
                      ]
                    },
                    {
                      "affine_l2": [
                        0.31520915031433105,
                        0.27626514434814453,
                        0.2506389021873474
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.041033804416656494,
                        0.039615169167518616,
                        0.03447815030813217
                      ],
                      "group_within_grad_l2": [
                        5.4179206822066535,
                        2.532089390140382,
                        6.2803529586466995,
                        2.821698615694453
                      ],
                      "head_grad_cos": [
                        0.41311587938647565,
                        0.4353928819825703,
                        0.38595502694899375
                      ],
                      "loss_by_route": [
                        1.2822136878967285,
                        1.1910018920898438,
                        1.273353099822998,
                        1.233980655670166
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013655380229465663,
                        0.013946187682449818,
                        0.012264132965356112,
                        0.013687695318367332
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9355581998825073,
                        0.8057822585105896,
                        0.652449905872345
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04945607855916023,
                        0.054820168763399124,
                        0.05360189825296402
                      ],
                      "group_within_grad_l2": [
                        7.569282970300337,
                        1.1993372074665571,
                        8.688149500405405,
                        1.6853783880656412
                      ],
                      "head_grad_cos": [
                        0.40080117552945627,
                        0.398690060289745,
                        0.39344173927605663
                      ],
                      "loss_by_route": [
                        0.5984032154083252,
                        0.7265045642852783,
                        0.6278577446937561,
                        0.6540308594703674
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011349646374583244,
                        0.01488380553200841,
                        0.012439147452823818,
                        0.013644881764776073
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9501675367355347,
                        0.8295243382453918,
                        0.7155390977859497
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05236276611685753,
                        0.051466818898916245,
                        0.053044579923152924
                      ],
                      "group_within_grad_l2": [
                        11.268893003362177,
                        1.2816943266863359,
                        12.297094072671726,
                        1.6115799119109948
                      ],
                      "head_grad_cos": [
                        0.38316931137260896,
                        0.3500140446227321,
                        0.32396736150372724
                      ],
                      "loss_by_route": [
                        0.7611644268035889,
                        0.6752827167510986,
                        0.7850310206413269,
                        0.7025061845779419
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013426694087684155,
                        0.01403787883464247,
                        0.01509145274758339,
                        0.01411231211386621
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer5": [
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
                        6.5439886714955025,
                        1.7735013287715649,
                        9.372753880629737,
                        2.2348274811188458
                      ],
                      "head_grad_cos": [
                        0.32067765463434095,
                        0.2794660170875369,
                        0.28592860252604635
                      ],
                      "loss_by_route": [
                        1.3847640752792358,
                        1.4581507444381714,
                        1.4317996501922607,
                        1.3966221809387207
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010100385174155235,
                        0.010693329852074385,
                        0.010472869034856558,
                        0.010232120053842664
                      ]
                    },
                    {
                      "affine_l2": [
                        0.28041741251945496,
                        0.27617067098617554,
                        0.2891300320625305
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.037422485649585724,
                        0.039178408682346344,
                        0.037579141557216644
                      ],
                      "group_within_grad_l2": [
                        8.514373182325164,
                        3.0058494507620845,
                        11.08918483759519,
                        3.3074314246586427
                      ],
                      "head_grad_cos": [
                        0.4288175821720729,
                        0.463465491355735,
                        0.46478825139952284
                      ],
                      "loss_by_route": [
                        1.2295780181884766,
                        1.1473562717437744,
                        1.2580394744873047,
                        1.2017931938171387
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01283790896195569,
                        0.012305655458476394,
                        0.011671802669297904,
                        0.0130113884806633
                      ]
                    },
                    {
                      "affine_l2": [
                        0.738430380821228,
                        0.7782014012336731,
                        0.6906152963638306
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0521744005382061,
                        0.05205623805522919,
                        0.047868192195892334
                      ],
                      "group_within_grad_l2": [
                        9.10243870170442,
                        1.3460500579523849,
                        8.962108389590078,
                        1.3550132812870532
                      ],
                      "head_grad_cos": [
                        0.4061787037916341,
                        0.423666814185601,
                        0.4308787427290523
                      ],
                      "loss_by_route": [
                        0.6064809560775757,
                        0.6559240818023682,
                        0.6046029329299927,
                        0.5930583477020264
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013140148686943576,
                        0.012069309130311012,
                        0.011773215141147375,
                        0.010947705945000052
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8151053786277771,
                        0.8819696307182312,
                        0.7480312585830688
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05375679209828377,
                        0.05118396505713463,
                        0.04873867332935333
                      ],
                      "group_within_grad_l2": [
                        12.183503400314782,
                        1.6178727474185346,
                        11.912101364329025,
                        1.4225582052870895
                      ],
                      "head_grad_cos": [
                        0.45308577708228626,
                        0.502823191971115,
                        0.4371596101470317
                      ],
                      "loss_by_route": [
                        0.7100585699081421,
                        0.7169482707977295,
                        0.7773568034172058,
                        0.6665687561035156
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013918726104975576,
                        0.015164825599640608,
                        0.012338897911831737,
                        0.014755565294763073
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer6": [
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
                        6.214151817948609,
                        1.7836792514998379,
                        9.642144806313398,
                        2.4619286168849888
                      ],
                      "head_grad_cos": [
                        0.36921868683944464,
                        0.319633297875085,
                        0.3388228139707157
                      ],
                      "loss_by_route": [
                        1.3916573524475098,
                        1.4586973190307617,
                        1.4329240322113037,
                        1.3976943492889404
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010030975565314293,
                        0.010675523895770311,
                        0.010425808723084629,
                        0.010154025512747467
                      ]
                    },
                    {
                      "affine_l2": [
                        0.29198193550109863,
                        0.2589432895183563,
                        0.2713465988636017
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.035464316606521606,
                        0.03681895509362221,
                        0.03745676577091217
                      ],
                      "group_within_grad_l2": [
                        6.14097615430057,
                        2.6514823280830258,
                        8.084007356508044,
                        2.777663178896906
                      ],
                      "head_grad_cos": [
                        0.41696638299928657,
                        0.3952951074791783,
                        0.42054340231696546
                      ],
                      "loss_by_route": [
                        1.170497179031372,
                        1.1616078615188599,
                        1.2833490371704102,
                        1.2231276035308838
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012031869497150183,
                        0.011818421306088567,
                        0.012687263311818242,
                        0.013005293440073729
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8468219637870789,
                        0.7692705988883972,
                        0.8992893695831299
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04702318459749222,
                        0.053472843021154404,
                        0.0574217289686203
                      ],
                      "group_within_grad_l2": [
                        7.944277660220423,
                        1.3943918061567033,
                        9.72106477633772,
                        1.6542438968926183
                      ],
                      "head_grad_cos": [
                        0.3325700274697281,
                        0.36481614388609085,
                        0.3805975114534589
                      ],
                      "loss_by_route": [
                        0.6773815155029297,
                        0.7410122156143188,
                        0.6928027868270874,
                        0.78065025806427
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014192811213433743,
                        0.014293500615167432,
                        0.013005819637328386,
                        0.012343579437583685
                      ]
                    },
                    {
                      "affine_l2": [
                        1.0754178762435913,
                        0.9706907272338867,
                        0.9229034185409546
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.050166357308626175,
                        0.045063167810440063,
                        0.04786263778805733
                      ],
                      "group_within_grad_l2": [
                        11.984462918451973,
                        1.569750769118461,
                        9.612955292601876,
                        1.8494425924530038
                      ],
                      "head_grad_cos": [
                        0.35502402097181096,
                        0.39305302916456103,
                        0.4056685310178935
                      ],
                      "loss_by_route": [
                        0.8596106171607971,
                        0.7038295269012451,
                        0.6657401323318481,
                        0.6901402473449707
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015433445105202281,
                        0.015139852243009955,
                        0.012893559993244708,
                        0.014350757177453488
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer7": [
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
                        6.083724965856691,
                        1.690245631214552,
                        9.479205882279558,
                        2.3721754432149433
                      ],
                      "head_grad_cos": [
                        0.3332503427548478,
                        0.2824340653559035,
                        0.3026483689198382
                      ],
                      "loss_by_route": [
                        1.3836429119110107,
                        1.450023889541626,
                        1.432455062866211,
                        1.3921635150909424
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010070331860333681,
                        0.010714026866480708,
                        0.010440378217026591,
                        0.010208258405327797
                      ]
                    },
                    {
                      "affine_l2": [
                        0.3121747672557831,
                        0.3041032552719116,
                        0.2960928678512573
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04084760323166847,
                        0.04185174033045769,
                        0.04015106335282326
                      ],
                      "group_within_grad_l2": [
                        7.640038090099742,
                        2.7300063920643174,
                        9.460191247627087,
                        2.868018442554876
                      ],
                      "head_grad_cos": [
                        0.40466183922171844,
                        0.4180909219429762,
                        0.44479631265367203
                      ],
                      "loss_by_route": [
                        1.3046071529388428,
                        1.2370665073394775,
                        1.34321129322052,
                        1.2359999418258667
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013463556475471705,
                        0.011476547690108418,
                        0.012890994548797607,
                        0.013080091215670109
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7454891204833984,
                        0.8246033787727356,
                        0.646271824836731
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0627254769206047,
                        0.06054501235485077,
                        0.05052006617188454
                      ],
                      "group_within_grad_l2": [
                        9.142754178117846,
                        1.6596184807971892,
                        9.272062197121626,
                        1.8125690200531328
                      ],
                      "head_grad_cos": [
                        0.5205813833630579,
                        0.4479329590897866,
                        0.5221546658304459
                      ],
                      "loss_by_route": [
                        0.719933032989502,
                        0.759101152420044,
                        0.7300738096237183,
                        0.8114089369773865
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01331609080079943,
                        0.014225891613023123,
                        0.013401914737187326,
                        0.01372556368005462
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6717739105224609,
                        0.8290001749992371,
                        0.7256646156311035
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.04971567913889885,
                        0.0614696629345417,
                        0.05190012603998184
                      ],
                      "group_within_grad_l2": [
                        9.427322752203935,
                        1.4041022618529901,
                        8.414865467109285,
                        1.3199816727279177
                      ],
                      "head_grad_cos": [
                        0.34599804595363937,
                        0.36039139104136053,
                        0.34609218192796976
                      ],
                      "loss_by_route": [
                        0.739927351474762,
                        0.8064310550689697,
                        0.6861527562141418,
                        0.6097759008407593
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014348060241900384,
                        0.015535092852251964,
                        0.013785978953819722,
                        0.013087426603306085
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed11-outer8": [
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
                        5.9311900618073885,
                        1.7155757647453582,
                        8.538526475838008,
                        2.284149810580203
                      ],
                      "head_grad_cos": [
                        0.31691693561991985,
                        0.26316628134518155,
                        0.2698300607891766
                      ],
                      "loss_by_route": [
                        1.3818273544311523,
                        1.4640392065048218,
                        1.4308509826660156,
                        1.387844443321228
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010303054936230183,
                        0.010708645451813936,
                        0.010433161398395896,
                        0.009684019954875112
                      ]
                    },
                    {
                      "affine_l2": [
                        0.33909136056900024,
                        0.3198928236961365,
                        0.30926209688186646
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04066193103790283,
                        0.038986820727586746,
                        0.03670589625835419
                      ],
                      "group_within_grad_l2": [
                        5.488274192307088,
                        2.1826068615499903,
                        15.704181596653942,
                        3.1112215255780176
                      ],
                      "head_grad_cos": [
                        0.4152733783702473,
                        0.40104488082842993,
                        0.43481667177738276
                      ],
                      "loss_by_route": [
                        1.1718559265136719,
                        1.2021315097808838,
                        1.2252837419509888,
                        1.2043684720993042
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011969797546043992,
                        0.011488332413136959,
                        0.012568624690175056,
                        0.01372862746939063
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9531093835830688,
                        0.7718324065208435,
                        0.763105034828186
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.054474908858537674,
                        0.06377791613340378,
                        0.05791649967432022
                      ],
                      "group_within_grad_l2": [
                        10.552384965683732,
                        1.675020825393876,
                        10.19410629196602,
                        2.2674080229404874
                      ],
                      "head_grad_cos": [
                        0.5839086088830706,
                        0.4850589493929777,
                        0.5346289479909978
                      ],
                      "loss_by_route": [
                        0.7362008094787598,
                        0.8028117418289185,
                        0.7231769561767578,
                        0.8016952872276306
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011526906935614534,
                        0.013853539567207918,
                        0.012876372202299535,
                        0.01298445765132783
                      ]
                    },
                    {
                      "affine_l2": [
                        1.0532666444778442,
                        0.7964441776275635,
                        0.8249446153640747
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05817318335175514,
                        0.0560990646481514,
                        0.055579494684934616
                      ],
                      "group_within_grad_l2": [
                        10.023932166818696,
                        1.2471408686385357,
                        7.582437666335472,
                        1.1101944003604283
                      ],
                      "head_grad_cos": [
                        0.37258234848605115,
                        0.28718247135902963,
                        0.3869070970013631
                      ],
                      "loss_by_route": [
                        0.6781636476516724,
                        0.615492045879364,
                        0.5867979526519775,
                        0.6564321517944336
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014080319786444306,
                        0.013540629879571497,
                        0.014171801682095975,
                        0.015169415099080652
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.831759802375254,
                        2.5515798053601504,
                        8.859037810016877,
                        4.0759852563932295
                      ],
                      "head_grad_cos": [
                        0.5904599511508846,
                        0.605642025056811,
                        0.6259473516406668
                      ],
                      "loss_by_route": [
                        1.4066048860549927,
                        1.4209487438201904,
                        1.3993525505065918,
                        1.3933119773864746
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010281104128807783,
                        0.009686262346804142,
                        0.009725490817800164,
                        0.010033216793090105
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
                        4.37333951442876,
                        1.9519035588522298,
                        9.692843669613614,
                        2.8439798547976687
                      ],
                      "head_grad_cos": [
                        0.48898411171393624,
                        0.44704611408392236,
                        0.43075450715037245
                      ],
                      "loss_by_route": [
                        1.0788993835449219,
                        1.090968132019043,
                        1.0854511260986328,
                        1.0630360841751099
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012125836190534756,
                        0.011786054354161024,
                        0.011379960924386978,
                        0.012761347461491823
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
                        9.916073035329301,
                        1.6965772717758776,
                        7.8682639990451015,
                        1.6668564547958589
                      ],
                      "head_grad_cos": [
                        0.3858271270456423,
                        0.4218352828721289,
                        0.4362278108362285
                      ],
                      "loss_by_route": [
                        0.7573738098144531,
                        0.7530657052993774,
                        0.8226993680000305,
                        0.8459757566452026
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013380853226408362,
                        0.01231965511396993,
                        0.014202234786353074,
                        0.013739778732997365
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
                        9.366308279088846,
                        2.4282137733149174,
                        8.250019818177915,
                        1.0661655164615607
                      ],
                      "head_grad_cos": [
                        0.5794453209380759,
                        0.5166053917836414,
                        0.4701221219056564
                      ],
                      "loss_by_route": [
                        0.7236137390136719,
                        0.6556812524795532,
                        0.8176027536392212,
                        0.7201581001281738
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.015542970857495675,
                        0.014828909327320616,
                        0.015587106448947452,
                        0.0144592362403273
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.659348962525543,
                        2.5332612891935655,
                        8.993771149756745,
                        4.071171447992629
                      ],
                      "head_grad_cos": [
                        0.5925203993956989,
                        0.6059708110128323,
                        0.6260295949614547
                      ],
                      "loss_by_route": [
                        1.4077296257019043,
                        1.4227356910705566,
                        1.3953773975372314,
                        1.3908787965774536
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010280290618538857,
                        0.009683364070951939,
                        0.009723732247948647,
                        0.010029615368694067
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
                        4.545014941702215,
                        2.114700276746694,
                        8.021592272039328,
                        2.832552565492798
                      ],
                      "head_grad_cos": [
                        0.5158810848280151,
                        0.4837822418659202,
                        0.4454285740391727
                      ],
                      "loss_by_route": [
                        1.0427117347717285,
                        1.0466926097869873,
                        1.0506917238235474,
                        1.027753233909607
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012635082937777042,
                        0.01176134985871613,
                        0.012050208635628223,
                        0.011543589178472757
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
                        7.27044062791734,
                        1.841068234886744,
                        7.860481585311163,
                        1.6396498414105463
                      ],
                      "head_grad_cos": [
                        0.38524223684400805,
                        0.4309624507618247,
                        0.4674716926538999
                      ],
                      "loss_by_route": [
                        0.6850347518920898,
                        0.661312460899353,
                        0.6898180246353149,
                        0.7433913946151733
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013288764283061028,
                        0.013946701772511005,
                        0.013007075060158968,
                        0.014800350123550743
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
                        10.50258903344378,
                        2.2035404095878306,
                        8.497359616602257,
                        0.9634058238919491
                      ],
                      "head_grad_cos": [
                        0.24359965717943138,
                        0.28882076721850364,
                        0.24201518137250103
                      ],
                      "loss_by_route": [
                        0.6862062215805054,
                        0.5282202959060669,
                        0.6218258142471313,
                        0.6207427382469177
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015612680464982986,
                        0.013006001710891724,
                        0.015119888551808458,
                        0.015457348548435973
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        9.029541867229236,
                        2.457013844816634,
                        8.419837662521283,
                        3.7934675387844075
                      ],
                      "head_grad_cos": [
                        0.5551237170139386,
                        0.5723005865126098,
                        0.593441244952243
                      ],
                      "loss_by_route": [
                        1.4062111377716064,
                        1.4180458784103394,
                        1.3908629417419434,
                        1.3856525421142578
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010326874442398548,
                        0.00956960511393845,
                        0.009740142151713371,
                        0.009932124055922031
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
                        4.946697502926004,
                        2.0034408536504014,
                        8.175260735775865,
                        2.805144512887339
                      ],
                      "head_grad_cos": [
                        0.5094104216349801,
                        0.43937982789445773,
                        0.43573363255611725
                      ],
                      "loss_by_route": [
                        1.1028861999511719,
                        1.0752992630004883,
                        1.066407322883606,
                        1.1142150163650513
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012186078587546945,
                        0.011108548962511122,
                        0.01169736823067069,
                        0.012539716786704957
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
                        6.9436615670778865,
                        1.4493429684633432,
                        6.4169978156324445,
                        1.706366656750086
                      ],
                      "head_grad_cos": [
                        0.5047738526862483,
                        0.528259617320459,
                        0.4452410266084068
                      ],
                      "loss_by_route": [
                        0.681177020072937,
                        0.6675350666046143,
                        0.7065104842185974,
                        0.7335889339447021
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015428243248607032,
                        0.014623797265812755,
                        0.012256149406312034,
                        0.012501194723881781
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
                        8.094381188564538,
                        2.3498321504875435,
                        8.092122015354729,
                        0.9101671618376673
                      ],
                      "head_grad_cos": [
                        0.501318942082318,
                        0.6519575454271866,
                        0.6609470117879606
                      ],
                      "loss_by_route": [
                        0.7532862424850464,
                        0.6778845191001892,
                        0.837446928024292,
                        0.805506706237793
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013998225098475814,
                        0.01307200567680411,
                        0.015492622905071585,
                        0.015546229104224096
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.703490254591726,
                        2.377989094218216,
                        8.225564531947992,
                        3.4391875833496814
                      ],
                      "head_grad_cos": [
                        0.5074407036129563,
                        0.5358256658916427,
                        0.559403298018657
                      ],
                      "loss_by_route": [
                        1.4238133430480957,
                        1.4293252229690552,
                        1.382315993309021,
                        1.38725745677948
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010335048427805305,
                        0.00964329275302589,
                        0.009705947013571858,
                        0.009865921689197421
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
                        4.81449830218703,
                        1.9735847471748353,
                        8.689530593700498,
                        2.504676614690183
                      ],
                      "head_grad_cos": [
                        0.43387802357488137,
                        0.37557005842045177,
                        0.4439176498809075
                      ],
                      "loss_by_route": [
                        1.0120646953582764,
                        0.9733820557594299,
                        1.0650615692138672,
                        0.9829964637756348
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011731699574738741,
                        0.011384887620806694,
                        0.01266893045976758,
                        0.01205914025194943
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
                        6.343760007556378,
                        1.525501424652487,
                        6.9743050077868185,
                        1.5834653802054879
                      ],
                      "head_grad_cos": [
                        0.36192185457013354,
                        0.3829696951963263,
                        0.4744594605511644
                      ],
                      "loss_by_route": [
                        0.5946085453033447,
                        0.5910542011260986,
                        0.7149810791015625,
                        0.7072667479515076
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014476622774964198,
                        0.01363420496636536,
                        0.011771050048992038,
                        0.013751862192293629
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
                        7.573888274539843,
                        2.338209962486801,
                        7.417911945339972,
                        1.0133572683847258
                      ],
                      "head_grad_cos": [
                        0.4915727923530708,
                        0.6220325820388981,
                        0.5985952000677865
                      ],
                      "loss_by_route": [
                        0.8531078696250916,
                        0.67104572057724,
                        0.7494544982910156,
                        0.7621784806251526
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015589307518894202,
                        0.013357617579458747,
                        0.015178056011791341,
                        0.015044603312162508
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.693092738823177,
                        2.5423497153592507,
                        7.859936622017996,
                        3.1753996192178002
                      ],
                      "head_grad_cos": [
                        0.49359490268191264,
                        0.5314104554643413,
                        0.5437615703145254
                      ],
                      "loss_by_route": [
                        1.4251465797424316,
                        1.4275870323181152,
                        1.3870880603790283,
                        1.3862873315811157
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010220097610726953,
                        0.00978811178356409,
                        0.009663200937211514,
                        0.009858043864369392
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
                        5.045805244294902,
                        1.6834878458639602,
                        6.124978016171789,
                        2.699532353549516
                      ],
                      "head_grad_cos": [
                        0.4732552782144265,
                        0.4015607213429105,
                        0.4101056990213274
                      ],
                      "loss_by_route": [
                        1.02640700340271,
                        0.9991220235824585,
                        1.0839145183563232,
                        1.0042667388916016
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011691307765431702,
                        0.010940088890492916,
                        0.01092090189922601,
                        0.010816619265824556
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
                        6.760713419153662,
                        1.1961918729825416,
                        6.626067991123019,
                        1.911926772243031
                      ],
                      "head_grad_cos": [
                        0.3869002109469596,
                        0.5379071571793401,
                        0.5402051069674003
                      ],
                      "loss_by_route": [
                        0.675670862197876,
                        0.6680334806442261,
                        0.7034341096878052,
                        0.6363192796707153
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01510323875118047,
                        0.015359311506927043,
                        0.012407861649990082,
                        0.013657953473739326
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
                        8.651220093560164,
                        2.2173730306702706,
                        9.706287934450357,
                        1.2503474185960597
                      ],
                      "head_grad_cos": [
                        0.4167217172048975,
                        0.5422604666631684,
                        0.5965595005404353
                      ],
                      "loss_by_route": [
                        0.8498216867446899,
                        0.6672232151031494,
                        0.8723655939102173,
                        0.7269654870033264
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015076490238538853,
                        0.012411253293976188,
                        0.015587832331334539,
                        0.015342766171670519
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.071208868460913,
                        2.5522208475552493,
                        8.514424690784724,
                        3.4530195721447647
                      ],
                      "head_grad_cos": [
                        0.5119591646865034,
                        0.5535738545137338,
                        0.5630764708634246
                      ],
                      "loss_by_route": [
                        1.4377021789550781,
                        1.4343388080596924,
                        1.387052059173584,
                        1.3874143362045288
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010399538790807128,
                        0.009940664051100612,
                        0.009803763590753078,
                        0.010003467556089163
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
                        5.22593920223804,
                        1.7834337855955869,
                        8.53063215873048,
                        3.564859877395155
                      ],
                      "head_grad_cos": [
                        0.5909485725040606,
                        0.5631869342610802,
                        0.5216351786337201
                      ],
                      "loss_by_route": [
                        1.0687543153762817,
                        1.0742154121398926,
                        1.1088871955871582,
                        1.035485029220581
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011356433620676398,
                        0.012891413643956184,
                        0.010800483636558056,
                        0.01120462967082858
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
                        7.200922108906175,
                        1.824518165443818,
                        7.538136961634201,
                        1.4256036212013101
                      ],
                      "head_grad_cos": [
                        0.3043961398711817,
                        0.47282020450601,
                        0.4194207678689702
                      ],
                      "loss_by_route": [
                        0.5647339820861816,
                        0.5936079025268555,
                        0.6091654896736145,
                        0.657983124256134
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01448913401691243,
                        0.013674452435225248,
                        0.012086296221241355,
                        0.013134826577584136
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
                        11.761124251303224,
                        2.629352973884341,
                        9.54883627620181,
                        1.005400388413932
                      ],
                      "head_grad_cos": [
                        0.2806081870485043,
                        0.5173728822521901,
                        0.5418596688293784
                      ],
                      "loss_by_route": [
                        0.7957860827445984,
                        0.8674761056900024,
                        0.8221085071563721,
                        0.8571755886077881
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014288073340054552,
                        0.01543695293366909,
                        0.014984445938296176,
                        0.015412040282130945
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.333863882971347,
                        2.48685119144688,
                        8.249546703661236,
                        3.2228183883847326
                      ],
                      "head_grad_cos": [
                        0.49763919897503445,
                        0.5393116160981208,
                        0.5598931838804273
                      ],
                      "loss_by_route": [
                        1.4249439239501953,
                        1.435551643371582,
                        1.3910136222839355,
                        1.393475890159607
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010294978972524405,
                        0.00987228355370462,
                        0.010349129792302847,
                        0.009955012472346425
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
                        6.516226739767873,
                        2.466371085844059,
                        10.20614871753514,
                        3.489437443489681
                      ],
                      "head_grad_cos": [
                        0.6021930591269173,
                        0.5802103123445282,
                        0.5505624911981222
                      ],
                      "loss_by_route": [
                        1.130599021911621,
                        1.1595507860183716,
                        1.1878485679626465,
                        1.135300636291504
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.0136729174409993,
                        0.014317226450657472,
                        0.014036769804079086,
                        0.012577885412611067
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
                        9.062585384264269,
                        1.6426717944109923,
                        8.897976236577774,
                        1.4843476787845953
                      ],
                      "head_grad_cos": [
                        0.3358346359781541,
                        0.3756528606643447,
                        0.33002981679612575
                      ],
                      "loss_by_route": [
                        0.6801750659942627,
                        0.7377274036407471,
                        0.7397403120994568,
                        0.6624637842178345
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015174316533375531,
                        0.014853895409032702,
                        0.013302026665769517,
                        0.013696408772375435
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
                        9.84895905197205,
                        2.07619885376898,
                        10.598260486132656,
                        1.0949161319317777
                      ],
                      "head_grad_cos": [
                        0.4677891316137549,
                        0.3519801548843836,
                        0.3877515866101563
                      ],
                      "loss_by_route": [
                        0.8863064646720886,
                        0.8757973313331604,
                        0.787702202796936,
                        0.8838435411453247
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015179329551569387,
                        0.01484269017810158,
                        0.012956915074028075,
                        0.013738134177401662
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.214552255514431,
                        2.368987962091351,
                        8.49773793468276,
                        2.950856931038139
                      ],
                      "head_grad_cos": [
                        0.4325187008277751,
                        0.4880324511440992,
                        0.4970610470505553
                      ],
                      "loss_by_route": [
                        1.4355762004852295,
                        1.437731385231018,
                        1.399092674255371,
                        1.3957087993621826
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010307417251169682,
                        0.010011185193434358,
                        0.010367191629484296,
                        0.010108048329129815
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
                        5.8335225881964154,
                        2.590297896106762,
                        9.31664083974938,
                        3.3145569530821857
                      ],
                      "head_grad_cos": [
                        0.5591380887959263,
                        0.5230855911718709,
                        0.5405867666792981
                      ],
                      "loss_by_route": [
                        1.1383347511291504,
                        1.1467435359954834,
                        1.225342869758606,
                        1.1543245315551758
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014356797619257122,
                        0.013468924909830093,
                        0.014608193363528699,
                        0.013847659167367965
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
                        6.958540265513099,
                        1.3782048223087981,
                        9.13572023557162,
                        1.3400720603047462
                      ],
                      "head_grad_cos": [
                        0.38194023406314587,
                        0.39477188900671084,
                        0.3536727601923142
                      ],
                      "loss_by_route": [
                        0.6411489248275757,
                        0.7117835283279419,
                        0.6340813040733337,
                        0.623256504535675
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013545436260756105,
                        0.013595015916507691,
                        0.013490792675384,
                        0.014367686730111018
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
                        8.34112603155101,
                        1.9075129750546067,
                        8.444584095679557,
                        1.1256545147577166
                      ],
                      "head_grad_cos": [
                        0.48232636535261947,
                        0.5505008239931853,
                        0.4857126118986868
                      ],
                      "loss_by_route": [
                        0.7378244996070862,
                        0.8035202026367188,
                        0.8316608667373657,
                        0.8383568525314331
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01206881320104003,
                        0.011921092635020614,
                        0.013994168139333851,
                        0.015340342800911344
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed10-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.087831392413944,
                        2.440512326006756,
                        8.607324002986696,
                        2.6012200731196224
                      ],
                      "head_grad_cos": [
                        0.41087065128818256,
                        0.44375773244119326,
                        0.45822309099666997
                      ],
                      "loss_by_route": [
                        1.4338328838348389,
                        1.431374430656433,
                        1.3939236402511597,
                        1.3945214748382568
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01022650534287095,
                        0.010101110441610217,
                        0.01050517987459898,
                        0.01029026648029685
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
                        5.985987628520153,
                        2.9168274693894305,
                        11.378962695146296,
                        3.404102976668017
                      ],
                      "head_grad_cos": [
                        0.5762325921288579,
                        0.5404386450459546,
                        0.5464211352438273
                      ],
                      "loss_by_route": [
                        1.189483404159546,
                        1.1630098819732666,
                        1.201056718826294,
                        1.1477630138397217
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015055024676257744,
                        0.014786940271733329,
                        0.014497136347927153,
                        0.014257759903557599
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
                        9.393014100607445,
                        1.557953053154742,
                        7.9586862246452075,
                        1.3579667226510084
                      ],
                      "head_grad_cos": [
                        0.37869315317981556,
                        0.42286626597828736,
                        0.34707549638988233
                      ],
                      "loss_by_route": [
                        0.6043227314949036,
                        0.6538715362548828,
                        0.6391438841819763,
                        0.6648180484771729
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015192489343462512,
                        0.012830047286115587,
                        0.011962558375671506,
                        0.014582298630557489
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
                        7.080777308321888,
                        1.2055263646282002,
                        8.936656722122036,
                        1.0578328236176473
                      ],
                      "head_grad_cos": [
                        0.3554998026881854,
                        0.4378783652559848,
                        0.41639929591714986
                      ],
                      "loss_by_route": [
                        0.8398328423500061,
                        0.8554840087890625,
                        0.9103877544403076,
                        0.8151877522468567
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014515391318127513,
                        0.013208905882493127,
                        0.014488837489807338,
                        0.014690959826111794
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        4.810394410942608,
                        1.5494859253329059,
                        9.486844482377634,
                        2.146521700889654
                      ],
                      "head_grad_cos": [
                        0.2814283507435388,
                        0.29677735953181333,
                        0.21070789249369815
                      ],
                      "loss_by_route": [
                        1.3783221244812012,
                        1.4427168369293213,
                        1.3969268798828125,
                        1.3825221061706543
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009862875333055854,
                        0.010459149722009897,
                        0.01022425526753068,
                        0.010244545992463827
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
                        4.518790280009814,
                        2.8473454523457815,
                        7.301432434373663,
                        3.0349979689375073
                      ],
                      "head_grad_cos": [
                        0.4662216488402069,
                        0.4602795056969546,
                        0.46931447747873656
                      ],
                      "loss_by_route": [
                        1.2926573753356934,
                        1.1930959224700928,
                        1.275094747543335,
                        1.1996779441833496
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014028481673449278,
                        0.013776365638477728,
                        0.01360066223423928,
                        0.013959629141027108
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
                        7.918871742901615,
                        1.407453004304245,
                        8.059289195904794,
                        1.8684475454925467
                      ],
                      "head_grad_cos": [
                        0.4002184525220447,
                        0.43424260235352174,
                        0.48465370449841483
                      ],
                      "loss_by_route": [
                        0.6186186075210571,
                        0.7041104435920715,
                        0.723396897315979,
                        0.5864677429199219
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014068923657760024,
                        0.01524144783616066,
                        0.013119764287239377,
                        0.010458351578563452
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
                        7.537383017732731,
                        1.364391025731054,
                        10.043763112905356,
                        1.4480553651218064
                      ],
                      "head_grad_cos": [
                        0.4049392427496717,
                        0.40954164583684294,
                        0.41574446783200436
                      ],
                      "loss_by_route": [
                        0.8098251819610596,
                        0.699100911617279,
                        0.8006210327148438,
                        0.7112983465194702
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014555006755472277,
                        0.013516782706574304,
                        0.015377776850073133,
                        0.01537557798292255
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.5304355457950924,
                        1.7066902374879702,
                        8.80298954876543,
                        2.1978254294921795
                      ],
                      "head_grad_cos": [
                        0.30860512606330864,
                        0.3345218115124401,
                        0.23425828351765776
                      ],
                      "loss_by_route": [
                        1.3755686283111572,
                        1.4381206035614014,
                        1.4037744998931885,
                        1.3889168500900269
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010001993272453547,
                        0.010423978557810187,
                        0.010391036048531532,
                        0.01026654988527298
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
                        6.334085309113878,
                        2.6148584714866088,
                        6.965363893726556,
                        2.9923545509359997
                      ],
                      "head_grad_cos": [
                        0.45272234692556557,
                        0.4450476468451795,
                        0.38631582727708913
                      ],
                      "loss_by_route": [
                        1.2201368808746338,
                        1.115300178527832,
                        1.2134323120117188,
                        1.1661115884780884
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013350983150303364,
                        0.013805559137836099,
                        0.013747007469646633,
                        0.013690807507373393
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
                        7.459143870503215,
                        1.411165128341077,
                        9.32615633116217,
                        1.7354384272349694
                      ],
                      "head_grad_cos": [
                        0.4874192799231716,
                        0.44673630916137386,
                        0.4810369072822379
                      ],
                      "loss_by_route": [
                        0.5982418060302734,
                        0.6030659675598145,
                        0.6105479598045349,
                        0.5955806970596313
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013716623769141734,
                        0.011684090379276313,
                        0.011834099888801575,
                        0.010794424335472286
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
                        9.985323634513872,
                        1.1719810903823593,
                        13.672045679416403,
                        1.656311398581736
                      ],
                      "head_grad_cos": [
                        0.3333452737795697,
                        0.2886810354572322,
                        0.2735784684857674
                      ],
                      "loss_by_route": [
                        0.6718993186950684,
                        0.6891492605209351,
                        0.7665618658065796,
                        0.6694336533546448
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013053540140390396,
                        0.015083963982760906,
                        0.014334524879814126,
                        0.010611867648549378
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.355761104797337,
                        1.740444537717412,
                        8.835935366860275,
                        2.2574991755363207
                      ],
                      "head_grad_cos": [
                        0.3277192633241232,
                        0.312454508449656,
                        0.24276525462822368
                      ],
                      "loss_by_route": [
                        1.378028392791748,
                        1.4519323110580444,
                        1.4152605533599854,
                        1.3840360641479492
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.0098664709366858,
                        0.010711561655625701,
                        0.010113558731973171,
                        0.010254464694298804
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
                        6.423799103430316,
                        2.83085978269946,
                        5.699120122071806,
                        2.9872093974125087
                      ],
                      "head_grad_cos": [
                        0.49247839116469905,
                        0.48308590741410407,
                        0.4877872716585453
                      ],
                      "loss_by_route": [
                        1.2724535465240479,
                        1.2203425168991089,
                        1.2016935348510742,
                        1.20123291015625
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01316349790431559,
                        0.014356742525706068,
                        0.012816030532121658,
                        0.014237683732062578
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
                        8.747859832450226,
                        1.4314679559195238,
                        8.175973667020775,
                        2.0367512775544285
                      ],
                      "head_grad_cos": [
                        0.5801182419516652,
                        0.516629194317388,
                        0.4235364798343513
                      ],
                      "loss_by_route": [
                        0.7869184017181396,
                        0.8413586020469666,
                        0.7543635368347168,
                        0.7751575708389282
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012339054141193628,
                        0.012631094548851252,
                        0.013734045438468456,
                        0.012264006771147251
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
                        11.529061574155607,
                        1.5418016946281303,
                        8.611228942891115,
                        1.4313179452453313
                      ],
                      "head_grad_cos": [
                        0.4325243336911933,
                        0.24696758853705622,
                        0.3595464509254385
                      ],
                      "loss_by_route": [
                        0.8449612855911255,
                        0.7151105403900146,
                        0.8989322185516357,
                        0.7049914598464966
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015412274893606082,
                        0.015068787150084972,
                        0.015467535878997296,
                        0.01212314673284709
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.2601404603729955,
                        1.7525258848211613,
                        10.06881124280816,
                        2.245332558414548
                      ],
                      "head_grad_cos": [
                        0.32581883748128504,
                        0.30108881500620377,
                        0.3051961442269804
                      ],
                      "loss_by_route": [
                        1.388179063796997,
                        1.4485008716583252,
                        1.4196580648422241,
                        1.386733889579773
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010046467185020447,
                        0.010672730393707752,
                        0.01044098730199039,
                        0.01018361933529377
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
                        7.219744023191802,
                        2.50672089210294,
                        7.055765791737516,
                        3.021965004760797
                      ],
                      "head_grad_cos": [
                        0.45067241825775073,
                        0.44403322513728083,
                        0.40145904755206513
                      ],
                      "loss_by_route": [
                        1.209836483001709,
                        1.150792121887207,
                        1.2184572219848633,
                        1.1260607242584229
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014028150355443358,
                        0.01443235029000789,
                        0.013553507393226027,
                        0.014237105060601607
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
                        8.411371563509833,
                        1.37868142126974,
                        10.365798347143672,
                        2.0478333437235703
                      ],
                      "head_grad_cos": [
                        0.5623130269575115,
                        0.5113355526512275,
                        0.5461619233193309
                      ],
                      "loss_by_route": [
                        0.6367619037628174,
                        0.7255449891090393,
                        0.7233172655105591,
                        0.6579192876815796
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011731016798876226,
                        0.014885241556385154,
                        0.011884696781635284,
                        0.011125359334982932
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
                        10.48767890323022,
                        1.385307182483182,
                        12.551274820911205,
                        1.513267826698015
                      ],
                      "head_grad_cos": [
                        0.33067057837693914,
                        0.29038928132997077,
                        0.36530208908881023
                      ],
                      "loss_by_route": [
                        0.6648991107940674,
                        0.6477546691894531,
                        0.8217955827713013,
                        0.6823140382766724
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013651525601744652,
                        0.012502094090450555,
                        0.014605126838432625,
                        0.013411237928266928
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.316935996487934,
                        1.7241481587344485,
                        10.00634390257902,
                        2.268117471522232
                      ],
                      "head_grad_cos": [
                        0.3237714786757099,
                        0.2789915307721565,
                        0.30946641383664364
                      ],
                      "loss_by_route": [
                        1.3879413604736328,
                        1.4522476196289062,
                        1.4275093078613281,
                        1.398726463317871
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010052407160401344,
                        0.010665022302418947,
                        0.01046246849000454,
                        0.010180102661252022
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
                        6.195361904715789,
                        2.604054740704185,
                        6.381876499130513,
                        2.8777042660526018
                      ],
                      "head_grad_cos": [
                        0.4358350059136833,
                        0.4435315916679955,
                        0.39129484161184486
                      ],
                      "loss_by_route": [
                        1.276777982711792,
                        1.1945797204971313,
                        1.2716307640075684,
                        1.2396581172943115
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.013835745165124536,
                        0.013859686674550176,
                        0.012654083198867738,
                        0.013890426082070917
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
                        7.617763820039787,
                        1.159558860501798,
                        8.609096282387958,
                        1.7885179292361837
                      ],
                      "head_grad_cos": [
                        0.40877481751846545,
                        0.4154248068113292,
                        0.4254994882212373
                      ],
                      "loss_by_route": [
                        0.6089009046554565,
                        0.70682692527771,
                        0.6293016076087952,
                        0.6495652198791504
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01133352960459888,
                        0.014010540733579546,
                        0.012484524166211486,
                        0.012633384178116103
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
                        9.962932974270338,
                        1.2732004566172588,
                        12.503348988065996,
                        1.6507612248270584
                      ],
                      "head_grad_cos": [
                        0.3523520235042341,
                        0.36433023400349795,
                        0.3477453773992626
                      ],
                      "loss_by_route": [
                        0.7682601809501648,
                        0.6555131077766418,
                        0.7950984239578247,
                        0.690605640411377
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013238463377092557,
                        0.014111843040154781,
                        0.015453069034265354,
                        0.014100650791078806
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.543989378744959,
                        1.7735013287715649,
                        9.372753361466762,
                        2.2348274811188458
                      ],
                      "head_grad_cos": [
                        0.32067765463434095,
                        0.2794660170875369,
                        0.28592860252604635
                      ],
                      "loss_by_route": [
                        1.3847640752792358,
                        1.4581507444381714,
                        1.4317996501922607,
                        1.3966221809387207
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010100385174155235,
                        0.010693329852074385,
                        0.010472869034856558,
                        0.010232120053842664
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
                        8.470066436626881,
                        3.105265695187341,
                        11.309629393751646,
                        3.490266456470341
                      ],
                      "head_grad_cos": [
                        0.47093096855785144,
                        0.5026827621015644,
                        0.4825362160463956
                      ],
                      "loss_by_route": [
                        1.2293297052383423,
                        1.1294984817504883,
                        1.2499301433563232,
                        1.2294654846191406
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012866560369729996,
                        0.011964779463596642,
                        0.011791962431743741,
                        0.013143962627509609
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
                        8.981767829634517,
                        1.3071484907062239,
                        10.018586468769774,
                        1.4933490618551775
                      ],
                      "head_grad_cos": [
                        0.43516121141539715,
                        0.4416181284613656,
                        0.46838919605875373
                      ],
                      "loss_by_route": [
                        0.6195358037948608,
                        0.6614094376564026,
                        0.6258678436279297,
                        0.5762379765510559
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012479378405259922,
                        0.011091426014900208,
                        0.011850067880004644,
                        0.008719212957657874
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
                        14.392006104144272,
                        1.5858931671966998,
                        12.131497875800097,
                        1.5821170470858514
                      ],
                      "head_grad_cos": [
                        0.5176933477921407,
                        0.4891102272605904,
                        0.4941012060142581
                      ],
                      "loss_by_route": [
                        0.7446264028549194,
                        0.7259175777435303,
                        0.7911797165870667,
                        0.6588469743728638
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014099709514994174,
                        0.01535820122808218,
                        0.01245542976539582,
                        0.014713322219904512
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.214152243437938,
                        1.7836792514998379,
                        9.642144316151875,
                        2.4619286168849888
                      ],
                      "head_grad_cos": [
                        0.36921868683944464,
                        0.319633297875085,
                        0.3388228139707157
                      ],
                      "loss_by_route": [
                        1.3916573524475098,
                        1.4586973190307617,
                        1.4329240322113037,
                        1.3976943492889404
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010030975565314293,
                        0.010675523895770311,
                        0.010425808723084629,
                        0.010154025512747467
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
                        5.5205292217729465,
                        2.5591738140622207,
                        8.829936797352914,
                        2.8547033900562293
                      ],
                      "head_grad_cos": [
                        0.4254473012455573,
                        0.41792091505245565,
                        0.42964726975962964
                      ],
                      "loss_by_route": [
                        1.1543614864349365,
                        1.170860767364502,
                        1.2775981426239014,
                        1.206660509109497
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01259954646229744,
                        0.011645439080893993,
                        0.012658657971769571,
                        0.013278751401230693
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
                        7.17978043730481,
                        1.3199364817983192,
                        8.589712932595999,
                        1.6057653915869143
                      ],
                      "head_grad_cos": [
                        0.34192411909638115,
                        0.3374954333066603,
                        0.3600153353730997
                      ],
                      "loss_by_route": [
                        0.6444652080535889,
                        0.7134748697280884,
                        0.6926935911178589,
                        0.7587285041809082
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014052980942324211,
                        0.013772826108834124,
                        0.012509759631939232,
                        0.013831624497356643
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
                        11.224840875157986,
                        1.5553414053995795,
                        9.069885372698549,
                        1.6654969320962933
                      ],
                      "head_grad_cos": [
                        0.45109316026067225,
                        0.37696257738544664,
                        0.541440558546445
                      ],
                      "loss_by_route": [
                        0.8487997055053711,
                        0.6472986936569214,
                        0.7526239156723022,
                        0.6869739294052124
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01560516298910386,
                        0.013617413802421652,
                        0.014863774398691021,
                        0.012569342739880085
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.083725564372572,
                        1.690245631214552,
                        9.47920555685322,
                        2.3721754432149433
                      ],
                      "head_grad_cos": [
                        0.3332503427548478,
                        0.2824340653559035,
                        0.3026483689198382
                      ],
                      "loss_by_route": [
                        1.3836429119110107,
                        1.450023889541626,
                        1.432455062866211,
                        1.3921635150909424
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010070331860333681,
                        0.010714026866480708,
                        0.010440378217026591,
                        0.010208258405327797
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
                        7.324101320954479,
                        2.7709679965965774,
                        11.35175846647831,
                        2.9246699422770948
                      ],
                      "head_grad_cos": [
                        0.3836452679465024,
                        0.42080704874643443,
                        0.43914224060681173
                      ],
                      "loss_by_route": [
                        1.2909098863601685,
                        1.1947813034057617,
                        1.3082468509674072,
                        1.2537164688110352
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013484665658324957,
                        0.011740772635675967,
                        0.012670085299760103,
                        0.01271538961736951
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
                        9.213847707907044,
                        1.6762270116001492,
                        9.326829543772464,
                        1.7346285514989401
                      ],
                      "head_grad_cos": [
                        0.5236313300621408,
                        0.34020253255919486,
                        0.5303024961585976
                      ],
                      "loss_by_route": [
                        0.7221089005470276,
                        0.7316442131996155,
                        0.6971518993377686,
                        0.8462131023406982
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013824026187648997,
                        0.0148254563100636,
                        0.01337042497470975,
                        0.01450302277226001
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
                        9.27847452367934,
                        1.432432564217299,
                        9.870744829940396,
                        1.3137061095413707
                      ],
                      "head_grad_cos": [
                        0.3808882893829128,
                        0.43255832416469436,
                        0.4053198372429553
                      ],
                      "loss_by_route": [
                        0.8153229355812073,
                        0.7955504655838013,
                        0.7142627239227295,
                        0.6660012006759644
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015167858502536546,
                        0.014506430364058076,
                        0.013868446461856365,
                        0.014331974642118439
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed11-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.931189652538891,
                        1.7155757647453582,
                        8.538525996550042,
                        2.284149810580203
                      ],
                      "head_grad_cos": [
                        0.31691693561991985,
                        0.26316628134518155,
                        0.2698300607891766
                      ],
                      "loss_by_route": [
                        1.3818273544311523,
                        1.4640392065048218,
                        1.4308509826660156,
                        1.387844443321228
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010303054936230183,
                        0.010708645451813936,
                        0.010433161398395896,
                        0.009684019954875112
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
                        5.406330961029507,
                        2.181284495854115,
                        11.460706063686946,
                        3.1630499071663998
                      ],
                      "head_grad_cos": [
                        0.46956796201755335,
                        0.43468239508114204,
                        0.4707925060087952
                      ],
                      "loss_by_route": [
                        1.1579527854919434,
                        1.2081362009048462,
                        1.2206201553344727,
                        1.194284439086914
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012687867390923202,
                        0.011722439667209983,
                        0.012988213216885924,
                        0.013980104005895555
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
                        11.325448342207611,
                        1.7359891362701518,
                        9.297655004788972,
                        2.1805696153035456
                      ],
                      "head_grad_cos": [
                        0.5841860855971895,
                        0.4967011847985753,
                        0.5685872601297063
                      ],
                      "loss_by_route": [
                        0.7586995363235474,
                        0.7490135431289673,
                        0.7093994617462158,
                        0.7614724636077881
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012752383503539022,
                        0.013105262954923091,
                        0.011972131338552572,
                        0.011403418495319784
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
                        11.889499619298777,
                        1.6007697139712265,
                        7.68811017094059,
                        1.0143200301277855
                      ],
                      "head_grad_cos": [
                        0.4568510028616505,
                        0.377543218718059,
                        0.3388755669655805
                      ],
                      "loss_by_route": [
                        0.7541992664337158,
                        0.6278664469718933,
                        0.6613732576370239,
                        0.6591650247573853
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014868797621147678,
                        0.014251460321247578,
                        0.014431611984036863,
                        0.015292980839149095
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9445570111274719,
                        0.4916990399360657,
                        0.3191746175289154
                      ],
                      "group_within_grad_l2": [
                        5.24809448221691,
                        2.394521064338941,
                        6.69337861681549,
                        3.902642754672356
                      ],
                      "head_grad_cos": [
                        0.36929071078818515,
                        0.5145135293352864,
                        0.5250921133331212
                      ],
                      "loss_by_route": [
                        1.4066048860549927,
                        1.3990345001220703,
                        1.3858448266983032,
                        1.397932529449463
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010281104128807783,
                        0.010121568338945508,
                        0.01006649830378592,
                        0.009885344188660383
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6061598658561707,
                        0.5657857656478882,
                        0.3440912663936615
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9215686321258545,
                        0.5629028081893921,
                        0.40236037969589233
                      ],
                      "group_within_grad_l2": [
                        2.63240137829602,
                        2.1527018266838382,
                        3.524910428776018,
                        2.196725577520256
                      ],
                      "head_grad_cos": [
                        0.2578125454571043,
                        0.41560001862953133,
                        0.200742332070374
                      ],
                      "loss_by_route": [
                        1.1750538349151611,
                        1.2194876670837402,
                        1.172523021697998,
                        1.1891491413116455
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.012105712899938226,
                        0.010627593495883048,
                        0.011789320968091488,
                        0.011624182923696935
                      ]
                    },
                    {
                      "affine_l2": [
                        5.83057165145874,
                        4.698290824890137,
                        2.8569626808166504
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8139995336532593,
                        0.7553457617759705,
                        0.6673622727394104
                      ],
                      "group_within_grad_l2": [
                        7.869069086423989,
                        1.59047866936799,
                        7.3285748579371,
                        1.1398135197888963
                      ],
                      "head_grad_cos": [
                        0.16151878307347872,
                        0.22408436008206706,
                        0.057119304865850554
                      ],
                      "loss_by_route": [
                        0.9216693043708801,
                        0.9064055681228638,
                        0.8934745788574219,
                        0.8695300221443176
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013468648749039858,
                        0.013856787234544754,
                        0.01329520978833898,
                        0.012574541935464367
                      ]
                    },
                    {
                      "affine_l2": [
                        7.321967124938965,
                        6.354933738708496,
                        4.642484188079834
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7909943461418152,
                        0.7435665130615234,
                        0.7569966316223145
                      ],
                      "group_within_grad_l2": [
                        7.611458184724751,
                        1.5889550970798125,
                        7.305065778594174,
                        0.9992091627401735
                      ],
                      "head_grad_cos": [
                        0.16301511884032285,
                        0.18390048709299828,
                        0.18223890262412554
                      ],
                      "loss_by_route": [
                        0.9433333873748779,
                        0.9061511158943176,
                        0.7662014961242676,
                        0.9497238397598267
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015312339834054,
                        0.015017687120803203,
                        0.01398342743050307,
                        0.014296695220764377
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9444875121116638,
                        0.4920493960380554,
                        0.31984326243400574
                      ],
                      "group_within_grad_l2": [
                        5.16256254370622,
                        2.352821916771574,
                        6.574588083520123,
                        3.8955161408951207
                      ],
                      "head_grad_cos": [
                        0.35778748446212905,
                        0.5070247234513043,
                        0.5224636449904556
                      ],
                      "loss_by_route": [
                        1.4077296257019043,
                        1.3952184915542603,
                        1.381190538406372,
                        1.4010772705078125
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010280290618538857,
                        0.010116490768268704,
                        0.010067172115668654,
                        0.009877491975203156
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6040012836456299,
                        0.5272186398506165,
                        0.323231041431427
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.911759078502655,
                        0.5656291246414185,
                        0.4743780195713043
                      ],
                      "group_within_grad_l2": [
                        3.919147646503696,
                        2.413427697618072,
                        5.674624376734395,
                        2.283163586624561
                      ],
                      "head_grad_cos": [
                        0.31805712806347963,
                        0.44060843390186916,
                        0.26200744588400193
                      ],
                      "loss_by_route": [
                        1.1540703773498535,
                        1.1761188507080078,
                        1.1267484426498413,
                        1.1239078044891357
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013454750878736377,
                        0.01162436231970787,
                        0.011630091117694974,
                        0.012061388930305839
                      ]
                    },
                    {
                      "affine_l2": [
                        5.417636394500732,
                        4.320699691772461,
                        2.803924083709717
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8275347948074341,
                        0.7229393124580383,
                        0.6607316136360168
                      ],
                      "group_within_grad_l2": [
                        7.047021947328725,
                        1.2002300509930075,
                        5.114545619391778,
                        1.0052469064377119
                      ],
                      "head_grad_cos": [
                        0.06175053830654067,
                        0.2511182625515773,
                        -0.15082206617572896
                      ],
                      "loss_by_route": [
                        0.718674898147583,
                        0.6820908784866333,
                        0.7030931115150452,
                        0.7863719463348389
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013576131656009238,
                        0.013851306692231447,
                        0.011906456085853279,
                        0.013202800713770557
                      ]
                    },
                    {
                      "affine_l2": [
                        6.985710144042969,
                        5.964698791503906,
                        4.372239589691162
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8588960766792297,
                        0.6793201565742493,
                        0.796974778175354
                      ],
                      "group_within_grad_l2": [
                        15.544561279573339,
                        2.0050349283923037,
                        6.987249081269618,
                        0.7579091470357834
                      ],
                      "head_grad_cos": [
                        0.21424186109359789,
                        0.23977232469631385,
                        0.11937090256245488
                      ],
                      "loss_by_route": [
                        0.7596639394760132,
                        0.8775096535682678,
                        0.7018471956253052,
                        0.7390814423561096
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015375085814667067,
                        0.015519353761256127,
                        0.014364512844622368,
                        0.01509708957746625
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9366770386695862,
                        0.4927879273891449,
                        0.3207024931907654
                      ],
                      "group_within_grad_l2": [
                        5.312392532411302,
                        2.245775418769069,
                        6.397075056569803,
                        3.66753099346374
                      ],
                      "head_grad_cos": [
                        0.3291507214432465,
                        0.47708930229511914,
                        0.47975031508172805
                      ],
                      "loss_by_route": [
                        1.4062111377716064,
                        1.3995177745819092,
                        1.3770802021026611,
                        1.3964684009552002
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010326874442398548,
                        0.010146407410502434,
                        0.010089094517752528,
                        0.00958868209272623
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6249987483024597,
                        0.5171359777450562,
                        0.33045515418052673
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9366682171821594,
                        0.5727273225784302,
                        0.43826302886009216
                      ],
                      "group_within_grad_l2": [
                        2.8370518966355847,
                        1.9597781015568965,
                        4.684694602163308,
                        2.493605116774941
                      ],
                      "head_grad_cos": [
                        0.26408680259597933,
                        0.41902974846095553,
                        0.22110137450186465
                      ],
                      "loss_by_route": [
                        1.2113168239593506,
                        1.2487562894821167,
                        1.2244813442230225,
                        1.2011557817459106
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013846988207660615,
                        0.010889690602198243,
                        0.01200400700327009,
                        0.012458892073482275
                      ]
                    },
                    {
                      "affine_l2": [
                        5.275493144989014,
                        4.376144886016846,
                        2.9813265800476074
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8745514154434204,
                        0.7779359221458435,
                        0.6721663475036621
                      ],
                      "group_within_grad_l2": [
                        4.571234088389587,
                        1.2221068857888002,
                        6.004783413008115,
                        0.8852155328332475
                      ],
                      "head_grad_cos": [
                        0.13296407969703467,
                        0.31251682943566883,
                        0.08301184650419831
                      ],
                      "loss_by_route": [
                        0.6610128879547119,
                        0.7709977626800537,
                        0.7245819568634033,
                        0.751429557800293
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01167406578133523,
                        0.012961427215486765,
                        0.011948026076424867,
                        0.015354853356257081
                      ]
                    },
                    {
                      "affine_l2": [
                        7.300230979919434,
                        6.166034698486328,
                        4.814041614532471
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9494733214378357,
                        0.7642853260040283,
                        0.7707266807556152
                      ],
                      "group_within_grad_l2": [
                        12.281201892583033,
                        2.0585533736945245,
                        7.370091251684119,
                        0.8672955678682126
                      ],
                      "head_grad_cos": [
                        0.21658785969343786,
                        0.41919686640576903,
                        0.2877559534732115
                      ],
                      "loss_by_route": [
                        0.880963146686554,
                        0.9610596895217896,
                        0.8646302223205566,
                        0.8564571142196655
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013093184097670019,
                        0.015365098349050754,
                        0.014690603187773377,
                        0.012869263613538351
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9367964863777161,
                        0.49235427379608154,
                        0.3165518641471863
                      ],
                      "group_within_grad_l2": [
                        5.786552613519108,
                        2.2260214455456473,
                        6.623864009498777,
                        3.4005687923727854
                      ],
                      "head_grad_cos": [
                        0.3156667202808471,
                        0.44614332931511086,
                        0.4494254477699765
                      ],
                      "loss_by_route": [
                        1.4238133430480957,
                        1.4058597087860107,
                        1.3777599334716797,
                        1.4015957117080688
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010335048427805305,
                        0.010098097380250692,
                        0.010009388905018568,
                        0.009529811795800924
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5355432033538818,
                        0.47433266043663025,
                        0.3363162577152252
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9439258575439453,
                        0.6031029224395752,
                        0.4333629012107849
                      ],
                      "group_within_grad_l2": [
                        3.6556369771894417,
                        1.8769078597543856,
                        5.336039849990571,
                        2.5882249444267758
                      ],
                      "head_grad_cos": [
                        0.26187086314633745,
                        0.3820802408462615,
                        0.29565064113023887
                      ],
                      "loss_by_route": [
                        1.1215277910232544,
                        1.1928536891937256,
                        1.1233766078948975,
                        1.1498160362243652
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012535172689240426,
                        0.01083461195230484,
                        0.01145535265095532,
                        0.0128388850716874
                      ]
                    },
                    {
                      "affine_l2": [
                        5.685768127441406,
                        4.480715751647949,
                        2.9461312294006348
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8549920320510864,
                        0.7453476190567017,
                        0.6546351313591003
                      ],
                      "group_within_grad_l2": [
                        5.404555749697754,
                        1.138808850752268,
                        6.065632069290186,
                        0.9928690942728385
                      ],
                      "head_grad_cos": [
                        0.10121228045728538,
                        0.2633480619016779,
                        -0.19536880758740066
                      ],
                      "loss_by_route": [
                        0.6784670352935791,
                        0.8642448782920837,
                        0.7280822992324829,
                        0.761051595211029
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013929450857176562,
                        0.015133813954889774,
                        0.012779254000633955,
                        0.014966583366913255
                      ]
                    },
                    {
                      "affine_l2": [
                        7.433779716491699,
                        6.217244625091553,
                        4.738608360290527
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9136266708374023,
                        0.740382194519043,
                        0.7476028203964233
                      ],
                      "group_within_grad_l2": [
                        6.031928254773888,
                        2.610300559690308,
                        5.704769501082513,
                        0.8708065969002542
                      ],
                      "head_grad_cos": [
                        0.4933878899123113,
                        0.5454737196067807,
                        0.39862336474498294
                      ],
                      "loss_by_route": [
                        0.8882840275764465,
                        0.8838382959365845,
                        0.8892322778701782,
                        0.8286048173904419
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.015384721220470965,
                        0.014877687208354473,
                        0.015399605166676267,
                        0.014978497754782438
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9591909050941467,
                        0.4942985773086548,
                        0.3063780665397644
                      ],
                      "group_within_grad_l2": [
                        5.734324528745445,
                        2.4715873648196367,
                        6.081200913768348,
                        3.098534453579291
                      ],
                      "head_grad_cos": [
                        0.28977948689566,
                        0.4485397756082551,
                        0.43819180281961356
                      ],
                      "loss_by_route": [
                        1.4251465797424316,
                        1.4224793910980225,
                        1.3792684078216553,
                        1.4109208583831787
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010220097610726953,
                        0.010054021375253797,
                        0.00997185637243092,
                        0.009502320550382137
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6042889356613159,
                        0.5197345614433289,
                        0.3250647187232971
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.8840718865394592,
                        0.5569314956665039,
                        0.39047127962112427
                      ],
                      "group_within_grad_l2": [
                        3.563675187980493,
                        1.7822100195084927,
                        4.937326045645691,
                        2.4595146534266332
                      ],
                      "head_grad_cos": [
                        0.299975731827828,
                        0.3664454131281917,
                        0.2610361557815384
                      ],
                      "loss_by_route": [
                        1.1058006286621094,
                        1.1638140678405762,
                        1.117587685585022,
                        1.1078259944915771
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012221682351082563,
                        0.010867932927794755,
                        0.01225228828843683,
                        0.01257752114906907
                      ]
                    },
                    {
                      "affine_l2": [
                        5.009280681610107,
                        4.286917209625244,
                        2.9307093620300293
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8325212001800537,
                        0.7463263869285583,
                        0.6492345333099365
                      ],
                      "group_within_grad_l2": [
                        5.34926113822861,
                        1.1164542740667862,
                        5.475444989202876,
                        0.8966019479266203
                      ],
                      "head_grad_cos": [
                        0.13622450431615588,
                        0.21441441261853267,
                        -0.16139953793659917
                      ],
                      "loss_by_route": [
                        0.7067381143569946,
                        0.7135998010635376,
                        0.6224359273910522,
                        0.7272337675094604
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015146930702030659,
                        0.012432517250999808,
                        0.012781748548150063,
                        0.013770068529993296
                      ]
                    },
                    {
                      "affine_l2": [
                        6.814974784851074,
                        5.927143096923828,
                        4.4952392578125
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9023745656013489,
                        0.7499637603759766,
                        0.7545088529586792
                      ],
                      "group_within_grad_l2": [
                        8.35501147936453,
                        2.4375730389067303,
                        6.62102005102044,
                        1.0480760539119676
                      ],
                      "head_grad_cos": [
                        0.4345603724316107,
                        0.5043312810369547,
                        0.25099125665114264
                      ],
                      "loss_by_route": [
                        0.9636759161949158,
                        0.9248030185699463,
                        0.9699880480766296,
                        0.8029615879058838
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015031866696978091,
                        0.015445710698259063,
                        0.015080297132954001,
                        0.012483931830502115
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9579797387123108,
                        0.4829120337963104,
                        0.3078850209712982
                      ],
                      "group_within_grad_l2": [
                        5.564523760462448,
                        2.5224998209633407,
                        5.7776922652522575,
                        3.405521020578656
                      ],
                      "head_grad_cos": [
                        0.3352699400822341,
                        0.48796493499568877,
                        0.46602918333444465
                      ],
                      "loss_by_route": [
                        1.4377021789550781,
                        1.432046890258789,
                        1.3983542919158936,
                        1.4101264476776123
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010399538790807128,
                        0.010159268043935299,
                        0.010149340378120542,
                        0.0096558784134686
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6316052675247192,
                        0.4863557517528534,
                        0.3420197367668152
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.923850953578949,
                        0.5596458315849304,
                        0.48020240664482117
                      ],
                      "group_within_grad_l2": [
                        3.398553688545825,
                        1.5424110771177744,
                        5.674434926992559,
                        2.4725716277104635
                      ],
                      "head_grad_cos": [
                        0.1781968772727813,
                        0.3800408606770644,
                        0.1818443919302748
                      ],
                      "loss_by_route": [
                        1.1243274211883545,
                        1.1967202425003052,
                        1.1462483406066895,
                        1.226293683052063
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013898708682972938,
                        0.011793271522037685,
                        0.011021607089787722,
                        0.013659455114975572
                      ]
                    },
                    {
                      "affine_l2": [
                        5.1489481925964355,
                        4.317989349365234,
                        2.8610615730285645
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.788968026638031,
                        0.730900764465332,
                        0.6628523468971252
                      ],
                      "group_within_grad_l2": [
                        6.47072453327649,
                        1.4910547541043018,
                        8.876583063151907,
                        1.2219664811934758
                      ],
                      "head_grad_cos": [
                        0.2619162209923117,
                        0.314316146241005,
                        -0.02079650960508008
                      ],
                      "loss_by_route": [
                        0.7155994176864624,
                        0.8666406869888306,
                        0.7114993333816528,
                        0.8603106737136841
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014894059335347265,
                        0.015430773244588636,
                        0.01400590199045837,
                        0.01545590697787702
                      ]
                    },
                    {
                      "affine_l2": [
                        7.095459938049316,
                        6.261674404144287,
                        4.47538423538208
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7865317463874817,
                        0.653493344783783,
                        0.7733337879180908
                      ],
                      "group_within_grad_l2": [
                        8.355937003854072,
                        2.5300234801838166,
                        7.324883560086378,
                        0.7418683621241186
                      ],
                      "head_grad_cos": [
                        0.5201825740148591,
                        0.5730940754310088,
                        0.30573675439535664
                      ],
                      "loss_by_route": [
                        0.9270349740982056,
                        0.8056614398956299,
                        0.8804656267166138,
                        0.9607910513877869
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015264763263985515,
                        0.014645131683209911,
                        0.015361094846874599,
                        0.015395146034279605
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9360775351524353,
                        0.49408507347106934,
                        0.30739322304725647
                      ],
                      "group_within_grad_l2": [
                        5.102542582647669,
                        2.477010952067713,
                        6.2003293842954,
                        3.1901538643697496
                      ],
                      "head_grad_cos": [
                        0.3237686484606072,
                        0.47471882944396127,
                        0.46748436771573243
                      ],
                      "loss_by_route": [
                        1.4249439239501953,
                        1.4495515823364258,
                        1.4136945009231567,
                        1.4129869937896729
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010294978972524405,
                        0.010129645001143217,
                        0.010382900713011622,
                        0.010020969435572624
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5273094773292542,
                        0.44956809282302856,
                        0.3360932469367981
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9214974045753479,
                        0.5543265342712402,
                        0.4125233292579651
                      ],
                      "group_within_grad_l2": [
                        2.9262147386707253,
                        1.6048623083079092,
                        5.919195884574579,
                        2.4259992186561976
                      ],
                      "head_grad_cos": [
                        0.27592505583248,
                        0.4632092380341383,
                        0.14557558610992816
                      ],
                      "loss_by_route": [
                        1.1835911273956299,
                        1.209114909172058,
                        1.1679227352142334,
                        1.240570306777954
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013673812500201166,
                        0.012106063310056925,
                        0.011497189989313483,
                        0.012326134368777275
                      ]
                    },
                    {
                      "affine_l2": [
                        4.809670448303223,
                        4.305307388305664,
                        2.698561429977417
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.6923637986183167,
                        0.7237755060195923,
                        0.6676952838897705
                      ],
                      "group_within_grad_l2": [
                        5.58484496862794,
                        1.2859458303591766,
                        6.179013641786174,
                        1.137408746597889
                      ],
                      "head_grad_cos": [
                        0.14972932730816862,
                        0.34985243749152156,
                        -0.0014647549002568556
                      ],
                      "loss_by_route": [
                        0.749701738357544,
                        0.7331289052963257,
                        0.6883474588394165,
                        0.7709459066390991
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015093204332515597,
                        0.014516379276756197,
                        0.012854989152401686,
                        0.014548476276104338
                      ]
                    },
                    {
                      "affine_l2": [
                        6.162014961242676,
                        6.001635551452637,
                        4.3429083824157715
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.782808244228363,
                        0.7062529921531677,
                        0.7459778189659119
                      ],
                      "group_within_grad_l2": [
                        5.455348369455391,
                        2.20096884105897,
                        6.330526397522551,
                        0.8590815553019151
                      ],
                      "head_grad_cos": [
                        0.4952759388425171,
                        0.5053139338138761,
                        0.35260077443197074
                      ],
                      "loss_by_route": [
                        0.9519791603088379,
                        0.8985642194747925,
                        0.9636482000350952,
                        1.0064131021499634
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014725859742611647,
                        0.014709197683259845,
                        0.014649919932708144,
                        0.014937493102479493
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9941418170928955,
                        0.5007221102714539,
                        0.2931862473487854
                      ],
                      "group_within_grad_l2": [
                        5.684916272191101,
                        2.3975898075115327,
                        6.120547832633734,
                        2.8407156390808828
                      ],
                      "head_grad_cos": [
                        0.2669168394185879,
                        0.4165086026380099,
                        0.36755813411522614
                      ],
                      "loss_by_route": [
                        1.4355762004852295,
                        1.4714316129684448,
                        1.4148615598678589,
                        1.4056447744369507
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010307417251169682,
                        0.010191624518483877,
                        0.010417893063277006,
                        0.0103209363296628
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6677494645118713,
                        0.5500551462173462,
                        0.3001846671104431
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.981635570526123,
                        0.5991398692131042,
                        0.4181574881076813
                      ],
                      "group_within_grad_l2": [
                        3.315314251655002,
                        1.5220299490137263,
                        3.296661921379705,
                        2.2728608908043526
                      ],
                      "head_grad_cos": [
                        0.14374260172920444,
                        0.3640080490942955,
                        0.0843623294512576
                      ],
                      "loss_by_route": [
                        1.20231294631958,
                        1.2287218570709229,
                        1.2127529382705688,
                        1.291421890258789
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013790104538202286,
                        0.01216652151197195,
                        0.012253853026777506,
                        0.012988371541723609
                      ]
                    },
                    {
                      "affine_l2": [
                        5.728860855102539,
                        4.573722839355469,
                        2.580873727798462
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9599277377128601,
                        0.7711825370788574,
                        0.6840267181396484
                      ],
                      "group_within_grad_l2": [
                        5.03593322887644,
                        1.1578897868022446,
                        6.18163402543944,
                        1.3745889642701208
                      ],
                      "head_grad_cos": [
                        0.23893786806970418,
                        0.3031467072444821,
                        0.09622302798557333
                      ],
                      "loss_by_route": [
                        0.7441439628601074,
                        0.8717993497848511,
                        0.7402324676513672,
                        0.8482985496520996
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014862228481433704,
                        0.014200861565768719,
                        0.012341722438577563,
                        0.014947333722375333
                      ]
                    },
                    {
                      "affine_l2": [
                        7.371400833129883,
                        6.055867671966553,
                        4.057334899902344
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9572147727012634,
                        0.7396336197853088,
                        0.7827377319335938
                      ],
                      "group_within_grad_l2": [
                        9.324027631244917,
                        2.023407879415863,
                        6.984692808027705,
                        0.9319635490947324
                      ],
                      "head_grad_cos": [
                        0.23323000740437227,
                        0.29108082463946017,
                        0.08277843949604537
                      ],
                      "loss_by_route": [
                        1.154101848602295,
                        0.9596800804138184,
                        1.0022404193878174,
                        0.8538830876350403
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015601301141161261,
                        0.015118758659809828,
                        0.01559577098396403,
                        0.012584214186063036
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed10-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        1.0214041471481323,
                        0.5121782422065735,
                        0.3021516799926758
                      ],
                      "group_within_grad_l2": [
                        6.704387964937459,
                        2.4670201637201057,
                        5.622176335670113,
                        2.3531187571631462
                      ],
                      "head_grad_cos": [
                        0.17206152112601136,
                        0.3479063350362948,
                        0.3298490626791838
                      ],
                      "loss_by_route": [
                        1.4338328838348389,
                        1.4755151271820068,
                        1.4197022914886475,
                        1.4057230949401855
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01022650534287095,
                        0.010434156516566873,
                        0.010612493846565485,
                        0.01045964751392603
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6057431697845459,
                        0.5460320711135864,
                        0.29344701766967773
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0468868017196655,
                        0.5940079092979431,
                        0.46731844544410706
                      ],
                      "group_within_grad_l2": [
                        3.817208749890103,
                        1.8218670357550684,
                        5.666440035838629,
                        2.3652400248090446
                      ],
                      "head_grad_cos": [
                        0.1605036221976259,
                        0.4505458520767402,
                        0.24935391326779371
                      ],
                      "loss_by_route": [
                        1.2607815265655518,
                        1.2140319347381592,
                        1.236098289489746,
                        1.2604997158050537
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.01286815432831645,
                        0.011838881764560938,
                        0.013922195823397487,
                        0.013526741415262222
                      ]
                    },
                    {
                      "affine_l2": [
                        5.655974864959717,
                        4.8138604164123535,
                        2.466865062713623
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9851049184799194,
                        0.8535793423652649,
                        0.704556941986084
                      ],
                      "group_within_grad_l2": [
                        5.553661998830613,
                        1.2708405527181494,
                        6.215551319663976,
                        1.1215331869431597
                      ],
                      "head_grad_cos": [
                        0.17559230685507343,
                        0.19822389498773854,
                        0.09180018995373986
                      ],
                      "loss_by_route": [
                        0.7008947134017944,
                        0.8119710087776184,
                        0.7018842101097107,
                        0.7184281349182129
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013639615615829825,
                        0.013083336409181356,
                        0.013645676197484136,
                        0.014521894452627748
                      ]
                    },
                    {
                      "affine_l2": [
                        7.159542560577393,
                        6.222686767578125,
                        3.7712905406951904
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        1.0137637853622437,
                        0.7851186990737915,
                        0.7712282538414001
                      ],
                      "group_within_grad_l2": [
                        4.081925356835985,
                        0.9327441167980354,
                        5.58035186355504,
                        0.8521715652488441
                      ],
                      "head_grad_cos": [
                        0.19549783580521185,
                        0.1999319070234313,
                        0.09142176382101236
                      ],
                      "loss_by_route": [
                        0.9091423749923706,
                        0.9077727794647217,
                        0.8557143211364746,
                        0.9724481105804443
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013239762280136347,
                        0.014734306954778731,
                        0.014730270559084602,
                        0.014973706798627973
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed11-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9190434217453003,
                        0.4618111848831177,
                        0.31727334856987
                      ],
                      "group_within_grad_l2": [
                        3.911189017714342,
                        1.5090053008759934,
                        6.802100476216627,
                        1.609700511686294
                      ],
                      "head_grad_cos": [
                        0.05456348585140511,
                        0.17626129415842273,
                        0.003318797733138378
                      ],
                      "loss_by_route": [
                        1.3783221244812012,
                        1.407705307006836,
                        1.3846851587295532,
                        1.3708319664001465
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009862875333055854,
                        0.010067528346553445,
                        0.010192221961915493,
                        0.010674512945115566
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7296375632286072,
                        0.6102657318115234,
                        0.3355402946472168
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0144033432006836,
                        0.5745983719825745,
                        0.40398871898651123
                      ],
                      "group_within_grad_l2": [
                        3.153461044739815,
                        2.1595730119516885,
                        5.0480713016719925,
                        1.8304493998482128
                      ],
                      "head_grad_cos": [
                        0.2013154444141434,
                        0.3564015320142037,
                        0.13404475302428254
                      ],
                      "loss_by_route": [
                        1.2404515743255615,
                        1.2402770519256592,
                        1.2645471096038818,
                        1.2621155977249146
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012815218418836594,
                        0.011241432977840304,
                        0.012427431414835155,
                        0.012153773568570614
                      ]
     
```
