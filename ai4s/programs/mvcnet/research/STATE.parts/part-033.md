# State 阅读分段 33

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[16000000, 16500000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
        288
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.1736111111111111,
                    1.4467592592592593
                  ],
                  "fixed": 310,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "PP",
                  "lost": 278,
                  "mean_pp": 0.6172839506172839,
                  "min_leave_one_pp": 0.3472222222222222,
                  "positive_people": 6,
                  "rational_pp": [
                    50,
                    81
                  ],
                  "retention_pass": true,
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": false
                }
              },
              "cost": {
                "PM_over_controls_time": {
                  "M4": 2.534373465848129,
                  "MM": 2.369157585651299,
                  "P": 1.063054484899119,
                  "PP": 1.0116782578669443
                },
                "allocator_ratio": 0.044282112372902444,
                "ambiguous_seed_outer": [
                  [
                    0,
                    0
                  ],
                  [
                    0,
                    1
                  ],
                  [
                    1,
                    1
                  ],
                  [
                    0,
                    2
                  ],
                  [
                    1,
                    2
                  ],
                  [
                    0,
                    3
                  ],
                  [
                    1,
                    3
                  ],
                  [
                    0,
                    4
                  ],
                  [
                    1,
                    4
                  ],
                  [
                    0,
                    5
                  ],
                  [
                    1,
                    5
                  ],
                  [
                    0,
                    6
                  ],
                  [
                    0,
                    7
                  ],
                  [
                    0,
                    8
                  ]
                ],
                "clean_timing_pairs": 4,
                "max_process_peak_ratio": 0.19438246489040556,
                "memory_pass": true,
                "pass": false,
                "process_peak_ratio": 0.19438246489040556,
                "summary": {
                  "M4": {
                    "max_peak_mib": 1329,
                    "median_allocated_mib": 110.4697265625,
                    "median_peak_mib": 1329.0,
                    "median_seconds": 18.7295,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 1,
                    "total_attempt_seconds": 344.82,
                    "total_success_seconds": 344.82
                  },
                  "MM": {
                    "max_peak_mib": 1329,
                    "median_allocated_mib": 111.412109375,
                    "median_peak_mib": 1329.0,
                    "median_seconds": 19.512,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 2,
                    "total_attempt_seconds": 365.194,
                    "total_success_seconds": 365.194
                  },
                  "P": {
                    "max_peak_mib": 1589,
                    "median_allocated_mib": 366.34033203125,
                    "median_peak_mib": 1589.0,
                    "median_seconds": 43.8525,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 12,
                    "total_attempt_seconds": 815.188,
                    "total_success_seconds": 815.188
                  },
                  "PM": {
                    "max_peak_mib": 1481,
                    "median_allocated_mib": 245.20361328125,
                    "median_peak_mib": 1481.0,
                    "median_seconds": 46.3615,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 14,
                    "total_attempt_seconds": 879.199,
                    "total_success_seconds": 879.199
                  },
                  "PP": {
                    "max_peak_mib": 1589,
                    "median_allocated_mib": 367.78955078125,
                    "median_peak_mib": 1589.0,
                    "median_seconds": 45.8275,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 13,
                    "total_attempt_seconds": 852.8810000000001,
                    "total_success_seconds": 852.8810000000001
                  },
                  "S0": {
                    "max_peak_mib": 7621,
                    "median_allocated_mib": 5537.30615234375,
                    "median_peak_mib": 7619.0,
                    "median_seconds": 97.67949999999999,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 4,
                    "total_attempt_seconds": 1776.987,
                    "total_success_seconds": 1776.987
                  }
                },
                "time_lower": 0.0,
                "time_ratio": 0.47003552865506454,
                "time_status": "TIMING_REVIEW",
                "time_upper": null
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "M4": {
                    "selected": {
                      "gradient_l2": 36.40640375349257,
                      "train_acc": 0.9169082125603865,
                      "train_loss": 1.2313269906573825,
                      "val_acc": 0.7729885057471263,
                      "val_ce_original": 0.718369561764929
                    },
                    "selected_epoch_median": 87.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.84795473681556,
                        "train_acc": 0.481328502415459,
                        "train_loss": 4.8671835114558535,
                        "val_acc": 0.35047892720306517,
                        "val_ce_original": 1.3655776500701906
                      },
                      "11-20": {
                        "gradient_l2": 24.47005296813117,
                        "train_acc": 0.6852657004830918,
                        "train_loss": 3.743907239702013,
                        "val_acc": 0.528735632183908,
                        "val_ce_original": 1.1770531521903147
                      },
                      "21-30": {
                        "gradient_l2": 30.323905319637717,
                        "train_acc": 0.7706280193236714,
                        "train_loss": 2.944875799285041,
                        "val_acc": 0.610632183908046,
                        "val_ce_original": 0.9779391490750844
                      },
                      "81-90": {
                        "gradient_l2": 39.19127377404108,
                        "train_acc": 0.918792270531401,
                        "train_loss": 1.1578938716401659,
                        "val_acc": 0.7154214559386973,
                        "val_ce_original": 0.7609562613070012
                      },
                      "91-100": {
                        "gradient_l2": 37.91277607811823,
                        "train_acc": 0.9282608695652175,
                        "train_loss": 1.0534230869677332,
                        "val_acc": 0.7181992337164751,
                        "val_ce_original": 0.7562034293181367
                      }
                    }
                  },
                  "MM": {
                    "selected": {
                      "gradient_l2": 42.30202727847629,
                      "train_acc": 0.9101449275362319,
                      "train_loss": 1.6921749835213025,
                      "val_acc": 0.7691570881226054,
                      "val_ce_original": 0.710709675318665
                    },
                    "selected_epoch_median": 85.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.168619508213466,
                        "train_acc": 0.4841787439613526,
                        "train_loss": 4.995726319816377,
                        "val_acc": 0.3472222222222222,
                        "val_ce_original": 1.3676675319671632
                      },
                      "11-20": {
                        "gradient_l2": 22.40833715862698,
                        "train_acc": 0.6881884057971015,
                        "train_loss": 3.9650317205323113,
                        "val_acc": 0.5314176245210729,
                        "val_ce_original": 1.1881585395998424
                      },
                      "21-30": {
                        "gradient_l2": 28.009631130430435,
                        "train_acc": 0.7739371980676328,
                        "train_loss": 3.2409883131583532,
                        "val_acc": 0.6167624521072796,
                        "val_ce_original": 0.9896220866176816
                      },
                      "81-90": {
                        "gradient_l2": 39.43789662255181,
                        "train_acc": 0.9242512077294687,
                        "train_loss": 1.6118946051432026,
                        "val_acc": 0.7181992337164752,
                        "val_ce_original": 0.7437063400116233
                      },
                      "91-100": {
                        "gradient_l2": 39.18836131625706,
                        "train_acc": 0.934033816425121,
                        "train_loss": 1.5120808836486606,
                        "val_acc": 0.725,
                        "val_ce_original": 0.7380550226403607
                      }
                    }
                  },
                  "P": {
                    "selected": {
                      "gradient_l2": 23.622496340009903,
                      "train_acc": 0.808695652173913,
                      "train_loss": 2.422969074712859,
                      "val_acc": 0.7691570881226054,
                      "val_ce_original": 0.7453562054369185
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.371747676531475,
                        "train_acc": 0.40403381642512076,
                        "train_loss": 5.232633411222035,
                        "val_acc": 0.2950191570881226,
                        "val_ce_original": 1.3780060549577078
                      },
                      "11-20": {
                        "gradient_l2": 10.46061565876007,
                        "train_acc": 0.5681159420289855,
                        "train_loss": 4.5792577111058765,
                        "val_acc": 0.4849616858237547,
                        "val_ce_original": 1.2523326721456316
                      },
                      "21-30": {
                        "gradient_l2": 13.337672490543788,
                        "train_acc": 0.6445169082125604,
                        "train_loss": 4.05682058069441,
                        "val_acc": 0.592816091954023,
                        "val_ce_original": 1.0830088992913565
                      },
                      "81-90": {
                        "gradient_l2": 23.709587542215978,
                        "train_acc": 0.8082367149758454,
                        "train_loss": 2.476632301343812,
                        "val_acc": 0.703352490421456,
                        "val_ce_original": 0.7679072759217687
                      },
                      "91-100": {
                        "gradient_l2": 24.94047869046529,
                        "train_acc": 0.8235990338164252,
                        "train_loss": 2.3423916917708185,
                        "val_acc": 0.7171455938697319,
                        "val_ce_original": 0.7423944825099574
                      }
                    }
                  },
                  "PM": {
                    "selected": {
                      "gradient_l2": 30.909839206271702,
                      "train_acc": 0.9045893719806765,
                      "train_loss": 2.2643893228636847,
                      "val_acc": 0.7998084291187739,
                      "val_ce_original": 0.6845177908738455
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.382628870010375,
                        "train_acc": 0.45809178743961365,
                        "train_loss": 5.154602122306824,
                        "val_acc": 0.3378352490421456,
                        "val_ce_original": 1.3726893590556248
                      },
                      "11-20": {
                        "gradient_l2": 17.02287496990628,
                        "train_acc": 0.6765942028985507,
                        "train_loss": 4.321313650409381,
                        "val_acc": 0.5486590038314176,
                        "val_ce_original": 1.2125935706827375
                      },
                      "21-30": {
                        "gradient_l2": 21.44606537818909,
                        "train_acc": 0.7572463768115942,
                        "train_loss": 3.724834676583608,
                        "val_acc": 0.6578544061302682,
                        "val_ce_original": 1.0111483226219813
                      },
                      "81-90": {
                        "gradient_l2": 31.585320991939973,
                        "train_acc": 0.9047101449275363,
                        "train_loss": 2.2465003576543596,
                        "val_acc": 0.7493295019157089,
                        "val_ce_original": 0.7005173723730775
                      },
                      "91-100": {
                        "gradient_l2": 31.8492847442627,
                        "train_acc": 0.915048309178744,
                        "train_loss": 2.14606613955564,
                        "val_acc": 0.7548850574712643,
                        "val_ce_original": 0.681926768604252
                      }
                    }
                  },
                  "PP": {
                    "selected": {
                      "gradient_l2": 21.147344483269585,
                      "train_acc": 0.8231884057971015,
                      "train_loss": 2.8178405877616672,
                      "val_acc": 0.7576628352490421,
                      "val_ce_original": 0.7634201894203821
                    },
                    "selected_epoch_median": 96.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.014831508530511,
                        "train_acc": 0.4070289855072463,
                        "train_loss": 5.3243344200982,
                        "val_acc": 0.2924329501915709,
                        "val_ce_original": 1.3791772458288407
                      },
                      "11-20": {
                        "gradient_l2": 9.338180483712089,
                        "train_acc": 0.5765458937198067,
                        "train_loss": 4.7114433808459175,
                        "val_acc": 0.4832375478927202,
                        "val_ce_original": 1.2607344892289902
                      },
                      "21-30": {
                        "gradient_l2": 11.929259604877895,
                        "train_acc": 0.6537198067632848,
                        "train_loss": 4.246706009573406,
                        "val_acc": 0.5885057471264368,
                        "val_ce_original": 1.097461944156223
                      },
                      "81-90": {
                        "gradient_l2": 20.826046270794336,
                        "train_acc": 0.8207004830917873,
                        "train_loss": 2.896028377612432,
                        "val_acc": 0.6985632183908046,
                        "val_ce_original": 0.7924418931206066
                      },
                      "91-100": {
                        "gradient_l2": 21.868094502555,
                        "train_acc": 0.8333574879227054,
                        "train_loss": 2.7815108032690157,
                        "val_acc": 0.7093869731800767,
                        "val_ce_original": 0.7687742681966888
                      }
                    }
                  },
                  "S0": {
                    "selected": {
                      "gradient_l2": 25.798399925231934,
                      "train_acc": 0.8231884057971015,
                      "train_loss": 3.307525568538242,
                      "val_acc": 0.7614942528735633,
                      "val_ce_original": 0.7468220012055503
                    },
                    "selected_epoch_median": 94.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.196514124340482,
                        "train_acc": 0.4074154589371981,
                        "train_loss": 6.3389135095808244,
                        "val_acc": 0.2969348659003831,
                        "val_ce_original": 1.378016400337219
                      },
                      "11-20": {
                        "gradient_l2": 10.430557224485609,
                        "train_acc": 0.5705072463768116,
                        "train_loss": 5.6147019823392235,
                        "val_acc": 0.4886015325670498,
                        "val_ce_original": 1.2510742959049013
                      },
                      "21-30": {
                        "gradient_l2": 13.48443908161587,
                        "train_acc": 0.6452415458937197,
                        "train_loss": 5.048580900828043,
                        "val_acc": 0.5988505747126437,
                        "val_ce_original": 1.0808132797479628
                      },
                      "81-90": {
                        "gradient_l2": 23.48263379732768,
                        "train_acc": 0.8105555555555556,
                        "train_loss": 3.3653956731160477,
                        "val_acc": 0.7058429118773947,
                        "val_ce_original": 0.7702374218238724
                      },
                      "91-100": {
                        "gradient_l2": 25.198245022031998,
                        "train_acc": 0.8241304347826087,
                        "train_loss": 3.2251714804106286,
                        "val_acc": 0.7181034482758621,
                        "val_ce_original": 0.7489808612399631
                      }
                    }
                  }
                }
              },
              "homogeneous": true,
              "risk_pass": false,
              "specificity": true,
              "support": false,
              "unpartitioned": true,
              "utility": false
            },
            "BNCI2014004": {
              "arms": {
                "M4": {
                  "accuracy_pp": 75.69196428571428,
                  "kappa": 0.5138392857142857,
                  "macro_f1": 0.7553334038199275,
                  "nll": 0.5092441961538016,
                  "parameters": 5506,
                  "recall": [
                    0.7594742063492063,
                    0.7543650793650793
                  ]
                },
                "MM": {
                  "accuracy_pp": 76.1532738095238,
                  "kappa": 0.5230654761904763,
                  "macro_f1": 0.7598981877628117,
                  "nll": 0.48900375186788586,
                  "parameters": 5506,
                  "recall": [
                    0.7599206349206349,
                    0.7631448412698413
                  ]
                },
                "P": {
                  "accuracy_pp": 75.9796626984127,
                  "kappa": 0.519593253968254,
                  "macro_f1": 0.7553002799162116,
                  "nll": 0.48341207607801245,
                  "parameters": 6274,
                  "recall": [
                    0.7676587301587301,
                    0.7519345238095239
                  ]
                },
                "PM": {
                  "accuracy_pp": 77.58432539682539,
                  "kappa": 0.551686507936508,
                  "macro_f1": 0.7749192244835688,
                  "nll": 0.4657826338277105,
                  "parameters": 5890,
                  "recall": [
                    0.7951388888888888,
                    0.7565476190476191
                  ]
                },
                "PP": {
                  "accuracy_pp": 75.34722222222223,
                  "kappa": 0.5069444444444443,
                  "macro_f1": 0.7470667622538935,
                  "nll": 0.4961160910761552,
                  "parameters": 6274,
                  "recall": [
                    0.7389384920634919,
                    0.7680059523809524
                  ]
                },
                "S0": {
                  "accuracy_pp": 75.43402777777777,
                  "kappa": 0.5086805555555556,
                  "macro_f1": 0.7432784632701277,
                  "nll": 0.4903693551531464,
                  "parameters": 15216506,
                  "recall": [
                    0.741517857142857,
                    0.7671626984126985
                  ]
                }
              },
              "bootstrap": {
                "descriptive": true,
                "repeats": 20000,
                "seed": 20261228,
                "unit": "person"
              },
              "contrasts": {
                "M4-MM": {
                  "by_person_pp": [
                    -1.09375,
                    0.5357142857142857,
                    -0.625,
                    -0.78125,
                    -1.40625,
                    -0.78125,
                    0.625,
                    0.0,
                    -0.625
                  ],
                  "by_seed_pp": [
                    -0.23809523809523808,
                    -0.6845238095238095
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      9,
                      12,
                      320
                    ],
                    [
                      0,
                      1,
                      6,
                      10,
                      320
                    ],
                    [
                      1,
                      0,
                      16,
                      15,
                      280
                    ],
                    [
                      1,
                      1,
                      4,
                      2,
                      280
                    ],
                    [
                      2,
                      0,
                      5,
                      7,
                      320
                    ],
                    [
                      2,
                      1,
                      5,
                      7,
                      320
                    ],
                    [
                      3,
                      0,
                      3,
                      5,
                      320
                    ],
                    [
                      3,
                      1,
                      7,
                      10,
                      320
                    ],
                    [
                      4,
                      0,
                      4,
                      5,
                      320
                    ],
                    [
                      4,
                      1,
                      4,
                      12,
                      320
                    ],
                    [
                      5,
                      0,
                      25,
                      25,
                      320
                    ],
                    [
                      5,
                      1,
                      1,
                      6,
                      320
                    ],
                    [
                      6,
                      0,
                      7,
                      4,
                      320
                    ],
                    [
                      6,
                      1,
                      4,
                      3,
                      320
                    ],
                    [
                      7,
                      0,
                      9,
                      11,
                      320
                    ],
                    [
                      7,
                      1,
                      7,
                      5,
                      320
                    ],
                    [
                      8,
                      0,
                      9,
                      10,
                      320
                    ],
                    [
                      8,
                      1,
                      7,
                      10,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.8680555555555556,
                    -0.012400793650793681
                  ],
                  "fixed": 132,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "M4",
                  "lost": 159,
                  "mean_pp": -0.46130952380952384,
                  "min_leave_one_pp": -0.5970982142857143,
                  "positive_people": 2,
                  "rational_pp": [
                    -155,
                    336
                  ],
                  "retention_pass": true,
                  "right": "MM",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "M4-PP": {
                  "by_person_pp": [
                    -4.0625,
                    8.571428571428571,
                    2.34375,
                    -1.71875,
                    -4.0625,
                    2.5,
                    1.40625,
                    -1.875,
                    0.0
                  ],
                  "by_seed_pp": [
                    1.746031746031746,
                    -1.056547619047619
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      48,
                      58,
                      320
                    ],
                    [
                      0,
                      1,
                      35,
                      51,
                      320
                    ],
                    [
                      1,
                      0,
                      60,
                      37,
                      280
                    ],
                    [
                      1,
                      1,
                      50,
                      25,
                      280
                    ],
                    [
                      2,
                      0,
                      31,
                      25,
                      320
                    ],
                    [
                      2,
                      1,
                      30,
                      21,
                      320
                    ],
                    [
                      3,
                      0,
                      12,
                      15,
                      320
                    ],
                    [
                      3,
                      1,
                      15,
                      23,
                      320
                    ],
                    [
                      4,
                      0,
                      9,
                      21,
                      320
                    ],
                    [
                      4,
                      1,
                      2,
                      16,
                      320
                    ],
                    [
                      5,
                      0,
                      57,
                      43,
                      320
                    ],
                    [
                      5,
                      1,
                      34,
                      32,
                      320
                    ],
                    [
                      6,
                      0,
                      31,
                      24,
                      320
                    ],
                    [
                      6,
                      1,
                      20,
                      18,
                      320
                    ],
                    [
                      7,
                      0,
                      26,
                      26,
                      320
                    ],
                    [
                      7,
                      1,
                      14,
                      26,
                      320
                    ],
                    [
                      8,
                      0,
                      78,
                      56,
                      320
                    ],
                    [
                      8,
                      1,
                      44,
                      66,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -1.9125744047619047,
                    2.9613095238095237
                  ],
                  "fixed": 596,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "M4",
                  "lost": 583,
                  "mean_pp": 0.3447420634920635,
                  "min_leave_one_pp": -0.68359375,
                  "positive_people": 4,
                  "rational_pp": [
                    695,
                    2016
                  ],
                  "retention_pass": false,
                  "right": "PP",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "M4-S0": {
                  "by_person_pp": [
                    -3.90625,
                    7.321428571428571,
                    3.75,
                    -1.5625,
                    -4.0625,
                    1.25,
                    0.78125,
                    -2.8125,
                    1.5625
                  ],
                  "by_seed_pp": [
                    1.3988095238095237,
                    -0.8829365079365079
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      46,
                      58,
                      320
                    ],
                    [
                      0,
                      1,
                      39,
                      52,
                      320
                    ],
                    [
                      1,
                      0,
                      54,
                      31,
                      280
                    ],
                    [
                      1,
                      1,
                      46,
                      28,
                      280
                    ],
                    [
                      2,
                      0,
                      40,
                      24,
                      320
                    ],
                    [
                      2,
                      1,
                      26,
                      18,
                      320
                    ],
                    [
                      3,
                      0,
                      11,
                      18,
                      320
                    ],
                    [
                      3,
                      1,
                      17,
                      20,
                      320
                    ],
                    [
                      4,
                      0,
                      5,
                      20,
                      320
                    ],
                    [
                      4,
                      1,
                      4,
                      15,
                      320
                    ],
                    [
                      5,
                      0,
                      48,
                      41,
                      320
                    ],
                    [
                      5,
                      1,
                      34,
                      33,
                      320
                    ],
                    [
                      6,
                      0,
                      27,
                      22,
                      320
                    ],
                    [
                      6,
                      1,
                      20,
                      20,
                      320
                    ],
                    [
                      7,
                      0,
                      30,
                      29,
                      320
                    ],
                    [
                      7,
                      1,
                      9,
                      28,
                      320
                    ],
                    [
                      8,
                      0,
                      66,
                      47,
                      320
                    ],
                    [
                      8,
                      1,
                      48,
                      57,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -1.9618055555555556,
                    2.666170634920635
                  ],
                  "fixed": 570,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "M4",
                  "lost": 561,
                  "mean_pp": 0.25793650793650796,
                  "min_leave_one_pp": -0.625,
                  "positive_people": 5,
                  "rational_pp": [
                    65,
                    252
                  ],
                  "retention_pass": true,
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "MM-S0": {
                  "by_person_pp": [
                    -2.8125,
                    6.785714285714286,
                    4.375,
                    -0.78125,
                    -2.65625,
                    2.03125,
                    0.15625,
                    -2.8125,
                    2.1875
                  ],
                  "by_seed_pp": [
                    1.6369047619047619,
                    -0.1984126984126984
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      42,
                      51,
                      320
                    ],
                    [
                      0,
                      1,
                      36,
                      45,
                      320
                    ],
                    [
                      1,
                      0,
                      60,
                      38,
                      280
                    ],
                    [
                      1,
                      1,
                      43,
                      27,
                      280
                    ],
                    [
                      2,
                      0,
                      39,
                      21,
                      320
                    ],
                    [
                      2,
                      1,
                      28,
                      18,
                      320
                    ],
                    [
                      3,
                      0,
                      10,
                      15,
                      320
                    ],
                    [
                      3,
                      1,
                      15,
                      15,
                      320
                    ],
                    [
                      4,
                      0,
                      4,
                      18,
                      320
                    ],
                    [
                      4,
                      1,
                      10,
                      13,
                      320
                    ],
                    [
                      5,
                      0,
                      36,
                      29,
                      320
                    ],
                    [
                      5,
                      1,
                      37,
                      31,
                      320
                    ],
                    [
                      6,
                      0,
                      26,
                      24,
                      320
                    ],
                    [
                      6,
                      1,
                      21,
                      22,
                      320
                    ],
                    [
                      7,
                      0,
                      30,
                      27,
                      320
                    ],
                    [
                      7,
                      1,
                      11,
                      32,
                      320
                    ],
                    [
                      8,
                      0,
                      63,
                      43,
                      320
                    ],
                    [
                      8,
                      1,
                      52,
                      58,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -1.3194444444444444,
                    2.8695436507936503
                  ],
                  "fixed": 563,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "MM",
                  "lost": 527,
                  "mean_pp": 0.7192460317460317,
                  "min_leave_one_pp": -0.0390625,
                  "positive_people": 5,
                  "rational_pp": [
                    725,
                    1008
                  ],
                  "retention_pass": true,
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "P-M4": {
                  "by_person_pp": [
                    5.625,
                    -5.535714285714286,
                    -3.75,
                    2.03125,
                    3.75,
                    -3.4375,
                    0.3125,
                    4.0625,
                    -0.46875
                  ],
                  "by_seed_pp": [
                    -1.0863095238095237,
                    1.6617063492063493
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      57,
                      40,
                      320
                    ],
                    [
                      0,
                      1,
                      56,
                      37,
                      320
                    ],
                    [
                      1,
                      0,
                      33,
                      49,
                      280
                    ],
                    [
                      1,
                      1,
                      26,
                      41,
                      280
                    ],
                    [
                      2,
                      0,
                      23,
                      36,
                      320
                    ],
                    [
                      2,
                      1,
                      18,
                      29,
                      320
                    ],
                    [
                      3,
                      0,
                      18,
                      11,
                      320
                    ],
                    [
                      3,
                      1,
                      23,
                      17,
                      320
                    ],
                    [
                      4,
                      0,
                      21,
                      6,
                      320
                    ],
                    [
                      4,
                      1,
                      13,
                      4,
                      320
                    ],
                    [
                      5,
                      0,
                      37,
                      59,
                      320
                    ],
                    [
                      5,
                      1,
                      35,
                      35,
                      320
                    ],
                    [
                      6,
                      0,
                      23,
                      26,
                      320
                    ],
                    [
                      6,
                      1,
                      20,
                      15,
                      320
                    ],
                    [
                      7,
                      0,
                      26,
                      21,
                      320
                    ],
                    [
                      7,
                      1,
                      30,
                      9,
                      320
                    ],
                    [
                      8,
                      0,
                      61,
                      80,
                      320
                    ],
                    [
                      8,
                      1,
                      57,
                      41,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -2.142857142857143,
                    2.656498015872994
                  ],
                  "fixed": 577,
                  "harmed_10": 0,
                  "harmed_5": 1,
                  "incremental_pass": false,
                  "left": "P",
                  "lost": 556,
                  "mean_pp": 0.2876984126984127,
                  "min_leave_one_pp": -0.3794642857142857,
                  "positive_people": 5,
                  "rational_pp": [
                    145,
                    504
                  ],
                  "retention_pass": false,
                  "right": "M4",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "P-MM": {
                  "by_person_pp": [
                    4.53125,
                    -5.0,
                    -4.375,
                    1.25,
                    2.34375,
                    -4.21875,
                    0.9375,
                    4.0625,
                    -1.09375
                  ],
                  "by_seed_pp": [
                    -1.3244047619047619,
                    0.9771825396825397
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      51,
                      37,
                      320
                    ],
                    [
                      0,
                      1,
                      49,
                      34,
                      320
                    ],
                    [
                      1,
                      0,
                      41,
                      56,
                      280
                    ],
                    [
                      1,
                      1,
                      26,
                      39,
                      280
                    ],
                    [
                      2,
                      0,
                      20,
                      35,
                      320
                    ],
                    [
                      2,
                      1,
                      18,
                      31,
                      320
                    ],
                    [
                      3,
                      0,
                      15,
                      10,
                      320
                    ],
                    [
                      3,
                      1,
                      21,
                      18,
                      320
                    ],
                    [
                      4,
                      0,
                      19,
                      5,
                      320
                    ],
                    [
                      4,
                      1,
                      12,
                      11,
                      320
                    ],
                    [
                      5,
                      0,
                      23,
                      45,
                      320
                    ],
                    [
                      5,
                      1,
                      34,
                      39,
                      320
                    ],
                    [
                      6,
                      0,
                      24,
                      24,
                      320
                    ],
                    [
                      6,
                      1,
                      22,
                      16,
                      320
                    ],
                    [
                      7,
                      0,
                      23,
                      20,
                      320
                    ],
                    [
                      7,
                      1,
                      34,
                      11,
                      320
                    ],
                    [
                      8,
                      0,
                      57,
                      77,
                      320
                    ],
                    [
                      8,
                      1,
                      59,
                      46,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -2.4305555555555554,
                    2.0664062499999623
                  ],
                  "fixed": 548,
                  "harmed_10": 0,
                  "harmed_5": 1,
                  "incremental_pass": false,
                  "left": "P",
                  "lost": 554,
                  "mean_pp": -0.1736111111111111,
                  "min_leave_one_pp": -0.76171875,
                  "positive_people": 5,
                  "rational_pp": [
                    -25,
                    144
                  ],
                  "retention_pass": false,
                  "right": "MM",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "P-PP": {
                  "by_person_pp": [
                    1.5625,
                    3.0357142857142856,
                    -1.40625,
                    0.3125,
                    -0.3125,
                    -0.9375,
                    1.71875,
                    2.1875,
                    -0.46875
                  ],
                  "by_seed_pp": [
                    0.6597222222222222,
                    0.6051587301587301
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      16,
                      9,
                      320
                    ],
                    [
                      0,
                      1,
                      15,
                      12,
                      320
                    ],
                    [
                      1,
                      0,
                      33,
                      26,
                      280
                    ],
                    [
                      1,
                      1,
                      14,
                      4,
                      280
                    ],
                    [
                      2,
                      0,
                      6,
                      13,
                      320
                    ],
                    [
                      2,
                      1,
                      5,
                      7,
                      320
                    ],
                    [
                      3,
                      0,
                      8,
                      4,
                      320
                    ],
                    [
                      3,
                      1,
                      5,
                      7,
                      320
                    ],
                    [
                      4,
                      0,
                      4,
                      1,
                      320
                    ],
                    [
                      4,
                      1,
                      2,
                      7,
                      320
                    ],
                    [
                      5,
                      0,
                      10,
                      18,
                      320
                    ],
                    [
                      5,
                      1,
                      15,
                      13,
                      320
                    ],
                    [
                      6,
                      0,
                      10,
                      6,
                      320
                    ],
                    [
                      6,
                      1,
                      10,
                      3,
                      320
                    ],
                    [
                      7,
                      0,
                      10,
                      5,
                      320
                    ],
                    [
                      7,
                      1,
                      13,
                      4,
                      320
                    ],
                    [
                      8,
                      0,
                      14,
                      11,
                      320
                    ],
                    [
                      8,
                      1,
                      9,
                      15,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.2951388888888889,
                    1.6021825396825398
                  ],
                  "fixed": 199,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "P",
                  "lost": 165,
                  "mean_pp": 0.6324404761904762,
                  "min_leave_one_pp": 0.33203125,
                  "positive_people": 5,
                  "rational_pp": [
                    425,
                    672
                  ],
                  "retention_pass": true,
                  "right": "PP",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "P-S0": {
                  "by_person_pp": [
                    1.71875,
                    1.7857142857142858,
                    0.0,
                    0.46875,
                    -0.3125,
                    -2.1875,
                    1.09375,
                    1.25,
                    1.09375
                  ],
                  "by_seed_pp": [
                    0.3125,
                    0.7787698412698413
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      16,
                      11,
                      320
                    ],
                    [
                      0,
                      1,
                      10,
                      4,
                      320
                    ],
                    [
                      1,
                      0,
                      16,
                      9,
                      280
                    ],
                    [
                      1,
                      1,
                      19,
                      16,
                      280
                    ],
                    [
                      2,
                      0,
                      12,
                      9,
                      320
                    ],
                    [
                      2,
                      1,
                      8,
                      11,
                      320
                    ],
                    [
                      3,
                      0,
                      4,
                      4,
                      320
                    ],
                    [
                      3,
                      1,
                      12,
                      9,
                      320
                    ],
                    [
                      4,
                      0,
                      1,
                      1,
                      320
                    ],
                    [
                      4,
                      1,
                      1,
                      3,
                      320
                    ],
                    [
                      5,
                      0,
                      9,
                      24,
                      320
                    ],
                    [
                      5,
                      1,
                      7,
                      6,
                      320
                    ],
                    [
                      6,
                      0,
                      7,
                      5,
                      320
                    ],
                    [
                      6,
                      1,
                      7,
                      2,
                      320
                    ],
                    [
                      7,
                      0,
                      15,
                      9,
                      320
                    ],
                    [
                      7,
                      1,
                      5,
                      3,
                      320
                    ],
                    [
                      8,
                      0,
                      30,
                      30,
                      320
                    ],
                    [
                      8,
                      1,
                      13,
                      6,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.2777777777777778,
                    1.240079365079365
                  ],
                  "fixed": 192,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "P",
                  "lost": 162,
                  "mean_pp": 0.5456349206349206,
                  "min_leave_one_pp": 0.390625,
                  "positive_people": 6,
                  "rational_pp": [
                    275,
                    504
                  ],
                  "retention_pass": true,
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "PM-M4": {
                  "by_person_pp": [
                    4.21875,
                    -2.5,
                    0.78125,
                    2.5,
                    3.4375,
                    2.8125,
                    2.8125,
                    3.125,
                    -0.15625
                  ],
                  "by_seed_pp": [
                    1.5525793650793651,
                    2.232142857142857
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      33,
                      18,
                      320
                    ],
                    [
                      0,
                      1,
                      27,
                      15,
                      320
                    ],
                    [
                      1,
                      0,
                      10,
                      19,
                      280
                    ],
                    [
                      1,
                      1,
                      15,
                      20,
                      280
                    ],
                    [
                      2,
                      0,
                      11,
                      11,
                      320
                    ],
                    [
                      2,
                      1,
                      13,
                      8,
                      320
                    ],
                    [
                      3,
                      0,
                      12,
                      6,
                      320
                    ],
                    [
                      3,
                      1,
                      19,
                      9,
                      320
                    ],
                    [
                      4,
                      0,
                      17,
                      4,
                      320
                    ],
                    [
                      4,
                      1,
                      9,
                      0,
                      320
                    ],
                    [
                      5,
                      0,
                      31,
                      23,
                      320
                    ],
                    [
                      5,
                      1,
                      16,
                      6,
                      320
                    ],
                    [
                      6,
                      0,
                      16,
                      4,
                      320
                    ],
                    [
                      6,
                      1,
                      13,
                      7,
                      320
                    ],
                    [
                      7,
                      0,
                      19,
                      13,
                      320
                    ],
                    [
                      7,
                      1,
                      16,
                      2,
                      320
                    ],
                    [
                      8,
                      0,
                      63,
                      68,
                      320
                    ],
                    [
                      8,
                      1,
                      28,
                      24,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    0.4861111111111111,
                    3.0729166666666665
                  ],
                  "fixed": 368,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "PM",
                  "lost": 257,
                  "mean_pp": 1.8923611111111112,
                  "min_leave_one_pp": 1.6015625,
                  "positive_people": 7,
                  "rational_pp": [
                    545,
                    288
                  ],
                  "retention_pass": true,
                  "right": "M4",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "PM-MM": {
                  "by_person_pp": [
                    3.125,
                    -1.9642857142857142,
                    0.15625,
                    1.71875,
                    2.03125,
                    2.03125,
                    3.4375,
                    3.125,
                    -0.78125
                  ],
                  "by_seed_pp": [
                    1.314484126984127,
                    1.5476190476190477
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      27,
                      15,
                      320
                    ],
                    [
                      0,
                      1,
                      20,
                      12,
                      320
                    ],
                    [
                      1,
                      0,
                      17,
                      25,
                      280
                    ],
                    [
                      1,
                      1,
                      17,
                      20,
                      280
                    ],
                    [
                      2,
                      0,
                      7,
                      9,
                      320
                    ],
                    [
                      2,
                      1,
                      9,
                      6,
                      320
                    ],
                    [
                      3,
                      0,
                      9,
                      5,
                      320
                    ],
                    [
                      3,
                      1,
                      17,
                      10,
                      320
                    ],
                    [
                      4,
                      0,
                      13,
                      1,
                      320
                    ],
                    [
                      4,
                      1,
                      10,
                      9,
                      320
                    ],
                    [
                      5,
                      0,
                      14,
                      6,
                      320
                    ],
                    [
                      5,
                      1,
                      14,
                      9,
                      320
                    ],
                    [
                      6,
                      0,
                      18,
                      3,
                      320
                    ],
                    [
                      6,
                      1,
                      14,
                      7,
                      320
                    ],
                    [
                      7,
                      0,
                      16,
                      12,
                      320
                    ],
                    [
                      7,
                      1,
                      17,
                      1,
                      320
                    ],
                    [
                      8,
                      0,
                      61,
                      67,
                      320
                    ],
                    [
                      8,
                      1,
                      28,
                      27,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    0.2157738095238095,
                    2.517361111111111
                  ],
                  "fixed": 328,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "PM",
                  "lost": 244,
                  "mean_pp": 1.4310515873015872,
                  "min_leave_one_pp": 1.1802455357142858,
                  "positive_people": 7,
                  "rational_pp": [
                    2885,
                    2016
                  ],
                  "retention_pass": true,
                  "right": "MM",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "PM-P": {
                  "by_person_pp": [
                    -1.40625,
                    3.0357142857142856,
                    4.53125,
                    0.46875,
                    -0.3125,
                    6.25,
                    2.5,
                    -0.9375,
                    0.3125
                  ],
                  "by_seed_pp": [
                    2.638888888888889,
                    0.5704365079365079
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      28,
                      30,
                      320
                    ],
                    [
                      0,
                      1,
                      23,
                      30,
                      320
                    ],
                    [
                      1,
                      0,
                      31,
                      24,
                      280
                    ],
                    [
                      1,
                      1,
                      31,
                      21,
                      280
                    ],
                    [
                      2,
                      0,
                      30,
                      17,
                      320
                    ],
                    [
                      2,
                      1,
                      25,
                      9,
                      320
                    ],
                    [
                      3,
                      0,
                      6,
                      7,
                      320
                    ],
                    [
                      3,
                      1,
                      9,
                      5,
                      320
                    ],
                    [
                      4,
                      0,
                      5,
                      7,
                      320
                    ],
                    [
                      4,
                      1,
                      4,
                      4,
                      320
                    ],
                    [
                      5,
                      0,
                      42,
                      12,
                      320
                    ],
                    [
                      5,
                      1,
                      32,
                      22,
                      320
                    ],
                    [
                      6,
                      0,
                      22,
                      7,
                      320
                    ],
                    [
                      6,
                      1,
                      10,
                      9,
                      320
                    ],
                    [
                      7,
                      0,
                      9,
                      8,
                      320
                    ],
                    [
                      7,
                      1,
                      10,
                      17,
                      320
                    ],
                    [
                      8,
                      0,
                      88,
                      74,
                      320
                    ],
                    [
                      8,
                      1,
                      28,
                      40,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    0.05933779761904777,
                    3.28125
                  ],
                  "fixed": 433,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "PM",
                  "lost": 343,
                  "mean_pp": 1.6046626984126984,
                  "min_leave_one_pp": 1.0239955357142858,
                  "positive_people": 6,
                  "rational_pp": [
                    3235,
                    2016
                  ],
                  "retention_pass": true,
                  "right": "P",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "PM-PP": {
                  "by_person_pp": [
                    0.15625,
                    6.071428571428571,
                    3.125,
                    0.78125,
                    -0.625,
                    5.3125,
                    4.21875,
                    1.25,
                    -0.15625
                  ],
                  "by_seed_pp": [
                    3.298611111111111,
                    1.1755952380952381
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      34,
                      29,
                      320
                    ],
                    [
                      0,
                      1,
                      25,
                      29,
                      320
                    ],
                    [
                      1,
                      0,
                      47,
                      33,
                      280
                    ],
                    [
                      1,
                      1,
                      36,
                      16,
                      280
                    ],
                    [
                      2,
                      0,
                      25,
                      19,
                      320
                    ],
                    [
                      2,
                      1,
                      26,
                      12,
                      320
                    ],
                    [
                      3,
                      0,
                      11,
                      8,
                      320
                    ],
                    [
                      3,
                      1,
                      7,
                      5,
                      320
                    ],
                    [
                      4,
                      0,
                      7,
                      6,
                      320
                    ],
                    [
                      4,
                      1,
                      2,
                      7,
                      320
                    ],
                    [
                      5,
                      0,
                      36,
                      14,
                      320
                    ],
                    [
                      5,
                      1,
                      33,
                      21,
                      320
                    ],
                    [
                      6,
                      0,
                      28,
                      9,
                      320
                    ],
                    [
                      6,
                      1,
                      17,
                      9,
                      320
                    ],
                    [
                      7,
                      0,
                      16,
                      10,
                      320
                    ],
                    [
                      7,
                      1,
                      17,
                      15,
                      320
                    ],
                    [
                      8,
                      0,
                      86,
                      69,
                      320
                    ],
                    [
                      8,
                      1,
                      25,
                      43,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    0.7465277777777778,
                    3.7971230158730154
                  ],
                  "fixed": 478,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "PM",
                  "lost": 354,
                  "mean_pp": 2.2371031746031744,
                  "min_leave_one_pp": 1.7578125,
                  "positive_people": 7,
                  "rational_pp": [
                    2255,
                    1008
                  ],
                  "retention_pass": true,
                  "right": "PP",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "PM-S0": {
                  "by_person_pp": [
                    0.3125,
                    4.821428571428571,
                    4.53125,
                    0.9375,
                    -0.625,
                    4.0625,
                    3.59375,
                    0.3125,
                    1.40625
                  ],
                  "by_seed_pp": [
                    2.951388888888889,
                    1.3492063492063493
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      32,
                      29,
                      320
                    ],
                    [
                      0,
                      1,
                      25,
                      26,
                      320
                    ],
                    [
                      1,
                      0,
                      39,
                      25,
                      280
                    ],
                    [
                      1,
                      1,
                      35,
                      22,
                      280
                    ],
                    [
                      2,
                      0,
                      34,
                      18,
                      320
                    ],
                    [
                      2,
                      1,
                      22,
                      9,
                      320
                    ],
                    [
                      3,
                      0,
                      8,
                      9,
                      320
                    ],
                    [
                      3,
                      1,
                      14,
                      7,
                      320
                    ],
                    [
                      4,
                      0,
                      4,
                      6,
                      320
                    ],
                    [
                      4,
                      1,
                      4,
                      6,
                      320
                    ],
                    [
                      5,
                      0,
                      30,
                      15,
                      320
                    ],
                    [
                      5,
                      1,
                      32,
                      21,
                      320
                    ],
                    [
                      6,
                      0,
                      25,
                      8,
                      320
                    ],
                    [
                      6,
                      1,
                      15,
                      9,
                      320
                    ],
                    [
                      7,
                      0,
                      20,
                      13,
                      320
                    ],
                    [
                      7,
                      1,
                      11,
                      16,
                      320
                    ],
                    [
                      8,
                      0,
                      90,
                      76,
                      320
                    ],
                    [
                      8,
                      1,
                      32,
                      37,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    0.8829365079365079,
                    3.452380952380952
                  ],
                  "fixed": 472,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "PM",
                  "lost": 352,
                  "mean_pp": 2.150297619047619,
                  "min_leave_one_pp": 1.81640625,
                  "positive_people": 8,
                  "rational_pp": [
                    1445,
                    672
                  ],
                  "retention_pass": true,
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "PP-MM": {
                  "by_person_pp": [
                    2.96875,
                    -8.035714285714286,
                    -2.96875,
                    0.9375,
                    2.65625,
                    -3.28125,
                    -0.78125,
                    1.875,
                    -0.625
                  ],
                  "by_seed_pp": [
                    -1.9841269841269842,
                    0.37202380952380953
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      52,
                      45,
                      320
                    ],
                    [
                      0,
                      1,
                      47,
                      35,
                      320
                    ],
                    [
                      1,
                      0,
                      41,
                      63,
                      280
                    ],
                    [
                      1,
                      1,
                      26,
                      49,
                      280
                    ],
                    [
                      2,
                      0,
                      23,
                      31,
                      320
                    ],
                    [
                      2,
                      1,
                      21,
                      32,
                      320
                    ],
                    [
                      3,
                      0,
                      13,
                      12,
                      320
                    ],
                    [
                      3,
                      1,
                      21,
                      16,
                      320
                    ],
                    [
                      4,
                      0,
                      18,
                      7,
                      320
                    ],
                    [
                      4,
                      1,
                      14,
                      8,
                      320
                    ],
                    [
                      5,
                      0,
                      27,
                      41,
                      320
                    ],
                    [
                      5,
                      1,
                      31,
                      38,
                      320
                    ],
                    [
                      6,
                      0,
                      26,
                      30,
                      320
                    ],
                    [
                      6,
                      1,
                      21,
                      22,
                      320
                    ],
                    [
                      7,
                      0,
                      23,
                      25,
                      320
                    ],
                    [
                      7,
                      1,
                      29,
                      15,
                      320
                    ],
                    [
                      8,
                      0,
                      52,
                      75,
                      320
                    ],
                    [
                      8,
                      1,
                      66,
                      47,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -3.120039682539683,
                    1.2152777777777777
                  ],
                  "fixed": 551,
                  "harmed_10": 0,
                  "harmed_5": 1,
                  "incremental_pass": false,
                  "left": "PP",
                  "lost": 591,
                  "mean_pp": -0.8060515873015873,
                  "min_leave_one_pp": -1.2779017857142858,
                  "positive_people": 4,
                  "rational_pp": [
                    -1625,
                    2016
                  ],
                  "retention_pass": false,
                  "right": "MM",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "PP-S0": {
                  "by_person_pp": [
                    0.15625,
                    -1.25,
                    1.40625,
                    0.15625,
                    0.0,
                    -1.25,
                    -0.625,
                    -0.9375,
                    1.5625
                  ],
                  "by_seed_pp": [
                    -0.3472222222222222,
                    0.1736111111111111
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      14,
                      16,
                      320
                    ],
                    [
                      0,
                      1,
                      16,
                      13,
                      320
                    ],
                    [
                      1,
                      0,
                      23,
                      23,
                      280
                    ],
                    [
                      1,
                      1,
                      13,
                      20,
                      280
                    ],
                    [
                      2,
                      0,
                      18,
                      8,
                      320
                    ],
                    [
                      2,
                      1,
                      10,
                      11,
                      320
                    ],
                    [
                      3,
                      0,
                      5,
                      9,
                      320
                    ],
                    [
                      3,
                      1,
                      12,
                      7,
                      320
                    ],
                    [
                      4,
                      0,
                      2,
                      5,
                      320
                    ],
                    [
                      4,
                      1,
                      5,
                      2,
                      320
                    ],
                    [
                      5,
                      0,
                      10,
                      17,
                      320
                    ],
                    [
                      5,
                      1,
                      12,
                      13,
                      320
                    ],
                    [
                      6,
                      0,
                      5,
                      7,
                      320
                    ],
                    [
                      6,
                      1,
                      6,
                      8,
                      320
                    ],
                    [
                      7,
                      0,
                      13,
                      12,
                      320
                    ],
                    [
                      7,
                      1,
                      3,
                      10,
                      320
                    ],
                    [
                      8,
                      0,
                      25,
                      28,
                      320
                    ],
                    [
                      8,
                      1,
                      22,
                      9,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.7118055555555556,
                    0.5729166666666666
                  ],
                  "fixed": 214,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "PP",
                  "lost": 218,
                  "mean_pp": -0.08680555555555555,
                  "min_leave_one_pp": -0.29296875,
                  "positive_people": 4,
                  "rational_pp": [
                    -25,
                    288
                  ],
                  "retention_pass": true,
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": false
                }
              },
              "cost": {
                "PM_over_controls_time": {
                  "M4": 1.6948033652464485,
                  "MM": 1.5662952521702536,
                  "P": 1.0598601542690727,
                  "PP": 1.0068403155007526
                },
                "allocator_ratio": 0.04624262258186506,
                "ambiguous_seed_outer": [
                  [
                    0,
                    0
                  ],
                  [
                    0,
                    1
                  ],
                  [
                    0,
                    2
                  ],
                  [
                    0,
                    3
                  ],
                  [
                    0,
                    4
                  ],
                  [
                    0,
                    6
                  ],
                  [
                    0,
                    8
                  ]
                ],
                "clean_timing_pairs": 11,
                "max_process_peak_ratio": 0.23503506768879465,
                "memory_pass": true,
                "pass": true,
                "process_peak_ratio": 0.23503506768879465,
                "summary": {
                  "M4": {
                    "max_peak_mib": 1297,
                    "median_allocated_mib": 96.61376953125,
                    "median_peak_mib": 1297.0,
                    "median_seconds": 16.982999999999997,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 2,
                    "total_attempt_seconds": 336.699,
                    "total_success_seconds": 336.699
                  },
                  "MM": {
                    "max_peak_mib": 1299,
                    "median_allocated_mib": 96.61376953125,
                    "median_peak_mib": 1297.0,
                    "median_seconds": 18.4135,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 3,
                    "total_attempt_seconds": 369.664,
                    "total_success_seconds": 369.664
                  },
                  "P": {
                    "max_peak_mib": 1539,
                    "median_allocated_mib": 339.33251953125,
                    "median_peak_mib": 1539.0,
                    "median_seconds": 27.499,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 4,
                    "total_attempt_seconds": 543.146,
                    "total_success_seconds": 543.146
                  },
                  "PM": {
                    "max_peak_mib": 1441,
                    "median_allocated_mib": 208.67626953125,
                    "median_peak_mib": 1441.0,
                    "median_seconds": 29.1015,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 3,
                    "total_attempt_seconds": 568.357,
                    "total_success_seconds": 568.357
                  },
                  "PP": {
                    "max_peak_mib": 1541,
                    "median_allocated_mib": 339.23876953125,
                    "median_peak_mib": 1541.0,
                    "median_seconds": 28.836,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 7,
                    "total_attempt_seconds": 561.246,
                    "total_success_seconds": 561.246
                  },
                  "S0": {
                    "max_peak_mib": 6131,
                    "median_allocated_mib": 4512.63916015625,
                    "median_peak_mib": 6131.0,
                    "median_seconds": 86.8775,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 5,
                    "total_attempt_seconds": 1682.1799999999998,
                    "total_success_seconds": 1682.1799999999998
                  }
                },
                "time_lower": 0.3215586181187129,
                "time_ratio": 0.33498736192009254,
                "time_status": "PASS",
                "time_upper": 0.3442179996651345
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [
                  [
                    "fit-S0-BNCI2014004-seed0-outer8",
                    1
                  ]
                ],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "M4": {
                    "selected": {
                      "gradient_l2": 12.999148898654514,
                      "train_acc": 0.8207536676286676,
                      "train_loss": 1.6528762457547361,
                      "val_acc": 0.7194955507455507,
                      "val_ce_original": 0.6117543015215132
                    },
                    "selected_epoch_median": 75.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.358035982979668,
                        "train_acc": 0.6682679473304473,
                        "train_loss": 2.4461260262683586,
                        "val_acc": 0.5511450817700818,
                        "val_ce_original": 0.6875407477219899
                      },
                      "11-20": {
                        "gradient_l2": 13.075449119673834,
                        "train_acc": 0.7577986712361713,
                        "train_loss": 2.0907432791701073,
                        "val_acc": 0.6327579365079364,
                        "val_ce_original": 0.6425229262146684
                      },
                      "21-30": {
                        "gradient_l2": 13.450433415836757,
                        "train_acc": 0.7832305194805195,
                        "train_loss": 1.9157297252504912,
                        "val_acc": 0.6521744227994228,
                        "val_ce_original": 0.6237604072524442
                      },
                      "81-90": {
                        "gradient_l2": 12.432947116427952,
                        "train_acc": 0.8318780814093315,
                        "train_loss": 1.5393157639658008,
                        "val_acc": 0.6763711519961518,
                        "val_ce_original": 0.6302052921719022
                      },
                      "91-100": {
                        "gradient_l2": 12.305285133255852,
                        "train_acc": 0.8381740770803271,
                        "train_loss": 1.5022199046280649,
                        "val_acc": 0.6773304473304473,
                        "val_ce_original": 0.6340174714724223
                      }
                    }
                  },
                  "MM": {
                    "selected": {
                      "gradient_l2": 11.484176715215048,
                      "train_acc": 0.8198345057720058,
                      "train_loss": 1.7704610168933868,
                      "val_acc": 0.7229377104377104,
                      "val_ce_original": 0.5975410375330183
                    },
                    "selected_epoch_median": 87.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.74723211394416,
                        "train_acc": 0.6686557539682538,
                        "train_loss": 2.5168514591234707,
                        "val_acc": 0.5489183501683503,
                        "val_ce_original": 0.6879406114419302
                      },
                      "11-20": {
                        "gradient_l2": 11.964082768228318,
                        "train_acc": 0.7588008808321308,
                        "train_loss": 2.175311050922782,
                        "val_acc": 0.6383988696488696,
                        "val_ce_original": 0.6413436051044198
                      },
                      "21-30": {
                        "gradient_l2": 12.31907587316301,
                        "train_acc": 0.7844651124338625,
                        "train_loss": 2.023385082836504,
                        "val_acc": 0.6570153920153919,
                        "val_ce_original": 0.6201823448141416
                      },
                      "81-90": {
                        "gradient_l2": 10.78478557533688,
                        "train_acc": 0.8352426797739297,
                        "train_loss": 1.7128758190296312,
                        "val_acc": 0.6851860870610871,
                        "val_ce_original": 0.6140192987190352
                      },
                      "91-100": {
                        "gradient_l2": 10.696337321069505,
                        "train_acc": 0.8404719065656565,
                        "train_loss": 1.6808104399067385,
                        "val_acc": 0.685970719095719,
                        "val_ce_original": 0.61380061565174
                      }
                    }
                  },
                  "P": {
                    "selected": {
                      "gradient_l2": 7.343441671795315,
                      "train_acc": 0.7664043710918711,
                      "train_loss": 2.0291373652440527,
                      "val_acc": 0.7181758056758056,
                      "val_ce_original": 0.5752811539504263
                    },
                    "selected_epoch_median": 86.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 7.578476946883732,
                        "train_acc": 0.5923483345358347,
                        "train_loss": 2.6682344108157685,
                        "val_acc": 0.5199729437229437,
                        "val_ce_original": 0.6913372899095216
                      },
                      "11-20": {
                        "gradient_l2": 7.677083739969466,
                        "train_acc": 0.6806132756132757,
                        "train_loss": 2.4486997051592225,
                        "val_acc": 0.6153472222222223,
                        "val_ce_original": 0.6533147141337395
                      },
                      "21-30": {
                        "gradient_l2": 7.604040230645073,
                        "train_acc": 0.7107621602934102,
                        "train_loss": 2.321347654947528,
                        "val_acc": 0.6395917508417508,
                        "val_ce_original": 0.6245607746971978
                      },
                      "81-90": {
                        "gradient_l2": 7.371736966239082,
                        "train_acc": 0.765328808922559,
                        "train_loss": 2.0209540878070724,
                        "val_acc": 0.6790127465127466,
                        "val_ce_original": 0.593117047763533
                      },
                      "91-100": {
                        "gradient_l2": 7.449464077419705,
                        "train_acc": 0.772915389009139,
                        "train_loss": 1.9882916559113397,
                        "val_acc": 0.6837106180856181,
                        "val_ce_original": 0.5894996827675237
                      }
                    }
                  },
                  "PM": {
                    "selected": {
                      "gradient_l2": 8.68735220697191,
                      "train_acc": 0.8153957732082732,
                      "train_loss": 1.9696875972880261,
                      "val_acc": 0.7397246272246272,
                      "val_ce_original": 0.5659792547424635
                    },
                    "selected_epoch_median": 88.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.602382209565905,
                        "train_acc": 0.649745670995671,
                        "train_loss": 2.6166966668323237,
                        "val_acc": 0.5458077801827801,
                        "val_ce_original": 0.6895207544167836
                      },
                      "11-20": {
                        "gradient_l2": 9.655159903897179,
                        "train_acc": 0.751797588985089,
                        "train_loss": 2.3396631536439614,
                        "val_acc": 0.6448815536315536,
                        "val_ce_original": 0.6384952306747436
                      },
                      "21-30": {
                        "gradient_l2": 9.83570560084449,
                        "train_acc": 0.7768220147907647,
                        "train_loss": 2.2103824677953017,
                        "val_acc": 0.6615166546416547,
                        "val_ce_original": 0.6047658196753927
                      },
                      "81-90": {
                        "gradient_l2": 8.746893609894647,
                        "train_acc": 0.821507711038961,
                        "train_loss": 1.9376649418031724,
                        "val_acc": 0.6970616883116882,
                        "val_ce_original": 0.576087424490187
                      },
                      "91-100": {
                        "gradient_l2": 8.583586525917053,
                        "train_acc": 0.8274224386724387,
                        "train_loss": 1.9077725247652444,
                        "val_acc": 0.6994246031746031,
                        "val_ce_original": 0.5751576223307185
                      }
                    }
                  },
                  "PP": {
                    "selected": {
                      "gradient_l2": 6.326732423570421,
                      "train_acc": 0.7585204725829725,
                      "train_loss": 2.199147909879685,
                      "val_acc": 0.7224356661856661,
                      "val_ce_original": 0.5855795062250562
                    },
                    "selected_epoch_median": 87.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 6.708519142203861,
                        "train_acc": 0.5939783249158249,
                        "train_loss": 2.722247560289171,
                        "val_acc": 0.5186880711880713,
                        "val_ce_original": 0.691713972720835
                      },
                      "11-20": {
                        "gradient_l2": 6.29656598303053,
                        "train_acc": 0.6867689544252045,
                        "train_loss": 2.5090262367769522,
                        "val_acc": 0.6156935425685426,
                        "val_ce_original": 0.6553681083023548
                      },
                      "21-30": {
                        "gradient_l2": 6.453127936522167,
                        "train_acc": 0.7148878667628669,
                        "train_loss": 2.3978357941795276,
                        "val_acc": 0.6351776695526694,
                        "val_ce_original": 0.6254227905637688
                      },
                      "81-90": {
                        "gradient_l2": 6.089136864079371,
                        "train_acc": 0.7667424993987493,
                        "train_loss": 2.156708601249589,
                        "val_acc": 0.6801193482443483,
                        "val_ce_original": 0.5883179989953837
                      },
                      "91-100": {
                        "gradient_l2": 6.150062894821167,
                        "train_acc": 0.7739074525012026,
                        "train_loss": 2.13096653814669,
                        "val_acc": 0.6843722943722944,
                        "val_ce_original": 0.5848190469046434
                      }
                    }
                  },
                  "S0": {
                    "selected": {
                      "gradient_l2": 7.25542934735616,
                      "train_acc": 0.7450667388167388,
                      "train_loss": 2.950053192288787,
                      "val_acc": 0.7176376863876864,
                      "val_ce_original": 0.5863816837469736
                    },
                    "selected_epoch_median": 84.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 6.975988230440352,
                        "train_acc": 0.5944285864598364,
                        "train_loss": 3.7253212943783516,
                        "val_acc": 0.5180862193362193,
                        "val_ce_original": 0.6914501402113172
                      },
                      "11-20": {
                        "gradient_l2": 7.229880307780372,
                        "train_acc": 0.6743696639009139,
                        "train_loss": 3.409630578888787,
                        "val_acc": 0.6096623977873978,
                        "val_ce_original": 0.655318159610033
                      },
                      "21-30": {
                        "gradient_l2": 7.239676331149208,
                        "train_acc": 0.7054481571669071,
                        "train_loss": 3.2411751953098515,
                        "val_acc": 0.6389222582972583,
                        "val_ce_original": 0.6284985964496931
                      },
                      "81-90": {
                        "gradient_l2": 6.989780468410916,
                        "train_acc": 0.7632369077681578,
                        "train_loss": 2.8518232718882732,
                        "val_acc": 0.6741795935545934,
                        "val_ce_original": 0.59777461613218
                      },
                      "91-100": {
                        "gradient_l2": 7.098802347977956,
                        "train_acc": 0.7710678210678211,
                        "train_loss": 2.808341642375346,
                        "val_acc": 0.6760624098124098,
                        "val_ce_original": 0.5951283705731233
                      }
                    }
                  }
                }
              },
              "homogeneous": true,
              "risk_pass": true,
              "specificity": true,
              "support": true,
              "unpartitioned": true,
              "utility": true
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": 2.242201278659612,
          "fit_count": 216,
          "fit_seal_sha256": "6f25857e092f739deaecb0d917ddb111bc0e58b67e3c104ba3d15a59f9adffff",
          "hosts_sha256": "5c7d38063ab9ddafe88af63bb7339c2e022be9f109fe2cdd3dbf38ab9d5c0dd2",
          "intake_proof": {
            "analysis_receipt_sha256": "6f542cf17a2147bd7ee6991811926bf0d389829f38e1a4c48ba3c9f6c50d9607",
            "artifact_manifest_sha256": "cfcba11351db0e2749e2108fd0a69cb71422515f5d5886c0818c4c2a3f642018",
            "contract_sha256": "43df5e1f2bceaf386d8ea5df1144be07561d8b98e319309e08c39152023ab88f",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-28_mvcnet_cobanks_lab10-full-w1",
            "transaction_id": "2026-12-28_mvcnet_cobanks_lab10-tx",
            "transfer_bytes": 51867640,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-co-banks-v1",
          "run_id": "2026-12-28_mvcnet_cobanks_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "P",
              "outer": 0,
              "primary_acc_ties": 20,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 88,
              "seed": 0,
              "source_only_shadow_epoch": 93,
              "task_id": "fit-P-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "M4",
              "outer": 1,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 69,
              "seed": 0,
              "source_only_shadow_epoch": 23,
              "task_id": "fit-M4-BNCI2014004-seed0-outer1"
            },
            {
              "arm": "PM",
              "outer": 3,
              "primary_acc_ties": 16,
              "primary_ce_tiebreaks": 13,
              "primary_epoch": 99,
              "seed": 0,
              "source_only_shadow_epoch": 95,
              "task_id": "fit-PM-BNCI2014004-seed0-outer3"
            },
            {
              "arm": "S0",
              "outer": 4,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 96,
              "seed": 0,
              "source_only_shadow_epoch": 65,
              "task_id": "fit-S0-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "PM",
              "outer": 6,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 100,
              "seed": 0,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-PM-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "PP",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 75,
              "seed": 0,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-PP-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "P",
              "outer": 2,
              "primary_acc_ties": 16,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 86,
              "seed": 1,
              "source_only_shadow_epoch": 87,
              "task_id": "fit-P-BNCI2014004-seed1-outer2"
            },
            {
              "arm": "PM",
              "outer": 2,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 91,
              "seed": 1,
              "source_only_shadow_epoch": 54,
              "task_id": "fit-PM-BNCI2014004-seed1-outer2"
            },
            {
              "arm": "P",
              "outer": 5,
              "primary_acc_ties": 18,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 56,
              "seed": 1,
              "source_only_shadow_epoch": 87,
              "task_id": "fit-P-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "PM",
              "outer": 5,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 42,
              "seed": 1,
              "source_only_shadow_epoch": 94,
              "task_id": "fit-PM-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "S0",
              "outer": 5,
              "primary_acc_ties": 15,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 79,
              "seed": 1,
              "source_only_shadow_epoch": 86,
              "task_id": "fit-S0-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "PP",
              "outer": 7,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 100,
              "seed": 1,
              "source_only_shadow_epoch": 79,
              "task_id": "fit-PP-BNCI2014004-seed1-outer7"
            },
            {
              "arm": "MM",
              "outer": 8,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 84,
              "seed": 1,
              "source_only_shadow_epoch": 83,
              "task_id": "fit-MM-BNCI2014004-seed1-outer8"
            },
            {
              "arm": "M4",
              "outer": 8,
              "primary_acc_ties": 17,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 80,
              "seed": 1,
              "source_only_shadow_epoch": 90,
              "task_id": "fit-M4-BNCI2014004-seed1-outer8"
            }
          ],
          "supporting_datasets": 1,
          "transaction_id": "2026-12-28_mvcnet_cobanks_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-co-banks-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-co-banks-v1",
      "closing_run": {
        "analysis_receipt_sha256": "6f542cf17a2147bd7ee6991811926bf0d389829f38e1a4c48ba3c9f6c50d9607",
        "artifact_manifest_sha256": "cfcba11351db0e2749e2108fd0a69cb71422515f5d5886c0818c4c2a3f642018",
        "contract_sha256": "43df5e1f2bceaf386d8ea5df1144be07561d8b98e319309e08c39152023ab88f",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-28_mvcnet_cobanks_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-28_mvcnet_cobanks_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-28_mvcnet_cobanks_lab10-tx",
        "transfer_bytes": 51867640,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "New user grant from 2026-12-29 20:12 +08 for 24h through Dec 30 20:12 +08 including waits. This study has at most 21h, no reset of cumulative wall cost. R142 closed. New within-person CO development on 001 and 004, only Fixed vs S0, Rotate and Whole, Lab10 DataSpace/lzx. agy paused. See ai4s/programs/mvcnet/research/co_allocation_20261229/AUTHORIZATION.md"
    }
  ],
  "campaign": {
    "allowed_transitions": [
      "SCREEN_NEW"
    ],
    "authorization_reason": "New user grant from 2026-12-29 20:12 +08 for 24h through Dec 30 20:12 +08 including waits. This study has at most 21h, no reset of cumulative wall cost. R142 closed. New within-person CO development on 001 and 004, only Fixed vs S0, Rotate and Whole, Lab10 DataSpace/lzx. agy paused. See ai4s/programs/mvcnet/research/co_allocation_20261229/AUTHORIZATION.md",
    "campaign_id": "mvcnet-coduty-v5-20261229",
    "continuation_policy_version": "evidence_to_design_v1",
    "decision_policy": "bounded_continuation_after_research_transition",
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
      "authorization_ref": "ai4s/programs/mvcnet/research/co_allocation_20261229/AUTHORIZATION.md",
      "campaign_id": "mvcnet-coduty-v5-20261229",
      "executor_id": "lab10",
      "recorded_at": "2026-12-29T12:29:53.854621+00:00",
      "research_scope": {
        "allow_new_module": false,
        "allowed_module_ids": [
          "mvcnet.v5.co.duty"
        ],
        "allowed_stages": [
          "full"
        ],
        "data_scope_id": "mvcnet-uep-co-exposed-001-004-v5",
        "question_id": "mvcnet-co-lasting-roles"
      },
      "source_sha256": "72f3eb86f13304627dbc392c48328b2c4b93574ffd408b7438cf028da01750f2"
    },
    "governance_chain_id": "mvcnet-transaction-v5.0",
    "invalid_behavior": "fail_closed_without_advancing",
    "positive_signal_behavior": "require_research_transition_before_next_round",
    "purpose": "user-authorized bounded AI4S campaign",
    "queue_accounting": {
      "2026-12-29_mvcnet_coduty_lab10-full-w1": {
        "contract_sha256": "42d581e1a6d374690f375a9f5049d42f7842d35e59d3da0b0dbf2bf62f9ebea2",
        "queue_seconds": 1.6638743877410889,
        "run_id": "2026-12-29_mvcnet_coduty_lab10-full-w1",
        "transaction_id": "2026-12-29_mvcnet_coduty_lab10-tx"
      }
    },
    "round_decisions": [],
    "started_at": "2026-12-29T12:28:54.261241+00:00"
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
              -0.3797743055555555,
              -0.2712673611111111,
              -0.43402777777777773,
              -0.23871527777777773
            ],
            "mean_accuracy_gain_pp": -0.3761574074074074,
            "mean_ce_gain": -0.015178489716008757,
            "seed_accuracy_gains_pp": [
              -1.2924382716049383,
              0.5401234567901234
            ],
            "subject_accuracy_gains_pp": [
              0.1736111111111111,
              1.8229166666666665,
              0.4340277777777778,
              0.4340277777777777,
              -3.2986111111111107,
              -0.3472222222222222,
              -1.2152777777777777,
              0.08680555555555552,
              -1.4756944444444444
            ]
          },
          "N0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.0321421682098766,
              1.089891975308642
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.021701388888888964,
              -0.07595486111111117,
              0.29296874999999994,
              -0.06510416666666673,
              0.3038194444444444,
              0.13020833333333326,
              -0.13020833333333343,
              0.3797743055555555,
              -0.032552083333333384
            ],
            "mean_accuracy_gain_pp": 0.0868055555555555,
            "mean_ce_gain": -0.004029005509919994,
            "seed_accuracy_gains_pp": [
              -0.32793209876543217,
              0.5015432098765432
            ],
            "subject_accuracy_gains_pp": [
              0.9548611111111112,
              1.3888888888888888,
              -1.5625,
              1.3020833333333333,
              -1.6493055555555558,
              -0.26041666666666663,
              1.8229166666666667,
              -2.2569444444444446,
              1.0416666666666665
            ]
          },
          "P0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.9483024691358024,
              1.7169415509259331
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.05425347222222221,
              -0.04340277777777776,
              -0.7161458333333334,
              -0.35807291666666663,
              0.22786458333333337,
              -0.4991319444444444,
              0.18446180555555558,
              -0.4448784722222222,
              0.054253472222222265
            ],
            "mean_accuracy_gain_pp": -0.18325617283950615,
            "mean_ce_gain": -0.04262437858586407,
            "seed_accuracy_gains_pp": [
              0.17361111111111108,
              -0.5401234567901234
            ],
            "subject_accuracy_gains_pp": [
              -1.2152777777777777,
              -1.3020833333333333,
              4.079861111111112,
              1.2152777777777777,
              -3.4722222222222223,
              2.34375,
              -3.125,
              1.909722222222222,
              -2.0833333333333335
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.3213734567901234,
              1.7746913580246912
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.390625,
              0.6076388888888888,
              -0.23871527777777776,
              0.11935763888888887,
              0.23871527777777776,
              -0.11935763888888892,
              0.45572916666666663,
              -0.010850694444444475,
              0.29296875
            ],
            "mean_accuracy_gain_pp": 0.1929012345679012,
            "mean_ce_gain": -0.027445888869855314,
            "seed_accuracy_gains_pp": [
              1.4660493827160495,
              -1.0802469135802468
            ],
            "subject_accuracy_gains_pp": [
              -1.3888888888888888,
              -3.125,
              3.645833333333333,
              0.78125,
              -0.17361111111111116,
              2.6909722222222223,
              -1.9097222222222223,
              1.8229166666666667,
              -0.6076388888888888
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.8294753086419753,
              1.417824074074074
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.368923611111111,
              0.5316840277777777,
              0.05425347222222214,
              0.05425347222222214,
              0.5425347222222221,
              0.01085069444444435,
              0.3255208333333332,
              0.368923611111111,
              0.2604166666666666
            ],
            "mean_accuracy_gain_pp": 0.2797067901234567,
            "mean_ce_gain": -0.03147489437977531,
            "seed_accuracy_gains_pp": [
              1.1381172839506173,
              -0.5787037037037037
            ],
            "subject_accuracy_gains_pp": [
              -0.4340277777777778,
              -1.7361111111111112,
              2.083333333333333,
              2.083333333333333,
              -1.8229166666666667,
              2.4305555555555554,
              -0.08680555555555558,
              -0.4340277777777777,
              0.4340277777777777
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [
          "N0-S0",
          "C0-S0",
          "N0-C0"
        ],
        "primary_contrasts": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "round_id": "mvcnet-dual-atom-screen-lab10-r4"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-dual-atom-screen-lab10-r4_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-dual-atom-screen-lab10-r4",
      "round_id": "mvcnet-dual-atom-screen-lab10-r4",
      "run": {
        "bundle_id": "2026-09-24_mvcnet_mv03_lab10_bundle_r4",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 1,
        "estimated_training_hours": 0.062,
        "execution_mode": "agent_managed",
        "executor_id": "lab10",
        "planned_units": 149,
        "recorded_at": "2026-09-24T01:40:59.804767+00:00",
        "retry_of": "2026-09-23_mvcnet_mv03_lab10_r3-full-w1",
        "round_id": "mvcnet-dual-atom-screen-lab10-r4",
        "run_prefix": "2026-09-24_mvcnet_mv03_lab10_r4",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-24T01:41:19.642897+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-24T01:41:20.743055+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T01:41:33.191371+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "00283c8161394537060b277a1abdc92d37884528fd80ec4bcb3d3617b3debe81",
                "execution_seconds": 8.894522905349731,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
                "transaction_id": "mvcnet-dual-atom-tx-20260924-r4",
                "waiting_for_resources": false,
                "wall_seconds": 8.894522905349731
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T01:43:07.296272+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "00283c8161394537060b277a1abdc92d37884528fd80ec4bcb3d3617b3debe81",
                "execution_seconds": 45.561349868774414,
                "queue_seconds": 9.631254196166992,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
                "transaction_id": "mvcnet-dual-atom-tx-20260924-r4",
                "waiting_for_resources": false,
                "wall_seconds": 55.192604064941406
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-24T01:44:07.662370+00:00",
            "result": {
              "artifact_manifest_sha256": "417737db7572bb6279f224ef1cfe9aa442342c587b4c62536392d1034930fe8f",
              "contract_sha256": "00283c8161394537060b277a1abdc92d37884528fd80ec4bcb3d3617b3debe81",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
              "transaction_id": "mvcnet-dual-atom-tx-20260924-r4",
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
              -0.81030574845679,
              0.5304783950617284
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260924,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.0217013888888889,
              -0.10850694444444445,
              -0.23871527777777776,
              -0.13020833333333331,
              -0.10850694444444445,
              -0.16276041666666666,
              -0.1736111111111111,
              -0.2495659722222222,
              -0.4123263888888889
            ],
            "mean_accuracy_gain_pp": -0.1736111111111111,
            "mean_ce_gain": 0.010962313023067272,
            "seed_accuracy_gains_pp": [
              -0.05787037037037037,
              -0.28935185185185186
            ],
            "subject_accuracy_gains_pp": [
              -1.7361111111111112,
              -0.6944444444444444,
              0.3472222222222222,
              -0.5208333333333334,
              -0.6944444444444444,
              -0.26041666666666663,
              -0.17361111111111113,
              0.4340277777777778,
              1.7361111111111112
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.54320987654321,
              3.115354938271605
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260924,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.5208333333333333,
              0.2821180555555555,
              0.35807291666666663,
              0.7161458333333333,
              0.48828124999999994,
              -0.6944444444444445,
              0.19531249999999994,
              0.44487847222222215,
              0.7269965277777778
            ],
            "mean_accuracy_gain_pp": 0.33757716049382713,
            "mean_ce_gain": 0.09419447174788062,
            "seed_accuracy_gains_pp": [
              -0.03858024691358022,
              0.7137345679012346
            ],
            "subject_accuracy_gains_pp": [
              -1.1284722222222223,
              0.78125,
              0.17361111111111116,
              -2.6909722222222223,
              -0.8680555555555555,
              8.59375,
              1.4756944444444444,
              -0.5208333333333333,
              -2.777777777777778
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.7746913580246912,
              2.903163580246914
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260924,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.5425347222222223,
              0.17361111111111124,
              0.119357638888889,
              0.5859375000000001,
              0.3797743055555557,
              -0.857204861111111,
              0.02170138888888902,
              0.1953125000000001,
              0.314670138888889
            ],
            "mean_accuracy_gain_pp": 0.16396604938271617,
            "mean_ce_gain": 0.10515678477094789,
            "seed_accuracy_gains_pp": [
              -0.0964506172839506,
              0.4243827160493827
            ],
            "subject_accuracy_gains_pp": [
              -2.864583333333333,
              0.08680555555555555,
              0.5208333333333334,
              -3.2118055555555554,
              -1.5625,
              8.333333333333334,
              1.3020833333333333,
              -0.08680555555555555,
              -1.0416666666666667
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [
          "N0-S0"
        ],
        "primary_contrasts": [
          "P0-S0",
          "P0-N0"
        ],
        "round_id": "mvcnet-source-risk-screen-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-risk-screen-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-risk-screen-lab10-r1",
      "round_id": "mvcnet-source-risk-screen-lab10-r1",
      "run": {
        "bundle_id": "2026-09-24_mvcnet_source_risk_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-24T14:16:53.633586+00:00",
        "round_id": "mvcnet-source-risk-screen-lab10-r1",
        "run_prefix": "2026-09-24_mvcnet_source_risk_lab10_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-24T14:18:41.367778+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_mvcnet_source_risk_lab10_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-24T14:18:44.150550+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_mvcnet_source_risk_lab10_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T14:19:14.077709+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-24_mvcnet_source_risk_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "228d6d2c448996df946c88d03b0be401a71ebe8a46e630a1ca8e5e145d9373a6",
                "execution_seconds": 7.046514272689819,
                "queue_seconds": 20.16990876197815,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_mvcnet_source_risk_lab10_r1-full-w1",
                "transaction_id": "mvcnet-source-risk-tx-20260924-r1",
                "waiting_for_resources": true,
                "wall_seconds": 27.21642303466797
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T02:21:22.277306+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-24_mvcnet_source_risk_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "228d6d2c448996df946c88d03b0be401a71ebe8a46e630a1ca8e5e145d9373a6",
                "execution_seconds": 24378.74681687355,
                "queue_seconds": 3072.5465037822723,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_mvcnet_source_risk_lab10_r1-full-w1",
                "transaction_id": "mvcnet-source-risk-tx-20260924-r1",
                "waiting_for_resources": false,
                "wall_seconds": 27451.293320655823
              }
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
              -6.25,
              -1.6203703703703705
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260925,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 3,
            "loo_accuracy_gains_pp": [
              -3.9605034722222223,
              -4.448784722222222,
              -3.396267361111111,
              -4.58984375,
              -3.851996527777778,
              -4.134114583333334,
              -3.80859375,
              -3.9388020833333335,
              -3.3745659722222223
            ],
            "mean_accuracy_gain_pp": -3.9448302469135803,
            "mean_ce_gain": -0.3637385992613175,
            "seed_accuracy_gains_pp": [
              -4.417438271604938,
              -3.4722222222222223
            ],
            "subject_accuracy_gains_pp": [
              -3.8194444444444446,
              0.08680555555555558,
              -8.333333333333334,
              1.2152777777777777,
              -4.6875,
              -2.4305555555555554,
              -5.034722222222222,
              -3.993055555555556,
              -8.506944444444445
            ]
          },
          "P0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.6397810570987654,
              3.9544753086419755
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260925,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              1.2152777777777777,
              0.8246527777777778,
              1.1827256944444444,
              1.2044270833333335,
              0.021701388888888895,
              0.44487847222222227,
              0.7378472222222223,
              1.3888888888888888,
              1.66015625
            ],
            "mean_accuracy_gain_pp": 0.9645061728395062,
            "mean_ce_gain": -0.8560617309298628,
            "seed_accuracy_gains_pp": [
              1.871141975308642,
              0.05787037037037038
            ],
            "subject_accuracy_gains_pp": [
              -1.0416666666666665,
              2.0833333333333335,
              -0.78125,
              -0.9548611111111112,
              8.506944444444445,
              5.121527777777778,
              2.7777777777777777,
              -2.4305555555555554,
              -4.600694444444445
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -7.1856915509259265,
              0.8680555555555554
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260925,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 3,
            "loo_accuracy_gains_pp": [
              -2.7452256944444446,
              -3.6241319444444446,
              -2.213541666666667,
              -3.3854166666666665,
              -3.830295138888889,
              -3.689236111111111,
              -3.0707465277777777,
              -2.549913194444444,
              -1.714409722222222
            ],
            "mean_accuracy_gain_pp": -2.980324074074074,
            "mean_ce_gain": -1.2198003301911804,
            "seed_accuracy_gains_pp": [
              -2.5462962962962963,
              -3.414351851851852
            ],
            "subject_accuracy_gains_pp": [
              -4.861111111111111,
              2.170138888888889,
              -9.114583333333332,
              0.2604166666666667,
              3.819444444444444,
              2.690972222222222,
              -2.2569444444444446,
              -6.423611111111112,
              -13.10763888888889
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [
          "C0-S0"
        ],
        "primary_contrasts": [
          "P0-S0",
          "P0-C0"
        ],
        "round_id": "mvcnet-channel-bilinear-screen-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-channel-bilinear-screen-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-channel-bilinear-screen-lab10-r1",
      "round_id": "mvcnet-channel-bilinear-screen-lab10-r1",
      "run": {
        "bundle_id": "2026-09-25_mvcnet_channel_bilinear_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-25T03:10:49.166729+00:00",
        "round_id": "mvcnet-channel-bilinear-screen-lab10-r1",
        "run_prefix": "2026-09-25_mvcnet_channel_bilinear_lab10_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-25T03:11:45.313797+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_mvcnet_channel_bilinear_lab10_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-25T03:11:47.400630+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_mvcnet_channel_bilinear_lab10_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T03:12:11.353773+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-25_mvcnet_channel_bilinear_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6b20b45d9b9e58df44a0b42261a6c13a54e31a357d8c68da4b60b273cba60d56",
                "execution_seconds": 7.657834053039551,
                "queue_seconds": 12.738386154174805,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_mvcnet_channel_bilinear_lab10_r1-full-w1",
                "transaction_id": "mvcnet-channel-bilinear-tx-20260925-r1",
                "waiting_for_resources": true,
                "wall_seconds": 20.396220207214355
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T09:12:11.371675+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-25_mvcnet_channel_bilinear_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "6b20b45d9b9e58df44a0b42261a6c13a54e31a357d8c68da4b60b273cba60d56",
                "execution_seconds": 17180.323969602585,
                "queue_seconds": 3147.5613884925842,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_mvcnet_channel_bilinear_lab10_r1-full-w1",
                "transaction_id": "mvcnet-channel-bilinear-tx-20260925-r1",
                "waiting_for_resources": false,
                "wall_seconds": 20327.88535809517
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-25T09:18:35.007174+00:00",
            "result": {
              "artifact_manifest_sha256": "11f32ef434896e08eb6802eac58e18751f66fa35cfa51a703ab23733c01e60e5",
              "contract_sha256": "6b20b45d9b9e58df44a0b42261a6c13a54e31a357d8c68da4b60b273cba60d56",
              "run_id": "2026-09-25_mvcnet_channel_bilinear_lab10_r1-full-w1",
              "transaction_id": "mvcnet-channel-bilinear-tx-20260925-r1",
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
              -3.8001543209876543,
              -0.9452160493827162
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260925,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 1,
            "loo_accuracy_gains_pp": [
              -2.3871527777777777,
              -2.430555555555556,
              -2.235243055555556,
              -2.6475694444444446,
              -2.0941840277777777,
              -2.7018229166666665,
              -1.877170138888889,
              -2.235243055555556,
              -2.3980034722222223
            ],
            "mean_accuracy_gain_pp": -2.334104938271605,
            "mean_ce_gain": -0.05590393767796447,
            "seed_accuracy_gains_pp": [
              -0.925925925925926,
              -3.742283950617284
            ],
            "subject_accuracy_gains_pp": [
              -1.9097222222222223,
              -1.5625,
              -3.125,
              0.17361111111111105,
              -4.253472222222222,
              0.6076388888888884,
              -5.989583333333333,
              -3.125,
              -1.8229166666666667
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.12550636574074073,
              2.662037037037037
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260925,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "positive",
            "gates_passed": true,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              1.1827256944444444,
              1.3997395833333333,
              1.07421875,
              1.8229166666666667,
              1.3563368055555556,
              0.954861111111111,
              1.3888888888888888,
              1.46484375,
              1.2478298611111112
            ],
            "mean_accuracy_gain_pp": 1.3213734567901234,
            "mean_ce_gain": -0.018296136960193457,
            "seed_accuracy_gains_pp": [
              1.1766975308641976,
              1.4660493827160495
            ],
            "subject_accuracy_gains_pp": [
              2.4305555555555554,
              0.6944444444444444,
              3.298611111111111,
              -2.6909722222222223,
              1.0416666666666667,
              4.253472222222222,
              0.7812499999999999,
              0.17361111111111116,
              1.9097222222222223
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -2.912808641975309,
              1.128472222222222
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260925,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 1,
            "loo_accuracy_gains_pp": [
              -1.2044270833333335,
              -1.0308159722222223,
              -1.1610243055555558,
              -0.8246527777777779,
              -0.7378472222222224,
              -1.7469618055555558,
              -0.4882812500000001,
              -0.7703993055555557,
              -1.1501736111111114
            ],
            "mean_accuracy_gain_pp": -1.0127314814814816,
            "mean_ce_gain": -0.07420007463815792,
            "seed_accuracy_gains_pp": [
              0.25077160493827155,
              -2.2762345679012346
            ],
            "subject_accuracy_gains_pp": [
              0.5208333333333333,
              -0.8680555555555556,
              0.17361111111111094,
              -2.517361111111111,
              -3.2118055555555554,
              4.861111111111111,
              -5.208333333333334,
              -2.9513888888888893,
              0.08680555555555558
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [
          "N0-S0"
        ],
        "primary_contrasts": [
          "P0-S0",
          "P0-N0"
        ],
        "round_id": "mvcnet-ordered-pool-screen-lab10-r2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-ordered-pool-screen-lab10-r2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-ordered-pool-screen-lab10-r2",
      "round_id": "mvcnet-ordered-pool-screen-lab10-r2",
      "run": {
        "bundle_id": "2026-09-25_mvcnet_ordered_pool_lab10_bundle_r2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 56,
        "estimated_training_hours": 3.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-25T15:11:53.754479+00:00",
        "retry_of": "2026-09-25_mvcnet_ordered_pool_lab10_r1-full-w1",
        "round_id": "mvcnet-ordered-pool-screen-lab10-r2",
        "run_prefix": "2026-09-25_mvcnet_ordered_pool_lab10_r2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-25T15:12:41.104754+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-25T15:13:56.679824+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T15:14:26.524469+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "00fbfc7bca868afd7b304f0d45b6a80a0e85a36f86e0bfc0dfdb86921d79f763",
                "execution_seconds": 22.07349133491516,
                "queue_seconds": 3.5101680755615234,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ordered-pool-tx-20260925-r2",
                "waiting_for_resources": true,
                "wall_seconds": 25.583659410476685
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T15:54:31.896332+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "00fbfc7bca868afd7b304f0d45b6a80a0e85a36f86e0bfc0dfdb86921d79f763",
                "execution_seconds": 1905.6281459331512,
                "queue_seconds": 521.7387149333954,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ordered-pool-tx-20260925-r2",
                "waiting_for_resources": false,
                "wall_seconds": 2427.3668608665466
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T16:41:06.511570+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "00fbfc7bca868afd7b304f0d45b6a80a0e85a36f86e0bfc0dfdb86921d79f763",
                "execution_seconds": 4675.343775033951,
                "queue_seconds": 546.4507944583893,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ordered-pool-tx-20260925-r2",
                "waiting_for_resources": false,
                "wall_seconds": 5221.79456949234
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T17:28:33.479398+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "00fbfc7bca868afd7b304f0d45b6a80a0e85a36f86e0bfc0dfdb86921d79f763",
                "execution_seconds": 7522.671271085739,
                "queue_seconds": 546.4507944583893,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ordered-pool-tx-20260925-r2",
                "waiting_for_resources": false,
                "wall_seconds": 8069.122065544128
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-26T03:18:27.060356+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "00fbfc7bca868afd7b304f0d45b6a80a0e85a36f86e0bfc0dfdb86921d79f763",
                "execution_seconds": 9862.262130737305,
                "queue_seconds": 763.5263221263885,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ordered-pool-tx-20260925-r2",
                "waiting_for_resources": false,
                "wall_seconds": 10625.788452863693
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-26T03:19:51.291757+00:00",
            "result": {
              "artifact_manifest_sha256": "863cb239feaa8cfab694035de70b54ef7043b19210e63bb4a0be7186d42e4694",
              "contract_sha256": "00fbfc7bca868afd7b304f0d45b6a80a0e85a36f86e0bfc0dfdb86921d79f763",
              "run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
              "transaction_id": "mvcnet-ordered-pool-tx-20260925-r2",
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
              -5.835262345679013,
              -1.5142746913580247
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260926,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 4,
            "loo_accuracy_gains_pp": [
              -3.407118055555556,
              -3.884548611111111,
              -3.2769097222222223,
              -4.1015625,
              -3.493923611111111,
              -4.025607638888889,
              -4.210069444444445,
              -3.125,
              -3.5481770833333335
            ],
            "mean_accuracy_gain_pp": -3.6747685185185186,
            "mean_ce_gain": 0.02273842374535158,
            "seed_accuracy_gains_pp": [
              -3.858024691358025,
              -3.4915123456790127
            ],
            "subject_accuracy_gains_pp": [
              -5.815972222222222,
              -1.996527777777778,
              -6.857638888888889,
              -0.2604166666666665,
              -5.121527777777778,
              -0.8680555555555556,
              0.6076388888888888,
              -8.072916666666668,
              -4.6875
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -21.171031057098762,
              -10.532286844135795
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260926,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 9,
            "loo_accuracy_gains_pp": [
              -14.637586805555555,
              -17.01388888888889,
              -15.11501736111111,
              -16.03732638888889,
              -16.72092013888889,
              -17.13324652777778,
              -14.854600694444445,
              -15.15842013888889,
              -16.297743055555554
            ],
            "mean_accuracy_gain_pp": -15.885416666666666,
            "mean_ce_gain": -0.20233032485590857,
            "seed_accuracy_gains_pp": [
              -15.64429012345679,
              -16.126543209876544
            ],
            "subject_accuracy_gains_pp": [
              -25.868055555555557,
              -6.857638888888889,
              -22.04861111111111,
              -14.67013888888889,
              -9.20138888888889,
              -5.902777777777778,
              -24.131944444444443,
              -21.701388888888886,
              -12.586805555555557
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -25.964506172839506,
              -13.213734567901236
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260926,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 9,
            "loo_accuracy_gains_pp": [
              -18.04470486111111,
              -20.8984375,
              -18.391927083333336,
              -20.13888888888889,
              -20.21484375,
              -21.158854166666668,
              -19.06467013888889,
              -18.28342013888889,
              -19.84592013888889
            ],
            "mean_accuracy_gain_pp": -19.560185185185187,
            "mean_ce_gain": -0.17959190111055698,
            "seed_accuracy_gains_pp": [
              -19.502314814814813,
              -19.618055555555557
            ],
            "subject_accuracy_gains_pp": [
              -31.68402777777778,
              -8.854166666666666,
              -28.90625,
              -14.930555555555555,
              -14.322916666666668,
              -6.770833333333334,
              -23.524305555555557,
              -29.774305555555557,
              -17.274305555555557
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [
          "N0-S0"
        ],
        "primary_contrasts": [
          "P0-S0",
          "P0-N0"
        ],
        "round_id": "mvcnet-temporal-tied-head-screen-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-temporal-tied-head-screen-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-temporal-tied-head-screen-lab10-r1",
      "round_id": "mvcnet-temporal-tied-head-screen-lab10-r1",
      "run": {
        "bundle_id": "2026-09-26_mvcnet_temporal_tied_head_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-26T09:09:22.252902+00:00",
        "round_id": "mvcnet-temporal-tied-head-screen-lab10-r1",
        "run_prefix": "2026-09-26_mvcnet_temporal_tied_head_lab10_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-26T12:19:58.523884+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-26_mvcnet_temporal_tied_head_lab10_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-26T12:20:03.866900+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-26_mvcnet_temporal_tied_head_lab10_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-26T12:22:21.145732+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-26_mvcnet_temporal_tied_head_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "430920fb1d3bef31e1ee6eae99770140e2ddcdf666045304f95c55c70ca66049",
                "execution_seconds": 7.168579339981079,
                "queue_seconds": 127.25073575973511,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-26_mvcnet_temporal_tied_head_lab10_r1-full-w1",
                "transaction_id": "mvcnet-temporal-tied-head-tx-20260926-r1",
                "waiting_for_resources": true,
                "wall_seconds": 134.4193150997162
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T02:27:58.775566+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-26_mvcnet_temporal_tied_head_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "430920fb1d3bef31e1ee6eae99770140e2ddcdf666045304f95c55c70ca66049",
                "execution_seconds": 14000.336123228073,
                "queue_seconds": 20281.91461777687,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-26_mvcnet_temporal_tied_head_lab10_r1-full-w1",
                "transaction_id": "mvcnet-temporal-tied-head-tx-20260926-r1",
                "waiting_for_resources": false,
                "wall_seconds": 34282.250741004944
              }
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
              -3.433641975308642,
              -0.3665123456790123
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260927,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 1,
            "loo_accuracy_gains_pp": [
              -1.66015625,
              -1.9748263888888888,
              -2.224392361111111,
              -2.2026909722222223,
              -1.6710069444444444,
              -1.909722222222222,
              -1.3671875,
              -1.7795138888888888,
              -1.8771701388888888
            ],
            "mean_accuracy_gain_pp": -1.8518518518518519,
            "mean_ce_gain": -0.004176504884942577,
            "seed_accuracy_gains_pp": [
              -0.7137345679012346,
              -2.989969135802469
            ],
            "subject_accuracy_gains_pp": [
              -3.3854166666666665,
              -0.8680555555555556,
              1.1284722222222223,
              0.9548611111111112,
              -3.298611111111111,
              -1.388888888888889,
              -5.729166666666667,
              -2.4305555555555554,
              -1.6493055555555554
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.9675925925925926,
              0.5690586419753086
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260927,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -1.0416666666666667,
              -0.5750868055555556,
              -0.24956597222222224,
              -0.48828125,
              -0.6944444444444444,
              -0.5750868055555556,
              -0.8138020833333333,
              -0.7921006944444444,
              -0.7595486111111112
            ],
            "mean_accuracy_gain_pp": -0.6655092592592593,
            "mean_ce_gain": -0.07789039829585352,
            "seed_accuracy_gains_pp": [
              -1.1188271604938271,
              -0.2121913580246913
            ],
            "subject_accuracy_gains_pp": [
              2.34375,
              -1.3888888888888888,
              -3.9930555555555554,
              -2.0833333333333335,
              -0.4340277777777778,
              -1.3888888888888888,
              0.5208333333333333,
              0.3472222222222222,
              0.08680555555555558
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -3.510923032407407,
              -1.6493055555555556
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260927,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 1,
            "loo_accuracy_gains_pp": [
              -2.7018229166666665,
              -2.549913194444444,
              -2.473958333333333,
              -2.6909722222222223,
              -2.365451388888889,
              -2.4848090277777777,
              -2.180989583333333,
              -2.571614583333333,
              -2.63671875
            ],
            "mean_accuracy_gain_pp": -2.517361111111111,
            "mean_ce_gain": -0.0820669031807961,
            "seed_accuracy_gains_pp": [
              -1.8325617283950617,
              -3.2021604938271606
            ],
            "subject_accuracy_gains_pp": [
              -1.0416666666666667,
              -2.2569444444444446,
              -2.864583333333333,
              -1.128472222222222,
              -3.732638888888889,
              -2.7777777777777777,
              -5.208333333333333,
              -2.083333333333333,
              -1.5625
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [
          "N0-S0"
        ],
        "primary_contrasts": [
          "P0-S0",
          "P0-N0"
        ],
        "round_id": "mvcnet-spatial-locality-screen-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-spatial-locality-screen-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-spatial-locality-screen-lab10-r1",
      "round_id": "mvcnet-spatial-locality-screen-lab10-r1",
      "run": {
        "bundle_id": "2026-09-27_mvcnet_spatial_locality_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-27T03:06:19.389366+00:00",
        "round_id": "mvcnet-spatial-locality-screen-lab10-r1",
        "run_prefix": "2026-09-27_mvcnet_spatial_locality_lab10_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-27T03:07:02.677788+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_mvcnet_spatial_locality_lab10_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-27T03:07:04.688432+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_mvcnet_spatial_locality_lab10_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T03:07:33.506627+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-27_mvcnet_spatial_locality_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "57b87dd86d7e08e520824988b48ea42af383c5e65594fc52d08c92e568c79f5d",
                "execution_seconds": 7.288430213928223,
                "queue_seconds": 18.098403692245483,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_mvcnet_spatial_locality_lab10_r1-full-w1",
                "transaction_id": "mvcnet-spatial-locality-tx-20260927-r1",
                "waiting_for_resources": true,
                "wall_seconds": 25.386833906173706
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T07:55:47.502946+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-27_mvcnet_spatial_locality_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "57b87dd86d7e08e520824988b48ea42af383c5e65594fc52d08c92e568c79f5d",
                "execution_seconds": 10022.822256565094,
                "queue_seconds": 186.22122168540955,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_mvcnet_spatial_locality_lab10_r1-full-w1",
                "transaction_id": "mvcnet-spatial-locality-tx-20260927-r1",
                "waiting_for_resources": false,
                "wall_seconds": 10209.043478250504
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "P0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.6944444444444444,
              0.6076388888888888
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260927,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.043402777777777804,
              0.11935763888888885,
              0.054253472222222196,
              -0.17361111111111113,
              -0.09765625000000001,
              0.021701388888888853,
              0.04340277777777775,
              -0.22786458333333337,
              -0.13020833333333337
            ],
            "mean_accuracy_gain_pp": -0.048225308641975335,
            "mean_ce_gain": -0.011768186896412272,
            "seed_accuracy_gains_pp": [
              -0.308641975308642,
              0.21219135802469133
            ],
            "subject_accuracy_gains_pp": [
              -0.08680555555555558,
              -1.3888888888888888,
              -0.8680555555555556,
              0.954861111111111,
              0.3472222222222221,
              -0.6076388888888888,
              -0.78125,
              1.3888888888888888,
              0.6076388888888888
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.369598765432099,
              1.6782407407407407
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260927,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.021701388888888867,
              0.5750868055555556,
              0.18446180555555555,
              0.45572916666666663,
              0.2170138888888889,
              0.06510416666666666,
              0.7269965277777778,
              -0.06510416666666671,
              0.07595486111111113
            ],
            "mean_accuracy_gain_pp": 0.2507716049382716,
            "mean_ce_gain": -0.03775216894831704,
            "seed_accuracy_gains_pp": [
              -0.2314814814814815,
              0.7330246913580247
            ],
            "subject_accuracy_gains_pp": [
              2.0833333333333335,
              -2.34375,
              0.78125,
              -1.3888888888888888,
              0.5208333333333333,
              1.7361111111111112,
              -3.559027777777778,
              2.777777777777778,
              1.6493055555555554
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [],
        "primary_contrasts": [
          "P0-S0",
          "P0-C0"
        ],
        "round_id": "mvcnet-cosine-readout-screen-lab10-r2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cosine-readout-screen-lab10-r2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-cosine-readout-screen-lab10-r2",
      "round_id": "mvcnet-cosine-readout-screen-lab10-r2",
      "run": {
        "bundle_id": "2026-09-27_mvcnet_cosine_readout_lab10_bundle_r2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-27T08:57:03.778664+00:00",
        "round_id": "mvcnet-cosine-readout-screen-lab10-r2",
        "run_prefix": "2026-09-27_mvcnet_cosine_readout_lab10_r2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-27T08:57:54.917221+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-27T08:57:57.083635+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T08:58:21.772828+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "21d14cbd7b5fd6b9b3154d8613de3125116372b534035652042a51f3df7f403f",
                "execution_seconds": 19.049607753753662,
                "queue_seconds": 3.2671587467193604,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1",
                "transaction_id": "mvcnet-cosine-readout-tx-20260927-r2",
                "waiting_for_resources": false,
                "wall_seconds": 22.316766500473022
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T08:59:28.842217+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "21d14cbd7b5fd6b9b3154d8613de3125116372b534035652042a51f3df7f403f",
                "execution_seconds": 53.8481879234314,
                "queue_seconds": 35.57124400138855,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1",
                "transaction_id": "mvcnet-cosine-readout-tx-20260927-r2",
                "waiting_for_resources": false,
                "wall_seconds": 89.41943192481995
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T09:00:26.255192+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "21d14cbd7b5fd6b9b3154d8613de3125116372b534035652042a51f3df7f403f",
                "execution_seconds": 107.58514380455017,
                "queue_seconds": 39.21762561798096,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1",
                "transaction_id": "mvcnet-cosine-readout-tx-20260927-r2",
                "waiting_for_resources": false,
                "wall_seconds": 146.80276942253113
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T15:20:59.647163+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "21d14cbd7b5fd6b9b3154d8613de3125116372b534035652042a51f3df7f403f",
                "execution_seconds": 13549.23893070221,
                "queue_seconds": 5617.021144866943,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_mvcnet_cosine_readout_lab10_r2-full-w1",
                "transaction_id": "mvcnet-cosine-readout-tx-20260927-r2",
                "waiting_for_resources": false,
                "wall_seconds": 19166.260075569153
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -5.131172839506173,
              3.8676697530864197
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260927,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 1,
            "loo_accuracy_gains_pp": [
              -0.390625,
              -0.15190972222222227,
              -0.04340277777777779,
              0.1736111111111111,
              -1.0308159722222223,
              -0.4448784722222222,
              -0.1736111111111111,
              1.9422743055555556,
              0.20616319444444442
            ],
            "mean_accuracy_gain_pp": 0.009645061728395053,
            "mean_ce_gain": 0.03130651560503249,
            "seed_accuracy_gains_pp": [
              3.240740740740741,
              -3.2214506172839505
            ],
            "subject_accuracy_gains_pp": [
              3.2118055555555554,
              1.3020833333333335,
              0.4340277777777778,
              -1.3020833333333333,
              8.333333333333334,
              3.645833333333333,
              1.4756944444444444,
              -15.45138888888889,
              -1.5625
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -6.095679012345679,
              2.006172839506173
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260927,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 2,
            "loo_accuracy_gains_pp": [
              -1.4865451388888886,
              -1.5842013888888886,
              -1.7469618055555554,
              -1.5082465277777775,
              -1.399739583333333,
              -1.985677083333333,
              -1.9639756944444442,
              0.39062500000000017,
              -0.7812499999999998
            ],
            "mean_accuracy_gain_pp": -1.3406635802469133,
            "mean_ce_gain": 0.015391526851142565,
            "seed_accuracy_gains_pp": [
              0.9452160493827162,
              -3.626543209876543
            ],
            "subject_accuracy_gains_pp": [
              -0.17361111111111105,
              0.607638888888889,
              1.9097222222222223,
              0.0,
              -0.8680555555555556,
              3.8194444444444446,
              3.6458333333333335,
              -15.190972222222221,
              -5.815972222222221
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [],
        "primary_contrasts": [
          "P0-S0",
          "P0-N0"
        ],
        "round_id": "mvcnet-conv-sam-screen-lab10-r7"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r7_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-conv-sam-screen-lab10-r7",
      "round_id": "mvcnet-conv-sam-screen-lab10-r7",
      "run": {
        "bundle_id": "2026-09-27_mvcnet_conv_sam_lab10_bundle_r7",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.25,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 4,
        "recorded_at": "2026-09-29T13:32:37.048443+00:00",
        "round_id": "mvcnet-conv-sam-screen-lab10-r7",
        "run_prefix": "2026-09-27_mvcnet_conv_sam_lab10_r7",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-29T13:35:07.827534+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_mvcnet_conv_sam_lab10_r7-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-29T13:38:21.984609+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_mvcnet_conv_sam_lab10_r7-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T13:38:46.379209+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-27_mvcnet_conv_sam_lab10_r7-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "9602f44fcb743179f53887d9ec1252bfcdda90776e9873b86f8fe3553b60ffbf",
                "execution_seconds": 20.999347686767578,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_mvcnet_conv_sam_lab10_r7-full-w1",
                "transaction_id": "mvcnet-conv-sam-tx-20260927-r7",
                "waiting_for_resources": false,
                "wall_seconds": 20.999347686767578
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T15:14:39.163371+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-27_mvcnet_conv_sam_lab10_r7-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "9602f44fcb743179f53887d9ec1252bfcdda90776e9873b86f8fe3553b60ffbf",
                "execution_seconds": 250.99546098709106,
                "queue_seconds": 14.798622131347656,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_mvcnet_conv_sam_lab10_r7-full-w1",
                "transaction_id": "mvcnet-conv-sam-tx-20260927-r7",
                "waiting_for_resources": false,
                "wall_seconds": 265.7940831184387
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-29T15:18:48.957032+00:00",
            "result": {
              "artifact_manifest_sha256": "1dd2952e772da44d040790abbbfffcd91db2c8b5e3193be7ea807236770717f3",
              "contract_sha256": "9602f44fcb743179f53887d9ec1252bfcdda90776e9873b86f8fe3553b60ffbf",
              "run_id": "2026-09-27_mvcnet_conv_sam_lab10_r7-full-w1",
              "transaction_id": "mvcnet-conv-sam-tx-20260927-r7",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.617283950617284,
              1.2924382716049383
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260930,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.4014756944444444,
              0.22786458333333331,
              0.4014756944444444,
              0.3472222222222222,
              0.6727430555555556,
              0.2495659722222222,
              0.3472222222222222,
              0.4231770833333333,
              0.05425347222222218
            ],
            "mean_accuracy_gain_pp": 0.3472222222222222,
            "mean_ce_gain": 0.018498086267047457,
            "seed_accuracy_gains_pp": [
              0.42438271604938266,
              0.27006172839506176
            ],
            "subject_accuracy_gains_pp": [
              -0.08680555555555558,
              1.3020833333333333,
              -0.08680555555555547,
              0.3472222222222222,
              -2.2569444444444446,
              1.128472222222222,
              0.3472222222222222,
              -0.26041666666666663,
              2.6909722222222223
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.3182870370370369,
              1.8518518518518519
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260930,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "positive",
            "gates_passed": true,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.8246527777777779,
              0.6727430555555556,
              1.0091145833333335,
              0.7486979166666667,
              1.2261284722222223,
              0.7703993055555556,
              0.8246527777777778,
              0.9114583333333334,
              0.5642361111111112
            ],
            "mean_accuracy_gain_pp": 0.8391203703703705,
            "mean_ce_gain": 0.04588296347194248,
            "seed_accuracy_gains_pp": [
              1.4467592592592593,
              0.23148148148148148
            ],
            "subject_accuracy_gains_pp": [
              0.954861111111111,
              2.170138888888889,
              -0.5208333333333333,
              1.5625,
              -2.256944444444444,
              1.3888888888888888,
              0.9548611111111112,
              0.26041666666666674,
              3.0381944444444446
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [],
        "primary_contrasts": [
          "P0-S0",
          "P0-N0"
        ],
        "round_id": "mvcnet-source-excluded-distillation-screen-lab10-r4"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r4_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-excluded-distillation-screen-lab10-r4",
      "round_id": "mvcnet-source-excluded-distillation-screen-lab10-r4",
      "run": {
        "bundle_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_bundle_r4",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 58,
        "estimated_training_hours": 3.625,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 167,
        "recorded_at": "2026-10-03T13:30:29.979396+00:00",
        "round_id": "mvcnet-source-excluded-distillation-screen-lab10-r4",
        "run_prefix": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-03T13:32:32.660781+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-03T13:32:35.156898+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-03T13:33:01.393234+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5762262e18c88c87faf0b16d29fdaecc627d1a5b6f60749fd17cbed980211974",
                "execution_seconds": 11.31966781616211,
                "queue_seconds": 9.504286766052246,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1",
                "transaction_id": "mvcnet-source-excluded-distillation-tx-20260930-r4",
                "waiting_for_resources": true,
                "wall_seconds": 20.823954582214355
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-03T15:09:02.642084+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5762262e18c88c87faf0b16d29fdaecc627d1a5b6f60749fd17cbed980211974",
                "execution_seconds": 11.319624423980713,
                "queue_seconds": 5771.001242160797,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1",
                "transaction_id": "mvcnet-source-excluded-distillation-tx-20260930-r4",
                "waiting_for_resources": true,
                "wall_seconds": 5782.320866584778
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-04T01:17:04.600866+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "5762262e18c88c87faf0b16d29fdaecc627d1a5b6f60749fd17cbed980211974",
                "execution_seconds": 3349.537891626358,
                "queue_seconds": 20131.762219905853,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1",
                "transaction_id": "mvcnet-source-excluded-distillation-tx-20260930-r4",
                "waiting_for_resources": false,
                "wall_seconds": 23481.30011153221
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-04T01:26:44.747989+00:00",
            "result": {
              "artifact_manifest_sha256": "849ac59d2c34ddd26d0549d1a81bbabc6c0903039f1aed7cab6cb6e069cb18c7",
              "contract_sha256": "5762262e18c88c87faf0b16d29fdaecc627d1a5b6f60749fd17cbed980211974",
              "run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r4-full-w1",
              "transaction_id": "mvcnet-source-excluded-distillation-tx-20260930-r4",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "P0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.5113088348765431,
              1.234567901234568
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261005,
            "ce_non_degradation": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.13020833333333334,
              0.10850694444444445,
              0.17361111111111113,
              0.390625,
              0.4991319444444445,
              0.4991319444444444,
              0.4448784722222222,
              0.27126736111111116,
              0.4340277777777778
            ],
            "mean_accuracy_gain_pp": 0.3279320987654321,
            "mean_ce_gain": 8.528292784821318e-05,
            "seed_accuracy_gains_pp": [
              0.0,
              0.6558641975308642
            ],
            "subject_accuracy_gains_pp": [
              1.9097222222222223,
              2.0833333333333335,
              1.5625,
              -0.17361111111111116,
              -1.0416666666666667,
              -1.0416666666666665,
              -0.6076388888888888,
              0.78125,
              -0.5208333333333335
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              0.2121913580246913,
              2.1122685185185186
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261005,
            "ce_non_degradation": true,
            "ci_level": 97.5,
            "direction": "positive",
            "gates_passed": true,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              1.26953125,
              1.1067708333333335,
              1.3997395833333335,
              1.0850694444444444,
              1.1501736111111112,
              1.3454861111111112,
              1.605902777777778,
              1.1501736111111112,
              1.171875
            ],
            "mean_accuracy_gain_pp": 1.253858024691358,
            "mean_ce_gain": 0.01640850993471127,
            "seed_accuracy_gains_pp": [
              1.1381172839506173,
              1.3695987654320987
            ],
            "subject_accuracy_gains_pp": [
              1.128472222222222,
              2.4305555555555554,
              0.08680555555555536,
              2.604166666666667,
              2.0833333333333335,
              0.5208333333333334,
              -1.5625,
              2.0833333333333335,
              1.9097222222222223
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.7746913580246912,
              1.8326822916666738
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261005,
            "ce_non_degradation": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.11935763888888895,
              0.043402777777777846,
              0.2495659722222223,
              0.46657986111111116,
              -0.46657986111111105,
              -0.10850694444444436,
              -0.2278645833333333,
              0.46657986111111116,
              -0.28211805555555547
            ],
            "mean_accuracy_gain_pp": 0.028935185185185244,
            "mean_ce_gain": 0.08077698988710223,
            "seed_accuracy_gains_pp": [
              -0.48225308641975295,
              0.5401234567901234
            ],
            "subject_accuracy_gains_pp": [
              -0.6944444444444444,
              -0.08680555555555558,
              -1.7361111111111112,
              -3.472222222222222,
              3.993055555555556,
              1.128472222222222,
              2.0833333333333335,
              -3.4722222222222223,
              2.517361111111111
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "interpretation_boundary": "A positive result is limited to this seven-source class-relation screen; it is not ordinary eight-source LOSO or a novelty claim.",
        "primary_contrasts": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "research_stage": "source_class_relation_screen",
        "round_id": "mvcnet-source-class-relation-screen-ccmu-r6"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r6_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-class-relation-screen-ccmu-r6",
      "round_id": "mvcnet-source-class-relation-screen-ccmu-r6",
      "run": {
        "bundle_id": "2026-10-05_mvcnet_source_class_relation_ccmu_bundle_r6",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 81,
        "estimated_training_hours": 16.667,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 169,
        "recorded_at": "2026-10-05T13:36:47.962735+00:00",
        "round_id": "mvcnet-source-class-relation-screen-ccmu-r6",
        "run_prefix": "2026-10-05_mvcnet_source_class_relation_ccmu_r6",
        "transaction_operations": [
          {
            "operation": "launch",
            "recorded_at": "2026-10-05T13:37:38.533147+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-05T13:37:57.588221+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "q_seal",
              "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a74246a82909cfb9fb26947ead8d0370022e457fb81a64ddae3ace4e3e190dfa",
                "execution_seconds": 18.110548496246338,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
                "transaction_id": "mvcnet-source-class-relation-tx-20261005-r6",
                "waiting_for_resources": false,
                "wall_seconds": 18.110548496246338
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-05T13:39:25.801034+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a74246a82909cfb9fb26947ead8d0370022e457fb81a64ddae3ace4e3e190dfa",
                "execution_seconds": 106.31927990913391,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
                "transaction_id": "mvcnet-source-class-relation-tx-20261005-r6",
                "waiting_for_resources": false,
                "wall_seconds": 106.31927990913391
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-05T13:46:58.433001+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a74246a82909cfb9fb26947ead8d0370022e457fb81a64ddae3ace4e3e190dfa",
                "execution_seconds": 558.715626001358,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
                "transaction_id": "mvcnet-source-class-relation-tx-20261005-r6",
                "waiting_for_resources": false,
                "wall_seconds": 558.715626001358
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-05T23:19:36.471549+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a74246a82909cfb9fb26947ead8d0370022e457fb81a64ddae3ace4e3e190dfa",
                "execution_seconds": 34917.5870923996,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
                "transaction_id": "mvcnet-source-class-relation-tx-20261005-r6",
                "waiting_for_resources": false,
                "wall_seconds": 34917.5870923996
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-06T08:41:45.874332+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "a74246a82909cfb9fb26947ead8d0370022e457fb81a64ddae3ace4e3e190dfa",
                "execution_seconds": 42051.42586350441,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
                "transaction_id": "mvcnet-source-class-relation-tx-20261005-r6",
                "waiting_for_resources": false,
                "wall_seconds": 42051.42586350441
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-06T08:46:35.260548+00:00",
            "result": {
              "artifact_manifest_sha256": "aee5c5b85e08ed2d31204f53e9ec3cf51119bc855248c185d3b8edabe13aebba",
              "contract_sha256": "a74246a82909cfb9fb26947ead8d0370022e457fb81a64ddae3ace4e3e190dfa",
              "run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r6-full-w1",
              "transaction_id": "mvcnet-source-class-relation-tx-20261005-r6",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "P0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -2.054398148148148,
              0.655984760802476
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261006,
            "ce_non_degradation": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.7921006944444444,
              -0.46657986111111116,
              -0.6293402777777778,
              -1.0091145833333333,
              -0.7378472222222222,
              -0.6401909722222222,
              -0.9548611111111112,
              -1.2369791666666665,
              -0.5642361111111112
            ],
            "mean_accuracy_gain_pp": -0.78125,
            "mean_ce_gain": 0.00897816327055909,
            "seed_accuracy_gains_pp": [
              -2.199074074074074,
              0.6365740740740741
            ],
            "subject_accuracy_gains_pp": [
              -0.6944444444444444,
              -3.2986111111111107,
              -1.9965277777777777,
              1.0416666666666667,
              -1.1284722222222223,
              -1.9097222222222223,
              0.6076388888888888,
              2.864583333333333,
              -2.517361111111111
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.7457561728395063,
              2.3631606867284023
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261006,
            "ce_non_degradation": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.05425347222222229,
              0.6944444444444444,
              0.5533854166666666,
              0.14105902777777773,
              -0.3906250000000001,
              0.4340277777777777,
              0.03255208333333329,
              0.15190972222222218,
              0.6944444444444444
            ],
            "mean_accuracy_gain_pp": 0.25077160493827155,
            "mean_ce_gain": 0.011741459551392731,
            "seed_accuracy_gains_pp": [
              -1.4660493827160495,
              1.9675925925925926
            ],
            "subject_accuracy_gains_pp": [
              2.6909722222222223,
              -3.298611111111111,
              -2.170138888888889,
              1.128472222222222,
              5.381944444444445,
              -1.2152777777777777,
              1.9965277777777777,
              1.0416666666666665,
              -3.2986111111111116
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -3.6363088348765435,
              -0.33757716049382713
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261006,
            "ce_non_degradation": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 1,
            "loo_accuracy_gains_pp": [
              -2.615017361111111,
              -1.85546875,
              -1.8120659722222223,
              -2.2569444444444446,
              -1.6710069444444444,
              -1.974826388888889,
              -2.126736111111111,
              -2.3546006944444446,
              -1.996527777777778
            ],
            "mean_accuracy_gain_pp": -2.0736882716049383,
            "mean_ce_gain": -0.03033287403582141,
            "seed_accuracy_gains_pp": [
              -2.3341049382716053,
              -1.8132716049382716
            ],
            "subject_accuracy_gains_pp": [
              2.2569444444444446,
              -3.8194444444444446,
              -4.166666666666667,
              -0.6076388888888888,
              -5.295138888888889,
              -2.8645833333333335,
              -1.6493055555555556,
              0.17361111111111113,
              -2.6909722222222223
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "interpretation_boundary": "A positive result is limited to this seven-source developmental SCMA screen; it is not ordinary eight-source LOSO, a novelty claim, or an independent confirmation.",
        "primary_contrasts": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "research_stage": "source_class_mean_alignment_screen",
        "round_id": "mvcnet-source-class-mean-alignment-screen-ccmu-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-class-mean-alignment-screen-ccmu-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-class-mean-alignment-screen-ccmu-r1",
      "round_id": "mvcnet-source-class-mean-alignment-screen-ccmu-r1",
      "run": {
        "bundle_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 81,
        "estimated_training_hours": 16.667,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 168,
        "recorded_at": "2026-10-06T12:21:27.033672+00:00",
        "round_id": "mvcnet-source-class-mean-alignment-screen-ccmu-r1",
        "run_prefix": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-06T12:22:25.102730+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-06T12:22:26.639728+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-06T12:22:43.666020+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "coverage",
              "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0f153a10f061916eb6d41c67cb31dd7b5e5fba5f7fa8a0698bf0c10be04580c7",
                "execution_seconds": 16.455005884170532,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1",
                "transaction_id": "mvcnet-source-class-mean-alignment-tx-20261006-r1",
                "waiting_for_resources": false,
                "wall_seconds": 16.455005884170532
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-06T12:24:14.749335+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0f153a10f061916eb6d41c67cb31dd7b5e5fba5f7fa8a0698bf0c10be04580c7",
                "execution_seconds": 107.53944420814514,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1",
                "transaction_id": "mvcnet-source-class-mean-alignment-tx-20261006-r1",
                "waiting_for_resources": false,
                "wall_seconds": 107.53944420814514
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-06T15:33:15.047078+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0f153a10f061916eb6d41c67cb31dd7b5e5fba5f7fa8a0698bf0c10be04580c7",
                "execution_seconds": 11448.134041547775,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1",
                "transaction_id": "mvcnet-source-class-mean-alignment-tx-20261006-r1",
                "waiting_for_resources": false,
                "wall_seconds": 11448.134041547775
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-07T03:34:29.263587+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "0f153a10f061916eb6d41c67cb31dd7b5e5fba5f7fa8a0698bf0c10be04580c7",
                "execution_seconds": 42699.823024749756,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-06_mvcnet_source_class_mean_alignment_ccmu_r1-full-w1",
                "transaction_id": "mvcnet-source-class-mean-alignment-tx-20261006-r1",
                "waiting_for_resources": false,
                "wall_seconds": 42699.823024749756
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "P0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.4467592592592593,
              -0.1446759259259259
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261008,
            "ce_non_degradation": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -1.0525173611111112,
              -0.8463541666666666,
              -0.9331597222222222,
              -0.7378472222222222,
              -0.661892361111111,
              -0.8355034722222222,
              -0.759548611111111,
              -0.78125,
              -0.857204861111111
            ],
            "mean_accuracy_gain_pp": -0.8294753086419753,
            "mean_ce_gain": -0.007879819981730226,
            "seed_accuracy_gains_pp": [
              -1.253858024691358,
              -0.4050925925925926
            ],
            "subject_accuracy_gains_pp": [
              0.9548611111111112,
              -0.6944444444444444,
              0.0,
              -1.5625,
              -2.170138888888889,
              -0.78125,
              -1.3888888888888888,
              -1.2152777777777777,
              -0.6076388888888888
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.7040895061728395,
              0.8969907407407407
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261008,
            "ce_non_degradation": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.043402777777777804,
              -0.1410590277777778,
              0.16276041666666663,
              -0.2170138888888889,
              0.11935763888888885,
              0.13020833333333331,
              0.01085069444444442,
              0.13020833333333331,
              0.19531249999999994
            ],
            "mean_accuracy_gain_pp": 0.038580246913580224,
            "mean_ce_gain": 0.028569499766371315,
            "seed_accuracy_gains_pp": [
              -0.8101851851851852,
              0.8873456790123457
            ],
            "subject_accuracy_gains_pp": [
              0.6944444444444444,
              1.4756944444444444,
              -0.954861111111111,
              2.083333333333333,
              -0.6076388888888888,
              -0.6944444444444444,
              0.26041666666666663,
              -0.6944444444444445,
              -1.2152777777777777
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.5432098765432098,
              0.9355709876543209
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261008,
            "ce_non_degradation": true,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.1410590277777778,
              -0.48828125000000006,
              -0.34722222222222227,
              -0.6293402777777778,
              -0.15190972222222227,
              -0.19531250000000006,
              -0.5967881944444444,
              0.02170138888888888,
              -0.3363715277777778
            ],
            "mean_accuracy_gain_pp": -0.3182870370370371,
            "mean_ce_gain": 0.017274167921039092,
            "seed_accuracy_gains_pp": [
              -0.7908950617283951,
              0.15432098765432098
            ],
            "subject_accuracy_gains_pp": [
              -1.7361111111111112,
              1.0416666666666667,
              -0.08680555555555558,
              2.170138888888889,
              -1.6493055555555554,
              -1.3020833333333333,
              1.9097222222222219,
              -3.0381944444444446,
              -0.17361111111111105
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "interpretation_boundary": "A positive result is limited to this seven-source developmental source head meta screen; it is not ordinary eight-source LOSO, a novelty claim, or an independent confirmation.",
        "primary_contrasts": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "research_stage": "source_disjoint_head_meta_screen",
        "round_id": "mvcnet-source-head-meta-screen-ccmu-r4"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-head-meta-screen-ccmu-r4_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-head-meta-screen-ccmu-r4",
      "round_id": "mvcnet-source-head-meta-screen-ccmu-r4",
      "run": {
        "bundle_id": "2026-10-08_mvcnet_source_head_meta_ccmu_bundle_r4",
        "contract": "ai4s/programs/mvcnet/research/mvcnet-source-head-meta-screen-ccmu-r4.yaml",
        "contract_sha256": "3412eb303a5889ec85282f11833fb5c45d7ccc7877d0eede151aff276dbfaa48",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 9,
        "estimated_training_hours": 1.852,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 168,
        "recorded_at": "2026-10-08T09:28:27.036406+00:00",
        "recovery_of": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
        "round_id": "mvcnet-source-head-meta-screen-ccmu-r4",
        "run_prefix": "2026-10-08_mvcnet_source_head_meta_ccmu_r4",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-08T09:28:56.841623+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-08T09:28:58.569923+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T09:30:02.417208+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3412eb303a5889ec85282f11833fb5c45d7ccc7877d0eede151aff276dbfaa48",
                "execution_seconds": 63.18827486038208,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r4",
                "waiting_for_resources": false,
                "wall_seconds": 63.18827486038208
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T09:30:43.113216+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3412eb303a5889ec85282f11833fb5c45d7ccc7877d0eede151aff276dbfaa48",
                "execution_seconds": 103.88889980316162,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r4",
                "waiting_for_resources": false,
                "wall_seconds": 103.88889980316162
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T09:33:03.437356+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3412eb303a5889ec85282f11833fb5c45d7ccc7877d0eede151aff276dbfaa48",
                "execution_seconds": 244.2145881652832,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r4",
                "waiting_for_resources": false,
                "wall_seconds": 244.2145881652832
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T09:36:51.512401+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3412eb303a5889ec85282f11833fb5c45d7ccc7877d0eede151aff276dbfaa48",
                "execution_seconds": 472.07116436958313,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r4",
                "waiting_for_resources": false,
                "wall_seconds": 472.07116436958313
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T11:05:04.350679+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "3412eb303a5889ec85282f11833fb5c45d7ccc7877d0eede151aff276dbfaa48",
                "execution_seconds": 673.451967716217,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r4",
                "waiting_for_resources": false,
                "wall_seconds": 673.451967716217
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-08T11:26:03.184602+00:00",
            "result": {
              "artifact_manifest_sha256": "6b45cc01797cefa88ade5f7fa25cc4c5844523054573c0bf4e3d511a1cb90e8a",
              "contract_sha256": "3412eb303a5889ec85282f11833fb5c45d7ccc7877d0eede151aff276dbfaa48",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
              "transaction_id": "mvcnet-source-head-meta-tx-20261008-r4",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "P0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.4243827160493827,
              1.5335648148148149
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261009,
            "ce_non_degradation": true,
            "ci_level": 95,
            "gates_passed": null,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.6618923611111112,
              0.3580729166666667,
              0.802951388888889,
              0.7269965277777778,
              0.5967881944444444,
              0.4557291666666667,
              0.3038194444444445,
              0.6401909722222222,
              0.22786458333333337
            ],
            "mean_accuracy_gain_pp": 0.5304783950617284,
            "mean_ce_gain": 0.023201175214278266,
            "role": "descriptive_attribution",
            "seed_accuracy_gains_pp": [
              0.21219135802469138,
              0.8487654320987654
            ],
            "subject_accuracy_gains_pp": [
              -0.5208333333333334,
              1.9097222222222223,
              -1.6493055555555556,
              -1.0416666666666665,
              0.0,
              1.1284722222222223,
              2.34375,
              -0.3472222222222222,
              2.951388888888889
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.18325617283950615,
              1.408179012345679
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261009,
            "ce_non_degradation": true,
            "ci_level": 95,
            "gates_passed": null,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.7052951388888888,
              0.4557291666666667,
              0.7378472222222222,
              0.5208333333333334,
              0.7161458333333334,
              0.6618923611111112,
              0.3580729166666667,
              0.7161458333333334,
              0.3363715277777778
            ],
            "mean_accuracy_gain_pp": 0.5787037037037037,
            "mean_ce_gain": 0.03647215510544317,
            "role": "descriptive_attribution",
            "seed_accuracy_gains_pp": [
              0.2700617283950618,
              0.8873456790123456
            ],
            "subject_accuracy_gains_pp": [
              -0.4340277777777777,
              1.5625,
              -0.6944444444444444,
              1.0416666666666665,
              -0.5208333333333333,
              -0.08680555555555558,
              2.34375,
              -0.5208333333333334,
              2.517361111111111
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.9741512345679012,
              2.459490740740741
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20261009,
            "ce_non_degradation": true,
            "ci_level": 95,
            "gates_passed": false,
            "harm_below_or_equal_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.9331597222222223,
              0.08680555555555558,
              0.9331597222222222,
              0.5533854166666667,
              0.8572048611111112,
              0.35807291666666674,
              0.32552083333333337,
              1.0308159722222223,
              0.998263888888889
            ],
            "mean_accuracy_gain_pp": 0.6751543209876544,
            "mean_ce_gain": 0.02818820664966222,
            "role": "primary_gate",
            "seed_accuracy_gains_pp": [
              -0.057870370370370385,
              1.408179012345679
            ],
            "subject_accuracy_gains_pp": [
              -1.3888888888888888,
              5.381944444444445,
              -1.3888888888888886,
              1.6493055555555556,
              -0.78125,
              3.2118055555555554,
              3.4722222222222223,
              -2.170138888888889,
              -1.9097222222222223
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [
          "P0-N0",
          "P0-C0"
        ],
        "interpretation_boundary": "A positive result supports only this seven-source developmental augmentation-readout screen; attribution contrasts and bootstrap/LOO intervals are descriptive, with no novelty or independent-confirmation claim.",
        "primary_contrasts": [
          "P0-S0"
        ],
        "research_stage": "augmentation_readout_screen",
        "round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2",
      "round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2",
      "run": {
        "bundle_id": "2026-10-18_mvcnet_augmentation_readout_lab10_bundle_r1_resume69_repair2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 69,
        "estimated_training_hours": 140.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "local_full_intake_materialized": false,
        "planned_units": 150,
        "recorded_at": "2026-10-18T04:11:21.876704+00:00",
        "remote_analysis_record": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/DECISION.json",
        "remote_terminal_status": "complete",
        "round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2",
        "run_prefix": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-18T04:12:55.882770+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-18T04:12:58.928028+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-18T04:13:21.252652+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "7e6ba57cf52614bb92d2678a83b8d33bfa260a4fda6b516ca6e6e57f4d885c6a",
                "execution_seconds": 17.44379711151123,
                "queue_seconds": 0.914806604385376,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1",
                "transaction_id": "mvcnet-augmentation-readout-tx-20261018-r1-resume69-repair2",
                "waiting_for_resources": true,
                "wall_seconds": 18.358603715896606
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-18T04:14:07.332218+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "7e6ba57cf52614bb92d2678a83b8d33bfa260a4fda6b516ca6e6e57f4d885c6a",
                "execution_seconds": 17.61801838874817,
                "queue_seconds": 46.834956884384155,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1",
                "transaction_id": "mvcnet-augmentation-readout-tx-20261018-r1-resume69-repair2",
                "waiting_for_resources": true,
                "wall_seconds": 64.45297527313232
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-19T03:17:08.709645+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "7e6ba57cf52614bb92d2678a83b8d33bfa260a4fda6b516ca6e6e57f4d885c6a",
                "execution_seconds": 82489.54448604584,
                "queue_seconds": 557.9990754127502,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1",
                "transaction_id": "mvcnet-augmentation-readout-tx-20261018-r1-resume69-repair2",
                "waiting_for_resources": false,
                "wall_seconds": 83047.54356145859
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "harm_subjects": 0,
        "interpretation_boundary": "Seven-source developmental screen; no formal claim.",
        "mean_accuracy_gain_pp": 0.019290123456790105,
        "mean_ce_gain": 0.012652577901765197,
        "positive_subjects": 4,
        "research_stage": "vbr_screen",
        "round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair3",
        "seed_means_pp": {
          "69": -0.2507716049382716,
          "70": 0.2893518518518518
        }
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-vbr-r1-screen-lab10-r1-repair3_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-vbr-r1-screen-lab10-r1-repair3",
      "round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair3",
      "run": {
        "bundle_id": "2026-10-28_mvcnet_vbr_r1_lab10_bundle_r1_repair3_packfix2",
        "contract": "ai4s/programs/mvcnet/research/mvcnet-vbr-r1-screen-lab10-r1-repair3-packfix2.yaml",
        "contract_sha256": "57dfc4bd89fc84bad17a024df6ec1a313e7ac468e401443884209e56fb33ffdf",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 72,
        "estimated_training_hours": 237.25,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 154,
        "recorded_at": "2026-10-28T10:39:40.244448+00:00",
        "round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair3",
        "run_prefix": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-28T10:40:01.247008+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-28T10:40:04.053942+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-28T10:41:11.257196+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "57dfc4bd89fc84bad17a024df6ec1a313e7ac468e401443884209e56fb33ffdf",
                "execution_seconds": 17.72791576385498,
                "queue_seconds": 44.65704536437988,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1",
                "transaction_id": "mvcnet-vbr-r1-tx-20261028-r1-repair3-packfix2",
                "waiting_for_resources": true,
                "wall_seconds": 62.38496112823486
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-28T14:18:55.498078+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "57dfc4bd89fc84bad17a024df6ec1a313e7ac468e401443884209e56fb33ffdf",
                "execution_seconds": 12876.69152545929,
                "queue_seconds": 250.2412736415863,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1",
                "transaction_id": "mvcnet-vbr-r1-tx-20261028-r1-repair3-packfix2",
                "waiting_for_resources": false,
                "wall_seconds": 13126.932799100876
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-28T17:52:20.734832+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "57dfc4bd89fc84bad17a024df6ec1a313e7ac468e401443884209e56fb33ffdf",
                "execution_seconds": 23155.940205812454,
                "queue_seconds": 252.24397730827332,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1",
                "transaction_id": "mvcnet-vbr-r1-tx-20261028-r1-repair3-packfix2",
                "waiting_for_resources": false,
                "wall_seconds": 23408.184183120728
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-28T18:22:27.857480+00:00",
            "result": {
              "addendum_sha256": "191e86ebf84071b7c06a52c09888734bb91949315d4f438038d1d7c0e46cf6a9",
              "artifact_manifest_sha256": "206ac78625979fe528c4061543e8158f3a41a5595451ff724a95bf543116812f",
              "bundle_manifest_sha256": "8ed6eb37ce031dc04af05fd31695670e9acb082d8fe55f50415bdfbb4337d946",
              "complete_remote": true,
              "contract_sha256": "57dfc4bd89fc84bad17a024df6ec1a313e7ac468e401443884209e56fb33ffdf",
              "core_manifest_sha256": "8f23d0cf6a3c85870189581f8bb578816bcc4cb10bb4cd2778aa461adba0a516",
              "full_payload_local": false,
              "intake_scope": "analysis_v1_recovery",
              "run_id": "2026-10-28_mvcnet_vbr_r1_lab10_r1_repair3_packfix2-full-w1",
              "support_sha256": "44326a309be05f654410a5c92c8742185cc2000a6ad61c01aceb5151eca1ffed",
              "transaction_id": "mvcnet-vbr-r1-tx-20261028-r1-repair3-packfix2",
              "transfer_bytes": 27222739,
              "verified": true,
              "verified_at_utc": "2026-10-28T18:21:05.601717+00:00"
            }
          }
        ]
      }
    },
    {
      "decision": {
        "all_interpretive_gates_pass": false,
        "claim_release": "none",
        "decision": "NO_SIGNAL",
        "failure_disposition": "stop this exact configuration; no rescue search",
        "interpretation": "control advantages never substitute for the P0-S0 utility gate",
        "interpretive_gates": {
          "P0-C0": false,
          "P0-N0": false,
          "P0-R0": true
        },
        "primary_P0_minus_S0_pass": false,
        "reason": "a frozen XSN utility or interpretive gate failed; stop this configuration",
        "research_stage": "xsn_screen",
        "round_id": "mvcnet-xsn-r1-screen-lab10-r1-budget480",
        "status": "frozen_rule_applied"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1-budget480_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-xsn-r1-screen-lab10-r1-budget480",
      "round_id": "mvcnet-xsn-r1-screen-lab10-r1-budget480",
      "run": {
        "bundle_id": "2026-10-31_mvcnet_xsn_r1_lab10_bundle_r1_budget480_packfix1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 90,
        "estimated_training_hours": 432.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 192,
        "recorded_at": "2026-10-30T20:52:28.157406+00:00",
        "round_id": "mvcnet-xsn-r1-screen-lab10-r1-budget480",
        "run_prefix": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-30T20:53:44.038286+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-30T20:55:15.199824+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-30T20:56:26.727135+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1c199413e43a6c42faa6badcee0db2ef1f056838527818063b47a6948618f3a8",
                "execution_seconds": 43.385329723358154,
                "queue_seconds": 16.164865493774414,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
                "transaction_id": "mvcnet-xsn-r1-tx-20261031-budget480",
                "waiting_for_resources": true,
                "wall_seconds": 59.55019521713257
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-31T05:58:29.132025+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1c199413e43a6c42faa6badcee0db2ef1f056838527818063b47a6948618f3a8",
                "execution_seconds": 137.63391637802124,
                "queue_seconds": 32444.993614673615,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
                "transaction_id": "mvcnet-xsn-r1-tx-20261031-budget480",
                "waiting_for_resources": true,
                "wall_seconds": 32582.627531051636
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-01T04:44:45.961077+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1c199413e43a6c42faa6badcee0db2ef1f056838527818063b47a6948618f3a8",
                "execution_seconds": 10687.505733728409,
                "queue_seconds": 103871.65816307068,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
                "transaction_id": "mvcnet-xsn-r1-tx-20261031-budget480",
                "waiting_for_resources": true,
                "wall_seconds": 114559.16389679909
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-01T14:54:25.530479+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1c199413e43a6c42faa6badcee0db2ef1f056838527818063b47a6948618f3a8",
                "execution_seconds": 10773.1220099926,
                "queue_seconds": 140363.5455532074,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
                "transaction_id": "mvcnet-xsn-r1-tx-20261031-budget480",
                "waiting_for_resources": true,
                "wall_seconds": 151136.6675632
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-02T15:46:35.823019+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1c199413e43a6c42faa6badcee0db2ef1f056838527818063b47a6948618f3a8",
                "execution_seconds": 11022.066134214401,
                "queue_seconds": 229645.34784460068,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
                "transaction_id": "mvcnet-xsn-r1-tx-20261031-budget480",
                "waiting_for_resources": true,
                "wall_seconds": 240667.41397881508
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-03T13:10:06.823755+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1c199413e43a6c42faa6badcee0db2ef1f056838527818063b47a6948618f3a8",
                "execution_seconds": 11208.993481636047,
                "queue_seconds": 306468.8509852886,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
                "transaction_id": "mvcnet-xsn-r1-tx-20261031-budget480",
                "waiting_for_resources": true,
                "wall_seconds": 317677.84446692467
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-04T12:30:27.875234+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1c199413e43a6c42faa6badcee0db2ef1f056838527818063b47a6948618f3a8",
                "execution_seconds": 30514.033852100372,
                "queue_seconds": 311798.2159655094,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
                "transaction_id": "mvcnet-xsn-r1-tx-20261031-budget480",
                "waiting_for_resources": false,
                "wall_seconds": 342312.2498176098
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-04T12:56:02.418090+00:00",
            "result": {
              "action": "FETCHED_VERIFIED",
              "analysis_receipt_sha256": "8e90ad02bcc9e445b3978a363e10360c595348af85eccebe7786640c5356bccc",
              "artifact_manifest_sha256": "0644f17901c81030a03c080bdafdbf09818e5f7ed2fcd6651c6b5242104b26d5",
              "contract_sha256": "1c199413e43a6c42faa6badcee0db2ef1f056838527818063b47a6948618f3a8",
              "full_payload_local": false,
              "intake_scope": "analysis_v1_recovery",
              "receipt_ref": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/FETCH_VERIFIED.json",
              "run_id": "2026-10-31_mvcnet_xsn_r1_lab10_r1_budget480-full-w1",
              "transaction_id": "mvcnet-xsn-r1-tx-20261031-budget480",
              "transfer_bytes": 31464578,
              "transport": "same-Run compact recovery tarball",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "all_interpretive_gates_pass": false,
        "claim_release": "none",
        "decision": "NO_SIGNAL",
        "interpretive_gates": {
          "P0-N0": true,
          "P0-R0": false
        },
        "primary_P0_minus_S0_pass": true,
        "research_stage": "acm_screen",
        "round_id": "mvcnet-acm-r1-screen-lab10-checkrepair2",
        "status": "frozen_rule_applied"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-checkrepair2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-acm-r1-screen-lab10-checkrepair2",
      "round_id": "mvcnet-acm-r1-screen-lab10-checkrepair2",
      "run": {
        "bundle_id": "2026-11-05_mvcnet_acm_r1_lab10_bundle_checkrepair2_packfix1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 72,
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-11-05T13:20:29.025038+00:00",
        "round_id": "mvcnet-acm-r1-screen-lab10-checkrepair2",
        "run_prefix": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-05T13:20:44.386843+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-05T13:20:45.919585+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-05T13:21:07.586705+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "source-integrity",
              "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
                "execution_seconds": 18.50507140159607,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1",
                "transaction_id": "mvcnet-acm-r1-tx-20261105-checkrepair2",
                "waiting_for_resources": false,
                "wall_seconds": 18.50507140159607
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-05T13:27:39.288167+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
                "execution_seconds": 409.41458225250244,
                "queue_seconds": 0.788313627243042,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1",
                "transaction_id": "mvcnet-acm-r1-tx-20261105-checkrepair2",
                "waiting_for_resources": false,
                "wall_seconds": 410.2028958797455
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-05T13:28:42.409006+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
                "execution_seconds": 415.4840364456177,
                "queue_seconds": 0.788313627243042,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1",
                "transaction_id": "mvcnet-acm-r1-tx-20261105-checkrepair2",
                "waiting_for_resources": false,
                "wall_seconds": 416.2723500728607
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-05T13:32:45.724090+00:00",
            "result": {
              "analysis_receipt_sha256": "510b47660658f3dd969953cfea81a8f0f06e7240a9235bdb7dfad690ec6ff1c1",
              "artifact_manifest_sha256": "33535de00eadda737f59f7011965b57e042fb9485db6c80a054e1bb41a35808c",
              "contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-05_mvcnet_acm_r1_lab10_checkrepair2-full-w1",
              "transaction_id": "mvcnet-acm-r1-tx-20261105-checkrepair2",
              "transfer_bytes": 22225398,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2",
      "round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2",
      "run": {
        "bundle_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_bundle_r1_py39fix1_sealfix2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.562,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-11-08T11:33:23.470108+00:00",
        "round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2",
        "run_prefix": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1_sealfix2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-08T11:34:23.967713+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1_sealfix2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-08T11:34:58.954728+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1_sealfix2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-08T11:35:15.991667+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1_sealfix2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "df5a3476a80c807f4b81a0344683cd987b7977c9741516fc06d184f2a308ea57",
                "execution_seconds": 16.04147219657898,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1_sealfix2-full-w1",
                "transaction_id": "mvcnet-cue-aligned-two-arm-tx-20261106-r1-py39fix1-sealfix2",
                "waiting_for_resources": false,
                "wall_seconds": 16.04147219657898
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-08T13:58:54.799185+00:00",
            "result": {
              "analysis_receipt_sha256": "8d1162a88ab3e42e674558e18d234462404bb2af3c0f5bf1658d3342dd385277",
              "artifact_manifest_sha256": "eccf1daa200552ee68f3546fa09e40f000bd4afe1dd49f70252c8059d1069f47",
              "contract_sha256": "df5a3476a80c807f4b81a0344683cd987b7977c9741516fc06d184f2a308ea57",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1_sealfix2-full-w1",
              "transaction_id": "mvcnet-cue-aligned-two-arm-tx-20261106-r1-py39fix1-sealfix2",
              "transfer_bytes": 5309246,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "check_count": 12,
        "claim_status": "no_paper_claim",
        "decision": "STOP_EFFECT_GATE",
        "effect": {
          "by_fold_pp": {
            "seed73-outer0": {
              "B0": -0.6944444444444444,
              "C0": 1.0416666666666667,
              "N0": 3.298611111111111
            },
            "seed73-outer3": {
              "B0": 0.8680555555555556,
              "C0": 1.5625,
              "N0": 1.0416666666666667
            },
            "seed73-outer6": {
              "B0": 3.298611111111111,
              "C0": -1.3888888888888888,
              "N0": 1.5625
            }
          },
          "gates_passed": {
            "individual_risk": true,
            "mean_B0": false,
            "mean_C0": false,
            "mean_N0": true,
            "paired_coverage": false
          },
          "gates_sha256": "a044618a47fd51facc9000e2cdebd7df0e388d9eb132a8a785111aa92bdd76cb",
          "mean_pp": {
            "B0": 1.1574074074074074,
            "C0": 0.4050925925925926,
            "N0": 1.9675925925925926
          },
          "positive_subjects_on_all_three": 1,
          "status": "STOP_EFFECT_GATE"
        },
        "fit_count": 12,
        "mechanism": null,
        "next_training_authorized": false,
        "round_id": "mvcnet-nonadjacent-context-filter-development",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-nonadjacent-context-filter-development_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-nonadjacent-context-filter-development",
      "round_id": "mvcnet-nonadjacent-context-filter-development",
      "run": {
        "bundle_id": "2026-11-12_mvcnet_context_filter_lab10_development-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 24,
        "recorded_at": "2026-11-12T15:48:32.691672+00:00",
        "round_id": "mvcnet-nonadjacent-context-filter-development",
        "run_prefix": "2026-11-12_mvcnet_context_filter_lab10_development",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-12T15:49:01.176360+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-12_mvcnet_context_filter_lab10_development-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-12T15:49:43.102310+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-12_mvcnet_context_filter_lab10_development-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-12T15:50:10.524276+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-12_mvcnet_context_filter_lab10_development-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "86c240553fdc85c3f0976ed7a9397ff5acf802bc63fddbcd534d6df8473e0679",
                "execution_seconds": 21.237293481826782,
                "queue_seconds": 4.206317901611328,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-12_mvcnet_context_filter_lab10_development-full-w1",
                "transaction_id": "2026-11-12_mvcnet_context_filter_lab10_development-tx",
                "waiting_for_resources": false,
                "wall_seconds": 25.44361138343811
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-13T17:09:58.377697+00:00",
            "result": {
              "analysis_receipt_sha256": "5aeb23d303b9ea5e35d5baec393455f3da1a30b0fa560a3d6220f609261b1a30",
              "artifact_manifest_sha256": "5546c584176bd04dc6eb98a052c8eccc38de1fcc9f1dc38225738dd16350d513",
              "contract_sha256": "86c240553fdc85c3f0976ed7a9397ff5acf802bc63fddbcd534d6df8473e0679",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-12_mvcnet_context_filter_lab10_development-full-w1",
              "transaction_id": "2026-11-12_mvcnet_context_filter_lab10_development-tx",
              "transfer_bytes": 1696098,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "administrative_reconciliation": true,
      "continuation_intake": {
        "contract_sha256": "319ed6901d80740804e782c889a427fbb5047983c78f08771e5abd89f0600a8c",
        "core_archive_sha256": "8a6c2cb5b6bf4d817a121a15ecf7adc9f92b14132b60d86870c4b53437f4b4c5",
        "core_bytes": 1886337,
        "core_files": 78,
        "core_manifest_sha256": "940cda90be97bd9a0a679b8282f8b95c682b0aa71390dce49875b891d6623ad0",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/acm-r1/factorial/CHECKFINISH2_CORE",
        "intake_scope": "verified_factorial_continuation_core",
        "normal_original_run_intake": false,
        "run_id": "2026-11-16_mvcnet_acm_factorial_checkfinish2",
        "source_run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1",
        "verified": true
      },
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "SCREEN_POSITIVE",
        "factorial_gates": {
          "combined_gate_pass": true,
          "interaction_gate_pass": false,
          "mutual_promotion_gate_pass": false
        },
        "next_training_authorized": false,
        "prior_acm_decision": "NO_SIGNAL",
        "round_id": "mvcnet-acm-factorial-development",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-acm-factorial-development_decision.yaml",
      "evidence_id": "MVCNET-ACM-FACTORIAL-CHECKFINISH2-CLOSEOUT-20261116",
      "reconciliation": "ai4s/programs/mvcnet/research/acm-r1/factorial/CONTROLLER_RECONCILIATION_20261116.json",
      "recorded_at": "2026-11-16T15:44:37.744328+00:00",
      "round_id": "mvcnet-acm-factorial-development",
      "run": {
        "bundle_id": "2026-11-14_mvcnet_acm_factorial_lab10-bundle",
        "dispatch_status": "REMOTE_FAILED_RECONCILED",
        "estimated_training_hours": 30.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 72,
        "recorded_at": "2026-11-13T20:44:36.881398+00:00",
        "round_id": "mvcnet-acm-factorial-development",
        "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1",
        "run_prefix": "2026-11-14_mvcnet_acm_factorial_lab10",
        "status": "FAILED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-13T20:44:54.032026+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-13T20:45:24.189885+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-13T20:45:42.442052+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "319ed6901d80740804e782c889a427fbb5047983c78f08771e5abd89f0600a8c",
                "execution_seconds": 6.152045965194702,
                "queue_seconds": 11.314758777618408,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1",
                "transaction_id": "2026-11-14_mvcnet_acm_factorial_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 17.46680474281311
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-14T03:13:09.223220+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "319ed6901d80740804e782c889a427fbb5047983c78f08771e5abd89f0600a8c",
                "execution_seconds": 8749.735214948654,
                "queue_seconds": 14514.89348244667,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1",
                "transaction_id": "2026-11-14_mvcnet_acm_factorial_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 23264.628697395325
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-14T04:49:44.451365+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "319ed6901d80740804e782c889a427fbb5047983c78f08771e5abd89f0600a8c",
                "execution_seconds": 10573.775741815567,
                "queue_seconds": 18486.178591012955,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-14_mvcnet_acm_factorial_lab10-full-w1",
                "transaction_id": "2026-11-14_mvcnet_acm_factorial_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 29059.95433282852
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "the frozen promotion gates require both datasets to pass; at least one S8 dataset failed",
        "round_id": "mvcnet-acm-s8-loso-stability",
        "run_action": "STOP",
        "s8_dataset_gates": {
          "001": {
            "increment": false,
            "risk": true,
            "seed_stability": true,
            "total": true
          },
          "004": {
            "increment": false,
            "risk": true,
            "seed_stability": false,
            "total": false
          }
        }
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-acm-s8-loso-stability_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-acm-s8-loso-stability",
      "round_id": "mvcnet-acm-s8-loso-stability",
      "run": {
        "bundle_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 44.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 180,
        "recorded_at": "2026-11-17T11:50:23.168917+00:00",
        "round_id": "mvcnet-acm-s8-loso-stability",
        "run_prefix": "2026-11-17_mvcnet_acm_s8_loso_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-17T11:50:50.533407+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-17T11:51:50.159577+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-17T11:52:09.592646+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2f67bb81cbe745c52cc0b9d1d5c1efce687f7022ce36a652e2f74f2e9f92cfad",
                "execution_seconds": 13.065919399261475,
                "queue_seconds": 4.973520517349243,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1",
                "transaction_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18.039439916610718
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-17T13:11:52.799325+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2f67bb81cbe745c52cc0b9d1d5c1efce687f7022ce36a652e2f74f2e9f92cfad",
                "execution_seconds": 4796.371497392654,
                "queue_seconds": 4.973520517349243,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1",
                "transaction_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4801.345017910004
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-17T14:47:08.486434+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2f67bb81cbe745c52cc0b9d1d5c1efce687f7022ce36a652e2f74f2e9f92cfad",
                "execution_seconds": 10512.162744760513,
                "queue_seconds": 4.973520517349243,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1",
                "transaction_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10517.136265277863
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-18T01:02:17.868443+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "2f67bb81cbe745c52cc0b9d1d5c1efce687f7022ce36a652e2f74f2e9f92cfad",
                "execution_seconds": 18230.377185821533,
                "queue_seconds": 13.416983842849731,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-full-w1",
                "transaction_id": "2026-11-17_mvcnet_acm_s8_loso_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18243.794169664383
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "contract_sha256": "0d46c75539dd242e5a97fe3122d3b8d53b3c7297ef4fc92489377ea35e99cfdb",
        "decision": "NO_SIGNAL",
        "eligible_for_independent_confirmation": false,
        "intake_verified": true,
        "matrix_complete": true,
        "next_training_authorized": false,
        "prior_acm_r1_decision": "NO_SIGNAL",
        "reason": "at least one additional dataset fails the frozen promotion gates; retain the ACM-R1 NO_SIGNAL boundary",
        "round_id": "mvcnet-acm-s8-loso-extension-gpu10-pack1-checkfix1",
        "run_action": "STOP",
        "s8_extension_analysis": {
          "datasets": {
            "BNCI2014002": {
              "acc_percent": {
                "B0": 67.26785714285714,
                "P0": 69.85714285714286,
                "S0": 69.1875
              },
              "acm_increment": {
                "ci95_pp": [
                  -0.07142857142857124,
                  1.4375
                ],
                "harmed_subjects": 0,
                "leave_one_seed_out_pp": [
                  0.8035714285714283,
                  0.6473214285714288,
                  0.6919642857142856,
                  0.7142857142857143,
                  0.49107142857142866
                ],
                "mean_pp": 0.6696428571428571,
                "per_seed_pp": [
                  0.13392857142857245,
                  0.7589285714285704,
                  0.5803571428571433,
                  0.49107142857142855,
                  1.383928571428571
                ],
                "per_subject_pp": [
                  0.0,
                  -1.25,
                  3.5,
                  1.0,
                  -1.8749999999999987,
                  1.625,
                  1.125,
                  1.3750000000000029,
                  -0.75,
                  3.125,
                  0.0,
                  0.875,
                  -4.263256414560601e-15,
                  0.625
                ],
                "positive_subjects": 8,
                "worst_subject_pp": -1.8749999999999987
              },
              "combined": {
                "ci95_pp": [
                  0.2767857142857138,
                  5.071651785714266
                ],
                "harmed_subjects": 1,
                "leave_one_seed_out_pp": [
                  2.444196428571428,
                  2.5111607142857144,
                  3.0580357142857135,
                  2.7790178571428563,
                  2.1540178571428568
                ],
                "mean_pp": 2.5892857142857144,
                "per_seed_pp": [
                  3.1696428571428577,
                  2.9017857142857113,
                  0.7142857142857159,
                  1.830357142857144,
                  4.3303571428571415
                ],
                "per_subject_pp": [
                  -2.1250000000000013,
                  -1.25,
                  10.25,
                  12.0,
                  -5.875000000000002,
                  3.875,
                  0.0,
                  3.2499999999999987,
                  7.125,
                  1.1250000000000013,
                  3.375,
                  2.125,
                  0.375,
                  1.9999999999999987
                ],
                "positive_subjects": 10,
                "worst_subject_pp": -5.875000000000002
              },
              "gates": {
                "increment": false,
                "risk": true,
                "seed_stability": true,
                "total": true
              }
            },
            "Zhou2016": {
              "acc_percent": {
                "B0": 80.58888888888889,
                "P0": 82.5514939309057,
                "S0": 82.02474323062559
              },
              "acm_increment": {
                "ci95_pp": [
                  -0.08991596638655466,
                  0.9201680672268907
                ],
                "harmed_subjects": 0,
                "leave_one_seed_out_pp": [
                  0.6636321195144719,
                  0.502626050420167,
                  0.5047852474323067,
                  0.5907446311858076,
                  0.3719654528478058
                ],
                "mean_pp": 0.5267507002801117,
                "per_seed_pp": [
                  -0.020774976657328637,
                  0.6232492997198911,
                  0.6146125116713321,
                  0.27077497665732864,
                  1.1458916900093357
                ],
                "per_subject_pp": [
                  0.8403361344537814,
                  1.0,
                  -0.4,
                  0.6666666666666657
                ],
                "positive_subjects": 3,
                "worst_subject_pp": -0.4
              },
              "combined": {
                "ci95_pp": [
                  0.20000000000000143,
                  4.637815126050417
                ],
                "harmed_subjects": 0,
                "leave_one_seed_out_pp": [
                  2.249241363211951,
                  1.8672969187675053,
                  1.7930672268907566,
                  1.6203314659197012,
                  2.2830882352941178
                ],
                "mean_pp": 1.9626050420168062,
                "per_seed_pp": [
                  0.8160597572362285,
                  2.3438375350140106,
                  2.6407563025210052,
                  3.3316993464052267,
                  0.6806722689075606
                ],
                "per_subject_pp": [
                  6.050420168067222,
                  0.4,
                  1.4,
                  2.842170943040401e-15
                ],
                "positive_subjects": 4,
                "worst_subject_pp": 2.842170943040401e-15
              },
              "gates": {
                "increment": false,
                "risk": true,
                "seed_stability": true,
                "total": true
              }
            }
          },
          "extension_gates_all_pass": false,
          "metric_unit": "accuracy_pp",
          "prior_acm_r1": "NO_SIGNAL",
          "prior_s8_001_004_increment_gate": "NOT_PASSED",
          "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-full-w1"
        },
        "s8_extension_dataset_gates": {
          "BNCI2014002": {
            "increment": false,
            "risk": true,
            "seed_stability": true,
            "total": true
          },
          "Zhou2016": {
            "increment": false,
            "risk": true,
            "seed_stability": true,
            "total": true
          }
        },
        "supplemental_predictions": {
          "path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/supplemental_core/predictions.npz",
          "sha256": "25af664d2f6f8d0579a939c1a7f6305362c0e2616a5fd70cfd0280d54714c693"
        }
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-acm-s8-loso-extension-gpu10-pack1-checkfix1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-acm-s8-loso-extension-gpu10-pack1-checkfix1",
      "round_id": "mvcnet-acm-s8-loso-extension-gpu10-pack1-checkfix1",
      "run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-bundle",
        "capacity_rollover_of": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 270,
        "estimated_training_hours": 32.357,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T08:39:07.605625+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension-gpu10-pack1-checkfix1",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T08:39:15.320776+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T08:51:08.101392+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-18T08:57:49.923207+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0d46c75539dd242e5a97fe3122d3b8d53b3c7297ef4fc92489377ea35e99cfdb",
                "execution_seconds": 400.27956914901733,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-full-w1",
                "transaction_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 400.27956914901733
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-18T09:52:26.309783+00:00",
            "result": {
              "analysis_receipt_sha256": "03cacc13a31d84d3bfcc3981a4c938003fa7f107ad2e9a8691dacf58fe9d5047",
              "artifact_manifest_sha256": "5c2ed567e98cb13c346241bb22bd5abdf2a100e232c4de19590977b5e9abb8a8",
              "contract_sha256": "0d46c75539dd242e5a97fe3122d3b8d53b3c7297ef4fc92489377ea35e99cfdb",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-full-w1",
              "transaction_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-checkfix1-tx",
              "transfer_bytes": 2879694,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "d2_analysis": {
          "ci95_pp": [
            -0.6296976801362768,
            0.694860705003248
          ],
          "gates": {
            "effect": false,
            "risk": true,
            "seed_stability": false
          },
          "harmed_at_least_10pp": 0,
          "harmed_at_least_5pp": 0,
          "mean_pp": 0.033330544166457476,
          "paired_seed_count": 2,
          "per_seed_pp": [
            -0.5701896426870627,
            0.6368507310199777
          ],
          "per_subject_pp": [
            -1.6666666666666667,
            0.14705882352941177,
            0.9722222222222222,
            -0.40540540540540543,
            -1.2837837837837838,
            -0.20833333333333334,
            1.875,
            0.5921052631578947,
            0.2777777777777778
          ],
          "subject_count": 9
        },
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "D2 development screen failed at least one effect, seed, or risk gate",
        "round_id": "mvcnet-dual-bn-004-development-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-dual-bn-004-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-dual-bn-004-development-v1",
      "round_id": "mvcnet-dual-bn-004-development-v1",
      "run": {
        "bundle_id": "2026-11-19_mvcnet_dual_bn_004_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 72,
        "recorded_at": "2026-11-19T15:00:40.587002+00:00",
        "round_id": "mvcnet-dual-bn-004-development-v1",
        "run_prefix": "2026-11-19_mvcnet_dual_bn_004_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-19T15:01:16.740740+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-19_mvcnet_dual_bn_004_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-19T15:01:18.627595+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-19_mvcnet_dual_bn_004_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-19T15:01:50.609783+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-19_mvcnet_dual_bn_004_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "30329075e7b0c8530966aff6da5a842fb21d9c75d5753d2c80a58de7a408086a",
                "execution_seconds": 30.387417793273926,
                "queue_seconds": 0.8414535522460938,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-19_mvcnet_dual_bn_004_lab10-full-w1",
                "transaction_id": "2026-11-19_mvcnet_dual_bn_004_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 31.22887134552002
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-19T16:12:59.574098+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-19_mvcnet_dual_bn_004_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "30329075e7b0c8530966aff6da5a842fb21d9c75d5753d2c80a58de7a408086a",
                "execution_seconds": 4270.166758775711,
                "queue_seconds": 2.5296928882598877,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-19_mvcnet_dual_bn_004_lab10-full-w1",
                "transaction_id": "2026-11-19_mvcnet_dual_bn_004_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4272.696451663971
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-19T16:13:17.575204+00:00",
            "result": {
              "analysis_receipt_sha256": "a1e424b56ccc43ea68a2cdffa90d706f262cea1a4196c1474304821b0b01f1d5",
              "artifact_manifest_sha256": "a27630b7749ac37ab532f0f20fb1ffffb1e695ca4d0ceb182a1ca3b75ae2bc11",
              "contract_sha256": "30329075e7b0c8530966aff6da5a842fb21d9c75d5753d2c80a58de7a408086a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-19_mvcnet_dual_bn_004_lab10-full-w1",
              "transaction_id": "2026-11-19_mvcnet_dual_bn_004_lab10-tx",
              "transfer_bytes": 893085,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "d2_analysis": {
          "contrasts": {
            "anchor": {
              "ci95_pp": [
                0.6462191358024691,
                3.9158950617283943
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 2.34375,
              "per_seed_pp": [
                1.9290123456790123,
                2.7584876543209877
              ],
              "per_subject_pp": [
                3.732638888888889,
                4.166666666666667,
                1.3020833333333333,
                2.7777777777777777,
                -2.6041666666666665,
                3.5590277777777777,
                6.423611111111111,
                -0.1736111111111111,
                1.9097222222222223
              ]
            },
            "noninferiority": {
              "ci95_pp": [
                -3.2021604938271606,
                -1.6203703703703702
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -2.4016203703703702,
              "per_seed_pp": [
                -2.0833333333333335,
                -2.7199074074074074
              ],
              "per_subject_pp": [
                -3.0381944444444446,
                -3.732638888888889,
                -2.4305555555555554,
                -1.1284722222222223,
                -0.9548611111111112,
                -3.4722222222222223,
                -4.340277777777778,
                -1.2152777777777777,
                -1.3020833333333333
              ]
            },
            "utility": {
              "ci95_pp": [
                -1.1863425925925926,
                0.925925925925926
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.05787037037037037,
              "per_seed_pp": [
                -0.15432098765432098,
                0.038580246913580245
              ],
              "per_subject_pp": [
                0.6944444444444444,
                0.4340277777777778,
                -1.1284722222222223,
                1.6493055555555556,
                -3.5590277777777777,
                0.08680555555555555,
                2.0833333333333335,
                -1.3888888888888888,
                0.6076388888888888
              ]
            }
          },
          "gates": {
            "anchor": true,
            "noninferiority_interval": false,
            "noninferiority_point": false,
            "risk": true,
            "utility": false
          },
          "paired_seed_count": 2,
          "subject_count": 9
        },
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-dual-bn-001-development-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-dual-bn-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-dual-bn-001-development-v1",
      "round_id": "mvcnet-dual-bn-001-development-v1",
      "run": {
        "bundle_id": "2026-11-20_mvcnet_dual_bn_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 20.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-19T16:39:03.936411+00:00",
        "round_id": "mvcnet-dual-bn-001-development-v1",
        "run_prefix": "2026-11-20_mvcnet_dual_bn_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-19T16:39:23.207723+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-20_mvcnet_dual_bn_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-19T16:39:37.550614+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-20_mvcnet_dual_bn_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-19T16:39:52.574891+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-20_mvcnet_dual_bn_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2f61a543d54eb1293078ca94296c4fa7eed3997fc97f6aea673a95adf7a8c2ec",
                "execution_seconds": 13.36691927909851,
                "queue_seconds": 0.8366456031799316,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-20_mvcnet_dual_bn_001_lab10-full-w1",
                "transaction_id": "2026-11-20_mvcnet_dual_bn_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 14.203564882278442
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-20T08:16:21.972983+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-20_mvcnet_dual_bn_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "2f61a543d54eb1293078ca94296c4fa7eed3997fc97f6aea673a95adf7a8c2ec",
                "execution_seconds": 8181.123764514923,
                "queue_seconds": 1.6739814281463623,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-20_mvcnet_dual_bn_001_lab10-full-w1",
                "transaction_id": "2026-11-20_mvcnet_dual_bn_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8182.7977459430695
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-20T08:17:36.199873+00:00",
            "result": {
              "analysis_receipt_sha256": "2a9c3aa26d12d0eed0c1dbda793496ea4736ba7256bb57a29db88fe77613a811",
              "artifact_manifest_sha256": "7e7d6d77e261adc208935ec7aba2de6efe8da8eaedb4c894a5f2bed43d5d8d0c",
              "contract_sha256": "2f61a543d54eb1293078ca94296c4fa7eed3997fc97f6aea673a95adf7a8c2ec",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-20_mvcnet_dual_bn_001_lab10-full-w1",
              "transaction_id": "2026-11-20_mvcnet_dual_bn_001_lab10-tx",
              "transfer_bytes": 1498314,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "csbe_analysis": {
          "contrasts": {
            "W0_minus_S0": {
              "ci95_pp": [
                -0.2218364197530864,
                1.408179012345679
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.5787037037037037,
              "per_seed_pp": [
                0.5401234567901234,
                0.6172839506172839
              ],
              "per_subject_pp": [
                0.08680555555555555,
                -1.3020833333333333,
                2.34375,
                1.8229166666666667,
                2.34375,
                -0.5208333333333334,
                0.8680555555555556,
                0.0,
                -0.4340277777777778
              ]
            },
            "X0_minus_S0": {
              "ci95_pp": [
                0.2797067901234568,
                1.5625
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.8584104938271605,
              "per_seed_pp": [
                1.0223765432098766,
                0.6944444444444444
              ],
              "per_subject_pp": [
                0.2604166666666667,
                0.0,
                1.0416666666666667,
                1.1284722222222223,
                3.125,
                0.78125,
                1.5625,
                -0.3472222222222222,
                0.1736111111111111
              ]
            },
            "X0_minus_W0": {
              "ci95_pp": [
                -0.28935185185185186,
                0.8101851851851851
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.2797067901234568,
              "per_seed_pp": [
                0.48225308641975306,
                0.07716049382716049
              ],
              "per_subject_pp": [
                0.1736111111111111,
                1.3020833333333333,
                -1.3020833333333333,
                -0.6944444444444444,
                0.78125,
                1.3020833333333333,
                0.6944444444444444,
                -0.3472222222222222,
                0.6076388888888888
              ]
            }
          },
          "coordinate_schema": [
            "seed",
            "outer",
            "arm"
          ],
          "coordinates": [
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "S0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 68.57638888888889,
              "arm": "W0",
              "correct": 395,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 66.14583333333333,
              "arm": "X0",
              "correct": 381,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.40277777777778,
              "arm": "W0",
              "correct": 250,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "X0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "S0",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 82.29166666666667,
              "arm": "W0",
              "correct": 474,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 80.20833333333333,
              "arm": "X0",
              "correct": 462,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 52.951388888888886,
              "arm": "S0",
              "correct": 305,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.736111111111114,
              "arm": "W0",
              "correct": 298,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 53.81944444444444,
              "arm": "X0",
              "correct": 310,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 41.84027777777778,
              "arm": "S0",
              "correct": 241,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 43.229166666666664,
              "arm": "W0",
              "correct": 249,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "X0",
              "correct": 254,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "S0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 43.40277777777778,
              "arm": "W0",
              "correct": 250,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 44.96527777777778,
              "arm": "X0",
              "correct": 259,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "S0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 59.895833333333336,
              "arm": "W0",
              "correct": 345,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 62.15277777777778,
              "arm": "X0",
              "correct": 358,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "S0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 71.18055555555556,
              "arm": "W0",
              "correct": 410,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 70.65972222222223,
              "arm": "X0",
              "correct": 407,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "S0",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 67.88194444444444,
              "arm": "W0",
              "correct": 391,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 69.79166666666667,
              "arm": "X0",
              "correct": 402,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "S0",
              "correct": 384,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 65.27777777777777,
              "arm": "W0",
              "correct": 376,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 68.05555555555556,
              "arm": "X0",
              "correct": 392,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 42.1875,
              "arm": "W0",
              "correct": 243,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "X0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "S0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 80.55555555555556,
              "arm": "W0",
              "correct": 464,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "X0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 48.263888888888886,
              "arm": "S0",
              "correct": 278,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 53.125,
              "arm": "W0",
              "correct": 306,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.65277777777778,
              "arm": "X0",
              "correct": 286,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "S0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.61805555555556,
              "arm": "W0",
              "correct": 257,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 45.3125,
              "arm": "X0",
              "correct": 261,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 42.53472222222222,
              "arm": "W0",
              "correct": 245,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 43.576388888888886,
              "arm": "X0",
              "correct": 251,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "S0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "W0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 60.416666666666664,
              "arm": "X0",
              "correct": 348,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "S0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 73.4375,
              "arm": "W0",
              "correct": 423,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 73.26388888888889,
              "arm": "X0",
              "correct": 422,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "S0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 68.22916666666667,
              "arm": "W0",
              "correct": 393,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "X0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "x0_vs_s0_both_seeds_positive": true,
            "x0_vs_s0_mean_at_least_1pp": false,
            "x0_vs_s0_subject_risk": true,
            "x0_vs_w0_both_seeds_positive": true,
            "x0_vs_w0_mean_at_least_0_5pp": false
          },
          "paired_seed_count": 2,
          "subject_count": 9
        },
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-cross-subject-block-exchange-001-development-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-subject-block-exchange-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-cross-subject-block-exchange-001-development-v1",
      "round_id": "mvcnet-cross-subject-block-exchange-001-development-v1",
      "run": {
        "bundle_id": "2026-11-20_mvcnet_block_exchange_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 20.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-20T16:39:40.659001+00:00",
        "round_id": "mvcnet-cross-subject-block-exchange-001-development-v1",
        "run_prefix": "2026-11-20_mvcnet_block_exchange_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-20T16:39:56.115354+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-20T16:39:58.461614+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-20T16:40:24.264589+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "603cff7167906e833f841880dcff172c46e3478d3784f72275e939597d78ec56",
                "execution_seconds": 24.095725536346436,
                "queue_seconds": 0.8280825614929199,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10-full-w1",
                "transaction_id": "2026-11-20_mvcnet_block_exchange_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 24.923808097839355
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-20T23:48:50.784791+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "603cff7167906e833f841880dcff172c46e3478d3784f72275e939597d78ec56",
                "execution_seconds": 8507.837190628052,
                "queue_seconds": 1.6664395332336426,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10-full-w1",
                "transaction_id": "2026-11-20_mvcnet_block_exchange_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8509.503630161285
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "envr_analysis": {
          "contrasts": {
            "C0_minus_I0": {
              "ci95_pp": [
                -2.179783950617284,
                1.7845775462962752
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.30864197530864196,
              "per_seed_pp": [
                -1.1766975308641976,
                0.5594135802469136
              ],
              "per_subject_pp": [
                -0.6076388888888888,
                -3.6458333333333335,
                -1.0416666666666667,
                -0.3472222222222222,
                -2.4305555555555554,
                0.0,
                -4.340277777777778,
                4.253472222222222,
                5.381944444444445
              ]
            },
            "C0_minus_S0": {
              "ci95_pp": [
                -0.9452160493827161,
                0.7908950617283951
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.038580246913580245,
              "per_seed_pp": [
                0.05787037037037037,
                0.019290123456790122
              ],
              "per_subject_pp": [
                0.08680555555555555,
                -3.3854166666666665,
                0.9548611111111112,
                0.3472222222222222,
                0.1736111111111111,
                -0.5208333333333334,
                0.6076388888888888,
                1.8229166666666667,
                0.2604166666666667
              ]
            },
            "I0_minus_S0": {
              "ci95_pp": [
                -1.5046296296296295,
                2.0736882716049383
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 1,
              "mean_pp": 0.3472222222222222,
              "per_seed_pp": [
                1.2345679012345678,
                -0.5401234567901234
              ],
              "per_subject_pp": [
                0.6944444444444444,
                0.2604166666666667,
                1.9965277777777777,
                0.6944444444444444,
                2.6041666666666665,
                -0.5208333333333334,
                4.947916666666667,
                -2.4305555555555554,
                -5.121527777777778
              ]
            }
          },
          "coordinate_schema": [
            "seed",
            "outer",
            "arm"
          ],
          "coordinates": [
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "S0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 68.57638888888889,
              "arm": "I0",
              "correct": 395,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "C0",
              "correct": 389,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 44.791666666666664,
              "arm": "I0",
              "correct": 258,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 40.625,
              "arm": "C0",
              "correct": 234,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "S0",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 82.8125,
              "arm": "I0",
              "correct": 477,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 81.59722222222223,
              "arm": "C0",
              "correct": 470,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 52.951388888888886,
              "arm": "S0",
              "correct": 305,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 52.77777777777778,
              "arm": "I0",
              "correct": 304,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 52.43055555555556,
              "arm": "C0",
              "correct": 302,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 41.84027777777778,
              "arm": "S0",
              "correct": 241,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 45.65972222222222,
              "arm": "I0",
              "correct": 263,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 38.71527777777778,
              "arm": "C0",
              "correct": 223,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "S0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 43.75,
              "arm": "I0",
              "correct": 252,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 43.75,
              "arm": "C0",
              "correct": 252,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "S0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 63.19444444444444,
              "arm": "I0",
              "correct": 364,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 58.68055555555556,
              "arm": "C0",
              "correct": 338,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "S0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 70.48611111111111,
              "arm": "I0",
              "correct": 406,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 74.82638888888889,
              "arm": "C0",
              "correct": 431,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "S0",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 65.79861111111111,
              "arm": "I0",
              "correct": 379,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 69.09722222222223,
              "arm": "C0",
              "correct": 398,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "S0",
              "correct": 384,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 66.49305555555556,
              "arm": "I0",
              "correct": 383,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 66.31944444444444,
              "arm": "C0",
              "correct": 382,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "I0",
              "correct": 253,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 40.798611111111114,
              "arm": "C0",
              "correct": 235,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "S0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 79.34027777777777,
              "arm": "I0",
              "correct": 457,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 78.47222222222223,
              "arm": "C0",
              "correct": 452,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 48.263888888888886,
              "arm": "S0",
              "correct": 278,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.826388888888886,
              "arm": "I0",
              "correct": 287,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.479166666666664,
              "arm": "C0",
              "correct": 285,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "S0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 42.708333333333336,
              "arm": "I0",
              "correct": 246,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.791666666666664,
              "arm": "C0",
              "correct": 258,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 42.1875,
              "arm": "I0",
              "correct": 243,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 42.1875,
              "arm": "C0",
              "correct": 243,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "S0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 66.14583333333333,
              "arm": "I0",
              "correct": 381,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 61.979166666666664,
              "arm": "C0",
              "correct": 357,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "S0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 69.27083333333333,
              "arm": "I0",
              "correct": 399,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 73.4375,
              "arm": "C0",
              "correct": 423,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "S0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 60.9375,
              "arm": "I0",
              "correct": 351,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 68.40277777777777,
              "arm": "C0",
              "correct": 394,
              "count": 576,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "c0_vs_i0_both_seeds_positive": false,
            "c0_vs_i0_mean_at_least_0_5pp": false,
            "c0_vs_s0_both_seeds_positive": true,
            "c0_vs_s0_mean_at_least_1pp": false,
            "c0_vs_s0_subject_risk": true
          },
          "paired_seed_count": 2,
          "subject_count": 9
        },
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-envelope-rotation-001-development-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-envelope-rotation-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-envelope-rotation-001-development-v1",
      "round_id": "mvcnet-envelope-rotation-001-development-v1",
      "run": {
        "bundle_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.005,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-21T17:30:15.560968+00:00",
        "round_id": "mvcnet-envelope-rotation-001-development-v1",
        "run_prefix": "2026-11-22_mvcnet_envelope_rotation_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-21T17:30:50.808887+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-21T17:30:53.366481+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-21T17:31:06.619200+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b2580fa756600f1d63b875b0d87f32f796c102c17d20d508e181b432430d96e8",
                "execution_seconds": 11.27688217163086,
                "queue_seconds": 0.966965913772583,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-full-w1",
                "transaction_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12.243848085403442
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T02:24:25.337729+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "b2580fa756600f1d63b875b0d87f32f796c102c17d20d508e181b432430d96e8",
                "execution_seconds": 8684.193619251251,
                "queue_seconds": 1.9324514865875244,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-full-w1",
                "transaction_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8686.126070737839
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-22T02:29:18.768980+00:00",
            "result": {
              "analysis_receipt_sha256": "805ea5f744b764ee0aa1f9dae5ff2eefe1f79ad55f91de89121043b540a99c9d",
              "artifact_manifest_sha256": "9b3addfe80bdfef92bc8521d8955db13a15c8fe18412d8f0e1a2e729a711037e",
              "contract_sha256": "b2580fa756600f1d63b875b0d87f32f796c102c17d20d508e181b432430d96e8",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-full-w1",
              "transaction_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10-tx",
              "transfer_bytes": 1513051,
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
        "envr_analysis": {
          "contrasts": {
            "A125_minus_S0": {
              "ci95_pp": [
                -0.9452160493827161,
                1.4467592592592593
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.2025462962962963,
              "per_seed_pp": [
                0.5015432098765432,
                -0.09645061728395062
              ],
              "per_subject_pp": [
                0.1736111111111111,
                -1.9097222222222223,
                1.0416666666666667,
                1.5625,
                3.90625,
                -1.3888888888888888,
                1.1284722222222223,
                -2.0833333333333335,
                -0.6076388888888888
              ]
            },
            "T125_minus_A125": {
              "ci95_pp": [
                -1.0995370370370372,
                1.1574074074074074
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.09645061728395062,
              "per_seed_pp": [
                0.7330246913580247,
                -0.5401234567901234
              ],
              "per_subject_pp": [
                0.9548611111111112,
                0.6944444444444444,
                0.1736111111111111,
                -0.8680555555555556,
                -1.3888888888888888,
                2.7777777777777777,
                -3.6458333333333335,
                1.0416666666666667,
                1.1284722222222223
              ]
            },
            "T125_minus_S0": {
              "ci95_pp": [
                -0.7137345679012346,
                1.215277777777778
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.29899691358024694,
              "per_seed_pp": [
                1.2345679012345678,
                -0.6365740740740741
              ],
              "per_subject_pp": [
                1.1284722222222223,
                -1.2152777777777777,
                1.2152777777777777,
                0.6944444444444444,
                2.517361111111111,
                1.3888888888888888,
                -2.517361111111111,
                -1.0416666666666667,
                0.5208333333333334
              ]
            }
          },
          "coordinate_schema": [
            "seed",
            "outer",
            "arm"
          ],
          "coordinates": [
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "S0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "A125",
              "correct": 389,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 68.05555555555556,
              "arm": "T125",
              "correct": 392,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.229166666666664,
              "arm": "A125",
              "correct": 249,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 40.97222222222222,
              "arm": "T125",
              "correct": 236,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "S0",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "A125",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 81.94444444444444,
              "arm": "T125",
              "correct": 472,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 52.951388888888886,
              "arm": "S0",
              "correct": 305,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 55.38194444444444,
              "arm": "A125",
              "correct": 319,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 53.298611111111114,
              "arm": "T125",
              "correct": 307,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 41.84027777777778,
              "arm": "S0",
              "correct": 241,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 44.270833333333336,
              "arm": "A125",
              "correct": 255,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 44.270833333333336,
              "arm": "T125",
              "correct": 255,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "S0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 44.61805555555556,
              "arm": "A125",
              "correct": 257,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 47.74305555555556,
              "arm": "T125",
              "correct": 275,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "S0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "A125",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 59.548611111111114,
              "arm": "T125",
              "correct": 343,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "S0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 70.83333333333333,
              "arm": "A125",
              "correct": 408,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 72.56944444444444,
              "arm": "T125",
              "correct": 418,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "S0",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 65.97222222222223,
              "arm": "A125",
              "correct": 380,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "T125",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "S0",
              "correct": 384,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 66.49305555555556,
              "arm": "A125",
              "correct": 383,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 67.88194444444444,
              "arm": "T125",
              "correct": 391,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 41.145833333333336,
              "arm": "A125",
              "correct": 237,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 44.791666666666664,
              "arm": "T125",
              "correct": 258,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "S0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 82.11805555555556,
              "arm": "A125",
              "correct": 473,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 78.64583333333333,
              "arm": "T125",
              "correct": 453,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 48.263888888888886,
              "arm": "S0",
              "correct": 278,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 48.958333333333336,
              "arm": "A125",
              "correct": 282,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.30555555555556,
              "arm": "T125",
              "correct": 284,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "S0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 46.701388888888886,
              "arm": "A125",
              "correct": 269,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "T125",
              "correct": 253,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 39.583333333333336,
              "arm": "A125",
              "correct": 228,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 42.013888888888886,
              "arm": "T125",
              "correct": 242,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "S0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 60.416666666666664,
              "arm": "A125",
              "correct": 348,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 54.861111111111114,
              "arm": "T125",
              "correct": 316,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "S0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 69.61805555555556,
              "arm": "A125",
              "correct": 401,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 69.96527777777777,
              "arm": "T125",
              "correct": 403,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "S0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 69.79166666666667,
              "arm": "A125",
              "correct": 402,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 68.57638888888889,
              "arm": "T125",
              "correct": 395,
              "count": 576,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "t125_vs_a125_both_seeds_positive": false,
            "t125_vs_a125_mean_at_least_0_5pp": false,
            "t125_vs_s0_both_seeds_noninferior": true,
            "t125_vs_s0_mean_at_least_minus_1pp": true,
            "t125_vs_s0_subject_risk": true
          },
          "paired_seed_count": 2,
          "subject_count": 9
        },
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-rate125-001-development-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-rate125-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-rate125-001-development-v1",
      "round_id": "mvcnet-rate125-001-development-v1",
      "run": {
        "bundle_id": "2026-11-22_mvcnet_rate125_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 8.217,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-22T09:28:14.410434+00:00",
        "round_id": "mvcnet-rate125-001-development-v1",
        "run_prefix": "2026-11-22_mvcnet_rate125_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-22T09:29:02.157561+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_mvcnet_rate125_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-22T09:29:05.987538+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_mvcnet_rate125_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T09:29:22.443643+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-22_mvcnet_rate125_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "146dae04f6ca68f5c0d47995f37d18a3862081918d3ff6c7d3b8dd095cd035fd",
                "execution_seconds": 14.550769567489624,
                "queue_seconds": 0.9573426246643066,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_mvcnet_rate125_001_lab10-full-w1",
                "transaction_id": "2026-11-22_mvcnet_rate125_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15.50811219215393
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T14:49:59.779949+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-22_mvcnet_rate125_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "146dae04f6ca68f5c0d47995f37d18a3862081918d3ff6c7d3b8dd095cd035fd",
                "execution_seconds": 7061.8200516700745,
                "queue_seconds": 2.1281442642211914,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_mvcnet_rate125_001_lab10-full-w1",
                "transaction_id": "2026-11-22_mvcnet_rate125_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 7063.948195934296
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-22T14:53:28.150965+00:00",
            "result": {
              "analysis_receipt_sha256": "b966ce08e419120d40a3a587cc4dd56e0f2d81494f1c87ba6e2096e1e3af0c1a",
              "artifact_manifest_sha256": "4bef95abf1155ca4cb979bcc1e271d8f097b2f95b916bd1cb3c6fb92b774bce2",
              "contract_sha256": "146dae04f6ca68f5c0d47995f37d18a3862081918d3ff6c7d3b8dd095cd035fd",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-22_mvcnet_rate125_001_lab10-full-w1",
              "transaction_id": "2026-11-22_mvcnet_rate125_001_lab10-tx",
              "transfer_bytes": 1506970,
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
        "envr_analysis": {
          "contrasts": {
            "J8_minus_S0": {
              "ci95_pp": [
                -0.2700617283950617,
                1.3503086419753088
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.5690586419753086,
              "per_seed_pp": [
                0.5208333333333334,
                0.6172839506172839
              ],
              "per_subject_pp": [
                1.8229166666666667,
                0.6076388888888888,
                1.9965277777777777,
                0.6076388888888888,
                1.7361111111111112,
                -0.4340277777777778,
                1.4756944444444444,
                -1.2152777777777777,
                -1.4756944444444444
              ]
            },
            "P8_minus_J8": {
              "ci95_pp": [
                -0.49189814814814814,
                0.9162808641975307
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.24112654320987653,
              "per_seed_pp": [
                0.2700617283950617,
                0.21219135802469136
              ],
              "per_subject_pp": [
                1.3888888888888888,
                0.6944444444444444,
                0.2604166666666667,
                0.3472222222222222,
                -1.9965277777777777,
                -0.2604166666666667,
                0.6944444444444444,
                1.8229166666666667,
                -0.78125
              ]
            },
            "P8_minus_S0": {
              "ci95_pp": [
                -0.2700617283950618,
                1.8229166666666667
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.8101851851851852,
              "per_seed_pp": [
                0.7908950617283951,
                0.8294753086419753
              ],
              "per_subject_pp": [
                3.2118055555555554,
                1.3020833333333333,
                2.2569444444444446,
                0.9548611111111112,
                -0.2604166666666667,
                -0.6944444444444444,
                2.170138888888889,
                0.6076388888888888,
                -2.2569444444444446
              ]
            }
          },
          "coordinate_schema": [
            "seed",
            "outer",
            "arm"
          ],
          "coordinates": [
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "S0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 68.92361111111111,
              "arm": "J8",
              "correct": 397,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 69.09722222222223,
              "arm": "P8",
              "correct": 398,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.229166666666664,
              "arm": "J8",
              "correct": 249,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 44.791666666666664,
              "arm": "P8",
              "correct": 258,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "S0",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 82.29166666666667,
              "arm": "J8",
              "correct": 474,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 81.59722222222223,
              "arm": "P8",
              "correct": 470,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 52.951388888888886,
              "arm": "S0",
              "correct": 305,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.736111111111114,
              "arm": "J8",
              "correct": 298,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 52.604166666666664,
              "arm": "P8",
              "correct": 303,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 41.84027777777778,
              "arm": "S0",
              "correct": 241,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 40.625,
              "arm": "J8",
              "correct": 234,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 40.27777777777778,
              "arm": "P8",
              "correct": 232,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "S0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 43.05555555555556,
              "arm": "J8",
              "correct": 248,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "P8",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "S0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 60.763888888888886,
              "arm": "J8",
              "correct": 350,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "P8",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "S0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 70.83333333333333,
              "arm": "J8",
              "correct": 408,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 73.4375,
              "arm": "P8",
              "correct": 423,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "S0",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 69.96527777777777,
              "arm": "J8",
              "correct": 403,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "P8",
              "correct": 384,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "S0",
              "correct": 384,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 68.40277777777777,
              "arm": "J8",
              "correct": 394,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 71.00694444444444,
              "arm": "P8",
              "correct": 409,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 46.18055555555556,
              "arm": "J8",
              "correct": 266,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 46.00694444444444,
              "arm": "P8",
              "correct": 265,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "S0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 79.86111111111111,
              "arm": "J8",
              "correct": 460,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 81.07638888888889,
              "arm": "P8",
              "correct": 467,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 48.263888888888886,
              "arm": "S0",
              "correct": 278,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 50.69444444444444,
              "arm": "J8",
              "correct": 292,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 50.520833333333336,
              "arm": "P8",
              "correct": 291,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "S0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 46.00694444444444,
              "arm": "J8",
              "correct": 265,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 42.361111111111114,
              "arm": "P8",
              "correct": 244,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 43.05555555555556,
              "arm": "J8",
              "correct": 248,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 41.49305555555556,
              "arm": "P8",
              "correct": 239,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "S0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 61.63194444444444,
              "arm": "J8",
              "correct": 355,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 62.5,
              "arm": "P8",
              "correct": 360,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "S0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 71.35416666666667,
              "arm": "J8",
              "correct": 411,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "P8",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "S0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 64.0625,
              "arm": "J8",
              "correct": 369,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 65.79861111111111,
              "arm": "P8",
              "correct": 379,
              "count": 576,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "p8_vs_j8_both_seeds_positive": true,
            "p8_vs_j8_mean_at_least_0_5pp": false,
            "p8_vs_s0_both_seeds_noninferior": true,
            "p8_vs_s0_mean_at_least_minus_1pp": true,
            "p8_vs_s0_subject_risk": true
          },
          "paired_seed_count": 2,
          "subject_count": 9
        },
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-auxspace-001-development-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-auxspace-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-auxspace-001-development-v1",
      "round_id": "mvcnet-auxspace-001-development-v1",
      "run": {
        "bundle_id": "2026-11-22_mvcnet_auxspace_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.474,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-22T15:26:49.552823+00:00",
        "round_id": "mvcnet-auxspace-001-development-v1",
        "run_prefix": "2026-11-22_mvcnet_auxspace_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-22T15:27:42.141737+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_mvcnet_auxspace_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-22T15:27:44.808907+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_mvcnet_auxspace_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T15:27:56.161509+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-22_mvcnet_auxspace_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1c09b99b026ff56392fd91b12aa3332650fdbe5e488813502ba2c53f69069bc1",
                "execution_seconds": 8.257291793823242,
                "queue_seconds": 1.7266566753387451,
                "queue_time_policy": "exclude_res
```
