# State 阅读分段 42

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[20500000, 21000000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
   3
                      ],
                      [
                        9,
                        8,
                        106,
                        21
                      ],
                      [
                        14,
                        3,
                        45,
                        82
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      145,
                      143,
                      180,
                      108
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.0,
                      "cross_errors_saved": -68,
                      "feet_tongue_direct": 72.91666666666667,
                      "group_accuracy": 88.19444444444444,
                      "group_errors": 68,
                      "hand_pred_pct": 50.0,
                      "hand_to_other": 34,
                      "left_hits": 101,
                      "nll_group": 0.34219012637143376,
                      "nll_within": 0.5044830060488228,
                      "other_to_hand": 34,
                      "right_hits": 109,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 85.35879629629629,
                      "within_blocked": 44,
                      "within_correct": 442,
                      "within_errors_saved": -110
                    },
                    "macro_f1_pct": 69.0914614424334,
                    "minimum_count_errors": 37,
                    "nll": 0.8466731324202565,
                    "pairwise_auc": {
                      "0-1": 0.9052372685185185,
                      "0-2": 0.9485918209876543,
                      "0-3": 0.93359375,
                      "1-2": 0.9695216049382716,
                      "1-3": 0.9729456018518519,
                      "2-3": 0.8019386574074074
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 75.69444444444444,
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
                  "Q": {
                    "brier": 0.45945549517917406,
                    "confusion": [
                      [
                        101,
                        27,
                        11,
                        5
                      ],
                      [
                        34,
                        99,
                        11,
                        0
                      ],
                      [
                        10,
                        6,
                        104,
                        24
                      ],
                      [
                        16,
                        3,
                        47,
                        78
                      ]
                    ],
                    "correct": 382,
                    "counts": [
                      161,
                      135,
                      173,
                      107
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -62,
                      "feet_tongue_direct": 72.22222222222223,
                      "group_accuracy": 89.23611111111111,
                      "group_errors": 62,
                      "hand_pred_pct": 51.388888888888886,
                      "hand_to_other": 27,
                      "left_hits": 101,
                      "nll_group": 0.31534416930903447,
                      "nll_within": 0.5349852186549503,
                      "other_to_hand": 35,
                      "right_hits": 99,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 83.7914737654321,
                      "within_blocked": 44,
                      "within_correct": 426,
                      "within_errors_saved": -132
                    },
                    "macro_f1_pct": 66.24094662758797,
                    "minimum_count_errors": 46,
                    "nll": 0.8503293879639846,
                    "pairwise_auc": {
                      "0-1": 0.8687789351851852,
                      "0-2": 0.9528356481481481,
                      "0-3": 0.9321952160493827,
                      "1-2": 0.9732349537037037,
                      "1-3": 0.9720775462962963,
                      "2-3": 0.8070505401234568
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 68.75,
                      "2": 72.22222222222223,
                      "3": 54.166666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.4601699336546397,
                    "confusion": [
                      [
                        86,
                        35,
                        15,
                        8
                      ],
                      [
                        22,
                        116,
                        5,
                        1
                      ],
                      [
                        9,
                        10,
                        101,
                        24
                      ],
                      [
                        13,
                        4,
                        42,
                        85
                      ]
                    ],
                    "correct": 388,
                    "counts": [
                      130,
                      165,
                      163,
                      118
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "cross_errors_saved": -65,
                      "feet_tongue_direct": 74.30555555555556,
                      "group_accuracy": 88.71527777777777,
                      "group_errors": 65,
                      "hand_pred_pct": 51.21527777777778,
                      "hand_to_other": 29,
                      "left_hits": 86,
                      "nll_group": 0.32726570175763414,
                      "nll_within": 0.5250502119199658,
                      "other_to_hand": 36,
                      "right_hits": 116,
                      "true_hand_direct": 77.08333333333333,
                      "within_auc": 83.64679783950618,
                      "within_blocked": 48,
                      "within_correct": 436,
                      "within_errors_saved": -123
                    },
                    "macro_f1_pct": 67.13454264060412,
                    "minimum_count_errors": 40,
                    "nll": 0.8523159136776,
                    "pairwise_auc": {
                      "0-1": 0.8695023148148148,
                      "0-2": 0.9573206018518519,
                      "0-3": 0.9339313271604939,
                      "1-2": 0.9695698302469136,
                      "1-3": 0.9701003086419753,
                      "2-3": 0.8034336419753086
                    },
                    "recall_pct": {
                      "0": 59.72222222222222,
                      "1": 80.55555555555556,
                      "2": 70.13888888888889,
                      "3": 59.02777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed6-outer1": {
                  "M4": {
                    "brier": 0.6611324142484529,
                    "confusion": [
                      [
                        43,
                        23,
                        58,
                        20
                      ],
                      [
                        19,
                        47,
                        56,
                        22
                      ],
                      [
                        9,
                        10,
                        108,
                        17
                      ],
                      [
                        11,
                        34,
                        34,
                        65
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      82,
                      114,
                      256,
                      124
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.972222222222221,
                      "cross_errors_saved": -220,
                      "feet_tongue_direct": 71.875,
                      "group_accuracy": 61.80555555555556,
                      "group_errors": 220,
                      "hand_pred_pct": 34.02777777777778,
                      "hand_to_other": 156,
                      "left_hits": 43,
                      "nll_group": 0.6808569120777798,
                      "nll_within": 0.552175420953538,
                      "other_to_hand": 64,
                      "right_hits": 47,
                      "true_hand_direct": 68.75,
                      "within_auc": 80.02025462962963,
                      "within_blocked": 142,
                      "within_correct": 405,
                      "within_errors_saved": -93
                    },
                    "macro_f1_pct": 44.24866713970792,
                    "minimum_count_errors": 112,
                    "nll": 1.2330323330313178,
                    "pairwise_auc": {
                      "0-1": 0.7596932870370371,
                      "0-2": 0.7752218364197531,
                      "0-3": 0.7820698302469136,
                      "1-2": 0.8017939814814815,
                      "1-3": 0.7176890432098766,
                      "2-3": 0.8407118055555556
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 32.638888888888886,
                      "2": 75.0,
                      "3": 45.138888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6769775682461822,
                    "confusion": [
                      [
                        36,
                        31,
                        37,
                        40
                      ],
                      [
                        8,
                        61,
                        34,
                        41
                      ],
                      [
                        5,
                        19,
                        82,
                        38
                      ],
                      [
                        19,
                        30,
                        9,
                        86
                      ]
                    ],
                    "correct": 265,
                    "counts": [
                      68,
                      141,
                      162,
                      205
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.715277777777779,
                      "cross_errors_saved": -225,
                      "feet_tongue_direct": 73.95833333333333,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_pred_pct": 36.28472222222222,
                      "hand_to_other": 152,
                      "left_hits": 36,
                      "nll_group": 0.6962940419891044,
                      "nll_within": 0.5582280137026234,
                      "other_to_hand": 73,
                      "right_hits": 61,
                      "true_hand_direct": 68.05555555555556,
                      "within_auc": 80.16010802469135,
                      "within_blocked": 144,
                      "within_correct": 409,
                      "within_errors_saved": -86
                    },
                    "macro_f1_pct": 44.9119301396024,
                    "minimum_count_errors": 79,
                    "nll": 1.2545220556917278,
                    "pairwise_auc": {
                      "0-1": 0.7744020061728395,
                      "0-2": 0.7335551697530864,
                      "0-3": 0.6739486882716049,
                      "1-2": 0.7887731481481481,
                      "1-3": 0.6918402777777778,
                      "2-3": 0.8288001543209876
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 42.361111111111114,
                      "2": 56.94444444444444,
                      "3": 59.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.6559244483968437,
                    "confusion": [
                      [
                        40,
                        17,
                        47,
                        40
                      ],
                      [
                        11,
                        56,
                        36,
                        41
                      ],
                      [
                        5,
                        19,
                        93,
                        27
                      ],
                      [
                        12,
                        24,
                        19,
                        89
                      ]
                    ],
                    "correct": 278,
                    "counts": [
                      68,
                      116,
                      195,
                      197
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 18.055555555555557,
                      "cross_errors_saved": -224,
                      "feet_tongue_direct": 76.73611111111111,
                      "group_accuracy": 61.111111111111114,
                      "group_errors": 224,
                      "hand_pred_pct": 31.944444444444443,
                      "hand_to_other": 164,
                      "left_hits": 40,
                      "nll_group": 0.6820409680732382,
                      "nll_within": 0.5438672440562313,
                      "other_to_hand": 60,
                      "right_hits": 56,
                      "true_hand_direct": 68.40277777777777,
                      "within_auc": 80.29272762345678,
                      "within_blocked": 140,
                      "within_correct": 418,
                      "within_errors_saved": -74
                    },
                    "macro_f1_pct": 46.969860565107766,
                    "minimum_count_errors": 104,
                    "nll": 1.2259082121294693,
                    "pairwise_auc": {
                      "0-1": 0.7635995370370371,
                      "0-2": 0.7515432098765432,
                      "0-3": 0.7426697530864198,
                      "1-2": 0.7830825617283951,
                      "1-3": 0.7358699845679012,
                      "2-3": 0.8422550154320988
                    },
                    "recall_pct": {
                      "0": 27.77777777777778,
                      "1": 38.888888888888886,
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
                  "W": {
                    "brier": 0.6593133793652808,
                    "confusion": [
                      [
                        33,
                        17,
                        52,
                        42
                      ],
                      [
                        8,
                        51,
                        46,
                        39
                      ],
                      [
                        7,
                        10,
                        99,
                        28
                      ],
                      [
                        10,
                        19,
                        17,
                        98
                      ]
                    ],
                    "correct": 281,
                    "counts": [
                      58,
                      97,
                      214,
                      207
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 23.09027777777778,
                      "cross_errors_saved": -225,
                      "feet_tongue_direct": 76.73611111111111,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_pred_pct": 26.90972222222222,
                      "hand_to_other": 179,
                      "left_hits": 33,
                      "nll_group": 0.6976221359729541,
                      "nll_within": 0.5320828593874392,
                      "other_to_hand": 46,
                      "right_hits": 51,
                      "true_hand_direct": 69.09722222222223,
                      "within_auc": 80.8473186728395,
                      "within_blocked": 139,
                      "within_correct": 420,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 46.536159297325774,
                    "minimum_count_errors": 133,
                    "nll": 1.2297049953603933,
                    "pairwise_auc": {
                      "0-1": 0.7649498456790124,
                      "0-2": 0.763695987654321,
                      "0-3": 0.7508680555555556,
                      "1-2": 0.7862172067901234,
                      "1-3": 0.7479745370370371,
                      "2-3": 0.8519965277777778
                    },
                    "recall_pct": {
                      "0": 22.916666666666668,
                      "1": 35.416666666666664,
                      "2": 68.75,
                      "3": 68.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed6-outer2": {
                  "M4": {
                    "brier": 0.3070272767598957,
                    "confusion": [
                      [
                        127,
                        3,
                        7,
                        7
                      ],
                      [
                        26,
                        99,
                        13,
                        6
                      ],
                      [
                        12,
                        6,
                        117,
                        9
                      ],
                      [
                        7,
                        8,
                        6,
                        123
                      ]
                    ],
                    "correct": 466,
                    "counts": [
                      172,
                      116,
                      143,
                      145
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.0,
                      "cross_errors_saved": -66,
                      "feet_tongue_direct": 92.36111111111111,
                      "group_accuracy": 88.54166666666667,
                      "group_errors": 66,
                      "hand_pred_pct": 50.0,
                      "hand_to_other": 33,
                      "left_hits": 127,
                      "nll_group": 0.33395222643620043,
                      "nll_within": 0.26713973741134533,
                      "other_to_hand": 33,
                      "right_hits": 99,
                      "true_hand_direct": 88.54166666666667,
                      "within_auc": 96.71344521604938,
                      "within_blocked": 55,
                      "within_correct": 521,
                      "within_errors_saved": -44
                    },
                    "macro_f1_pct": 80.79695032525534,
                    "minimum_count_errors": 29,
                    "nll": 0.6010919638475456,
                    "pairwise_auc": {
                      "0-1": 0.9592978395061729,
                      "0-2": 0.9782503858024691,
                      "0-3": 0.9727527006172839,
                      "1-2": 0.9823013117283951,
                      "1-3": 0.9768518518518519,
                      "2-3": 0.9749710648148148
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 68.75,
                      "2": 81.25,
                      "3": 85.41666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.31872927444246235,
                    "confusion": [
                      [
                        113,
                        6,
                        20,
                        5
                      ],
                      [
                        13,
                        110,
                        15,
                        6
                      ],
                      [
                        9,
                        3,
                        126,
                        6
                      ],
                      [
                        10,
                        3,
                        9,
                        122
                      ]
                    ],
                    "correct": 471,
                    "counts": [
                      145,
                      122,
                      170,
                      139
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -71,
                      "feet_tongue_direct": 91.66666666666667,
                      "group_accuracy": 87.67361111111111,
                      "group_errors": 71,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 46,
                      "left_hits": 113,
                      "nll_group": 0.34946096541538985,
                      "nll_within": 0.2693865561097849,
                      "other_to_hand": 25,
                      "right_hits": 110,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 97.14506172839506,
                      "within_blocked": 53,
                      "within_correct": 524,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 81.84532932524104,
                    "minimum_count_errors": 27,
                    "nll": 0.6188475215251747,
                    "pairwise_auc": {
                      "0-1": 0.9679783950617284,
                      "0-2": 0.9510995370370371,
                      "0-3": 0.9625289351851852,
                      "1-2": 0.9800347222222222,
                      "1-3": 0.9823013117283951,
                      "2-3": 0.9749228395061729
                    },
                    "recall_pct": {
                      "0": 78.47222222222223,
                      "1": 76.38888888888889,
                      "2": 87.5,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.29172150267484703,
                    "confusion": [
                      [
                        120,
                        8,
                        11,
                        5
                      ],
                      [
                        16,
                        115,
                        10,
                        3
                      ],
                      [
                        11,
                        6,
                        120,
                        7
                      ],
                      [
                        7,
                        6,
                        10,
                        121
                      ]
                    ],
                    "correct": 476,
                    "counts": [
                      154,
                      135,
                      151,
                      136
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "cross_errors_saved": -59,
                      "feet_tongue_direct": 91.66666666666667,
                      "group_accuracy": 89.75694444444444,
                      "group_errors": 59,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 29,
                      "left_hits": 120,
                      "nll_group": 0.3157442652387686,
                      "nll_within": 0.26156387586724283,
                      "other_to_hand": 30,
                      "right_hits": 115,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 96.77613811728395,
                      "within_blocked": 48,
                      "within_correct": 524,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 82.68967309232555,
                    "minimum_count_errors": 17,
                    "nll": 0.5773081411060116,
                    "pairwise_auc": {
                      "0-1": 0.9584780092592593,
                      "0-2": 0.9707754629629629,
                      "0-3": 0.9681712962962963,
                      "1-2": 0.9870756172839507,
                      "1-3": 0.9813368055555556,
                      "2-3": 0.9770447530864198
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 79.86111111111111,
                      "2": 83.33333333333333,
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
                    "brier": 0.31353578986524994,
                    "confusion": [
                      [
                        117,
                        11,
                        12,
                        4
                      ],
                      [
                        15,
                        119,
                        7,
                        3
                      ],
                      [
                        10,
                        9,
                        119,
                        6
                      ],
                      [
                        11,
                        9,
                        9,
                        115
                      ]
                    ],
                    "correct": 470,
                    "counts": [
                      153,
                      148,
                      147,
                      128
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "cross_errors_saved": -65,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 88.71527777777777,
                      "group_errors": 65,
                      "hand_pred_pct": 52.25694444444444,
                      "hand_to_other": 26,
                      "left_hits": 117,
                      "nll_group": 0.35117060456235394,
                      "nll_within": 0.2653468698076575,
                      "other_to_hand": 39,
                      "right_hits": 119,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 96.6796875,
                      "within_blocked": 52,
                      "within_correct": 522,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 81.66012330327877,
                    "minimum_count_errors": 16,
                    "nll": 0.6165174743700113,
                    "pairwise_auc": {
                      "0-1": 0.9557773919753086,
                      "0-2": 0.9721739969135802,
                      "0-3": 0.9711612654320988,
                      "1-2": 0.9811921296296297,
                      "1-3": 0.9755015432098766,
                      "2-3": 0.9778163580246914
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 82.63888888888889,
                      "2": 82.63888888888889,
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
                "seed6-outer3": {
                  "M4": {
                    "brier": 0.587547852835356,
                    "confusion": [
                      [
                        54,
                        32,
                        54,
                        4
                      ],
                      [
                        10,
                        91,
                        39,
                        4
                      ],
                      [
                        11,
                        24,
                        98,
                        11
                      ],
                      [
                        7,
                        36,
                        33,
                        68
                      ]
                    ],
                    "correct": 311,
                    "counts": [
                      82,
                      183,
                      224,
                      87
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.9930555555555554,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 77.77777777777777,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_pred_pct": 46.00694444444444,
                      "hand_to_other": 101,
                      "left_hits": 54,
                      "nll_group": 0.5583223597173662,
                      "nll_within": 0.5025569572589182,
                      "other_to_hand": 78,
                      "right_hits": 91,
                      "true_hand_direct": 75.0,
                      "within_auc": 85.86033950617283,
                      "within_blocked": 129,
                      "within_correct": 440,
                      "within_errors_saved": -86
                    },
                    "macro_f1_pct": 53.89510785347134,
                    "minimum_count_errors": 119,
                    "nll": 1.0608793169762845,
                    "pairwise_auc": {
                      "0-1": 0.8499710648148148,
                      "0-2": 0.7975019290123457,
                      "0-3": 0.9378858024691358,
                      "1-2": 0.8410976080246914,
                      "1-3": 0.9017650462962963,
                      "2-3": 0.867235725308642
                    },
                    "recall_pct": {
                      "0": 37.5,
                      "1": 63.19444444444444,
                      "2": 68.05555555555556,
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
                    "brier": 0.6188184399134822,
                    "confusion": [
                      [
                        34,
                        35,
                        67,
                        8
                      ],
                      [
                        6,
                        98,
                        36,
                        4
                      ],
                      [
                        10,
                        25,
                        96,
                        13
                      ],
                      [
                        1,
                        29,
                        39,
                        75
                      ]
                    ],
                    "correct": 303,
                    "counts": [
                      51,
                      187,
                      238,
                      100
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.680555555555555,
                      "cross_errors_saved": -180,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 68.75,
                      "group_errors": 180,
                      "hand_pred_pct": 41.31944444444444,
                      "hand_to_other": 115,
                      "left_hits": 34,
                      "nll_group": 0.5882758683255709,
                      "nll_within": 0.5437191243284026,
                      "other_to_hand": 65,
                      "right_hits": 98,
                      "true_hand_direct": 71.875,
                      "within_auc": 84.11699459876543,
                      "within_blocked": 119,
                      "within_correct": 422,
                      "within_errors_saved": -93
                    },
                    "macro_f1_pct": 51.45587158078663,
                    "minimum_count_errors": 137,
                    "nll": 1.1319949926539736,
                    "pairwise_auc": {
                      "0-1": 0.834008487654321,
                      "0-2": 0.7420428240740741,
                      "0-3": 0.9185956790123457,
                      "1-2": 0.8254726080246914,
                      "1-3": 0.908227237654321,
                      "2-3": 0.8483314043209876
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 68.05555555555556,
                      "2": 66.66666666666667,
                      "3": 52.083333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.6165140732183966,
                    "confusion": [
                      [
                        34,
                        31,
                        72,
                        7
                      ],
                      [
                        7,
                        100,
                        33,
                        4
                      ],
                      [
                        6,
                        28,
                        100,
                        10
                      ],
                      [
                        3,
                        33,
                        40,
                        68
                      ]
                    ],
                    "correct": 302,
                    "counts": [
                      50,
                      192,
                      245,
                      89
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.986111111111111,
                      "cross_errors_saved": -186,
                      "feet_tongue_direct": 77.43055555555556,
                      "group_accuracy": 67.70833333333333,
                      "group_errors": 186,
                      "hand_pred_pct": 42.013888888888886,
                      "hand_to_other": 116,
                      "left_hits": 34,
                      "nll_group": 0.576940772835996,
                      "nll_within": 0.5466729267288913,
                      "other_to_hand": 70,
                      "right_hits": 100,
                      "true_hand_direct": 69.09722222222223,
                      "within_auc": 85.13213734567901,
                      "within_blocked": 120,
                      "within_correct": 422,
                      "within_errors_saved": -88
                    },
                    "macro_f1_pct": 51.08958409402011,
                    "minimum_count_errors": 149,
                    "nll": 1.1236136995648875,
                    "pairwise_auc": {
                      "0-1": 0.8486689814814815,
                      "0-2": 0.7727623456790124,
                      "0-3": 0.9260223765432098,
                      "1-2": 0.8349729938271605,
                      "1-3": 0.9060570987654321,
                      "2-3": 0.8539737654320988
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 69.44444444444444,
                      "2": 69.44444444444444,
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
                    "brier": 0.6156712142985676,
                    "confusion": [
                      [
                        42,
                        33,
                        64,
                        5
                      ],
                      [
                        8,
                        88,
                        44,
                        4
                      ],
                      [
                        9,
                        19,
                        105,
                        11
                      ],
                      [
                        3,
                        31,
                        51,
                        59
                      ]
                    ],
                    "correct": 294,
                    "counts": [
                      62,
                      171,
                      264,
                      79
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.54861111111111,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_pred_pct": 40.451388888888886,
                      "hand_to_other": 117,
                      "left_hits": 42,
                      "nll_group": 0.5795379987534146,
                      "nll_within": 0.5339425919370877,
                      "other_to_hand": 62,
                      "right_hits": 88,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 84.98263888888889,
                      "within_blocked": 123,
                      "within_correct": 417,
                      "within_errors_saved": -103
                    },
                    "macro_f1_pct": 50.258775335928554,
                    "minimum_count_errors": 147,
                    "nll": 1.1134805906905023,
                    "pairwise_auc": {
                      "0-1": 0.8383969907407407,
                      "0-2": 0.7749807098765432,
                      "0-3": 0.9236593364197531,
                      "1-2": 0.8343942901234568,
                      "1-3": 0.8857542438271605,
                      "2-3": 0.8612557870370371
                    },
                    "recall_pct": {
                      "0": 29.166666666666668,
                      "1": 61.111111111111114,
                      "2": 72.91666666666667,
                      "3": 40.97222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed6-outer4": {
                  "M4": {
                    "brier": 0.6364678930208698,
                    "confusion": [
                      [
                        134,
                        10,
                        0,
                        0
                      ],
                      [
                        23,
                        119,
                        0,
                        2
                      ],
                      [
                        68,
                        50,
                        25,
                        1
                      ],
                      [
                        76,
                        62,
                        1,
                        5
                      ]
                    ],
                    "correct": 283,
                    "counts": [
                      301,
                      241,
                      26,
                      8
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 44.09722222222222,
                      "cross_errors_saved": -258,
                      "feet_tongue_direct": 79.16666666666667,
                      "group_accuracy": 55.208333333333336,
                      "group_errors": 258,
                      "hand_pred_pct": 94.09722222222223,
                      "hand_to_other": 2,
                      "left_hits": 134,
                      "nll_group": 0.8246819902459042,
                      "nll_within": 0.39656115735972136,
                      "other_to_hand": 256,
                      "right_hits": 119,
                      "true_hand_direct": 88.54166666666667,
                      "within_auc": 92.7879050925926,
                      "within_blocked": 200,
                      "within_correct": 483,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 39.50840324840221,
                    "minimum_count_errors": 254,
                    "nll": 1.2212431476056256,
                    "pairwise_auc": {
                      "0-1": 0.9476755401234568,
                      "0-2": 0.9333043981481481,
                      "0-3": 0.8433641975308642,
                      "1-2": 0.9151716820987654,
                      "1-3": 0.8121141975308642,
                      "2-3": 0.9080825617283951
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 82.63888888888889,
                      "2": 17.36111111111111,
                      "3": 3.4722222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6744286847904439,
                    "confusion": [
                      [
                        142,
                        2,
                        0,
                        0
                      ],
                      [
                        54,
                        87,
                        1,
                        2
                      ],
                      [
                        98,
                        28,
                        18,
                        0
                      ],
                      [
                        121,
                        21,
                        0,
                        2
                      ]
                    ],
                    "correct": 249,
                    "counts": [
                      415,
                      138,
                      19,
                      4
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.00694444444444,
                      "cross_errors_saved": -271,
                      "feet_tongue_direct": 78.81944444444444,
                      "group_accuracy": 52.951388888888886,
                      "group_errors": 271,
                      "hand_pred_pct": 96.00694444444444,
                      "hand_to_other": 3,
                      "left_hits": 142,
                      "nll_group": 0.8280948219760075,
                      "nll_within": 0.43572633268690003,
                      "other_to_hand": 268,
                      "right_hits": 87,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 93.3473186728395,
                      "within_blocked": 209,
                      "within_correct": 458,
                      "within_errors_saved": -56
                    },
                    "macro_f1_pct": 34.323932219343284,
                    "minimum_count_errors": 271,
                    "nll": 1.2638211546629075,
                    "pairwise_auc": {
                      "0-1": 0.9500868055555556,
                      "0-2": 0.9397183641975309,
                      "0-3": 0.8475115740740741,
                      "1-2": 0.882860725308642,
                      "1-3": 0.8011670524691358,
                      "2-3": 0.9168595679012346
                    },
                    "recall_pct": {
                      "0": 98.61111111111111,
                      "1": 60.416666666666664,
                      "2": 12.5,
                      "3": 1.3888888888888888
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.6727421240602239,
                    "confusion": [
                      [
                        142,
                        2,
                        0,
                        0
                      ],
                      [
                        41,
                        98,
                        3,
                        2
                      ],
                      [
                        93,
                        30,
                        21,
                        0
                      ],
                      [
                        111,
                        30,
                        1,
                        2
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      387,
                      160,
                      25,
                      4
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 44.96527777777778,
                      "cross_errors_saved": -269,
                      "feet_tongue_direct": 81.94444444444444,
                      "group_accuracy": 53.298611111111114,
                      "group_errors": 269,
                      "hand_pred_pct": 94.96527777777777,
                      "hand_to_other": 5,
                      "left_hits": 142,
                      "nll_group": 0.8860877274501937,
                      "nll_within": 0.3935924706559338,
                      "other_to_hand": 264,
                      "right_hits": 98,
                      "true_hand_direct": 84.02777777777777,
                      "within_auc": 93.67766203703704,
                      "within_blocked": 215,
                      "within_correct": 478,
                      "within_errors_saved": -44
                    },
                    "macro_f1_pct": 36.37811259654737,
                    "minimum_count_errors": 259,
                    "nll": 1.2796801981061274,
                    "pairwise_auc": {
                      "0-1": 0.9604552469135802,
                      "0-2": 0.9252025462962963,
                      "0-3": 0.8442804783950617,
                      "1-2": 0.9092881944444444,
                      "1-3": 0.8093653549382716,
                      "2-3": 0.9130979938271605
                    },
                    "recall_pct": {
                      "0": 98.61111111111111,
                      "1": 68.05555555555556,
                      "2": 14.583333333333334,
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
                    "brier": 0.6446385131420017,
                    "confusion": [
                      [
                        141,
                        2,
                        0,
                        1
                      ],
                      [
                        30,
                        111,
                        0,
                        3
                      ],
                      [
                        74,
                        41,
                        28,
                        1
                      ],
                      [
                        95,
                        45,
                        0,
                        4
                      ]
                    ],
                    "correct": 284,
                    "counts": [
                      340,
                      199,
                      28,
                      9
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 43.576388888888886,
                      "cross_errors_saved": -259,
                      "feet_tongue_direct": 80.55555555555556,
                      "group_accuracy": 55.03472222222222,
                      "group_errors": 259,
                      "hand_pred_pct": 93.57638888888889,
                      "hand_to_other": 4,
                      "left_hits": 141,
                      "nll_group": 0.819110281977987,
                      "nll_within": 0.4059166902257821,
                      "other_to_hand": 255,
                      "right_hits": 111,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 93.5715663580247,
                      "within_blocked": 202,
                      "within_correct": 486,
                      "within_errors_saved": -33
                    },
                    "macro_f1_pct": 40.19359814617664,
                    "minimum_count_errors": 251,
                    "nll": 1.225026972203769,
                    "pairwise_auc": {
                      "0-1": 0.9501350308641975,
                      "0-2": 0.9367283950617284,
                      "0-3": 0.8327546296296297,
                      "1-2": 0.9232253086419753,
                      "1-3": 0.790991512345679,
                      "2-3": 0.9212962962962963
                    },
                    "recall_pct": {
                      "0": 97.91666666666667,
                      "1": 77.08333333333333,
                      "2": 19.444444444444443,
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
                "seed6-outer5": {
                  "M4": {
                    "brier": 0.8383640876599071,
                    "confusion": [
                      [
                        38,
                        7,
                        46,
                        53
                      ],
                      [
                        7,
                        20,
                        63,
                        54
                      ],
                      [
                        4,
                        3,
                        109,
                        28
                      ],
                      [
                        7,
                        3,
                        38,
                        96
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      56,
                      33,
                      256,
                      231
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.548611111111114,
                      "cross_errors_saved": -233,
                      "feet_tongue_direct": 75.34722222222223,
                      "group_accuracy": 59.548611111111114,
                      "group_errors": 233,
                      "hand_pred_pct": 15.45138888888889,
                      "hand_to_other": 216,
                      "left_hits": 38,
                      "nll_group": 1.5492764943846256,
                      "nll_within": 0.6735542283419741,
                      "other_to_hand": 17,
                      "right_hits": 20,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 84.06394675925925,
                      "within_blocked": 180,
                      "within_correct": 443,
                      "within_errors_saved": -80
                    },
                    "macro_f1_pct": 41.574717514124295,
                    "minimum_count_errors": 199,
                    "nll": 2.2228307227265995,
                    "pairwise_auc": {
                      "0-1": 0.8615451388888888,
                      "0-2": 0.8718653549382716,
                      "0-3": 0.8237847222222222,
                      "1-2": 0.8299575617283951,
                      "1-3": 0.7945119598765432,
                      "2-3": 0.8197337962962963
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 13.88888888888889,
                      "2": 75.69444444444444,
                      "3": 66.66666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.8538131266789573,
                    "confusion": [
                      [
                        14,
                        10,
                        46,
                        74
                      ],
                      [
                        6,
                        30,
                        35,
                        73
                      ],
                      [
                        6,
                        3,
                        86,
                        49
                      ],
                      [
                        6,
                        2,
                        27,
                        109
                      ]
                    ],
                    "correct": 239,
                    "counts": [
                      32,
                      45,
                      194,
                      305
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.63194444444444,
                      "cross_errors_saved": -245,
                      "feet_tongue_direct": 71.52777777777777,
                      "group_accuracy": 57.46527777777778,
                      "group_errors": 245,
                      "hand_pred_pct": 13.368055555555555,
                      "hand_to_other": 228,
                      "left_hits": 14,
                      "nll_group": 1.5109592543465817,
                      "nll_within": 0.6765213428336192,
                      "other_to_hand": 17,
                      "right_hits": 30,
                      "true_hand_direct": 72.91666666666667,
                      "within_auc": 82.54726080246914,
                      "within_blocked": 177,
                      "within_correct": 416,
                      "within_errors_saved": -92
                    },
                    "macro_f1_pct": 36.77375878742163,
                    "minimum_count_errors": 211,
                    "nll": 2.1874805971802007,
                    "pairwise_auc": {
                      "0-1": 0.8646315586419753,
                      "0-2": 0.8715277777777778,
                      "0-3": 0.8290412808641975,
                      "1-2": 0.8427372685185185,
                      "1-3": 0.7910879629629629,
                      "2-3": 0.7863136574074074
                    },
                    "recall_pct": {
                      "0": 9.722222222222221,
                      "1": 20.833333333333332,
                      "2": 59.72222222222222,
                      "3": 75.69444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.8224168080807599,
                    "confusion": [
                      [
                        35,
                        6,
                        47,
                        56
                      ],
                      [
                        7,
                        18,
                        55,
                        64
                      ],
                      [
                        5,
                        3,
                        106,
                        30
                      ],
                      [
                        10,
                        2,
                        28,
                        104
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      57,
                      29,
                      236,
                      254
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.06944444444444,
                      "cross_errors_saved": -242,
                      "feet_tongue_direct": 77.43055555555556,
                      "group_accuracy": 57.986111111111114,
                      "group_errors": 242,
                      "hand_pred_pct": 14.930555555555555,
                      "hand_to_other": 222,
                      "left_hits": 35,
                      "nll_group": 1.5206308633573673,
                      "nll_within": 0.5993947666254855,
                      "other_to_hand": 20,
                      "right_hits": 18,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 85.30333719135803,
                      "within_blocked": 188,
                      "within_correct": 451,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 40.921474854638326,
                    "minimum_count_errors": 202,
                    "nll": 2.120025629982853,
                    "pairwise_auc": {
                      "0-1": 0.8700810185185185,
                      "0-2": 0.8893229166666666,
                      "0-3": 0.8350694444444444,
                      "1-2": 0.833960262345679,
                      "1-3": 0.8095100308641975,
                      "2-3": 0.835985725308642
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 12.5,
                      "2": 73.61111111111111,
                      "3": 72.22222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.8589512666472336,
                    "confusion": [
                      [
                        22,
                        9,
                        37,
                        76
                      ],
                      [
                        4,
                        23,
                        36,
                        81
                      ],
                      [
                        4,
                        4,
                        87,
                        49
                      ],
                      [
                        6,
                        2,
                        21,
                        115
                      ]
                    ],
                    "correct": 247,
                    "counts": [
                      36,
                      38,
                      181,
                      321
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 37.15277777777778,
                      "cross_errors_saved": -246,
                      "feet_tongue_direct": 73.95833333333333,
                      "group_accuracy": 57.291666666666664,
                      "group_errors": 246,
                      "hand_pred_pct": 12.847222222222221,
                      "hand_to_other": 230,
                      "left_hits": 22,
                      "nll_group": 1.5656349104938507,
                      "nll_within": 0.66336269238472,
                      "other_to_hand": 16,
                      "right_hits": 23,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 83.74083719135803,
                      "within_blocked": 183,
                      "within_correct": 430,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 38.17999921225728,
                    "minimum_count_errors": 214,
                    "nll": 2.2289976028785707,
                    "pairwise_auc": {
                      "0-1": 0.8670910493827161,
                      "0-2": 0.8733121141975309,
                      "0-3": 0.8260995370370371,
                      "1-2": 0.8361304012345679,
                      "1-3": 0.7946084104938271,
                      "2-3": 0.8077256944444444
                    },
                    "recall_pct": {
                      "0": 15.277777777777779,
                      "1": 15.972222222222221,
                      "2": 60.416666666666664,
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
                "seed6-outer6": {
                  "M4": {
                    "brier": 0.4701479496263187,
                    "confusion": [
                      [
                        123,
                        9,
                        7,
                        5
                      ],
                      [
                        19,
                        112,
                        5,
                        8
                      ],
                      [
                        42,
                        22,
                        77,
                        3
                      ],
                      [
                        40,
                        36,
                        4,
                        64
                      ]
                    ],
                    "correct": 376,
                    "counts": [
                      224,
                      179,
                      93,
                      80
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.96527777777778,
                      "cross_errors_saved": -165,
                      "feet_tongue_direct": 85.76388888888889,
                      "group_accuracy": 71.35416666666667,
                      "group_errors": 165,
                      "hand_pred_pct": 69.96527777777777,
                      "hand_to_other": 25,
                      "left_hits": 123,
                      "nll_group": 0.5607365691585483,
                      "nll_within": 0.3117967678915308,
                      "other_to_hand": 140,
                      "right_hits": 112,
                      "true_hand_direct": 86.80555555555556,
                      "within_auc": 95.09307484567901,
                      "within_blocked": 121,
                      "within_correct": 497,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 64.57985784615963,
                    "minimum_count_errors": 115,
                    "nll": 0.8725333370500792,
                    "pairwise_auc": {
                      "0-1": 0.9457465277777778,
                      "0-2": 0.9069251543209876,
                      "0-3": 0.9058159722222222,
                      "1-2": 0.9400559413580247,
                      "1-3": 0.8912519290123457,
                      "2-3": 0.9561149691358025
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 77.77777777777777,
                      "2": 53.47222222222222,
                      "3": 44.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.5132624684009163,
                    "confusion": [
                      [
                        117,
                        16,
                        10,
                        1
                      ],
                      [
                        12,
                        126,
                        4,
                        2
                      ],
                      [
                        42,
                        32,
                        67,
                        3
                      ],
                      [
                        48,
                        42,
                        7,
                        47
                      ]
                    ],
                    "correct": 357,
                    "counts": [
                      219,
                      216,
                      88,
                      53
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.520833333333332,
                      "cross_errors_saved": -181,
                      "feet_tongue_direct": 86.11111111111111,
                      "group_accuracy": 68.57638888888889,
                      "group_errors": 181,
                      "hand_pred_pct": 75.52083333333333,
                      "hand_to_other": 17,
                      "left_hits": 117,
                      "nll_group": 0.599274242697235,
                      "nll_within": 0.35886440320951707,
                      "other_to_hand": 164,
                      "right_hits": 126,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 94.1575038580247,
                      "within_blocked": 142,
                      "within_correct": 499,
                      "within_errors_saved": -38
                    },
                    "macro_f1_pct": 59.98429166190491,
                    "minimum_count_errors": 147,
                    "nll": 0.958138645906752,
                    "pairwise_auc": {
                      "0-1": 0.9484471450617284,
                      "0-2": 0.8716724537037037,
                      "0-3": 0.8999324845679012,
                      "1-2": 0.9278067129629629,
                      "1-3": 0.9117959104938271,
                      "2-3": 0.9347029320987654
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 87.5,
                      "2": 46.52777777777778,
                      "3": 32.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.47100583417131997,
                    "confusion": [
                      [
                        124,
                        10,
                        6,
                        4
                      ],
                      [
                        16,
                        113,
                        6,
                        9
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
                        4,
                        79
                      ]
                    ],
                    "correct": 386,
                    "counts": [
                      221,
                      172,
                      86,
                      97
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 18.229166666666668,
                      "cross_errors_saved": -155,
                      "feet_tongue_direct": 89.23611111111111,
                      "group_accuracy": 73.09027777777777,
                      "group_errors": 155,
                      "hand_pred_pct": 68.22916666666667,
                      "hand_to_other": 25,
                      "left_hits": 124,
                      "nll_group": 0.5671490215759172,
                      "nll_within": 0.30450221014913137,
                      "other_to_hand": 130,
                      "right_hits": 113,
                      "true_hand_direct": 87.5,
                      "within_auc": 95.65489969135803,
                      "within_blocked": 123,
                      "within_correct": 509,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 66.47348100342981,
                    "minimum_count_errors": 105,
                    "nll": 0.8716512317250484,
                    "pairwise_auc": {
                      "0-1": 0.9552469135802469,
                      "0-2": 0.8965567129629629,
                      "0-3": 0.9068769290123457,
                      "1-2": 0.9170042438271605,
                      "1-3": 0.9112172067901234,
                      "2-3": 0.9578510802469136
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 78.47222222222223,
                      "2": 48.611111111111114,
                      "3": 54.861111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.45682667142059646,
                    "confusion": [
                      [
                        128,
                        6,
                        5,
                        5
                      ],
                      [
                        22,
                        108,
                        2,
                        12
                      ],
                      [
                        47,
                        22,
                        70,
                        5
                      ],
                      [
                        32,
                        16,
                        2,
                        94
                      ]
                    ],
                    "correct": 400,
                    "counts": [
                      229,
                      152,
                      79,
                      116
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.145833333333332,
                      "cross_errors_saved": -141,
                      "feet_tongue_direct": 89.93055555555556,
                      "group_accuracy": 75.52083333333333,
                      "group_errors": 141,
                      "hand_pred_pct": 66.14583333333333,
                      "hand_to_other": 24,
                      "left_hits": 128,
                      "nll_group": 0.5388793157358501,
                      "nll_within": 0.31582986017782727,
                      "other_to_hand": 117,
                      "right_hits": 108,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 95.69589120370371,
                      "within_blocked": 110,
                      "within_correct": 510,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 69.17341052844004,
                    "minimum_count_errors": 93,
                    "nll": 0.8547091759136775,
                    "pairwise_auc": {
                      "0-1": 0.9582368827160493,
                      "0-2": 0.8975694444444444,
                      "0-3": 0.9260706018518519,
                      "1-2": 0.9308449074074074,
                      "1-3": 0.9264564043209876,
                      "2-3": 0.9556809413580247
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 75.0,
                      "2": 48.611111111111114,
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
                "seed6-outer7": {
                  "M4": {
                    "brier": 0.4096098804973972,
                    "confusion": [
                      [
                        80,
                        11,
                        16,
                        37
                      ],
                      [
                        2,
                        119,
                        5,
                        18
                      ],
                      [
                        7,
                        35,
                        72,
                        30
                      ],
                      [
                        0,
                        12,
                        8,
                        124
                      ]
                    ],
                    "correct": 395,
                    "counts": [
                      89,
                      177,
                      101,
                      209
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.8194444444444446,
                      "cross_errors_saved": -130,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 77.43055555555556,
                      "group_errors": 130,
                      "hand_pred_pct": 46.18055555555556,
                      "hand_to_other": 76,
                      "left_hits": 80,
                      "nll_group": 0.4468894592057457,
                      "nll_within": 0.315580502705843,
                      "other_to_hand": 54,
                      "right_hits": 119,
                      "true_hand_direct": 88.88888888888889,
                      "within_auc": 95.6910686728395,
                      "within_blocked": 103,
                      "within_correct": 498,
                      "within_errors_saved": -51
                    },
                    "macro_f1_pct": 67.96082444721121,
                    "minimum_count_errors": 98,
                    "nll": 0.7624699619115886,
                    "pairwise_auc": {
                      "0-1": 0.9803240740740741,
                      "0-2": 0.9188368055555556,
                      "0-3": 0.9736689814814815,
                      "1-2": 0.943335262345679,
                      "1-3": 0.9619984567901234,
                      "2-3": 0.9334972993827161
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 82.63888888888889,
                      "2": 50.0,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.37155479335006175,
                    "confusion": [
                      [
                        106,
                        7,
                        13,
                        18
                      ],
                      [
                        2,
                        124,
                        1,
                        17
                      ],
                      [
                        13,
                        44,
                        66,
                        21
                      ],
                      [
                        3,
                        14,
                        6,
                        121
                      ]
                    ],
                    "correct": 417,
                    "counts": [
                      124,
                      189,
                      86,
                      177
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -123,
                      "feet_tongue_direct": 86.80555555555556,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_pred_pct": 54.34027777777778,
                      "hand_to_other": 49,
                      "left_hits": 106,
                      "nll_group": 0.43153652967081557,
                      "nll_within": 0.25741545370702934,
                      "other_to_hand": 74,
                      "right_hits": 124,
                      "true_hand_direct": 92.70833333333333,
                      "within_auc": 96.98109567901234,
                      "within_blocked": 100,
                      "within_correct": 517,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 71.58991613348233,
                    "minimum_count_errors": 78,
                    "nll": 0.6889519833778448,
                    "pairwise_auc": {
                      "0-1": 0.9855806327160493,
                      "0-2": 0.9225501543209876,
                      "0-3": 0.9733796296296297,
                      "1-2": 0.9468557098765432,
                      "1-3": 0.9620466820987654,
                      "2-3": 0.9540412808641975
                    },
                    "recall_pct": {
                      "0": 73.61111111111111,
                      "1": 86.11111111111111,
                      "2": 45.833333333333336,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.40061989926841357,
                    "confusion": [
                      [
                        85,
                        8,
                        20,
                        31
                      ],
                      [
                        2,
                        109,
                        7,
                        26
                      ],
                      [
                        5,
                        28,
                        80,
                        31
                      ],
                      [
                        0,
                        7,
                        9,
                        128
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      92,
                      152,
                      116,
                      216
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.638888888888889,
                      "cross_errors_saved": -124,
                      "feet_tongue_direct": 83.68055555555556,
                      "group_accuracy": 78.47222222222223,
                      "group_errors": 124,
                      "hand_pred_pct": 42.361111111111114,
                      "hand_to_other": 84,
                      "left_hits": 85,
                      "nll_group": 0.43992093209533056,
                      "nll_within": 0.31067306012523377,
                      "other_to_hand": 40,
                      "right_hits": 109,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 95.52951388888889,
                      "within_blocked": 98,
                      "within_correct": 500,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 69.58302990082652,
                    "minimum_count_errors": 80,
                    "nll": 0.7505939922205642,
                    "pairwise_auc": {
                      "0-1": 0.9790219907407407,
                      "0-2": 0.923852237654321,
                      "0-3": 0.9720775462962963,
                      "1-2": 0.9378375771604939,
                      "1-3": 0.9672067901234568,
                      "2-3": 0.9315682870370371
                    },
                    "recall_pct": {
                      "0": 59.02777777777778,
                      "1": 75.69444444444444,
                      "2": 55.55555555555556,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.40494828785205733,
                    "confusion": [
                      [
                        94,
                        7,
                        12,
                        31
                      ],
                      [
                        1,
                        110,
                        5,
                        28
                      ],
                      [
                        8,
                        35,
                        65,
                        36
                      ],
                      [
                        0,
                        9,
                        6,
                        129
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      103,
                      161,
                      88,
                      224
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.166666666666667,
                      "cross_errors_saved": -128,
                      "feet_tongue_direct": 81.25,
                      "group_accuracy": 77.77777777777777,
                      "group_errors": 128,
                      "hand_pred_pct": 45.833333333333336,
                      "hand_to_other": 76,
                      "left_hits": 94,
                      "nll_group": 0.43352437748797434,
                      "nll_within": 0.3177694698437447,
                      "other_to_hand": 52,
                      "right_hits": 110,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 96.18296682098766,
                      "within_blocked": 99,
                      "within_correct": 497,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 68.59692156891622,
                    "minimum_count_errors": 97,
                    "nll": 0.7512938473317191,
                    "pairwise_auc": {
                      "0-1": 0.9793113425925926,
                      "0-2": 0.9291570216049383,
                      "0-3": 0.9757908950617284,
                      "1-2": 0.9423707561728395,
                      "1-3": 0.9575135030864198,
                      "2-3": 0.9443479938271605
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 76.38888888888889,
                      "2": 45.138888888888886,
                      "3": 89.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed6-outer8": {
                  "M4": {
                    "brier": 0.511799753503821,
                    "confusion": [
                      [
                        92,
                        42,
                        9,
                        1
                      ],
                      [
                        2,
                        83,
                        51,
                        8
                      ],
                      [
                        7,
                        22,
                        98,
                        17
                      ],
                      [
                        2,
                        4,
                        21,
                        117
                      ]
                    ],
                    "correct": 390,
                    "counts": [
                      103,
                      151,
                      179,
                      143
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.902777777777778,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 83.33333333333333,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_pred_pct": 44.09722222222222,
                      "hand_to_other": 69,
                      "left_hits": 92,
                      "nll_group": 0.6424769361925419,
                      "nll_within": 0.5482588857699748,
                      "other_to_hand": 35,
                      "right_hits": 83,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 89.94261188271605,
                      "within_blocked": 77,
                      "within_correct": 467,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 68.24483229064094,
                    "minimum_count_errors": 42,
                    "nll": 1.1907358219625168,
                    "pairwise_auc": {
                      "0-1": 0.9021026234567902,
                      "0-2": 0.9631558641975309,
                      "0-3": 0.9966242283950617,
                      "1-2": 0.8087384259259259,
                      "1-3": 0.9476755401234568,
                      "2-3": 0.8967496141975309
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 57.638888888888886,
                      "2": 68.05555555555556,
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
                    "brier": 0.46731132830406313,
                    "confusion": [
                      [
                        102,
                        37,
                        3,
                        2
                      ],
                      [
                        2,
                        81,
                        37,
                        24
                      ],
                      [
                        9,
                        18,
                        88,
                        29
                      ],
                      [
                        3,
                        1,
                        14,
                        126
                      ]
                    ],
                    "correct": 397,
                    "counts": [
                      116,
                      137,
                      142,
                      181
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.076388888888889,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_pred_pct": 43.923611111111114,
                      "hand_to_other": 66,
                      "left_hits": 102,
                      "nll_group": 0.588397564545277,
                      "nll_within": 0.4808310879807792,
                      "other_to_hand": 31,
                      "right_hits": 81,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 91.24228395061728,
                      "within_blocked": 73,
                      "within_correct": 470,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 68.79742677251575,
                    "minimum_count_errors": 37,
                    "nll": 1.0692286525260561,
                    "pairwise_auc": {
                      "0-1": 0.9037905092592593,
                      "0-2": 0.9730902777777778,
                      "0-3": 0.9963831018518519,
                      "1-2": 0.8443287037037037,
                      "1-3": 0.9522569444444444,
                      "2-3": 0.9210551697530864
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 56.25,
                      "2": 61.111111111111114,
                      "3": 87.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.4988926230790103,
                    "confusion": [
                      [
                        100,
                        41,
                        2,
                        1
                      ],
                      [
                        2,
                        86,
                        34,
                        22
                      ],
                      [
                        13,
                        24,
                        80,
                        27
                      ],
                      [
                        3,
                        1,
                        16,
                        124
                      ]
                    ],
                    "correct": 390,
                    "counts": [
                      118,
                      152,
                      132,
                      174
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.125,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_pred_pct": 46.875,
                      "hand_to_other": 59,
                      "left_hits": 100,
                      "nll_group": 0.6082695998151366,
                      "nll_within": 0.5321093746001904,
                      "other_to_hand": 41,
                      "right_hits": 86,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 90.60329861111111,
                      "within_blocked": 76,
                      "within_correct": 466,
                      "within_errors_saved": -86
                    },
                    "macro_f1_pct": 67.60060546177624,
                    "minimum_count_errors": 38,
                    "nll": 1.1403789744153268,
                    "pairwise_auc": {
                      "0-1": 0.9079378858024691,
                      "0-2": 0.9666280864197531,
                      "0-3": 0.9950327932098766,
                      "1-2": 0.8263888888888888,
                      "1-3": 0.9455054012345679,
                      "2-3": 0.9041280864197531
                    },
                    "recall_pct": {
                      "0": 69.44444444444444,
                      "1": 59.72222222222222,
                      "2": 55.55555555555556,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.5366855456697298,
                    "confusion": [
                      [
                        96,
                        40,
                        7,
                        1
                      ],
                      [
                        3,
                        75,
                        53,
                        13
                      ],
                      [
                        15,
                        25,
                        78,
                        26
                      ],
                      [
                        4,
                        5,
                        28,
                        107
                      ]
                    ],
                    "correct": 356,
                    "counts": [
                      118,
                      145,
                      166,
                      147
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -123,
                      "feet_tongue_direct": 77.77777777777777,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_pred_pct": 45.65972222222222,
                      "hand_to_other": 74,
                      "left_hits": 96,
                      "nll_group": 0.6363492552888277,
                      "nll_within": 0.5459588992598273,
                      "other_to_hand": 49,
                      "right_hits": 75,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 88.70081018518519,
                      "within_blocked": 95,
                      "within_correct": 451,
                      "within_errors_saved": -97
                    },
                    "macro_f1_pct": 62.261914120111925,
                    "minimum_count_errors": 26,
                    "nll": 1.1823081545486551,
                    "pairwise_auc": {
                      "0-1": 0.904320987654321,
                      "0-2": 0.949170524691358,
                      "0-3": 0.9963348765432098,
                      "1-2": 0.8057484567901234,
                      "1-3": 0.9448784722222222,
                      "2-3": 0.8696952160493827
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 52.083333333333336,
                      "2": 54.166666666666664,
                      "3": 74.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed7-outer0": {
                  "M4": {
                    "brier": 0.4964997896925271,
                    "confusion": [
                      [
                        97,
                        21,
                        21,
                        5
                      ],
                      [
                        33,
                        91,
                        14,
                        6
                      ],
                      [
                        7,
                        13,
                        102,
                        22
                      ],
                      [
                        15,
                        5,
                        46,
                        78
                      ]
                    ],
                    "correct": 368,
                    "counts": [
                      152,
                      130,
                      183,
                      111
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -86,
                      "feet_tongue_direct": 70.83333333333333,
                      "group_accuracy": 85.06944444444444,
                      "group_errors": 86,
                      "hand_pred_pct": 48.958333333333336,
                      "hand_to_other": 46,
                      "left_hits": 97,
                      "nll_group": 0.33470612384934867,
                      "nll_within": 0.57548887968123,
                      "other_to_hand": 40,
                      "right_hits": 91,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 81.54417438271605,
                      "within_blocked": 54,
                      "within_correct": 422,
                      "within_errors_saved": -122
                    },
                    "macro_f1_pct": 63.88142247348172,
                    "minimum_count_errors": 47,
                    "nll": 0.9101950035305788,
                    "pairwise_auc": {
                      "0-1": 0.8432677469135802,
                      "0-2": 0.9575617283950617,
                      "0-3": 0.9329185956790124,
                      "1-2": 0.9484953703703703,
                      "1-3": 0.9540895061728395,
                      "2-3": 0.7876157407407407
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 63.19444444444444,
                      "2": 70.83333333333333,
                      "3": 54.166666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.46768779464084503,
                    "confusion": [
                      [
                        119,
                        10,
                        13,
                        2
                      ],
                      [
                        46,
                        80,
                        12,
                        6
                      ],
                      [
                        8,
                        4,
                        101,
                        31
                      ],
                      [
                        21,
                        1,
                        36,
                        86
                      ]
                    ],
                    "correct": 386,
                    "counts": [
                      194,
                      95,
                      162,
                      125
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "cross_errors_saved": -67,
                      "feet_tongue_direct": 73.61111111111111,
                      "group_accuracy": 88.36805555555556,
                      "group_errors": 67,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 33,
                      "left_hits": 119,
                      "nll_group": 0.31845493226594707,
                      "nll_within": 0.5336194578294453,
                      "other_to_hand": 34,
                      "right_hits": 80,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 84.07841435185185,
                      "within_blocked": 50,
                      "within_correct": 436,
                      "within_errors_saved": -123
                    },
                    "macro_f1_pct": 66.82835005487853,
                    "minimum_count_errors": 68,
                    "nll": 0.8520743900953923,
                    "pairwise_auc": {
                      "0-1": 0.8919753086419753,
                      "0-2": 0.9602623456790124,
                      "0-3": 0.9454089506172839,
                      "1-2": 0.9637345679012346,
                      "1-3": 0.9711130401234568,
                      "2-3": 0.7895929783950617
                    },
                    "recall_pct": {
                      "0": 82.63888888888889,
                      "1": 55.55555555555556,
                      "2": 70.13888888888889,
                      "3": 59.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.4631964912463171,
                    "confusion": [
                      [
                        99,
                        28,
                        10,
                        7
                      ],
                      [
                        32,
                        99,
                        10,
                        3
                      ],
                      [
                        10,
                        12,
                        95,
                        27
                      ],
                      [
                        14,
                        4,
                        40,
                        86
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      155,
                      143,
                      155,
                      123
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "cross_errors_saved": -70,
                      "feet_tongue_direct": 72.91666666666667,
                      "group_accuracy": 87.84722222222223,
                      "group_errors": 70,
                      "hand_pred_pct": 51.736111111111114,
                      "hand_to_other": 30,
                      "left_hits": 99,
                      "nll_group": 0.3302256651504851,
                      "nll_within": 0.5211637239959772,
                      "other_to_hand": 40,
                      "right_hits": 99,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 83.29716435185185,
                      "within_blocked": 50,
                      "within_correct": 429,
                      "within_errors_saved": -127
                    },
                    "macro_f1_pct": 65.7937272453459,
                    "minimum_count_errors": 22,
                    "nll": 0.8513893891464624,
                    "pairwise_auc": {
                      "0-1": 0.8567226080246914,
                      "0-2": 0.9575617283950617,
                      "0-3": 0.9337384259259259,
                      "1-2": 0.9572241512345679,
                      "1-3": 0.9725115740740741,
                      "2-3": 0.8092206790123457
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 68.75,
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
                  "W": {
                    "brier": 0.49291552293206536,
                    "confusion": [
                      [
                        100,
                        12,
                        24,
                        8
                      ],
                      [
                        48,
                        71,
                        18,
                        7
                      ],
                      [
                        5,
                        5,
                        110,
                        24
                      ],
                      [
                        10,
                        1,
                        44,
                        89
                      ]
                    ],
                    "correct": 370,
                    "counts": [
                      163,
                      89,
                      196,
                      128
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.25,
                      "cross_errors_saved": -78,
                      "feet_tongue_direct": 73.95833333333333,
                      "group_accuracy": 86.45833333333333,
                      "group_errors": 78,
                      "hand_pred_pct": 43.75,
                      "hand_to_other": 57,
                      "left_hits": 100,
                      "nll_group": 0.3345705733545039,
                      "nll_within": 0.5656749499675541,
                      "other_to_hand": 21,
                      "right_hits": 71,
                      "true_hand_direct": 72.91666666666667,
                      "within_auc": 83.08738425925925,
                      "within_blocked": 53,
                      "within_correct": 423,
                      "within_errors_saved": -128
                    },
                    "macro_f1_pct": 64.05946115916834,
                    "minimum_count_errors": 71,
                    "nll": 0.9002455233220581,
                    "pairwise_auc": {
                      "0-1": 0.8571084104938271,
                      "0-2": 0.9567418981481481,
                      "0-3": 0.9447820216049383,
                      "1-2": 0.9548128858024691,
                      "1-3": 0.9740065586419753,
                      "2-3": 0.804639274691358
                    },
                    "recall_pct": {
                      "0": 69.44444444444444,
                      "1": 49.30555555555556,
                      "2": 76.38888888888889,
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
                "seed7-outer1": {
                  "M4": {
                    "brier": 0.6648920191202938,
                    "confusion": [
                      [
                        35,
                        15,
                        44,
                        50
                      ],
                      [
                        13,
                        47,
                        39,
                        45
                      ],
                      [
                        8,
                        13,
                        90,
                        33
                      ],
                      [
                        9,
                        16,
                        16,
                        103
                      ]
                    ],
                    "correct": 275,
                    "counts": [
                      65,
                      91,
                      189,
                      231
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.916666666666668,
                      "cross_errors_saved": -224,
                      "feet_tongue_direct": 76.04166666666667,
                      "group_accuracy": 61.111111111111114,
                      "group_errors": 224,
                      "hand_pred_pct": 27.083333333333332,
                      "hand_to_other": 178,
                      "left_hits": 35,
                      "nll_group": 0.6938613882648114,
                      "nll_within": 0.5597423790728824,
                      "other_to_hand": 46,
                      "right_hits": 47,
                      "true_hand_direct": 68.40277777777777,
                      "within_auc": 79.2848186728395,
                      "within_blocked": 141,
                      "within_correct": 416,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 45.62005258847365,
                    "minimum_count_errors": 132,
                    "nll": 1.2536037673376939,
                    "pairwise_auc": {
                      "0-1": 0.7407407407407407,
                      "0-2": 0.7623456790123457,
                      "0-3": 0.767602237654321,
                      "1-2": 0.7771508487654321,
                      "1-3": 0.7377507716049383,
                      "2-3": 0.8449556327160493
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 32.638888888888886,
                      "2": 62.5,
                      "3": 71.52777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6771775499343072,
                    "confusion": [
                      [
                        29,
                        13,
                        48,
                        54
                      ],
                      [
                        10,
                        42,
                        35,
                        57
                      ],
                      [
                        5,
                        11,
                        93,
                        35
                      ],
                      [
                        16,
                        14,
                        13,
                        101
                      ]
                    ],
                    "correct": 265,
                    "counts": [
                      60,
                      80,
                      189,
                      247
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.694444444444443,
                      "cross_errors_saved": -240,
                      "feet_tongue_direct": 78.47222222222223,
                      "group_accuracy": 58.333333333333336,
                      "group_errors": 240,
                      "hand_pred_pct": 24.305555555555557,
                      "hand_to_other": 194,
                      "left_hits": 29,
                      "nll_group": 0.7174659540201086,
                      "nll_within": 0.5467811424111744,
                      "other_to_hand": 46,
                      "right_hits": 42,
                      "true_hand_direct": 70.48611111111111,
                      "within_auc": 80.34095293209876,
                      "within_blocked": 164,
                      "within_correct": 429,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 43.362408124236765,
                    "minimum_count_errors": 148,
                    "nll": 1.264247096431283,
                    "pairwise_auc": {
                      "0-1": 0.7651909722222222,
                      "0-2": 0.7358217592592593,
                      "0-3": 0.6831597222222222,
                      "1-2": 0.7849633487654321,
                      "1-3": 0.72265625,
                      "2-3": 0.8416280864197531
                    },
                    "recall_pct": {
                      "0": 20.13888888888889,
                      "1": 29.166666666666668,
                      "2": 64.58333333333333,
                      "3": 70.13888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.6669943617891324,
                    "confusion": [
                      [
                        24,
                        17,
                        57,
                        46
                      ],
                      [
                        6,
                        51,
                        40,
                        47
                      ],
                      [
                        1,
                        16,
                        95,
                        32
                      ],
                      [
                        6,
                        27,
                        19,
                        92
                      ]
                    ],
                    "correct": 262,
                    "counts": [
                      37,
                      111,
                      211,
                      217
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 24.305555555555557,
                      "cross_errors_saved": -240,
                      "feet_tongue_direct": 76.73611111111111,
                      "group_accuracy": 58.333333333333336,
                      "group_errors": 240,
                      "hand_pred_pct": 25.694444444444443,
                      "hand_to_other": 190,
                      "left_hits": 24,
                      "nll_group": 0.7064546740294334,
                      "nll_within": 0.5520972073630387,
                      "other_to_hand": 50,
                      "right_hits": 51,
                      "true_hand_direct": 66.31944444444444,
                      "within_auc": 80.41329089506173,
                      "within_blocked": 150,
                      "within_correct": 412,
                      "within_errors_saved": -74
                    },
                    "macro_f1_pct": 42.75249821575263,
                    "minimum_count_errors": 140,
                    "nll": 1.2585518813924719,
                    "pairwise_auc": {
                      "0-1": 0.757860725308642,
                      "0-2": 0.7612847222222222,
                      "0-3": 0.7465277777777778,
                      "1-2": 0.7933545524691358,
                      "1-3": 0.7241512345679012,
                      "2-3": 0.8504050925925926
                    },
                    "recall_pct": {
                      "0": 16.666666666666668,
                      "1": 35.416666666666664,
                      "2": 65.97222222222223,
                      "3": 63.888888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.6592097791886957,
                    "confusion": [
                      [
                        51,
                        15,
                        37,
                        41
                      ],
                      [
                        16,
                        43,
                        35,
                        50
                      ],
                      [
                        12,
                        12,
                        90,
                        30
                      ],
                      [
                        17,
                        13,
                        19,
                        95
                      ]
                    ],
                    "correct": 279,
                    "counts": [
                      96,
                      83,
                      181,
                      216
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 18.92361111111111,
                      "cross_errors_saved": -217,
                      "feet_tongue_direct": 77.77777777777777,
                      "group_accuracy": 62.326388888888886,
                      "group_errors": 217,
                      "hand_pred_pct": 31.07638888888889,
                      "hand_to_other": 163,
                      "left_hits": 51,
                      "nll_group": 0.6849232954200165,
                      "nll_within": 0.5494709497074417,
                      "other_to_hand": 54,
                      "right_hits": 43,
                      "true_hand_direct": 68.75,
                      "within_auc": 79.74295910493827,
                      "within_blocked": 143,
                      "within_correct": 422,
                      "within_errors_saved": -80
                    },
                    "macro_f1_pct": 47.1369639293648,
                    "minimum_count_errors": 109,
                    "nll": 1.2343942451274583,
                    "pairwise_auc": {
                      "0-1": 0.7481674382716049,
                      "0-2": 0.7643229166666666,
                      "0-3": 0.7368827160493827,
                      "1-2": 0.7795621141975309,
                      "1-3": 0.7179301697530864,
                      "2-3": 0.8466917438271605
                    },
                    "recall_pct": {
                      "0": 35.416666666666664,
                      "1": 29.86111111111111,
                      "2": 62.5,
                      "3": 65.97222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed7-outer2": {
                  "M4": {
                    "brier": 0.3181172238947317,
                    "confusion": [
                      [
                        116,
                        6,
                        14,
                        8
                      ],
                      [
                        25,
                        90,
                        25,
                        4
                      ],
                      [
                        9,
                        3,
                        128,
                        4
                      ],
                      [
                        6,
                        8,
                        14,
                        116
                      ]
                    ],
                    "correct": 450,
                    "counts": [
                      156,
                      107,
                      181,
                      132
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -77,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 86.63194444444444,
                      "group_errors": 77,
                      "hand_pred_pct": 45.65972222222222,
                      "hand_to_other": 51,
                      "left_hits": 116,
                      "nll_group": 0.3344882297910503,
                      "nll_within": 0.2824537298995271,
                      "other_to_hand": 26,
                      "right_hits": 90,
                      "true_hand_direct": 85.76388888888889,
                      "within_auc": 96.23119212962963,
                      "within_blocked": 62,
                      "within_correct": 512,
                      "within_errors_saved": -49
                    },
                    "macro_f1_pct": 77.96842063185385,
                    "minimum_count_errors": 49,
                    "nll": 0.6169419596905774,
                    "pairwise_auc": {
                      "0-1": 0.9497492283950617,
                      "0-2": 0.9748263888888888,
                      "0-3": 0.9737654320987654,
                      "1-2": 0.9759837962962963,
                      "1-3": 0.9783468364197531,
                      "2-3": 0.9748746141975309
                    },
                    "recall_pct": {
                      "0": 80.55555555555556,
                      "1": 62.5,
                      "2": 88.88888888888889,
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
                    "brier": 0.2949089129327539,
                    "confusion": [
                      [
                        117,
                        9,
                        13,
                        5
                      ],
                      [
                        10,
                        122,
                        10,
                        2
                      ],
                      [
                        9,
                        4,
                        127,
                        4
                      ],
                      [
                        6,
                        9,
                        11,
                        118
                      ]
                    ],
                    "correct": 484,
                    "counts": [
                      142,
                      144,
                      161,
                      129
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -58,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 89.93055555555556,
                      "group_errors": 58,
                      "hand_pred_pct": 49.65277777777778,
                      "hand_to_other": 30,
                      "left_hits": 117,
                      "nll_group": 0.32529179012950693,
                      "nll_within": 0.25723321271229344,
                      "other_to_hand": 28,
                      "right_hits": 122,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 97.32590663580247,
                      "within_blocked": 44,
                      "within_correct": 528,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 84.06649475297017,
                    "minimum_count_errors": 17,
                    "nll": 0.5825250028418003,
                    "pairwise_auc": {
                      "0-1": 0.9719328703703703,
                      "0-2": 0.9752604166666666,
                      "0-3": 0.9695216049382716,
                      "1-2": 0.986304012345679,
                      "1-3": 0.9850019290123457,
                      "2-3": 0.974585262345679
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 84.72222222222223,
                      "2": 88.19444444444444,
                      "3": 81.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.3022154325768089,
                    "confusion": [
                      [
                        123,
                        4,
                        12,
                        5
                      ],
                      [
                        32,
                        87,
                        21,
                        4
                      ],
                      [
                        9,
                        2,
                        128,
                        5
                      ],
                      [
                        7,
                        5,
                        12,
                        120
                      ]
                    ],
                    "correct": 458,
                    "counts": [
                      171,
                      98,
                      173,
                      134
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.298611111111111,
                      "cross_errors_saved": -65,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 88.71527777777777,
                      "group_errors": 65,
                      "hand_pred_pct": 46.701388888888886,
                      "hand_to_other": 42,
                      "left_hits": 123,
                      "nll_group": 0.3096510946713622,
                      "nll_within": 0.2755405478496687,
                      "other_to_hand": 23,
                      "right_hits": 87,
                      "true_hand_direct": 83.33333333333333,
                      "within_auc": 96.6820987654321,
                      "within_blocked": 47,
                      "within_correct": 505,
                      "within_errors_saved": -53
                    },
                    "macro_f1_pct": 79.27102439627893,
                    "minimum_count_errors": 56,
                    "nll": 0.5851916425210308,
                    "pairwise_auc": {
                      "0-1": 0.9566936728395061,
                      "0-2": 0.9806134259259259,
                      "0-3": 0.9713541666666666,
                      "1-2": 0.9840374228395061,
                      "1-3": 0.9837480709876543,
                      "2-3": 0.9769483024691358
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 60.416666666666664,
                      "2": 88.88888888888889,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.29537774727013166,
                    "confusion": [
                      [
                        122,
                        6,
                        10,
                        6
                      ],
                      [
                        21,
                        105,
                        14,
                        4
                      ],
                      [
                        13,
                        3,
                        120,
                        8
                      ],
                      [
                        6,
                        6,
                        10,
                        122
                      ]
                    ],
                    "correct": 469,
                    "counts": [
                      162,
                      120,
                      154,
                      140
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -62,
                      "feet_tongue_direct": 92.36111111111111,
                      "group_accuracy": 89.23611111111111,
                      "group_errors": 62,
                      "hand_pred_pct": 48.958333333333336,
                      "hand_to_other": 34,
                      "left_hits": 122,
                      "nll_group": 0.32177579897592273,
                      "nll_within": 0.26382539798114046,
                      "other_to_hand": 28,
                      "right_hits": 105,
                      "true_hand_direct": 87.5,
                      "within_auc": 96.55189043209876,
                      "within_blocked": 49,
                      "within_correct": 518,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 81.43410558659554,
                    "minimum_count_errors": 28,
                    "nll": 0.5856011969570631,
                    "pairwise_auc": {
                      "0-1": 0.9563078703703703,
                      "0-2": 0.9753086419753086,
                      "0-3": 0.9706307870370371,
                      "1-2": 0.9868344907407407,
                      "1-3": 0.9810474537037037,
                      "2-3": 0.9747299382716049
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 72.91666666666667,
                      "2": 83.33333333333333,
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
                "seed7-outer3": {
                  "M4": {
                    "brier": 0.5978662477106733,
                    "confusion": [
                      [
                        39,
                        38,
                        61,
                        6
                      ],
                      [
                        7,
                        92,
                        39,
                        6
                      ],
                      [
                        9,
                        16,
                        108,
                        11
                      ],
                      [
                        2,
                        35,
                        42,
                        65
                      ]
                    ],
                    "correct": 304,
                    "counts": [
                      57,
                      181,
                      250,
                      88
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.680555555555555,
                      "cross_errors_saved": -174,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 69.79166666666667,
                      "group_errors": 174,
                      "hand_pred_pct": 41.31944444444444,
                      "hand_to_other": 112,
                      "left_hits": 39,
                      "nll_group": 0.5506312047671972,
                      "nll_within": 0.5455612707593045,
                      "other_to_hand": 62,
                      "right_hits": 92,
                      "true_hand_direct": 69.09722222222223,
                      "within_auc": 85.18277391975309,
                      "within_blocked": 111,
                      "within_correct": 415,
                      "within_errors_saved": -98
                    },
                    "macro_f1_pct": 51.56954313715993,
                    "minimum_count_errors": 143,
                    "nll": 1.0961924755265016,
                    "pairwise_auc": {
                      "0-1": 0.8233024691358025,
                      "0-2": 0.8096547067901234,
                      "0-3": 0.9206211419753086,
                      "1-2": 0.8714795524691358,
                      "1-3": 0.8766878858024691,
                      "2-3": 0.8803530092592593
                    },
                    "recall_pct": {
                      "0": 27.083333333333332,
                      "1": 63.888888888888886,
                      "2": 75.0,
                      "3": 45.138888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6107788486009449,
                    "confusion": [
                      [
                        37,
                        21,
                        76,
                        10
                      ],
                      [
                        7,
                        86,
                        47,
                        4
                      ],
                      [
                        3,
                        17,
                        111,
                        13
                      ],
                      [
                        2,
                        19,
                        55,
                        68
                      ]
                    ],
                    "correct": 302,
                    "counts": [
                      49,
                      143,
                      289,
                      95
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.666666666666668,
                      "cross_errors_saved": -178,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 69.09722222222223,
                      "group_errors": 178,
                      "hand_pred_pct": 33.333333333333336,
                      "hand_to_other": 137,
                      "left_hits": 37,
                      "nll_group": 0.5847389744269404,
                      "nll_within": 0.5175890372785642,
                      "other_to_hand": 41,
                      "right_hits": 86,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 85.7566550925926,
                      "within_blocked": 123,
                      "within_correct": 425,
                      "within_errors_saved": -96
                    },
                    "macro_f1_pct": 51.61156401083446,
                    "minimum_count_errors": 145,
                    "nll": 1.1023280117055048,
                    "pairwise_auc": {
                      "0-1": 0.857397762345679,
                      "0-2": 0.8002025462962963,
                      "0-3": 0.9255401234567902,
                      "1-2": 0.8622685185185185,
                      "1-3": 0.9045621141975309,
                      "2-3": 0.8577353395061729
                    },
                    "recall_pct": {
                      "0": 25.694444444444443,
                      "1": 59.72222222222222,
                      "2": 77.08333333333333,
                      "3": 47.22222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.5777556691628235,
                    "confusion": [
                      [
                        43,
                        40,
                        50,
                        11
                      ],
                      [
                        7,
                        106,
                        24,
                        7
                      ],
                      [
                        8,
                        24,
                        97,
                        15
                      ],
                      [
                        3,
                        31,
                        33,
                        77
                      ]
                    ],
                    "correct": 323,
                    "counts": [
                      61,
                      201,
                      204,
                      110
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.513888888888889,
                      "cross_errors_saved": -158,
                      "feet_tongue_direct": 77.08333333333333,
                      "group_accuracy": 72.56944444444444,
                      "group_errors": 158,
                      "hand_pred_pct": 45.486111111111114,
                      "hand_to_other": 92,
                      "left_hits": 43,
                      "nll_group": 0.5397909378903195,
                      "nll_within": 0.5320434753026868,
                      "other_to_hand": 66,
                      "right_hits": 106,
                      "true_hand_direct": 70.13888888888889,
                      "within_auc": 85.82899305555556,
                      "within_blocked": 101,
                      "within_correct": 424,
                      "within_errors_saved": -95
                    },
                    "macro_f1_pct": 54.944385642784525,
                    "minimum_count_errors": 117,
                    "nll": 1.0718344131930064,
                    "pairwise_auc": {
                      "0-1": 0.8315972222222222,
                      "0-2": 0.7794656635802469,
                      "0-3": 0.9229841820987654,
                      "1-2": 0.8761091820987654,
                      "1-3": 0.9006076388888888,
                      "2-3": 0.8849826388888888
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 73.61111111111111,
                      "2": 67.36111111111111,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.5968097922183336,
                    "confusion": [
                      [
                        49,
                        34,
                        57,
                        4
                      ],
                      [
                        8,
                        98,
                        33,
                        5
                      ],
                      [
                        14,
                        20,
                        102,
                        8
                      ],
                      [
                        3,
                        37,
                        38,
                        66
                      ]
                    ],
                    "correct": 315,
                    "counts": [
                      74,
                      189,
                      230,
                      83
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -173,
                      "feet_tongue_direct": 77.08333333333333,
                      "group_accuracy": 69.96527777777777,
                      "group_errors": 173,
                      "hand_pred_pct": 45.65972222222222,
                      "hand_to_other": 99,
                      "left_hits": 49,
                      "nll_group": 0.5657548318381131,
                      "nll_within": 0.5216898909010809,
                      "other_to_hand": 74,
                      "right_hits": 98,
                      "true_hand_direct": 72.56944444444444,
                      "within_auc": 85.79041280864197,
                      "within_blocked": 116,
                      "within_correct": 431,
                      "within_errors_saved": -88
                    },
                    "macro_f1_pct": 54.12705539509079,
                    "minimum_count_errors": 131,
                    "nll": 1.0874447227391941,
                    "pairwise_auc": {
                      "0-1": 0.8384934413580247,
                      "0-2": 0.7843846450617284,
                      "0-3": 0.9223090277777778,
                      "1-2": 0.8591338734567902,
                      "1-3": 0.888647762345679,
                      "2-3": 0.8773148148148148
                    },
                    "recall_pct": {
                      "0": 34.02777777777778,
                      "1": 68.05555555555556,
                      "2": 70.83333333333333,
                      "3": 45.833333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed7-outer4": {
                  "M4": {
                    "brier": 0.6829558182318878,
                    "confusion": [
                      [
                        132,
                        12,
                        0,
                        0
                      ],
                      [
                        17,
                        124,
                        0,
                        3
                      ],
                      [
                        72,
                        57,
                        14,
                        1
                      ],
                      [
                        74,
                        67,
                        0,
                        3
                      ]
                    ],
                    "correct": 273,
                    "counts": [
                      295,
                      260,
                      14,
                      7
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.354166666666664,
                      "cross_errors_saved": -273,
                      "feet_tongue_direct": 80.90277777777777,
                      "group_accuracy": 52.604166666666664,
                      "group_errors": 273,
                      "hand_pred_pct": 96.35416666666667,
                      "hand_to_other": 3,
                      "left_hits": 132,
                      "nll_group": 0.9777700936187301,
                      "nll_within": 0.3817985658326367,
                      "other_to_hand": 270,
                      "right_hits": 124,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 92.52266589506173,
                      "within_blocked": 217,
                      "within_correct": 490,
                      "within_errors_saved": -30
                    },
                    "macro_f1_pct": 35.80446044866477,
                    "minimum_count_errors": 267,
                    "nll": 1.359568659451367,
                    "pairwise_auc": {
                      "0-1": 0.9489776234567902,
                      "0-2": 0.9325327932098766,
                      "0-3": 0.843701774691358,
                      "1-2": 0.9046103395061729,
                      "1-3": 0.779272762345679,
                      "2-3": 0.9014756944444444
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 86.11111111111111,
                      "2": 9.722222222222221,
                      "3": 2.0833333333333335
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.7064859658838412,
                    "confusion": [
                      [
                        144,
                        0,
                        0,
                        0
                      ],
                      [
                        56,
                        86,
                        2,
                        0
                      ],
                      [
                        102,
                        26,
                        16,
                        0
                      ],
                      [
                        129,
                        15,
                        0,
                        0
                      ]
                    ],
                    "correct": 246,
                    "counts": [
                      431,
                      127,
                      18,
                      0
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.875,
                      "cross_errors_saved": -274,
                      "feet_tongue_direct": 81.59722222222223,
                      "group_accuracy": 52.43055555555556,
                      "group_errors": 274,
                      "hand_pred_pct": 96.875,
                      "hand_to_other": 2,
                      "left_hits": 144,
                      "nll_group": 0.898772296283795,
                      "nll_within": 0.4458053622237851,
                      "other_to_hand": 272,
                      "right_hits": 86,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 93.7475887345679,
                      "within_blocked": 220,
                      "within_correct": 466,
                      "within_errors_saved": -56
                    },
                    "macro_f1_pct": 33.32716940695977,
                    "minimum_count_errors": 287,
                    "nll": 1.34457765850758,
                    "pairwise_auc": {
                      "0-1": 0.9599247685185185,
                      "0-2": 0.9393325617283951,
                      "0-3": 0.8004918981481481,
                      "1-2": 0.894483024691358,
                      "1-3": 0.8021315586419753,
                      "2-3": 0.9150270061728395
                    },
                    "recall_pct": {
                      "0": 100.0,
                      "1": 59.72222222222222,
                      "2": 11.11111111111111,
                      "3": 0.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.6874130229459661,
                    "confusion": [
                      [
                        140,
                        3,
                        0,
                        1
                      ],
                      [
                        36,
                        107,
                        0,
                        1
                      ],
                      [
                        95,
                        32,
                        17,
                        0
                      ],
                      [
                        110,
                        32,
                        0,
                        2
                      ]
                    ],
                    "correct": 266,
                    "counts": [
                      381,
                      174,
                      17,
                      4
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.354166666666664,
                      "cross_errors_saved": -271,
                      "feet_tongue_direct": 80.20833333333333,
                      "group_accuracy": 52.951388888888886,
                      "group_errors": 271,
                      "hand_pred_pct": 96.35416666666667,
                      "hand_to_other": 2,
                      "left_hits": 140,
                      "nll_group": 0.9311226444868161,
                      "nll_within": 0.3928244549199553,
                      "other_to_hand": 269,
                      "right_hits": 107,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 93.75964506172839,
                      "within_blocked": 214,
                      "within_correct": 480,
                      "within_errors_saved": -39
                    },
                    "macro_f1_pct": 36.11241148566825,
                    "minimum_count_errors": 267,
                    "nll": 1.3239470994067712,
                    "pairwise_auc": {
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
  
```
