# State 阅读分段 34

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`b33e7c73ae8f99cedf1826b019198b5cbb302b9510022e3b30aa4e40fac38f82`。UTF-8 字节范围：[16500000, 17000000) / 34406103。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
       "val_ce_original": 0.5105316730009185
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.358641362190246,
                        "train_acc": 0.5084782608695653,
                        "train_loss": 4.992518250478639,
                        "val_acc": 0.37528735632183907,
                        "val_ce_original": 1.3622751633326213
                      },
                      "11-20": {
                        "gradient_l2": 15.85183653301663,
                        "train_acc": 0.6990821256038646,
                        "train_loss": 4.0822396881050524,
                        "val_acc": 0.6513409961685824,
                        "val_ce_original": 1.1006470021274355
                      },
                      "21-30": {
                        "gradient_l2": 19.045985582139757,
                        "train_acc": 0.7658937198067632,
                        "train_loss": 3.4695240663157576,
                        "val_acc": 0.7439655172413793,
                        "val_ce_original": 0.8296497656239403
                      },
                      "81-90": {
                        "gradient_l2": 26.751701238420274,
                        "train_acc": 0.8813043478260868,
                        "train_loss": 2.0549831856456064,
                        "val_acc": 0.8189655172413793,
                        "val_ce_original": 0.535426842007372
                      },
                      "91-100": {
                        "gradient_l2": 27.10773072772556,
                        "train_acc": 0.8958212560386474,
                        "train_loss": 1.9389524055851832,
                        "val_acc": 0.8231800766283525,
                        "val_ce_original": 0.5186292042334874
                      }
                    }
                  },
                  "DirectSR": {
                    "selected": {
                      "gradient_l2": 39.70701493157281,
                      "train_acc": 0.9355072463768115,
                      "train_loss": 0.952092035777039,
                      "val_acc": 0.8467432950191571,
                      "val_ce_original": 0.5384548943903711
                    },
                    "selected_epoch_median": 88.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.98422893418206,
                        "train_acc": 0.5753623188405798,
                        "train_loss": 4.364295066727532,
                        "val_acc": 0.40699233716475086,
                        "val_ce_original": 1.3418261051177978
                      },
                      "11-20": {
                        "gradient_l2": 32.54886015786065,
                        "train_acc": 0.7708212560386474,
                        "train_loss": 2.914666179319223,
                        "val_acc": 0.6479885057471264,
                        "val_ce_original": 1.0147621320353617
                      },
                      "21-30": {
                        "gradient_l2": 36.08671453264025,
                        "train_acc": 0.8389371980676328,
                        "train_loss": 2.145449440346823,
                        "val_acc": 0.7263409961685824,
                        "val_ce_original": 0.761252966688739
                      },
                      "81-90": {
                        "gradient_l2": 36.70408079889086,
                        "train_acc": 0.9460144927536233,
                        "train_loss": 0.8901933726751141,
                        "val_acc": 0.7943486590038314,
                        "val_ce_original": 0.5762721324960391
                      },
                      "91-100": {
                        "gradient_l2": 34.19355833265516,
                        "train_acc": 0.9540096618357486,
                        "train_loss": 0.7939652107656001,
                        "val_acc": 0.8005747126436781,
                        "val_ce_original": 0.5631060841182868
                      }
                    }
                  },
                  "SimSR": {
                    "selected": {
                      "gradient_l2": 13.514493279986912,
                      "train_acc": 0.8055555555555556,
                      "train_loss": 2.0760189592838287,
                      "val_acc": 0.7701149425287357,
                      "val_ce_original": 0.701584569282002
                    },
                    "selected_epoch_median": 95.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 4.887498093975916,
                        "train_acc": 0.351256038647343,
                        "train_loss": 5.344305674235026,
                        "val_acc": 0.3587164750957854,
                        "val_ce_original": 1.3326798193984564
                      },
                      "11-20": {
                        "gradient_l2": 7.711292841699388,
                        "train_acc": 0.5045169082125603,
                        "train_loss": 4.547434300846524,
                        "val_acc": 0.5093869731800766,
                        "val_ce_original": 1.1621296243535146
                      },
                      "21-30": {
                        "gradient_l2": 10.007594815889995,
                        "train_acc": 0.6089130434782609,
                        "train_loss": 3.76030714114507,
                        "val_acc": 0.5918582375478926,
                        "val_ce_original": 1.0035762372944093
                      },
                      "81-90": {
                        "gradient_l2": 15.95713098049164,
                        "train_acc": 0.8029227053140097,
                        "train_loss": 2.0728991613619856,
                        "val_acc": 0.7287356321839079,
                        "val_ce_original": 0.7379283785820008
                      },
                      "91-100": {
                        "gradient_l2": 15.574915946854487,
                        "train_acc": 0.814975845410628,
                        "train_loss": 1.9696362228029305,
                        "val_acc": 0.7399425287356322,
                        "val_ce_original": 0.7280551080902418
                      }
                    }
                  },
                  "SimView": {
                    "selected": {
                      "gradient_l2": 6.5437684588962135,
                      "train_acc": 0.6956521739130435,
                      "train_loss": 3.530476142962774,
                      "val_acc": 0.7480842911877396,
                      "val_ce_original": 0.7492427660359277
                    },
                    "selected_epoch_median": 89.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 3.453001570701599,
                        "train_acc": 0.31268115942028984,
                        "train_loss": 5.555253714323044,
                        "val_acc": 0.33065134099616855,
                        "val_ce_original": 1.3582073741488987
                      },
                      "11-20": {
                        "gradient_l2": 3.548662735356225,
                        "train_acc": 0.41584541062801933,
                        "train_loss": 5.185202590624492,
                        "val_acc": 0.4568965517241378,
                        "val_ce_original": 1.2499144719706643
                      },
                      "21-30": {
                        "gradient_l2": 4.073304614755842,
                        "train_acc": 0.49954106280193245,
                        "train_loss": 4.756825475229157,
                        "val_acc": 0.5432950191570882,
                        "val_ce_original": 1.1166533718506493
                      },
                      "81-90": {
                        "gradient_l2": 7.365974463356865,
                        "train_acc": 0.7104589371980676,
                        "train_loss": 3.4838320500320865,
                        "val_acc": 0.6995210727969349,
                        "val_ce_original": 0.7539311018255022
                      },
                      "91-100": {
                        "gradient_l2": 7.48158976369434,
                        "train_acc": 0.7214251207729468,
                        "train_loss": 3.3739165854122906,
                        "val_acc": 0.7045977011494253,
                        "val_ce_original": 0.7324370738532808
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -320.17353579175705,
              "reversal": false,
              "risk_pass": false,
              "summary": {
                "Direct": {
                  "accuracy_pp": 75.25077160493828,
                  "kappa": 0.6700102880658436,
                  "macro_f1": 0.749341227885282,
                  "nll": 0.677537297141538,
                  "parameters": 7748,
                  "recall": [
                    0.8209876543209877,
                    0.7716049382716048,
                    0.7091049382716048,
                    0.7083333333333334
                  ]
                },
                "DirectSR": {
                  "accuracy_pp": 71.41203703703704,
                  "kappa": 0.6188271604938271,
                  "macro_f1": 0.714041046596731,
                  "nll": 0.7848759792736215,
                  "parameters": 7748,
                  "recall": [
                    0.7168209876543209,
                    0.7415123456790123,
                    0.6921296296296295,
                    0.7060185185185186
                  ]
                },
                "SimSR": {
                  "accuracy_pp": 66.28086419753086,
                  "kappa": 0.5504115226337448,
                  "macro_f1": 0.6600783288079204,
                  "nll": 0.8849725298943286,
                  "parameters": 1844,
                  "recall": [
                    0.6689814814814814,
                    0.6419753086419753,
                    0.6628086419753086,
                    0.6774691358024691
                  ]
                },
                "SimView": {
                  "accuracy_pp": 64.0432098765432,
                  "kappa": 0.5205761316872428,
                  "macro_f1": 0.6322714681109649,
                  "nll": 0.8930304022260205,
                  "parameters": 1844,
                  "recall": [
                    0.6820987654320987,
                    0.6682098765432098,
                    0.5516975308641975,
                    0.6597222222222221
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Direct": 80.76388888888889,
                    "DirectSR": 82.24537037037038,
                    "SimSR": 81.94444444444444,
                    "SimView": 81.29629629629629
                  },
                  "by_person_pp": {
                    "Direct": [
                      77.8125,
                      68.75,
                      76.875,
                      87.5,
                      96.25,
                      76.25,
                      86.875,
                      87.1875,
                      69.37500000000001
                    ],
                    "DirectSR": [
                      77.18750000000001,
                      73.33333333333334,
                      79.0625,
                      87.8125,
                      96.25,
                      81.87500000000001,
                      90.625,
                      87.8125,
                      66.25
                    ],
                    "SimSR": [
                      67.5,
                      76.25,
                      80.0,
                      91.25,
                      96.875,
                      77.8125,
                      93.4375,
                      86.5625,
                      67.81250000000001
                    ],
                    "SimView": [
                      70.3125,
                      70.41666666666666,
                      80.9375,
                      90.0,
                      95.625,
                      74.6875,
                      91.25,
                      86.87499999999999,
                      71.5625
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Direct": 79.82638888888889,
                    "DirectSR": 77.88194444444444,
                    "SimSR": 77.95138888888889,
                    "SimView": 80.625
                  },
                  "by_person_pp": {
                    "Direct": [
                      70.625,
                      66.5625,
                      79.6875,
                      81.875,
                      94.68749999999999,
                      79.0625,
                      86.87499999999999,
                      95.3125,
                      63.74999999999999
                    ],
                    "DirectSR": [
                      63.4375,
                      65.625,
                      86.25,
                      78.4375,
                      90.3125,
                      78.4375,
                      87.1875,
                      89.375,
                      61.87499999999999
                    ],
                    "SimSR": [
                      69.0625,
                      63.125,
                      86.875,
                      78.4375,
                      90.3125,
                      80.31250000000001,
                      86.5625,
                      89.68750000000001,
                      57.18749999999999
                    ],
                    "SimView": [
                      70.9375,
                      66.5625,
                      84.375,
                      83.125,
                      96.875,
                      77.1875,
                      87.8125,
                      93.75,
                      64.99999999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  3.59375,
                  -0.7142857142857143,
                  -4.375,
                  -1.875,
                  -0.78125,
                  1.71875,
                  -2.65625,
                  0.9375,
                  -1.71875
                ],
                "by_seed_pp": [
                  -0.8432539682539683,
                  -0.46130952380952395
                ],
                "fixed_trial_seed": 318,
                "harmed": 0,
                "left": "Direct",
                "lost_trial_seed": 355,
                "mean_pp": -0.652281746031746,
                "person_seed_pp": [
                  [
                    5.3125,
                    1.875
                  ],
                  [
                    -0.7142857142857143,
                    -0.7142857142857143
                  ],
                  [
                    -4.375,
                    -4.375
                  ],
                  [
                    -1.5625,
                    -2.1875
                  ],
                  [
                    -0.625,
                    -0.9375
                  ],
                  [
                    4.375,
                    -0.9375
                  ],
                  [
                    -2.8125,
                    -2.5
                  ],
                  [
                    0.0,
                    1.875
                  ],
                  [
                    -7.1875,
                    3.75
                  ]
                ],
                "right": "SimView",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "DirectSR": {
                  "candidate_control": {
                    "by_person_pp": [
                      3.90625,
                      -1.4285714285714286,
                      -4.375,
                      1.5625,
                      2.1875,
                      -2.5,
                      -2.03125,
                      2.65625,
                      2.5
                    ],
                    "by_seed_pp": [
                      0.8333333333333334,
                      -0.2827380952380953
                    ],
                    "fixed_trial_seed": 438,
                    "harmed": 0,
                    "left": "Direct",
                    "lost_trial_seed": 421,
                    "mean_pp": 0.275297619047619,
                    "person_seed_pp": [
                      [
                        5.9375,
                        1.875
                      ],
                      [
                        -2.5,
                        -0.35714285714285715
                      ],
                      [
                        -4.375,
                        -4.375
                      ],
                      [
                        2.1875,
                        0.9375
                      ],
                      [
                        1.5625,
                        2.8125
                      ],
                      [
                        -0.9375,
                        -4.0625
                      ],
                      [
                        -1.25,
                        -2.8125
                      ],
                      [
                        1.875,
                        3.4375
                      ],
                      [
                        5.0,
                        0.0
                      ]
                    ],
                    "right": "DirectSR",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.3125,
                      0.7142857142857143,
                      0.0,
                      -3.4375,
                      -2.96875,
                      4.21875,
                      -0.625,
                      -1.71875,
                      -4.21875
                    ],
                    "by_seed_pp": [
                      -1.6765873015873016,
                      -0.17857142857142863
                    ],
                    "fixed_trial_seed": 418,
                    "harmed": 0,
                    "left": "DirectSR",
                    "lost_trial_seed": 472,
                    "mean_pp": -0.927579365079365,
                    "person_seed_pp": [
                      [
                        -0.625,
                        0.0
                      ],
                      [
                        1.7857142857142858,
                        -0.35714285714285715
                      ],
                      [
                        0.0,
                        0.0
                      ],
                      [
                        -3.75,
                        -3.125
                      ],
                      [
                        -2.1875,
                        -3.75
                      ],
                      [
                        5.3125,
                        3.125
                      ],
                      [
                        -1.5625,
                        0.3125
                      ],
                      [
                        -1.875,
                        -1.5625
                      ],
                      [
                        -12.1875,
                        3.75
                      ]
                    ],
                    "right": "SimView",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 2
                  }
                },
                "SimSR": {
                  "candidate_control": {
                    "by_person_pp": [
                      5.9375,
                      -1.25,
                      -5.15625,
                      -0.15625,
                      1.875,
                      -1.40625,
                      -3.125,
                      3.125,
                      4.0625
                    ],
                    "by_seed_pp": [
                      0.6001984126984127,
                      0.26785714285714285
                    ],
                    "fixed_trial_seed": 504,
                    "harmed": 1,
                    "left": "Direct",
                    "lost_trial_seed": 478,
                    "mean_pp": 0.4340277777777778,
                    "person_seed_pp": [
                      [
                        7.1875,
                        4.6875
                      ],
                      [
                        -1.7857142857142858,
                        -0.7142857142857143
                      ],
                      [
                        -5.625,
                        -4.6875
                      ],
                      [
                        -0.3125,
                        0.0
                      ],
                      [
                        1.5625,
                        2.1875
                      ],
                      [
                        -0.3125,
                        -2.5
                      ],
                      [
                        -2.1875,
                        -4.0625
                      ],
                      [
                        2.5,
                        3.75
                      ],
                      [
                        4.375,
                        3.75
                      ]
                    ],
                    "right": "SimSR",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.34375,
                      0.5357142857142857,
                      0.78125,
                      -1.71875,
                      -2.65625,
                      3.125,
                      0.46875,
                      -2.1875,
                      -5.78125
                    ],
                    "by_seed_pp": [
                      -1.443452380952381,
                      -0.7291666666666666
                    ],
                    "fixed_trial_seed": 395,
                    "harmed": 1,
                    "left": "SimSR",
                    "lost_trial_seed": 458,
                    "mean_pp": -1.086309523809524,
                    "person_seed_pp": [
                      [
                        -1.875,
                        -2.8125
                      ],
                      [
                        1.0714285714285714,
                        0.0
                      ],
                      [
                        1.25,
                        0.3125
                      ],
                      [
                        -1.25,
                        -2.1875
                      ],
                      [
                        -2.1875,
                        -3.125
                      ],
                      [
                        4.6875,
                        1.5625
                      ],
                      [
                        -0.625,
                        1.5625
                      ],
                      [
                        -2.5,
                        -1.875
                      ],
                      [
                        -11.5625,
                        0.0
                      ]
                    ],
                    "right": "SimView",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Direct": {
                    "selected": {
                      "gradient_l2": 9.844854593276978,
                      "train_acc": 0.8214075276575277,
                      "train_loss": 1.8514844371212855,
                      "val_acc": 0.7951148388648389,
                      "val_ce_original": 0.5131253397299184
                    },
                    "selected_epoch_median": 48.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.366886546876696,
                        "train_acc": 0.7173496873496873,
                        "train_loss": 2.4061302282633608,
                        "val_acc": 0.5933402477152477,
                        "val_ce_original": 0.6822408591707547
                      },
                      "11-20": {
                        "gradient_l2": 10.207572446929083,
                        "train_acc": 0.7874481421356421,
                        "train_loss": 2.0792498525866754,
                        "val_acc": 0.7304467291967293,
                        "val_ce_original": 0.5723045430249638
                      },
                      "21-30": {
                        "gradient_l2": 10.393963487943013,
                        "train_acc": 0.8068381734006734,
                        "train_loss": 1.9604832124268567,
                        "val_acc": 0.7390343915343917,
                        "val_ce_original": 0.5378981355991629
                      },
                      "81-90": {
                        "gradient_l2": 9.564047985606726,
                        "train_acc": 0.8464650222462722,
                        "train_loss": 1.7181106489234503,
                        "val_acc": 0.7454722823472824,
                        "val_ce_original": 0.535925497694148
                      },
                      "91-100": {
                        "gradient_l2": 9.330302172236975,
                        "train_acc": 0.8508915043290044,
                        "train_loss": 1.696538651574541,
                        "val_acc": 0.7442246873496874,
                        "val_ce_original": 0.5411608765522639
                      }
                    }
                  },
                  "DirectSR": {
                    "selected": {
                      "gradient_l2": 13.04634870423211,
                      "train_acc": 0.8681179353054352,
                      "train_loss": 1.3194884889655643,
                      "val_acc": 0.7779791967291967,
                      "val_ce_original": 0.5512704129020373
                    },
                    "selected_epoch_median": 56.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 19.010473828845555,
                        "train_acc": 0.7401695526695528,
                        "train_loss": 2.0672079130234544,
                        "val_acc": 0.6191708754208753,
                        "val_ce_original": 0.6739531548486816
                      },
                      "11-20": {
                        "gradient_l2": 16.557098621792264,
                        "train_acc": 0.8137457912457912,
                        "train_loss": 1.6465764167352959,
                        "val_acc": 0.7228709716209716,
                        "val_ce_original": 0.5710940422283279
                      },
                      "21-30": {
                        "gradient_l2": 16.20033744441138,
                        "train_acc": 0.838332205988456,
                        "train_loss": 1.4982727693186866,
                        "val_acc": 0.7342977392977392,
                        "val_ce_original": 0.5599240409831207
                      },
                      "81-90": {
                        "gradient_l2": 13.237153177791171,
                        "train_acc": 0.8881108706108706,
                        "train_loss": 1.1521907242028804,
                        "val_acc": 0.7364634439634439,
                        "val_ce_original": 0.5964279995610317
                      },
                      "91-100": {
                        "gradient_l2": 12.93689158492618,
                        "train_acc": 0.8912663840788841,
                        "train_loss": 1.1226147516623692,
                        "val_acc": 0.7363576238576238,
                        "val_ce_original": 0.6052286318606801
                      }
                    }
                  },
                  "SimSR": {
                    "selected": {
                      "gradient_l2": 4.818121512730916,
                      "train_acc": 0.784589947089947,
                      "train_loss": 1.8427999770199814,
                      "val_acc": 0.766432178932179,
                      "val_ce_original": 0.5353380996319983
                    },
                    "selected_epoch_median": 65.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 4.286467797226376,
                        "train_acc": 0.5973943302068302,
                        "train_loss": 2.6586425658067068,
                        "val_acc": 0.6063191438191438,
                        "val_ce_original": 0.6514777257210678
                      },
                      "11-20": {
                        "gradient_l2": 4.143717355198331,
                        "train_acc": 0.6977941618566619,
                        "train_loss": 2.2697301513618893,
                        "val_acc": 0.6863128306878308,
                        "val_ce_original": 0.5975112109548515
                      },
                      "21-30": {
                        "gradient_l2": 4.5458233621385356,
                        "train_acc": 0.7360663930976431,
                        "train_loss": 2.0842180592483945,
                        "val_acc": 0.7095842352092352,
                        "val_ce_original": 0.5693595288528337
                      },
                      "81-90": {
                        "gradient_l2": 4.52587051457829,
                        "train_acc": 0.7942945075757576,
                        "train_loss": 1.7672114457355608,
                        "val_acc": 0.7364348845598846,
                        "val_ce_original": 0.5450450785044167
                      },
                      "91-100": {
                        "gradient_l2": 4.287960855828391,
                        "train_acc": 0.7990389760702261,
                        "train_loss": 1.739369457860788,
                        "val_acc": 0.7347129028379028,
                        "val_ce_original": 0.5480622373521329
                      }
                    }
                  },
                  "SimView": {
                    "selected": {
                      "gradient_l2": 3.6959276464250355,
                      "train_acc": 0.7484592953342954,
                      "train_loss": 2.2512783059367427,
                      "val_acc": 0.7701599326599328,
                      "val_ce_original": 0.541218216634459
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 2.687751941548454,
                        "train_acc": 0.5608856421356422,
                        "train_loss": 2.827089185626418,
                        "val_acc": 0.580349025974026,
                        "val_ce_original": 0.6691812843084335
                      },
                      "11-20": {
                        "gradient_l2": 2.39955521358384,
                        "train_acc": 0.6487008477633477,
                        "train_loss": 2.6269300526601302,
                        "val_acc": 0.6621025733525734,
                        "val_ce_original": 0.6221196258233653
                      },
                      "21-30": {
                        "gradient_l2": 2.6303127388159435,
                        "train_acc": 0.6930235389610391,
                        "train_loss": 2.50279041380794,
                        "val_acc": 0.6896320346320346,
                        "val_ce_original": 0.5887125555839804
                      },
                      "81-90": {
                        "gradient_l2": 3.353389896286858,
                        "train_acc": 0.7614433772246273,
                        "train_loss": 2.1955722442600463,
                        "val_acc": 0.7342727873977875,
                        "val_ce_original": 0.5421785390625397
                      },
                      "91-100": {
                        "gradient_l2": 3.4365913457340667,
                        "train_acc": 0.7671333874458875,
                        "train_loss": 2.16619755361919,
                        "val_acc": 0.7386171236171236,
                        "val_ce_original": 0.5388968578229348
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -319.0258751902588,
              "reversal": true,
              "risk_pass": true,
              "summary": {
                "Direct": {
                  "accuracy_pp": 80.27777777777777,
                  "kappa": 0.6055555555555556,
                  "macro_f1": 0.8020380566508241,
                  "nll": 0.4167866024868745,
                  "parameters": 5506,
                  "recall": [
                    0.80625,
                    0.7993055555555555
                  ]
                },
                "DirectSR": {
                  "accuracy_pp": 80.00248015873017,
                  "kappa": 0.6000496031746031,
                  "macro_f1": 0.7988447153693631,
                  "nll": 0.4308912549806284,
                  "parameters": 5506,
                  "recall": [
                    0.7876488095238096,
                    0.8124007936507938
                  ]
                },
                "SimSR": {
                  "accuracy_pp": 79.84375,
                  "kappa": 0.5968749999999999,
                  "macro_f1": 0.7968932812488482,
                  "nll": 0.4242812673382491,
                  "parameters": 1314,
                  "recall": [
                    0.8012400793650793,
                    0.7956349206349206
                  ]
                },
                "SimView": {
                  "accuracy_pp": 80.93005952380953,
                  "kappa": 0.6186011904761906,
                  "macro_f1": 0.8077931809799073,
                  "nll": 0.4287162741474186,
                  "parameters": 1314,
                  "recall": [
                    0.8204861111111112,
                    0.7981150793650794
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": 5.277639991181658,
          "fit_count": 144,
          "fit_seal_sha256": "9b3ebc06b60382e46f04e30a6591de2e5649f7431daed047f30a454b084faec9",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "97e18c69182ee594c3347f0ba6f7093cd52fc7d52e0f35245458f0aedd73f9cf",
            "artifact_manifest_sha256": "95615029cb0819004dc9b6c01ac63e158f11141e113991655f4fe22d45dd8770",
            "contract_sha256": "b8ce5a8a10b7f019921d1182912e4dd7e84c7dcdff593610bccd63c67c020408",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cocompare_lab10-tx",
            "transfer_bytes": 78695674,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-cocompare-v1",
          "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Direct",
              "outer": 0,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Direct-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "DirectSR",
              "outer": 0,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 12,
              "primary_epoch": 79,
              "seed": 0,
              "source_only_shadow_epoch": 62,
              "task_id": "fit-DirectSR-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "SimSR",
              "outer": 2,
              "primary_acc_ties": 29,
              "primary_ce_tiebreaks": 12,
              "primary_epoch": 98,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-SimSR-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "SimSR",
              "outer": 4,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 84,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-SimSR-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "SimSR",
              "outer": 6,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 18,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-SimSR-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "DirectSR",
              "outer": 6,
              "primary_acc_ties": 26,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 96,
              "seed": 0,
              "source_only_shadow_epoch": 91,
              "task_id": "fit-DirectSR-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "SimView",
              "outer": 8,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 90,
              "seed": 0,
              "source_only_shadow_epoch": 89,
              "task_id": "fit-SimView-BNCI2014004-seed0-outer8"
            },
            {
              "arm": "SimSR",
              "outer": 0,
              "primary_acc_ties": 47,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 58,
              "seed": 1,
              "source_only_shadow_epoch": 91,
              "task_id": "fit-SimSR-BNCI2014004-seed1-outer0"
            },
            {
              "arm": "SimSR",
              "outer": 3,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 95,
              "task_id": "fit-SimSR-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Direct",
              "outer": 3,
              "primary_acc_ties": 24,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Direct-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "SimView",
              "outer": 5,
              "primary_acc_ties": 15,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 79,
              "seed": 1,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-SimView-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "DirectSR",
              "outer": 5,
              "primary_acc_ties": 23,
              "primary_ce_tiebreaks": 13,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 85,
              "task_id": "fit-DirectSR-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "Direct",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 25,
              "seed": 1,
              "source_only_shadow_epoch": 44,
              "task_id": "fit-Direct-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_cocompare_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cocompare-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cocompare-v1",
      "closing_run": {
        "analysis_receipt_sha256": "97e18c69182ee594c3347f0ba6f7093cd52fc7d52e0f35245458f0aedd73f9cf",
        "artifact_manifest_sha256": "95615029cb0819004dc9b6c01ac63e158f11141e113991655f4fe22d45dd8770",
        "contract_sha256": "b8ce5a8a10b7f019921d1182912e4dd7e84c7dcdff593610bccd63c67c020408",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_cocompare_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_cocompare_lab10-tx",
        "transfer_bytes": 78695674,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "CO single-slot sign supervision after R149 in the approved 24h phase. Four matched arms and two seeds on exposed 001/004 only. No escalation or new protocol. Count from 09:42+08 including all waits, end 19:42+08 within 20:12+08. No external review."
    },
    {
      "campaign_id": "mvcnet-coeven-v5-20261230",
      "closed_at": "2026-12-30T03:27:24.622696+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "4e4b051a26b6560487e6da638d290ccb891b4898497613583070d7c67fc2a5fe",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Copy": 73.93904320987653,
                    "Even": 74.26697530864197,
                    "Flip": 75.25077160493828,
                    "PairCE": 75.81018518518519
                  },
                  "by_person_pp": {
                    "Copy": [
                      81.07638888888889,
                      57.29166666666667,
                      91.31944444444444,
                      70.48611111111111,
                      75.34722222222221,
                      62.326388888888886,
                      74.30555555555556,
                      75.86805555555556,
                      77.43055555555556
                    ],
                    "Even": [
                      81.25,
                      58.68055555555556,
                      92.01388888888889,
                      68.92361111111111,
                      72.39583333333333,
                      66.14583333333334,
                      69.96527777777779,
                      78.81944444444444,
                      80.20833333333333
                    ],
                    "Flip": [
                      79.6875,
                      52.43055555555556,
                      93.22916666666667,
                      72.39583333333333,
                      69.44444444444444,
                      63.71527777777777,
                      80.55555555555556,
                      82.46527777777779,
                      83.33333333333333
                    ],
                    "PairCE": [
                      80.38194444444444,
                      57.638888888888886,
                      92.88194444444444,
                      71.18055555555556,
                      71.00694444444444,
                      69.44444444444444,
                      75.69444444444444,
                      81.25,
                      82.8125
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  1.5625,
                  6.25,
                  -1.2152777777777777,
                  -3.4722222222222223,
                  2.9513888888888893,
                  2.430555555555556,
                  -10.590277777777779,
                  -3.645833333333333,
                  -3.125
                ],
                "by_seed_pp": [
                  -0.7330246913580247,
                  -1.2345679012345678
                ],
                "fixed_trial_seed": 370,
                "harmed": 1,
                "left": "Even",
                "lost_trial_seed": 421,
                "mean_pp": -0.9837962962962963,
                "person_seed_pp": [
                  [
                    1.7361111111111112,
                    1.3888888888888888
                  ],
                  [
                    6.944444444444445,
                    5.555555555555555
                  ],
                  [
                    -2.4305555555555554,
                    0.0
                  ],
                  [
                    -0.6944444444444444,
                    -6.25
                  ],
                  [
                    4.166666666666667,
                    1.7361111111111112
                  ],
                  [
                    3.8194444444444446,
                    1.0416666666666667
                  ],
                  [
                    -15.625,
                    -5.555555555555555
                  ],
                  [
                    -4.861111111111111,
                    -2.4305555555555554
                  ],
                  [
                    0.3472222222222222,
                    -6.597222222222222
                  ]
                ],
                "right": "Flip",
                "risk_pass": false,
                "severe": 1,
                "wins": 4
              },
              "controls": {
                "Copy": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.17361111111111116,
                      1.3888888888888888,
                      0.6944444444444444,
                      -1.5625,
                      -2.951388888888889,
                      3.819444444444444,
                      -4.340277777777778,
                      2.951388888888889,
                      2.777777777777778
                    ],
                    "by_seed_pp": [
                      0.23148148148148145,
                      0.4243827160493828
                    ],
                    "fixed_trial_seed": 281,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 264,
                    "mean_pp": 0.32793209876543217,
                    "person_seed_pp": [
                      [
                        -0.6944444444444444,
                        1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        3.4722222222222223
                      ],
                      [
                        0.6944444444444444,
                        0.6944444444444444
                      ],
                      [
                        -0.3472222222222222,
                        -2.7777777777777777
                      ],
                      [
                        -3.4722222222222223,
                        -2.4305555555555554
                      ],
                      [
                        4.861111111111111,
                        2.7777777777777777
                      ],
                      [
                        -3.125,
                        -5.555555555555555
                      ],
                      [
                        0.3472222222222222,
                        5.555555555555555
                      ],
                      [
                        4.513888888888889,
                        1.0416666666666667
                      ]
                    ],
                    "right": "Copy",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.3888888888888888,
                      4.861111111111112,
                      -1.9097222222222223,
                      -1.9097222222222223,
                      5.902777777777779,
                      -1.3888888888888888,
                      -6.25,
                      -6.597222222222221,
                      -5.902777777777779
                    ],
                    "by_seed_pp": [
                      -0.9645061728395061,
                      -1.6589506172839505
                    ],
                    "fixed_trial_seed": 449,
                    "harmed": 3,
                    "left": "Copy",
                    "lost_trial_seed": 517,
                    "mean_pp": -1.3117283950617284,
                    "person_seed_pp": [
                      [
                        2.4305555555555554,
                        0.3472222222222222
                      ],
                      [
                        7.638888888888889,
                        2.0833333333333335
                      ],
                      [
                        -3.125,
                        -0.6944444444444444
                      ],
                      [
                        -0.3472222222222222,
                        -3.4722222222222223
                      ],
                      [
                        7.638888888888889,
                        4.166666666666667
                      ],
                      [
                        -1.0416666666666667,
                        -1.7361111111111112
                      ],
                      [
                        -12.5,
                        0.0
                      ],
                      [
                        -5.208333333333333,
                        -7.986111111111111
                      ],
                      [
                        -4.166666666666667,
                        -7.638888888888889
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 3
                  }
                },
                "PairCE": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.8680555555555556,
                      1.0416666666666665,
                      -0.8680555555555556,
                      -2.2569444444444446,
                      1.3888888888888888,
                      -3.2986111111111107,
                      -5.729166666666666,
                      -2.430555555555556,
                      -2.6041666666666665
                    ],
                    "by_seed_pp": [
                      -1.3503086419753088,
                      -1.7361111111111107
                    ],
                    "fixed_trial_seed": 197,
                    "harmed": 1,
                    "left": "Even",
                    "lost_trial_seed": 277,
                    "mean_pp": -1.5432098765432096,
                    "person_seed_pp": [
                      [
                        0.0,
                        1.7361111111111112
                      ],
                      [
                        3.125,
                        -1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        -1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        -3.8194444444444446
                      ],
                      [
                        1.7361111111111112,
                        1.0416666666666667
                      ],
                      [
                        -4.861111111111111,
                        -1.7361111111111112
                      ],
                      [
                        -6.25,
                        -5.208333333333333
                      ],
                      [
                        -4.513888888888889,
                        -0.3472222222222222
                      ],
                      [
                        0.0,
                        -5.208333333333333
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.6944444444444444,
                      5.208333333333334,
                      -0.3472222222222222,
                      -1.2152777777777777,
                      1.5625,
                      5.729166666666666,
                      -4.861111111111111,
                      -1.215277777777778,
                      -0.5208333333333333
                    ],
                    "by_seed_pp": [
                      0.6172839506172839,
                      0.5015432098765432
                    ],
                    "fixed_trial_seed": 314,
                    "harmed": 0,
                    "left": "PairCE",
                    "lost_trial_seed": 285,
                    "mean_pp": 0.5594135802469137,
                    "person_seed_pp": [
                      [
                        1.7361111111111112,
                        -0.3472222222222222
                      ],
                      [
                        3.8194444444444446,
                        6.597222222222222
                      ],
                      [
                        -1.7361111111111112,
                        1.0416666666666667
                      ],
                      [
                        0.0,
                        -2.4305555555555554
                      ],
                      [
                        2.4305555555555554,
                        0.6944444444444444
                      ],
                      [
                        8.680555555555555,
                        2.7777777777777777
                      ],
                      [
                        -9.375,
                        -0.3472222222222222
                      ],
                      [
                        -0.3472222222222222,
                        -2.0833333333333335
                      ],
                      [
                        0.3472222222222222,
                        -1.3888888888888888
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Copy": {
                    "selected": {
                      "gradient_l2": 36.9271633360121,
                      "train_acc": 0.9376811594202898,
                      "train_loss": 1.308030975361665,
                      "val_acc": 0.8639846743295019,
                      "val_ce_original": 0.4904353651735518
                    },
                    "selected_epoch_median": 89.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 19.368228080537584,
                        "train_acc": 0.5675603864734299,
                        "train_loss": 4.541727518704203,
                        "val_acc": 0.41886973180076637,
                        "val_ce_original": 1.3434407472610472
                      },
                      "11-20": {
                        "gradient_l2": 28.54054724375407,
                        "train_acc": 0.7684541062801933,
                        "train_loss": 3.2672376486990187,
                        "val_acc": 0.6801724137931036,
                        "val_ce_original": 1.0052449017763139
                      },
                      "21-30": {
                        "gradient_l2": 32.64628370073107,
                        "train_acc": 0.8378019323671498,
                        "train_loss": 2.5609272579352056,
                        "val_acc": 0.7598659003831417,
                        "val_ce_original": 0.7275752963291275
                      },
                      "81-90": {
                        "gradient_l2": 37.585202545589866,
                        "train_acc": 0.9376570048309179,
                        "train_loss": 1.2747469277017647,
                        "val_acc": 0.821360153256705,
                        "val_ce_original": 0.531442802482181
                      },
                      "91-100": {
                        "gradient_l2": 35.33253898620606,
                        "train_acc": 0.9446376811594202,
                        "train_loss": 1.17613975678881,
                        "val_acc": 0.8296934865900383,
                        "val_ce_original": 0.5201088915682502
                      }
                    }
                  },
                  "Even": {
                    "selected": {
                      "gradient_l2": 31.329747517903645,
                      "train_acc": 0.9227053140096619,
                      "train_loss": 1.6024328503343794,
                      "val_acc": 0.8668582375478926,
                      "val_ce_original": 0.47783365845680237
                    },
                    "selected_epoch_median": 87.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.09963183403015,
                        "train_acc": 0.5487439613526571,
                        "train_loss": 4.756181494394937,
                        "val_acc": 0.4138888888888889,
                        "val_ce_original": 1.34979031946924
                      },
                      "11-20": {
                        "gradient_l2": 22.50930118560791,
                        "train_acc": 0.7474637681159421,
                        "train_loss": 3.6513719932900535,
                        "val_acc": 0.6802681992337166,
                        "val_ce_original": 1.0298343926668165
                      },
                      "21-30": {
                        "gradient_l2": 26.14063146909078,
                        "train_acc": 0.8154347826086956,
                        "train_loss": 2.970789651075999,
                        "val_acc": 0.756992337164751,
                        "val_ce_original": 0.7393208063311046
                      },
                      "81-90": {
                        "gradient_l2": 33.218553596072724,
                        "train_acc": 0.9219082125603865,
                        "train_loss": 1.6181877923508485,
                        "val_acc": 0.8219348659003831,
                        "val_ce_original": 0.5052952581809627
                      },
                      "91-100": {
                        "gradient_l2": 31.01325712733799,
                        "train_acc": 0.9311111111111112,
                        "train_loss": 1.5000325964556802,
                        "val_acc": 0.8247126436781609,
                        "val_ce_original": 0.49359711627993325
                      }
                    }
                  },
                  "Flip": {
                    "selected": {
                      "gradient_l2": 26.249648094177246,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.0301683561669455,
                      "val_acc": 0.864942528735632,
                      "val_ce_original": 0.5105316730009185
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.358641362190246,
                        "train_acc": 0.5084782608695653,
                        "train_loss": 4.992518250478639,
                        "val_acc": 0.37528735632183907,
                        "val_ce_original": 1.3622751633326213
                      },
                      "11-20": {
                        "gradient_l2": 15.85183653301663,
                        "train_acc": 0.6990821256038646,
                        "train_loss": 4.0822396881050524,
                        "val_acc": 0.6513409961685824,
                        "val_ce_original": 1.1006470021274355
                      },
                      "21-30": {
                        "gradient_l2": 19.045985582139757,
                        "train_acc": 0.7658937198067632,
                        "train_loss": 3.4695240663157576,
                        "val_acc": 0.7439655172413793,
                        "val_ce_original": 0.8296497656239403
                      },
                      "81-90": {
                        "gradient_l2": 26.751701238420274,
                        "train_acc": 0.8813043478260868,
                        "train_loss": 2.0549831856456064,
                        "val_acc": 0.8189655172413793,
                        "val_ce_original": 0.535426842007372
                      },
                      "91-100": {
                        "gradient_l2": 27.10773072772556,
                        "train_acc": 0.8958212560386474,
                        "train_loss": 1.9389524055851832,
                        "val_acc": 0.8231800766283525,
                        "val_ce_original": 0.5186292042334874
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 28.799808343251545,
                      "train_acc": 0.911111111111111,
                      "train_loss": 1.8100595581862662,
                      "val_acc": 0.8745210727969348,
                      "val_ce_original": 0.45952577806181377
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.703693050808377,
                        "train_acc": 0.5506280193236717,
                        "train_loss": 4.820969931615724,
                        "val_acc": 0.4102490421455938,
                        "val_ce_original": 1.3534169885847305
                      },
                      "11-20": {
                        "gradient_l2": 20.15998233689202,
                        "train_acc": 0.7511352657004831,
                        "train_loss": 3.804405289557245,
                        "val_acc": 0.6921455938697316,
                        "val_ce_original": 1.0485090729263091
                      },
                      "21-30": {
                        "gradient_l2": 23.58747945361667,
                        "train_acc": 0.8164734299516909,
                        "train_loss": 3.179394904441304,
                        "val_acc": 0.7729885057471264,
                        "val_ce_original": 0.7594601588116752
                      },
                      "81-90": {
                        "gradient_l2": 30.111927435133193,
                        "train_acc": 0.9152898550724637,
                        "train_loss": 1.8776680600312021,
                        "val_acc": 0.8338122605363983,
                        "val_ce_original": 0.49079518044988313
                      },
                      "91-100": {
                        "gradient_l2": 28.729450792736472,
                        "train_acc": 0.9257004830917874,
                        "train_loss": 1.7608014490041466,
                        "val_acc": 0.8386973180076629,
                        "val_ce_original": 0.47631433995233646
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Copy": {
                  "accuracy_pp": 73.93904320987653,
                  "kappa": 0.6525205761316872,
                  "macro_f1": 0.7394949193322067,
                  "nll": 0.687036951151184,
                  "parameters": 7748,
                  "recall": [
                    0.7484567901234568,
                    0.7445987654320987,
                    0.7299382716049383,
                    0.7345679012345677
                  ]
                },
                "Even": {
                  "accuracy_pp": 74.26697530864197,
                  "kappa": 0.6568930041152263,
                  "macro_f1": 0.7417625724210146,
                  "nll": 0.6724662401515968,
                  "parameters": 7748,
                  "recall": [
                    0.76929012345679,
                    0.7584876543209876,
                    0.7307098765432098,
                    0.7121913580246912
                  ]
                },
                "Flip": {
                  "accuracy_pp": 75.25077160493828,
                  "kappa": 0.6700102880658436,
                  "macro_f1": 0.749341227885282,
                  "nll": 0.677537297141538,
                  "parameters": 7748,
                  "recall": [
                    0.8209876543209877,
                    0.7716049382716048,
                    0.7091049382716048,
                    0.7083333333333334
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 75.81018518518518,
                  "kappa": 0.6774691358024693,
                  "macro_f1": 0.7557598013656935,
                  "nll": 0.6348187408550622,
                  "parameters": 7748,
                  "recall": [
                    0.8070987654320989,
                    0.7739197530864198,
                    0.73070987654321,
                    0.7206790123456791
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Copy": 82.01388888888889,
                    "Even": 81.89814814814815,
                    "Flip": 80.76388888888889,
                    "PairCE": 81.94444444444444
                  },
                  "by_person_pp": {
                    "Copy": [
                      73.75,
                      72.50000000000001,
                      79.0625,
                      89.375,
                      97.1875,
                      80.9375,
                      90.625,
                      87.5,
                      67.1875
                    ],
                    "Even": [
                      70.93750000000001,
                      73.33333333333334,
                      77.8125,
                      89.0625,
                      97.81249999999999,
                      83.75,
                      91.5625,
                      87.8125,
                      64.99999999999999
                    ],
                    "Flip": [
                      77.8125,
                      68.75,
                      76.875,
                      87.5,
                      96.25,
                      76.25,
                      86.875,
                      87.1875,
                      69.37500000000001
                    ],
                    "PairCE": [
                      74.6875,
                      71.24999999999999,
                      79.0625,
                      89.68750000000001,
                      97.1875,
                      79.6875,
                      88.12500000000001,
                      88.125,
                      69.68749999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Copy": 78.64583333333333,
                    "Even": 80.17361111111111,
                    "Flip": 79.82638888888889,
                    "PairCE": 80.24305555555556
                  },
                  "by_person_pp": {
                    "Copy": [
                      66.5625,
                      68.4375,
                      85.3125,
                      81.5625,
                      93.4375,
                      79.375,
                      87.5,
                      87.5,
                      58.12500000000001
                    ],
                    "Even": [
                      68.125,
                      69.37500000000001,
                      85.9375,
                      82.18749999999999,
                      93.75,
                      81.875,
                      87.8125,
                      91.25,
                      61.25000000000001
                    ],
                    "Flip": [
                      70.625,
                      66.5625,
                      79.6875,
                      81.875,
                      94.68749999999999,
                      79.0625,
                      86.87499999999999,
                      95.3125,
                      63.74999999999999
                    ],
                    "PairCE": [
                      70.3125,
                      67.1875,
                      82.1875,
                      82.5,
                      94.6875,
                      79.06249999999999,
                      88.125,
                      92.5,
                      65.625
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -4.6875,
                  3.5714285714285716,
                  3.59375,
                  0.9375,
                  0.3125,
                  5.15625,
                  2.8125,
                  -1.71875,
                  -3.4375
                ],
                "by_seed_pp": [
                  0.4513888888888889,
                  1.001984126984127
                ],
                "fixed_trial_seed": 298,
                "harmed": 0,
                "left": "Even",
                "lost_trial_seed": 259,
                "mean_pp": 0.7266865079365079,
                "person_seed_pp": [
                  [
                    -6.5625,
                    -2.8125
                  ],
                  [
                    2.5,
                    4.642857142857143
                  ],
                  [
                    3.125,
                    4.0625
                  ],
                  [
                    0.625,
                    1.25
                  ],
                  [
                    0.3125,
                    0.3125
                  ],
                  [
                    4.375,
                    5.9375
                  ],
                  [
                    3.125,
                    2.5
                  ],
                  [
                    -0.3125,
                    -3.125
                  ],
                  [
                    -3.125,
                    -3.75
                  ]
                ],
                "right": "Flip",
                "risk_pass": true,
                "severe": 0,
                "wins": 6
              },
              "controls": {
                "Copy": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.625,
                      0.8928571428571428,
                      -0.3125,
                      0.15625,
                      0.46875,
                      2.65625,
                      0.625,
                      2.03125,
                      0.46875
                    ],
                    "by_seed_pp": [
                      1.1904761904761907,
                      0.2232142857142857
                    ],
                    "fixed_trial_seed": 189,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 149,
                    "mean_pp": 0.706845238095238,
                    "person_seed_pp": [
                      [
                        -1.25,
                        0.0
                      ],
                      [
                        0.7142857142857143,
                        1.0714285714285714
                      ],
                      [
                        0.625,
                        -1.25
                      ],
                      [
                        0.0,
                        0.3125
                      ],
                      [
                        0.9375,
                        0.0
                      ],
                      [
                        3.75,
                        1.5625
                      ],
                      [
                        1.25,
                        0.0
                      ],
                      [
                        4.375,
                        -0.3125
                      ],
                      [
                        0.3125,
                        0.625
                      ]
                    ],
                    "right": "Copy",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -4.0625,
                      2.678571428571429,
                      3.90625,
                      0.78125,
                      -0.15625,
                      2.5,
                      2.1875,
                      -3.75,
                      -3.90625
                    ],
                    "by_seed_pp": [
                      -0.7390873015873016,
                      0.7787698412698413
                    ],
                    "fixed_trial_seed": 338,
                    "harmed": 0,
                    "left": "Copy",
                    "lost_trial_seed": 339,
                    "mean_pp": 0.019841269841269868,
                    "person_seed_pp": [
                      [
                        -5.3125,
                        -2.8125
                      ],
                      [
                        1.7857142857142858,
                        3.5714285714285716
                      ],
                      [
                        2.5,
                        5.3125
                      ],
                      [
                        0.625,
                        0.9375
                      ],
                      [
                        -0.625,
                        0.3125
                      ],
                      [
                        0.625,
                        4.375
                      ],
                      [
                        1.875,
                        2.5
                      ],
                      [
                        -4.6875,
                        -2.8125
                      ],
                      [
                        -3.4375,
                        -4.375
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  }
                },
                "PairCE": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.96875,
                      2.142857142857143,
                      1.25,
                      -0.46875,
                      -0.15625,
                      3.4375,
                      1.5625,
                      -0.78125,
                      -4.53125
                    ],
                    "by_seed_pp": [
                      -0.30257936507936506,
                      0.18849206349206346
                    ],
                    "fixed_trial_seed": 171,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 176,
                    "mean_pp": -0.05704365079365085,
                    "person_seed_pp": [
                      [
                        -5.625,
                        -0.3125
                      ],
                      [
                        0.7142857142857143,
                        3.5714285714285716
                      ],
                      [
                        1.5625,
                        0.9375
                      ],
                      [
                        0.625,
                        -1.5625
                      ],
                      [
                        0.3125,
                        -0.625
                      ],
                      [
                        3.4375,
                        3.4375
                      ],
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        0.625,
                        -2.1875
                      ],
                      [
                        -5.9375,
                        -3.125
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.71875,
                      1.4285714285714286,
                      2.34375,
                      1.40625,
                      0.46875,
                      1.71875,
                      1.25,
                      -0.9375,
                      1.09375
                    ],
                    "by_seed_pp": [
                      0.753968253968254,
                      0.8134920634920635
                    ],
                    "fixed_trial_seed": 233,
                    "harmed": 0,
                    "left": "PairCE",
                    "lost_trial_seed": 189,
                    "mean_pp": 0.7837301587301587,
                    "person_seed_pp": [
                      [
                        -0.9375,
                        -2.5
                      ],
                      [
                        1.7857142857142858,
                        1.0714285714285714
                      ],
                      [
                        1.5625,
                        3.125
                      ],
                      [
                        0.0,
                        2.8125
                      ],
                      [
                        0.0,
                        0.9375
                      ],
                      [
                        0.9375,
                        2.5
                      ],
                      [
                        1.5625,
                        0.9375
                      ],
                      [
                        -0.9375,
                        -0.9375
                      ],
                      [
                        2.8125,
                        -0.625
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Copy": {
                    "selected": {
                      "gradient_l2": 11.537359264161852,
                      "train_acc": 0.853909632034632,
                      "train_loss": 1.5473925877500463,
                      "val_acc": 0.8004779942279944,
                      "val_ce_original": 0.5042721260752943
                    },
                    "selected_epoch_median": 68.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 13.949402395884198,
                        "train_acc": 0.7437196368446368,
                        "train_loss": 2.1693735353593473,
                        "val_acc": 0.6262896825396826,
                        "val_ce_original": 0.6749847741590606
                      },
                      "11-20": {
                        "gradient_l2": 12.216791817877027,
                        "train_acc": 0.8132074464886965,
                        "train_loss": 1.8241654232254736,
                        "val_acc": 0.7393969456469456,
                        "val_ce_original": 0.5609652913279004
                      },
                      "21-30": {
                        "gradient_l2": 11.589390799734328,
                        "train_acc": 0.8334550114237614,
                        "train_loss": 1.6959686831964387,
                        "val_acc": 0.7496437590187592,
                        "val_ce_original": 0.5359808132880263
                      },
                      "81-90": {
                        "gradient_l2": 10.095002524058025,
                        "train_acc": 0.8791396855459355,
                        "train_loss": 1.4114203307915618,
                        "val_acc": 0.751853354978355,
                        "val_ce_original": 0.5496897876262665
                      },
                      "91-100": {
                        "gradient_l2": 10.447290529145132,
                        "train_acc": 0.8810377585377585,
                        "train_loss": 1.3859897262906586,
                        "val_acc": 0.7535678210678212,
                        "val_ce_original": 0.5522524093174271
                      }
                    }
                  },
                  "Even": {
                    "selected": {
                      "gradient_l2": 9.894232008192274,
                      "train_acc": 0.8440077861952863,
                      "train_loss": 1.6905255192959752,
                      "val_acc": 0.7998737373737375,
                      "val_ce_original": 0.49566630894939107
                    },
                    "selected_epoch_median": 46.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.577989586194356,
                        "train_acc": 0.7389456319143819,
                        "train_loss": 2.2516302470807674,
                        "val_acc": 0.6207614838864839,
                        "val_ce_original": 0.675852769282129
                      },
                      "11-20": {
                        "gradient_l2": 10.925200443797642,
                        "train_acc": 0.8082275132275133,
                        "train_loss": 1.9119372467199962,
                        "val_acc": 0.7358655002405003,
                        "val_ce_original": 0.5592895040081607
                      },
                      "21-30": {
                        "gradient_l2": 10.737328439288667,
                        "train_acc": 0.8261352362914862,
                        "train_loss": 1.787220386343974,
                        "val_acc": 0.7473484848484847,
                        "val_ce_original": 0.5355339486979777
                      },
                      "81-90": {
                        "gradient_l2": 9.511148232883878,
                        "train_acc": 0.8693962692400192,
                        "train_loss": 1.5233092697571826,
                        "val_acc": 0.7566750841750842,
                        "val_ce_original": 0.5437174924131897
                      },
                      "91-100": {
                        "gradient_l2": 9.559811223877801,
                        "train_acc": 0.8725108225108225,
                        "train_loss": 1.503005147697749,
                        "val_acc": 0.7536447811447812,
                        "val_ce_original": 0.546796334700452
                      }
                    }
                  },
                  "Flip": {
                    "selected": {
                      "gradient_l2": 9.844854593276978,
                      "train_acc": 0.8214075276575277,
                      "train_loss": 1.8514844371212855,
                      "val_acc": 0.7951148388648389,
                      "val_ce_original": 0.5131253397299184
                    },
                    "selected_epoch_median": 48.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.366886546876696,
                        "train_acc": 0.7173496873496873,
                        "train_loss": 2.4061302282633608,
                        "val_acc": 0.5933402477152477,
                        "val_ce_original": 0.6822408591707547
                      },
                      "11-20": {
                        "gradient_l2": 10.207572446929083,
                        "train_acc": 0.7874481421356421,
                        "train_loss": 2.0792498525866754,
                        "val_acc": 0.7304467291967293,
                        "val_ce_original": 0.5723045430249638
                      },
                      "21-30": {
                        "gradient_l2": 10.393963487943013,
                        "train_acc": 0.8068381734006734,
                        "train_loss": 1.9604832124268567,
                        "val_acc": 0.7390343915343917,
                        "val_ce_original": 0.5378981355991629
                      },
                      "81-90": {
                        "gradient_l2": 9.564047985606726,
                        "train_acc": 0.8464650222462722,
                        "train_loss": 1.7181106489234503,
                        "val_acc": 0.7454722823472824,
                        "val_ce_original": 0.535925497694148
                      },
                      "91-100": {
                        "gradient_l2": 9.330302172236975,
                        "train_acc": 0.8508915043290044,
                        "train_loss": 1.696538651574541,
                        "val_acc": 0.7442246873496874,
                        "val_ce_original": 0.5411608765522639
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 9.039547284444174,
                      "train_acc": 0.8459821428571428,
                      "train_loss": 1.7259242712347596,
                      "val_acc": 0.8071939634439634,
                      "val_ce_original": 0.49808500293228364
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.94533687432607,
                        "train_acc": 0.7388603294853295,
                        "train_loss": 2.321811585713316,
                        "val_acc": 0.613558201058201,
                        "val_ce_original": 0.6791618628634346
                      },
                      "11-20": {
                        "gradient_l2": 10.312567228741118,
                        "train_acc": 0.8079806998556999,
                        "train_loss": 1.992185118595759,
                        "val_acc": 0.7359066859066858,
                        "val_ce_original": 0.5636158110366927
                      },
                      "21-30": {
                        "gradient_l2": 10.277118160989549,
                        "train_acc": 0.8268048791486291,
                        "train_loss": 1.8721346902405773,
                        "val_acc": 0.751196188071188,
                        "val_ce_original": 0.5302466721998321
                      },
                      "81-90": {
                        "gradient_l2": 9.134140369627211,
                        "train_acc": 0.8641892887205387,
                        "train_loss": 1.6244902608019336,
                        "val_acc": 0.758606301106301,
                        "val_ce_original": 0.5301488599429527
                      },
                      "91-100": {
                        "gradient_l2": 9.15960332552592,
                        "train_acc": 0.8684849987974989,
                        "train_loss": 1.6020235817741466,
                        "val_acc": 0.7565328884078885,
                        "val_ce_original": 0.5348463067991865
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Copy": {
                  "accuracy_pp": 80.29761904761905,
                  "kappa": 0.6059523809523809,
                  "macro_f1": 0.8020318522123859,
                  "nll": 0.40624696570549773,
                  "parameters": 5506,
                  "recall": [
                    0.803968253968254,
                    0.801984126984127
                  ]
                },
                "Even": {
                  "accuracy_pp": 81.00446428571428,
                  "kappa": 0.6200892857142857,
                  "macro_f1": 0.809276426472326,
                  "nll": 0.39852103475260553,
                  "parameters": 5506,
                  "recall": [
                    0.8148313492063491,
                    0.8052579365079363
                  ]
                },
                "Flip": {
                  "accuracy_pp": 80.27777777777777,
                  "kappa": 0.6055555555555556,
                  "macro_f1": 0.8020380566508241,
                  "nll": 0.4167866024868745,
                  "parameters": 5506,
                  "recall": [
                    0.80625,
                    0.7993055555555555
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 81.06150793650794,
                  "kappa": 0.6212301587301587,
                  "macro_f1": 0.8100195852543935,
                  "nll": 0.40677528745282077,
                  "parameters": 5506,
                  "recall": [
                    0.820734126984127,
                    0.8004960317460317
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.12855489417989419,
          "fit_count": 144,
          "fit_seal_sha256": "3aa3009adb73114c57190b5a559316f191f8ce648591f3135f1da7773e21f6d3",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "e84a7d0640ddbde807133544591c9adfafc8c4eb10be03fe587a4e8633aee1c3",
            "artifact_manifest_sha256": "0836ee47567d572dac66619fe95ab2df742bff78ae136a15fcc664f8407f16bf",
            "contract_sha256": "4e4b051a26b6560487e6da638d290ccb891b4898497613583070d7c67fc2a5fe",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coeven_lab10-tx",
            "transfer_bytes": 66869038,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coeven-v1",
          "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Flip",
              "outer": 0,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Flip-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Even",
              "outer": 2,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 21,
              "seed": 0,
              "source_only_shadow_epoch": 22,
              "task_id": "fit-Even-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "PairCE",
              "outer": 4,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 90,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-PairCE-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Even",
              "outer": 6,
              "primary_acc_ties": 39,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 16,
              "seed": 0,
              "source_only_shadow_epoch": 30,
              "task_id": "fit-Even-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "PairCE",
              "outer": 3,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 77,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-PairCE-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Flip",
              "outer": 3,
              "primary_acc_ties": 24,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Flip-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Copy",
              "outer": 4,
              "primary_acc_ties": 13,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 100,
              "seed": 1,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-Copy-BNCI2014004-seed1-outer4"
            },
            {
              "arm": "Copy",
              "outer": 6,
              "primary_acc_ties": 15,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 77,
              "seed": 1,
              "source_only_shadow_epoch": 50,
              "task_id": "fit-Copy-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "Flip",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 25,
              "seed": 1,
              "source_only_shadow_epoch": 44,
              "task_id": "fit-Flip-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_coeven_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-coeven-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-coeven-v1",
      "closing_run": {
        "analysis_receipt_sha256": "e84a7d0640ddbde807133544591c9adfafc8c4eb10be03fe587a4e8633aee1c3",
        "artifact_manifest_sha256": "0836ee47567d572dac66619fe95ab2df742bff78ae136a15fcc664f8407f16bf",
        "contract_sha256": "4e4b051a26b6560487e6da638d290ccb891b4898497613583070d7c67fc2a5fe",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_coeven_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_coeven_lab10-tx",
        "transfer_bytes": 66869038,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "CO reversal gradient path after R150 within approved cumulative 24h. Four matched arms two seeds on exposed 001 and 004. Same protocol. Charge from 11:04+08 all waits included, close by 20:04+08 within 20:12+08. External review paused."
    },
    {
      "campaign_id": "mvcnet-coshield-v5-20261230",
      "closed_at": "2026-12-30T04:50:56.280330+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "2b7d45c0af3488b269b5de96d20c9d4258dadd4a0935c28dc447e71fb68a89c4",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Even": 74.26697530864197,
                    "Flip": 75.25077160493828,
                    "PairCE": 75.81018518518519,
                    "Shield": 74.78780864197532
                  },
                  "by_person_pp": {
                    "Even": [
                      81.25,
                      58.68055555555556,
                      92.01388888888889,
                      68.92361111111111,
                      72.39583333333333,
                      66.14583333333334,
                      69.96527777777779,
                      78.81944444444444,
                      80.20833333333333
                    ],
                    "Flip": [
                      79.6875,
                      52.43055555555556,
                      93.22916666666667,
                      72.39583333333333,
                      69.44444444444444,
                      63.71527777777777,
                      80.55555555555556,
                      82.46527777777779,
                      83.33333333333333
                    ],
                    "PairCE": [
                      80.38194444444444,
                      57.638888888888886,
                      92.88194444444444,
                      71.18055555555556,
                      71.00694444444444,
                      69.44444444444444,
                      75.69444444444444,
                      81.25,
                      82.8125
                    ],
                    "Shield": [
                      81.42361111111111,
                      57.291666666666664,
                      92.36111111111111,
                      67.36111111111111,
                      73.09027777777779,
                      66.49305555555556,
                      70.48611111111111,
                      81.25,
                      83.33333333333333
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  1.0416666666666667,
                  -0.3472222222222223,
                  -0.5208333333333334,
                  -3.819444444444444,
                  2.0833333333333335,
                  -2.951388888888889,
                  -5.208333333333334,
                  0.0,
                  0.5208333333333333
                ],
                "by_seed_pp": [
                  -1.1188271604938271,
                  -0.9259259259259256
                ],
                "fixed_trial_seed": 195,
                "harmed": 1,
                "left": "Shield",
                "lost_trial_seed": 248,
                "mean_pp": -1.0223765432098764,
                "person_seed_pp": [
                  [
                    0.0,
                    2.0833333333333335
                  ],
                  [
                    2.7777777777777777,
                    -3.4722222222222223
                  ],
                  [
                    0.6944444444444444,
                    -1.7361111111111112
                  ],
                  [
                    -2.4305555555555554,
                    -5.208333333333333
                  ],
                  [
                    1.0416666666666667,
                    3.125
                  ],
                  [
                    -5.555555555555555,
                    -0.3472222222222222
                  ],
                  [
                    -7.291666666666667,
                    -3.125
                  ],
                  [
                    -0.6944444444444444,
                    0.6944444444444444
                  ],
                  [
                    1.3888888888888888,
                    -0.3472222222222222
                  ]
                ],
                "right": "PairCE",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.1736111111111111,
                      -1.3888888888888888,
                      0.3472222222222222,
                      -1.5625,
                      0.6944444444444445,
                      0.3472222222222222,
                      0.5208333333333334,
                      2.430555555555556,
                      3.125
                    ],
                    "by_seed_pp": [
                      0.2314814814814815,
                      0.8101851851851852
                    ],
                    "fixed_trial_seed": 235,
                    "harmed": 0,
                    "left": "Shield",
                    "lost_trial_seed": 208,
                    "mean_pp": 0.5208333333333335,
                    "person_seed_pp": [
                      [
                        0.0,
                        0.3472222222222222
                      ],
                      [
                        -0.3472222222222222,
                        -2.4305555555555554
                      ],
                      [
                        1.3888888888888888,
                        -0.6944444444444444
                      ],
                      [
                        -1.7361111111111112,
                        -1.3888888888888888
                      ],
                      [
                        -0.6944444444444444,
                        2.0833333333333335
                      ],
                      [
                        -0.6944444444444444,
                        1.3888888888888888
                      ],
                      [
                        -1.0416666666666667,
                        2.0833333333333335
                      ],
                      [
                        3.8194444444444446,
                        1.0416666666666667
                      ],
                      [
                        1.3888888888888888,
                        4.861111111111111
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.8680555555555556,
                      1.0416666666666665,
                      -0.8680555555555556,
                      -2.2569444444444446,
                      1.3888888888888888,
                      -3.2986111111111107,
                      -5.729166666666666,
                      -2.430555555555556,
                      -2.6041666666666665
                    ],
                    "by_seed_pp": [
                      -1.3503086419753088,
                      -1.7361111111111107
                    ],
                    "fixed_trial_seed": 197,
                    "harmed": 1,
                    "left": "Even",
                    "lost_trial_seed": 277,
                    "mean_pp": -1.5432098765432096,
                    "person_seed_pp": [
                      [
                        0.0,
                        1.7361111111111112
                      ],
                      [
                        3.125,
                        -1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        -1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        -3.8194444444444446
                      ],
                      [
                        1.7361111111111112,
                        1.0416666666666667
                      ],
                      [
                        -4.861111111111111,
                        -1.7361111111111112
                      ],
                      [
                        -6.25,
                        -5.208333333333333
                      ],
                      [
                        -4.513888888888889,
                        -0.3472222222222222
                      ],
                      [
                        0.0,
                        -5.208333333333333
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  }
                },
                "Flip": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.7361111111111112,
                      4.861111111111111,
                      -0.8680555555555556,
                      -5.034722222222222,
                      3.6458333333333335,
                      2.7777777777777777,
                      -10.069444444444445,
                      -1.2152777777777777,
                      0.0
                    ],
                    "by_seed_pp": [
                      -0.5015432098765432,
                      -0.4243827160493828
                    ],
                    "fixed_trial_seed": 326,
                    "harmed": 2,
                    "left": "Shield",
                    "lost_trial_seed": 350,
                    "mean_pp": -0.462962962962963,
                    "person_seed_pp": [
                      [
                        1.7361111111111112,
                        1.7361111111111112
                      ],
                      [
                        6.597222222222222,
                        3.125
                      ],
                      [
                        -1.0416666666666667,
                        -0.6944444444444444
                      ],
                      [
                        -2.4305555555555554,
                        -7.638888888888889
                      ],
                      [
                        3.4722222222222223,
                        3.8194444444444446
                      ],
                      [
                        3.125,
                        2.4305555555555554
                      ],
                      [
                        -16.666666666666668,
                        -3.4722222222222223
                      ],
                      [
                        -1.0416666666666667,
                        -1.3888888888888888
                      ],
                      [
                        1.7361111111111112,
                        -1.7361111111111112
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": false,
                    "severe": 1,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.6944444444444444,
                      -5.208333333333334,
                      0.3472222222222222,
                      1.2152777777777777,
                      -1.5625,
                      -5.729166666666666,
                      4.861111111111111,
                      1.215277777777778,
                      0.5208333333333333
                    ],
                    "by_seed_pp": [
                      -0.6172839506172839,
                      -0.5015432098765432
                    ],
                    "fixed_trial_seed": 285,
                    "harmed": 2,
                    "left": "Flip",
                    "lost_trial_seed": 314,
                    "mean_pp": -0.5594135802469137,
                    "person_seed_pp": [
                      [
                        -1.7361111111111112,
                        0.3472222222222222
                      ],
                      [
                        -3.8194444444444446,
                        -6.597222222222222
                      ],
                      [
                        1.7361111111111112,
                        -1.0416666666666667
                      ],
                      [
                        0.0,
                        2.4305555555555554
                      ],
                      [
                        -2.4305555555555554,
                        -0.6944444444444444
                      ],
                      [
                        -8.680555555555555,
                        -2.7777777777777777
                      ],
                      [
                        9.375,
                        0.3472222222222222
                      ],
                      [
                        0.3472222222222222,
                        2.0833333333333335
                      ],
                      [
                        -0.3472222222222222,
                        1.3888888888888888
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 5
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Even": {
                    "selected": {
                      "gradient_l2": 31.329747517903645,
                      "train_acc": 0.9227053140096619,
                      "train_loss": 1.6024328503343794,
                      "val_acc": 0.8668582375478926,
                      "val_ce_original": 0.47783365845680237
                    },
                    "selected_epoch_median": 87.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.09963183403015,
                        "train_acc": 0.5487439613526571,
                        "train_loss": 4.756181494394937,
                        "val_acc": 0.4138888888888889,
                        "val_ce_original": 1.34979031946924
                      },
                      "11-20": {
                        "gradient_l2": 22.50930118560791,
                        "train_acc": 0.7474637681159421,
                        "train_loss": 3.6513719932900535,
                        "val_acc": 0.6802681992337166,
                        "val_ce_original": 1.0298343926668165
                      },
                      "21-30": {
                        "gradient_l2": 26.14063146909078,
                        "train_acc": 0.8154347826086956,
                        "train_loss": 2.970789651075999,
                        "val_acc": 0.756992337164751,
                        "val_ce_original": 0.7393208063311046
                      },
                      "81-90": {
                        "gradient_l2": 33.218553596072724,
                        "train_acc": 0.9219082125603865,
                        "train_loss": 1.6181877923508485,
                        "val_acc": 0.8219348659003831,
                        "val_ce_original": 0.5052952581809627
                      },
                      "91-100": {
                        "gradient_l2": 31.01325712733799,
                        "train_acc": 0.9311111111111112,
                        "train_loss": 1.5000325964556802,
                        "val_acc": 0.8247126436781609,
                        "val_ce_original": 0.49359711627993325
                      }
                    }
                  },
                  "Flip": {
                    "selected": {
                      "gradient_l2": 26.249648094177246,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.0301683561669455,
                      "val_acc": 0.864942528735632,
                      "val_ce_original": 0.5105316730009185
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.358641362190246,
                        "train_acc": 0.5084782608695653,
                        "train_loss": 4.992518250478639,
                        "val_acc": 0.37528735632183907,
                        "val_ce_original": 1.3622751633326213
                      },
                      "11-20": {
                        "gradient_l2": 15.85183653301663,
                        "train_acc": 0.6990821256038646,
                        "train_loss": 4.0822396881050524,
                        "val_acc": 0.6513409961685824,
                        "val_ce_original": 1.1006470021274355
                      },
                      "21-30": {
                        "gradient_l2": 19.045985582139757,
                        "train_acc": 0.7658937198067632,
                        "train_loss": 3.4695240663157576,
                        "val_acc": 0.7439655172413793,
                        "val_ce_original": 0.8296497656239403
                      },
                      "81-90": {
                        "gradient_l2": 26.751701238420274,
                        "train_acc": 0.8813043478260868,
                        "train_loss": 2.0549831856456064,
                        "val_acc": 0.8189655172413793,
                        "val_ce_original": 0.535426842007372
                      },
                      "91-100": {
                        "gradient_l2": 27.10773072772556,
                        "train_acc": 0.8958212560386474,
                        "train_loss": 1.9389524055851832,
                        "val_acc": 0.8231800766283525,
                        "val_ce_original": 0.5186292042334874
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 28.799808343251545,
                      "train_acc": 0.911111111111111,
                      "train_loss": 1.8100595581862662,
                      "val_acc": 0.8745210727969348,
                      "val_ce_original": 0.45952577806181377
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.703693050808377,
                        "train_acc": 0.5506280193236717,
                        "train_loss": 4.820969931615724,
                        "val_acc": 0.4102490421455938,
                        "val_ce_original": 1.3534169885847305
                      },
                      "11-20": {
                        "gradient_l2": 20.15998233689202,
                        "train_acc": 0.7511352657004831,
                        "train_loss": 3.804405289557245,
                        "val_acc": 0.6921455938697316,
                        "val_ce_original": 1.0485090729263091
                      },
                      "21-30": {
                        "gradient_l2": 23.58747945361667,
                        "train_acc": 0.8164734299516909,
                        "train_loss": 3.179394904441304,
                        "val_acc": 0.7729885057471264,
                        "val_ce_original": 0.7594601588116752
                      },
                      "81-90": {
                        "gradient_l2": 30.111927435133193,
                        "train_acc": 0.9152898550724637,
                        "train_loss": 1.8776680600312021,
                        "val_acc": 0.8338122605363983,
                        "val_ce_original": 0.49079518044988313
                      },
                      "91-100": {
                        "gradient_l2": 28.729450792736472,
                        "train_acc": 0.9257004830917874,
                        "train_loss": 1.7608014490041466,
                        "val_acc": 0.8386973180076629,
                        "val_ce_original": 0.47631433995233646
                      }
                    }
                  },
                  "Shield": {
                    "selected": {
                      "gradient_l2": 39.86203829447428,
                      "train_acc": 0.9055555555555556,
                      "train_loss": 2.5163750648498535,
                      "val_acc": 0.8582375478927202,
                      "val_ce_original": 0.4636368006467819
                    },
                    "selected_epoch_median": 88.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.607720963160196,
                        "train_acc": 0.5459903381642512,
                        "train_loss": 5.011454174253675,
                        "val_acc": 0.4133141762452108,
                        "val_ce_original": 1.3500195344289143
                      },
                      "11-20": {
                        "gradient_l2": 22.594571171866523,
                        "train_acc": 0.7447101449275362,
                        "train_loss": 4.170227612389458,
                        "val_acc": 0.6791187739463602,
                        "val_ce_original": 1.0290436085727481
                      },
                      "21-30": {
                        "gradient_l2": 27.93729510307312,
                        "train_acc": 0.8059178743961353,
                        "train_loss": 3.6466189487112888,
                        "val_acc": 0.7622605363984675,
                        "val_ce_original": 0.7349112398094602
                      },
                      "81-90": {
                        "gradient_l2": 41.2201776822408,
                        "train_acc": 0.9060386473429952,
                        "train_loss": 2.494044891662068,
                        "val_acc": 0.8193486590038314,
                        "val_ce_original": 0.49684812906715614
                      },
                      "91-100": {
                        "gradient_l2": 39.04353706571791,
                        "train_acc": 0.9164251207729469,
                        "train_loss": 2.3894749980833794,
                        "val_acc": 0.8251915708812261,
                        "val_ce_original": 0.49542415431804127
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Even": {
                  "accuracy_pp": 74.26697530864197,
                  "kappa": 0.6568930041152263,
                  "macro_f1": 0.7417625724210146,
                  "nll": 0.6724662401515968,
                  "parameters": 7748,
                  "recall": [
                    0.76929012345679,
                    0.7584876543209876,
                    0.7307098765432098,
                    0.7121913580246912
                  ]
                },
                "Flip": {
                  "accuracy_pp": 75.25077160493828,
                  "kappa": 0.6700102880658436,
                  "macro_f1": 0.749341227885282,
                  "nll": 0.677537297141538,
                  "parameters": 7748,
                  "recall": [
                    0.8209876543209877,
                    0.7716049382716048,
                    0.7091049382716048,
                    0.7083333333333334
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 75.81018518518518,
                  "kappa": 0.6774691358024693,
                  "macro_f1": 0.7557598013656935,
                  "nll": 0.6348187408550622,
                  "parameters": 7748,
                  "recall": [
                    0.8070987654320989,
                    0.7739197530864198,
                    0.73070987654321,
                    0.7206790123456791
                  ]
                },
                "Shield": {
                  "accuracy_pp": 74.78780864197533,
                  "kappa": 0.6638374485596708,
                  "macro_f1": 0.7473987703080225,
                  "nll": 0.6749800394922086,
                  "parameters": 7748,
                  "recall": [
                    0.7762345679012346,
                    0.7746913580246914,
                    0.7106481481481483,
                    0.7299382716049383
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Even": 81.89814814814815,
                    "Flip": 80.76388888888889,
                    "PairCE": 81.94444444444444,
                    "Shield": 82.2337962962963
                  },
                  "by_person_pp": {
                    "Even": [
                      70.93750000000001,
                      73.33333333333334,
                      77.8125,
                      89.0625,
                      97.81249999999999,
                      83.75,
                      91.5625,
                      87.8125,
                      64.99999999999999
                    ],
                    "Flip": [
                      77.8125,
                      68.75,
                      76.875,
                      87.5,
                      96.25,
                      76.25,
                      86.875,
                      87.1875,
                      69.37500000000001
                    ],
                    "PairCE": [
                      74.6875,
                      71.24999999999999,
                      79.0625,
                      89.68750000000001,
                      97.1875,
                      79.6875,
                      88.12500000000001,
                      88.125,
                      69.68749999999999
                    ],
                    "Shield": [
                      75.0,
                      75.41666666666667,
                      79.6875,
                      88.43749999999999,
                      97.81249999999999,
                      81.25,
                      87.8125,
                      87.1875,
                      67.5
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Even": 80.17361111111111,
                    "Flip": 79.82638888888889,
                    "PairCE": 80.24305555555556,
                    "Shield": 80.17361111111111
                  },
                  "by_person_pp": {
                    "Even": [
                      68.125,
                      69.37500000000001,
                      85.9375,
                      82.18749999999999,
                      93.75,
                      81.875,
                      87.8125,
                      91.25,
                      61.25000000000001
                    ],
                    "Flip": [
                      70.625,
                      66.5625,
                      79.6875,
                      81.875,
                      94.68749999999999,
                      79.0625,
                      86.87499999999999,
                      95.3125,
                      63.74999999999999
                    ],
                    "PairCE": [
                      70.3125,
                      67.1875,
                      82.1875,
                      82.5,
                      94.6875,
                      79.06249999999999,
                      88.125,
                      92.5,
                      65.625
                    ],
                    "Shield": [
                      69.68749999999999,
                      69.6875,
                      83.43750000000001,
                      81.875,
                      95.0,
                      81.25,
                      88.125,
                      91.875,
                      60.62499999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -0.15625,
                  3.2142857142857144,
                  0.9375,
                  -0.9375,
                  0.46875,
                  1.875,
                  -0.15625,
                  -0.78125,
                  -3.59375
                ],
                "by_seed_pp": [
                  0.10912698412698418,
                  0.0843253968253968
                ],
                "fixed_trial_seed": 156,
                "harmed": 0,
                "left": "Shield",
                "lost_trial_seed": 153,
                "mean_pp": 0.0967261904761905,
                "person_seed_pp": [
                  [
                    -1.875,
                    1.5625
                  ],
                  [
                    2.857142857142857,
                    3.5714285714285716
                  ],
                  [
                    1.25,
                    0.625
                  ],
                  [
                    0.625,
                    -2.5
                  ],
                  [
                    0.625,
                    0.3125
                  ],
                  [
                    1.875,
                    1.875
                  ],
                  [
                    -0.625,
                    0.3125
                  ],
                  [
                    0.625,
                    -2.1875
                  ],
                  [
                    -4.375,
                    -2.8125
                  ]
                ],
                "right": "PairCE",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.8125,
                      1.0714285714285714,
                      -0.3125,
                      -0.46875,
                      0.625,
                      -1.5625,
                      -1.71875,
                      0.0,
                      0.9375
                    ],
                    "by_seed_pp": [
                      0.41170634920634913,
                      -0.10416666666666667
                    ],
                    "fixed_trial_seed": 127,
                    "harmed": 0,
                    "left": "Shield",
                    "lost_trial_seed": 119,
                    "mean_pp": 0.15376984126984125,
                    "person_seed_pp": [
                      [
                        3.75,
                        1.875
                      ],
                      [
                        2.142857142857143,
                        0.0
                      ],
                      [
                        -0.3125,
                        -0.3125
                      ],
                      [
                        0.0,
                        -0.9375
                      ],
                      [
                        0.3125,
                        0.9375
                      ],
                      [
                        -1.5625,
                        -1.5625
                      ],
                      [
                        -2.1875,
                        -1.25
                      ],
                      [
                        0.0,
                        0.0
                      ],
                      [
                        1.5625,
                        0.3125
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.96875,
                      2.142857142857143,
                      1.25,
                      -0.46875,
                      -0.15625,
                      3.4375,
                      1.5625,
                      -0.78125,
                      -4.53125
                    ],
                    "by_seed_pp": [
                      -0.30257936507936506,
                      0.18849206349206346
                    ],
                    "fixed_trial_seed": 171,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 176,
                    "mean_pp": -0.05704365079365085,
                    "person_seed_pp": [
                      [
                        -5.625,
                        -0.3125
                      ],
                      [
                        0.7142857142857143,
                        3.5714285714285716
                      ],
                      [
                        1.5625,
                        0.9375
                      ],
                      [
                        0.625,
                        -1.5625
                      ],
                      [
                        0.3125,
                        -0.625
                      ],
                      [
                        3.4375,
                        3.4375
                      ],
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        0.625,
                        -2.1875
                      ],
                      [
                        -5.9375,
                        -3.125
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "Flip": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.875,
                      4.642857142857143,
                      3.28125,
                      0.46875,
                      0.9375,
                      3.59375,
                      1.09375,
                      -1.71875,
                      -2.5
                    ],
                    "by_seed_pp": [
                      0.863095238095238,
                      0.8978174603174602
                    ],
                    "fixed_trial_seed": 270,
                    "harmed": 0,
                    "left": "Shield",
                    "lost_trial_seed": 223,
                    "mean_pp": 0.8804563492063492,
                    "person_seed_pp": [
                      [
                        -2.8125,
                        -0.9375
                      ],
                      [
                        4.642857142857143,
                        4.642857142857143
                      ],
                      [
                        2.8125,
                        3.75
                      ],
                      [
                        0.625,
                        0.3125
                      ],
                      [
                        0.625,
                        1.25
                      ],
                      [
                        2.8125,
                        4.375
                      ],
                      [
                        0.9375,
                        1.25
                      ],
                      [
                        -0.3125,
                        -3.125
                      ],
                      [
                        -1.5625,
                        -3.4375
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.71875,
                      -1.4285714285714286,
                      -2.34375,
                      -1.40625,
                      -0.46875,
                      -1.71875,
                      -1.25,
                      0.9375,
                      -1.09375
                    ],
                    "by_seed_pp": [
                      -0.753968253968254,
                      -0.8134920634920635
                    ],
                    "fixed_trial_seed": 189,
                    "harmed": 0,
                    "left": "Flip",
                    "lost_trial_seed": 233,
                    "mean_pp": -0.7837301587301587,
                    "person_seed_pp": [
                      [
                        0.9375,
                        2.5
                      ],
                      [
                        -1.7857142857142858,
                        -1.0714285714285714
                      ],
                      [
                        -1.5625,
                        -3.125
                      ],
                      [
                        0.0,
                        -2.8125
                      ],
                      [
                        0.0,
                        -0.9375
                      ],
                      [
                        -0.9375,
                        -2.5
                      ],
                      [
                        -1.5625,
                        -0.9375
                      ],
                      [
                        0.9375,
                        0.9375
                      ],
                      [
                        -2.8125,
                        0.625
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 2
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Even": {
                    "selected": {
                      "gradient_l2": 9.894232008192274,
                      "train_acc": 0.8440077861952863,
                      "train_loss": 1.6905255192959752,
                      "val_acc": 0.7998737373737375,
                      "val_ce_original": 0.49566630894939107
                    },
                    "selected_epoch_median": 46.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.577989586194356,
                        "train_acc": 0.7389456319143819,
                        "train_loss": 2.2516302470807674,
                        "val_acc": 0.6207614838864839,
                        "val_ce_original": 0.675852769282129
                      },
                      "11-20": {
                        "gradient_l2": 10.925200443797642,
                        "train_acc": 0.8082275132275133,
                        "train_loss": 1.9119372467199962,
                        "val_acc": 0.7358655002405003,
                        "val_ce_original": 0.5592895040081607
                      },
                      "21-30": {
                        "gradient_l2": 10.737328439288667,
                        "train_acc": 0.8261352362914862,
                        "train_loss": 1.787220386343974,
                        "val_acc": 0.7473484848484847,
                        "val_ce_original": 0.5355339486979777
                      },
                      "81-90": {
                        "gradient_l2": 9.511148232883878,
                        "train_acc": 0.8693962692400192,
                        "train_loss": 1.5233092697571826,
                        "val_acc": 0.7566750841750842,
                        "val_ce_original": 0.5437174924131897
                      },
                      "91-100": {
                        "gradient_l2": 9.559811223877801,
                        "train_acc": 0.8725108225108225,
                        "train_loss": 1.503005147697749,
                        "val_acc": 0.7536447811447812,
                        "val_ce_original": 0.546796334700452
                      }
                    }
                  },
                  "Flip": {
                    "selected": {
                      "gradient_l2": 9.844854593276978,
                      "train_acc": 0.8214075276575277,
                      "train_loss": 1.8514844371212855,
                      "val_acc": 0.7951148388648389,
                      "val_ce_original": 0.5131253397299184
                    },
                    "selected_epoch_median": 48.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.366886546876696,
                        "train_acc": 0.7173496873496873,
                        "train_loss": 2.4061302282633608,
                        "val_acc": 0.5933402477152477,
                        "val_ce_original": 0.6822408591707547
                      },
                      "11-20": {
                        "gradient_l2": 10.207572446929083,
                        "train_acc": 0.7874481421356421,
                        "train_loss": 2.0792498525866754,
                        "val_acc": 0.7304467291967293,
                        "val_ce_original": 0.5723045430249638
                      },
                      "21-30": {
                        "gradient_l2": 10.393963487943013,
                        "train_acc": 0.8068381734006734,
                        "train_loss": 1.9604832124268567,
                        "val_acc": 0.7390343915343917,
                        "val_ce_original": 0.5378981355991629
                      },
                      "81-90": {
                        "gradient_l2": 9.564047985606726,
                        "train_acc": 0.8464650222462722,
                        "train_loss": 1.7181106489234503,
                        "val_acc": 0.7454722823472824,
                        "val_ce_original": 0.535925497694148
                      },
                      "91-100": {
                        "gradient_l2": 9.330302172236975,
                        "train_acc": 0.8508915043290044,
                        "train_loss": 1.696538651574541,
                        "val_acc": 0.7442246873496874,
                        "val_ce_original": 0.5411608765522639
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 9.039547284444174,
                      "train_acc": 0.8459821428571428,
                      "train_loss": 1.7259242712347596,
                      "val_acc": 0.8071939634439634,
                      "val_ce_original": 0.49808500293228364
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.94533687432607,
                        "train_acc": 0.7388603294853295,
                        "train_loss": 2.321811585713316,
                        "val_acc": 0.613558201058201,
                        "val_ce_original": 0.6791618628634346
                      },
                      "11-20": {
                        "gradient_l2": 10.312567228741118,
                        "train_acc": 0.8079806998556999,
                        "train_loss": 1.992185118595759,
                        "val_acc": 0.7359066859066858,
                        "val_ce_original": 0.5636158110366927
                      },
                      "21-30": {
                        "gradient_l2": 10.277118160989549,
                        "train_acc": 0.8268048791486291,
                        "train_loss": 1.8721346902405773,
                        "val_acc": 0.751196188071188,
                        "val_ce_original": 0.5302466721998321
                      },
                      "81-90": {
                        "gradient_l2": 9.134140369627211,
                        "train_acc": 0.8641892887205387,
                        "train_loss": 1.6244902608019336,
                        "val_acc": 0.758606301106301,
                        "val_ce_original": 0.5301488599429527
                      },
                      "91-100": {
                        "gradient_l2": 9.15960332552592,
                        "train_acc": 0.8684849987974989,
                        "train_loss": 1.6020235817741466,
                        "val_acc": 0.7565328884078885,
                        "val_ce_original": 0.5348463067991865
                      }
                    }
                  },
                  "Shield": {
                    "selected": {
                      "gradient_l2": 12.002828200658163,
                      "train_acc": 0.8349845177970179,
                      "train_loss": 1.9510754421905239,
                      "val_acc": 0.7991522366522367,
                      "val_ce_original": 0.5191087209516101
                    },
                    "selected_epoch_median": 78.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.130837382210625,
                        "train_acc": 0.7358473124098124,
                        "train_loss": 2.4923209576253536,
                        "val_acc": 0.6177344877344878,
                        "val_ce_original": 0.6751288758383857
                      },
                      "11-20": {
                        "gradient_l2": 12.12785669432746,
                        "train_acc": 0.8018212632275133,
                        "train_loss": 2.201153749293751,
                        "val_acc": 0.7298677248677248,
                        "val_ce_original": 0.5618014614615175
                      },
                      "21-30": {
                        "gradient_l2": 12.231103303697374,
                        "train_acc": 0.8174281505531507,
                        "train_loss": 2.084045539586632,
                        "val_acc": 0.7432786195286196,
                        "val_ce_original": 0.5460517522775465
                      },
                      "81-90": {
                        "gradient_l2": 11.110963723394606,
                        "train_acc": 0.8582971831409332,
                        "train_loss": 1.8675663487778769,
                        "val_acc": 0.7557644901394902,
                        "val_ce_original": 0.5616965248352952
                      },
                      "91-100": {
                        "gradient_l2": 11.084927230411104,
                        "train_acc": 0.862276485088985,
                        "train_loss": 1.8443685994876757,
                        "val_acc": 0.7548313492063492,
                        "val_ce_original": 0.5640363471789493
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Even": {
                  "accuracy_pp": 81.00446428571428,
                  "kappa": 0.6200892857142857,
                  "macro_f1": 0.809276426472326,
                  "nll": 0.39852103475260553,
                  "parameters": 5506,
                  "recall": [
                    0.8148313492063491,
                    0.8052579365079363
                  ]
                },
                "Flip": {
                  "accuracy_pp": 80.27777777777777,
                  "kappa": 0.6055555555555556,
                  "macro_f1": 0.8020380566508241,
                  "nll": 0.4167866024868745,
                  "parameters": 5506,
                  "recall": [
                    0.80625,
                    0.7993055555555555
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 81.06150793650794,
                  "kappa": 0.6212301587301587,
                  "macro_f1": 0.8100195852543935,
                  "nll": 0.40677528745282077,
                  "parameters": 5506,
                  "recall": [
                    0.820734126984127,
                    0.8004960317460317
                  ]
                },
                "Shield": {
                  "accuracy_pp": 81.15823412698413,
                  "kappa": 0.6231646825396826,
                  "macro_f1": 0.810483469403044,
                  "nll": 0.4122339506214928,
                  "parameters": 5506,
                  "recall": [
                    0.816517857142857,
                    0.8066468253968255
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.46282517636684295,
          "fit_count": 144,
          "fit_seal_sha256": "a21add2bb2f3a75fbc51c06ea98ad20c3744c08179dd19ba848f111d73e38865",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "7486689a8684065becabfbdcaf890b8f3321e3d26fce2572b2a0e9a2b3cce089",
            "artifact_manifest_sha256": "fff3445bca4926f21fc633c157df8bd00b14e79a85f7229463ff09dd7a54b0da",
            "contract_sha256": "2b7d45c0af3488b269b5de96d20c9d4258dadd4a0935c28dc447e71fb68a89c4",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coshield_lab10-tx",
            "transfer_bytes": 66999600,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coshield-v1",
          "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Flip",
              "outer": 0,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Flip-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Even",
              "outer": 2,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 21,
              "seed": 0,
              "source_only_shadow_epoch": 22,
              "task_id": "fit-Even-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "Shield",
              "outer": 2,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 20,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Shield-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "PairCE",
              "outer": 4,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 90,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-PairCE-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Shield",
              "outer": 4,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 86,
              "seed": 0,
              "source_only_shadow_epoch": 87,
              "task_id": "fit-Shield-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Even",
              "outer": 6,
              "primary_acc_ties": 39,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 16,
              "seed": 0,
              "source_only_shadow_epoch": 30,
              "task_id": "fit-Even-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "Shield",
              "outer": 2,
              "primary_acc_ties": 10,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 48,
              "seed": 1,
              "source_only_shadow_epoch": 17,
              "task_id": "fit-Shield-BNCI2014004-seed1-outer2"
            },
            {
              "arm": "Flip",
              "outer": 3,
              "primary_acc_ties": 24,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Flip-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "PairCE",
              "outer": 3,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 77,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-PairCE-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Shield",
              "outer": 5,
              "primary_acc_ties": 18,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 79,
              "seed": 1,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-Shield-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "Flip",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 25,
              "seed": 1,
              "source_only_shadow_epoch": 44,
              "task_id": "fit-Flip-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_coshield_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-coshield-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-coshield-v1",
      "closing_run": {
        "analysis_receipt_sha256": "7486689a8684065becabfbdcaf890b8f3321e3d26fce2572b2a0e9a2b3cce089",
        "artifact_manifest_sha256": "fff3445bca4926f21fc633c157df8bd00b14e79a85f7229463ff09dd7a54b0da",
        "contract_sha256": "2b7d45c0af3488b269b5de96d20c9d4258dadd4a0935c28dc447e71fb68a89c4",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_coshield_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_coshield_lab10-tx",
        "transfer_bytes": 66999600,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "CO paired temporal filters after R151 within approved cumulative 24h. Four matched arms two seeds on exposed 001 and 004. Same protocol. Charge from 12:36+08 all waits included, close by 20:06+08 within 20:12+08. External review paused."
    },
    {
      "campaign_id": "mvcnet-colag-v5-20261230",
      "closed_at": "2026-12-30T06:29:28.095781+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "ae4913de48fb76ab7fa4a2476ac3de1d3491eda04f2885ea3b4f52a8f5326dd1",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "HalfTime": 75.15432098765433,
                    "LagPair": 75.46296296296296,
                    "PairCE": 75.81018518518519,
                    "TwoEven": 74.5949074074074
                  },
                  "by_person_pp": {
                    "HalfTime": [
                      82.29166666666666,
                      55.03472222222223,
                      90.27777777777779,
                      71.875,
                      72.74305555555556,
                      64.40972222222221,
                      76.04166666666667,
                      79.6875,
                      84.02777777777779
                    ],
                    "LagPair": [
                      82.8125,
                      54.34027777777777,
                      92.88194444444444,
                      71.18055555555556,
                      72.91666666666666,
                      67.01388888888889,
                      73.95833333333333,
                      80.55555555555556,
                      83.50694444444444
                    ],
                    "PairCE": [
                      80.38194444444444,
                      57.638888888888886,
                      92.88194444444444,
                      71.18055555555556,
                      71.00694444444444,
                      69.44444444444444,
                      75.69444444444444,
                      81.25,
                      82.8125
                    ],
                    "TwoEven": [
                      84.20138888888889,
                      50.520833333333336,
                      91.66666666666666,
                      67.36111111111111,
                      74.82638888888889,
                      67.53472222222221,
                      73.78472222222221,
                      80.38194444444444,
                      81.07638888888889
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  2.430555555555556,
                  -3.298611111111111,
                  0.0,
                  0.0,
                  1.9097222222222223,
                  -2.4305555555555554,
                  -1.7361111111111112,
                  -0.6944444444444445,
                  0.6944444444444444
                ],
                "by_seed_pp": [
                  -0.7330246913580248,
                  0.038580246913580335
                ],
                "fixed_trial_seed": 260,
                "harmed": 0,
                "left": "LagPair",
                "lost_trial_seed": 278,
                "mean_pp": -0.3472222222222222,
                "person_seed_pp": [
                  [
                    0.6944444444444444,
                    4.166666666666667
                  ],
                  [
                    -5.902777777777778,
                    -0.6944444444444444
                  ],
                  [
                    2.4305555555555554,
                    -2.4305555555555554
                  ],
                  [
                    -1.0416666666666667,
                    1.0416666666666667
                  ],
                  [
                    2.0833333333333335,
                    1.7361111111111112
                  ],
                  [
                    -6.597222222222222,
                    1.7361111111111112
                  ],
                  [
                    2.4305555555555554,
                    -5.902777777777778
                  ],
                  [
                    -2.0833333333333335,
                    0.6944444444444444
                  ],
                  [
                    1.3888888888888888,
                    0.0
                  ]
                ],
                "right": "PairCE",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "HalfTime": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.5208333333333333,
                      -0.6944444444444446,
                      2.6041666666666665,
                      -0.6944444444444444,
                      0.17361111111111105,
                      2.604166666666667,
                      -2.0833333333333335,
                      0.8680555555555556,
                      -0.5208333333333334
                    ],
                    "by_seed_pp": [
                      0.1543209876543209,
                      0.4629629629629628
                    ],
                    "fixed_trial_seed": 299,
                    "harmed": 0,
                    "left": "LagPair",
                    "lost_trial_seed": 283,
                    "mean_pp": 0.3086419753086419,
                    "person_seed_pp": [
                      [
                        -2.0833333333333335,
                        3.125
                      ],
                      [
                        -3.8194444444444446,
                        2.4305555555555554
                      ],
                      [
                        4.861111111111111,
                        0.3472222222222222
                      ],
                      [
                        -3.125,
                        1.7361111111111112
                      ],
                      [
                        1.3888888888888888,
                        -1.0416666666666667
                      ],
                      [
                        2.0833333333333335,
                        3.125
                      ],
                      [
                        0.3472222222222222,
                        -4.513888888888889
                      ],
                      [
                        1.7361111111111112,
                        0.0
                      ],
                      [
                        0.0,
                        -1.0416666666666667
                      ]
                    ],
                    "right": "HalfTime",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.9097222222222223,
                      -2.604166666666667,
                      -2.6041666666666665,
                      0.6944444444444445,
                      1.7361111111111112,
                      -5.034722222222222,
                      0.3472222222222223,
                      -1.5625,
                      1.2152777777777777
                    ],
                    "by_seed_pp": [
                      -0.8873456790123456,
                      -0.42438271604938266
                    ],
                    "fixed_trial_seed": 281,
                    "harmed": 1,
                    "left": "HalfTime",
                    "lost_trial_seed": 315,
                    "mean_pp": -0.6558641975308642,
                    "person_seed_pp": [
                      [
                        2.7777777777777777,
                        1.0416666666666667
                      ],
                      [
                        -2.0833333333333335,
                        -3.125
                      ],
                      [
                        -2.4305555555555554,
                        -2.7777777777777777
                      ],
                      [
                        2.0833333333333335,
                        -0.6944444444444444
                      ],
                      [
                        0.6944444444444444,
                        2.7777777777777777
                      ],
                      [
                        -8.680555555555555,
                        -1.3888888888888888
                      ],
                      [
                        2.0833333333333335,
                        -1.3888888888888888
                      ],
                      [
                        -3.8194444444444446,
                        0.6944444444444444
                      ],
                      [
                        1.3888888888888888,
                        1.0416666666666667
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  }
                },
                "TwoEven": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.388888888888889,
                      3.819444444444444,
                      1.2152777777777777,
                      3.8194444444444446,
                      -1.9097222222222219,
                      -0.5208333333333333,
                      0.17361111111111116,
                      0.1736111111111111,
                      2.430555555555556
                    ],
                    "by_seed_pp": [
                      0.27006172839506176,
                      1.4660493827160495
                    ],
                    "fixed_trial_seed": 360,
                    "harmed": 0,
                    "left": "LagPair",
                    "lost_trial_seed": 315,
                    "mean_pp": 0.8680555555555556,
                    "person_seed_pp": [
                      [
                        -4.513888888888889,
                        1.7361111111111112
                      ],
                      [
                        2.7777777777777777,
                        4.861111111111111
                      ],
                      [
                        2.4305555555555554,
                        0.0
                      ],
                      [
                        3.4722222222222223,
                        4.166666666666667
                      ],
                      [
                        -4.861111111111111,
                        1.0416666666666667
                      ],
                      [
                        -2.4305555555555554,
                        1.3888888888888888
                      ],
                      [
                        2.0833333333333335,
                        -1.7361111111111112
                      ],
                      [
                        -0.3472222222222222,
                        0.6944444444444444
                      ],
                      [
                        3.8194444444444446,
                        1.0416666666666667
                      ]
                    ],
                    "right": "TwoEven",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      3.819444444444444,
                      -7.118055555555555,
                      -1.2152777777777777,
                      -3.8194444444444446,
                      3.8194444444444446,
                      -1.9097222222222223,
                      -1.9097222222222223,
                      -0.8680555555555556,
                      -1.7361111111111112
                    ],
                    "by_seed_pp": [
                      -1.0030864197530864,
                      -1.4274691358024691
                    ],
                    "fixed_trial_seed": 311,
                    "harmed": 1,
                    "left": "TwoEven",
                    "lost_trial_seed": 374,
                    "mean_pp": -1.2152777777777777,
                    "person_seed_pp": [
                      [
                        5.208333333333333,
                        2.4305555555555554
                      ],
                      [
                        -8.680555555555555,
                        -5.555555555555555
                      ],
                      [
                        0.0,
                        -2.4305555555555554
                      ],
                      [
                        -4.513888888888889,
                        -3.125
                      ],
                      [
                        6.944444444444445,
                        0.6944444444444444
                      ],
                      [
                        -4.166666666666667,
                        0.3472222222222222
                      ],
                      [
                        0.3472222222222222,
                        -4.166666666666667
                      ],
                      [
                        -1.7361111111111112,
                        0.0
                      ],
                      [
                        -2.4305555555555554,
                        -1.0416666666666667
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 2
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "HalfTime": {
                    "selected": {
                      "gradient_l2": 22.164138952891033,
                      "train_acc": 0.9297101449275362,
                      "train_loss": 1.837599754333496,
                      "val_acc": 0.8726053639846743,
                      "val_ce_original": 0.46385886147618294
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.523502728674146,
                        "train_acc": 0.5435990338164252,
                        "train_loss": 4.849055521686872,
                        "val_acc": 0.46187739463601535,
                        "val_ce_original": 1.3254293461640676
                      },
                      "11-20": {
                        "gradient_l2": 15.218229039510094,
                        "train_acc": 0.7482608695652173,
                        "train_loss": 3.8736199259758,
                        "val_acc": 0.685919540229885,
                        "val_ce_original": 1.0265099830097622
                      },
                      "21-30": {
                        "gradient_l2": 17.88055115275913,
                        "train_acc": 0.816304347826087,
                        "train_loss": 3.242079126172596,
                        "val_acc": 0.76044061302682,
                        "val_ce_original": 0.7800539003478157
                      },
                      "81-90": {
                        "gradient_l2": 22.402911721335514,
                        "train_acc": 0.9205314009661836,
                        "train_loss": 1.8749595103992354,
                        "val_acc": 0.8296934865900383,
                        "val_ce_original": 0.48800391244391594
                      },
                      "91-100": {
                        "gradient_l2": 22.231905571619667,
                        "train_acc": 0.9293961352657004,
                        "train_loss": 1.7686330700914066,
                        "val_acc": 0.8340996168582374,
                        "val_ce_original": 0.46900866871906655
                      }
                    }
                  },
                  "LagPair": {
                    "selected": {
                      "gradient_l2": 26.805400954352486,
                      "train_acc": 0.9362318840579709,
                      "train_loss": 1.7480593216088083,
                      "val_acc": 0.8706896551724137,
                      "val_ce_original": 0.4676900092098448
                    },
                    "selected_epoch_median": 96.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.249790906906128,
                        "train_acc": 0.5521739130434783,
                        "train_loss": 4.8043746587302945,
                        "val_acc": 0.45756704980842916,
                        "val_ce_original": 1.330603340599272
                      },
                      "11-20": {
                        "gradient_l2": 19.33108341428969,
                        "train_acc": 0.7587681159420289,
                        "train_loss": 3.757103798786799,
                        "val_acc": 0.6950191570881228,
                        "val_ce_original": 1.010472008917067
                      },
                      "21-30": {
                        "gradient_l2": 22.520487223731145,
                        "train_acc": 0.8252173913043479,
                        "train_loss": 3.1233358641465503,
                        "val_acc": 0.7707854406130268,
                        "val_ce_original": 0.7525402377049129
                      },
                      "81-90": {
                        "gradient_l2": 26.8411708884769,
                        "train_acc": 0.9274396135265701,
                        "train_loss": 1.774592929912938,
                        "val_acc": 0.8283524904214559,
                        "val_ce_original": 0.488414960520135
                      },
                      "91-100": {
                        "gradient_l2": 25.792172712749903,
                        "train_acc": 0.9357487922705313,
                        "train_loss": 1.6581850190129546,
                        "val_acc": 0.8344827586206895,
                        "val_ce_original": 0.47014639021621807
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 28.799808343251545,
                      "train_acc": 0.911111111111111,
                      "train_loss": 1.8100595581862662,
                      "val_acc": 0.8745210727969348,
                      "val_ce_original": 0.45952577806181377
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.703693050808377,
                        "train_acc": 0.5506280193236717,
                        "train_loss": 4.820969931615724,
                        "val_acc": 0.4102490421455938,
                        "val_ce_original": 1.3534169885847305
                      },
                      "11-20": {
                        "gradient_l2": 20.15998233689202,
                        "train_acc": 0.7511352657004831,
                        "train_loss": 3.804405289557245,
                        "val_acc": 0.6921455938697316,
                        "val_ce_original": 1.0485090729263091
                      },
                      "21-30": {
                        "gradient_l2": 23.58747945361667,
                        "train_acc": 0.8164734299516909,
                        "train_loss": 3.179394904441304,
                        "val_acc": 0.7729885057471264,
                        "val_ce_original": 0.7594601588116752
                      },
                      "81-90": {
                        "gradient_l2": 30.111927435133193,
                        "train_acc": 0.9152898550724637,
                        "train_loss": 1.8776680600312021,
                        "val_acc": 0.8338122605363983,
                        "val_ce_original": 0.49079518044988313
                      },
                      "91-100": {
                        "gradient_l2": 28.729450792736472,
                        "train_acc": 0.9257004830917874,
                        "train_loss": 1.7608014490041466,
                        "val_acc": 0.8386973180076629,
                        "val_ce_original": 0.47631433995233646
                      }
                    }
                  },
                  "TwoEven": {
                    "selected": {
                      "gradient_l2": 18.38866874906752,
                      "train_acc": 0.9282608695652174,
                      "train_loss": 1.7840338663922415,
                      "val_acc": 0.8716475095785441,
                      "val_ce_original": 0.4896089711950885
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 13.533008919821846,
                        "train_acc": 0.5521739130434782,
                        "train_loss": 4.794580106271638,
                        "val_acc": 0.4512452107279693,
                        "val_ce_original": 1.3186424831549326
                      },
                      "11-20": {
                        "gradient_l2": 16.84284329414368,
                        "train_acc": 0.760096618357488,
                        "train_loss": 3.7183194604184897,
                        "val_acc": 0.6847701149425288,
                        "val_ce_original": 0.9883416059944365
                      },
                      "21-30": {
                        "gradient_l2": 17.947474744584824,
                        "train_acc": 0.8279951690821256,
                        "train_loss": 3.066768848564889,
                        "val_acc": 0.7675287356321839,
                        "val_ce_original": 0.7418722437487708
                      },
                      "81-90": {
                        "gradient_l2": 18.199178671836854,
                        "train_acc": 0.9317632850241545,
                        "train_loss": 1.7256022948357792,
                        "val_acc": 0.8227011494252873,
                        "val_ce_original": 0.5141133926808834
                      },
                      "91-100": {
                        "gradient_l2": 18.006535138024223,
                        "train_acc": 0.9381642512077294,
                        "train_loss": 1.625870931479666,
                        "val_acc": 0.8290229885057472,
                        "val_ce_original": 0.49685143633849094
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -19.82447083118224,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "HalfTime": {
                  "accuracy_pp": 75.15432098765433,
                  "kappa": 0.6687242798353908,
                  "macro_f1": 0.7494893131890197,
                  "nll": 0.6522089876976342,
                  "parameters": 9284,
                  "recall": [
                    0.7862654320987656,
                    0.7901234567901236,
                    0.7191358024691358,
                    0.7106481481481481
                  ]
                },
                "LagPair": {
                  "accuracy_pp": 75.46296296296296,
                  "kappa": 0.6728395061728396,
                  "macro_f1": 0.7525251225937143,
                  "nll": 0.653046930018833,
                  "parameters": 9284,
                  "recall": [
                    0.8117283950617282,
                    0.7677469135802469,
                    0.7245370370370371,
                    0.7145061728395062
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 75.81018518518518,
                  "kappa": 0.6774691358024693,
                  "macro_f1": 0.7557598013656935,
                  "nll": 0.6348187408550622,
                  "parameters": 7748,
                  "recall": [
                    0.8070987654320989,
                    0.7739197530864198,
                    0.73070987654321,
                    0.7206790123456791
                  ]
                },
                "TwoEven": {
                  "accuracy_pp": 74.5949074074074,
                  "kappa": 0.6612654320987654,
                  "macro_f1": 0.7438482735563748,
                  "nll": 0.6751445242436626,
                  "parameters": 9284,
                  "recall": [
                    0.7816358024691358,
                    0.7592592592592592,
                    0.7299382716049382,
                    0.7129629629629631
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "HalfTime": 82.91666666666667,
                    "LagPair": 83.10185185185185,
                    "PairCE": 81.94444444444444,
                    "TwoEven": 81.875
                  },
                  "by_person_pp": {
                    "HalfTime": [
                      75.0,
                      75.0,
                      80.3125,
                      88.75,
                      97.1875,
                      78.4375,
                      88.75,
                      88.75,
                      74.0625
                    ],
                    "LagPair": [
                      77.49999999999999,
                      72.91666666666666,
                      79.06249999999999,
                      89.68750000000001,
                      97.81249999999999,
                      79.6875,
                      89.68750000000001,
                      88.125,
                      73.4375
                    ],
                    "PairCE": [
                      74.6875,
                      71.24999999999999,
                      79.0625,
                      89.68750000000001,
                      97.1875,
                      79.6875,
                      88.12500000000001,
                      88.125,
                      69.68749999999999
                    ],
                    "TwoEven": [
                      75.0,
                      72.50000000000001,
                      78.75,
                      89.0625,
                      96.875,
                      77.1875,
                      89.0625,
                      86.875,
                      71.5625
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "HalfTime": 80.79861111111111,
                    "LagPair": 79.86111111111111,
                    "PairCE": 80.24305555555556,
                    "TwoEven": 78.85416666666667
                  },
                  "by_person_pp": {
                    "HalfTime": [
                      66.5625,
                      70.9375,
                      84.0625,
                      84.0625,
                      94.68749999999999,
                      81.875,
                      88.125,
                      91.875,
                      65.0
                    ],
                    "LagPair": [
                      68.125,
                      67.5,
                      81.87500000000001,
                      81.87500000000001,
                      95.3125,
                      80.0,
                      87.5,
                      92.1875,
                      64.375
                    ],
                    "PairCE": [
                      70.3125,
                      67.1875,
                      82.1875,
                      82.5,
                      94.6875,
                      79.06249999999999,
                      88.125,
                      92.5,
                      65.625
                    ],
                    "TwoEven": [
                      66.25,
                      66.875,
                      80.3125,
                      81.25,
                      94.37500000000001,
                      78.75,
                      87.8125,
                      92.1875,
                      61.87499999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  0.3125,
                  0.8928571428571429,
                  -0.15625,
                  -0.3125,
                  0.625,
                  0.46875,
                  0.46875,
                  -0.15625,
                  1.25
                ],
                "by_seed_pp": [
                  -0.20833333333333334,
                  0.9623015873015872
                ],
                "fixed_trial_seed": 230,
                "harmed": 0,
                "left": "LagPair",
                "lost_trial_seed": 209,
                "mean_pp": 0.376984126984127,
                "person_seed_pp": [
                  [
                    -0.9375,
                    1.5625
                  ],
                  [
                    0.0,
                    1.7857142857142858
                  ],
                  [
                    0.3125,
                    -0.625
                  ],
                  [
                    0.3125,
                    -0.9375
                  ],
                  [
                    1.25,
                    0.0
                  ],
                  [
                    -0.9375,
                    1.875
                  ],
                  [
                    0.0,
                    0.9375
                  ],
                  [
                    -0.3125,
                    0.0
                  ],
                  [
                    -1.5625,
                    4.0625
                  ]
                ],
                "right": "PairCE",
                "risk_pass": true,
                "severe": 0,
                "wins": 6
              },
              "controls": {
                "HalfTime": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.03125,
                      -2.857142857142857,
                      -1.71875,
                      -0.625,
                      0.625,
                      -0.3125,
                      0.15625,
                      -0.15625,
                      -0.625
                    ],
                    "by_seed_pp": [
                      -0.4861111111111111,
                      -0.28769841269841273
                    ],
                    "fixed_trial_seed": 209,
                    "harmed": 0,
                    "left": "LagPair",
                    "lost_trial_seed": 229,
                    "mean_pp": -0.3869047619047619,
                    "person_seed_pp": [
                      [
                        3.125,
                        0.9375
                      ],
                      [
                        -5.0,
                        -0.7142857142857143
                      ],
                      [
                        0.0,
                        -3.4375
                      ],
                      [
                        -2.1875,
                        0.9375
                      ],
                      [
                        0.9375,
                        0.3125
                      ],
                      [
                        -1.25,
                        0.625
                      ],
                      [
                        0.3125,
                        0.0
                      ],
                      [
                        0.0,
                        -0.3125
                      ],
                      [
                        -0.3125,
                        -0.9375
                      ]
                    ],
                    "right": "HalfTime",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.71875,
                      3.75,
                      1.5625,
                      0.3125,
                      0.0,
                      0.78125,
                      0.3125,
                      0.0,
                      1.875
                    ],
                    "by_seed_pp": [
                      0.2777777777777778,
                      1.25
                    ],
                    "fixed_trial_seed": 253,
                    "harmed": 0,
                    "left": "HalfTime",
                    "lost_trial_seed": 212,
                    "mean_pp": 0.7638888888888888,
                    "person_seed_pp": [
                      [
                        -4.0625,
                        0.625
                      ],
                      [
                        5.0,
                        2.5
                      ],
                      [
                        0.3125,
                        2.8125
                      ],
                      [
                        2.5,
                        -1.875
                      ],
                      [
                        0.3125,
                        -0.3125
                      ],
                      [
                        0.3125,
                        1.25
                      ],
                      [
                        -0.3125,
                        0.9375
                      ],
                      [
                        -0.3125,
                        0.3125
                      ],
                      [
                        -1.25,
                        5.0
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  }
                },
                "TwoEven": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.1875,
                      0.5357142857142857,
                      0.9375,
                      0.625,
                      0.9375,
                      1.875,
                      0.15625,
                      0.625,
                      2.1875
                    ],
                    "by_seed_pp": [
                      1.1160714285714286,
                      1.121031746031746
                    ],
                    "fixed_trial_seed": 279,
                    "harmed": 0,
                    "left": "LagPair",
                    "lost_trial_seed": 215,
                    "mean_pp": 1.1185515873015872,
                    "person_seed_pp": [
                      [
                        2.5,
                        1.875
                      ],
                      [
                        0.35714285714285715,
                        0.7142857142857143
                      ],
                      [
                        3.125,
                        -1.25
                      ],
                      [
                        0.625,
                        0.625
                      ],
                      [
                        1.5625,
                        0.3125
                      ],
                      [
                        1.5625,
                        2.1875
                      ],
                      [
                        0.0,
                        0.3125
                      ],
                      [
                        0.625,
                        0.625
                      ],
                      [
                        -0.3125,
                        4.6875
                      ]
                    ],
                    "right": "TwoEven",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.875,
                      0.3571428571428571,
                      -1.09375,
                      -0.9375,
                      -0.3125,
                      -1.40625,
                      0.3125,
                      -0.78125,
                      -0.9375
                    ],
                    "by_seed_pp": [
                      -1.3244047619047619,
                      -0.15873015873015872
                    ],
                    "fixed_trial_seed": 216,
                    "harmed": 0,
                    "left": "TwoEven",
                    "lost_trial_seed": 259,
                    "mean_pp": -0.7415674603174602,
                    "person_seed_pp": [
                      [
                        -3.4375,
                        -0.3125
                      ],
                      [
                        -0.35714285714285715,
                        1.0714285714285714
                      ],
                      [
                        -2.8125,
                        0.625
                      ],
                      [
                        -0.3125,
                        -1.5625
                      ],
                      [
                        -0.3125,
                        -0.3125
                      ],
                      [
                        -2.5,
                        -0.3125
                      ],
                      [
                        0.0,
                        0.625
                      ],
                      [
                        -0.9375,
                        -0.625
                      ],
                      [
                        -1.25,
                        -0.625
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 2
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "HalfTime": {
                    "selected": {
                      "gradient_l2": 8.21081100569831,
                      "train_acc": 0.8548806517556518,
                      "train_loss": 1.6934595992167791,
                      "val_acc": 0.8006403318903319,
                      "val_ce_original": 0.5222278535366058
                    },
                    "selected_epoch_median": 71.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.263163619571262,
                        "train_acc": 0.7265776815776817,
                        "train_loss": 2.3762993977687974,
                        "val_acc": 0.6448839586339585,
                        "val_ce_original": 0.6628921601507399
                      },
                      "11-20": {
                        "gradient_l2": 8.224316599633958,
                        "train_acc": 0.7991223244348244,
                        "train_loss": 2.051086787382762,
                        "val_acc": 0.7256463443963443,
                        "val_ce_original": 0.5638295410407914
                      },
                      "21-30": {
                        "gradient_l2": 8.222591196166142,
                        "train_acc": 0.8214687800625301,
                        "train_loss": 1.910329571984432,
                        "val_acc": 0.7441173641173641,
                        "val_ce_original": 0.5310773313459424
                      },
                      "81-90": {
                        "gradient_l2": 7.567549416753981,
                        "train_acc": 0.8721646524771525,
                        "train_loss": 1.5940116516859442,
                        "val_acc": 0.7572847522847523,
                        "val_ce_original": 0.5308183227148321
                      },
                      "91-100": {
                        "gradient_l2": 7.773124739858839,
                        "train_acc": 0.8771037006974507,
                        "train_loss": 1.5688192723857033,
                        "val_acc": 0.7579292929292929,
                        "val_ce_original": 0.5348742501189312
                      }
                    }
                  },
                  "LagPair": {
                    "selected": {
                      "gradient_l2": 9.545354101392958,
                      "train_acc": 0.8538525132275132,
                      "train_loss": 1.6885667981924835,
                      "val_acc": 0.8066378066378066,
                      "val_ce_original": 0.5205914705163903
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.662871286604139,
                        "train_acc": 0.7324532527657527,
                        "train_loss": 2.346302610768212,
                        "val_acc": 0.6450601250601249,
                        "val_ce_original": 0.6632870800793171
                      },
                      "11-20": {
                        "gradient_l2": 8.987339353561403,
                        "train_acc": 0.8058711369648869,
                        "train_loss": 2.0080729401994635,
                        "val_acc": 0.7295517676767677,
                        "val_ce_original": 0.5623807979954614
                      },
                      "21-30": {
                        "gradient_l2": 9.063219941986931,
                        "train_acc": 0.8273393909331408,
                        "train_loss": 1.8607498629225623,
                        "val_acc": 0.7470328282828282,
                        "val_ce_original": 0.5341491920666563
                      },
                      "81-90": {
                        "gradient_l2": 7.98421220779419,
                        "train_acc": 0.8768083363395864,
                        "train_loss": 1.5339887977198319,
                        "val_acc": 0.754148027898028,
                        "val_ce_original": 0.5420595014674796
                      },
                      "91-100": {
                        "gradient_l2": 8.093363597657945,
                        "train_acc": 0.8836127645502645,
                        "train_loss": 1.5078094207412667,
                        "val_acc": 0.7554659692159693,
                        "val_ce_original": 0.5415334575292137
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 9.039547284444174,
                      "train_acc": 0.8459821428571428,
                      "train_loss": 1.7259242712347596,
                      "val_acc": 0.8071939634439634,
                      "val_ce_original": 0.49808500293228364
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.94533687432607,
                        "train_acc": 0.7388603294853295,
                        "train_loss": 2.321811585713316,
                        "val_acc": 0.613558201058201,
                        "val_ce_original": 0.6791618628634346
                      },
                      "11-20": {
                        "gradient_l2": 10.312567228741118,
                        "train_acc": 0.8079806998556999,
                        "train_loss": 1.992185118595759,
                        "val_acc": 0.7359066859066858,
                        "val_ce_original": 0.5636158110366927
                      },
                      "21-30": {
                        "gradient_l2": 10.277118160989549,
                        "train_acc": 0.8268048791486291,
                        "train_loss": 1.8721346902405773,
                        "val_acc": 0.751196188071188,
                        "val_ce_original": 0.5302466721998321
                      },
                      "81-90": {
                        "gradient_l2": 9.134140369627211,
                        "train_acc": 0.8641892887205387,
                        "train_loss": 1.6244902608019336,
                        "val_acc": 0.758606301106301,
                        "val_ce_original": 0.5301488599429527
                      },
                      "91-100": {
                        "gradient_l2": 9.15960332552592,
                        "train_acc": 0.8684849987974989,
                        "train_loss": 1.6020235817741466,
                        "val_acc": 0.7565328884078885,
                        "val_ce_original": 0.5348463067991865
                      }
                    }
                  },
                  "TwoEven": {
                    "selected": {
                      "gradient_l2": 7.7358179622226295,
                      "train_acc": 0.8392503908128908,
                      "train_loss": 1.7593414651023016,
                      "val_acc": 0.7937920875420875,
                      "val_ce_original": 0.5245039997001489
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.65953907966614,
                        "train_acc": 0.7221363185425685,
                        "train_loss": 2.378352646584864,
                        "val_acc": 0.6497342472342472,
                        "val_ce_original": 0.657560257282522
                      },
                      "11-20": {
                        "gradient_l2": 8.051881318622165,
                        "train_acc": 0.7921726942039442,
                        "train_loss": 2.06604516810841,
                        "val_acc": 0.7234048821548821,
                        "val_ce_original": 0.5664829867581527
                      },
                      "21-30": {
                        "gradient_l2": 8.124802403979832,
                        "train_acc": 0.8124406265031264,
                        "train_loss": 1.9392214361605822,
                        "val_acc": 0.7350919913419912,
                        "val_ce_original": 0.5415679498265187
                      },
                      "81-90": {
                        "gradient_l2": 7.5826926734712385,
                        "train_acc": 0.8624537788600288,
                        "train_loss": 1.6531398986224777,
                        "val_acc": 0.7434514790764791,
                        "val_ce_original": 0.5459605447947977
                      },
                      "91-100": {
                        "gradient_l2": 7.7597424321704445,
                        "train_acc": 0.8647651364838865,
                        "train_loss": 1.638744520550525,
                        "val_acc": 0.7456664862914862,
                        "val_ce_original": 0.5495412601364983
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -5.811841627315656,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "HalfTime": {
                  "accuracy_pp": 81.82539682539682,
                  "kappa": 0.6365079365079366,
                  "macro_f1": 0.8174936706881883,
                  "nll": 0.39057551013883907,
                  "parameters": 5826,
                  "recall": [
                    0.8107142857142858,
                    0.825793650793651
                  ]
                },
                "LagPair": {
                  "accuracy_pp": 81.43849206349206,
                  "kappa": 0.6287698412698413,
                  "macro_f1": 0.813877700758094,
                  "nll": 0.40844047819051843,
                  "parameters": 5826,
                  "recall": [
                    0.8169146825396825,
                    0.8118551587301588
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 81.06150793650794,
                  "kappa": 0.6212301587301587,
                  "macro_f1": 0.8100195852543935,
                  "nll": 0.40677528745282077,
                  "parameters": 5506,
                  "recall": [
                    0.820734126984127,
                    0.8004960317460317
                  ]
                },
                "TwoEven": {
                  "accuracy_pp": 80.31994047619047,
                  "kappa": 0.6063988095238094,
                  "macro_f1": 0.8016582419225355,
                  "nll": 0.4233892280699387,
                  "parameters": 5826,
                  "recall": [
                    0.8007936507936507,
                    0.8056051587301589
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": 0.014880952380952384,
          "fit_count": 144,
          "fit_seal_sha256": "3592fc61ed3621f1ad03d1c7634517cbd588efb5f1dbbd11f26d55bf8ec99a77",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "b2ee8656028724a4d4660f201fd2636b2a0acfdea262132bf3acada021e31342",
            "artifact_manifest_sha256": "b6ca90fd416c68c12f38b58ac2c38ae0ee6305e2420eca6fca46b7c7eafcfc75",
            "contract_sha256": "ae4913de48fb76ab7fa4a2476ac3de1d3491eda04f2885ea3b4f52a8f5326dd1",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_colag_lab10-tx",
            "transfer_bytes": 81284467,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-colag-v1",
          "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "LagPair",
              "outer": 0,
              "primary_acc_ties": 23,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 99,
              "seed": 0,
              "source_only_shadow_epoch": 93,
              "task_id": "fit-LagPair-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "LagPair",
              "outer": 1,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 48,
              "seed": 0,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-LagPair-BNCI2014004-seed0-outer1"
            },
            {
              "arm": "PairCE",
              "outer": 4,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 90,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-PairCE-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "HalfTime",
              "outer": 4,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 76,
              "seed": 0,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-HalfTime-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "LagPair",
              "outer": 6,
              "primary_acc_ties": 22,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 81,
              "seed": 0,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-LagPair-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "TwoEven",
              "outer": 1,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 38,
              "seed": 1,
              "source_only_shadow_epoch": 59,
              "task_id": "fit-TwoEven-BNCI2014004-seed1-outer1"
            },
            {
              "arm": "LagPair",
              "outer": 3,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 29,
              "seed": 1,
              "source_only_shadow_epoch": 39,
              "task_id": "fit-LagPair-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "PairCE",
              "outer": 3,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 77,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-PairCE-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "HalfTime",
              "outer": 4,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 68,
              "seed": 1,
              "source_only_shadow_epoch": 84,
              "task_id": "fit-HalfTime-BNCI2014004-seed1-outer4"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_colag_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-colag-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-colag-v1",
      "closing_run": {
        "analysis_receipt_sha256": "b2ee8656028724a4d4660f201fd2636b2a0acfdea262132bf3acada021e31342",
        "artifact_manifest_sha256": "b6ca90fd416c68c12f38b58ac2c38ae0ee6305e2420eca6fca46b7c7eafcfc75",
        "contract_sha256": "ae4913de48fb76ab7fa4a2476ac3de1d3491eda04f2885ea3b4f52a8f5326dd1",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_colag_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_colag_lab10-tx",
        "transfer_bytes": 81284467,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "CO readout support and cell width after R152 within approved cumulative 24h. Four matched arms two seeds on exposed 001 and 004. Same protocol. Charge from 14:14+08 all waits included, close by 19:59+08 within 20:12+08. External review paused."
    },
    {
      "campaign_id": "mvcnet-coextent-v5-20261230",
      "closed_at": "2026-12-30T08:17:35.836627+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "c7136dd103b8f3bf1e24295666ccb9eb634ccd85eed4893ebaff67b79732a2f2",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "FullFine": 67.66975308641975,
                    "FullWide": 67.28395061728395,
                    "TaskFine": 73.53395061728395,
                    "TaskWide": 71.08410493827161
                  },
                  "by_person_pp": {
                    "FullFine": [
                      76.21527777777779,
                      43.576388888888886,
                      88.19444444444444,
                      59.72222222222222,
                      65.625,
                      57.46527777777778,
                      63.71527777777778,
                      75.34722222222221,
                      79.16666666666666
                    ],
                    "FullWide": [
                      78.47222222222221,
                      48.263888888888886,
                      88.88888888888889,
                      52.43055555555556,
                      63.888888888888886,
                      56.770833333333336,
                      60.59027777777777,
                      78.29861111111111,
                      77.95138888888889
                    ],
                    "TaskFine": [
                      82.46527777777779,
                      51.04166666666667,
                      92.1875,
                      68.75,
                      66.84027777777777,
                      65.45138888888889,
                      72.22222222222221,
                      78.64583333333334,
                      84.20138888888889
                    ],
                    "TaskWide": [
                      82.11805555555556,
                      44.96527777777778,
                      90.79861111111111,
                      61.45833333333333,
                      66.49305555555556,
                      60.763888888888886,
                      72.56944444444444,
                      78.64583333333334,
                      81.94444444444444
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  6.25,
                  7.465277777777778,
                  3.993055555555556,
                  9.027777777777779,
                  1.2152777777777777,
                  7.986111111111111,
                  8.506944444444445,
                  3.2986111111111107,
                  5.034722222222222
                ],
                "by_seed_pp": [
                  7.75462962962963,
                  3.973765432098765
                ],
                "fixed_trial_seed": 654,
                "harmed": 0,
                "left": "TaskFine",
                "lost_trial_seed": 350,
                "mean_pp": 5.864197530864198,
                "person_seed_pp": [
                  [
                    9.722222222222221,
                    2.7777777777777777
                  ],
                  [
                    8.680555555555555,
                    6.25
                  ],
                  [
                    4.166666666666667,
                    3.8194444444444446
                  ],
                  [
                    7.986111111111111,
                    10.069444444444445
                  ],
                  [
                    2.4305555555555554,
                    0.0
                  ],
                  [
                    6.25,
                    9.722222222222221
                  ],
                  [
                    18.055555555555557,
                    -1.0416666666666667
                  ],
                  [
                    5.208333333333333,
                    1.3888888888888888
                  ],
                  [
                    7.291666666666667,
                    2.7777777777777777
                  ]
                ],
                "right": "FullFine",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "FullWide": {
                  "candidate_control": {
                    "by_person_pp": [
                      3.993055555555556,
                      2.7777777777777777,
                      3.298611111111111,
                      16.319444444444443,
                      2.951388888888889,
                      8.680555555555555,
                      11.631944444444445,
                      0.3472222222222222,
                      6.25
                    ],
                    "by_seed_pp": [
                      7.137345679012346,
                      5.362654320987654
                    ],
                    "fixed_trial_seed": 658,
                    "harmed": 0,
                    "left": "TaskFine",
                    "lost_trial_seed": 334,
                    "mean_pp": 6.25,
                    "person_seed_pp": [
                      [
                        3.8194444444444446,
                        4.166666666666667
                      ],
                      [
                        -1.0416666666666667,
                        6.597222222222222
                      ],
                      [
                        3.4722222222222223,
                        3.125
                      ],
                      [
                        15.625,
                        17.01388888888889
                      ],
                      [
                        5.555555555555555,
                        0.3472222222222222
                      ],
                      [
                        10.416666666666666,
                        6.944444444444445
                      ],
                      [
                        15.625,
                        7.638888888888889
                      ],
                      [
                        1.3888888888888888,
                        -0.6944444444444444
                      ],
                      [
                        9.375,
                        3.125
                      ]
                    ],
                    "right": "FullWide",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.2569444444444446,
                      4.6875,
                      0.6944444444444444,
                      -7.291666666666667,
                      -1.7361111111111112,
                      -0.6944444444444446,
                      -3.125,
                      2.9513888888888893,
                      -1.215277777777778
                    ],
                    "by_seed_pp": [
                      0.6172839506172837,
                      -1.3888888888888886
                    ],
                    "fixed_trial_seed": 444,
                    "harmed": 1,
                    "left": "FullWide",
                    "lost_trial_seed": 464,
                    "mean_pp": -0.38580246913580246,
                    "person_seed_pp": [
                      [
                        5.902777777777778,
                        -1.3888888888888888
                      ],
                      [
                        9.722222222222221,
                        -0.3472222222222222
                      ],
                      [
                        0.6944444444444444,
                        0.6944444444444444
                      ],
                      [
                        -7.638888888888889,
                        -6.944444444444445
                      ],
                      [
                        -3.125,
                        -0.3472222222222222
                      ],
                      [
                        -4.166666666666667,
                        2.7777777777777777
                      ],
                      [
                        2.4305555555555554,
                        -8.680555555555555
                      ],
                      [
                        3.8194444444444446,
                        2.0833333333333335
                      ],
                      [
                        -2.0833333333333335,
                        -0.3472222222222222
                      ]
                    ],
                    "right": "FullFine",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "TaskWide": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.3472222222222221,
                      6.076388888888889,
                      1.3888888888888888,
                      7.291666666666666,
                      0.3472222222222223,
                      4.6875,
                      -0.3472222222222223,
                      0.0,
                      2.2569444444444446
                    ],
                    "by_seed_pp": [
                      3.8194444444444446,
                      1.0802469135802468
                    ],
                    "fixed_trial_seed": 454,
                    "harmed": 0,
                    "left": "TaskFine",
                    "lost_trial_seed": 327,
                    "mean_pp": 2.449845679012346,
                    "person_seed_pp": [
                      [
                        2.4305555555555554,
                        -1.7361111111111112
                      ],
                      [
                        4.513888888888889,
                        7.638888888888889
                      ],
                      [
                        1.7361111111111112,
                        1.0416666666666667
                      ],
                      [
                        11.11111111111111,
                        3.4722222222222223
                      ],
                      [
                        3.4722222222222223,
                        -2.7777777777777777
                      ],
                      [
                        6.25,
                        3.125
                      ],
                      [
                        2.7777777777777777,
                        -3.4722222222222223
                      ],
                      [
                        0.3472222222222222,
                        -0.3472222222222222
                      ],
                      [
                        1.7361111111111112,
                        2.7777777777777777
                      ]
                    ],
                    "right": "TaskWide",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      5.902777777777779,
                      1.388888888888889,
                      2.6041666666666665,
                      1.7361111111111112,
                      0.8680555555555555,
                      3.298611111111111,
                      8.854166666666668,
                      3.2986111111111107,
                      2.7777777777777777
                    ],
                    "by_seed_pp": [
                      3.935185185185185,
                      2.8935185185185186
                    ],
                    "fixed_trial_seed": 622,
                    "harmed": 0,
                    "left": "TaskWide",
                    "lost_trial_seed": 445,
                    "mean_pp": 3.4143518518518525,
                    "person_seed_pp": [
                      [
                        7.291666666666667,
                        4.513888888888889
                      ],
                      [
                        4.166666666666667,
                        -1.3888888888888888
                      ],
                      [
                        2.4305555555555554,
                        2.7777777777777777
                      ],
                      [
                        -3.125,
                        6.597222222222222
                      ],
                      [
                        -1.0416666666666667,
                        2.7777777777777777
                      ],
                      [
                        0.0,
                        6.597222222222222
                      ],
                      [
                        15.277777777777779,
                        2.4305555555555554
                      ],
                      [
                        4.861111111111111,
                        1.7361111111111112
                      ],
                      [
                        5.555555555555555,
                        0.0
                      ]
                    ],
                    "right": "FullFine",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "FullFine": {
                    "selected": {
                      "gradient_l2": 26.4375565316942,
                      "train_acc": 0.9321256038647342,
                      "train_loss": 1.6999177551931806,
                      "val_acc": 0.7921455938697318,
                      "val_ce_original": 0.6646041199564934
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 13.017063392533197,
                        "train_acc": 0.5041787439613526,
                        "train_loss": 4.977381202909681,
                        "val_acc": 0.3478927203065134,
                        "val_ce_original": 1.3677801920308008
                      },
                      "11-20": {
                        "gradient_l2": 16.185791148079765,
                        "train_acc": 0.7268840579710144,
                        "train_loss": 3.925354647636414,
                        "val_acc": 0.5503831417624521,
                        "val_ce_original": 1.1513427456219991
                      },
                      "21-30": {
                        "gradient_l2": 19.630807362662424,
                        "train_acc": 0.8087681159420289,
                        "train_loss": 3.2141350540849896,
                        "val_acc": 0.6563218390804598,
                        "val_ce_original": 0.927832644018862
                      },
                      "81-90": {
                        "gradient_l2": 25.76853258344862,
                        "train_acc": 0.9253623188405798,
                        "train_loss": 1.7086610716250208,
                        "val_acc": 0.7359195402298849,
                        "val_ce_original": 0.6922838842703237
                      },
                      "91-100": {
                        "gradient_l2": 26.10194862683614,
                        "train_acc": 0.9348067632850241,
                        "train_loss": 1.5932314789957471,
                        "val_acc": 0.7410919540229886,
                        "val_ce_original": 0.6787719357344839
                      }
                    }
                  },
                  "FullWide": {
                    "selected": {
                      "gradient_l2": 26.108297136094833,
                      "train_acc": 0.8420289855072464,
                      "train_loss": 2.6061050246159234,
                      "val_acc": 0.7768199233716475,
                      "val_ce_original": 0.7302182929383384
                    },
                    "selected_epoch_median": 87.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.25876521004571,
                        "train_acc": 0.45280193236714983,
                        "train_loss": 5.16646707587772,
                        "val_acc": 0.33055555555555555,
                        "val_ce_original": 1.3739008453157213
                      },
                      "11-20": {
                        "gradient_l2": 12.683250003390842,
                        "train_acc": 0.6272463768115942,
                        "train_loss": 4.474463106857407,
                        "val_acc": 0.5377394636015326,
                        "val_ce_original": 1.2140333327982162
                      },
                      "21-30": {
                        "gradient_l2": 15.651677322387696,
                        "train_acc": 0.7045169082125603,
                        "train_loss": 3.9394129958417676,
                        "val_acc": 0.6334291187739463,
                        "val_ce_original": 1.0223559899462595
                      },
                      "81-90": {
                        "gradient_l2": 24.88087214893765,
                        "train_acc": 0.8441545893719806,
                        "train_loss": 2.573281941811244,
                        "val_acc": 0.7297892720306514,
                        "val_ce_original": 0.733685057858626
                      },
                      "91-100": {
                        "gradient_l2": 25.318226575851444,
                        "train_acc": 0.8515942028985507,
                        "train_loss": 2.4642638062437374,
                        "val_acc": 0.728639846743295,
                        "val_ce_original": 0.724884503417545
                      }
                    }
                  },
                  "TaskFine": {
                    "selected": {
                      "gradient_l2": 28.509882820977104,
                      "train_acc": 0.878743961352657,
                      "train_loss": 2.085023014081849,
                      "val_acc": 0.8515325670498084,
                      "val_ce_original": 0.5376395417584313
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 13.145881570710078,
                        "train_acc": 0.514951690821256,
                        "train_loss": 4.960829470886124,
                        "val_acc": 0.3833333333333333,
                        "val_ce_original": 1.3637768778536055
                      },
                      "11-20": {
                        "gradient_l2": 17.351827033360795,
                        "train_acc": 0.6991304347826087,
                        "train_loss": 4.025747364428309,
                        "val_acc": 0.6383141762452108,
                        "val_ce_original": 1.0964235891898473
                      },
                      "21-30": {
                        "gradient_l2": 21.514618629879422,
                        "train_acc": 0.7652173913043478,
                        "train_loss": 3.4028882801532747,
                        "val_acc": 0.7340996168582375,
                        "val_ce_original": 0.8236809326542748
                      },
                      "81-90": {
                        "gradient_l2": 29.06825013160705,
                        "train_acc": 0.8848550724637682,
                        "train_loss": 2.0363926093611453,
                        "val_acc": 0.8058429118773947,
                        "val_ce_original": 0.5506017107930448
                      },
                      "91-100": {
                        "gradient_l2": 29.788037141164143,
                        "train_acc": 0.8951690821256039,
                        "train_loss": 1.9214998110300963,
                        "val_acc": 0.8079501915708812,
                        "val_ce_original": 0.5399389569958051
                      }
                    }
                  },
                  "TaskWide": {
                    "selected": {
                      "gradient_l2": 25.492044554816353,
                      "train_acc": 0.8137681159420289,
                      "train_loss": 2.7681428359614477,
                      "val_acc": 0.8352490421455938,
                      "val_ce_original": 0.633552748295996
                    },
                    "selected_epoch_median": 94.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.823702767160203,
                        "train_acc": 0.47388888888888886,
                        "train_loss": 5.094072347879409,
                        "val_acc": 0.35392720306513414,
                        "val_ce_original": 1.369016303618749
                      },
                      "11-20": {
                        "gradient_l2": 13.142182058758205,
                        "train_acc": 0.6295169082125605,
                        "train_loss": 4.435295275184844,
                        "val_acc": 0.6209770114942529,
                        "val_ce_original": 1.1668894559144976
                      },
                      "21-30": {
                        "gradient_l2": 16.664704751968383,
                        "train_acc": 0.696328502415459,
                        "train_loss": 3.9564283513360556,
                        "val_acc": 0.7165708812260537,
                        "val_ce_original": 0.9412377662128874
                      },
                      "81-90": {
                        "gradient_l2": 26.087196551428903,
                        "train_acc": 0.8160386473429951,
                        "train_loss": 2.722402237355709,
                        "val_acc": 0.789272030651341,
                        "val_ce_original": 0.6352563829057746
                      },
                      "91-100": {
                        "gradient_l2": 27.84422384368049,
                        "train_acc": 0.8269082125603865,
                        "train_loss": 2.6248061378796894,
                        "val_acc": 0.7931992337164752,
                        "val_ce_original": 0.6196359139349725
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 20.906492445896284,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "FullFine": {
                  "accuracy_pp": 67.66975308641975,
                  "kappa": 0.5689300411522633,
                  "macro_f1": 0.6755685652916834,
                  "nll": 0.8350576992772762,
                  "parameters": 9796,
                  "recall": [
                    0.738425925925926,
                    0.7029320987654322,
                    0.6188271604938271,
                    0.6466049382716048
                  ]
                },
                "FullWide": {
                  "accuracy_pp": 67.28395061728396,
                  "kappa": 0.5637860082304527,
                  "macro_f1": 0.6688004980767038,
                  "nll": 0.839423250804317,
                  "parameters": 7748,
                  "recall": [
                    0.7430555555555556,
                    0.6820987654320987,
                    0.6018518518518517,
                    0.6643518518518519
                  ]
                },
                "TaskFine": {
                  "accuracy_pp": 73.53395061728395,
                  "kappa": 0.6471193415637859,
                  "macro_f1": 0.7334626417794659,
                  "nll": 0.6977628092953077,
                  "parameters": 7748,
                  "recall": [
                    0.7986111111111112,
                    0.7283950617283952,
                    0.7013888888888888,
                    0.712962962962963
                  ]
                },
                "TaskWide": {
                  "accuracy_pp": 71.0841049382716,
                  "kappa": 0.614454732510288,
                  "macro_f1": 0.7064458022572134,
                  "nll": 0.7855641000516127,
                  "parameters": 6724,
                  "recall": [
                    0.7777777777777778,
                    0.6929012345679011,
                    0.6875,
                    0.685185185185185
                  ]
                }
              },
              "support": true
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "FullFine": 78.33333333333333,
                    "FullWide": 79.16666666666667,
                    "TaskFine": 81.72453703703704,
                    "TaskWide": 81.27314814814814
                  },
                  "by_person_pp": {
                    "FullFine": [
                      72.81249999999999,
                      67.5,
                      76.5625,
                      87.5,
                      97.81249999999999,
                      75.3125,
                      85.9375,
                      83.4375,
                      58.12500000000001
                    ],
                    "FullWide": [
                      69.6875,
                      67.5,
                      77.8125,
                      88.4375,
                      97.5,
                      76.25,
                      89.0625,
                      82.1875,
                      64.0625
                    ],
                    "TaskFine": [
                      74.6875,
                      73.33333333333334,
                      79.375,
                      89.0625,
                      98.75,
                      78.125,
                      87.8125,
                      86.56250000000001,
                      67.8125
                    ],
                    "TaskWide": [
                      74.37499999999999,
                      68.33333333333333,
                      80.3125,
                      89.0625,
                      98.4375,
                      80.0,
                      91.25,
                      83.74999999999999,
                      65.9375
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "FullFine": 75.97222222222223,
                    "FullWide": 75.97222222222223,
                    "TaskFine": 79.34027777777777,
                    "TaskWide": 78.71527777777777
                  },
                  "by_person_pp": {
                    "FullFine": [
                      66.5625,
                      64.0625,
                      72.50000000000001,
                      79.0625,
                      95.3125,
                      76.5625,
                      85.9375,
                      88.75,
                      55.00000000000001
                    ],
                    "FullWide": [
                      61.875,
                      60.3125,
                      77.1875,
                      80.9375,
                      95.625,
                      73.4375,
                      83.43750000000001,
                      89.6875,
                      61.25000000000001
                    ],
                    "TaskFine": [
                      66.875,
                      67.5,
                      80.3125,
                      82.8125,
                      96.5625,
                      77.49999999999999,
                      88.75,
                      93.12499999999999,
                      60.62499999999999
                    ],
                    "TaskWide": [
                      62.18749999999999,
                      60.31249999999999,
                      83.125,
                      81.875,
                      98.125,
                      78.75000000000001,
                      86.56250000000001,
                      93.75,
                      63.74999999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  1.09375,
                  4.464285714285714,
                  5.3125,
                  2.65625,
                  1.09375,
                  1.875,
                  2.34375,
                  3.75,
                  7.65625
                ],
                "by_seed_pp": [
                  4.583333333333333,
                  2.1378968253968256
                ],
                "fixed_trial_seed": 530,
                "harmed": 0,
                "left": "TaskFine",
                "lost_trial_seed": 340,
                "mean_pp": 3.3606150793650795,
                "person_seed_pp": [
                  [
                    1.875,
                    0.3125
                  ],
                  [
                    5.0,
                    3.9285714285714284
                  ],
                  [
                    8.4375,
                    2.1875
                  ],
                  [
                    1.875,
                    3.4375
                  ],
                  [
                    0.9375,
                    1.25
                  ],
                  [
                    4.0625,
                    -0.3125
                  ],
                  [
                    2.8125,
                    1.875
                  ],
                  [
                    5.3125,
                    2.1875
                  ],
                  [
                    10.9375,
                    4.375
                  ]
                ],
                "right": "FullFine",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "FullWide": {
                  "candidate_control": {
                    "by_person_pp": [
                      5.0,
                      6.607142857142857,
                      2.34375,
                      1.25,
                      1.09375,
                      2.96875,
                      2.03125,
                      3.90625,
                      1.5625
                    ],
                    "by_seed_pp": [
                      4.350198412698413,
                      1.5972222222222223
                    ],
                    "fixed_trial_seed": 510,
                    "harmed": 0,
                    "left": "TaskFine",
                    "lost_trial_seed": 344,
                    "mean_pp": 2.9737103174603177,
                    "person_seed_pp": [
                      [
                        7.1875,
                        2.8125
                      ],
                      [
                        8.214285714285714,
                        5.0
                      ],
                      [
                        3.4375,
                        1.25
                      ],
                      [
                        2.1875,
                        0.3125
                      ],
                      [
                        1.875,
                        0.3125
                      ],
                      [
                        4.0625,
                        1.875
                      ],
                      [
                        4.0625,
                        0.0
                      ],
                      [
                        5.9375,
                        1.875
                      ],
                      [
                        2.1875,
                        0.9375
                      ]
                    ],
                    "right": "FullWide",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -3.90625,
                      -2.142857142857143,
                      2.96875,
                      1.40625,
                      0.0,
                      -1.09375,
                      0.3125,
                      -0.15625,
                      6.09375
                    ],
                    "by_seed_pp": [
                      0.23313492063492053,
                      0.5406746031746033
                    ],
                    "fixed_trial_seed": 462,
                    "harmed": 0,
                    "left": "FullWide",
                    "lost_trial_seed": 438,
                    "mean_pp": 0.386904761904762,
                    "person_seed_pp": [
                      [
                        -5.3125,
                        -2.5
                      ],
                      [
                        -3.2142857142857144,
                        -1.0714285714285714
                      ],
                      [
                        5.0,
                        0.9375
                      ],
                      [
                        -0.3125,
                        3.125
                      ],
                      [
                        -0.9375,
                        0.9375
                      ],
                      [
                        0.0,
                        -2.1875
                      ],
                      [
                        -1.25,
                        1.875
                      ],
                      [
                        -0.625,
                        0.3125
                      ],
                      [
                        8.75,
                        3.4375
                      ]
                    ],
                    "right": "FullFine",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "TaskWide": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.5,
                      6.25,
                      -1.875,
                      0.46875,
                      -0.625,
                      -1.5625,
                      -0.625,
                      1.09375,
                      -0.625
                    ],
                    "by_seed_pp": [
                      1.294642857142857,
                      -0.18353174603174605
                    ],
                    "fixed_trial_seed": 336,
                    "harmed": 0,
                    "left": "TaskFine",
                    "lost_trial_seed": 309,
                    "mean_pp": 0.5555555555555556,
                    "person_seed_pp": [
                      [
                        3.75,
                        1.25
                      ],
                      [
                        8.214285714285714,
                        4.285714285714286
                      ],
                      [
                        -0.625,
                        -3.125
                      ],
                      [
                        0.0,
                        0.9375
                      ],
                      [
                        -0.3125,
                        -0.9375
                      ],
                      [
                        -0.9375,
                        -2.1875
                      ],
                      [
                        0.0,
                        -1.25
                      ],
                      [
                        2.8125,
                        -0.625
                      ],
                      [
                        -1.25,
                        0.0
                      ]
                    ],
                    "right": "TaskWide",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.40625,
                      -1.7857142857142858,
                      7.1875,
                      2.1875,
                      1.71875,
                      3.4375,
                      2.96875,
                      2.65625,
                      8.28125
                    ],
                    "by_seed_pp": [
                      3.2886904761904763,
                      2.321428571428571
                    ],
                    "fixed_trial_seed": 579,
                    "harmed": 0,
                    "left": "TaskWide",
                    "lost_trial_seed": 416,
                    "mean_pp": 2.8050595238095237,
                    "person_seed_pp": [
                      [
                        -1.875,
                        -0.9375
                      ],
                      [
                        -3.2142857142857144,
                        -0.35714285714285715
                      ],
                      [
                        9.0625,
                        5.3125
                      ],
                      [
                        1.875,
                        2.5
                      ],
                      [
                        1.25,
                        2.1875
                      ],
                      [
                        5.0,
                        1.875
                      ],
                      [
                        2.8125,
                        3.125
                      ],
                      [
                        2.5,
                        2.8125
                      ],
                      [
                        12.1875,
                        4.375
                      ]
                    ],
                    "right": "FullFine",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "FullFine": {
                    "selected": {
                      "gradient_l2": 12.305132336086697,
                      "train_acc": 0.8693144240019239,
                      "train_loss": 1.5801734610840128,
                      "val_acc": 0.7441678691678693,
                      "val_ce_original": 0.5899091540939279
                    },
                    "selected_epoch_median": 58.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.629105562633939,
                        "train_acc": 0.6952539532227031,
                        "train_loss": 2.4799570683859016,
                        "val_acc": 0.5705645743145742,
                        "val_ce_original": 0.6857509919338756
                      },
                      "11-20": {
                        "gradient_l2": 13.015307945675321,
                        "train_acc": 0.8115915854978355,
                        "train_loss": 2.0155823969620243,
                        "val_acc": 0.6626476070226069,
                        "val_ce_original": 0.6216640032827854
                      },
                      "21-30": {
                        "gradient_l2": 12.747245452139111,
                        "train_acc": 0.8458691077441077,
                        "train_loss": 1.8028602220393992,
                        "val_acc": 0.6812653318903319,
                        "val_ce_original": 0.6125821236107085
                      },
                      "81-90": {
                        "gradient_l2": 11.547632402843899,
                        "train_acc": 0.9017307750120251,
                        "train_loss": 1.3908942478729618,
                        "val_acc": 0.6894528619528619,
                        "val_ce_original": 0.6486578088667657
                      },
                      "91-100": {
                        "gradient_l2": 11.222546659575569,
                        "train_acc": 0.9040500992063492,
                        "train_loss": 1.3567774658788132,
                        "val_acc": 0.6889691558441559,
                        "val_ce_original": 0.6511849681950278
                      }
                    }
                  },
                  "FullWide": {
                    "selected": {
                      "gradient_l2": 6.232935216691759,
                      "train_acc": 0.7745618386243387,
                      "train_loss": 2.118176576164034,
                      "val_acc": 0.744237012987013,
                      "val_ce_original": 0.5760178806053268
                    },
                    "selected_epoch_median": 79.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 7.638391298717922,
                        "train_acc": 0.6352547799422801,
                        "train_loss": 2.641835524506039,
                        "val_acc": 0.5408862433862434,
                        "val_ce_original": 0.6892016010151969
                      },
                      "11-20": {
                        "gradient_l2": 7.5973704748683515,
                        "train_acc": 0.7184690656565657,
                        "train_loss": 2.421566732481674,
                        "val_acc": 0.6529936267436267,
                        "val_ce_original": 0.6390810810029506
                      },
                      "21-30": {
                        "gradient_l2": 7.622005783187019,
                        "train_acc": 0.7421195586820587,
                        "train_loss": 2.3073800174616,
                        "val_acc": 0.6629740860990861,
                        "val_ce_original": 0.6064487022658189
                      },
                      "81-90": {
                        "gradient_l2": 7.223061558935377,
                        "train_acc": 0.7853345208032708,
                        "train_loss": 2.0860262289974423,
                        "val_acc": 0.6988167388167388,
                        "val_ce_original": 0.5789078841606775
                      },
                      "91-100": {
                        "gradient_l2": 6.727759404977163,
                        "train_acc": 0.7875433651996153,
                        "train_loss": 2.0669740011405064,
                        "val_acc": 0.7014153439153439,
                        "val_ce_original": 0.5786975869701968
                      }
                    }
                  },
                  "TaskFine": {
                    "selected": {
                      "gradient_l2": 10.637522485521105,
                      "train_acc": 0.8202395983645983,
                      "train_loss": 1.838313857493577,
                      "val_acc": 0.7943873256373256,
                      "val_ce_original": 0.5036135340730349
                    },
                    "selected_epoch_median": 58.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.57933291859097,
                        "train_acc": 0.7016562199374698,
                        "train_loss": 2.437214960213061,
                        "val_acc": 0.5784139009139009,
                        "val_ce_original": 0.6833417198724216
                      },
                      "11-20": {
                        "gradient_l2": 10.099424754248725,
                        "train_acc": 0.7747993326118326,
                        "train_loss": 2.117819581362936,
                        "val_acc": 0.7187304593554593,
                        "val_ce_original": 0.574860315107637
                      },
                      "21-30": {
                        "gradient_l2": 10.009562653965421,
                        "train_acc": 0.7923153409090911,
                        "train_loss": 1.9914629847694327,
                        "val_acc": 0.7368226911976912,
                        "val_ce_original": 0.5355021565738651
                      },
                      "81-90": {
                        "gradient_l2": 9.28119047747718,
                        "train_acc": 0.8403484247234247,
                        "train_loss": 1.7271809929609296,
                        "val_acc": 0.7537025012025012,
                        "val_ce_original": 0.527322149525086
                      },
                      "91-100": {
                        "gradient_l2": 9.153905391693115,
                        "train_acc": 0.8423764430014431,
                        "train_loss": 1.7093757859755447,
                        "val_acc": 0.7554539442039443,
                        "val_ce_original": 0.5272667173296213
                      }
                    }
                  },
                  "TaskWide": {
                    "selected": {
                      "gradient_l2": 5.1953478124406605,
                      "train_acc": 0.7625721500721501,
                      "train_loss": 2.1624713646041025,
                      "val_acc": 0.7766654641654642,
                      "val_ce_original": 0.5447489180498652
                    },
                    "selected_epoch_median": 82.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 6.314974598089854,
                        "train_acc": 0.6661844636844637,
                        "train_loss": 2.5546906332616452,
                        "val_acc": 0.5443208874458875,
                        "val_ce_original": 0.6861151465111308
                      },
                      "11-20": {
                        "gradient_l2": 6.29494556983312,
                        "train_acc": 0.7212474446849446,
                        "train_loss": 2.3751169338491227,
                        "val_acc": 0.6915978234728235,
                        "val_ce_original": 0.607636600236098
                      },
                      "21-30": {
                        "gradient_l2": 6.219623857074314,
                        "train_acc": 0.7339960618085619,
                        "train_loss": 2.305483872095744,
                        "val_acc": 0.7091128547378547,
                        "val_ce_original": 0.5688496109512117
                      },
                      "81-90": {
                        "gradient_l2": 5.672076823976305,
                        "train_acc": 0.7641051136363637,
                        "train_loss": 2.1494010887984873,
                        "val_acc": 0.7345180976430976,
                        "val_ce_original": 0.5436473778966401
                      },
                      "91-100": {
                        "gradient_l2": 5.3296439290046695,
                        "train_acc": 0.7665666335978837,
                        "train_loss": 2.135781138020533,
                        "val_acc": 0.732425444925445,
                        "val_ce_original": 0.5437810473144054
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 35.81254371648403,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "FullFine": {
                  "accuracy_pp": 77.12549603174602,
                  "kappa": 0.5425099206349207,
                  "macro_f1": 0.7706539339448386,
                  "nll": 0.4725439494900352,
                  "parameters": 8578,
                  "recall": [
                    0.7762400793650792,
                    0.7662698412698412
                  ]
                },
                "FullWide": {
                  "accuracy_pp": 77.51240079365078,
                  "kappa": 0.5502480158730159,
                  "macro_f1": 0.7730021654972846,
                  "nll": 0.46895373334570967,
                  "parameters": 5506,
                  "recall": [
                    0.7975694444444446,
                    0.7526785714285714
                  ]
                },
                "TaskFine": {
                  "accuracy_pp": 80.48611111111111,
                  "kappa": 0.6097222222222222,
                  "macro_f1": 0.804221903456345,
                  "nll": 0.4197189311559122,
                  "parameters": 5506,
                  "recall": [
                    0.8216269841269841,
                    0.7880952380952381
                  ]
                },
                "TaskWide": {
                  "accuracy_pp": 79.93055555555556,
                  "kappa": 0.5986111111111111,
                  "macro_f1": 0.7985467444227845,
                  "nll": 0.46257488212672077,
                  "parameters": 4738,
                  "recall": [
                    0.8070932539682539,
                    0.7915178571428574
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": 4.6124063051146384,
          "fit_count": 144,
          "fit_seal_sha256": "553480eb982e49a6bd6f32e778b3f1511089d23441fb8f4a3d58b162dd9584f7",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "24d436643bdfd4f37a05a2ee18699544ec4b7d5c6fc85617cf31f5acc7ff1e22",
            "artifact_manifest_sha256": "78480cd1d501ca306275adb430684e35c3c0180e89a76efd056f2ac3ec5c3088",
            "contract_sha256": "c7136dd103b8f3bf1e24295666ccb9eb634ccd85eed4893ebaff67b79732a2f2",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coextent_lab10-tx",
            "transfer_bytes": 70811468,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coextent-v1",
          "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "FullWide",
              "outer": 0,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 98,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-FullWide-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "TaskFine",
              "outer": 1,
              "primary_acc_ties": 15,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 95,
              "seed": 0,
              "source_only_shadow_epoch": 89,
              "task_id": "fit-TaskFine-BNCI2014004-seed0-outer1"
            },
            {
              "arm": "FullFine",
              "outer": 3,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 82,
              "seed": 0,
              "source_only_shadow_epoch": 81,
              "task_id": "fit-FullFine-BNCI2014004-seed0-outer3"
            },
            {
              "arm": "TaskFine",
              "outer": 4,
              "primary_acc_ties": 13,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 79,
              "seed": 0,
              "source_only_shadow_epoch": 87,
              "task_id": "fit-TaskFine-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "TaskFine",
              "outer": 5,
              "primary_acc_ties": 21,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 57,
              "seed": 0,
              "source_only_shadow_epoch": 67,
              "task_id": "fit-TaskFine-BNCI2014004-seed0-outer5"
            },
            {
              "arm": "FullWide",
              "outer": 2,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 65,
              "seed": 1,
              "source_only_shadow_epoch": 60,
              "task_id": "fit-FullWide-BNCI2014004-seed1-outer2"
            },
            {
              "arm": "TaskWide",
              "outer": 3,
              "primary_acc_ties": 17,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 93,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-TaskWide-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "FullFine",
              "outer": 3,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 66,
              "seed": 1,
              "source_only_shadow_epoch": 67,
              "task_id": "fit-FullFine-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "TaskFine",
              "outer": 5,
              "primary_acc_ties": 16,
              "primary_ce_tiebreaks": 12,
              "primary_epoch": 42,
              "seed": 1,
              "source_only_shadow_epoch": 71,
              "task_id": "fit-TaskFine-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "TaskFine",
              "outer": 6,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 83,
              "seed": 1,
              "source_only_shadow_epoch": 86,
              "task_id": "fit-TaskFine-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 1,
          "transaction_id": "2026-12-30_mvcnet_coextent_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-coextent-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-coextent-v1",
      "closing_run": {
        "analysis_receipt_sha256": "24d436643bdfd4f37a05a2ee18699544ec4b7d5c6fc85617cf31f5acc7ff1e22",
        "artifact_manifest_sha256": "78480cd1d501ca306275adb430684e35c3c0180e89a76efd056f2ac3ec5c3088",
        "contract_sha256": "c7136dd103b8f3bf1e24295666ccb9eb634ccd85eed4893ebaff67b79732a2f2",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_coextent_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_coextent_lab10-tx",
        "transfer_bytes": 70811468,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Independent compact CO classifier and two capacity controls after R153 within approved cumulative 24h. Four matched arms two seeds on exposed 001 and 004. Same protocol. Charge from 16:00+08 all waits included, close by 20:00+08 within 20:12+08. External review paused."
    },
    {
      "campaign_id": "mvcnet-cocompact-v5-20261230",
      "closed_at": "2026-12-30T13:05:04.063520+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "SCREEN_POSITIVE",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "6c1529d075436e7f67734749072f0c85f037528ea7fd09542aa56d82aaa77dc1",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "AllBins": 55.285493827160494,
                    "CueBins": 64.31327160493827,
                    "PoolBins": 56.90586419753086,
                    "SpreadBins": 56.79012345679012
                  },
                  "by_person_pp": {
                    "AllBins": [
                      55.20833333333333,
                      48.78472222222222,
                      70.83333333333334,
                      51.388888888888886,
                      63.19444444444444,
                      46.52777777777778,
                      54.6875,
                      53.99305555555556,
                      52.951388888888886
                    ],
                    "CueBins": [
                      65.45138888888889,
                      55.20833333333333,
                      76.90972222222221,
                      61.28472222222222,
                      73.78472222222221,
                      52.77777777777778,
                      63.888888888888886,
                      66.84027777777779,
                      62.673611111111114
                    ],
                    "PoolBins": [
                      60.763888888888886,
                      47.74305555555556,
                      71.35416666666667,
                      44.09722222222222,
                      68.57638888888889,
                      47.22222222222222,
                      59.201388888888886,
                      58.33333333333333,
                      54.861111111111114
                    ],
                    "SpreadBins": [
                      61.63194444444444,
                      46.52777777777778,
                      66.84027777777779,
                      51.5625,
                      67.70833333333333,
                      46.35416666666667,
                      59.375,
                      52.43055555555556,
                      58.68055555555556
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  10.243055555555555,
                  6.423611111111111,
                  6.076388888888889,
                  9.895833333333332,
                  10.590277777777779,
                  6.25,
                  9.20138888888889,
                  12.847222222222221,
                  9.722222222222221
                ],
                "by_seed_pp": [
                  9.182098765432098,
                  8.873456790123457
                ],
                "fixed_trial_seed": 858,
                "harmed": 0,
                "left": "CueBins",
                "lost_trial_seed": 390,
                "mean_pp": 9.027777777777779,
                "person_seed_pp": [
                  [
                    10.76388888888889,
                    9.722222222222221
                  ],
                  [
                    4.861111111111111,
                    7.986111111111111
                  ],
                  [
                    8.333333333333334,
                    3.8194444444444446
                  ],
                  [
                    10.069444444444445,
                    9.722222222222221
                  ],
                  [
                    7.291666666666667,
                    13.88888888888889
                  ],
                  [
                    9.027777777777779,
                    3.4722222222222223
                  ],
                  [
                    9.027777777777779,
                    9.375
                  ],
                  [
                    14.930555555555555,
                    10.76388888888889
                  ],
                  [
                    8.333333333333334,
                    11.11111111111111
                  ]
                ],
                "right": "AllBins",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "PoolBins": {
                  "candidate_control": {
                    "by_person_pp": [
                      4.6875,
                      7.465277777777778,
                      5.555555555555555,
                      17.1875,
                      5.208333333333333,
                      5.555555555555555,
                      4.6875,
                      8.506944444444445,
                      7.8125
                    ],
                    "by_seed_pp": [
                      5.632716049382716,
                      9.182098765432098
                    ],
                    "fixed_trial_seed": 906,
                    "harmed": 0,
                    "left": "CueBins",
                    "lost_trial_seed": 522,
                    "mean_pp": 7.407407407407408,
                    "person_seed_pp": [
                      [
                        -1.7361111111111112,
                        11.11111111111111
                      ],
                      [
                        12.847222222222221,
                        2.0833333333333335
                      ],
                      [
                        5.208333333333333,
                        5.902777777777778
                      ],
                      [
                        12.152777777777779,
                        22.22222222222222
                      ],
                      [
                        1.7361111111111112,
                        8.680555555555555
                      ],
                      [
                        2.4305555555555554,
                        8.680555555555555
                      ],
                      [
                        4.861111111111111,
                        4.513888888888889
                      ],
                      [
                        7.638888888888889,
                        9.375
                      ],
                      [
                        5.555555555555555,
                        10.069444444444445
                      ]
                    ],
                    "right": "PoolBins",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      5.555555555555555,
                      -1.0416666666666665,
                      0.5208333333333333,
                      -7.291666666666667,
                      5.381944444444445,
                      0.6944444444444446,
                      4.513888888888889,
                      4.340277777777778,
                      1.9097222222222223
                    ],
                    "by_seed_pp": [
                      3.549382716049383,
                      -0.30864197530864207
                    ],
                    "fixed_trial_seed": 695,
                    "harmed": 1,
                    "left": "PoolBins",
                    "lost_trial_seed": 611,
                    "mean_pp": 1.6203703703703707,
                    "person_seed_pp": [
                      [
                        12.5,
                        -1.3888888888888888
                      ],
                      [
                        -7.986111111111111,
                        5.902777777777778
                      ],
                      [
                        3.125,
                        -2.0833333333333335
                      ],
                      [
                        -2.0833333333333335,
                        -12.5
                      ],
                      [
                        5.555555555555555,
                        5.208333333333333
                      ],
                      [
                        6.597222222222222,
                        -5.208333333333333
                      ],
                      [
                        4.166666666666667,
                        4.861111111111111
                      ],
                      [
                        7.291666666666667,
                        1.3888888888888888
                      ],
                      [
                        2.7777777777777777,
                        1.0416666666666667
                      ]
                    ],
                    "right": "AllBins",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  }
                },
                "SpreadBins": {
                  "candidate_control": {
                    "by_person_pp": [
                      3.8194444444444446,
                      8.680555555555555,
                      10.069444444444445,
                      9.722222222222223,
                      6.076388888888889,
                      6.423611111111111,
                      4.513888888888889,
                      14.409722222222221,
                      3.9930555555555554
                    ],
                    "by_seed_pp": [
                      5.787037037037037,
                      9.25925925925926
                    ],
                    "fixed_trial_seed": 901,
                    "harmed": 0,
                    "left": "CueBins",
                    "lost_trial_seed": 511,
                    "mean_pp": 7.523148148148149,
                    "person_seed_pp": [
                      [
                        0.0,
                        7.638888888888889
                      ],
                      [
                        7.291666666666667,
                        10.069444444444445
                      ],
                      [
                        10.76388888888889,
                        9.375
                      ],
                      [
                        4.166666666666667,
                        15.277777777777779
                      ],
                      [
                        -0.3472222222222222,
                        12.5
                      ],
                      [
                        8.680555555555555,
                        4.166666666666667
                      ],
                      [
                        5.902777777777778,
                        3.125
                      ],
                      [
                        12.5,
                        16.319444444444443
                      ],
                      [
                        3.125,
                        4.861111111111111
                      ]
                    ],
                    "right": "SpreadBins",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      6.423611111111112,
                      -2.2569444444444446,
                      -3.9930555555555554,
                      0.17361111111111116,
                      4.513888888888889,
                      -0.1736111111111111,
                      4.6875,
                      -1.5625,
                      5.729166666666666
                    ],
                    "by_seed_pp": [
                      3.3950617283950617,
                      -0.3858024691358024
                    ],
                    "fixed_trial_seed": 694,
                    "harmed": 0,
                    "left": "SpreadBins",
                    "lost_trial_seed": 616,
                    "mean_pp": 1.5046296296296298,
                    "person_seed_pp": [
                      [
                        10.76388888888889,
                        2.0833333333333335
                      ],
                      [
                        -2.4305555555555554,
                        -2.0833333333333335
                      ],
                      [
                        -2.4305555555555554,
                        -5.555555555555555
                      ],
                      [
                        5.902777777777778,
                        -5.555555555555555
                      ],
                      [
                        7.638888888888889,
                        1.3888888888888888
                      ],
                      [
                        0.3472222222222222,
                        -0.6944444444444444
                      ],
                      [
                        3.125,
                        6.25
                      ],
                      [
                        2.4305555555555554,
                        -5.555555555555555
                      ],
                      [
                        5.208333333333333,
                        6.25
                      ]
                    ],
                    "right": "AllBins",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "AllBins": {
                    "selected": {
                      "gradient_l2": 4.0512650277879505,
                      "train_acc": 0.8669082125603864,
                      "train_loss": 0.38594236183497643,
                      "val_acc": 0.6551724137931034,
                      "val_ce_original": 1.0198078354199727
                    },
                    "selected_epoch_median": 84.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 2.0035774714416927,
                        "train_acc": 0.3903864734299517,
                        "train_loss": 1.3025147904952368,
                        "val_acc": 0.36302681992337166,
                        "val_ce_original": 1.3490727139843837
                      },
                      "11-20": {
                        "gradient_l2": 2.478020752138561,
                        "train_acc": 0.6017149758454106,
                        "train_loss": 1.0329987226261033,
                        "val_acc": 0.45900383141762446,
                        "val_ce_original": 1.2316897359159258
                      },
                      "21-30": {
                        "gradient_l2": 3.1063696053293013,
                        "train_acc": 0.7116908212560387,
                        "train_loss": 0.7977059649510516,
                        "val_acc": 0.5031609195402299,
                        "val_ce_original": 1.1438253339793947
                      },
                      "81-90": {
                        "gradient_l2": 4.288171146313349,
                        "train_acc": 0.8958212560386474,
                        "train_loss": 0.31019340294102826,
                        "val_acc": 0.5981800766283525,
                        "val_ce_original": 1.0778183264864816
                      },
                      "91-100": {
                        "gradient_l2": 4.434926394621531,
                        "train_acc": 0.9064009661835749,
                        "train_loss": 0.28533801538869735,
                        "val_acc": 0.6093869731800766,
                        "val_ce_original": 1.0887664099534353
                      }
                    }
                  },
                  "CueBins": {
                    "selected": {
                      "gradient_l2": 4.677194125122494,
                      "train_acc": 0.8437198067632851,
                      "train_loss": 0.44569028355181217,
                      "val_acc": 0.7404214559386973,
                      "val_ce_original": 0.7505744414197074
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 1.49787295460701,
                        "train_acc": 0.37584541062801935,
                        "train_loss": 1.3170904755592345,
                        "val_acc": 0.37758620689655176,
                        "val_ce_original": 1.3347668733861713
                      },
                      "11-20": {
                        "gradient_l2": 1.9992976943651837,
                        "train_acc": 0.5515458937198068,
                        "train_loss": 1.1058817102677292,
                        "val_acc": 0.49731800766283524,
                        "val_ce_original": 1.1712937874926463
                      },
                      "21-30": {
                        "gradient_l2": 2.7361925224463146,
                        "train_acc": 0.6592753623188404,
                        "train_loss": 0.8978381836579905,
                        "val_acc": 0.5689655172413794,
                        "val_ce_original": 1.0257770154211256
                      },
                      "81-90": {
                        "gradient_l2": 4.449222873316871,
                        "train_acc": 0.8454589371980676,
                        "train_loss": 0.42954642286317213,
                        "val_acc": 0.6948275862068966,
                        "val_ce_original": 0.7933185721437136
                      },
                      "91-100": {
                        "gradient_l2": 4.546414240201314,
                        "train_acc": 0.8576328502415458,
                        "train_loss": 0.398024758282635,
                        "val_acc": 0.7024904214559385,
                        "val_ce_original": 0.7834165165821712
                      }
                    }
                  },
                  "PoolBins": {
                    "selected": {
                      "gradient_l2": 4.276901496781243,
                      "train_acc": 0.8386473429951691,
                      "train_loss": 0.4714544489979744,
                      "val_acc": 0.6819923371647509,
                      "val_ce_original": 0.8923236297236549
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 1.1673499249749715,
                        "train_acc": 0.3521980676328502,
                        "train_loss": 1.3389113008975984,
                        "val_acc": 0.33218390804597697,
                        "val_ce_original": 1.3611877765920428
                      },
                      "11-20": {
                        "gradient_l2": 1.643808948331409,
                        "train_acc": 0.5201690821256038,
                        "train_loss": 1.162468957404296,
                        "val_acc": 0.43955938697318003,
                        "val_ce_original": 1.2517408708731335
                      },
                      "21-30": {
                        "gradient_l2": 2.277091405789057,
                        "train_acc": 0.623743961352657,
                        "train_loss": 0.9662265323930317,
                        "val_acc": 0.5015325670498085,
                        "val_ce_original": 1.1304963747660317
                      },
                      "81-90": {
                        "gradient_l2": 4.150175862842136,
                        "train_acc": 0.8435265700483092,
                        "train_loss": 0.4444186400415169,
                        "val_acc": 0.6311302681992337,
                        "val_ce_original": 0.9087936898072559
                      },
                      "91-100": {
                        "gradient_l2": 4.259205763207543,
                        "train_acc": 0.8602415458937197,
                        "train_loss": 0.40536388686547675,
                        "val_acc": 0.6383141762452106,
                        "val_ce_original": 0.9132151290774346
                      }
                    }
                  },
                  "SpreadBins": {
                    "selected": {
                      "gradient_l2": 3.9384452965524464,
                      "train_acc": 0.8144927536231884,
                      "train_loss": 0.5127893148197068,
                      "val_acc": 0.64272030651341,
                      "val_ce_original": 0.9340184430281321
                    },
                    "selected_epoch_median": 90.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 1.5120864775445726,
                        "train_acc": 0.34910628019323675,
                        "train_loss": 1.3412225190136167,
                        "val_acc": 0.3092911877394636,
                        "val_ce_original": 1.3676035410828058
                      },
                      "11-20": {
                        "gradient_l2": 1.8197180582417383,
                        "train_acc": 0.5103140096618357,
                        "train_loss": 1.1708135666118729,
                        "val_acc": 0.39904214559386975,
                        "val_ce_original": 1.2776748796304067
                      },
                      "21-30": {
                        "gradient_l2": 2.343528954850303,
                        "train_acc": 0.6111111111111112,
                        "train_loss": 0.991903602083524,
                        "val_acc": 0.46302681992337164,
                        "val_ce_original": 1.1764474623733097
                      },
                      "81-90": {
                        "gradient_l2": 4.075515445073446,
                        "train_acc": 0.8170289855072462,
                        "train_loss": 0.5027743791747423,
                        "val_acc": 0.5968390804597701,
                        "val_ce_original": 0.9630442129241096
                      },
                      "91-100": {
                        "gradient_l2": 4.262480376164119,
                        "train_acc": 0.8302173913043478,
                        "train_loss": 0.468872747487492,
                        "val_acc": 0.6083333333333333,
                        "val_ce_original": 0.9566753493414986
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 29.732868757259002,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "AllBins": {
                  "accuracy_pp": 55.285493827160494,
                  "kappa": 0.40380658436213995,
                  "macro_f1": 0.5512325313030438,
                  "nll": 1.167792455399234,
                  "parameters": 3444,
                  "recall": [
                    0.5501543209876543,
                    0.5694444444444443,
                    0.5648148148148147,
                    0.5270061728395061
                  ]
                },
                "CueBins": {
                  "accuracy_pp": 64.31327160493827,
                  "kappa": 0.5241769547325102,
                  "macro_f1": 0.6409168105435987,
                  "nll": 0.9319658521121013,
                  "parameters": 2420,
                  "recall": [
                    0.6296296296296297,
                    0.6558641975308641,
                    0.6512345679012346,
                    0.6358024691358026
                  ]
                },
                "PoolBins": {
                  "accuracy_pp": 56.90586419753086,
                  "kappa": 0.4254115226337449,
                  "macro_f1": 0.5674302227703453,
                  "nll": 1.1292286604353523,
                  "parameters": 2420,
                  "recall": [
                    0.5763888888888888,
                    0.5987654320987654,
                    0.5493827160493826,
                    0.5516975308641975
                  ]
                },
                "SpreadBins": {
                  "accuracy_pp": 56.79012345679013,
                  "kappa": 0.42386831275720166,
                  "macro_f1": 0.5654445963928562,
                  "nll": 1.0889617946686894,
                  "parameters": 2420,
                  "recall": [
                    0.5848765432098764,
                    0.5555555555555555,
                    0.5686728395061729,
                    0.5625
                  ]
                }
              },
              "support": true
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "AllBins": 75.70601851851852,
                    "CueBins": 79.00462962962962,
                    "PoolBins": 75.74074074074073,
                    "SpreadBins": 76.06481481481481
                  },
                  "by_person_pp": {
                    "AllBins": [
                      63.74999999999999,
                      74.16666666666667,
                      74.375,
                      79.6875,
                      93.4375,
                      76.25,
                      87.5,
                      76.25,
                      55.93749999999999
                    ],
                    "CueBins": [
                      66.875,
                      72.91666666666666,
                      77.1875,
                      85.00000000000001,
                      95.9375,
                      78.4375,
                      92.1875,
                      83.43750000000001,
                      59.06249999999999
                    ],
                    "PoolBins": [
                      58.74999999999999,
                      67.91666666666667,
                      76.5625,
                      83.125,
                      96.5625,
                      79.0625,
                      91.25,
                      72.5,
                      55.93749999999999
                    ],
                    "SpreadBins": [
                      65.9375,
                      75.83333333333333,
                      76.875,
                      74.0625,
                      95.3125,
                      75.62500000000001,
                      90.3125,
                      73.125,
                      57.49999999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "AllBins": 71.84027777777777,
                    "CueBins": 75.20833333333333,
                    "PoolBins": 72.70833333333333,
                    "SpreadBins": 72.63888888888889
                  },
                  "by_person_pp": {
                    "AllBins": [
                      58.12500000000001,
                      62.81250000000001,
                      82.8125,
                      70.0,
                      90.625,
                      76.25,
                      83.43750000000001,
                      71.24999999999999,
                      51.24999999999999
                    ],
                    "CueBins": [
                      63.74999999999999,
                      63.125,
                      88.12500000000001,
                      74.6875,
                      90.3125,
                      78.4375,
                      86.25,
                      77.5,
                      54.6875
                    ],
                    "PoolBins": [
                      53.43750000000001,
                      62.5,
                      85.00000000000001,
                      71.875,
                      92.5,
                      77.5,
                      82.1875,
                      84.0625,
                      45.3125
                    ],
                    "SpreadBins": [
                      63.74999999999999,
                      66.5625,
                      84.6875,
                      65.625,
                      89.375,
                      77.5,
                      83.4375,
                      75.0,
                      47.8125
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  4.375,
                  -0.35714285714285715,
                  4.0625,
                  5.0,
                  1.09375,
                  2.1875,
                  3.75,
                  6.71875,
                  3.28125
                ],
                "by_seed_pp": [
                  3.4325396825396823,
                  3.258928571428571
                ],
                "fixed_trial_seed": 604,
                "harmed": 0,
                "left": "CueBins",
                "lost_trial_seed": 411,
                "mean_pp": 3.345734126984127,
                "person_seed_pp": [
                  [
                    2.1875,
                    6.5625
                  ],
                  [
                    -0.35714285714285715,
                    -0.35714285714285715
                  ],
                  [
                    4.6875,
                    3.4375
                  ],
                  [
                    7.1875,
                    2.8125
                  ],
                  [
                    2.1875,
                    0.0
                  ],
                  [
                    2.5,
                    1.875
                  ],
                  [
                    2.8125,
                    4.6875
                  ],
                  [
                    6.875,
                    6.5625
                  ],
                  [
                    2.8125,
                    3.75
                  ]
                ],
                "right": "AllBins",
                "risk_pass": true,
                "severe": 0,
                "wins": 8
              },
              "controls": {
                "PoolBins": {
                  "candidate_control": {
                    "by_person_pp": [
                      9.21875,
                      2.5,
                      1.875,
                      2.34375,
                      -1.40625,
                      0.15625,
                      2.5,
                      2.1875,
                      6.25
                    ],
                    "by_seed_pp": [
                      4.528769841269841,
                      1.1656746031746033
                    ],
                    "fixed_trial_seed": 692,
                    "harmed": 0,
                    "left": "CueBins",
                    "lost_trial_seed": 530,
                    "mean_pp": 2.8472222222222223,
                    "person_seed_pp": [
                      [
                        10.3125,
                        8.125
                      ],
                      [
                        3.5714285714285716,
                        1.4285714285714286
                      ],
                      [
                        1.875,
                        1.875
                      ],
                      [
                        5.9375,
                        -1.25
                      ],
                      [
                        0.625,
                        -3.4375
                      ],
                      [
                        0.9375,
                        -0.625
                      ],
                      [
                        3.4375,
                        1.5625
                      ],
                      [
                        5.625,
                        -1.25
                      ],
                      [
                        8.4375,
                        4.0625
                      ]
                    ],
                    "right": "PoolBins",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -4.84375,
                      -2.857142857142857,
                      2.1875,
                      2.65625,
                      2.5,
                      2.03125,
                      1.25,
                      4.53125,
                      -2.96875
                    ],
                    "by_seed_pp": [
                      -1.0962301587301588,
                      2.0932539682539684
                    ],
                    "fixed_trial_seed": 585,
                    "harmed": 0,
                    "left": "PoolBins",
                    "lost_trial_seed": 554,
                    "mean_pp": 0.4985119047619047,
                    "person_seed_pp": [
                      [
                        -8.125,
                        -1.5625
                      ],
                      [
                        -3.9285714285714284,
                        -1.7857142857142858
                      ],
                      [
                        2.8125,
                        1.5625
                      ],
                      [
                        1.25,
                        4.0625
                      ],
                      [
                        1.5625,
                        3.4375
                      ],
                      [
                        1.5625,
                        2.5
                      ],
                      [
                        -0.625,
                        3.125
                      ],
                      [
                        1.25,
                        7.8125
                      ],
                      [
                        -5.625,
                        -0.3125
                      ]
                    ],
                    "right": "AllBins",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  }
                },
                "SpreadBins": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.46875,
                      -3.2142857142857144,
                      1.875,
                      10.0,
                      0.78125,
                      1.875,
                      2.34375,
                      6.40625,
                      4.21875
                    ],
                    "by_seed_pp": [
                      3.447420634920635,
                      2.053571428571429
                    ],
                    "fixed_trial_seed": 569,
                    "harmed": 0,
                    "left": "CueBins",
                    "lost_trial_seed": 408,
                    "mean_pp": 2.7504960317460316,
                    "person_seed_pp": [
                      [
                        -2.8125,
                        3.75
                      ],
                      [
                        -1.7857142857142858,
                        -4.642857142857143
                      ],
                      [
                        2.5,
                        1.25
                      ],
                      [
                        16.5625,
                        3.4375
                      ],
                      [
                        0.625,
                        0.9375
                      ],
                      [
                        2.5,
                        1.25
                      ],
                      [
                        2.1875,
                        2.5
                      ],
                      [
                        8.75,
                        4.0625
                      ],
                      [
                        2.5,
                        5.9375
                      ]
                    ],
                    "right": "SpreadBins",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      3.90625,
                      2.857142857142857,
                      2.1875,
                      -5.0,
                      0.3125,
                      0.3125,
                      1.40625,
                      0.3125,
                      -0.9375
                    ],
                    "by_seed_pp": [
                      -0.014880952380952352,
                      1.2053571428571428
                    ],
                    "fixed_trial_seed": 416,
                    "harmed": 1,
                    "left": "SpreadBins",
                    "lost_trial_seed": 384,
                    "mean_pp": 0.5952380952380953,
                    "person_seed_pp": [
                      [
                        5.0,
                        2.8125
                      ],
                      [
                        1.4285714285714286,
                        4.285714285714286
                      ],
                      [
                        2.1875,
                        2.1875
                      ],
                      [
                        -9.375,
                        -0.625
                      ],
                      [
                        1.5625,
                        -0.9375
                      ],
                      [
                        0.0,
                        0.625
                      ],
                      [
                        0.625,
                        2.1875
                      ],
                      [
                        -1.875,
                        2.5
                      ],
                      [
                        0.3125,
                        -2.1875
                      ]
                    ],
                    "right": "AllBins",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "AllBins": {
                    "selected": {
                      "gradient_l2": 1.8931875162654452,
                      "train_acc": 0.7962218915343916,
                      "train_loss": 0.4370983596753191,
                      "val_acc": 0.7048671236171236,
                      "val_ce_original": 0.6307739574048254
                    },
                    "selected_epoch_median": 45.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 1.5590689950519139,
                        "train_acc": 0.6289177489177488,
                        "train_loss": 0.637386870858846,
                        "val_acc": 0.5772868566618566,
                        "val_ce_original": 0.6771423627105023
                      },
                      "11-20": {
                        "gradient_l2": 1.6917744894822437,
                        "train_acc": 0.7433833122895623,
                        "train_loss": 0.5233958708964014,
                        "val_acc": 0.6423106060606061,
                        "val_ce_original": 0.649690491788917
                      },
                      "21-30": {
                        "gradient_l2": 1.793415011962255,
                        "train_acc": 0.7738223003848004,
                        "train_loss": 0.4759727807453385,
                        "val_acc": 0.6491994348244348,
                        "val_ce_original": 0.6562340723971526
                      },
                      "81-90": {
                        "gradient_l2": 1.7876493659284378,
                        "train_acc": 0.8277535022847523,
                        "train_loss": 0.3820416376187846,
                        "val_acc": 0.6574990981240981,
                        "val_ce_original": 0.7106834379335244
                      },
                      "91-100": {
                        "gradient_l2": 1.8150090287129086,
                        "train_acc": 0.8327608676046175,
                        "train_loss": 0.3729292574442095,
                        "val_acc": 0.6583089826839826,
                        "val_ce_original": 0.7169009116788705
                      }
                    }
                  },
                  "CueBins": {
                    "selected": {
                      "gradient_l2": 1.2153296371301014,
                      "train_acc": 0.7431246993746993,
                      "train_loss": 0.5060644970447928,
                      "val_acc": 0.7397727272727272,
                      "val_ce_original": 0.5642762747075822
                    },
                    "selected_epoch_median": 50.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 0.9624615859654215,
                        "train_acc": 0.6257804232804234,
                        "train_loss": 0.6409514318792908,
                        "val_acc": 0.6215076358826359,
                        "val_ce_original": 0.6552775644593768
                      },
                      "11-20": {
                        "gradient_l2": 1.0774746025602022,
                        "train_acc": 0.7085977332852332,
                        "train_loss": 0.5618820467977613,
                        "val_acc": 0.6808201058201058,
                        "val_ce_original": 0.6064833066529698
                      },
                      "21-30": {
                        "gradient_l2": 1.1883232977655198,
                        "train_acc": 0.7324093614718614,
                        "train_loss": 0.5320494317456528,
                        "val_acc": 0.6912043049543051,
                        "val_ce_original": 0.596546409610245
                      },
                      "81-90": {
                        "gradient_l2": 1.224145480328136,
                        "train_acc": 0.7797401094276094,
                        "train_loss": 0.458665587855158,
                        "val_acc": 0.6989195526695526,
                        "val_ce_original": 0.5848428041570716
                      },
                      "91-100": {
                        "gradient_l2": 1.2153487198882633,
                        "train_acc": 0.7858964646464646,
                        "train_loss": 0.45190834458779405,
                        "val_acc": 0.7054503367003366,
                        "val_ce_original": 0.5866735384696059
                      }
                    }
                  },
                  "PoolBins": {
                    "selected": {
                      "gradient_l2": 0.8800399965710111,
                      "train_acc": 0.7472154581529581,
                      "train_loss": 0.5100049349444883,
                      "val_acc": 0.6890241702741702,
                      "val_ce_original": 0.6326983587609397
                    },
                    "selected_epoch_median": 84.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 0.5648110325137775,
                        "train_acc": 0.5658946608946609,
                        "train_loss": 0.6790983522931735,
                        "val_acc": 0.5241095478595478,
                        "val_ce_original": 0.6933706285225021
                      },
                      "11-20": {
                        "gradient_l2": 0.6283450572027101,
                        "train_acc": 0.647893743987494,
                        "train_loss": 0.6289694923272839,
                        "val_acc": 0.5770634920634922,
                        "val_ce_original": 0.6748420421448018
                      },
                      "21-30": {
                        "gradient_l2": 0.7509913818703757,
                        "train_acc": 0.6867873677248677,
                        "train_loss": 0.5864216463157423,
                        "val_acc": 0.6077946127946128,
                        "val_ce_original": 0.6563976509703531
                      },
                      "81-90": {
                        "gradient_l2": 1.058210199077924,
                        "train_acc": 0.7531507786195286,
                        "train_loss": 0.5016079166034858,
                        "val_acc": 0.6574726430976432,
                        "val_ce_original": 0.6443387519154283
                      },
                      "91-100": {
                        "gradient_l2": 1.0960249268346363,
                        "train_acc": 0.760592833092833,
                        "train_loss": 0.49388091997415934,
                        "val_acc": 0.6661026936026937,
                        "val_ce_original": 0.6447334389719699
                      }
                    }
                  },
                  "SpreadBins": {
                    "selected": {
                      "gradient_l2": 1.1626002457406786,
                      "train_acc": 0.7676076238576238,
                      "train_loss": 0.4772377926994253,
                      "val_acc": 0.6985389610389611,
                      "val_ce_original": 0.6166872084140778
                    },
                    "selected_epoch_median": 79.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 0.9414578371577791,
                        "train_acc": 0.5625117243867245,
                        "train_loss": 0.6824128103697742,
                        "val_acc": 0.5358387445887445,
                        "val_ce_original": 0.6930699740846951
                      },
                      "11-20": {
                        "gradient_l2": 0.9405977808766894,
                        "train_acc": 0.6621339135401636,
                        "train_loss": 0.6176443129888287,
                        "val_acc": 0.5902525252525253,
                        "val_ce_original": 0.6722831208672788
                      },
                      "21-30": {
                        "gradient_l2": 1.0699044913053515,
                        "train_acc": 0.712274981962482,
                        "train_loss": 0.5580603350919707,
                        "val_acc": 0.6210203222703222,
                        "val_ce_original": 0.6464559168451363
                      },
                      "81-90": {
                        "gradient_l2": 1.314899041586452,
                        "train_acc": 0.7852069805194805,
                        "train_loss": 0.45524988264397337,
                        "val_acc": 0.6608327320827321,
                        "val_ce_original": 0.6399745414654414
                      },
                      "91-100": {
                        "gradient_l2": 1.2868018915255868,
                        "train_acc": 0.7893454635642134,
                        "train_loss": 0.444792709979746,
                        "val_acc": 0.6638014069264069,
                        "val_ce_original": 0.6438317853543494
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 34.29636533084809,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "AllBins": {
                  "accuracy_pp": 73.68303571428572,
                  "kappa": 0.47366071428571427,
                  "macro_f1": 0.7363225281791991,
                  "nll": 0.5348270781184421,
                  "parameters": 2146,
                  "recall": [
                    0.7331845238095237,
                    0.7404761904761906
                  ]
                },
                "CueBins": {
                  "accuracy_pp": 77.02876984126983,
                  "kappa": 0.5405753968253968,
                  "macro_f1": 0.7693234567989289,
                  "nll": 0.459176795719586,
                  "parameters": 1410,
                  "recall": [
                    0.763888888888889,
                    0.776686507936508
                  ]
                },
                "PoolBins": {
                  "accuracy_pp": 74.18154761904762,
                  "kappa": 0.48363095238095244,
                  "macro_f1": 0.7407561038261428,
                  "nll": 0.5148577638677982,
                  "parameters": 1410,
                  "recall": [
                    0.7301091269841268,
                    0.7535218253968253
                  ]
                },
                "SpreadBins": {
                  "accuracy_pp": 74.2782738095238,
                  "kappa": 0.48556547619047613,
                  "macro_f1": 0.7416865586527236,
                  "nll": 0.5127366952964745,
                  "parameters": 1410,
                  "recall": [
                    0.7318948412698412,
                    0.7536706349206349
                  ]
                }
              },
              "support": true
            }
          },
          "disposition": "MULTIDATASET_DEVELOPMENT",
          "equal_dataset_delta_pp": 6.1867559523809526,
          "fit_count": 144,
          "fit_seal_sha256": "68a0a2bc92ef2797a66809c1291ce4e5708f8cd766d08a096d3b6bcb0c70cdf7",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "773703f006dab245ba5478f29bdfa1c3c0ba9b883a9e79583ef4f41cb6973cd8",
            "artifact_manifest_sha256": "f25b73460ea5a9a02227ad7e0d6db2f8afd3fd8743d6be4e0e4850411aa29f5b",
            "contract_sha256": "6c1529d075436e7f67734749072f0c85f037528ea7fd09542aa56d82aaa77dc1",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cocompact_lab10-tx",
            "transfer_bytes": 86111879,
            "verified": true
          },
          "outcome": "SCREEN_POSITIVE",
          "protocol": "co",
          "round_id": "mvcnet-md5-cocompact-v1",
          "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "PoolBins",
              "outer": 0,
              "primary_acc_ties": 16,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 22,
              "task_id": "fit-PoolBins-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "SpreadBins",
              "outer": 1,
              "primary_acc_ties": 20,
              "primary_ce_tiebreaks": 13,
              "primary_epoch": 94,
              "seed": 0,
              "source_only_shadow_epoch": 93,
              "task_id": "fit-SpreadBins-BNCI2014004-seed0-outer1"
            },
            {
              "arm": "AllBins",
              "outer": 1,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 46,
              "seed": 0,
              "source_only_shadow_epoch": 35,
              "task_id": "fit-AllBins-BNCI2014004-seed0-outer1"
            },
            {
              "arm": "PoolBins",
              "outer": 2,
              "primary_acc_ties": 15,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 87,
              "seed": 0,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-PoolBins-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "PoolBins",
              "outer": 5,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 39,
              "seed": 0,
              "source_only_shadow_epoch": 30,
              "task_id": "fit-PoolBins-BNCI2014004-seed0-outer5"
            },
            {
              "arm": "SpreadBins",
              "outer": 6,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 30,
              "seed": 0,
              "source_only_shadow_epoch": 47,
              "task_id": "fit-SpreadBins-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "PoolBins",
              "outer": 6,
              "primary_acc_ties": 36,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 43,
              "seed": 0,
              "source_only_shadow_epoch": 62,
              "task_id": "fit-PoolBins-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "CueBins",
              "outer": 6,
              "primary_acc_ties": 13,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 54,
              "seed": 0,
              "source_only_shadow_epoch": 55,
              "task_id": "fit-CueBins-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "PoolBins",
              "outer": 8,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 82,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-PoolBins-BNCI2014004-seed0-outer8"
            },
            {
              "arm": "PoolBins",
              "outer": 1,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 29,
              "task_id": "fit-PoolBins-BNCI2014004-seed1-outer1"
            },
            {
              "arm": "AllBins",
              "outer": 2,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 93,
              "seed": 1,
              "source_only_shadow_epoch": 90,
              "task_id": "fit-AllBins-BNCI2014004-seed1-outer2"
            },
            {
              "arm": "PoolBins",
              "outer": 3,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 86,
              "seed": 1,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-PoolBins-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "CueBins",
              "outer": 4,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 46,
              "seed": 1,
              "source_only_shadow_epoch": 45,
              "task_id": "fit-CueBins-BNCI2014004-seed1-outer4"
            },
            {
              "arm": "CueBins",
              "outer": 5,
              "primary_acc_ties": 32,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 74,
              "seed": 1,
              "source_only_shadow_epoch": 75,
              "task_id": "fit-CueBins-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "PoolBins",
              "outer": 5,
              "primary_acc_ties": 27,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 63,
              "seed": 1,
              "source_only_shadow_epoch": 65,
              "task_id": "fit-PoolBins-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "CueBins",
              "outer": 6,
              "primary_acc_ties": 39,
              "primary_ce_tiebreaks": 13,
              "primary_epoch": 100,
              "seed": 1,
              "source_only_shadow_epoch": 90,
              "task_id": "fit-CueBins-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "AllBins",
              "outer": 6,
              "primary_acc_ties": 33,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 90,
              "seed": 1,
              "source_only_shadow_epoch": 89,
              "task_id": "fit-AllBins-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "PoolBins",
              "outer": 6,
              "primary_acc_ties": 28,
              "primary_ce_tiebreaks": 13,
              "primary_epoch": 52,
              "seed": 1,
              "source_only_shadow_epoch": 36,
              "task_id": "fit-PoolBins-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "PoolBins",
              "outer": 7,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 98,
              "seed": 1,
              "source_only_shadow_epoch": 97,
              "task_id": "fit-PoolBins-BNCI2014004-seed1-outer7"
            }
          ],
          "supporting_datasets": 2,
          "transaction_id": "2026-12-30_mvcnet_cocompact_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "MULTIDATASET_DEVELOPMENT",
        "round_id": "mvcnet-md5-cocompact-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cocompact-v1",
      "closing_run": {
        "analysis_receipt_sha256": "773703f006dab245ba5478f29bdfa1c3c0ba9b883a9e79583ef4f41cb6973cd8",
        "artifact_manifest_sha256": "f25b73460ea5a9a02227ad7e0d6db2f8afd3fd8743d6be4e0e4850411aa29f5b",
        "contract_sha256": "6c1529d075436e7f67734749072f0c85f037528ea7fd09542aa56d82aaa77dc1",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_cocompact_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_cocompact_lab10-tx",
        "transfer_bytes": 86111879,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "New 24h authorization from 2026-12-30 20:38+08, after R154. First question CO 001/004 cue-matched joint views and detail with 8 frozen arms. Inclusive budget from 20:38+08 to 08:38+08 all waits, no admissions after 07:08+08. Charge earlier prep independently and all subsequent work to the delegation clock. No agy, new cohort or Claim."
    },
    {
      "campaign_id": "mvcnet-cuejoint-v5-20261230",
      "closed_at": "2026-12-30T15:23:50.306011+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "762a4120fb6db2e6c3542a5c77af4d9aaa408b26d2a796f4d67e2bbbf8596cef",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuejoint-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuejoint-v1",
          "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1",
          "sha256": "841c27219c278b2b07134e3af31dc1023878800463782dc2984f9540f812c738"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cuejoint-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuejoint-v1",
      "closing_run": {
        "analysis_receipt_sha256": "e3bfaadc5de67c502d62536a93974e09da16310733c295f96367301120bdb8c3",
        "artifact_manifest_sha256": "88f1fd7ebc421e4dc14b143f287157d3d42f23344ff0eace3778340632a5bf64",
        "contract_sha256": "3f14a0fffe078472d64742ca2252422c9a6d1dcf6f84843a4ecb191f5c7c29ae",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_cuejoint_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_cuejoint_lab10-tx",
        "transfer_bytes": 143923023,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized 24h delegation from 2026-12-30 20:38 Beijing. R155 already closed on V5.0. V5.1 new CO competition on cue-locked 001/004. R156 fixed 5x2x18 experiments plus qualification. Inclusive subclock since 23:00 through 12-31 15:00 Beijing, no admissions after 13:00. Prior work and all waits count. Lab10 personal DataSpace only. No agy, new cohort or formal claim."
    },
    {
      "campaign_id": "mvcnet-cuepeer-v51-20261230",
      "closed_at": "2026-12-30T16:32:49.478367+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "58fef6b697a2a224ab38fd8e7d168334f191ac1fa7303bdff58cffa75f944d71",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuepeer-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuepeer-v1",
          "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1",
          "sha256": "80930ea5aa023f00662af38b81aa1381d4a2e29455c95b2debe9e9d1f7ff7d33"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cuepeer-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuepeer-v1",
      "closing_run": {
        "analysis_receipt_sha256": "a1f6ff527b6d88e40957dfc0902580ae626286b1e7e64705c5cad9a8fbe70284",
        "artifact_manifest_sha256": "e7abe18d9dd121cbf69d16be7d8ad611d72e3904551db82479317685f5bf7ad8",
        "contract_sha256": "b88b09d5156527d443eec15b9e1cd5f1a15f56ad05fed04078128c6509030ce8",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_cuepeer_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_cuepeer_lab10-tx",
        "transfer_bytes": 199770949,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized cumulative 24 hours from Dec 30 20:38 Beijing. R156 closed NO_SIGNAL and RISK_STOP on V5.1. R157 cross the two recipes on existing cue-aligned 001/004 CO. One question with 10 qualifications and 180 fits plus cold replay. Inclusive subclock from Dec 31 00:14 to 16:14, no new admissions after 14:14. All waits and earlier costs retained. Lab10 DataSpace/lzx only, agy paused, no new cohort or formal Claim."
    },
    {
      "campaign_id": "mvcnet-cuecross-v51-20261231",
      "closed_at": "2026-12-30T18:11:56.050778+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "341c6abda14686f7feafe4f989b066aaf640077d85c0655c525a77f93bab0b83",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuecross-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuecross-v1",
          "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1",
          "sha256": "fd2d1c46e1a55568960780fef27cae588d0372920ac81005107c7d2e0a0ecc6f"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cuecross-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuecross-v1",
      "closing_run": {
        "analysis_receipt_sha256": "fb7b3918767af0511be6993632136eba3ee614b427d89e21461d722b8e0f06aa",
        "artifact_manifest_sha256": "48f2c1948f1f93ed507dcb978b7d28a8d43c95625e3e07b858a4a251109fede4",
        "contract_sha256": "fc03f3b72893a2b3681549bc2d467536103217ce8445b873163500f805865c49",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_cuecross_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_cuecross_lab10-tx",
        "transfer_bytes": 199722791,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized cumulative 24 hours from Dec 30 20:38 Beijing. R157 closed NO_SIGNAL and RISK_STOP on V5.1. R158 test the timing of within-class exchange on existing cue-aligned 001/004 CO. One question with 10 qualifications and 180 fits plus cold replay. Inclusive subclock from Dec 31 01:54:23 to 17:54:23, no new admissions after 15:54:23. All waits and earlier costs retained. Lab10 DataSpace/lzx only, agy paused, no new cohort or formal Claim."
    },
    {
      "campaign_id": "mvcnet-cuetoken-v51-20261231",
      "closed_at": "2026-12-30T19:50:41.836619+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "01073018923fb68c2150e204fd9c3d5ee8594a7bada2f04ab0a7a6f77deb88e8",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuetoken-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuetoken-v1",
          "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1",
          "sha256": "ce460a44f4a827d96d1fb892ebae1cd9a57050d54bde1cec0ddaa16b8e2bc9ad"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cuetoken-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuetoken-v1",
      "closing_run": {
        "analysis_receipt_sha256": "1f594bac6cb654c5183b65d1e0fa3a9a09b35ee04aae0ac8c884628a426f064d",
        "artifact_manifest_sha256": "504b8d3e09414a5d181b54fc8784b3a36037b62951f55234fd65346f6f17060b",
        "contract_sha256": "a59589d1cc8b542f7fff613ce7870d1e3c1203e4d10b0502d44fa36ccfb3eab7",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_cuetoken_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_cuetoken_lab10-tx",
        "transfer_bytes": 199833526,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized cumulative 24 hours from Dec 30 20:38 Beijing. R158 closed NO_SIGNAL and RISK_STOP on V5.1. R159 test observed within-source log power shifts in auxiliary views on existing cue-aligned 001/004 CO. One question with 10 qualifications and 180 fits plus cold replay. Inclusive subclock from Dec 31 03:34:46 to 19:34:46, no new admissions after 17:34:46. All waits and earlier costs retained. Lab10 DataSpace/lzx only, agy paused, no new cohort or formal Claim."
    },
    {
      "campaign_id": "mvcnet-cueband-v51-20261231",
      "closed_at": "2026-12-30T21:36:10.199372+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "354af090451702a803fec29f330d51023d4d168c7a217f47ff743521acdd1ce4",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueband-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueband-v1",
          "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1",
          "sha256": "13e29dd096ce83bb6aa2edb1d4ed20ea96aef5ae40c328f7bf55e8eca11c7d94"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cueband-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cueband-v1",
      "closing_run": {
        "analysis_receipt_sha256": "a949af1bf97c37d057cc60dd920c173b399e28da5bc142415de459db79449b1d",
        "artifact_manifest_sha256": "d3d85e7c5253c6b8b471c573bf413160fd0e8842965d8b1f9ef7a8f2ea3129d7",
        "contract_sha256": "7d9afc0574555858aab9d6c7e7146b15f11f2d9b0329eefda888e263551cb0a5",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_cueband_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_cueband_lab10-tx",
        "transfer_bytes": 200344125,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized cumulative 24 hours from Dec 30 20:38 Beijing. R159 closed NO_SIGNAL and RISK_STOP on V5.1. R160 tests a four-input allocation between two compact encoders under one source checkpoint on existing cue-aligned 001/004 CO. One question with 10 qualifications and 180 fits plus cold replay. Inclusive subclock from Dec 31 05:18:47 to 19:18:47, no new admissions after 17:18:47. All waits and earlier costs retained. Lab10 DataSpace/lzx only, agy paused, no new cohort or formal Claim."
    },
    {
      "campaign_id": "mvcnet-cuepair-v51-20261231",
      "closed_at": "2026-12-30T22:50:59.248071+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "eac8ce91ebf272cd14429b6040e8c65280b1294642b196b6c2a40ac41179bc95",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuepair-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuepair-v1",
          "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1",
          "sha256": "1d86b1a45edd9c055dbab2a9f54502d269b74bb275f54067670ad6317635e366"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cuepair-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuepair-v1",
      "closing_run": {
        "analysis_receipt_sha256": "caa9646a71a951691f402cb00cccc510cfbc391f0cac9a6c3527679942a40fde",
        "artifact_manifest_sha256": "7710da9679f5f122832d709bf5d21d7655dcf7a8f79dd3bd49bff7a002548d12",
        "contract_sha256": "34fed36dc27e4f5973a337a0bc45637ed69b2f4b9c95ee39b632f5c9619efc36",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_cuepair_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_cuepair_lab10-tx",
        "transfer_bytes": 224379491,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized cumulative 24 hours from Dec 30 20:38 Beijing. R160 closed NO_SIGNAL and INSUFFICIENT_JOINT_SUPPORT on V5.1. After reappraisal R161 tests whether unchanged Split preserves accuracy on both exposed cue-aligned 001/004 CO datasets with at most half the training parameters of a contemporary two-layer TCFormer adaptation. Four qualifications and 72 fits plus cold replay. Inclusive question clock Dec 31 06:32:08 to 19:32:08, no new admissions after 17:32:08. All waits and earlier costs retained. Lab10 DataSpace/lzx only, agy paused, no new cohort or formal Claim."
    },
    {
      "campaign_id": "mvcnet-cuerival-v51-20261231",
      "closed_at": "2026-12-31T03:22:36.471363+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "049270a078be3b2a5998b3d378942d941caa3a8806eea75379d20c9997b8e4e9",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuerival-v1-cost1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuerival-v1-cost1",
          "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1",
          "sha256": "3831cf82fc046783483eb43179e24373632a94bd1bb9348296eb59d4c48ad86e"
        },
        "next_training_authorized": false,
        "reason": "PARAMETER_OR_RETENTION_TARGET_MISSED",
        "round_id": "mvcnet-md5-cuerival-v1-cost1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuerival-v1-cost1",
      "closing_run": {
        "analysis_receipt_sha256": "2e3f47cb35c3c720dbf14df869bbfd30a943d8876eb27e1899563d30f4dde746",
        "artifact_manifest_sha256": "3c025bd466f7ecd3eb02437703f0bbd39e2079e1b1efd091d80725e5fb87a48c",
        "contract_sha256": "79139e1cbbb6ab91a809834af114eb9d707b7c9b003c44f979bdab88b1ed1c4c",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-tx",
        "transfer_bytes": 86172826,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized cumulative 24 hours from Dec 30 20:38 Beijing through Dec 31 20:38. R162 closed NO_SIGNAL on V5.1. R163 is one exposed two-dataset CO comparison of joint gain, two compact ablations and two whole methods. All preparation and costs since 10:55:02 included, end by 19:55:02 Beijing. No agy, new queue, independent cohort or Claim."
    },
    {
      "campaign_id": "mvcnet-cuegain-v51-20261231",
      "closed_at": "2026-12-31T04:48:35.326195+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "dfd2dfac458d9e6c6c950a242bce5f777788db9a53c6d8482ffcd6c8d226052d",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuegain-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuegain-v1",
          "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1",
          "sha256": "2d1e2c5790dfbd25d197db070d791fbe3dabbb67493210af7f0ca5a87db14958"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cuegain-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuegain-v1",
      "closing_run": {
        "analysis_receipt_sha256": "9d71f1e17ed2843f08bc9260adadd8314f1b2a257ff00f4d83e5ab0bb0ec8be1",
        "artifact_manifest_sha256": "bc36ba09970484ce25a7a1982b70fd50affcc6f6e294a36b75473c8007eb44b7",
        "contract_sha256": "bd3ae4c762e9f8f518962d6def7c503695b4744c14db212f1420ce290adc8b53",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_cuegain_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_cuegain_lab10-tx",
        "transfer_bytes": 199893560,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized all-in 24 hours from Dec 30 20:38 Beijing until Dec 31 20:38. R163 closed NO_SIGNAL on V5.1. R164 is a single comparison of local evidence regularization on an intact compact temporal network to two compact whole methods, with two auxiliary controls. Exposed cross-session 001 and 004 only. Count all preparation since 12:18:42 including waits, end by 20:18:42. No agy, new queue, independent cohort or Claim."
    },
    {
      "campaign_id": "mvcnet-cuemarg-v51-20261231",
      "closed_at": "2026-12-31T08:29:58.959332+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "f17515ca496a50a90ddca8fafdca0f54b8d5823862dd495cc7e24db2ad466d0d",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuemarg-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuemarg-v1",
          "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1",
          "sha256": "614b8b288a4ffeeed64fff0a15fe826a1a0b266aa07214eb517368bf7e33c343"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cuemarg-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuemarg-v1",
      "closing_run": {
        "analysis_receipt_sha256": "573d881e7dd96df20fd0961abcea98cf746a9c37ba943f6dae53eea868049b03",
        "artifact_manifest_sha256": "d75e815f99a31fb050d4db41165e694e851c70dc28fd0e08abb09df382a86afa",
        "contract_sha256": "192456f56954a8cfe0616b951c39cd9d1a93ff248a08d0b9cb4aa79af544899f",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_cuemarg_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_cuemarg_lab10-tx",
        "transfer_bytes": 218357373,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-approved 24 h from 2026-12-30 20:38 Beijing. Prior R164 NO_SIGNAL. One new question comparing factorized training scores of the original Lean decoder with original CE, matched whole donor and descriptive sampled recombination, exposed 001 004 CO only. Started 16:00:05 incl. prior closeout. Absolute guard 20:30:05 and overall stop Dec 31 20:38 incl. waits. Lab10 DataSpace/lzx only. No new cohort or claim. agy paused."
    },
    {
      "campaign_id": "mvcnet-cuevote-v51-20261231",
      "closed_at": "2026-12-31T10:52:08.190404+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "40af4d4aef9452db06586f68b6076983844dd6a8572f8040c9a1224ed7531cb6",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuevote-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuevote-v1",
          "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1",
          "sha256": "cb0cd3927678ce85b2eb086cfc8532644d0e6ba3f8458704bacfe7d22e71082c"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cuevote-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuevote-v1",
      "closing_run": {
        "analysis_receipt_sha256": "59e7d00d279b95882ae1708cd378312b358dcfc42b3e3758154df6f209bc9e4e",
        "artifact_manifest_sha256": "5d4179bb6f93bcc7103cc7e4f11a85553097cd81ec609fbba9ae39bfaf224220",
        "contract_sha256": "34159d65e060c72ece0c9eee7d66f938ebcd03ef6944ca6dc86733c9fde69d7b",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_cuevote_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_cuevote_lab10-tx",
        "transfer_bytes": 216637687,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Authorized 24h until 2026-12-31 20:38 Beijing including prior work, preparation and all waits. R165 NO_SIGNAL. One new equal-group test of time alignment under the same four-view decoder, both arms new. Exposed 001 004 CO only. Lab10 DataSpace/lzx only. Stricter guard 18:32:21 to 20:35:21 incl. prior closeout overlap. No claim or new cohort. agy paused."
    },
    {
      "campaign_id": "mvcnet-cuegrid-v51-20261231",
      "closed_at": "2027-01-01T03:56:30.510858+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "b12ef31c9e750f86db54d342fa1d0a2bb459cc3efd9fc04b87e4c7729ae2a64a",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuegrid-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuegrid-v1",
          "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1",
          "sha256": "244892ec161f62461bb549874c35dcda97fec109a49d024336da6db339041931"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cuegrid-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuegrid-v1",
      "closing_run": {
        "analysis_receipt_sha256": "692d87a542ba4b1588eb02b482f92cb124467440c9cea625c4f0f3fab72fffe0",
        "artifact_manifest_sha256": "8e151e9444e6340cc0f3bfadefff7b355a52a188c6975cbaa2366710d28f591e",
        "contract_sha256": "45cea1b2cabc7d20b6323a088f34f2a84c1c02cc137bf2385594d45cb5ed0b06",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-31_mvcnet_gridclock_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-31_mvcnet_gridclock_lab10-tx",
        "transfer_bytes": 108395992,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Explicit autonomy for 24h through Jan 1 22:45:58 Beijing, counting prior work, recovery, all waits and closeout. R166 completed by frozen rule, NO_SIGNAL. R167 is one question on ordinary waveform and balanced readout recombination vs the analytic auxiliary. Exposed 001 + 004 CO. No claim, no new cohort, agy paused. Lab10 DataSpace/lzx only. All-in question 11:40:42 to 17:10:42 including earlier preparation. One verified technical retry under original settings only when no eligible output exists."
    },
    {
      "campaign_id": "mvcnet-cueremix-v51-20270101",
      "closed_at": "2027-01-01T05:10:47.678775+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "cce816d610cec6c4c31bffbed6d310722d8b80480ceb079365132978c42b4fa8",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueremix-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueremix-v1",
          "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1",
          "sha256": "4d9e0a8cffdfda6e7f744dafcae0caaa935dabd5fd1e4bd9d2b093a72ffc592a"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cueremix-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cueremix-v1",
      "closing_run": {
        "analysis_receipt_sha256": "d09458e2981f04f52bd417227dc483b8c00a3b21c8621828beb065739d8d71b2",
        "artifact_manifest_sha256": "bb4a772852736b97d88c219b93171f405cb009fc70990ed1917a6412d8723ddf",
        "contract_sha256": "1535caf01663471cf8643c9858a65ee959026673b9e069d53e770323febdb8d8",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2027-01-01_mvcnet_cueremix_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2027-01-01_mvcnet_cueremix_lab10-tx",
        "transfer_bytes": 162582368,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Explicit autonomy for 24h through Jan 1 22:45:58 Beijing, counting prior work, recovery, all waits and closeout. R167 completed by frozen rule, NO_SIGNAL. R168 is one question on the value of per-view normalization in the four-cell matched test. Exposed 001 + 004 CO. No claim, no new cohort, agy paused. Lab10 DataSpace/lzx only. All-in question 12:49:29 to 18:19:29 including earlier preparation. One verified technical retry under original settings only when no eligible output exists."
    },
    {
      "campaign_id": "mvcnet-cueview-v51-20270101",
      "closed_at": "2027-01-01T06:33:22.510562+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "SCREEN_POSITIVE",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "32875de388741e922ccd1b73f1c7ea89d8bcb8eef76923625fb13c378eb4df1a",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueview-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueview-v1",
          "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1",
          "sha256": "1d64684fba7de5255920275618a08dae239205d9c76f08c8850a7d9d7939ed3e"
        },
        "next_training_authorized": false,
        "reason": "MULTIDATASET_DEVELOPMENT",
        "round_id": "mvcnet-md5-cueview-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cueview-v1",
      "closing_run": {
        "analysis_receipt_sha256": "f5e0f7d4bd42c1e0a7247937d26195e45186eb9fca757e957a02ab6c315fbe2d",
        "artifact_manifest_sha256": "0ea904baed59c1a2e5321693d12f08b35467d55738d9304ec3f98e08375e06eb",
        "contract_sha256": "40166863254c58844da3c0454626d8e8a9111dfb795a407dddbacd99ae3e33cf",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2027-01-01_mvcnet_cueview_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2027-01-01_mvcnet_cueview_lab10-tx",
        "transfer_bytes": 216658874,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Explicit autonomy for 24h through Jan 1 22:45:58 Beijing, counting prior work, recovery, all waits and closeout. R168 completed by frozen rule, SCREEN_POSITIVE in development. R169 is one raw-only EEGNet transport test of the same bound vs CE and waveform recombination. Exposed 001 + 004 CO. No claim, no new cohort, agy paused. Lab10 DataSpace/lzx only. All-in question 14:19:38 to 19:49:38 including earlier preparation. One verified technical retry under original settings only when no eligible output exists."
    },
    {
      "campaign_id": "mvcnet-cuehead-v51-20270101",
      "closed_at": "2027-01-01T07:33:18.959767+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "163aecd64b7905e360d6b305f3d2948d583b0370a0fd9acbdf3eb12eec2c734e",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuehead-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuehead-v1",
          "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1",
          "sha256": "60f3808f49389252093790af84cc53e91242c8a9a0dc8253767d530c5b78b9bb"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cuehead-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuehead-v1",
      "closing_run": {
        "analysis_receipt_sha256": "2371938a8b6275d3c2e3da09f57d4b2fae0e1ffc2938d4f0ba8cd4c6c5dafd94",
        "artifact_manifest_sha256": "53c311a630bb099cfb2af7f34a2cf9f9fdb304e1ac89954dec49e620745b95f7",
        "contract_sha256": "624d5552c1c19f9552345ae37ee0234d65b106b27222ec727b203451b0ef5727",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2027-01-01_mvcnet_cuehead_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2027-01-01_mvcnet_cuehead_lab10-tx",
        "transfer_bytes": 130083186,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User grants autonomous serial development within 24 hours through 2027-01-01 22:45:58 Beijing, including prior work, recovery, queue and closeout. R169 registered NO_SIGNAL on exposed 001/004 CO. R170 compares empirical grouped margins with equally allocated total margins and a grouped quadratic approximation under the same Lean graph. Same two seeds only, no new cohort or claim, agy paused. Lab10 DataSpace/lzx only. All-in 15:22:46 to 20:52:46 including planning. One verified technical first-failure retry only with no eligible artifact and no setting changes."
    },
    {
      "campaign_id": "mvcnet-cuemoment-v51-20270101",
      "closed_at": "2027-01-01T08:41:20.541195+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "c78402f36fd12375a6ac6eb159c6c2996bbca07f9f8af80676d814b8405e39db",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuemoment-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuemoment-v1",
          "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1",
          "sha256": "2af0472aa650ba74aacd0c452acae9f7f0f1c5bc0c9550122851671706f45347"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cuemoment-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuemoment-v1",
      "closing_run": {
        "analysis_receipt_sha256": "068d8fcbeffd16999af5bf320a2ad1be575432259ba2ca0b4fb07ad2c1a5d85b",
        "artifact_manifest_sha256": "6d74c3a4a7dc0bfc4e5919c3c91d4316f789d200017e9d8582b68f2c125d57b1",
        "contract_sha256": "b8ef9e65753c59af5a064c97eeae0ba143db450f9627a32ca0d6e06c262d54ed",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2027-01-01_mvcnet_cuemoment_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2027-01-01_mvcnet_cuemoment_lab10-tx",
        "transfer_bytes": 162729748,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User grants autonomous serial development within 24 hours through 2027-01-01 22:45:58 Beijing, including prior work, recovery, queue and closeout. R170 registered NO_SIGNAL on exposed 001/004 CO. R171 compares full multiview Factor with single encoding RawFactor and RawCE on the same Lean graph with four dropout draws. Same two seeds only, no new cohort or claim, agy paused. Lab10 DataSpace/lzx only. All-in 16:31:45 to 22:01:45 including planning. One verified technical first-failure retry only with no eligible artifact and no setting changes."
    },
    {
      "campaign_id": "mvcnet-cuesingle-v51-20270101",
      "closed_at": "2027-01-01T10:04:03.395026+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "SCREEN_POSITIVE",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "25207f4ca5bd4ca8afab4102fc64e4d2cab97ec676c3fb9f120bab5ecb11b30d",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuesingle-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuesingle-v1",
          "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1",
          "sha256": "fa2af4d665d8f5b89c560a199aecdb59cf6555f8e9ac52d6b9f49ccf65a88ac0"
        },
        "next_training_authorized": false,
        "reason": "MULTIDATASET_DEVELOPMENT",
        "round_id": "mvcnet-md5-cuesingle-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cuesingle-v1",
      "closing_run": {
        "analysis_receipt_sha256": "b452dfb2a6050ab499b4ff82afb23def9a7a4e34d8e5013a30bf5ae10154b7c1",
        "artifact_manifest_sha256": "1d76aa5384759b45c19709bc26f00301623c42fd11c9f50e1e10c61c2b89a369",
        "contract_sha256": "8cddf6b510fc75c652f70a25db0b1d4e974a184b21f7a852e23689a28a456888",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2027-01-01_mvcnet_cuesingle_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2027-01-01_mvcnet_cuesingle_lab10-tx",
        "transfer_bytes": 162800253,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User grants autonomous serial development within 24 hours through 2027-01-01 22:45:58 Beijing, including prior work, recovery, queue and closeout. R171 closed with the existing full reference. R172 asks if the Short graph preserves Factor accuracy on exposed CO 001 and 004 against both full and direct width reduction under the same local loss. Same two seeds only, no new cohort or claim, agy paused. Lab10 DataSpace/lzx only. All-in 17:55:01 to 22:25:01 including planning. One verified technical first-failure retry only with no eligible artifact and no setting changes."
    },
    {
      "campaign_id": "mvcnet-cueshort-v51-20270101",
      "closed_at": "2027-01-01T11:53:48.954121+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "322532a29ad8f6343d8be2c146df9e9f50254fa704a956203b10c1db664a444d",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueshort-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueshort-v1",
          "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1",
          "sha256": "0113930db37c2a079cb31a067b86f6cfed4fe93d15bc8d44f9f7b631381c58c3"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cueshort-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cueshort-v1",
      "closing_run": {
        "analysis_receipt_sha256": "6283e8989812dbd20ebe7eb444b71a284b4b42ca57055fcbaf58be6e3cd11548",
        "artifact_manifest_sha256": "af473a99541b8e7c2975c3361cffa42c3d648caafe830689c77a2196d7744a20",
        "contract_sha256": "36c66fcfb273263a15e5063dc0ebafa104996f151607d29b4ec15e4fe5f0289a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2027-01-01_mvcnet_cueshort_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2027-01-01_mvcnet_cueshort_lab10-tx",
        "transfer_bytes": 162471903,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User grants autonomous serial development within 24 hours through 2027-01-01 22:45:58 Beijing, including prior work, recovery, queue and closeout. R172 compression closed NO_SIGNAL. R173 tests whether the original full Factor target adds to both allocation controls on exposed cue 001 and 004 CO with the same two seeds. No new cohort or claim, agy paused. Lab10 DataSpace/lzx only. All-in 19:39:44 to 22:39:44 including planning. Only one verified technical first-failure retry without an eligible artifact at unchanged settings."
    },
    {
      "campaign_id": "mvcnet-cueparts-v51-20270101",
      "closed_at": "2027-01-01T14:55:24.525226+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_v5_journal": {
          "analysis_input_sha256": "6341819469eb5fdcaa8d9e9887baef1e2d6ddd094e27b5bd315d9403ea1f45f7",
          "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueparts-v1_decision.yaml",
          "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueparts-v1",
          "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1",
          "sha256": "6a77ec170aea84d2bf4911eb29c2f03c2ad0a8558dae0903c8e88f4c592b0956"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cueparts-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cueparts-v1",
      "closing_run": {
        "analysis_receipt_sha256": "2dc6477c4f05981e3ae989dbd402d3c551174baef009a1a5cb003f85fb96a1c2",
        "artifact_manifest_sha256": "9b9a333ffecf863df713ad591efef8b3add993e3a2ef4a8138e26fa8cf4cb539",
        "contract_sha256": "f545968c45704e442ce2d5f1b3aa7d73b9201422f045af76f5efdf631d64df7d",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2027-01-01_mvcnet_cueparts_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2027-01-01_mvcnet_cueparts_lab10-tx",
        "transfer_bytes": 162664396,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Fresh explicit grant from 2027-01-01 22:13 Beijing to Jan 2 22:13 including preparation, recovery, waits and close. Earlier absolute guards apply. R173 closed. R174 only, unchanged Factor, two matched and two existing reference recipes, exposed 001/004 cue 4s CO, seeds 2 3 4. One verified no-valid-product technical retry only. Lab10 DataSpace/lzx. No additional cohort, queue or Claim. One agy design objection received and dispositioned, all other external review paused."
    }
  ],
  "campaign": {
    "allowed_transitions": [
      "SCREEN_NEW"
    ],
    "authorization_reason": "Fresh explicit grant from 2027-01-01 22:13 Beijing to Jan 2 22:13 including preparation, recovery, waits and close. Earlier absolute guards apply. R173 closed. R174 only, unchanged Factor, two matched and two existing reference recipes, exposed 001/004 cue 4s CO, seeds 2 3 4. One verified no-valid-product technical retry only. Lab10 DataSpace/lzx. No additional cohort, queue or Claim. One agy design objection received and dispositioned, all other external review paused.",
    "campaign_id": "mvcnet-cuescale-v51-20270101",
    "compact_mvcnet_v5_history": true,
    "continuation_policy_version": "evidence_to_design_v1",
    "decision_policy": "stop_at_positive",
    "execution_authorization": {
      "allowed_operations": [
        "upload",
        "launch",
        "probe",
        "fetch",
        "intake"
      ],
      "allowed_transitions": [
        "SCREEN_NEW"
      ],
      "authorization_ref": "ai4s/programs/mvcnet/research/lean_factor_20261231/performance/AUTHORIZATION.md",
      "campaign_id": "mvcnet-cuescale-v51-20270101",
      "executor_id": "lab10",
      "recorded_at": "2027-01-01T14:55:55.740316+00:00",
      "research_scope": {
        "allow_new_module": false,
        "allowed_module_ids": [
          "mvcnet.v51.cue4.scale"
        ],
        "allowed_stages": [
          "full"
        ],
        "data_scope_id": "mvcnet-cue4-co-exposed-001-004-v5",
        "question_id": "mvcnet-cue4-co-scale"
      },
      "source_sha256": "5101deb13dea13bdeb489e6dd88a0330df7a40f8d27d9de54759f4709a7289dc"
    },
    "extensions": [
      {
        "additional_hours": 12.0,
        "authorized_at": "2027-01-01T15:55:25.338043+00:00",
        "budget_argument_semantics": "night_budget_hours is the new cumulative campaign total, not an increment",
        "new_max_rounds": 1,
        "new_night_budget_hours": 36.0,
        "previous_max_rounds": 1,
        "previous_night_budget_hours": 24.0,
        "reason": "Explicit 36h cumulative R174 technical repair only through 2027-01-03 10:13 +08 from 2027-01-01 22:13 +08 incl waits and costs, CPU-only recheck of 10 measurements, no GPU qualification, keep 5 arms and 2 datasets seeds2-4. ai4s/programs/mvcnet/research/lean_factor_20261231/performance_cost/EXTENSION.md sha256 3cbbd7781fe3be871f3d499ede5ee31d7e3e0afe5c6b39c855f6116aa3ab981c"
      }
    ],
    "governance_chain_id": "mvcnet-transaction-v5.1",
    "invalid_behavior": "fail_closed_without_advancing",
    "positive_signal_behavior": "pause_for_human_review",
    "purpose": "user-authorized bounded AI4S campaign",
    "queue_accounting": {
      "2027-01-01_mvcnet_cuescale_lab10-full-w1": {
        "contract_sha256": "6289806153ff185531f93b471b048fe4f2c632d4cc0f24c33279f17a4237cff9",
        "queue_seconds": 29.011062622070312,
        "run_id": "2027-01-01_mvcnet_cuescale_lab10-full-w1",
        "transaction_id": "2027-01-01_mvcnet_cuescale_lab10-tx"
      },
      "2027-01-01_mvcnet_cuescale_lab10_cost1-full-w1": {
        "contract_sha256": "6dbf4a8b93f6a74d15252481f5d64813ae7157bdc9d9cdeeaa4d311d2a47935f",
        "queue_seconds": 0.7938232421875,
        "run_id": "2027-01-01_mvcnet_cuescale_lab10_cost1-full-w1",
        "transaction_id": "2027-01-01_mvcnet_cuescale_lab10_cost1-tx"
      }
    },
    "round_decisions": [],
    "started_at": "2027-01-01T14:55:25.096300+00:00"
  },
  "capacity_rollover_history": [
    {
      "budget_settlement_sha256": "37e031bed599a289971c210a481e1df6cbe70fdcf31d4df91619b3f61c218a73",
      "check_dispatch_count": 270,
      "kind": "verified_gpu10_operational_rollover",
      "parent_proof_path": "_work\\s8_loso_extension_20261118\\gpu10\\parent_drain.json",
      "parent_proof_sha256": "d17ed03163af590acfba53d81042b8078ec6c291ac9ed86ce754ea4875e4475a",
      "parent_round_id": "mvcnet-acm-s8-loso-extension",
      "parent_run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-bundle",
        "dispatch_status": "PENDING_UPLOAD",
        "estimated_training_hours": 38.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T01:40:06.100887+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T01:40:22.754995+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T01:40:25.399837+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1"
            }
          }
        ]
      },
      "parent_run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1",
      "recorded_at": "2026-11-18T02:34:31.123085+00:00",
      "reused_fit_count": 22,
      "terminal_ledger_sha256": "a6eec4b365437c7364e1382d67c551379c722368b40e2a8e757eddc91a83e1ec",
      "unstarted_fit_count": 248
    },
    {
      "budget_settlement_sha256": "04cfa06dc08ee24d32507e85f6f2999a4be38a6932d1199c44f548d82bd1ba80",
      "check_dispatch_count": 270,
      "kind": "verified_gpu10_operational_rollover",
      "parent_proof_path": "_work\\s8_loso_extension_20261118\\gpu10\\parent_drain.json",
      "parent_proof_sha256": "d17ed03163af590acfba53d81042b8078ec6c291ac9ed86ce754ea4875e4475a",
      "parent_round_id": "mvcnet-acm-s8-loso-extension-gpu10",
      "parent_run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-bundle",
        "capacity_rollover_of": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1",
        "dispatch_status": "PENDING_UPLOAD",
        "dispatch_units": 518,
        "estimated_training_hours": 37.582,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T02:34:31.123085+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension-gpu10",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T02:34:41.114743+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T02:34:44.473669+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-full-w1"
            }
          }
        ]
      },
      "parent_run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1",
      "recorded_at": "2026-11-18T02:40:48.348463+00:00",
      "reused_fit_count": 22,
      "terminal_ledger_sha256": "a6eec4b365437c7364e1382d67c551379c722368b40e2a8e757eddc91a83e1ec",
      "unstarted_fit_count": 248
    },
    {
      "check_dispatch_count": 270,
      "kind": "verified_s8_gpu10_pack_rollover",
      "max_active_tasks": 10,
      "parent_run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-bundle",
        "capacity_rollover_of": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-full-w1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 518,
        "estimated_training_hours": 37.582,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T02:40:48.348463+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension-gpu10-importfix1",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T02:40:53.174657+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T02:40:55.871849+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-18T02:42:03.293670+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "95c0195f1c6acf7ff000e9ca5384ea610b9ad5931a6e5da3a7733655b935f424",
                "execution_seconds": 64.52348971366882,
                "queue_seconds": 1.4207758903503418,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1",
                "transaction_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 65.94426560401917
              }
            }
          }
        ]
      },
      "parent_run_ids": [
        "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1",
        "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1"
      ],
      "recorded_at": "2026-11-18T05:08:39.702448+00:00",
      "reused_fit_count": 89,
      "settlement_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/budget_settlement.json",
      "settlement_sha256": "d82bcd707f2e8d0d2f7dfc337114338f63402b881f6eb32ddd922eff15cda84b",
      "sources": [
        {
          "contract_path": "ai4s/programs/mvcnet/research/mvcnet-acm-s8-loso-extension.yaml",
          "ledger_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/transaction_status.json",
          "ledger_sha256": "a6eec4b365437c7364e1382d67c551379c722368b40e2a8e757eddc91a83e1ec",
          "proof_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/parent_drain.json",
          "proof_sha256": "d17ed03163af590acfba53d81042b8078ec6c291ac9ed86ce754ea4875e4475a",
          "queue_clock_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/science.queue_clock.json",
          "queue_clock_sha256": "963ab9bfd7bb776ea1d7d5106490691f94afec1ea651d50f78c5e3a938039358",
          "scheduler_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/parent_drain_scheduler.json",
          "scheduler_sha256": "50e6fec754d46cb1ccb37281cd91dfa98ca1e220609278849ed9096d24f02611"
        },
        {
          "contract_path": "ai4s/programs/mvcnet/research/mvcnet-acm-s8-loso-extension-gpu10-importfix1.yaml",
          "ledger_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/transaction_status.json",
          "ledger_sha256": "21a778e1a7a56cf7e9befd830b53775ab6361f5dc08c381f25b25cdc95af8349",
          "proof_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/parent_drain.json",
          "proof_sha256": "1bd5df1edce2e446492493d1405b555a092c86ad453d2c7c159fda50da4b10cb",
          "queue_clock_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/science.queue_clock.json",
          "queue_clock_sha256": "7d1dc01817313b23e75774e4bccea87c1234099247a2efea1f5dc28d3a23bb1b",
          "scheduler_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/parent_drain_scheduler.json",
          "scheduler_sha256": "e931d842f8124561559606a73096f5607ee1bb54990905151bd1d84dc663a852"
        }
      ],
      "unstarted_fit_count": 181
    },
    {
      "check_dispatch_count": 270,
      "checkfinish": {
        "check_dispatch_count": 270,
        "fit_dispatch_count": 0,
        "fit_scheduler_metrics_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/scheduler_metrics.json",
        "fit_scheduler_metrics_sha256": "c817c4c36ae83019bf0579f31ed2b55963673a3ead89b28bea7db4d2c458eb22",
        "fit_seal_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/fit_seal.json",
        "fit_seal_sha256": "0ef765a2fa3c9ee523c8dfcfe8085338f2d7a32138736152877188cee5f2b77e",
        "parent_bundle_root": "[REDACTED_MACHINE]",
        "parent_check_dispatch_count": 0,
        "parent_contract_path": "ai4s/programs/mvcnet/research/mvcnet-acm-s8-loso-extension-gpu10-pack1.yaml",
        "parent_contract_sha256": "a42a2d04baa175076ff3a36209d198136c7e1076a7b7ee0469ffb461dc249cbe",
        "parent_failure_log_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/science.log",
        "parent_failure_log_sha256": "75135e2ddb36643dc4e18580c5a0169c3677b290976fe49694af94a7543d606e",
        "parent_ledger_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/transaction_status.json",
        "parent_ledger_sha256": "340a6a176336e375c379ec78cfe726410acbd626c18c4b5617577f417424bd77",
        "parent_run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
        "settlement_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/budget_settlement.json",
        "settlement_sha256": "32d19127d61c8529c2938b3bcea876d0383091808caaa8f38edb93ccc33be392"
      },
      "fit_dispatch_count": 0,
      "kind": "verified_s8_checks_only_repair",
      "parent_run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-bundle",
        "capacity_rollover_of": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 451,
        "estimated_training_hours": 35.178,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T05:08:39.702448+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension-gpu10-pack1",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T05:08:54.246392+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T05:09:36.276303+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-18T05:11:56.146394+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a42a2d04baa175076ff3a36209d198136c7e1076a7b7ee0469ffb461dc249cbe",
                "execution_seconds": 138.22561049461365,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
                "transaction_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 138.22561049461365
              }
            }
          }
        ]
      },
      "parent_run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
      "recorded_at": "2026-11-18T08:39:07.605625+00:00",
      "reused_fit_count": 270
    }
  ],
  "completed_rounds": [
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-r01-vcn-p1-new-seed-stability-v0.1"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-r01-vcn-p1-new-seed-stability-v0.1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-r01-vcn-p1-new-seed-stability-v0.1",
      "round_id": "mvcnet-r01-vcn-p1-new-seed-stability-v0.1",
      "run": {
        "bundle_id": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1_bundle_r1b",
        "estimated_training_hours": 7.407,
        "planned_units": 36,
        "recorded_at": "2026-08-30T05:40:20.694905+00:00",
        "retry_of": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1-check",
        "round_id": "mvcnet-r01-vcn-p1-new-seed-stability-v0.1",
        "run_prefix": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1b"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l1-seed78-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l1-seed78-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_bundle_fixed1024_r1b",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-08-31T17:18:35.803010+00:00",
        "retry_of": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024-full-w1",
        "round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0",
        "run_prefix": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024_r1b"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l2-seed910-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-01T04:25:58.876917+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-01_ai4s_mvcnet_lab10_l2_seed910_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_reconciled_at": "2026-09-01T04:17:58.835128+00:00",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-01T03:28:33.011537+00:00",
        "round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0",
        "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l3-seed1112-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-01T12:14:35.300277+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-01T12:13:26.525251+00:00",
        "round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
        "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l4-seed1314-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-01T16:10:06.848920+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-01T16:09:04.732950+00:00",
        "round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
        "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l5-seed1516-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-02T00:14:07.139536+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-01T22:11:00.611170+00:00",
        "round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
        "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l6-seed1718-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-02T04:17:09.881936+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-02T04:16:01.581269+00:00",
        "round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
        "run_prefix": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l7-seed1920-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l7-seed1920-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l7-seed1920-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l7-seed1920-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-02T08:16:55.428470+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-02T08:15:38.984875+00:00",
        "round_id": "mvcnet-lab10-l7-seed1920-fixed1024-v1.0",
        "run_prefix": "2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "INVALID",
        "reason": "matrix is incomplete",
        "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.1"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-scva-cvc-s0p0-screen-lab10-v0.1",
      "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.1",
      "run": {
        "bundle_id": "2026-09-03_ai4s_mvcnet_scva_s0p0_bundle_lab10_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-02T20:16:38.898524+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-02T20:10:46.694057+00:00",
        "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.1",
        "run_prefix": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r1"
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "run": {
        "bundle_id": "2026-09-03_ai4s_mvcnet_scva_s0p0_bundle_lab10_r2",
        "dispatch_receipt": {
          "observed_at": "2026-09-03T01:13:15.239712+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-03T01:08:21.537253+00:00",
        "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
        "run_prefix": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2"
      }
    },
    {
      "decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "mvcnet-tapr-v0.1-screen-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-tapr-v0.1-screen-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-tapr-v0.1-screen-lab10-r1",
      "round_id": "mvcnet-tapr-v0.1-screen-lab10-r1",
      "run": {
        "bundle_id": "2026-09-07_mvcnet_tapr_lab10_bundle_r5",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T03:04:07.182786+00:00",
          "path": "ai4s\\_work\\tapr_20260906\\remote_r5_launch\\transaction_status.json",
          "sha256": "77fe797e8493d9d1940b2899860e1b7fb2138e082993b4b573b692171f61444e",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_COMPLETE_FETCHED_VERIFIED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 9,
        "queue_time_policy": "exclude_resource_wait",
        "recorded_at": "2026-09-06T10:27:20.342317+00:00",
        "recovery_analysis": {
          "analysis_sha256": "ffd39280c1487f61cfa33a77bf352045039abc7dc9e2a33817ede1885a6c11ee",
          "device_association_review": "UNRESOLVED",
          "formal_decision_registered": false,
          "frozen_rule_result": "NO_SIGNAL",
          "independent_review": "BACKEND_UNAVAILABLE",
          "path": "ai4s/programs/mvcnet/research/tapr_r4_r5_analysis/REPORT.md",
          "r5_manifest_verified": true,
          "retained_r4_task_hashes_verified": true,
          "task_count": 45
        },
        "repair_record": "ai4s/programs/mvcnet/research/TAPR_COMPAT_REPAIR_20260906.md",
        "retained_task_units": 37,
        "retry_of": "2026-09-07_mvcnet_tapr_lab10_r4-full-w1",
        "round_id": "mvcnet-tapr-v0.1-screen-lab10-r1",
        "run_prefix": "2026-09-07_mvcnet_tapr_lab10_r5",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_timeout_seconds": 14400,
        "transport_authorization": "用户：直接从本机通过新增的ssh [REDACTED_MACHINE]-via-ccmu链路推送实验"
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "mvcnet-tcrd-v0.1-screen-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-tcrd-v0.1-screen-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-tcrd-v0.1-screen-lab10-r1",
      "round_id": "mvcnet-tcrd-v0.1-screen-lab10-r1",
      "run": {
        "bundle_id": "2026-09-07_mvcnet_tcrd_lab10_bundle_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T06:12:49.975982+00:00",
          "path": "ai4s/_work/tcrd_20260907/remote_launch/transaction_status.json",
          "sha256": "f5c9b4d9ad3f275cfef5cd975cf89fc6b4a0d415744db05b8c2a4ad75a120ec2",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.877,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 48,
        "recorded_at": "2026-09-07T06:10:55.172653+00:00",
        "round_id": "mvcnet-tcrd-v0.1-screen-lab10-r1",
        "run_prefix": "2026-09-07_mvcnet_tcrd_lab10_r1",
        "ssh_alias": "[REDACTED_MACHINE]"
      }
    },
    {
      "decision": {
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "source-only diagnostic observation; no performance screen or paper claim",
        "round_id": "mvcnet-vogr-d0-diagnostic-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-vogr-d0-diagnostic-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-vogr-d0-diagnostic-lab10-r1",
      "round_id": "mvcnet-vogr-d0-diagnostic-lab10-r1",
      "run": {
        "bundle_id": "2026-09-07_mvcnet_vogr_lab10_bundle_r3",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T14:00:29.987326+00:00",
          "path": "ai4s\\_work\\vogr_20260907\\remote_r3_launch\\transaction_status.json",
          "sha256": "e86120d72e756178a16cb94ac92515895d12a405d6329ab42cae14db49d422c4",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 8,
        "recorded_at": "2026-09-07T11:13:47.375902+00:00",
        "retained_task_units": 11,
        "retry_of": "2026-09-07_mvcnet_vogr_lab10_r2-full-w1",
        "round_id": "mvcnet-vogr-d0-diagnostic-lab10-r1",
        "run_prefix": "2026-09-07_mvcnet_vogr_lab10_r3",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_timeout_seconds": 14400,
        "transport_authorization": "VOGR_AUTHORIZATION.md: user confirmed one-stage 10h GPU0-9 execution"
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1-repair2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-ocst-v0.1-screen-lab10-r1-repair2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-ocst-v0.1-screen-lab10-r1-repair2",
      "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1-repair2",
      "run": {
        "bundle_id": "2026-09-08_mvcnet_ocst_lab10_bundle_r3",
        "dispatch_receipt": {
          "observed_at": "2026-09-08T04:50:22.231840+00:00",
          "path": "ai4s/_work/ocst_20260908/r3_launch/transaction_status.json",
          "sha256": "2f137b78b8310f2e45fd3b3807170f468dc4cf959eeb9321b8e2ac18b6168872"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 12.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "new_fit_units": 61,
        "planned_units": 95,
        "recorded_at": "2026-09-08T04:46:53.855070+00:00",
        "retry_of": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
        "reused_scientific_units": 34,
        "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1-repair2",
        "run_prefix": "2026-09-08_mvcnet_ocst_lab10_r3",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-08T04:50:22.231840+00:00",
            "result": {
              "action": "UPLOADED_VERIFIED",
              "receipt": "ai4s/programs/mvcnet/research/OCST_R3_UPLOAD_RECEIPT_20260908.json"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-08T04:50:22.231840+00:00",
            "result": {
              "action": "REMOTE_ACCEPTED",
              "pid": "[REDACTED_MACHINE]"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T04:51:20.344270+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 105.12116718292236,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 105.12116718292236
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T13:37:16.569957+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 21410.546359539032,
                "queue_seconds": 10248.405418634415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 31658.951778173447
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T14:19:59.685481+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 23974.25834965706,
                "queue_seconds": 10248.405418634415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 34222.66376829147
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T16:02:43.425536+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 30138.163298606873,
                "queue_seconds": 10248.405418634415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 40386.56871724129
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T16:45:24.809343+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32586.01293683052,
                "queue_seconds": 10361.357925653458,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 42947.37086248398
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T17:00:00.891825+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32586.013247966766,
                "queue_seconds": 11238.1125934124,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 43824.125841379166
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T17:10:21.413919+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32586.01286959648,
                "queue_seconds": 11858.016333341599,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 44444.02920293808
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T17:19:34.123862+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32586.0128633976,
                "queue_seconds": 12410.658194303513,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 44996.67105770111
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T18:40:23.153590+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32595.588133573532,
                "queue_seconds": 17250.404087543488,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 49845.99222111702
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T19:31:12.068529+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32597.57228255272,
                "queue_seconds": 20297.505122184753,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 52895.07740473747
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T20:27:45.907260+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32795.941015958786,
                "queue_seconds": 23493.72462296486,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 56289.665638923645
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T02:21:44.363570+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 34795.36248779297,
                "queue_seconds": 40996.55089712143,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 75791.9133849144
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "source-only readout diagnosis; no performance screen or paper claim",
        "round_id": "mvcnet-wcr-d0-diagnostic-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-wcr-d0-diagnostic-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-wcr-d0-diagnostic-lab10-r1",
      "round_id": "mvcnet-wcr-d0-diagnostic-lab10-r1",
      "run": {
        "bundle_id": "2026-09-09_mvcnet_wcr_d0_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.583,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-09T06:46:02.361025+00:00",
        "round_id": "mvcnet-wcr-d0-diagnostic-lab10-r1",
        "run_prefix": "2026-09-09_mvcnet_wcr_d0_lab10_r1",
        "transaction_operations": [
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T06:58:14.138556+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ca069ca67ab77643722a7b2af2d9bb8305b56cd48fb285a7b6afe093d8d20ca6",
                "execution_seconds": 153.77106404304504,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-wcr-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 153.77106404304504
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T09:33:06.035236+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ca069ca67ab77643722a7b2af2d9bb8305b56cd48fb285a7b6afe093d8d20ca6",
                "execution_seconds": 8467.830948114395,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-wcr-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 8467.830948114395
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T09:35:13.485775+00:00",
            "result": {
              "artifact_manifest_sha256": "0250b3d6566a2c42b85447a6ac7e2aca76fa0737aa48ad18a46aed9ba922ea9a",
              "contract_sha256": "ca069ca67ab77643722a7b2af2d9bb8305b56cd48fb285a7b6afe093d8d20ca6",
              "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
              "transaction_id": "mvcnet-wcr-d0-tx-20260909-r1",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "DIAGNOSTIC_SUPPORT",
        "reason": "source-only readout transfer diagnosis; no outer-target evaluation or paper claim",
        "round_id": "mvcnet-srtd-d0-diagnostic-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-srtd-d0-diagnostic-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-srtd-d0-diagnostic-lab10-r1",
      "round_id": "mvcnet-srtd-d0-diagnostic-lab10-r1",
      "run": {
        "bundle_id": "2026-09-09_mvcnet_srtd_d0_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.583,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-09T10:24:06.754991+00:00",
        "round_id": "mvcnet-srtd-d0-diagnostic-lab10-r1",
        "run_prefix": "2026-09-09_mvcnet_srtd_d0_lab10_r1",
        "transaction_operations": [
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T10:29:09.739314+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "fda94a78401b1bfb2b9c2c0738569ce51d2762ddd987728d1cf2589482c63014",
                "execution_seconds": 42.35027050971985,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 42.35027050971985
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T12:56:55.507240+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "fda94a78401b1bfb2b9c2c0738569ce51d2762ddd987728d1cf2589482c63014",
                "execution_seconds": 8907.362440347672,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 8907.362440347672
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T15:19:52.958539+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "fda94a78401b1bfb2b9c2c0738569ce51d2762ddd987728d1cf2589482c63014",
                "execution_seconds": 14847.843437671661,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 14847.843437671661
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T15:20:03.969838+00:00",
            "result": {
              "artifact_manifest_sha256": "dd60d9ebd8ec772ce292f914e051cb5105424470dd05cc7e8fe6185e10daec97",
              "contract_sha256": "fda94a78401b1bfb2b9c2c0738569ce51d2762ddd987728d1cf2589482c63014",
              "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
              "transaction_id": "mvcnet-srtd-d0-tx-20260909-r1",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "frozen calibration transfer diagnosis; target evaluation only, no backbone training or paper claim",
        "round_id": "mvcnet-srtd-t1-diagnostic-lab10-r2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-srtd-t1-diagnostic-lab10-r2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-srtd-t1-diagnostic-lab10-r2",
      "round_id": "mvcnet-srtd-t1-diagnostic-lab10-r2",
      "run": {
        "bundle_id": "2026-09-10_mvcnet_srtd_t1_lab10_bundle_r2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.583,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-09T16:31:15.320402+00:00",
        "round_id": "mvcnet-srtd-t1-diagnostic-lab10-r2",
        "run_prefix": "2026-09-10_mvcnet_srtd_t1_lab10_r2",
        "transaction_operations": [
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T16:32:47.080602+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "83df4a6ee95a9e2089e93a22b4e80f9e1d24fa88db5823d2dd7dfc20e3594915",
                "execution_seconds": 44.15142750740051,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
                "transaction_id": "mvcnet-srtd-t1-tx-20260910-r2",
                "waiting_for_resources": false,
                "wall_seconds": 44.15142750740051
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T16:33:33.244523+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "83df4a6ee95a9e2089e93a22b4e80f9e1d24fa88db5823d2dd7dfc20e3594915",
                "execution_seconds": 90.32332062721252,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
                "transaction_id": "mvcnet-srtd-t1-tx-20260910-r2",
                "waiting_for_resources": false,
                "wall_seconds": 90.32332062721252
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T17:10:28.891610+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "83df4a6ee95a9e2089e93a22b4e80f9e1d24fa88db5823d2dd7dfc20e3594915",
                "execution_seconds": 1377.7600412368774,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
                "transaction_id": "mvcnet-srtd-t1-tx-20260910-r2",
                "waiting_for_resources": false,
                "wall_seconds": 1377.7600412368774
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T17:10:57.138986+00:00",
            "result": {
              "artifact_manifest_sha256": "965850cd247cd4fcbc773e23c1e7c8af2b93fd4eb82ea7c21b7bac48939be516",
              "contract_sha256": "83df4a6ee95a9e2089e93a22b4e80f9e1d24fa88db5823d2dd7dfc20e3594915",
              "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
              "transaction_id": "mvcnet-srtd-t1-tx-20260910-r2",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "source-only conditional readout diagnosis; no backbone training or paper claim",
        "round_id": "mvcnet-srtd-c1-diagnostic-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-srtd-c1-diagnostic-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-srtd-c1-diagnostic-lab10-r1",
      "round_id": "mvcnet-srtd-c1-diagnostic-lab10-r1",
      "run": {
        "bundle_id": "2026-09-10_mvcnet_srtd_c1_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.583,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-09T18:46:30.767717+00:00",
        "round_id": "mvcnet-srtd-c1-diagnostic-lab10-r1",
        "run_prefix": "2026-09-10_mvcnet_srtd_c1_lab10_r1",
        "transaction_operations": [
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T18:47:24.960853+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ae511d3a9a1a64a73aa5f26ae758bc45821dc292b42621e692cf1cfb9d0cf865",
                "execution_seconds": 9.782309532165527,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-c1-tx-20260910-r1",
                "waiting_for_resources": false,
                "wall_seconds": 9.782309532165527
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T18:48:32.775335+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ae511d3a9a1a64a73aa5f26ae758bc45821dc292b42621e692cf1cfb9d0cf865",
                "execution_seconds": 77.58704662322998,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-c1-tx-20260910-r1",
                "waiting_for_resources": false,
                "wall_seconds": 77.58704662322998
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T04:12:32.849376+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ae511d3a9a1a64a73aa5f26ae758bc45821dc292b42621e692cf1cfb9d0cf865",
                "execution_seconds": 376.78810119628906,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-c1-tx-20260910-r1",
                "waiting_for_resources": false,
                "wall_seconds": 376.78810119628906
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-10T04:12:51.193665+00:00",
            "result": {
              "artifact_manifest_sha256": "ca8c4d1f6b9fc62d0a19d15673d9e69b8806fd256427389d76f7d9034abfae4b",
              "contract_sha256": "ae511d3a9a1a64a73aa5f26ae758bc45821dc292b42621e692cf1cfb9d0cf865",
              "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
              "transaction_id": "mvcnet-srtd-c1-tx-20260910-r1",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "frozen S0/P0/N0 screen did not pass all paired gates; no_paper_claim",
        "round_id": "mvcnet-source-factorized-head-screen-lab10-r2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-factorized-head-screen-lab10-r2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-factorized-head-screen-lab10-r2",
      "round_id": "mvcnet-source-factorized-head-screen-lab10-r2",
      "run": {
        "bundle_id": "2026-09-10_mvcnet_sfh_lab10_bundle_r2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.75,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-10T07:34:27.292111+00:00",
        "recovery_of": "2026-09-10_mvcnet_sfh_lab10_r1-full-w1",
        "round_id": "mvcnet-source-factorized-head-screen-lab10-r2",
        "run_prefix": "2026-09-10_mvcnet_sfh_lab10_r2",
        "transaction_operations": [
          {
            "operation": "launch",
            "recorded_at": "2026-09-10T07:45:41.281413+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T07:46:33.115174+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "706d2021dd66ebb9477b144b39aa09ccddf4788f878bf6921110da72428ee556",
                "execution_seconds": 11.236568212509155,
                "queue_seconds": 38.85790419578552,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
                "transaction_id": "mvcnet-sfh-tx-20260910-r2",
                "waiting_for_resources": true,
                "wall_seconds": 50.09447240829468
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T13:06:50.148921+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "706d2021dd66ebb9477b144b39aa09ccddf4788f878bf6921110da72428ee556",
                "execution_seconds": 8992.07553267479,
                "queue_seconds": 75.22376537322998,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
                "transaction_id": "mvcnet-sfh-tx-20260910-r2",
                "waiting_for_resources": false,
                "wall_seconds": 9067.29929804802
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-10T13:07:42.194223+00:00",
            "result": {
              "artifact_manifest_sha256": "70c09f03f9ac9fce4900727b176e5dbe61016fbed2900d7107ba7bb64e507973",
              "contract_sha256": "706d2021dd66ebb9477b144b39aa09ccddf4788f878bf6921110da72428ee556",
              "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
              "transaction_id": "mvcnet-sfh-tx-20260910-r2",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "frozen S0/C0/P0 screen did not pass all main gates; C0-S0 cannot promote; no_paper_claim",
        "round_id": "mvcnet-energy-complementarity-screen-lab10-r3"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-energy-complementarity-screen-lab10-r3_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-energy-complementarity-screen-lab10-r3",
      "round_id": "mvcnet-energy-complementarity-screen-lab10-r3",
      "run": {
        "bundle_id": "2026-09-11_mvcnet_energy_lab10_bundle_r3",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 10,
        "estimated_training_hours": 0.833,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-11T09:10:36.901187+00:00",
        "recovery_of": "2026-09-11_mvcnet_energy_lab10_r2-full-w1",
        "round_id": "mvcnet-energy-complementarity-screen-lab10-r3",
        "run_prefix": "2026-09-11_mvcnet_energy_lab10_r3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-11T09:12:23.211665+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-11T09:13:35.753891+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-11T09:14:01.471254+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8e682f3e2cb6e6beea2a4436cb3e04fe425ce05984c8cc28908d09334f2b7d57",
                "execution_seconds": 22.393019914627075,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
                "transaction_id": "mvcnet-energy-tx-20260911-r3",
                "waiting_for_resources": false,
                "wall_seconds": 22.393019914627075
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-11T09:15:25.222193+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8e682f3e2cb6e6beea2a4436cb3e04fe425ce05984c8cc28908d09334f2b7d57",
                "execution_seconds": 106.14168882369995,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
                "transaction_id": "mvcnet-energy-tx-20260911-r3",
                "waiting_for_resources": false,
                "wall_seconds": 106.14168882369995
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-11T11:11:04.583373+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8e682f3e2cb6e6beea2a4436cb3e04fe425ce05984c8cc28908d09334f2b7d57",
                "execution_seconds": 3284.867282152176,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
                "transaction_id": "mvcnet-energy-tx-20260911-r3",
                "waiting_for_resources": false,
                "wall_seconds": 3284.867282152176
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-11T11:11:54.846236+00:00",
            "result": {
              "artifact_manifest_sha256": "0e012778c1cf7b518239b69820aab3020a928f039835ed37232852713c1a2547",
              "contract_sha256": "8e682f3e2cb6e6beea2a4436cb3e04fe425ce05984c8cc28908d09334f2b7d57",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
              "transaction_id": "mvcnet-energy-tx-20260911-r3",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "endpoint": {
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -2.8564453125,
              -2.63671875,
              -2.8483072916666665,
              -2.5553385416666665,
              -2.6204427083333335,
              -2.7506510416666665,
              -1.7496744791666667,
              -2.8483072916666665,
              -2.5065104166666665
            ],
            "minimum_direction_seed_gain_pp": -14.84375,
            "overall_accuracy_gain_pp": -2.5969328703703702,
            "overall_ce_gain": 0.031767697118924555,
            "per_subject_seed": [
              {
                "accuracy_gain_pp": -2.4739583333333335,
                "ce_gain": -0.0566773529876311,
                "seed": 35,
                "subject": 0
              },
              {
                "accuracy_gain_pp": 1.4322916666666667,
                "ce_gain": -0.051770274722436005,
                "seed": 36,
                "subject": 0
              },
              {
                "accuracy_gain_pp": -1.8229166666666667,
                "ce_gain": -0.01549290209133436,
                "seed": 35,
                "subject": 1
              },
              {
                "accuracy_gain_pp": -2.734375,
                "ce_gain": -0.018711175718011175,
                "seed": 36,
                "subject": 1
              },
              {
                "accuracy_gain_pp": 2.0833333333333335,
                "ce_gain": 0.0062713582933244805,
                "seed": 35,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -3.2552083333333335,
                "ce_gain": -0.04760968196452925,
                "seed": 36,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -2.34375,
                "ce_gain": -0.061895373116734875,
                "seed": 35,
                "subject": 3
              },
              {
                "accuracy_gain_pp": -3.515625,
                "ce_gain": -0.08657977209028889,
                "seed": 36,
                "subject": 3
              },
              {
                "accuracy_gain_pp": -1.5625,
                "ce_gain": 0.08233542751600209,
                "seed": 35,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -3.255208333333333,
                "ce_gain": 0.15575661280014652,
                "seed": 36,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -0.26041666666666663,
                "ce_gain": 0.19841027621884,
                "seed": 35,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -2.4739583333333335,
                "ce_gain": 0.6814662109295778,
                "seed": 36,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -8.59375,
                "ce_gain": -0.11005384412237029,
                "seed": 35,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -10.15625,
                "ce_gain": -0.1287578805091555,
                "seed": 36,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -1.5625,
                "ce_gain": -0.047869942814525335,
                "seed": 35,
                "subject": 7
              },
              {
                "accuracy_gain_pp": 0.390625,
                "ce_gain": -0.0008152742957301395,
                "seed": 36,
                "subject": 7
              },
              {
                "accuracy_gain_pp": -5.989583333333334,
                "ce_gain": 0.06703536613211669,
                "seed": 35,
                "subject": 8
              },
              {
                "accuracy_gain_pp": -0.6510416666666666,
                "ce_gain": 0.006776770683381339,
                "seed": 36,
                "subject": 8
              }
            ],
            "seed_accuracy_gains_pp": [
              -2.5028935185185186,
              -2.6909722222222223
            ],
            "subject_accuracy_gains_pp": [
              -0.5208333333333334,
              -2.2786458333333335,
              -0.5859375,
              -2.9296875,
              -2.4088541666666665,
              -1.3671875,
              -9.375,
              -0.5859375,
              -3.3203125000000004
            ]
          },
          "independent_subjects": 9,
          "main": {
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -2.490234375,
              -2.5390625,
              -2.44140625,
              -2.1321614583333335,
              -2.0589192708333335,
              -2.2542317708333335,
              -1.2858072916666665,
              -2.5309244791666665,
              -2.189127604166667
            ],
            "minimum_direction_seed_gain_pp": -15.364583333333334,
            "overall_accuracy_gain_pp": -2.2135416666666665,
            "overall_ce_gain": 0.027291237006719364,
            "per_subject_seed": [
              {
                "accuracy_gain_pp": -0.3906249999999998,
                "ce_gain": -0.05784724225998211,
                "seed": 35,
                "subject": 0
              },
              {
                "accuracy_gain_pp": 0.390625,
                "ce_gain": -0.0744819784500308,
                "seed": 36,
                "subject": 0
              },
              {
                "accuracy_gain_pp": 2.213541666666667,
                "ce_gain": 0.02560500809365429,
                "seed": 35,
                "subject": 1
              },
              {
                "accuracy_gain_pp": -1.4322916666666665,
                "ce_gain": -0.008694865536459817,
                "seed": 36,
                "subject": 1
              },
              {
                "accuracy_gain_pp": 4.036458333333334,
                "ce_gain": 0.03445243622826405,
                "seed": 35,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -4.817708333333333,
                "ce_gain": -0.058271770671954604,
                "seed": 36,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -2.213541666666667,
                "ce_gain": -0.06575526526334619,
                "seed": 35,
                "subject": 3
              },
              {
                "accuracy_gain_pp": -3.515625,
                "ce_gain": -0.07629402657446471,
                "seed": 36,
                "subject": 3
              },
              {
                "accuracy_gain_pp": -4.947916666666667,
                "ce_gain": 0.020132503937581925,
                "seed": 35,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -1.953125,
                "ce_gain": 0.0822841426944112,
                "seed": 36,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -2.2135416666666665,
                "ce_gain": 0.20098646829851807,
                "seed": 35,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -1.5625,
                "ce_gain": 0.6605150736566773,
                "seed": 36,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -8.854166666666668,
                "ce_gain": -0.11617185294917892,
                "seed": 35,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -10.416666666666668,
                "ce_gain": -0.13661241910160143,
                "seed": 36,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -0.5208333333333333,
                "ce_gain": -0.03819831634220677,
                "seed": 35,
                "subject": 7
              },
              {
                "accuracy_gain_pp": 1.171875,
                "ce_gain": 0.0033758646611127263,
                "seed": 36,
                "subject": 7
              },
              {
                "accuracy_gain_pp": -4.817708333333333,
                "ce_gain": 0.09116168057992502,
                "seed": 35,
                "subject": 8
              },
              {
                "accuracy_gain_pp": 0.0,
                "ce_gain": 0.005056825120029362,
                "seed": 36,
                "subject": 8
              }
            ],
            "seed_accuracy_gains_pp": [
              -1.9675925925925926,
              -2.459490740740741
            ],
            "subject_accuracy_gains_pp": [
              1.1102230246251565e-16,
              0.3906250000000002,
              -0.39062499999999956,
              -2.8645833333333335,
              -3.4505208333333335,
              -1.8880208333333333,
              -9.635416666666668,
              0.32552083333333337,
              -2.4088541666666665
            ]
          },
          "seen_vs_last100": {
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -0.36621093749999994,
              -0.09765625000000001,
              -0.40690104166666663,
              -0.4231770833333333,
              -0.5615234375,
              -0.4964192708333333,
              -0.4638671875,
              -0.31738281249999994,
              -0.31738281249999994
            ],
            "minimum_direction_seed_gain_pp": -5.46875,
            "overall_accuracy_gain_pp": -0.38339120370370366,
            "overall_ce_gain": 0.004476460112205193,
            "per_subject_seed": [
              {
                "accuracy_gain_pp": -2.0833333333333335,
                "ce_gain": 0.0011698892723510101,
                "seed": 35,
                "subject": 0
              },
              {
                "accuracy_gain_pp": 1.0416666666666667,
                "ce_gain": 0.02271170372759479,
                "seed": 36,
                "subject": 0
              },
              {
                "accuracy_gain_pp": -4.036458333333333,
                "ce_gain": -0.04109791018498865,
                "seed": 35,
                "subject": 1
              },
              {
                "accuracy_gain_pp": -1.3020833333333333,
                "ce_gain": -0.010016310181551358,
                "seed": 36,
                "subject": 1
              },
              {
                "accuracy_gain_pp": -1.953125,
                "ce_gain": -0.02818107793493957,
                "seed": 35,
                "subject": 2
              },
              {
                "accuracy_gain_pp": 1.5625,
                "ce_gain": 0.010662088707425355,
                "seed": 36,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -0.13020833333333334,
                "ce_gain": 0.00385989214661131,
                "seed": 35,
                "subject": 3
              },
              {
                "accuracy_gain_pp": 0.0,
                "ce_gain": -0.010285745515824174,
                "seed": 36,
                "subject": 3
              },
              {
                "accuracy_gain_pp": 3.385416666666667,
                "ce_gain": 0.062202923578420166,
                "seed": 35,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -1.3020833333333335,
                "ce_gain": 0.07347247010573532,
                "seed": 36,
                "subject": 4
              },
              {
                "accuracy_gain_pp": 1.953125,
                "ce_gain": -0.0025761920796780746,
                "seed": 35,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -0.9114583333333334,
                "ce_gain": 0.020951137272900544,
                "seed": 36,
                "subject": 5
              },
              {
                "accuracy_gain_pp": 0.26041666666666674,
                "ce_gain": 0.00611800882680863,
                "seed": 35,
                "subject": 6
              },
              {
                "accuracy_gain_pp": 0.26041666666666663,
                "ce_gain": 0.007854538592445948,
                "seed": 36,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -1.0416666666666667,
                "ce_gain": -0.009671626472318562,
                "seed": 35,
                "subject": 7
              },
              {
                "accuracy_gain_pp": -0.78125,
                "ce_gain": -0.004191138956842866,
                "seed": 36,
                "subject": 7
              },
              {
                "accuracy_gain_pp": -1.171875,
                "ce_gain": -0.024126314447808328,
                "seed": 35,
                "subject": 8
              },
              {
                "accuracy_gain_pp": -0.6510416666666667,
                "ce_gain": 0.0017199455633519767,
                "seed": 36,
                "subject": 8
              }
            ],
            "seed_accuracy_gains_pp": [
              -0.5353009259259259,
              -0.2314814814814815
            ],
            "subject_accuracy_gains_pp": [
              -0.5208333333333334,
              -2.669270833333333,
              -0.1953125,
              -0.06510416666666667,
              1.0416666666666667,
              0.5208333333333333,
              0.2604166666666667,
              -0.9114583333333334,
              -0.9114583333333334
            ]
          }
        },
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "complete frozen six-source selection-transfer diagnostic did not pass the fixed main gate",
        "round_id": "mvcnet-source-selection-transfer-d0-lab10-r8"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-selection-transfer-d0-lab10-r8_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-selection-transfer-d0-lab10-r8",
      "round_id": "mvcnet-source-selection-transfer-d0-lab10-r8",
      "run": {
        "bundle_id": "2026-09-14_mvcnet_sstd0_lab10_bundle_r8",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 18,
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-14T15:28:04.530324+00:00",
        "retry_of": "2026-09-14_mvcnet_sstd0_lab10_r7-full-w1",
        "round_id": "mvcnet-source-selection-transfer-d0-lab10-r8",
        "run_prefix": "2026-09-14_mvcnet_sstd0_lab10_r8",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-14T15:28:30.523978+00:00",
            "result": {
              "action": "UPLOADED_VERIFIED",
              "archive_sha256": "9d56849d0509e2cb10090f3f18a6b858c5cab6b9f6f65034085a475bf8fffdd2",
              "files": 111,
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-14T15:28:42.695209+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-14T15:28:58.664248+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ed8a7c71def64770486b2027a1af12d08b74f1c9fe3cf48d4d5911f16fdff21e",
                "execution_seconds": 12.328562498092651,
                "queue_seconds": 1.2366766929626465,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
                "transaction_id": "mvcnet-sstd0-tx-20260914-r8",
                "waiting_for_resources": true,
                "wall_seconds": 13.565239191055298
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-14T15:39:14.040736+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ed8a7c71def64770486b2027a1af12d08b74f1c9fe3cf48d4d5911f16fdff21e",
                "execution_seconds": 211.79992842674255,
                "queue_seconds": 62.43610668182373,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
                "transaction_id": "mvcnet-sstd0-tx-20260914-r8",
                "waiting_for_resources": false,
                "wall_seconds": 274.2360351085663
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-14T15:41:12.974670+00:00",
            "result": {
              "artifact_manifest_sha256": "80e5ed7587fd7bca995fe3d3153af73ca56bcc47debe85d712abb5383a18cee9",
              "contract_sha256": "ed8a7c71def64770486b2027a1af12d08b74f1c9fe3cf48d4d5911f16fdff21e",
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
              "transaction_id": "mvcnet-sstd0-tx-20260914-r8",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "N0-S0": {
            "gates_passed": false,
            "loo_gains_pp": [
              0.6944444444444444,
              0.7269965277777778,
              0.4014756944444444,
              0.5967881944444444,
              0.3255208333333333,
              0.7052951388888888,
              0.6510416666666666,
              0.11935763888888891,
              1.1610243055555556
            ],
            "mean_accuracy_gain_pp": 0.5979938271604939,
            "mean_ce_gain": 0.03157671338227008,
            "minimum_pair_gain_pp": -8.159722222222221,
            "seed_gains_pp": [
              0.0,
              1.1959876543209877
            ],
            "subject_gains_pp": [
              -0.17361111111111116,
              -0.4340277777777779,
              2.170138888888889,
              0.607638888888889,
              2.7777777777777777,
              -0.2604166666666665,
              0.17361111111111094,
              4.427083333333333,
              -3.9062499999999996
            ]
          },
          "P0-N0": {
            "gates_passed": false,
            "loo_gains_pp": [
              -1.07421875,
              -1.0416666666666665,
              -0.9982638888888888,
              -0.9982638888888888,
              -0.9006076388888888,
              -1.1935763888888888,
              -1.1610243055555556,
              -0.6293402777777777,
              -1.3780381944444444
            ],
            "mean_accuracy_gain_pp": -1.0416666666666667,
            "mean_ce_gain": -0.0011569742718150046,
            "minimum_pair_gain_pp": -5.381944444444445,
            "seed_gains_pp": [
              -0.7523148148148149,
              -1.3310185185185186
            ],
            "subject_gains_pp": [
              -0.7812499999999999,
              -1.0416666666666667,
              -1.3888888888888888,
              -1.3888888888888888,
              -2.170138888888889,
              0.17361111111111105,
              -0.08680555555555558,
              -4.340277777777778,
              1.6493055555555558
            ]
          },
          "P0-S0": {
            "gates_passed": false,
            "loo_gains_pp": [
              -0.3797743055555556,
              -0.31467013888888895,
              -0.5967881944444444,
              -0.4014756944444445,
              -0.5750868055555556,
              -0.48828125000000006,
              -0.509982638888889,
              -0.509982638888889,
              -0.2170138888888889
            ],
            "mean_accuracy_gain_pp": -0.44367283950617287,
            "mean_ce_gain": 0.030419739110455077,
            "minimum_pair_gain_pp": -5.902777777777778,
            "seed_gains_pp": [
              -0.7523148148148149,
              -0.13503086419753085
            ],
            "subject_gains_pp": [
              -0.9548611111111112,
              -1.4756944444444444,
              0.78125,
              -0.7812500000000001,
              0.6076388888888888,
              -0.08680555555555547,
              0.08680555555555558,
              0.08680555555555558,
              -2.2569444444444446
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "round_id": "mvcnet-shared-subnetwork-screen-lab10-r3"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-shared-subnetwork-screen-lab10-r3_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-shared-subnetwork-screen-lab10-r3",
      "round_id": "mvcnet-shared-subnetwork-screen-lab10-r3",
      "run": {
        "bundle_id": "2026-09-15_mvcnet_ssn_lab10_bundle_r3",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 97,
        "estimated_training_hours": 8.083,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-15T07:06:13.012664+00:00",
        "recovery_of": "2026-09-15_mvcnet_ssn_lab10_r2-full-w1",
        "round_id": "mvcnet-shared-subnetwork-screen-lab10-r3",
        "run_prefix": "2026-09-15_mvcnet_ssn_lab10_r3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-15T07:06:31.311452+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-15T07:07:33.669773+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-15T07:07:46.953169+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4a390b9306d39bf8aa5021cfa4e0f812ec866a2f05bb3e96f96f13d19d79d303",
                "execution_seconds": 10.972963809967041,
                "queue_seconds": 0.8107006549835205,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
                "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 11.783664464950562
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-15T11:27:14.476911+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "4a390b9306d39bf8aa5021cfa4e0f812ec866a2f05bb3e96f96f13d19d79d303",
                "execution_seconds": 7079.972918987274,
                "queue_seconds": 1.6073341369628906,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
                "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 7081.580253124237
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-15T11:28:10.801255+00:00",
            "result": {
              "artifact_manifest_sha256": "58c08e4b6ec5f40ee3f4aff8dd1745467282bb675ea62b730a123892c51cd8d2",
              "contract_sha256": "4a390b9306d39bf8aa5021cfa4e0f812ec866a2f05bb3e96f96f13d19d79d303",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
              "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r3",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "D01-D00": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.7426697530864198,
              0.7040895061728395
            ],
            "bootstrap_ce_gain_ci": [
              -0.017615773511917152,
              0.094077370563808
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": true,
            "ci_level": 95.0,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.02170138888888886,
              -0.17361111111111113,
              0.0759548611111111,
              -3.469446951953614e-17,
              -0.17361111111111113,
              -0.3363715277777778,
              -0.09765625000000003,
              0.043402777777777755,
              0.11935763888888887
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": -0.05787037037037039,
            "mean_ce_gain": 0.026108075162186925,
            "minimum_pair_gain_pp": -1.7361111111111112,
            "seed_accuracy_gains_pp": [
              -0.5594135802469136,
              0.4436728395061728
            ],
            "subject_accuracy_gains_pp": [
              -0.6944444444444444,
              0.8680555555555555,
              -1.1284722222222223,
              -0.5208333333333333,
              0.8680555555555555,
              2.170138888888889,
              0.2604166666666667,
              -0.8680555555555556,
              -1.4756944444444444
            ]
          },
          "D10-D00": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.935570987654321,
              0.6462191358024693
            ],
            "bootstrap_ce_gain_ci": [
              -0.03842189869068714,
              0.015229840241639519
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": false,
            "ci_level": 95.0,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -0.2061631944444444,
              -0.16276041666666663,
              -0.21701388888888884,
              -0.5642361111111112,
              -0.3255208333333333,
              -0.21701388888888884,
              5.204170427930421e-17,
              -0.07595486111111108,
              -0.14105902777777773
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": -0.21219135802469133,
            "mean_ce_gain": -0.010222560427125334,
            "minimum_pair_gain_pp": -3.8194444444444446,
            "seed_accuracy_gains_pp": [
              -0.1350308641975308,
              -0.28935185185185186
            ],
            "subject_accuracy_gains_pp": [
              -0.2604166666666667,
              -0.6076388888888888,
              -0.17361111111111116,
              2.604166666666667,
              0.6944444444444445,
              -0.17361111111111113,
              -1.9097222222222223,
              -1.3020833333333333,
              -0.78125
            ]
          },
          "D11-D00": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.1091820987654322,
              1.4371141975308641
            ],
            "bootstrap_ce_gain_ci": [
              -0.07475953884083085,
              0.0677195831730413
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": false,
            "ci_level": 98.33333333333333,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.10850694444444448,
              0.0759548611111111,
              0.6076388888888888,
              0.1736111111111111,
              0.24956597222222224,
              0.09765625,
              0.4014756944444444,
              0.1736111111111111,
              0.6293402777777778
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": 0.2797067901234568,
            "mean_ce_gain": 0.00027058503454198873,
            "minimum_pair_gain_pp": -6.25,
            "seed_accuracy_gains_pp": [
              0.38580246913580246,
              0.17361111111111116
            ],
            "subject_accuracy_gains_pp": [
              1.6493055555555554,
              1.9097222222222223,
              -2.34375,
              1.1284722222222223,
              0.5208333333333333,
              1.7361111111111112,
              -0.6944444444444444,
              1.1284722222222223,
              -2.517361111111111
            ]
          },
          "D11-D01": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.6688046553497943,
              1.4018293467078236
            ],
            "bootstrap_ce_gain_ci": [
              -0.08021215276526114,
              0.017450475300456826
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": true,
            "ci_level": 98.33333333333333,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.08680555555555551,
              0.2495659722222222,
              0.5316840277777777,
              0.1736111111111111,
              0.42317708333333326,
              0.43402777777777773,
              0.4991319444444444,
              0.13020833333333331,
              0.5099826388888888
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": 0.33757716049382713,
            "mean_ce_gain": -0.025837490127644937,
            "minimum_pair_gain_pp": -4.861111111111111,
            "seed_accuracy_gains_pp": [
              0.945216049382716,
              -0.2700617283950617
            ],
            "subject_accuracy_gains_pp": [
              2.34375,
              1.0416666666666665,
              -1.2152777777777777,
              1.6493055555555554,
              -0.3472222222222221,
              -0.4340277777777778,
              -0.9548611111111112,
              1.9965277777777777,
              -1.0416666666666667
            ]
          },
          "D11-D10": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.954861111111111,
              1.7939814814814816
            ],
            "bootstrap_ce_gain_ci": [
              -0.035860211079001586,
              0.05702133568372893
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": false,
            "ci_level": 98.33333333333333,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.31467013888888895,
              0.23871527777777785,
              0.8246527777777779,
              0.7378472222222223,
              0.5750868055555556,
              0.31467013888888895,
              0.40147569444444453,
              0.24956597222222232,
              0.7703993055555556
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": 0.4918981481481482,
            "mean_ce_gain": 0.010493145461667321,
            "minimum_pair_gain_pp": -5.208333333333333,
            "seed_accuracy_gains_pp": [
              0.5208333333333334,
              0.462962962962963
            ],
            "subject_accuracy_gains_pp": [
              1.9097222222222223,
              2.517361111111111,
              -2.170138888888889,
              -1.4756944444444442,
              -0.17361111111111094,
              1.9097222222222223,
              1.215277777777778,
              2.4305555555555554,
              -1.7361111111111112
            ]
          },
          "interaction": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.42438271604938266,
              1.6010802469135803
            ],
            "bootstrap_ce_gain_ci": [
              -0.05828274247145702,
              0.0210623603943979
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": true,
            "ci_level": 95.0,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.29296875,
              0.4123263888888889,
              0.7486979166666666,
              0.7378472222222222,
              0.7486979166666666,
              0.6510416666666666,
              0.4991319444444444,
              0.20616319444444442,
              0.6510416666666666
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": 0.5497685185185185,
            "mean_ce_gain": -0.01561492970051961,
            "minimum_pair_gain_pp": -5.034722222222222,
            "seed_accuracy_gains_pp": [
              1.0802469135802468,
              0.01929012345679014
            ],
            "subject_accuracy_gains_pp": [
              2.6041666666666665,
              1.6493055555555554,
              -1.0416666666666665,
              -0.9548611111111109,
              -1.0416666666666667,
              -0.2604166666666667,
              0.9548611111111112,
              3.298611111111111,
              -0.2604166666666667
            ]
          }
        },
        "contribution_map": {
          "D01-D00": "none",
          "D10-D00": "none",
          "D11-D00": "none",
          "D11-D01": "none",
          "D11-D10": "none",
          "interaction": "none"
        },
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "round_id": "mvcnet-contrastive-factorial-diagnostic-lab10-r3"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-contrastive-factorial-diagnostic-lab10-r3_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-contrastive-factorial-diagnostic-lab10-r3",
      "round_id": "mvcnet-contrastive-factorial-diagnostic-lab10-r3",
      "run": {
        "bundle_id": "2026-09-15_mvcnet_ccf_lab10_bundle_r3",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 136,
        "estimated_training_hours": 8.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 149,
        "recorded_at": "2026-09-16T04:01:08.957913+00:00",
        "recovery_of": "2026-09-15_mvcnet_ccf_lab10_r2a-full-w1",
        "round_id": "mvcnet-contrastive-factorial-diagnostic-lab10-r3",
        "run_prefix": "2026-09-15_mvcnet_ccf_lab10_r3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-16T04:01:19.061054+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-16T04:07:17.173026+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T04:07:25.059214+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 4.572739362716675,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 4.572739362716675
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T06:04:06.645753+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 4720.632656574249,
                "queue_seconds": 2285.6753590106964,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 7006.308015584946
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T10:45:53.471731+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.470905303955,
                "queue_seconds": 5608.437703132629,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 23910.908608436584
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T10:48:34.144352+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.47124838829,
                "queue_seconds": 5769.123576402664,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 24071.594824790955
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T11:56:54.000394+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.47284221649,
                "queue_seconds": 9869.011158943176,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 28171.484001159668
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T15:00:08.517358+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.472361326218,
                "queue_seconds": 20863.918405056,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 39166.39076638222
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T16:36:56.898000+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.471775770187,
                "queue_seconds": 26669.953315734863,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 44972.42509150505
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T18:02:35.136098+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.4728243351,
                "queue_seconds": 31808.312581539154,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 50110.78540587425
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-17T03:37:59.160938+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 22236.9811770916,
                "queue_seconds": 32686.180792331696,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 54923.161969423294
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-17T03:45:15.995606+00:00",
            "result": {
              "artifact_manifest_sha256": "eca0c136bdea92106a1ec58189c561fb429e1da27e85a79dad32588d34cf4126",
              "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "N0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -3.423996913580247,
              0.14467592592592593
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260917,
            "ce_gain_nonnegative": false,
            "ci_level": 95.0,
            "direction": "descriptive",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -1.26953125,
              -1.3780381944444444,
              -1.5082465277777777,
              -1.3020833333333333,
              -1.3237847222222223,
              -1.2261284722222223,
              -1.4865451388888888,
              -1.3888888888888888,
              -0.22786458333333331
            ],
            "mean_accuracy_gain_pp": -1.2345679012345678,
            "mean_ce_gain": -0.021747564294052793,
            "seed_accuracy_gains_pp": [
              -1.7939814814814816,
              -0.6751543209876544
            ],
            "subject_accuracy_gains_pp": [
              -0.954861111111111,
              -0.08680555555555558,
              0.954861111111111,
              -0.6944444444444444,
              -0.5208333333333333,
              -1.3020833333333333,
              0.78125,
              0.0,
              -9.288194444444445
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.6847993827160493,
              3.607253086419753
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260917,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              1.0308159722222223,
              1.4539930555555556,
              1.0633680555555556,
              1.0308159722222223,
              0.9765625,
              1.2369791666666667,
              1.1827256944444444,
              1.2478298611111112,
              0.06510416666666671
            ],
            "mean_accuracy_gain_pp": 1.0320216049382716,
            "mean_ce_gain": -0.030486518824137967,
            "seed_accuracy_gains_pp": [
              1.6396604938271604,
              0.42438271604938277
            ],
            "subject_accuracy_gains_pp": [
              1.0416666666666667,
              -2.34375,
              0.78125,
              1.0416666666666667,
              1.4756944444444444,
              -0.6076388888888888,
              -0.17361111111111094,
              -0.6944444444444444,
              8.76736111111111
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.1670524691358024,
              0.6944444444444445
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260917,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.23871527777777773,
              0.07595486111111113,
              -0.4448784722222222,
              -0.27126736111111105,
              -0.3472222222222222,
              0.010850694444444503,
              -0.3038194444444444,
              -0.14105902777777773,
              -0.16276041666666663
            ],
            "mean_accuracy_gain_pp": -0.20254629629629625,
            "mean_ce_gain": -0.052234083118190756,
            "seed_accuracy_gains_pp": [
              -0.15432098765432098,
              -0.2507716049382716
            ],
            "subject_accuracy_gains_pp": [
              0.08680555555555558,
              -2.4305555555555554,
              1.7361111111111112,
              0.3472222222222223,
              0.9548611111111112,
              -1.9097222222222223,
              0.6076388888888888,
              -0.6944444444444444,
              -0.5208333333333333
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "interpretation_boundary": "selection-used discovery only; no default protocol or paper claim",
        "round_id": "mvcnet-cross-objective-collision-screen-lab10-r8"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-objective-collision-screen-lab10-r8_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-cross-objective-collision-screen-lab10-r8",
      "round_id": "mvcnet-cross-objective-collision-screen-lab10-r8",
      "run": {
        "bundle_id": "2026-09-17_mvcnet_coc_lab10_bundle_r8",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 56,
        "estimated_training_hours": 3.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-19T07:43:26.307662+00:00",
        "recovery_of": "2026-09-17_mvcnet_coc_lab10_r7-full-w1",
        "round_id": "mvcnet-cross-objective-collision-screen-lab10-r8",
        "run_prefix": "2026-09-17_mvcnet_coc_lab10_r8",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-19T07:44:32.295734+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-19T07:44:34.672438+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T07:45:01.856963+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 24.91859006881714,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": false,
                "wall_seconds": 24.91859006881714
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T08:15:02.197883+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 1336.66539645195,
                "queue_seconds": 488.6252529621124,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": false,
                "wall_seconds": 1825.2906494140625
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T10:49:07.612905+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 2896.700206756592,
                "queue_seconds": 8172.53889298439,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": true,
                "wall_seconds": 11069.239099740982
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T14:14:43.618841+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 3067.3624591827393,
                "queue_seconds": 20338.647734880447,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": true,
                "wall_seconds": 23406.010194063187
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T15:44:52.499988+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 3604.545350790024,
                "queue_seconds": 25210.469210863113,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": true,
                "wall_seconds": 28815.014561653137
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T16:51:23.053758+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 4864.8332986831665,
                "queue_seconds": 25542.590287685394,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": false,
                "wall_seconds": 30407.42358636856
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T17:45:54.269884+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 4864.8332986831665,
                "queue_seconds": 25542.590287685394,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": false,
                "wall_seconds": 30407.42358636856
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-19T17:58:16.976417+00:00",
            "result": {
              "artifact_manifest_sha256": "09361ad755c752f77b130b07c0f9fb8c9cc495eed88b62939b44dabd9116e995",
              "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
              "verified": true
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-19T17:59:21.790968+00:00",
            "result": {
              "artifact_manifest_sha256": "09361ad755c752f77b130b07c0f9fb8c9cc495eed88b62939b44dabd9116e995",
              "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "C0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.8584104938271605,
              1.707175925925926
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.4231770833333333,
              0.5750868055555556,
              0.7703993055555556,
              0.4123263888888889,
              0.3146701388888889,
              0.5099826388888888,
              0.14105902777777773,
              0.8138020833333334,
              0.20616319444444442
            ],
            "mean_accuracy_gain_pp": 0.46296296296296297,
            "mean_ce_gain": 0.011149484206088764,
            "seed_accuracy_gains_pp": [
              0.9645061728395061,
              -0.03858024691358023
            ],
            "subject_accuracy_gains_pp": [
              0.78125,
              -0.43402777777777773,
              -1.996527777777778,
              0.8680555555555556,
              1.6493055555555554,
              0.08680555555555547,
              3.0381944444444446,
              -2.34375,
              2.517361111111111
            ]
          },
          "N0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.4564043209876543,
              0.5883487654320987
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.4448784722222222,
              -0.6510416666666666,
              -0.4774305555555555,
              -0.4774305555555555,
              -0.010850694444444461,
           
```
