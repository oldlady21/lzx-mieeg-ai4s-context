# State 阅读分段 33

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`b33e7c73ae8f99cedf1826b019198b5cbb302b9510022e3b30aa4e40fac38f82`。UTF-8 字节范围：[16000000, 16500000) / 34406103。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
            25,
                      18,
                      288
                    ],
                    [
                      4,
                      0,
                      29,
                      24,
                      288
                    ],
                    [
                      4,
                      1,
                      14,
                      18,
                      288
                    ],
                    [
                      5,
                      0,
                      16,
                      24,
                      288
                    ],
                    [
                      5,
                      1,
                      20,
                      9,
                      288
                    ],
                    [
                      6,
                      0,
                      7,
                      32,
                      288
                    ],
                    [
                      6,
                      1,
                      30,
                      8,
                      288
                    ],
                    [
                      7,
                      0,
                      14,
                      4,
                      288
                    ],
                    [
                      7,
                      1,
                      12,
                      11,
                      288
                    ],
                    [
                      8,
                      0,
                      14,
                      10,
                      288
                    ],
                    [
                      8,
                      1,
                      13,
                      7,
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
    },
    {
      "campaign_id": "mvcnet-coduty-v5-20261229",
      "closed_at": "2026-12-29T16:43:50.725054+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "allocation_support": 1,
          "check_count": 144,
          "contract_sha256": "42d581e1a6d374690f375a9f5049d42f7842d35e59d3da0b0dbf2bf62f9ebea2",
          "datasets": {
            "BNCI2014001": {
              "arms": {
                "Fixed": {
                  "accuracy_pp": 69.75308641975309,
                  "kappa": 0.596707818930041,
                  "macro_f1": 0.6955425422189562,
                  "nll": 0.7875708055087431,
                  "parameters": 7748,
                  "recall": [
                    0.724537037037037,
                    0.6990740740740741,
                    0.675925925925926,
                    0.6905864197530864
                  ]
                },
                "Rotate": {
                  "accuracy_pp": 67.32253086419753,
                  "kappa": 0.5643004115226338,
                  "macro_f1": 0.669893872953699,
                  "nll": 0.8388470387123349,
                  "parameters": 7748,
                  "recall": [
                    0.6952160493827161,
                    0.6921296296296299,
                    0.6373456790123456,
                    0.66820987654321
                  ]
                },
                "S0": {
                  "accuracy_pp": 66.9560185185185,
                  "kappa": 0.5594135802469137,
                  "macro_f1": 0.6664135998897698,
                  "nll": 0.8485622892024088,
                  "parameters": 54130748,
                  "recall": [
                    0.7114197530864197,
                    0.6689814814814814,
                    0.6280864197530865,
                    0.6697530864197531
                  ]
                },
                "Whole": {
                  "accuracy_pp": 67.49614197530865,
                  "kappa": 0.5666152263374484,
                  "macro_f1": 0.6705578271621228,
                  "nll": 0.8235710975324775,
                  "parameters": 7748,
                  "recall": [
                    0.7229938271604939,
                    0.6743827160493826,
                    0.6180555555555557,
                    0.6844135802469136
                  ]
                }
              },
              "bootstrap": {
                "descriptive": true,
                "repeats": 20000,
                "seed": 20261229,
                "unit": "person"
              },
              "contrasts": {
                "Fixed-Rotate": {
                  "by_person_pp": [
                    -0.1736111111111111,
                    3.4722222222222223,
                    0.3472222222222222,
                    4.861111111111111,
                    6.25,
                    -3.125,
                    6.076388888888889,
                    3.4722222222222223,
                    0.6944444444444444
                  ],
                  "by_seed_pp": [
                    3.1635802469135803,
                    1.6975308641975309
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      20,
                      13,
                      288
                    ],
                    [
                      0,
                      1,
                      14,
                      22,
                      288
                    ],
                    [
                      1,
                      0,
                      41,
                      44,
                      288
                    ],
                    [
                      1,
                      1,
                      45,
                      22,
                      288
                    ],
                    [
                      2,
                      0,
                      10,
                      9,
                      288
                    ],
                    [
                      2,
                      1,
                      9,
                      8,
                      288
                    ],
                    [
                      3,
                      0,
                      37,
                      23,
                      288
                    ],
                    [
                      3,
                      1,
                      32,
                      18,
                      288
                    ],
                    [
                      4,
                      0,
                      35,
                      12,
                      288
                    ],
                    [
                      4,
                      1,
                      28,
                      15,
                      288
                    ],
                    [
                      5,
                      0,
                      24,
                      29,
                      288
                    ],
                    [
                      5,
                      1,
                      18,
                      31,
                      288
                    ],
                    [
                      6,
                      0,
                      42,
                      7,
                      288
                    ],
                    [
                      6,
                      1,
                      24,
                      24,
                      288
                    ],
                    [
                      7,
                      0,
                      23,
                      12,
                      288
                    ],
                    [
                      7,
                      1,
                      18,
                      9,
                      288
                    ],
                    [
                      8,
                      0,
                      13,
                      14,
                      288
                    ],
                    [
                      8,
                      1,
                      11,
                      6,
                      288
                    ]
                  ],
                  "ci95_subject_pp": [
                    0.462962962962963,
                    4.340277777777778
                  ],
                  "fixed": 444,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "Fixed",
                  "lost": 318,
                  "mean_pp": 2.4305555555555554,
                  "min_leave_one_pp": 1.953125,
                  "positive_people": 7,
                  "rational_pp": [
                    175,
                    72
                  ],
                  "right": "Rotate",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "Fixed-S0": {
                  "by_person_pp": [
                    1.5625,
                    11.284722222222221,
                    -1.7361111111111112,
                    7.8125,
                    9.54861111111111,
                    -4.513888888888889,
                    -3.4722222222222223,
                    1.0416666666666667,
                    3.6458333333333335
                  ],
                  "by_seed_pp": [
                    2.2376543209876543,
                    3.3564814814814814
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      34,
                      24,
                      288
                    ],
                    [
                      0,
                      1,
                      35,
                      36,
                      288
                    ],
                    [
                      1,
                      0,
                      58,
                      28,
                      288
                    ],
                    [
                      1,
                      1,
                      60,
                      25,
                      288
                    ],
                    [
                      2,
                      0,
                      9,
                      17,
                      288
                    ],
                    [
                      2,
                      1,
                      10,
                      12,
                      288
                    ],
                    [
                      3,
                      0,
                      55,
                      37,
                      288
                    ],
                    [
                      3,
                      1,
                      52,
                      25,
                      288
                    ],
                    [
                      4,
                      0,
                      51,
                      17,
                      288
                    ],
                    [
                      4,
                      1,
                      42,
                      21,
                      288
                    ],
                    [
                      5,
                      0,
                      30,
                      49,
                      288
                    ],
                    [
                      5,
                      1,
                      31,
                      38,
                      288
                    ],
                    [
                      6,
                      0,
                      21,
                      33,
                      288
                    ],
                    [
                      6,
                      1,
                      28,
                      36,
                      288
                    ],
                    [
                      7,
                      0,
                      13,
                      14,
                      288
                    ],
                    [
                      7,
                      1,
                      19,
                      12,
                      288
                    ],
                    [
                      8,
                      0,
                      23,
                      17,
                      288
                    ],
                    [
                      8,
                      1,
                      27,
                      12,
                      288
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.6365740740740742,
                    6.30787037037037
                  ],
                  "fixed": 598,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "Fixed",
                  "lost": 453,
                  "mean_pp": 2.797067901234568,
                  "min_leave_one_pp": 1.7361111111111112,
                  "positive_people": 6,
                  "rational_pp": [
                    3625,
                    1296
                  ],
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "Fixed-Whole": {
                  "by_person_pp": [
                    0.8680555555555556,
                    5.208333333333333,
                    0.3472222222222222,
                    4.166666666666667,
                    4.166666666666667,
                    -2.0833333333333335,
                    4.513888888888889,
                    1.0416666666666667,
                    2.0833333333333335
                  ],
                  "by_seed_pp": [
                    1.2731481481481481,
                    3.240740740740741
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      20,
                      20,
                      288
                    ],
                    [
                      0,
                      1,
                      23,
                      18,
                      288
                    ],
                    [
                      1,
                      0,
                      30,
                      21,
                      288
                    ],
                    [
                      1,
                      1,
                      41,
                      20,
                      288
                    ],
                    [
                      2,
                      0,
                      12,
                      14,
                      288
                    ],
                    [
                      2,
                      1,
                      10,
                      6,
                      288
                    ],
                    [
                      3,
                      0,
                      28,
                      20,
                      288
                    ],
                    [
                      3,
                      1,
                      39,
                      23,
                      288
                    ],
                    [
                      4,
                      0,
                      26,
                      17,
                      288
                    ],
                    [
                      4,
                      1,
                      31,
                      16,
                      288
                    ],
                    [
                      5,
                      0,
                      24,
                      34,
                      288
                    ],
                    [
                      5,
                      1,
                      28,
                      30,
                      288
                    ],
                    [
                      6,
                      0,
                      30,
                      9,
                      288
                    ],
                    [
                      6,
                      1,
                      30,
                      25,
                      288
                    ],
                    [
                      7,
                      0,
                      15,
                      19,
                      288
                    ],
                    [
                      7,
                      1,
                      16,
                      6,
                      288
                    ],
                    [
                      8,
                      0,
                      14,
                      12,
                      288
                    ],
                    [
                      8,
                      1,
                      15,
                      5,
                      288
                    ]
                  ],
                  "ci95_subject_pp": [
                    0.7330246913580247,
                    3.703703703703704
                  ],
                  "fixed": 432,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "Fixed",
                  "lost": 315,
                  "mean_pp": 2.2569444444444446,
                  "min_leave_one_pp": 1.8880208333333333,
                  "positive_people": 8,
                  "rational_pp": [
                    325,
                    144
                  ],
                  "right": "Whole",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "Rotate-S0": {
                  "by_person_pp": [
                    1.7361111111111112,
                    7.8125,
                    -2.0833333333333335,
                    2.951388888888889,
                    3.298611111111111,
                    -1.3888888888888888,
                    -9.54861111111111,
                    -2.4305555555555554,
                    2.951388888888889
                  ],
                  "by_seed_pp": [
                    -0.9259259259259259,
                    1.6589506172839505
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      25,
                      22,
                      288
                    ],
                    [
                      0,
                      1,
                      29,
                      22,
                      288
                    ],
                    [
                      1,
                      0,
                      64,
                      31,
                      288
                    ],
                    [
                      1,
                      1,
                      39,
                      27,
                      288
                    ],
                    [
                      2,
                      0,
                      5,
                      14,
                      288
                    ],
                    [
                      2,
                      1,
                      7,
                      10,
                      288
                    ],
                    [
                      3,
                      0,
                      47,
                      43,
                      288
                    ],
                    [
                      3,
                      1,
                      37,
                      24,
                      288
                    ],
                    [
                      4,
                      0,
                      36,
                      25,
                      288
                    ],
                    [
                      4,
                      1,
                      30,
                      22,
                      288
                    ],
                    [
                      5,
                      0,
                      27,
                      41,
                      288
                    ],
                    [
                      5,
                      1,
                      30,
                      24,
                      288
                    ],
                    [
                      6,
                      0,
                      4,
                      51,
                      288
                    ],
                    [
                      6,
                      1,
                      22,
                      30,
                      288
                    ],
                    [
                      7,
                      0,
                      13,
                      25,
                      288
                    ],
                    [
                      7,
                      1,
                      14,
                      16,
                      288
                    ],
                    [
                      8,
                      0,
                      21,
                      14,
                      288
                    ],
                    [
                      8,
                      1,
                      21,
                      11,
                      288
                    ]
                  ],
                  "ci95_subject_pp": [
                    -2.8356481481481484,
                    3.260030864197531
                  ],
                  "fixed": 471,
                  "harmed_10": 0,
                  "harmed_5": 1,
                  "incremental_pass": false,
                  "left": "Rotate",
                  "lost": 452,
                  "mean_pp": 0.36651234567901236,
                  "min_leave_one_pp": -0.5642361111111112,
                  "positive_people": 5,
                  "rational_pp": [
                    475,
                    1296
                  ],
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "Rotate-Whole": {
                  "by_person_pp": [
                    1.0416666666666667,
                    1.7361111111111112,
                    0.0,
                    -0.6944444444444444,
                    -2.0833333333333335,
                    1.0416666666666667,
                    -1.5625,
                    -2.4305555555555554,
                    1.3888888888888888
                  ],
                  "by_seed_pp": [
                    -1.8904320987654322,
                    1.5432098765432098
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      10,
                      17,
                      288
                    ],
                    [
                      0,
                      1,
                      23,
                      10,
                      288
                    ],
                    [
                      1,
                      0,
                      54,
                      42,
                      288
                    ],
                    [
                      1,
                      1,
                      27,
                      29,
                      288
                    ],
                    [
                      2,
                      0,
                      3,
                      6,
                      288
                    ],
                    [
                      2,
                      1,
                      9,
                      6,
                      288
                    ],
                    [
                      3,
                      0,
                      16,
                      22,
                      288
                    ],
                    [
                      3,
                      1,
                      26,
                      24,
                      288
                    ],
                    [
                      4,
                      0,
                      17,
                      31,
                      288
                    ],
                    [
                      4,
                      1,
                      17,
                      15,
                      288
                    ],
                    [
                      5,
                      0,
                      13,
                      18,
                      288
                    ],
                    [
                      5,
                      1,
                      27,
                      16,
                      288
                    ],
                    [
                      6,
                      0,
                      4,
                      18,
                      288
                    ],
                    [
                      6,
                      1,
                      19,
                      14,
                      288
                    ],
                    [
                      7,
                      0,
                      7,
                      22,
                      288
                    ],
                    [
                      7,
                      1,
                      10,
                      9,
                      288
                    ],
                    [
                      8,
                      0,
                      10,
                      7,
                      288
                    ],
                    [
                      8,
                      1,
                      10,
                      5,
                      288
                    ]
                  ],
                  "ci95_subject_pp": [
                    -1.1766975308641974,
                    0.7716049382716049
                  ],
                  "fixed": 302,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "Rotate",
                  "lost": 311,
                  "mean_pp": -0.1736111111111111,
                  "min_leave_one_pp": -0.4123263888888889,
                  "positive_people": 4,
                  "rational_pp": [
                    -25,
                    144
                  ],
                  "right": "Whole",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "Whole-S0": {
                  "by_person_pp": [
                    0.6944444444444444,
                    6.076388888888889,
                    -2.0833333333333335,
                    3.6458333333333335,
                    5.381944444444445,
                    -2.4305555555555554,
                    -7.986111111111111,
                    0.0,
                    1.5625
                  ],
                  "by_seed_pp": [
                    0.9645061728395061,
                    0.11574074074074074
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      31,
                      21,
                      288
                    ],
                    [
                      0,
                      1,
                      24,
                      30,
                      288
                    ],
                    [
                      1,
                      0,
                      48,
                      27,
                      288
                    ],
                    [
                      1,
                      1,
                      34,
                      20,
                      288
                    ],
                    [
                      2,
                      0,
                      6,
                      12,
                      288
                    ],
                    [
                      2,
                      1,
                      7,
                      13,
                      288
                    ],
                    [
                      3,
                      0,
                      46,
                      36,
                      288
                    ],
                    [
                      3,
                      1,
                      42,
                      31,
                      288
                    ],
                    [
                      4,
                      0,
                      44,
                      19,
                      288
                    ],
                    [
                      4,
                      1,
                      25,
                      19,
                      288
                    ],
                    [
                      5,
                      0,
                      27,
                      36,
                      288
                    ],
                    [
                      5,
                      1,
                      20,
                      25,
                      288
                    ],
                    [
                      6,
                      0,
                      4,
                      37,
                      288
                    ],
                    [
                      6,
                      1,
                      20,
                      33,
                      288
                    ],
                    [
                      7,
                      0,
                      15,
                      12,
                      288
                    ],
                    [
                      7,
                      1,
                      11,
                      14,
                      288
                    ],
                    [
                      8,
                      0,
                      19,
                      15,
                      288
                    ],
                    [
                      8,
                      1,
                      17,
                      12,
                      288
                    ]
                  ],
                  "ci95_subject_pp": [
                    -2.295524691358024,
                    3.0671296296296298
                  ],
                  "fixed": 440,
                  "harmed_10": 0,
                  "harmed_5": 1,
                  "incremental_pass": false,
                  "left": "Whole",
                  "lost": 412,
                  "mean_pp": 0.5401234567901234,
                  "min_leave_one_pp": -0.1519097222222222,
                  "positive_people": 5,
                  "rational_pp": [
                    175,
                    324
                  ],
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": false
                }
              },
              "cost": {
                "allocator_ratio": 0.04427364706527625,
                "ambiguous_seed_outer": [
                  [
                    0,
                    0
                  ],
                  [
                    1,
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
                    1,
                    6
                  ],
                  [
                    0,
                    7
                  ],
                  [
                    1,
                    7
                  ],
                  [
                    0,
                    8
                  ],
                  [
                    1,
                    8
                  ]
                ],
                "clean_timing_pairs": 0,
                "compared_peaks": {
                  "Rotate": 1.0,
                  "Whole": 0.9320327249842668
                },
                "control_peak_over_reference": {
                  "Rotate": 0.19438246489040556,
                  "Whole": 0.20855755348470928
                },
                "max_process_peak_ratio": 0.19438246489040556,
                "memory_pass": true,
                "pass": true,
                "process_peak_ratio": 0.19438246489040556,
                "summary": {
                  "Fixed": {
                    "max_peak_mib": 1481,
                    "median_allocated_mib": 245.15673828125,
                    "median_peak_mib": 1481.0,
                    "median_seconds": 123.44449999999999,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 18,
                    "total_attempt_seconds": 2398.373,
                    "total_success_seconds": 2398.373
                  },
                  "Rotate": {
                    "max_peak_mib": 1481,
                    "median_allocated_mib": 245.15673828125,
                    "median_peak_mib": 1481.0,
                    "median_seconds": 127.09,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 18,
                    "total_attempt_seconds": 2344.323,
                    "total_success_seconds": 2344.323
                  },
                  "S0": {
                    "max_peak_mib": 7621,
                    "median_allocated_mib": 5537.30615234375,
                    "median_peak_mib": 7619.0,
                    "median_seconds": 135.9925,
                    "memory_caution_count": 0,
                    "retries": 9,
                    "timing_caution_count": 18,
                    "total_attempt_seconds": 2776.9510000000005,
                    "total_success_seconds": 2389.802
                  },
                  "Whole": {
                    "max_peak_mib": 1589,
                    "median_allocated_mib": 366.83056640625,
                    "median_peak_mib": 1589.0,
                    "median_seconds": 98.98750000000001,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 18,
                    "total_attempt_seconds": 1833.53,
                    "total_success_seconds": 1833.53
                  }
                },
                "time_ratio": 1.0143117869413054,
                "time_status": "DESCRIPTIVE_ONLY"
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Fixed": {
                    "selected": {
                      "gradient_l2": 31.312238057454426,
                      "train_acc": 0.9024154589371981,
                      "train_loss": 2.349513057205412,
                      "val_acc": 0.7931034482758621,
                      "val_ce_original": 0.6759142751495043
                    },
                    "selected_epoch_median": 93.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.392671497662862,
                        "train_acc": 0.4584299516908213,
                        "train_loss": 5.15620027118259,
                        "val_acc": 0.3372605363984674,
                        "val_ce_original": 1.372712974415885
                      },
                      "11-20": {
                        "gradient_l2": 17.005823092990454,
                        "train_acc": 0.6757971014492754,
                        "train_loss": 4.329318578044574,
                        "val_acc": 0.5484674329501915,
                        "val_ce_original": 1.2128909190495807
                      },
                      "21-30": {
                        "gradient_l2": 21.364376942316692,
                        "train_acc": 0.7570289855072464,
                        "train_loss": 3.7442988541391165,
                        "val_acc": 0.6574712643678161,
                        "val_ce_original": 1.0124302711751727
                      },
                      "81-90": {
                        "gradient_l2": 31.67786515023973,
                        "train_acc": 0.9035507246376812,
                        "train_loss": 2.3459206016527285,
                        "val_acc": 0.7487547892720305,
                        "val_ce_original": 0.7028247261212932
                      },
                      "91-100": {
                        "gradient_l2": 31.996188990275066,
                        "train_acc": 0.9121739130434783,
                        "train_loss": 2.258638068702486,
                        "val_acc": 0.7544061302681992,
                        "val_ce_original": 0.683181349436442
                      }
                    }
                  },
                  "Rotate": {
                    "selected": {
                      "gradient_l2": 19.624953534868027,
                      "train_acc": 0.8748792270531401,
                      "train_loss": 2.92694943315453,
                      "val_acc": 0.7796934865900382,
                      "val_ce_original": 0.751916241314676
                    },
                    "selected_epoch_median": 97.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.839787093798318,
                        "train_acc": 0.451280193236715,
                        "train_loss": 5.2913720707098655,
                        "val_acc": 0.32672413793103444,
                        "val_ce_original": 1.3730267054504819
                      },
                      "11-20": {
                        "gradient_l2": 11.58890872531467,
                        "train_acc": 0.6496135265700482,
                        "train_loss": 4.643909565276569,
                        "val_acc": 0.5235632183908047,
                        "val_ce_original": 1.2306290219227474
                      },
                      "21-30": {
                        "gradient_l2": 13.25961853398217,
                        "train_acc": 0.7243719806763286,
                        "train_loss": 4.18641450703144,
                        "val_acc": 0.6222222222222222,
                        "val_ce_original": 1.0650393611854978
                      },
                      "81-90": {
                        "gradient_l2": 20.116370275285508,
                        "train_acc": 0.8740338164251207,
                        "train_loss": 2.9223181338773836,
                        "val_acc": 0.728735632183908,
                        "val_ce_original": 0.7543637540605332
                      },
                      "91-100": {
                        "gradient_l2": 20.524012316597833,
                        "train_acc": 0.881207729468599,
                        "train_loss": 2.835820056001346,
                        "val_acc": 0.7375478927203064,
                        "val_ce_original": 0.735200008418825
                      }
                    }
                  },
                  "S0": {
                    "selected": {
                      "gradient_l2": 26.09321207470364,
                      "train_acc": 0.817632850241546,
                      "train_loss": 3.369950920343399,
                      "val_acc": 0.7586206896551725,
                      "val_ce_original": 0.7458305060863495
                    },
                    "selected_epoch_median": 97.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.300600679715474,
                        "train_acc": 0.3999516908212561,
                        "train_loss": 6.381293488873376,
                        "val_acc": 0.29434865900383145,
                        "val_ce_original": 1.3784245987733206
                      },
                      "11-20": {
                        "gradient_l2": 11.335928278499178,
                        "train_acc": 0.5623671497584541,
                        "train_loss": 5.669817377461327,
                        "val_acc": 0.4829501915708813,
                        "val_ce_original": 1.2553262329763837
                      },
                      "21-30": {
                        "gradient_l2": 14.120595094892714,
                        "train_acc": 0.6369082125603865,
                        "train_loss": 5.110718029737473,
                        "val_acc": 0.5957854406130267,
                        "val_ce_original": 1.0878436452812617
                      },
                      "81-90": {
                        "gradient_l2": 24.28495366308424,
                        "train_acc": 0.8069806763285025,
                        "train_loss": 3.43081854780515,
                        "val_acc": 0.7054597701149424,
                        "val_ce_original": 0.7731715482142236
                      },
                      "91-100": {
                        "gradient_l2": 25.89393376244439,
                        "train_acc": 0.8203140096618359,
                        "train_loss": 3.290705090761185,
                        "val_acc": 0.7128352490421457,
                        "val_ce_original": 0.750608343879382
                      }
                    }
                  },
                  "Whole": {
                    "selected": {
                      "gradient_l2": 24.084544870588516,
                      "train_acc": 0.8700483091787439,
                      "train_loss": 2.601103611290455,
                      "val_acc": 0.7825670498084292,
                      "val_ce_original": 0.7001803558733728
                    },
                    "selected_epoch_median": 92.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.44512886736128,
                        "train_acc": 0.4509661835748793,
                        "train_loss": 5.171801103485955,
                        "val_acc": 0.33256704980842916,
                        "val_ce_original": 1.3713506533039943
                      },
                      "11-20": {
                        "gradient_l2": 12.912861076990763,
                        "train_acc": 0.644951690821256,
                        "train_loss": 4.4731076935927065,
                        "val_acc": 0.5243295019157089,
                        "val_ce_original": 1.220492583844397
                      },
                      "21-30": {
                        "gradient_l2": 15.078306078910828,
                        "train_acc": 0.7217874396135265,
                        "train_loss": 3.949282000793351,
                        "val_acc": 0.6181992337164751,
                        "val_ce_original": 1.0450699014796152
                      },
                      "81-90": {
                        "gradient_l2": 22.569008583492703,
                        "train_acc": 0.864951690821256,
                        "train_loss": 2.496645477331347,
                        "val_acc": 0.7295019157088123,
                        "val_ce_original": 0.7326322979397244
                      },
                      "91-100": {
                        "gradient_l2": 22.79331364101834,
                        "train_acc": 0.8780434782608696,
                        "train_loss": 2.3902185637917785,
                        "val_acc": 0.7370689655172414,
                        "val_ce_original": 0.7071440669397513
                      }
                    }
                  }
                }
              },
              "lasting_roles": true,
              "risk_pass": true,
              "specificity": true,
              "split_needed": true,
              "support": true,
              "utility": true
            },
            "BNCI2014004": {
              "arms": {
                "Fixed": {
                  "accuracy_pp": 77.54464285714286,
                  "kappa": 0.5508928571428572,
                  "macro_f1": 0.7741417339912849,
                  "nll": 0.47226189019429987,
                  "parameters": 5506,
                  "recall": [
                    0.788640873015873,
                    0.762251984126984
                  ]
                },
                "Rotate": {
                  "accuracy_pp": 77.02380952380953,
                  "kappa": 0.5404761904761904,
                  "macro_f1": 0.7679612264736145,
                  "nll": 0.5003051196895202,
                  "parameters": 5506,
                  "recall": [
                    0.7848214285714286,
                    0.7556547619047618
                  ]
                },
                "S0": {
                  "accuracy_pp": 73.97569444444444,
                  "kappa": 0.47951388888888885,
                  "macro_f1": 0.7286757421652177,
                  "nll": 0.5107399481990357,
                  "parameters": 15216506,
                  "recall": [
                    0.7321428571428571,
                    0.7473710317460317
                  ]
                },
                "Whole": {
                  "accuracy_pp": 77.19742063492065,
                  "kappa": 0.5439484126984127,
                  "macro_f1": 0.770184263115483,
                  "nll": 0.4761824926688937,
                  "parameters": 5506,
                  "recall": [
                    0.786954365079365,
                    0.7569940476190475
                  ]
                }
              },
              "bootstrap": {
                "descriptive": true,
                "repeats": 20000,
                "seed": 20261229,
                "unit": "person"
              },
              "contrasts": {
                "Fixed-Rotate": {
                  "by_person_pp": [
                    -0.15625,
                    0.0,
                    0.625,
                    0.3125,
                    -0.15625,
                    1.875,
                    3.28125,
                    -0.15625,
                    -0.9375
                  ],
                  "by_seed_pp": [
                    0.7638888888888888,
                    0.2777777777777778
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      12,
                      14,
                      320
                    ],
                    [
                      0,
                      1,
                      15,
                      14,
                      320
                    ],
                    [
                      1,
                      0,
                      12,
                      19,
                      280
                    ],
                    [
                      1,
                      1,
                      23,
                      16,
                      280
                    ],
                    [
                      2,
                      0,
                      16,
                      15,
                      320
                    ],
                    [
                      2,
                      1,
                      10,
                      7,
                      320
                    ],
                    [
                      3,
                      0,
                      4,
                      2,
                      320
                    ],
                    [
                      3,
                      1,
                      13,
                      13,
                      320
                    ],
                    [
                      4,
                      0,
                      3,
                      1,
                      320
                    ],
                    [
                      4,
                      1,
                      1,
                      4,
                      320
                    ],
                    [
                      5,
                      0,
                      13,
                      6,
                      320
                    ],
                    [
                      5,
                      1,
                      17,
                      12,
                      320
                    ],
                    [
                      6,
                      0,
                      23,
                      11,
                      320
                    ],
                    [
                      6,
                      1,
                      14,
                      5,
                      320
                    ],
                    [
                      7,
                      0,
                      11,
                      8,
                      320
                    ],
                    [
                      7,
                      1,
                      6,
                      10,
                      320
                    ],
                    [
                      8,
                      0,
                      38,
                      33,
                      320
                    ],
                    [
                      8,
                      1,
                      19,
                      30,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.1736111111111111,
                    1.3888888888888888
                  ],
                  "fixed": 250,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "Fixed",
                  "lost": 220,
                  "mean_pp": 0.5208333333333334,
                  "min_leave_one_pp": 0.17578125,
                  "positive_people": 4,
                  "rational_pp": [
                    25,
                    48
                  ],
                  "right": "Rotate",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "Fixed-S0": {
                  "by_person_pp": [
                    -0.625,
                    5.714285714285714,
                    3.4375,
                    0.625,
                    -0.3125,
                    5.15625,
                    3.28125,
                    13.28125,
                    1.5625
                  ],
                  "by_seed_pp": [
                    4.5436507936507935,
                    2.5942460317460316
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      31,
                      29,
                      320
                    ],
                    [
                      0,
                      1,
                      22,
                      28,
                      320
                    ],
                    [
                      1,
                      0,
                      44,
                      24,
                      280
                    ],
                    [
                      1,
                      1,
                      35,
                      23,
                      280
                    ],
                    [
                      2,
                      0,
                      33,
                      18,
                      320
                    ],
                    [
                      2,
                      1,
                      19,
                      12,
                      320
                    ],
                    [
                      3,
                      0,
                      8,
                      8,
                      320
                    ],
                    [
                      3,
                      1,
                      17,
                      13,
                      320
                    ],
                    [
                      4,
                      0,
                      4,
                      4,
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
                      35,
                      14,
                      320
                    ],
                    [
                      5,
                      1,
                      31,
                      19,
                      320
                    ],
                    [
                      6,
                      0,
                      23,
                      9,
                      320
                    ],
                    [
                      6,
                      1,
                      17,
                      10,
                      320
                    ],
                    [
                      7,
                      0,
                      55,
                      12,
                      320
                    ],
                    [
                      7,
                      1,
                      58,
                      16,
                      320
                    ],
                    [
                      8,
                      0,
                      90,
                      77,
                      320
                    ],
                    [
                      8,
                      1,
                      37,
                      40,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    1.242559523809524,
                    6.485801091269825
                  ],
                  "fixed": 563,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "Fixed",
                  "lost": 362,
                  "mean_pp": 3.5689484126984126,
                  "min_leave_one_pp": 2.3549107142857144,
                  "positive_people": 7,
                  "rational_pp": [
                    7195,
                    2016
                  ],
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "Fixed-Whole": {
                  "by_person_pp": [
                    -2.65625,
                    1.25,
                    1.71875,
                    0.46875,
                    -0.46875,
                    2.34375,
                    2.96875,
                    -0.625,
                    -1.875
                  ],
                  "by_seed_pp": [
                    -0.19345238095238096,
                    0.8878968253968254
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      14,
                      22,
                      320
                    ],
                    [
                      0,
                      1,
                      14,
                      23,
                      320
                    ],
                    [
                      1,
                      0,
                      16,
                      13,
                      280
                    ],
                    [
                      1,
                      1,
                      17,
                      13,
                      280
                    ],
                    [
                      2,
                      0,
                      8,
                      11,
                      320
                    ],
                    [
                      2,
                      1,
                      21,
                      7,
                      320
                    ],
                    [
                      3,
                      0,
                      6,
                      3,
                      320
                    ],
                    [
                      3,
                      1,
                      12,
                      12,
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
                      1,
                      1,
                      320
                    ],
                    [
                      5,
                      0,
                      16,
                      8,
                      320
                    ],
                    [
                      5,
                      1,
                      22,
                      15,
                      320
                    ],
                    [
                      6,
                      0,
                      16,
                      8,
                      320
                    ],
                    [
                      6,
                      1,
                      17,
                      6,
                      320
                    ],
                    [
                      7,
                      0,
                      8,
                      10,
                      320
                    ],
                    [
                      7,
                      1,
                      9,
                      11,
                      320
                    ],
                    [
                      8,
                      0,
                      47,
                      59,
                      320
                    ],
                    [
                      8,
                      1,
                      20,
                      20,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.8333333333333334,
                    1.5104166666666667
                  ],
                  "fixed": 266,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "Fixed",
                  "lost": 247,
                  "mean_pp": 0.3472222222222222,
                  "min_leave_one_pp": 0.01953125,
                  "positive_people": 5,
                  "rational_pp": [
                    25,
                    72
                  ],
                  "right": "Whole",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "Rotate-S0": {
                  "by_person_pp": [
                    -0.46875,
                    5.714285714285714,
                    2.8125,
                    0.3125,
                    -0.15625,
                    3.28125,
                    0.0,
                    13.4375,
                    2.5
                  ],
                  "by_seed_pp": [
                    3.7797619047619047,
                    2.316468253968254
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      33,
                      29,
                      320
                    ],
                    [
                      0,
                      1,
                      18,
                      25,
                      320
                    ],
                    [
                      1,
                      0,
                      49,
                      22,
                      280
                    ],
                    [
                      1,
                      1,
                      26,
                      21,
                      280
                    ],
                    [
                      2,
                      0,
                      35,
                      21,
                      320
                    ],
                    [
                      2,
                      1,
                      18,
                      14,
                      320
                    ],
                    [
                      3,
                      0,
                      7,
                      9,
                      320
                    ],
                    [
                      3,
                      1,
                      13,
                      9,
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
                      5,
                      4,
                      320
                    ],
                    [
                      5,
                      0,
                      29,
                      15,
                      320
                    ],
                    [
                      5,
                      1,
                      20,
                      13,
                      320
                    ],
                    [
                      6,
                      0,
                      20,
                      18,
                      320
                    ],
                    [
                      6,
                      1,
                      12,
                      14,
                      320
                    ],
                    [
                      7,
                      0,
                      49,
                      9,
                      320
                    ],
                    [
                      7,
                      1,
                      61,
                      15,
                      320
                    ],
                    [
                      8,
                      0,
                      63,
                      55,
                      320
                    ],
                    [
                      8,
                      1,
                      32,
                      24,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    0.78125,
                    6.0788690476190474
                  ],
                  "fixed": 494,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "Rotate",
                  "lost": 323,
                  "mean_pp": 3.0481150793650795,
                  "min_leave_one_pp": 1.7494419642857142,
                  "positive_people": 6,
                  "rational_pp": [
                    6145,
                    2016
                  ],
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": true
                },
                "Rotate-Whole": {
                  "by_person_pp": [
                    -2.5,
                    1.25,
                    1.09375,
                    0.15625,
                    -0.3125,
                    0.46875,
                    -0.3125,
                    -0.46875,
                    -0.9375
                  ],
                  "by_seed_pp": [
                    -0.9573412698412699,
                    0.6101190476190477
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      10,
                      16,
                      320
                    ],
                    [
                      0,
                      1,
                      11,
                      21,
                      320
                    ],
                    [
                      1,
                      0,
                      16,
                      6,
                      280
                    ],
                    [
                      1,
                      1,
                      10,
                      13,
                      280
                    ],
                    [
                      2,
                      0,
                      6,
                      10,
                      320
                    ],
                    [
                      2,
                      1,
                      17,
                      6,
                      320
                    ],
                    [
                      3,
                      0,
                      4,
                      3,
                      320
                    ],
                    [
                      3,
                      1,
                      7,
                      7,
                      320
                    ],
                    [
                      4,
                      0,
                      2,
                      7,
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
                      9,
                      8,
                      320
                    ],
                    [
                      5,
                      1,
                      13,
                      11,
                      320
                    ],
                    [
                      6,
                      0,
                      15,
                      19,
                      320
                    ],
                    [
                      6,
                      1,
                      5,
                      3,
                      320
                    ],
                    [
                      7,
                      0,
                      6,
                      11,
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
                      50,
                      67,
                      320
                    ],
                    [
                      8,
                      1,
                      20,
                      9,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    -0.9027777777777778,
                    0.4861111111111111
                  ],
                  "fixed": 211,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": false,
                  "left": "Rotate",
                  "lost": 222,
                  "mean_pp": -0.1736111111111111,
                  "min_leave_one_pp": -0.3515625,
                  "positive_people": 4,
                  "rational_pp": [
                    -25,
                    144
                  ],
                  "right": "Whole",
                  "risk_pass": true,
                  "stable_positive": false
                },
                "Whole-S0": {
                  "by_person_pp": [
                    2.03125,
                    4.464285714285714,
                    1.71875,
                    0.15625,
                    0.15625,
                    2.8125,
                    0.3125,
                    13.90625,
                    3.4375
                  ],
                  "by_seed_pp": [
                    4.737103174603175,
                    1.7063492063492063
                  ],
                  "cells_outer_seed_fixed_lost_n": [
                    [
                      0,
                      0,
                      37,
                      27,
                      320
                    ],
                    [
                      0,
                      1,
                      17,
                      14,
                      320
                    ],
                    [
                      1,
                      0,
                      36,
                      19,
                      280
                    ],
                    [
                      1,
                      1,
                      27,
                      19,
                      280
                    ],
                    [
                      2,
                      0,
                      35,
                      17,
                      320
                    ],
                    [
                      2,
                      1,
                      10,
                      17,
                      320
                    ],
                    [
                      3,
                      0,
                      5,
                      8,
                      320
                    ],
                    [
                      3,
                      1,
                      14,
                      10,
                      320
                    ],
                    [
                      4,
                      0,
                      6,
                      3,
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
                      27,
                      14,
                      320
                    ],
                    [
                      5,
                      1,
                      25,
                      20,
                      320
                    ],
                    [
                      6,
                      0,
                      14,
                      8,
                      320
                    ],
                    [
                      6,
                      1,
                      11,
                      15,
                      320
                    ],
                    [
                      7,
                      0,
                      55,
                      10,
                      320
                    ],
                    [
                      7,
                      1,
                      63,
                      19,
                      320
                    ],
                    [
                      8,
                      0,
                      84,
                      59,
                      320
                    ],
                    [
                      8,
                      1,
                      26,
                      29,
                      320
                    ]
                  ],
                  "ci95_subject_pp": [
                    1.1557539682539684,
                    6.173301091269825
                  ],
                  "fixed": 496,
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "incremental_pass": true,
                  "left": "Whole",
                  "lost": 314,
                  "mean_pp": 3.2217261904761907,
                  "min_leave_one_pp": 1.8861607142857142,
                  "positive_people": 9,
                  "rational_pp": [
                    2165,
                    672
                  ],
                  "right": "S0",
                  "risk_pass": true,
                  "stable_positive": true
                }
              },
              "cost": {
                "allocator_ratio": 0.046232235090568646,
                "ambiguous_seed_outer": [
                  [
                    0,
                    0
                  ],
                  [
                    1,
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
                    1,
                    6
                  ],
                  [
                    0,
                    7
                  ],
                  [
                    1,
                    7
                  ],
                  [
                    0,
                    8
                  ],
                  [
                    1,
                    8
                  ]
                ],
                "clean_timing_pairs": 0,
                "compared_peaks": {
                  "Rotate": 1.0,
                  "Whole": 0.9363222871994802
                },
                "control_peak_over_reference": {
                  "Rotate": 0.23503506768879465,
                  "Whole": 0.251019409557984
                },
                "max_process_peak_ratio": 0.23503506768879465,
                "memory_pass": true,
                "pass": true,
                "process_peak_ratio": 0.23503506768879465,
                "summary": {
                  "Fixed": {
                    "max_peak_mib": 1441,
                    "median_allocated_mib": 208.62939453125,
                    "median_peak_mib": 1441.0,
                    "median_seconds": 92.3395,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 18,
                    "total_attempt_seconds": 1812.914,
                    "total_success_seconds": 1812.914
                  },
                  "Rotate": {
                    "max_peak_mib": 1441,
                    "median_allocated_mib": 208.62939453125,
                    "median_peak_mib": 1441.0,
                    "median_seconds": 89.9445,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 18,
                    "total_attempt_seconds": 1815.165,
                    "total_success_seconds": 1815.165
                  },
                  "S0": {
                    "max_peak_mib": 6131,
                    "median_allocated_mib": 4512.63916015625,
                    "median_peak_mib": 6131.0,
                    "median_seconds": 129.0995,
                    "memory_caution_count": 0,
                    "retries": 8,
                    "timing_caution_count": 18,
                    "total_attempt_seconds": 3130.8199999999993,
                    "total_success_seconds": 2272.876
                  },
                  "Whole": {
                    "max_peak_mib": 1539,
                    "median_allocated_mib": 339.19189453125,
                    "median_peak_mib": 1539.0,
                    "median_seconds": 83.0175,
                    "memory_caution_count": 0,
                    "retries": 0,
                    "timing_caution_count": 18,
                    "total_attempt_seconds": 1604.8089999999997,
                    "total_success_seconds": 1604.8089999999997
                  }
                },
                "time_ratio": 0.7668894289265348,
                "time_status": "DESCRIPTIVE_ONLY"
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
                  "Fixed": {
                    "selected": {
                      "gradient_l2": 9.473355849583944,
                      "train_acc": 0.8111877705627706,
                      "train_loss": 2.0372789482275646,
                      "val_acc": 0.737641293891294,
                      "val_ce_original": 0.5701665331919988
                    },
                    "selected_epoch_median": 79.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.606735671891107,
                        "train_acc": 0.6496905814093314,
                        "train_loss": 2.6175367516941495,
                        "val_acc": 0.5458011664261665,
                        "val_ce_original": 0.6895187957419289
                      },
                      "11-20": {
                        "gradient_l2": 9.639293070634205,
                        "train_acc": 0.7519182148869649,
                        "train_loss": 2.3433014958655396,
                        "val_acc": 0.6455092592592593,
                        "val_ce_original": 0.6384485082493888
                      },
                      "21-30": {
                        "gradient_l2": 9.815548369619583,
                        "train_acc": 0.7767810545935546,
                        "train_loss": 2.2187131671331546,
                        "val_acc": 0.6627338864838864,
                        "val_ce_original": 0.6045394465327263
                      },
                      "81-90": {
                        "gradient_l2": 8.678475663397048,
                        "train_acc": 0.8202302789802789,
                        "train_loss": 1.9844378708027028,
                        "val_acc": 0.6942033429533429,
                        "val_ce_original": 0.5777330648567941
                      },
                      "91-100": {
                        "gradient_l2": 8.469348520702788,
                        "train_acc": 0.8275337451899953,
                        "train_loss": 1.961506893127053,
                        "val_acc": 0.6961802549302549,
                        "val_ce_original": 0.5767075702548028
                      }
                    }
                  },
                  "Rotate": {
                    "selected": {
                      "gradient_l2": 7.992051998774211,
                      "train_acc": 0.7894172378547377,
                      "train_loss": 2.249213726873751,
                      "val_acc": 0.7307599807599808,
                      "val_ce_original": 0.5900161763032278
                    },
                    "selected_epoch_median": 70.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.145957146750556,
                        "train_acc": 0.6428595478595479,
                        "train_loss": 2.708095842776475,
                        "val_acc": 0.5410663179413179,
                        "val_ce_original": 0.689799061914285
                      },
                      "11-20": {
                        "gradient_l2": 8.142795607778762,
                        "train_acc": 0.7449581379268879,
                        "train_loss": 2.4819857324494254,
                        "val_acc": 0.6433679052429052,
                        "val_ce_original": 0.6450528100960785
                      },
                      "21-30": {
                        "gradient_l2": 8.051273747285208,
                        "train_acc": 0.7691771133958634,
                        "train_loss": 2.3705234483877815,
                        "val_acc": 0.6598349567099566,
                        "val_ce_original": 0.6141921171711551
                      },
                      "81-90": {
                        "gradient_l2": 7.272778552108341,
                        "train_acc": 0.8083065776815777,
                        "train_loss": 2.1553308892912337,
                        "val_acc": 0.6827122414622415,
                        "val_ce_original": 0.5871995572414662
                      },
                      "91-100": {
                        "gradient_l2": 7.236725144916111,
                        "train_acc": 0.811147637085137,
                        "train_loss": 2.1397346078245727,
                        "val_acc": 0.6861375661375662,
                        "val_ce_original": 0.5838975023064348
                      }
                    }
                  },
                  "S0": {
                    "selected": {
                      "gradient_l2": 7.730225933922662,
                      "train_acc": 0.7253382034632034,
                      "train_loss": 3.0708337772775582,
                      "val_acc": 0.7106932419432419,
                      "val_ce_original": 0.5893828719854355
                    },
                    "selected_epoch_median": 84.0,
                    "spikes": {
                      "fit-S0-BNCI2014004-seed0-outer7": {
                        "train_loss": [
                          3,
                          6,
                          13,
                          23,
                          25,
                          44,
                          73,
                          78,
                          91
                        ],
                        "val_ce_original": []
                      },
                      "fit-S0-BNCI2014004-seed1-outer7": {
                        "train_loss": [
                          11,
                          35,
                          37,
                          45,
                          63,
                          67,
                          75
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 7.118673288822175,
                        "train_acc": 0.5873105309042809,
                        "train_loss": 626.2313426461044,
                        "val_acc": 0.5157503607503607,
                        "val_ce_original": 0.6916099571519427
                      },
                      "11-20": {
                        "gradient_l2": 7.4138280961248615,
                        "train_acc": 0.6647894871332372,
                        "train_loss": 273.2132934916019,
                        "val_acc": 0.607894721019721,
                        "val_ce_original": 0.656596627086401
                      },
                      "21-30": {
                        "gradient_l2": 7.463376091586219,
                        "train_acc": 0.6954891925204425,
                        "train_loss": 45.45374809907541,
                        "val_acc": 0.6346924603174604,
                        "val_ce_original": 0.6307368318239848
                      },
                      "81-90": {
                        "gradient_l2": 7.550034218364292,
                        "train_acc": 0.7469332461519961,
                        "train_loss": 2.9660641259838036,
                        "val_acc": 0.6649624218374218,
                        "val_ce_original": 0.6012867062456078
                      },
                      "91-100": {
                        "gradient_l2": 7.615284311771392,
                        "train_acc": 0.7544958513708515,
                        "train_loss": 177.1857179877272,
                        "val_acc": 0.6688654401154401,
                        "val_ce_original": 0.598299212836557
                      }
                    }
                  },
                  "Whole": {
                    "selected": {
                      "gradient_l2": 8.431992186440361,
                      "train_acc": 0.8005869708994708,
                      "train_loss": 1.9796969137809894,
                      "val_acc": 0.7333784271284272,
                      "val_ce_original": 0.577230284611384
                    },
                    "selected_epoch_median": 85.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.841820025444033,
                        "train_acc": 0.6362366221741221,
                        "train_loss": 2.6488962880328852,
                        "val_acc": 0.5319766113516115,
                        "val_ce_original": 0.689672872589694
                      },
                      "11-20": {
                        "gradient_l2": 9.435460768805608,
                        "train_acc": 0.7341968795093794,
                        "train_loss": 2.4223127232216024,
                        "val_acc": 0.6381075637325638,
                        "val_ce_original": 0.6454120789964993
                      },
                      "21-30": {
                        "gradient_l2": 9.400132976637947,
                        "train_acc": 0.7628022787397787,
                        "train_loss": 2.2969480893126235,
                        "val_acc": 0.6599380711880712,
                        "val_ce_original": 0.6160852424800397
                      },
                      "81-90": {
                        "gradient_l2": 8.596409773826599,
                        "train_acc": 0.803855294011544,
                        "train_loss": 2.0111159701810943,
                        "val_acc": 0.6816405122655123,
                        "val_ce_original": 0.590957947820425
                      },
                      "91-100": {
                        "gradient_l2": 8.315673797660404,
                        "train_acc": 0.8104117063492065,
                        "train_loss": 1.987403118069525,
                        "val_acc": 0.6893371212121211,
                        "val_ce_original": 0.5918776279522313
                      }
                    }
                  }
                }
              },
              "lasting_roles": false,
              "risk_pass": true,
              "specificity": false,
              "split_needed": false,
              "support": false,
              "utility": true
            }
          },
          "disposition": "ROTATION_NOT_SEPARATED",
          "equal_dataset_delta_pp": 3.1830081569664905,
          "fit_count": 144,
          "fit_seal_sha256": "1c42dc68e48a32afa03826aaf0f813080087fd1f874cfee42e7e3bd2d17f3c91",
          "hosts_sha256": "5c7d38063ab9ddafe88af63bb7339c2e022be9f109fe2cdd3dbf38ab9d5c0dd2",
          "intake_proof": {
            "analysis_receipt_sha256": "a05d346464f29acac8a26462ff328c629b7ca9e66db7b22555c2e2ab56801797",
            "artifact_manifest_sha256": "78545a3f2a7c057d816207420afaa6da2d6fa0da9ee0e46f70719fac3ed80f85",
            "contract_sha256": "42d581e1a6d374690f375a9f5049d42f7842d35e59d3da0b0dbf2bf62f9ebea2",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-29_mvcnet_coduty_lab10-full-w1",
            "transaction_id": "2026-12-29_mvcnet_coduty_lab10-tx",
            "transfer_bytes": 40411471,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-co-duty-v1",
          "run_id": "2026-12-29_mvcnet_coduty_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Whole",
              "outer": 1,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 22,
              "seed": 0,
              "source_only_shadow_epoch": 18,
              "task_id": "fit-Whole-BNCI2014004-seed0-outer1"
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
              "arm": "Whole",
              "outer": 5,
              "primary_acc_ties": 16,
              "primary_ce_tiebreaks": 13,
              "primary_epoch": 51,
              "seed": 1,
              "source_only_shadow_epoch": 67,
              "task_id": "fit-Whole-BNCI2014004-seed1-outer5"
            }
          ],
          "supporting_datasets": 1,
          "transaction_id": "2026-12-29_mvcnet_coduty_lab10-tx",
          "utility_support": 2,
          "whole_support": 1
        },
        "next_training_authorized": false,
        "reason": "ROTATION_NOT_SEPARATED",
        "round_id": "mvcnet-co-duty-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-co-duty-v1",
      "closing_run": {
        "analysis_receipt_sha256": "a05d346464f29acac8a26462ff328c629b7ca9e66db7b22555c2e2ab56801797",
        "artifact_manifest_sha256": "78545a3f2a7c057d816207420afaa6da2d6fa0da9ee0e46f70719fac3ed80f85",
        "contract_sha256": "42d581e1a6d374690f375a9f5049d42f7842d35e59d3da0b0dbf2bf62f9ebea2",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-29_mvcnet_coduty_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-29_mvcnet_coduty_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-29_mvcnet_coduty_lab10-tx",
        "transfer_bytes": 40411471,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Within explicit 24h user authorization from 2026-12-29 20:12 +08 through Dec 30 20:12 +08, including all wait, recovery and prior work. R143 closed, R144 is a separate V5 CO placement study on 001 and 004, RawJoint vs S0 Fixed Uniform. One fully paired research decision with a 17h cap and earlier absolute closeout limit Dec 30 17:20 +08, no reset. Lab10 DataSpace/lzx only, physical GPU 2 excluded, agy paused. See ai4s/programs/mvcnet/research/co_allocation_20261229/AUTHORIZATION.md"
    },
    {
      "campaign_id": "mvcnet-cojoint-v5-20261230",
      "closed_at": "2026-12-29T18:18:54.770518+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "3ee60e44704a725214c8401e2d03643d68488b173a5c6c65df424027d8b4f63c",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Fixed": 69.59876543209877,
                    "RawJoint": 69.61805555555556,
                    "S0": 65.85648148148147,
                    "Uniform": 70.06172839506173
                  },
                  "by_person_pp": {
                    "Fixed": [
                      76.5625,
                      49.30555555555555,
                      88.54166666666666,
                      55.55555555555556,
                      66.14583333333333,
                      59.375,
                      73.09027777777779,
                      78.125,
                      79.6875
                    ],
                    "RawJoint": [
                      78.125,
                      48.78472222222222,
                      88.19444444444444,
                      57.986111111111114,
                      67.88194444444444,
                      57.46527777777778,
                      73.61111111111111,
                      77.77777777777779,
                      76.73611111111111
                    ],
                    "S0": [
                      73.61111111111111,
                      38.88888888888889,
                      87.32638888888889,
                      49.479166666666664,
                      62.15277777777778,
                      55.55555555555556,
                      68.40277777777777,
                      78.125,
                      79.16666666666666
                    ],
                    "Uniform": [
                      77.77777777777779,
                      51.04166666666667,
                      88.36805555555556,
                      57.986111111111114,
                      68.05555555555556,
                      56.94444444444444,
                      71.52777777777779,
                      78.99305555555556,
                      79.86111111111111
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
                  4.513888888888889,
                  9.895833333333334,
                  0.8680555555555556,
                  8.506944444444445,
                  5.729166666666667,
                  1.909722222222222,
                  5.208333333333334,
                  -0.3472222222222222,
                  -2.4305555555555554
                ],
                "by_seed_pp": [
                  4.012345679012346,
                  3.5108024691358026
                ],
                "fixed_trial_seed": 648,
                "harmed": 0,
                "left": "RawJoint",
                "lost_trial_seed": 453,
                "mean_pp": 3.761574074074074,
                "person_seed_pp": [
                  [
                    6.944444444444445,
                    2.0833333333333335
                  ],
                  [
                    8.333333333333334,
                    11.458333333333334
                  ],
                  [
                    0.0,
                    1.7361111111111112
                  ],
                  [
                    8.333333333333334,
                    8.680555555555555
                  ],
                  [
                    6.944444444444445,
                    4.513888888888889
                  ],
                  [
                    5.555555555555555,
                    -1.7361111111111112
                  ],
                  [
                    3.8194444444444446,
                    6.597222222222222
                  ],
                  [
                    -0.3472222222222222,
                    -0.3472222222222222
                  ],
                  [
                    -3.4722222222222223,
                    -1.3888888888888888
                  ]
                ],
                "right": "S0",
                "risk_pass": true,
                "severe": 0,
                "wins": 7
              },
              "controls": {
                "Fixed": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.5625,
                      -0.5208333333333334,
                      -0.3472222222222222,
                      2.4305555555555554,
                      1.7361111111111112,
                      -1.909722222222222,
                      0.5208333333333333,
                      -0.3472222222222222,
                      -2.951388888888889
                    ],
                    "by_seed_pp": [
                      -0.2700617283950616,
                      0.308641975308642
                    ],
                    "fixed_trial_seed": 224,
                    "harmed": 0,
                    "left": "RawJoint",
                    "lost_trial_seed": 223,
                    "mean_pp": 0.01929012345679008,
                    "person_seed_pp": [
                      [
                        2.7777777777777777,
                        0.3472222222222222
                      ],
                      [
                        -2.0833333333333335,
                        1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        0.0
                      ],
                      [
                        2.7777777777777777,
                        2.0833333333333335
                      ],
                      [
                        1.7361111111111112,
                        1.7361111111111112
                      ],
                      [
                        -2.4305555555555554,
                        -1.3888888888888888
                      ],
                      [
                        0.3472222222222222,
                        0.6944444444444444
                      ],
                      [
                        1.0416666666666667,
                        -1.7361111111111112
                      ],
                      [
                        -5.902777777777778,
                        0.0
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.9513888888888893,
                      10.416666666666666,
                      1.2152777777777777,
                      6.076388888888889,
                      3.9930555555555554,
                      3.819444444444444,
                      4.6875,
                      0.0,
                      0.5208333333333333
                    ],
                    "by_seed_pp": [
                      4.282407407407407,
                      3.2021604938271606
                    ],
                    "fixed_trial_seed": 630,
                    "harmed": 0,
                    "left": "Fixed",
                    "lost_trial_seed": 436,
                    "mean_pp": 3.742283950617284,
                    "person_seed_pp": [
                      [
                        4.166666666666667,
                        1.7361111111111112
                      ],
                      [
                        10.416666666666666,
                        10.416666666666666
                      ],
                      [
                        0.6944444444444444,
                        1.7361111111111112
                      ],
                      [
                        5.555555555555555,
                        6.597222222222222
                      ],
                      [
                        5.208333333333333,
                        2.7777777777777777
                      ],
                      [
                        7.986111111111111,
                        -0.3472222222222222
                      ],
                      [
                        3.4722222222222223,
                        5.902777777777778
                      ],
                      [
                        -1.3888888888888888,
                        1.3888888888888888
                      ],
                      [
                        2.4305555555555554,
                        -1.3888888888888888
                      ]
                    ],
                    "right": "S0",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  }
                },
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.3472222222222223,
                      -2.2569444444444446,
                      -0.1736111111111111,
                      0.0,
                      -0.1736111111111111,
                      0.5208333333333334,
                      2.0833333333333335,
                      -1.2152777777777777,
                      -3.125
                    ],
                    "by_seed_pp": [
                      -0.30864197530864196,
                      -0.5787037037037037
                    ],
                    "fixed_trial_seed": 187,
                    "harmed": 0,
                    "left": "RawJoint",
                    "lost_trial_seed": 210,
                    "mean_pp": -0.4436728395061728,
                    "person_seed_pp": [
                      [
                        2.0833333333333335,
                        -1.3888888888888888
                      ],
                      [
                        -0.3472222222222222,
                        -4.166666666666667
                      ],
                      [
                        -0.3472222222222222,
                        0.0
                      ],
                      [
                        -0.3472222222222222,
                        0.3472222222222222
                      ],
                      [
                        -0.6944444444444444,
                        0.3472222222222222
                      ],
                      [
                        1.0416666666666667,
                        0.0
                      ],
                      [
                        0.3472222222222222,
                        3.8194444444444446
                      ],
                      [
                        -1.3888888888888888,
                        -1.0416666666666667
                      ],
                      [
                        -3.125,
                        -3.125
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      4.166666666666666,
                      12.152777777777779,
                      1.0416666666666667,
                      8.506944444444445,
                      5.902777777777779,
                      1.388888888888889,
                      3.125,
                      0.8680555555555556,
                      0.6944444444444444
                    ],
                    "by_seed_pp": [
                      4.320987654320987,
                      4.0895061728395055
                    ],
                    "fixed_trial_seed": 661,
                    "harmed": 0,
                    "left": "Uniform",
                    "lost_trial_seed": 443,
                    "mean_pp": 4.205246913580247,
                    "person_seed_pp": [
                      [
                        4.861111111111111,
                        3.4722222222222223
                      ],
                      [
                        8.680555555555555,
                        15.625
                      ],
                      [
                        0.3472222222222222,
                        1.7361111111111112
                      ],
                      [
                        8.680555555555555,
                        8.333333333333334
                      ],
                      [
                        7.638888888888889,
                        4.166666666666667
                      ],
                      [
                        4.513888888888889,
                        -1.7361111111111112
                      ],
                      [
                        3.4722222222222223,
                        2.7777777777777777
                      ],
                      [
                        1.0416666666666667,
                        0.6944444444444444
                      ],
                      [
                        -0.3472222222222222,
                        1.7361111111111112
                      ]
                    ],
                    "right": "S0",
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
                  "Fixed": {
                    "selected": {
                      "gradient_l2": 30.791632334391277,
                      "train_acc": 0.9009661835748791,
                      "train_loss": 2.408984568383959,
                      "val_acc": 0.7873563218390803,
                      "val_ce_original": 0.7015875859393014
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.060260518391926,
                        "train_acc": 0.45915458937198067,
                        "train_loss": 5.147228240304523,
                        "val_acc": 0.3305555555555555,
                        "val_ce_original": 1.3730959024694231
                      },
                      "11-20": {
                        "gradient_l2": 17.43658759329054,
                        "train_acc": 0.67243961352657,
                        "train_loss": 4.350116137001249,
                        "val_acc": 0.5347701149425287,
                        "val_ce_original": 1.2156873308950003
                      },
                      "21-30": {
                        "gradient_l2": 21.855882347954644,
                        "train_acc": 0.7670772946859903,
                        "train_loss": 3.761971919072999,
                        "val_acc": 0.6375478927203067,
                        "val_ce_original": 1.0226563380824194
                      },
                      "81-90": {
                        "gradient_l2": 31.030437978108726,
                        "train_acc": 0.9069323671497584,
                        "train_loss": 2.365699030790064,
                        "val_acc": 0.7359195402298851,
                        "val_ce_original": 0.7101456170280774
                      },
                      "91-100": {
                        "gradient_l2": 31.235600132412383,
                        "train_acc": 0.9141545893719807,
                        "train_loss": 2.2554454783598583,
                        "val_acc": 0.745977011494253,
                        "val_ce_original": 0.6904254058996836
                      }
                    }
                  },
                  "RawJoint": {
                    "selected": {
                      "gradient_l2": 37.15163093143039,
                      "train_acc": 0.8949275362318841,
                      "train_loss": 2.2340426494677863,
                      "val_acc": 0.7844827586206896,
                      "val_ce_original": 0.6918669823143218
                    },
                    "selected_epoch_median": 93.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.211565078629388,
                        "train_acc": 0.45842995169082124,
                        "train_loss": 5.113966535859638,
                        "val_acc": 0.33429118773946365,
                        "val_ce_original": 1.3727533996105197
                      },
                      "11-20": {
                        "gradient_l2": 18.08398756980896,
                        "train_acc": 0.6730193236714975,
                        "train_loss": 4.275092857082686,
                        "val_acc": 0.539463601532567,
                        "val_ce_original": 1.2106372094816633
                      },
                      "21-30": {
                        "gradient_l2": 23.558413977093167,
                        "train_acc": 0.7643719806763285,
                        "train_loss": 3.655479217237896,
                        "val_acc": 0.639080459770115,
                        "val_ce_original": 1.0130743828084734
                      },
                      "81-90": {
                        "gradient_l2": 33.257544146643745,
                        "train_acc": 0.9038647342995171,
                        "train_loss": 2.1953824538323614,
                        "val_acc": 0.7327586206896552,
                        "val_ce_original": 0.7070605943600337
                      },
                      "91-100": {
                        "gradient_l2": 32.58261513710022,
                        "train_acc": 0.9114734299516909,
                        "train_loss": 2.0830522457758587,
                        "val_acc": 0.7393678160919541,
                        "val_ce_original": 0.6884697195556428
                      }
                    }
                  },
                  "S0": {
                    "selected": {
                      "gradient_l2": 21.240302668677437,
                      "train_acc": 0.8166666666666667,
                      "train_loss": 3.36524165670077,
                      "val_acc": 0.7614942528735632,
                      "val_ce_original": 0.7730957700146569
                    },
                    "selected_epoch_median": 92.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.42474975321028,
                        "train_acc": 0.4008212560386474,
                        "train_loss": 6.335294163227081,
                        "val_acc": 0.29808429118773944,
                        "val_ce_original": 1.379063661230935
                      },
                      "11-20": {
                        "gradient_l2": 10.353591267267864,
                        "train_acc": 0.5642512077294686,
                        "train_loss": 5.631548315286636,
                        "val_acc": 0.4829501915708812,
                        "val_ce_original": 1.2573607898420758
                      },
                      "21-30": {
                        "gradient_l2": 12.971820330619812,
                        "train_acc": 0.651086956521739,
                        "train_loss": 5.048293496171635,
                        "val_acc": 0.5894636015325669,
                        "val_ce_original": 1.0977532804012298
                      },
                      "81-90": {
                        "gradient_l2": 22.452881219651964,
                        "train_acc": 0.8149033816425121,
                        "train_loss": 3.3686551046040325,
                        "val_acc": 0.7039272030651341,
                        "val_ce_original": 0.7956151141060723
                      },
                      "91-100": {
                        "gradient_l2": 23.203888188468085,
                        "train_acc": 0.8269565217391305,
                        "train_loss": 3.216345323622227,
                        "val_acc": 0.7140804597701149,
                        "val_ce_original": 0.7732755745450656
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 34.051502015855576,
                      "train_acc": 0.9089371980676328,
                      "train_loss": 2.1629387968116336,
                      "val_acc": 0.7844827586206896,
                      "val_ce_original": 0.6790092637141546
                    },
                    "selected_epoch_median": 93.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.250606542163426,
                        "train_acc": 0.45922705314009665,
                        "train_loss": 5.113827072911792,
                        "val_acc": 0.33371647509578545,
                        "val_ce_original": 1.3726073092884485
                      },
                      "11-20": {
                        "gradient_l2": 18.107197613186305,
                        "train_acc": 0.6738647342995169,
                        "train_loss": 4.2763340142038135,
                        "val_acc": 0.5347701149425288,
                        "val_ce_original": 1.2105397830406825
                      },
                      "21-30": {
                        "gradient_l2": 23.582738086912368,
                        "train_acc": 0.765072463768116,
                        "train_loss": 3.655223777890205,
                        "val_acc": 0.6355363984674329,
                        "val_ce_original": 1.0120597627427843
                      },
                      "81-90": {
                        "gradient_l2": 33.8043783929613,
                        "train_acc": 0.9069082125603865,
                        "train_loss": 2.192168981995847,
                        "val_acc": 0.7339080459770115,
                        "val_ce_original": 0.7033375488387213
                      },
                      "91-100": {
                        "gradient_l2": 33.04153256416321,
                        "train_acc": 0.9157971014492754,
                        "train_loss": 2.0766501391099563,
                        "val_acc": 0.7431992337164751,
                        "val_ce_original": 0.6838536027404998
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 99.98568650852562,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Fixed": {
                  "accuracy_pp": 69.59876543209877,
                  "kappa": 0.5946502057613169,
                  "macro_f1": 0.6958073434118871,
                  "nll": 0.7931891309858864,
                  "parameters": 7748,
                  "recall": [
                    0.7191358024691358,
                    0.6921296296296297,
                    0.6689814814814814,
                    0.7037037037037037
                  ]
                },
                "RawJoint": {
                  "accuracy_pp": 69.61805555555557,
                  "kappa": 0.5949074074074074,
                  "macro_f1": 0.6945202837592206,
                  "nll": 0.7844570235040202,
                  "parameters": 7748,
                  "recall": [
                    0.7083333333333333,
                    0.7121913580246912,
                    0.6720679012345679,
                    0.6921296296296297
                  ]
                },
                "S0": {
                  "accuracy_pp": 65.85648148148148,
                  "kappa": 0.544753086419753,
                  "macro_f1": 0.655242310620537,
                  "nll": 0.8525896272443627,
                  "parameters": 54130748,
                  "recall": [
                    0.7160493827160495,
                    0.64429012345679,
                    0.6319444444444443,
                    0.6419753086419754
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 70.06172839506173,
                  "kappa": 0.6008230452674896,
                  "macro_f1": 0.7008123412672592,
                  "nll": 0.7791957778916331,
                  "parameters": 7748,
                  "recall": [
                    0.7145061728395063,
                    0.7006172839506174,
                    0.6805555555555557,
                    0.7067901234567902
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Fixed": 79.07407407407408,
                    "RawJoint": 79.93055555555556,
                    "S0": 78.42592592592592,
                    "Uniform": 79.08564814814814
                  },
                  "by_person_pp": {
                    "Fixed": [
                      67.5,
                      67.91666666666667,
                      77.49999999999999,
                      88.75,
                      98.125,
                      75.3125,
                      92.8125,
                      80.3125,
                      63.4375
                    ],
                    "RawJoint": [
                      69.375,
                      70.0,
                      78.125,
                      90.3125,
                      97.81249999999999,
                      76.5625,
                      92.81250000000001,
                      79.375,
                      64.99999999999999
                    ],
                    "S0": [
                      66.25,
                      64.58333333333333,
                      73.4375,
                      89.375,
                      98.4375,
                      74.375,
                      91.875,
                      80.0,
                      67.5
                    ],
                    "Uniform": [
                      65.625,
                      68.33333333333333,
                      77.1875,
                      89.6875,
                      97.81249999999999,
                      77.5,
                      91.5625,
                      79.375,
                      64.68750000000001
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
                    "Fixed": 76.14583333333333,
                    "RawJoint": 75.79861111111111,
                    "S0": 74.54861111111111,
                    "Uniform": 75.76388888888889
                  },
                  "by_person_pp": {
                    "Fixed": [
                      57.8125,
                      62.18749999999999,
                      85.625,
                      79.6875,
                      96.5625,
                      74.0625,
                      85.625,
                      86.5625,
                      57.1875
                    ],
                    "RawJoint": [
                      55.93749999999999,
                      61.875,
                      84.0625,
                      79.06249999999999,
                      96.25,
                      75.3125,
                      85.0,
                      87.5,
                      57.1875
                    ],
                    "S0": [
                      63.4375,
                      60.0,
                      74.0625,
                      79.375,
                      95.3125,
                      70.0,
                      82.8125,
                      87.1875,
                      58.74999999999999
                    ],
                    "Uniform": [
                      56.56250000000001,
                      62.81250000000001,
                      86.25,
                      79.375,
                      96.875,
                      74.37499999999999,
                      85.00000000000001,
                      84.6875,
                      55.93749999999999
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
                  -2.1875,
                  3.3928571428571432,
                  7.34375,
                  0.3125,
                  0.15625,
                  3.75,
                  1.5625,
                  -0.15625,
                  -2.03125
                ],
                "by_seed_pp": [
                  1.3293650793650795,
                  1.369047619047619
                ],
                "fixed_trial_seed": 466,
                "harmed": 0,
                "left": "RawJoint",
                "lost_trial_seed": 391,
                "mean_pp": 1.349206349206349,
                "person_seed_pp": [
                  [
                    -0.3125,
                    -4.0625
                  ],
                  [
                    3.2142857142857144,
                    3.5714285714285716
                  ],
                  [
                    9.0625,
                    5.625
                  ],
                  [
                    1.5625,
                    -0.9375
                  ],
                  [
                    -0.625,
                    0.9375
                  ],
                  [
                    2.5,
                    5.0
                  ],
                  [
                    0.3125,
                    2.8125
                  ],
                  [
                    -0.3125,
                    0.0
                  ],
                  [
                    -3.4375,
                    -0.625
                  ]
                ],
                "right": "S0",
                "risk_pass": true,
                "severe": 0,
                "wins": 6
              },
              "controls": {
                "Fixed": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.0,
                      0.7142857142857143,
                      -0.46875,
                      0.46875,
                      -0.3125,
                      1.25,
                      -0.3125,
                      0.0,
                      0.78125
                    ],
                    "by_seed_pp": [
                      0.8581349206349206,
                      -0.3869047619047619
                    ],
                    "fixed_trial_seed": 145,
                    "harmed": 0,
                    "left": "RawJoint",
                    "lost_trial_seed": 132,
                    "mean_pp": 0.2356150793650794,
                    "person_seed_pp": [
                      [
                        -0.3125,
                        0.3125
                      ],
                      [
                        1.7857142857142858,
                        -0.35714285714285715
                      ],
                      [
                        0.3125,
                        -1.25
                      ],
                      [
                        1.25,
                        -0.3125
                      ],
                      [
                        0.0,
                        -0.625
                      ],
                      [
                        0.9375,
                        1.5625
                      ],
                      [
                        -0.3125,
                        -0.3125
                      ],
                      [
                        0.9375,
                        -0.9375
                      ],
                      [
                        3.125,
                        -1.5625
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.1875,
                      2.6785714285714284,
                      7.8125,
                      -0.15625,
                      0.46875,
                      2.5,
                      1.875,
                      -0.15625,
                      -2.8125
                    ],
                    "by_seed_pp": [
                      0.4712301587301588,
                      1.755952380952381
                    ],
                    "fixed_trial_seed": 457,
                    "harmed": 0,
                    "left": "Fixed",
                    "lost_trial_seed": 395,
                    "mean_pp": 1.1135912698412698,
                    "person_seed_pp": [
                      [
                        0.0,
                        -4.375
                      ],
                      [
                        1.4285714285714286,
                        3.9285714285714284
                      ],
                      [
                        8.75,
                        6.875
                      ],
                      [
                        0.3125,
                        -0.625
                      ],
                      [
                        -0.625,
                        1.5625
                      ],
                      [
                        1.5625,
                        3.4375
                      ],
                      [
                        0.625,
                        3.125
                      ],
                      [
                        -1.25,
                        0.9375
                      ],
                      [
                        -6.5625,
                        0.9375
                      ]
                    ],
                    "right": "S0",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  }
                },
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.5625,
                      0.1785714285714286,
                      -0.625,
                      0.15625,
                      -0.3125,
                      0.0,
                      0.625,
                      1.40625,
                      0.78125
                    ],
                    "by_seed_pp": [
                      0.6448412698412699,
                      0.193452380952381
                    ],
                    "fixed_trial_seed": 148,
                    "harmed": 0,
                    "left": "RawJoint",
                    "lost_trial_seed": 124,
                    "mean_pp": 0.4191468253968254,
                    "person_seed_pp": [
                      [
                        0.0,
                        3.125
                      ],
                      [
                        1.4285714285714286,
                        -1.0714285714285714
                      ],
                      [
                        0.625,
                        -1.875
                      ],
                      [
                        1.25,
                        -0.9375
                      ],
                      [
                        0.0,
                        -0.625
                      ],
                      [
                        -2.1875,
                        2.1875
                      ],
                      [
                        0.9375,
                        0.3125
                      ],
                      [
                        1.25,
                        1.5625
                      ],
                      [
                        2.5,
                        -0.9375
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -3.75,
                      3.2142857142857144,
                      7.96875,
                      0.15625,
                      0.46875,
                      3.75,
                      0.9375,
                      -1.5625,
                      -2.8125
                    ],
                    "by_seed_pp": [
                      0.6845238095238096,
                      1.1755952380952381
                    ],
                    "fixed_trial_seed": 474,
                    "harmed": 0,
                    "left": "Uniform",
                    "lost_trial_seed": 423,
                    "mean_pp": 0.930059523809524,
                    "person_seed_pp": [
                      [
                        -0.3125,
                        -7.1875
                      ],
                      [
                        1.7857142857142858,
                        4.642857142857143
                      ],
                      [
                        8.4375,
                        7.5
                      ],
                      [
                        0.3125,
                        0.0
                      ],
                      [
                        -0.625,
                        1.5625
                      ],
                      [
                        4.6875,
                        2.8125
                      ],
                      [
                        -0.625,
                        2.5
                      ],
                      [
                        -1.5625,
                        -1.5625
                      ],
                      [
                        -5.9375,
                        0.3125
                      ]
                    ],
                    "right": "S0",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Fixed": {
                    "selected": {
                      "gradient_l2": 9.112124707963732,
                      "train_acc": 0.8053488756613757,
                      "train_loss": 2.05275392068757,
                      "val_acc": 0.763083213083213,
                      "val_ce_original": 0.5662287407451205
                    },
                    "selected_epoch_median": 85.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.009097692701552,
                        "train_acc": 0.6506407076719577,
                        "train_loss": 2.613545597703369,
                        "val_acc": 0.5664420995670996,
                        "val_ce_original": 0.6892070854703586
                      },
                      "11-20": {
                        "gradient_l2": 9.750460818078786,
                        "train_acc": 0.7467203282828283,
                        "train_loss": 2.3471662243428053,
                        "val_acc": 0.6873668229918231,
                        "val_ce_original": 0.6336986858811644
                      },
                      "21-30": {
                        "gradient_l2": 9.511686854892309,
                        "train_acc": 0.774976025132275,
                        "train_loss": 2.2240775126660313,
                        "val_acc": 0.7093828162578162,
                        "val_ce_original": 0.5950534807311165
                      },
                      "81-90": {
                        "gradient_l2": 8.375248882505629,
                        "train_acc": 0.8210000300625301,
                        "train_loss": 1.9911181941186937,
                        "val_acc": 0.7230775012025011,
                        "val_ce_original": 0.5665572971933418
                      },
                      "91-100": {
                        "gradient_l2": 8.559481162495082,
                        "train_acc": 0.826365891053391,
                        "train_loss": 1.9727705536727551,
                        "val_acc": 0.7242902236652237,
                        "val_ce_original": 0.5675054262081782
                      }
                    }
                  },
                  "RawJoint": {
                    "selected": {
                      "gradient_l2": 9.127674447165596,
                      "train_acc": 0.8044785654160654,
                      "train_loss": 1.998085277389597,
                      "val_acc": 0.7664622414622415,
                      "val_ce_original": 0.5702153262164857
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.291354409853618,
                        "train_acc": 0.6497733285233285,
                        "train_loss": 2.5931047322573484,
                        "val_acc": 0.5642703823953823,
                        "val_ce_original": 0.6892322661148177
                      },
                      "11-20": {
                        "gradient_l2": 10.267691485087077,
                        "train_acc": 0.7425057118807119,
                        "train_loss": 2.3175557065230827,
                        "val_acc": 0.6851497113997114,
                        "val_ce_original": 0.6336653341021803
                      },
                      "21-30": {
                        "gradient_l2": 10.095448350906373,
                        "train_acc": 0.770843253968254,
                        "train_loss": 2.187039122691861,
                        "val_acc": 0.7061607142857143,
                        "val_ce_original": 0.5955827252732383
                      },
                      "81-90": {
                        "gradient_l2": 8.974648115370009,
                        "train_acc": 0.8167019901394901,
                        "train_loss": 1.9399657283668164,
                        "val_acc": 0.724452861952862,
                        "val_ce_original": 0.5684273023572233
                      },
                      "91-100": {
                        "gradient_l2": 9.325852955712213,
                        "train_acc": 0.8231044071669074,
                        "train_loss": 1.9221519051657785,
                        "val_acc": 0.7256890331890332,
                        "val_ce_original": 0.5704285345143743
                      }
                    }
                  },
                  "S0": {
                    "selected": {
                      "gradient_l2": 7.330130789015028,
                      "train_acc": 0.749072570947571,
                      "train_loss": 2.949251940515306,
                      "val_acc": 0.7375210437710438,
                      "val_ce_original": 0.5775601830747392
                    },
                    "selected_epoch_median": 78.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 7.036949102083843,
                        "train_acc": 0.5935829274891774,
                        "train_loss": 3.7294966589521477,
                        "val_acc": 0.5211354617604618,
                        "val_ce_original": 0.6916800599959161
                      },
                      "11-20": {
                        "gradient_l2": 6.753050103452471,
                        "train_acc": 0.6775759078884078,
                        "train_loss": 3.4155644675095878,
                        "val_acc": 0.6262241462241462,
                        "val_ce_original": 0.6535225991573598
                      },
                      "21-30": {
                        "gradient_l2": 7.210541233751509,
                        "train_acc": 0.7044687950937951,
                        "train_loss": 3.2419860677365904,
                        "val_acc": 0.6569699975949976,
                        "val_ce_original": 0.6227456738551457
                      },
                      "81-90": {
                        "gradient_l2": 7.0414144105381435,
                        "train_acc": 0.7606476972101972,
                        "train_loss": 2.8667001640355148,
                        "val_acc": 0.6992430254930255,
                        "val_ce_original": 0.586120035747687
                      },
                      "91-100": {
                        "gradient_l2": 7.049544539716509,
                        "train_acc": 0.7674672318422318,
                        "train_loss": 2.827173101063128,
                        "val_acc": 0.6979518398268398,
                        "val_ce_original": 0.5816220468944974
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 10.380643447240194,
                      "train_acc": 0.8077373436748437,
                      "train_loss": 2.0194736606544916,
                      "val_acc": 0.767313011063011,
                      "val_ce_original": 0.571273523900244
                    },
                    "selected_epoch_median": 78.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.360282887352838,
                        "train_acc": 0.6489478114478113,
                        "train_loss": 2.5934058396021524,
                        "val_acc": 0.5683285233285233,
                        "val_ce_original": 0.689056633412838
                      },
                      "11-20": {
                        "gradient_l2": 10.245332397354977,
                        "train_acc": 0.745524515993266,
                        "train_loss": 2.316317630542649,
                        "val_acc": 0.6856679894179895,
                        "val_ce_original": 0.6325637206435204
                      },
                      "21-30": {
                        "gradient_l2": 10.014087809456719,
                        "train_acc": 0.7740100408850409,
                        "train_loss": 2.1859658479690554,
                        "val_acc": 0.7071909571909571,
                        "val_ce_original": 0.5946236486236254
                      },
                      "81-90": {
                        "gradient_l2": 8.954957813686796,
                        "train_acc": 0.8205686327561328,
                        "train_loss": 1.9358186576101515,
                        "val_acc": 0.7227486171236172,
                        "val_ce_original": 0.5695262620018587
                      },
                      "91-100": {
                        "gradient_l2": 9.187537476751539,
                        "train_acc": 0.8262492484367484,
                        "train_loss": 1.915668680358816,
                        "val_acc": 0.725818302068302,
                        "val_ce_original": 0.571161113679409
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 99.96381560918124,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Fixed": {
                  "accuracy_pp": 77.56448412698413,
                  "kappa": 0.5512896825396826,
                  "macro_f1": 0.774821576228033,
                  "nll": 0.4832696304510906,
                  "parameters": 5506,
                  "recall": [
                    0.7981646825396825,
                    0.753125
                  ]
                },
                "RawJoint": {
                  "accuracy_pp": 77.80009920634922,
                  "kappa": 0.5560019841269841,
                  "macro_f1": 0.7772009537697402,
                  "nll": 0.48209851069087306,
                  "parameters": 5506,
                  "recall": [
                    0.7903273809523809,
                    0.7656746031746032
                  ]
                },
                "S0": {
                  "accuracy_pp": 76.45089285714286,
                  "kappa": 0.5290178571428572,
                  "macro_f1": 0.763393247956659,
                  "nll": 0.493786782910076,
                  "parameters": 15216506,
                  "recall": [
                    0.7813988095238096,
                    0.7476190476190475
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 77.38095238095238,
                  "kappa": 0.5476190476190477,
                  "macro_f1": 0.7730199697058259,
                  "nll": 0.4823257920516561,
                  "parameters": 5506,
                  "recall": [
                    0.7941468253968254,
                    0.7534722222222223
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": 2.5553902116402116,
          "fit_count": 144,
          "fit_seal_sha256": "f4b701214a2811ae4199e23b01666d68e24a801070bfd80c68c715f7435ce9cf",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "b602b5fb40a850b3befeafc3320a8324c0c53dfb38790ba788e563baa46a54d7",
            "artifact_manifest_sha256": "d001de7e51fc5fe021893708dd7ee6f5c95a206c25cb85366c1b7bacab3908a0",
            "contract_sha256": "3ee60e44704a725214c8401e2d03643d68488b173a5c6c65df424027d8b4f63c",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cojoint_lab10-tx",
            "transfer_bytes": 51481640,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-cojoint-v1",
          "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "RawJoint",
              "outer": 3,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 83,
              "seed": 2,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-RawJoint-BNCI2014004-seed2-outer3"
            },
            {
              "arm": "S0",
              "outer": 7,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 77,
              "seed": 2,
              "source_only_shadow_epoch": 58,
              "task_id": "fit-S0-BNCI2014004-seed2-outer7"
            },
            {
              "arm": "RawJoint",
              "outer": 1,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 67,
              "seed": 3,
              "source_only_shadow_epoch": 30,
              "task_id": "fit-RawJoint-BNCI2014004-seed3-outer1"
            },
            {
              "arm": "S0",
              "outer": 7,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 74,
              "seed": 3,
              "source_only_shadow_epoch": 85,
              "task_id": "fit-S0-BNCI2014004-seed3-outer7"
            },
            {
              "arm": "S0",
              "outer": 8,
              "primary_acc_ties": 13,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 87,
              "seed": 3,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-S0-BNCI2014004-seed3-outer8"
            },
            {
              "arm": "Uniform",
              "outer": 8,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 77,
              "seed": 3,
              "source_only_shadow_epoch": 81,
              "task_id": "fit-Uniform-BNCI2014004-seed3-outer8"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_cojoint_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cojoint-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cojoint-v1",
      "closing_run": {
        "analysis_receipt_sha256": "b602b5fb40a850b3befeafc3320a8324c0c53dfb38790ba788e563baa46a54d7",
        "artifact_manifest_sha256": "d001de7e51fc5fe021893708dd7ee6f5c95a206c25cb85366c1b7bacab3908a0",
        "contract_sha256": "3ee60e44704a725214c8401e2d03643d68488b173a5c6c65df424027d8b4f63c",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_cojoint_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_cojoint_lab10-tx",
        "transfer_bytes": 51481640,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Within explicit 24h user authorization 2026-12-29 20:12 +08 through Dec 30 20:12 +08 incl all waiting and prior work. R144 closed. R145 is one new serial V5 CO comparison on exposed 001 and 004 only, PostPair vs Fixed Dense WholePair. Single study guard 17:00 +08 Dec 30 from 02:00 +08 preparation, Lab10 DataSpace/lzx only, physical GPU 2 excluded. One verified technical first failure without a valid output may be restored once, all costs retained. No prior results combined. agy stays paused. See ai4s/programs/mvcnet/research/co_allocation_20261229/AUTHORIZATION.md"
    },
    {
      "campaign_id": "mvcnet-coevent-v5-20261230",
      "closed_at": "2026-12-29T20:14:35.791791+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "871028c95640d12972c620093976cc30f5f949fc9d9c5d3363bdf84d3bfc9cd9",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Dense": 76.65895061728394,
                    "Fixed": 69.46373456790124,
                    "PostPair": 74.2091049382716,
                    "WholePair": 67.26466049382717
                  },
                  "by_person_pp": {
                    "Dense": [
                      82.63888888888889,
                      59.02777777777778,
                      93.40277777777779,
                      71.52777777777777,
                      74.47916666666667,
                      67.01388888888889,
                      78.47222222222221,
                      80.38194444444444,
                      82.98611111111111
                    ],
                    "Fixed": [
                      76.5625,
                      52.60416666666667,
                      88.19444444444444,
                      57.291666666666664,
                      70.48611111111111,
                      56.423611111111114,
                      65.45138888888889,
                      77.43055555555556,
                      80.72916666666667
                    ],
                    "PostPair": [
                      79.6875,
                      52.08333333333333,
                      91.14583333333333,
                      67.53472222222223,
                      71.00694444444444,
                      61.80555555555556,
                      78.81944444444444,
                      82.63888888888889,
                      83.15972222222221
                    ],
                    "WholePair": [
                      70.48611111111111,
                      51.5625,
                      85.76388888888889,
                      53.64583333333333,
                      64.93055555555556,
                      52.43055555555556,
                      76.38888888888889,
                      74.30555555555556,
                      75.86805555555556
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
                  3.125,
                  -0.5208333333333334,
                  2.9513888888888893,
                  10.243055555555555,
                  0.5208333333333334,
                  5.381944444444445,
                  13.368055555555555,
                  5.208333333333333,
                  2.4305555555555554
                ],
                "by_seed_pp": [
                  5.054012345679013,
                  4.436728395061728
                ],
                "fixed_trial_seed": 570,
                "harmed": 0,
                "left": "PostPair",
                "lost_trial_seed": 324,
                "mean_pp": 4.74537037037037,
                "person_seed_pp": [
                  [
                    3.8194444444444446,
                    2.4305555555555554
                  ],
                  [
                    0.6944444444444444,
                    -1.7361111111111112
                  ],
                  [
                    4.513888888888889,
                    1.3888888888888888
                  ],
                  [
                    13.194444444444445,
                    7.291666666666667
                  ],
                  [
                    0.0,
                    1.0416666666666667
                  ],
                  [
                    6.25,
                    4.513888888888889
                  ],
                  [
                    9.375,
                    17.36111111111111
                  ],
                  [
                    5.555555555555555,
                    4.861111111111111
                  ],
                  [
                    2.0833333333333335,
                    2.7777777777777777
                  ]
                ],
                "right": "Fixed",
                "risk_pass": true,
                "severe": 0,
                "wins": 8
              },
              "controls": {
                "Dense": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.9513888888888893,
                      -6.944444444444445,
                      -2.2569444444444446,
                      -3.9930555555555554,
                      -3.4722222222222223,
                      -5.208333333333334,
                      0.3472222222222223,
                      2.2569444444444446,
                      0.1736111111111111
                    ],
                    "by_seed_pp": [
                      -2.5077160493827164,
                      -2.3919753086419755
                    ],
                    "fixed_trial_seed": 304,
                    "harmed": 2,
                    "left": "PostPair",
                    "lost_trial_seed": 431,
                    "mean_pp": -2.449845679012346,
                    "person_seed_pp": [
                      [
                        -3.8194444444444446,
                        -2.0833333333333335
                      ],
                      [
                        -6.25,
                        -7.638888888888889
                      ],
                      [
                        -2.7777777777777777,
                        -1.7361111111111112
                      ],
                      [
                        -5.555555555555555,
                        -2.4305555555555554
                      ],
                      [
                        -3.4722222222222223,
                        -3.4722222222222223
                      ],
                      [
                        -6.25,
                        -4.166666666666667
                      ],
                      [
                        3.125,
                        -2.4305555555555554
                      ],
                      [
                        2.0833333333333335,
                        2.4305555555555554
                      ],
                      [
                        0.3472222222222222,
                        0.0
                      ]
                    ],
                    "right": "Dense",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      6.076388888888889,
                      6.423611111111111,
                      5.208333333333334,
                      14.23611111111111,
                      3.993055555555556,
                      10.590277777777779,
                      13.020833333333334,
                      2.951388888888889,
                      2.2569444444444446
                    ],
                    "by_seed_pp": [
                      7.561728395061729,
                      6.828703703703704
                    ],
                    "fixed_trial_seed": 676,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 303,
                    "mean_pp": 7.195216049382716,
                    "person_seed_pp": [
                      [
                        7.638888888888889,
                        4.513888888888889
                      ],
                      [
                        6.944444444444445,
                        5.902777777777778
                      ],
                      [
                        7.291666666666667,
                        3.125
                      ],
                      [
                        18.75,
                        9.722222222222221
                      ],
                      [
                        3.4722222222222223,
                        4.513888888888889
                      ],
                      [
                        12.5,
                        8.680555555555555
                      ],
                      [
                        6.25,
                        19.791666666666668
                      ],
                      [
                        3.4722222222222223,
                        2.4305555555555554
                      ],
                      [
                        1.7361111111111112,
                        2.7777777777777777
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  }
                },
                "WholePair": {
                  "candidate_control": {
                    "by_person_pp": [
                      9.20138888888889,
                      0.5208333333333333,
                      5.381944444444445,
                      13.88888888888889,
                      6.076388888888889,
                      9.375,
                      2.4305555555555554,
                      8.333333333333332,
                      7.291666666666666
                    ],
                    "by_seed_pp": [
                      7.214506172839506,
                      6.674382716049383
                    ],
                    "fixed_trial_seed": 736,
                    "harmed": 0,
                    "left": "PostPair",
                    "lost_trial_seed": 376,
                    "mean_pp": 6.944444444444445,
                    "person_seed_pp": [
                      [
                        10.416666666666666,
                        7.986111111111111
                      ],
                      [
                        3.125,
                        -2.0833333333333335
                      ],
                      [
                        7.291666666666667,
                        3.4722222222222223
                      ],
                      [
                        13.194444444444445,
                        14.583333333333334
                      ],
                      [
                        5.902777777777778,
                        6.25
                      ],
                      [
                        5.208333333333333,
                        13.541666666666666
                      ],
                      [
                        0.0,
                        4.861111111111111
                      ],
                      [
                        11.11111111111111,
                        5.555555555555555
                      ],
                      [
                        8.680555555555555,
                        5.902777777777778
                      ]
                    ],
                    "right": "WholePair",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -6.076388888888889,
                      -1.0416666666666665,
                      -2.4305555555555554,
                      -3.6458333333333335,
                      -5.555555555555555,
                      -3.993055555555556,
                      10.9375,
                      -3.125,
                      -4.861111111111111
                    ],
                    "by_seed_pp": [
                      -2.160493827160494,
                      -2.237654320987654
                    ],
                    "fixed_trial_seed": 491,
                    "harmed": 2,
                    "left": "WholePair",
                    "lost_trial_seed": 605,
                    "mean_pp": -2.199074074074074,
                    "person_seed_pp": [
                      [
                        -6.597222222222222,
                        -5.555555555555555
                      ],
                      [
                        -2.4305555555555554,
                        0.3472222222222222
                      ],
                      [
                        -2.7777777777777777,
                        -2.0833333333333335
                      ],
                      [
                        0.0,
                        -7.291666666666667
                      ],
                      [
                        -5.902777777777778,
                        -5.208333333333333
                      ],
                      [
                        1.0416666666666667,
                        -9.027777777777779
                      ],
                      [
                        9.375,
                        12.5
                      ],
                      [
                        -5.555555555555555,
                        -0.6944444444444444
                      ],
                      [
                        -6.597222222222222,
                        -3.125
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 1
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Dense": {
                    "selected": {
                      "gradient_l2": 33.08813921610514,
                      "train_acc": 0.9507246376811594,
                      "train_loss": 1.7644480715195339,
                      "val_acc": 0.8764367816091954,
                      "val_ce_original": 0.4756094573272599
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.850345402293737,
                        "train_acc": 0.5406280193236715,
                        "train_loss": 4.856392047802608,
                        "val_acc": 0.3992337164750958,
                        "val_ce_original": 1.3588067498472
                      },
                      "11-20": {
                        "gradient_l2": 24.432852835125388,
                        "train_acc": 0.7643961352657004,
                        "train_loss": 3.772029265430238,
                        "val_acc": 0.6719348659003831,
                        "val_ce_original": 1.0839805904361937
                      },
                      "21-30": {
                        "gradient_l2": 28.701210403442385,
                        "train_acc": 0.8355797101449275,
                        "train_loss": 3.1233189544743967,
                        "val_acc": 0.7670498084291187,
                        "val_ce_original": 0.8046194338136249
                      },
                      "81-90": {
                        "gradient_l2": 33.81255081494649,
                        "train_acc": 0.9466666666666667,
                        "train_loss": 1.7808817978534437,
                        "val_acc": 0.8363984674329502,
                        "val_ce_original": 0.5008099216553901
                      },
                      "91-100": {
                        "gradient_l2": 32.61167725986904,
                        "train_acc": 0.9554106280193236,
                        "train_loss": 1.6877027357618013,
                        "val_acc": 0.8360153256704981,
                        "val_ce_original": 0.4827438169883357
                      }
                    }
                  },
                  "Fixed": {
                    "selected": {
                      "gradient_l2": 30.117541842990452,
                      "train_acc": 0.909903381642512,
                      "train_loss": 2.3523604108227625,
                      "val_acc": 0.7998084291187739,
                      "val_ce_original": 0.6710251619418462
                    },
                    "selected_epoch_median": 94.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.963435970412359,
                        "train_acc": 0.4592753623188406,
                        "train_loss": 5.1676419377326965,
                        "val_acc": 0.34022988505747126,
                        "val_ce_original": 1.3724301212363774
                      },
                      "11-20": {
                        "gradient_l2": 16.63616601096259,
                        "train_acc": 0.6660386473429951,
                        "train_loss": 4.363462633887926,
                        "val_acc": 0.553544061302682,
                        "val_ce_original": 1.2131043536795512
                      },
                      "21-30": {
                        "gradient_l2": 21.751950682534112,
                        "train_acc": 0.7555555555555555,
                        "train_loss": 3.7738296359777457,
                        "val_acc": 0.6590038314176244,
                        "val_ce_original": 1.0134850045045216
                      },
                      "81-90": {
                        "gradient_l2": 30.13293977313571,
                        "train_acc": 0.9070531400966184,
                        "train_loss": 2.355043782956071,
                        "val_acc": 0.7541187739463602,
                        "val_ce_original": 0.6940883872409661
                      },
                      "91-100": {
                        "gradient_l2": 30.796410804324676,
                        "train_acc": 0.9145652173913044,
                        "train_loss": 2.2568445505367385,
                        "val_acc": 0.7597701149425288,
                        "val_ce_original": 0.6748765796422959
                      }
                    }
                  },
                  "PostPair": {
                    "selected": {
                      "gradient_l2": 35.31293551127116,
                      "train_acc": 0.9190821256038648,
                      "train_loss": 1.9625537577602599,
                      "val_acc": 0.8639846743295019,
                      "val_ce_original": 0.5144804699553384
                    },
                    "selected_epoch_median": 94.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.954518752627902,
                        "train_acc": 0.5160386473429952,
                        "train_loss": 4.938454143206278,
                        "val_acc": 0.3843869731800767,
                        "val_ce_original": 1.3621478120485941
                      },
                      "11-20": {
                        "gradient_l2": 23.709702973895602,
                        "train_acc": 0.721159420289855,
                        "train_loss": 3.914238604572084,
                        "val_acc": 0.6677203065134099,
                        "val_ce_original": 1.0987931559483208
                      },
                      "21-30": {
                        "gradient_l2": 27.353837092717484,
                        "train_acc": 0.7930193236714975,
                        "train_loss": 3.287096899747849,
                        "val_acc": 0.7550766283524903,
                        "val_ce_original": 0.8212372437119484
                      },
                      "81-90": {
                        "gradient_l2": 36.671150520112775,
                        "train_acc": 0.9159420289855073,
                        "train_loss": 1.9875812989970048,
                        "val_acc": 0.821360153256705,
                        "val_ce_original": 0.5351527918544081
                      },
                      "91-100": {
                        "gradient_l2": 36.66908496220906,
                        "train_acc": 0.9244444444444445,
                        "train_loss": 1.8935401680568853,
                        "val_acc": 0.8241379310344827,
                        "val_ce_original": 0.5166124670455853
                      }
                    }
                  },
                  "WholePair": {
                    "selected": {
                      "gradient_l2": 28.972842322455513,
                      "train_acc": 0.8451690821256039,
                      "train_loss": 2.6927147987816067,
                      "val_acc": 0.7816091954022988,
                      "val_ce_original": 0.7167117148637772
                    },
                    "selected_epoch_median": 96.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.872865801387363,
                        "train_acc": 0.4297342995169082,
                        "train_loss": 5.25457236038314,
                        "val_acc": 0.3203065134099617,
                        "val_ce_original": 1.3751997126473323
                      },
                      "11-20": {
                        "gradient_l2": 13.259306825531853,
                        "train_acc": 0.6115458937198067,
                        "train_loss": 4.572660603457027,
                        "val_acc": 0.5334291187739463,
                        "val_ce_original": 1.2356932885117002
                      },
                      "21-30": {
                        "gradient_l2": 17.55996782514784,
                        "train_acc": 0.7028502415458937,
                        "train_loss": 4.0327329920397865,
                        "val_acc": 0.6468390804597701,
                        "val_ce_original": 1.0450373315148882
                      },
                      "81-90": {
                        "gradient_l2": 29.84521709018283,
                        "train_acc": 0.846376811594203,
                        "train_loss": 2.71414819293552,
                        "val_acc": 0.7239463601532568,
                        "val_ce_original": 0.7444881344834964
                      },
                      "91-100": {
                        "gradient_l2": 30.07976065741645,
                        "train_acc": 0.8557004830917874,
                        "train_loss": 2.6246613936291805,
                        "val_acc": 0.7308429118773946,
                        "val_ce_original": 0.7229210118452707
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Dense": {
                  "accuracy_pp": 76.65895061728395,
                  "kappa": 0.6887860082304527,
                  "macro_f1": 0.7658578385947457,
                  "nll": 0.6403228036765158,
                  "parameters": 7748,
                  "recall": [
                    0.7716049382716048,
                    0.7708333333333335,
                    0.7484567901234569,
                    0.7754629629629631
                  ]
                },
                "Fixed": {
                  "accuracy_pp": 69.46373456790124,
                  "kappa": 0.592849794238683,
                  "macro_f1": 0.6933963782838037,
                  "nll": 0.7856632192384648,
                  "parameters": 7748,
                  "recall": [
                    0.7345679012345678,
                    0.6944444444444445,
                    0.6612654320987654,
                    0.6882716049382716
                  ]
                },
                "PostPair": {
                  "accuracy_pp": 74.20910493827162,
                  "kappa": 0.6561213991769548,
                  "macro_f1": 0.7407671454434495,
                  "nll": 0.671815879405215,
                  "parameters": 7748,
                  "recall": [
                    0.7515432098765431,
                    0.7515432098765432,
                    0.736111111111111,
                    0.7291666666666665
                  ]
                },
                "WholePair": {
                  "accuracy_pp": 67.26466049382717,
                  "kappa": 0.5635288065843622,
                  "macro_f1": 0.6706123381716934,
                  "nll": 0.8376602283308112,
                  "parameters": 7748,
                  "recall": [
                    0.691358024691358,
                    0.6473765432098765,
                    0.6481481481481481,
                    0.7037037037037037
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Dense": 82.46527777777777,
                    "Fixed": 78.76157407407408,
                    "PostPair": 83.13657407407408,
                    "WholePair": 73.0787037037037
                  },
                  "by_person_pp": {
                    "Dense": [
                      77.8125,
                      76.25,
                      80.0,
                      90.3125,
                      97.1875,
                      81.875,
                      91.5625,
                      85.3125,
                      61.875
                    ],
                    "Fixed": [
                      66.56249999999999,
                      67.91666666666667,
                      75.3125,
                      90.3125,
                      97.5,
                      79.375,
                      91.5625,
                      81.5625,
                      58.75
                    ],
                    "PostPair": [
                      78.125,
                      74.16666666666667,
                      81.5625,
                      90.625,
                      99.06250000000001,
                      79.6875,
                      90.9375,
                      85.625,
                      68.4375
                    ],
                    "WholePair": [
                      63.74999999999999,
                      57.08333333333333,
                      76.5625,
                      83.75,
                      98.75,
                      69.6875,
                      85.625,
                      65.0,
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
                    "Dense": 80.0,
                    "Fixed": 76.07638888888889,
                    "PostPair": 79.79166666666667,
                    "WholePair": 70.55555555555556
                  },
                  "by_person_pp": {
                    "Dense": [
                      66.5625,
                      67.1875,
                      88.12500000000001,
                      82.8125,
                      94.6875,
                      80.0,
                      86.25,
                      91.56249999999999,
                      62.81250000000001
                    ],
                    "Fixed": [
                      59.06249999999999,
                      64.6875,
                      85.31249999999999,
                      78.4375,
                      94.0625,
                      76.25,
                      85.9375,
                      86.25,
                      54.6875
                    ],
                    "PostPair": [
                      69.0625,
                      67.8125,
                      85.625,
                      81.25,
                      97.1875,
                      77.8125,
                      86.87499999999999,
                      90.9375,
                      61.5625
                    ],
                    "WholePair": [
                      58.4375,
                      57.49999999999999,
                      85.625,
                      71.25,
                      95.93750000000001,
                      69.375,
                      78.75000000000001,
                      71.875,
                      46.25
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
                  10.78125,
                  4.464285714285714,
                  3.28125,
                  1.5625,
                  2.34375,
                  0.9375,
                  0.15625,
                  4.375,
                  8.28125
                ],
                "by_seed_pp": [
                  4.246031746031746,
                  3.794642857142857
                ],
                "fixed_trial_seed": 577,
                "harmed": 0,
                "left": "PostPair",
                "lost_trial_seed": 349,
                "mean_pp": 4.020337301587301,
                "person_seed_pp": [
                  [
                    12.8125,
                    8.75
                  ],
                  [
                    5.714285714285714,
                    3.2142857142857144
                  ],
                  [
                    3.75,
                    2.8125
                  ],
                  [
                    0.3125,
                    2.8125
                  ],
                  [
                    1.5625,
                    3.125
                  ],
                  [
                    0.625,
                    1.25
                  ],
                  [
                    0.9375,
                    -0.625
                  ],
                  [
                    5.3125,
                    3.4375
                  ],
                  [
                    7.1875,
                    9.375
                  ]
                ],
                "right": "Fixed",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "Dense": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.40625,
                      -0.5357142857142857,
                      -0.46875,
                      -0.625,
                      2.1875,
                      -2.1875,
                      0.0,
                      -0.15625,
                      2.65625
                    ],
                    "by_seed_pp": [
                      0.7440476190476191,
                      -0.23809523809523803
                    ],
                    "fixed_trial_seed": 265,
                    "harmed": 0,
                    "left": "PostPair",
                    "lost_trial_seed": 250,
                    "mean_pp": 0.25297619047619047,
                    "person_seed_pp": [
                      [
                        5.625,
                        -2.8125
                      ],
                      [
                        1.0714285714285714,
                        -2.142857142857143
                      ],
                      [
                        -1.25,
                        0.3125
                      ],
                      [
                        -1.875,
                        0.625
                      ],
                      [
                        1.25,
                        3.125
                      ],
                      [
                        -2.5,
                        -1.875
                      ],
                      [
                        -0.625,
                        0.625
                      ],
                      [
                        -0.625,
                        0.3125
                      ],
                      [
                        5.625,
                        -0.3125
                      ]
                    ],
                    "right": "Dense",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      9.375,
                      5.0,
                      3.75,
                      2.1875,
                      0.15625,
                      3.125,
                      0.15625,
                      4.53125,
                      5.625
                    ],
                    "by_seed_pp": [
                      3.501984126984127,
                      4.032738095238096
                    ],
                    "fixed_trial_seed": 592,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 379,
                    "mean_pp": 3.767361111111111,
                    "person_seed_pp": [
                      [
                        7.1875,
                        11.5625
                      ],
                      [
                        4.642857142857143,
                        5.357142857142857
                      ],
                      [
                        5.0,
                        2.5
                      ],
                      [
                        2.1875,
                        2.1875
                      ],
                      [
                        0.3125,
                        0.0
                      ],
                      [
                        3.125,
                        3.125
                      ],
                      [
                        1.5625,
                        -1.25
                      ],
                      [
                        5.9375,
                        3.125
                      ],
                      [
                        1.5625,
                        9.6875
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  }
                },
                "WholePair": {
                  "candidate_control": {
                    "by_person_pp": [
                      12.5,
                      13.214285714285715,
                      2.5,
                      8.4375,
                      0.78125,
                      9.21875,
                      6.71875,
                      19.84375,
                      13.125
                    ],
                    "by_seed_pp": [
                      10.446428571428571,
                      8.740079365079364
                    ],
                    "fixed_trial_seed": 961,
                    "harmed": 0,
                    "left": "PostPair",
                    "lost_trial_seed": 419,
                    "mean_pp": 9.593253968253968,
                    "person_seed_pp": [
                      [
                        13.75,
                        11.25
                      ],
                      [
                        14.642857142857142,
                        11.785714285714286
                      ],
                      [
                        1.5625,
                        3.4375
                      ],
                      [
                        7.8125,
                        9.0625
                      ],
                      [
                        0.3125,
                        1.25
                      ],
                      [
                        12.1875,
                        6.25
                      ],
                      [
                        8.75,
                        4.6875
                      ],
                      [
                        22.1875,
                        17.5
                      ],
                      [
                        12.8125,
                        13.4375
                      ]
                    ],
                    "right": "WholePair",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.71875,
                      -8.75,
                      0.78125,
                      -6.875,
                      1.5625,
                      -8.28125,
                      -6.5625,
                      -15.46875,
                      -4.84375
                    ],
                    "by_seed_pp": [
                      -6.200396825396826,
                      -4.945436507936508
                    ],
                    "fixed_trial_seed": 389,
                    "harmed": 5,
                    "left": "WholePair",
                    "lost_trial_seed": 703,
                    "mean_pp": -5.572916666666667,
                    "person_seed_pp": [
                      [
                        -0.9375,
                        -2.5
                      ],
                      [
                        -8.928571428571429,
                        -8.571428571428571
                      ],
                      [
                        2.1875,
                        -0.625
                      ],
                      [
                        -7.5,
                        -6.25
                      ],
                      [
                        1.25,
                        1.875
                      ],
                      [
                        -11.5625,
                        -5.0
                      ],
                      [
                        -7.8125,
                        -5.3125
                      ],
                      [
                        -16.875,
                        -14.0625
                      ],
                      [
                        -5.625,
                        -4.0625
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": false,
                    "severe": 1,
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
                  "Dense": {
                    "selected": {
                      "gradient_l2": 11.809159994125366,
                      "train_acc": 0.8597545394420395,
                      "train_loss": 1.6626176367203396,
                      "val_acc": 0.8014941077441078,
                      "val_ce_original": 0.5067713202701675
                    },
                    "selected_epoch_median": 70.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.29755379623837,
                        "train_acc": 0.729373572029822,
                        "train_loss": 2.348970514248919,
                        "val_acc": 0.6040863997113998,
                        "val_ce_original": 0.6803939110702938
                      },
                      "11-20": {
                        "gradient_l2": 13.198406412866381,
                        "train_acc": 0.810455672799423,
                        "train_loss": 1.9831053407545447,
                        "val_acc": 0.7334860509860509,
                        "val_ce_original": 0.5667436973088318
                      },
                      "21-30": {
                        "gradient_l2": 12.78425788084666,
                        "train_acc": 0.8349045514670516,
                        "train_loss": 1.8506682478940044,
                        "val_acc": 0.7497715247715248,
                        "val_ce_original": 0.5265721146017314
                      },
                      "81-90": {
                        "gradient_l2": 10.820525288581848,
                        "train_acc": 0.8852540283790283,
                        "train_loss": 1.5650262993463762,
                        "val_acc": 0.7573184223184223,
                        "val_ce_original": 0.5278903043932385
                      },
                      "91-100": {
                        "gradient_l2": 11.069440571467082,
                        "train_acc": 0.8898250360750359,
                        "train_loss": 1.5344880925836388,
                        "val_acc": 0.7580110630110629,
                        "val_ce_original": 0.5272318988210625
                      }
                    }
                  },
                  "Fixed": {
                    "selected": {
                      "gradient_l2": 8.4847621122996,
                      "train_acc": 0.8140910594035593,
                      "train_loss": 2.0607443809509274,
                      "val_acc": 0.73628848003848,
                      "val_ce_original": 0.5716461630331146
                    },
                    "selected_epoch_median": 65.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.882075060738458,
                        "train_acc": 0.6460405393217893,
                        "train_loss": 2.622179409971944,
                        "val_acc": 0.5445289201539202,
                        "val_ce_original": 0.6895690311988194
                      },
                      "11-20": {
                        "gradient_l2": 9.775531699922348,
                        "train_acc": 0.7478710467772969,
                        "train_loss": 2.345795377537056,
                        "val_acc": 0.6431204906204907,
                        "val_ce_original": 0.6411445077094766
                      },
                      "21-30": {
                        "gradient_l2": 9.554959609773425,
                        "train_acc": 0.7763945256132757,
                        "train_loss": 2.2210859292304073,
                        "val_acc": 0.6655297017797017,
                        "val_ce_original": 0.6084501174588999
                      },
                      "81-90": {
                        "gradient_l2": 9.085677981376648,
                        "train_acc": 0.819313897907648,
                        "train_loss": 1.9896660655957679,
                        "val_acc": 0.6968178811928811,
                        "val_ce_original": 0.5752446501619285
                      },
                      "91-100": {
                        "gradient_l2": 8.599861431121825,
                        "train_acc": 0.8244784151034152,
                        "train_loss": 1.967840886380937,
                        "val_acc": 0.697960557960558,
                        "val_ce_original": 0.5776171656946341
                      }
                    }
                  },
                  "PostPair": {
                    "selected": {
                      "gradient_l2": 11.161697917514378,
                      "train_acc": 0.8417418229918229,
                      "train_loss": 1.7515477913397328,
                      "val_acc": 0.7937229437229437,
                      "val_ce_original": 0.5173773827652136
                    },
                    "selected_epoch_median": 73.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.356604123115538,
                        "train_acc": 0.7184574164261663,
                        "train_loss": 2.392295169984853,
                        "val_acc": 0.5921747234247234,
                        "val_ce_original": 0.6811203037699064
                      },
                      "11-20": {
                        "gradient_l2": 11.482577827241684,
                        "train_acc": 0.7930337602212602,
                        "train_loss": 2.064543756941954,
                        "val_acc": 0.7252726671476672,
                        "val_ce_original": 0.5716568532917234
                      },
                      "21-30": {
                        "gradient_l2": 11.071596397293938,
                        "train_acc": 0.8148667478354978,
                        "train_loss": 1.946343949845544,
                        "val_acc": 0.741906265031265,
                        "val_ce_original": 0.5316425409995849
                      },
                      "81-90": {
                        "gradient_l2": 9.836822083261277,
                        "train_acc": 0.8535284391534391,
                        "train_loss": 1.7150386203108008,
                        "val_acc": 0.7554891173641173,
                        "val_ce_original": 0.5267528182930418
                      },
                      "91-100": {
                        "gradient_l2": 9.600863146781924,
                        "train_acc": 0.8553306878306879,
                        "train_loss": 1.697681945120847,
                        "val_acc": 0.7577678571428572,
                        "val_ce_original": 0.5276982553303242
                      }
                    }
                  },
                  "WholePair": {
                    "selected": {
                      "gradient_l2": 7.973658508724636,
                      "train_acc": 0.7253449675324677,
                      "train_loss": 2.3298251227096274,
                      "val_acc": 0.6874729437229437,
                      "val_ce_original": 0.6297315806150436
                    },
                    "selected_epoch_median": 45.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 7.386072742938994,
                        "train_acc": 0.6174584385521886,
                        "train_loss": 2.6751541722703864,
                        "val_acc": 0.5255528499278499,
                        "val_ce_original": 0.6909324596325557
                      },
                      "11-20": {
                        "gradient_l2": 7.311394206682841,
                        "train_acc": 0.6958170995670997,
                        "train_loss": 2.4844273934540926,
                        "val_acc": 0.6076205507455507,
                        "val_ce_original": 0.6633591658539242
                      },
                      "21-30": {
                        "gradient_l2": 7.615210409959157,
                        "train_acc": 0.7184199134199134,
                        "train_loss": 2.4051921455506924,
                        "val_acc": 0.6293515512265512,
                        "val_ce_original": 0.6436319871909089
                      },
                      "81-90": {
                        "gradient_l2": 7.058254351880816,
                        "train_acc": 0.7490754268879268,
                        "train_loss": 2.2725204705088227,
                        "val_acc": 0.6476103294853295,
                        "val_ce_original": 0.6309370229641597
                      },
                      "91-100": {
                        "gradient_l2": 6.778727009561327,
                        "train_acc": 0.7522550655363155,
                        "train_loss": 2.2646844648652604,
                        "val_acc": 0.648054353054353,
                        "val_ce_original": 0.6316322567562263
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
                "Dense": {
                  "accuracy_pp": 81.16071428571428,
                  "kappa": 0.6232142857142857,
                  "macro_f1": 0.8078768368210766,
                  "nll": 0.40779006053128874,
                  "parameters": 5506,
                  "recall": [
                    0.8006944444444444,
                    0.8225198412698413
                  ]
                },
                "Fixed": {
                  "accuracy_pp": 77.39335317460318,
                  "kappa": 0.5478670634920635,
                  "macro_f1": 0.772017733274321,
                  "nll": 0.4743064862743434,
                  "parameters": 5506,
                  "recall": [
                    0.7700892857142857,
                    0.777777777777778
                  ]
                },
                "PostPair": {
                  "accuracy_pp": 81.41369047619047,
                  "kappa": 0.6282738095238095,
                  "macro_f1": 0.812561117103122,
                  "nll": 0.41672743278350777,
                  "parameters": 5506,
                  "recall": [
                    0.8091269841269841,
                    0.8191468253968255
                  ]
                },
                "WholePair": {
                  "accuracy_pp": 71.8204365079365,
                  "kappa": 0.43640873015873016,
                  "macro_f1": 0.717813993055571,
                  "nll": 0.5523582613216913,
                  "parameters": 5506,
                  "recall": [
                    0.7290178571428573,
                    0.7073908730158729
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": 4.382853835978835,
          "fit_count": 144,
          "fit_seal_sha256": "f7ba6b63b1097ed13eb78573d812d65c7c50942890d607017909f63997a3f927",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "9b6be7a1c8ce688941d36ab702e6d9629b2aa52a8478b6ba5adb1f8d93f71545",
            "artifact_manifest_sha256": "5a9bf4a5c77f519c3ed66aaf9e3d63e6bc0ed64e7c2955036868d812621ea0b1",
            "contract_sha256": "871028c95640d12972c620093976cc30f5f949fc9d9c5d3363bdf84d3bfc9cd9",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coevent_lab10-tx",
            "transfer_bytes": 69595103,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coevent-v1",
          "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "PostPair",
              "outer": 0,
              "primary_acc_ties": 20,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 99,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-PostPair-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Dense",
              "outer": 2,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 55,
              "seed": 0,
              "source_only_shadow_epoch": 95,
              "task_id": "fit-Dense-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "PostPair",
              "outer": 3,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 76,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-PostPair-BNCI2014004-seed0-outer3"
            },
            {
              "arm": "WholePair",
              "outer": 0,
              "primary_acc_ties": 13,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 81,
              "seed": 1,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-WholePair-BNCI2014004-seed1-outer0"
            },
            {
              "arm": "Fixed",
              "outer": 1,
              "primary_acc_ties": 18,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 63,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Fixed-BNCI2014004-seed1-outer1"
            },
            {
              "arm": "Dense",
              "outer": 5,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 67,
              "seed": 1,
              "source_only_shadow_epoch": 84,
              "task_id": "fit-Dense-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "WholePair",
              "outer": 6,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 85,
              "seed": 1,
              "source_only_shadow_epoch": 68,
              "task_id": "fit-WholePair-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "WholePair",
              "outer": 8,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 41,
              "seed": 1,
              "source_only_shadow_epoch": 38,
              "task_id": "fit-WholePair-BNCI2014004-seed1-outer8"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_coevent_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-coevent-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-coevent-v1",
      "closing_run": {
        "analysis_receipt_sha256": "9b6be7a1c8ce688941d36ab702e6d9629b2aa52a8478b6ba5adb1f8d93f71545",
        "artifact_manifest_sha256": "5a9bf4a5c77f519c3ed66aaf9e3d63e6bc0ed64e7c2955036868d812621ea0b1",
        "contract_sha256": "871028c95640d12972c620093976cc30f5f949fc9d9c5d3363bdf84d3bfc9cd9",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_coevent_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_coevent_lab10-tx",
        "transfer_bytes": 69595103,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Authorized serial CO work only. Same two exposed datasets. Falsify retained-context multiview utility against ordinary cropping and raw-only controls after R145. Original 24 h wall expires 2026-12-30T20:12+08. This question closes by 16:08+08 including prior prep and waiting. No review or escalation."
    },
    {
      "campaign_id": "mvcnet-cocrop-v5-20261230",
      "closed_at": "2026-12-29T21:47:11.379769+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "61f00cee9f4f05d15d6508be9b428b9f4b27a4d1e1bb3b1009bda497c92361bb",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Crop": 75.05787037037038,
                    "Dense": 75.5979938271605,
                    "RawCrop": 69.94598765432099,
                    "RawFull": 69.54089506172839
                  },
                  "by_person_pp": {
                    "Crop": [
                      81.77083333333333,
                      57.46527777777777,
                      92.01388888888889,
                      67.1875,
                      74.82638888888889,
                      63.888888888888886,
                      76.5625,
                      80.03472222222221,
                      81.77083333333333
                    ],
                    "Dense": [
                      81.59722222222221,
                      58.85416666666667,
                      92.1875,
                      69.96527777777779,
                      74.30555555555556,
                      65.97222222222221,
                      75.69444444444444,
                      80.90277777777777,
                      80.90277777777779
                    ],
                    "RawCrop": [
                      75.17361111111111,
                      55.38194444444444,
                      86.11111111111111,
                      64.58333333333333,
                      72.22222222222221,
                      58.68055555555556,
                      70.83333333333333,
                      70.83333333333333,
                      75.69444444444444
                    ],
                    "RawFull": [
                      77.43055555555556,
                      53.298611111111114,
                      85.59027777777777,
                      64.0625,
                      70.48611111111111,
                      59.89583333333333,
                      70.65972222222221,
                      71.70138888888889,
                      72.74305555555556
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
                  -0.17361111111111116,
                  1.3888888888888886,
                  0.17361111111111116,
                  2.7777777777777777,
                  -0.5208333333333333,
                  2.0833333333333335,
                  -0.8680555555555556,
                  0.8680555555555556,
                  -0.8680555555555556
                ],
                "by_seed_pp": [
                  0.34722222222222215,
                  0.7330246913580246
                ],
                "fixed_trial_seed": 243,
                "harmed": 0,
                "left": "Dense",
                "lost_trial_seed": 215,
                "mean_pp": 0.5401234567901234,
                "person_seed_pp": [
                  [
                    -1.0416666666666667,
                    0.6944444444444444
                  ],
                  [
                    -2.0833333333333335,
                    4.861111111111111
                  ],
                  [
                    1.7361111111111112,
                    -1.3888888888888888
                  ],
                  [
                    4.861111111111111,
                    0.6944444444444444
                  ],
                  [
                    -0.3472222222222222,
                    -0.6944444444444444
                  ],
                  [
                    0.6944444444444444,
                    3.4722222222222223
                  ],
                  [
                    -1.3888888888888888,
                    -0.3472222222222222
                  ],
                  [
                    2.0833333333333335,
                    -0.3472222222222222
                  ],
                  [
                    -1.3888888888888888,
                    -0.3472222222222222
                  ]
                ],
                "right": "Crop",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "RawCrop": {
                  "candidate_control": {
                    "by_person_pp": [
                      6.423611111111111,
                      3.4722222222222223,
                      6.076388888888889,
                      5.381944444444445,
                      2.0833333333333335,
                      7.291666666666666,
                      4.861111111111111,
                      10.069444444444443,
                      5.208333333333333
                    ],
                    "by_seed_pp": [
                      5.285493827160494,
                      6.018518518518518
                    ],
                    "fixed_trial_seed": 551,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 258,
                    "mean_pp": 5.6520061728395055,
                    "person_seed_pp": [
                      [
                        6.25,
                        6.597222222222222
                      ],
                      [
                        2.4305555555555554,
                        4.513888888888889
                      ],
                      [
                        6.944444444444445,
                        5.208333333333333
                      ],
                      [
                        5.555555555555555,
                        5.208333333333333
                      ],
                      [
                        2.0833333333333335,
                        2.0833333333333335
                      ],
                      [
                        5.208333333333333,
                        9.375
                      ],
                      [
                        4.513888888888889,
                        5.208333333333333
                      ],
                      [
                        9.722222222222221,
                        10.416666666666666
                      ],
                      [
                        4.861111111111111,
                        5.555555555555555
                      ]
                    ],
                    "right": "RawCrop",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -6.597222222222222,
                      -2.0833333333333335,
                      -5.902777777777778,
                      -2.604166666666667,
                      -2.6041666666666665,
                      -5.208333333333334,
                      -5.729166666666666,
                      -9.20138888888889,
                      -6.076388888888889
                    ],
                    "by_seed_pp": [
                      -4.938271604938271,
                      -5.2854938271604945
                    ],
                    "fixed_trial_seed": 243,
                    "harmed": 6,
                    "left": "RawCrop",
                    "lost_trial_seed": 508,
                    "mean_pp": -5.111882716049383,
                    "person_seed_pp": [
                      [
                        -7.291666666666667,
                        -5.902777777777778
                      ],
                      [
                        -4.513888888888889,
                        0.3472222222222222
                      ],
                      [
                        -5.208333333333333,
                        -6.597222222222222
                      ],
                      [
                        -0.6944444444444444,
                        -4.513888888888889
                      ],
                      [
                        -2.4305555555555554,
                        -2.7777777777777777
                      ],
                      [
                        -4.513888888888889,
                        -5.902777777777778
                      ],
                      [
                        -5.902777777777778,
                        -5.555555555555555
                      ],
                      [
                        -7.638888888888889,
                        -10.76388888888889
                      ],
                      [
                        -6.25,
                        -5.902777777777778
                      ]
                    ],
                    "right": "Crop",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 0
                  }
                },
                "RawFull": {
                  "candidate_control": {
                    "by_person_pp": [
                      4.166666666666666,
                      5.555555555555555,
                      6.597222222222222,
                      5.902777777777778,
                      3.8194444444444446,
                      6.076388888888888,
                      5.034722222222222,
                      9.20138888888889,
                      8.159722222222221
                    ],
                    "by_seed_pp": [
                      5.131172839506172,
                      6.9830246913580245
                    ],
                    "fixed_trial_seed": 536,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 222,
                    "mean_pp": 6.057098765432098,
                    "person_seed_pp": [
                      [
                        3.125,
                        5.208333333333333
                      ],
                      [
                        2.7777777777777777,
                        8.333333333333334
                      ],
                      [
                        6.944444444444445,
                        6.25
                      ],
                      [
                        6.25,
                        5.555555555555555
                      ],
                      [
                        4.513888888888889,
                        3.125
                      ],
                      [
                        2.4305555555555554,
                        9.722222222222221
                      ],
                      [
                        4.166666666666667,
                        5.902777777777778
                      ],
                      [
                        6.25,
                        12.152777777777779
                      ],
                      [
                        9.722222222222221,
                        6.597222222222222
                      ]
                    ],
                    "right": "RawFull",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -4.340277777777779,
                      -4.166666666666666,
                      -6.423611111111111,
                      -3.125,
                      -4.340277777777778,
                      -3.9930555555555554,
                      -5.902777777777778,
                      -8.333333333333334,
                      -9.027777777777779
                    ],
                    "by_seed_pp": [
                      -4.783950617283951,
                      -6.25
                    ],
                    "fixed_trial_seed": 232,
                    "harmed": 4,
                    "left": "RawFull",
                    "lost_trial_seed": 518,
                    "mean_pp": -5.5169753086419755,
                    "person_seed_pp": [
                      [
                        -4.166666666666667,
                        -4.513888888888889
                      ],
                      [
                        -4.861111111111111,
                        -3.4722222222222223
                      ],
                      [
                        -5.208333333333333,
                        -7.638888888888889
                      ],
                      [
                        -1.3888888888888888,
                        -4.861111111111111
                      ],
                      [
                        -4.861111111111111,
                        -3.8194444444444446
                      ],
                      [
                        -1.7361111111111112,
                        -6.25
                      ],
                      [
                        -5.555555555555555,
                        -6.25
                      ],
                      [
                        -4.166666666666667,
                        -12.5
                      ],
                      [
                        -11.11111111111111,
                        -6.944444444444445
                      ]
                    ],
                    "right": "Crop",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 0
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Crop": {
                    "selected": {
                      "gradient_l2": 30.63224771287706,
                      "train_acc": 0.9514492753623188,
                      "train_loss": 1.7456458244058821,
                      "val_acc": 0.8448275862068966,
                      "val_ce_original": 0.5212157683240043
                    },
                    "selected_epoch_median": 94.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.262491512298585,
                        "train_acc": 0.548792270531401,
                        "train_loss": 4.82320340540674,
                        "val_acc": 0.3888888888888889,
                        "val_ce_original": 1.3568926672140755
                      },
                      "11-20": {
                        "gradient_l2": 24.09241548644172,
                        "train_acc": 0.7715942028985507,
                        "train_loss": 3.7142675886551535,
                        "val_acc": 0.6533524904214559,
                        "val_ce_original": 1.071798315975401
                      },
                      "21-30": {
                        "gradient_l2": 28.19911369747586,
                        "train_acc": 0.8513526570048309,
                        "train_loss": 3.0249843655361066,
                        "val_acc": 0.735632183908046,
                        "val_ce_original": 0.7986294100681941
                      },
                      "81-90": {
                        "gradient_l2": 34.13633029725816,
                        "train_acc": 0.953695652173913,
                        "train_loss": 1.7567827312482729,
                        "val_acc": 0.8000000000000002,
                        "val_ce_original": 0.5418795678350662
                      },
                      "91-100": {
                        "gradient_l2": 33.424951182471375,
                        "train_acc": 0.9577294685990336,
                        "train_loss": 1.6712373471922346,
                        "val_acc": 0.8047892720306513,
                        "val_ce_original": 0.5285079691972998
                      }
                    }
                  },
                  "Dense": {
                    "selected": {
                      "gradient_l2": 35.09677415423923,
                      "train_acc": 0.9509661835748793,
                      "train_loss": 1.757339372403092,
                      "val_acc": 0.8457854406130267,
                      "val_ce_original": 0.5279922121100955
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.680942699644302,
                        "train_acc": 0.528792270531401,
                        "train_loss": 4.85956820746263,
                        "val_acc": 0.3861111111111111,
                        "val_ce_original": 1.3603409661187067
                      },
                      "11-20": {
                        "gradient_l2": 22.93847158220079,
                        "train_acc": 0.7585507246376813,
                        "train_loss": 3.775291174319056,
                        "val_acc": 0.6522030651340995,
                        "val_ce_original": 1.0930758082204397
                      },
                      "21-30": {
                        "gradient_l2": 27.835685555140177,
                        "train_acc": 0.8403623188405798,
                        "train_loss": 3.083351754811075,
                        "val_acc": 0.7479885057471264,
                        "val_ce_original": 0.8183234002855088
                      },
                      "81-90": {
                        "gradient_l2": 32.77474126815795,
                        "train_acc": 0.9498309178743961,
                        "train_loss": 1.7801311299204825,
                        "val_acc": 0.8045977011494253,
                        "val_ce_original": 0.5488197817570633
                      },
                      "91-100": {
                        "gradient_l2": 32.95989332728916,
                        "train_acc": 0.9525603864734299,
                        "train_loss": 1.6957276444468234,
                        "val_acc": 0.8076628352490421,
                        "val_ce_original": 0.5344718246824212
                      }
                    }
                  },
                  "RawCrop": {
                    "selected": {
                      "gradient_l2": 35.97631284925673,
                      "train_acc": 0.961352657004831,
                      "train_loss": 0.6643427778035402,
                      "val_acc": 0.8266283524904215,
                      "val_ce_original": 0.5839518076843686
                    },
                    "selected_epoch_median": 87.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.326775630315144,
                        "train_acc": 0.5741787439613526,
                        "train_loss": 4.327715387278133,
                        "val_acc": 0.4075670498084291,
                        "val_ce_original": 1.344972618420919
                      },
                      "11-20": {
                        "gradient_l2": 33.725040658315024,
                        "train_acc": 0.7842270531400967,
                        "train_loss": 2.8467453002929686,
                        "val_acc": 0.635344827586207,
                        "val_ce_original": 1.0223075022300083
                      },
                      "21-30": {
                        "gradient_l2": 39.614692295922175,
                        "train_acc": 0.862367149758454,
                        "train_loss": 1.994139305088255,
                        "val_acc": 0.7202107279693486,
                        "val_ce_original": 0.7624183499150806
                      },
                      "81-90": {
                        "gradient_l2": 35.704997809727985,
                        "train_acc": 0.9657004830917875,
                        "train_loss": 0.6080980857213337,
                        "val_acc": 0.7758620689655172,
                        "val_ce_original": 0.6254459649324418
                      },
                      "91-100": {
                        "gradient_l2": 33.53244762950473,
                        "train_acc": 0.9707971014492754,
                        "train_loss": 0.5386488202545379,
                        "val_acc": 0.7773946360153255,
                        "val_ce_original": 0.625617061720954
                      }
                    }
                  },
                  "RawFull": {
                    "selected": {
                      "gradient_l2": 37.10197819603814,
                      "train_acc": 0.9543478260869566,
                      "train_loss": 0.7776342272344563,
                      "val_acc": 0.8275862068965517,
                      "val_ce_original": 0.5656444877386093
                    },
                    "selected_epoch_median": 82.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 21.71410697301229,
                        "train_acc": 0.5692512077294686,
                        "train_loss": 4.368435357014338,
                        "val_acc": 0.40708812260536403,
                        "val_ce_original": 1.3448742647965748
                      },
                      "11-20": {
                        "gradient_l2": 33.410942734612355,
                        "train_acc": 0.7794927536231885,
                        "train_loss": 2.892800631291337,
                        "val_acc": 0.6355363984674329,
                        "val_ce_original": 1.0227762093146644
                      },
                      "21-30": {
                        "gradient_l2": 38.050226582421196,
                        "train_acc": 0.859951690821256,
                        "train_loss": 2.024409897377094,
                        "val_acc": 0.7275862068965516,
                        "val_ce_original": 0.7612584806150859
                      },
                      "81-90": {
                        "gradient_l2": 35.24796307351854,
                        "train_acc": 0.9660628019323673,
                        "train_loss": 0.6142980773001909,
                        "val_acc": 0.778256704980843,
                        "val_ce_original": 0.621128687593672
                      },
                      "91-100": {
                        "gradient_l2": 32.206396799617345,
                        "train_acc": 0.9710628019323673,
                        "train_loss": 0.5364910174161195,
                        "val_acc": 0.7825670498084292,
                        "val_ce_original": 0.6156966043843164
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
                "Crop": {
                  "accuracy_pp": 75.05787037037038,
                  "kappa": 0.6674382716049383,
                  "macro_f1": 0.7486456656884446,
                  "nll": 0.6539901469554312,
                  "parameters": 7748,
                  "recall": [
                    0.761574074074074,
                    0.7600308641975309,
                    0.7137345679012346,
                    0.7669753086419753
                  ]
                },
                "Dense": {
                  "accuracy_pp": 75.59799382716048,
                  "kappa": 0.6746399176954733,
                  "macro_f1": 0.7544389713124734,
                  "nll": 0.6474384735181545,
                  "parameters": 7748,
                  "recall": [
                    0.7770061728395061,
                    0.7638888888888888,
                    0.6952160493827161,
                    0.7878086419753086
                  ]
                },
                "RawCrop": {
                  "accuracy_pp": 69.94598765432097,
                  "kappa": 0.5992798353909464,
                  "macro_f1": 0.6999095595477153,
                  "nll": 0.8089660590356146,
                  "parameters": 7748,
                  "recall": [
                    0.6774691358024693,
                    0.7152777777777778,
                    0.6782407407407407,
                    0.7268518518518517
                  ]
                },
                "RawFull": {
                  "accuracy_pp": 69.54089506172839,
                  "kappa": 0.5938786008230452,
                  "macro_f1": 0.695631560484333,
                  "nll": 0.8005672001885062,
                  "parameters": 7748,
                  "recall": [
                    0.701388888888889,
                    0.7021604938271607,
                    0.6651234567901233,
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
                    "Crop": 83.24074074074073,
                    "Dense": 82.61574074074075,
                    "RawCrop": 82.10648148148147,
                    "RawFull": 82.11805555555556
                  },
                  "by_person_pp": {
                    "Crop": [
                      74.375,
                      72.91666666666666,
                      78.125,
                      90.0,
                      97.81249999999999,
                      83.75,
                      92.5,
                      87.5,
                      72.1875
                    ],
                    "Dense": [
                      72.5,
                      71.66666666666667,
                      80.0,
                      89.0625,
                      97.1875,
                      81.875,
                      91.875,
                      86.5625,
                      72.8125
                    ],
                    "RawCrop": [
                      73.125,
                      74.58333333333333,
                      77.18750000000001,
                      88.43749999999999,
                      96.25,
                      82.18749999999999,
                      91.875,
                      87.1875,
                      68.12499999999999
                    ],
                    "RawFull": [
                      72.1875,
                      73.75,
                      77.1875,
                      88.125,
                      96.5625,
                      80.0,
                      90.9375,
                      89.68750000000001,
                      70.625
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
                    "Crop": 79.75694444444444,
                    "Dense": 80.13888888888889,
                    "RawCrop": 76.90972222222223,
                    "RawFull": 77.63888888888889
                  },
                  "by_person_pp": {
                    "Crop": [
                      67.8125,
                      68.4375,
                      87.5,
                      80.9375,
                      94.37500000000001,
                      81.5625,
                      87.1875,
                      86.875,
                      63.12500000000001
                    ],
                    "Dense": [
                      66.875,
                      67.8125,
                      85.0,
                      82.18749999999999,
                      93.4375,
                      81.875,
                      87.5,
                      90.0,
                      66.56249999999999
                    ],
                    "RawCrop": [
                      63.12500000000001,
                      65.9375,
                      84.6875,
                      78.125,
                      92.81250000000001,
                      78.125,
                      86.56250000000001,
                      83.125,
                      59.68750000000001
                    ],
                    "RawFull": [
                      63.74999999999999,
                      65.9375,
                      85.9375,
                      79.375,
                      91.875,
                      79.0625,
                      85.3125,
                      83.125,
                      64.375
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
                  -1.40625,
                  -0.8928571428571429,
                  -0.3125,
                  0.15625,
                  -0.78125,
                  -0.78125,
                  -0.15625,
                  1.09375,
                  2.03125
                ],
                "by_seed_pp": [
                  -0.24801587301587308,
                  0.014880952380952352
                ],
                "fixed_trial_seed": 172,
                "harmed": 0,
                "left": "Dense",
                "lost_trial_seed": 178,
                "mean_pp": -0.1165674603174603,
                "person_seed_pp": [
                  [
                    -0.9375,
                    -1.875
                  ],
                  [
                    -0.35714285714285715,
                    -1.4285714285714286
                  ],
                  [
                    -2.8125,
                    2.1875
                  ],
                  [
                    0.0,
                    0.3125
                  ],
                  [
                    -1.875,
                    0.3125
                  ],
                  [
                    0.0,
                    -1.5625
                  ],
                  [
                    -0.3125,
                    0.0
                  ],
                  [
                    3.125,
                    -0.9375
                  ],
                  [
                    0.9375,
                    3.125
                  ]
                ],
                "right": "Crop",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "RawCrop": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.5625,
                      -0.1785714285714286,
                      1.5625,
                      2.34375,
                      0.78125,
                      1.71875,
                      0.46875,
                      3.125,
                      5.78125
                    ],
                    "by_seed_pp": [
                      1.7857142857142856,
                      2.028769841269841
                    ],
                    "fixed_trial_seed": 323,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 213,
                    "mean_pp": 1.9072420634920633,
                    "person_seed_pp": [
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        -1.4285714285714286,
                        1.0714285714285714
                      ],
                      [
                        0.0,
                        3.125
                      ],
                      [
                        3.4375,
                        1.25
                      ],
                      [
                        0.0,
                        1.5625
                      ],
                      [
                        1.5625,
                        1.875
                      ],
                      [
                        1.5625,
                        -0.625
                      ],
                      [
                        4.375,
                        1.875
                      ],
                      [
                        5.0,
                        6.5625
                      ]
                    ],
                    "right": "RawCrop",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.96875,
                      -0.7142857142857143,
                      -1.875,
                      -2.1875,
                      -1.5625,
                      -2.5,
                      -0.625,
                      -2.03125,
                      -3.75
                    ],
                    "by_seed_pp": [
                      -2.033730158730159,
                      -2.013888888888889
                    ],
                    "fixed_trial_seed": 170,
                    "harmed": 0,
                    "left": "RawCrop",
                    "lost_trial_seed": 286,
                    "mean_pp": -2.0238095238095237,
                    "person_seed_pp": [
                      [
                        -2.5,
                        -3.4375
                      ],
                      [
                        1.0714285714285714,
                        -2.5
                      ],
                      [
                        -2.8125,
                        -0.9375
                      ],
                      [
                        -3.4375,
                        -0.9375
                      ],
                      [
                        -1.875,
                        -1.25
                      ],
                      [
                        -1.5625,
                        -3.4375
                      ],
                      [
                        -1.875,
                        0.625
                      ],
                      [
                        -1.25,
                        -2.8125
                      ],
                      [
                        -4.0625,
                        -3.4375
                      ]
                    ],
                    "right": "Crop",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 0
                  }
                },
                "RawFull": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.71875,
                      0.1785714285714286,
                      0.9375,
                      1.875,
                      1.09375,
                      2.34375,
                      1.5625,
                      1.875,
                      2.1875
                    ],
                    "by_seed_pp": [
                      0.5059523809523809,
                      2.554563492063492
                    ],
                    "fixed_trial_seed": 300,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 212,
                    "mean_pp": 1.5302579365079365,
                    "person_seed_pp": [
                      [
                        1.25,
                        2.1875
                      ],
                      [
                        -1.0714285714285714,
                        1.4285714285714286
                      ],
                      [
                        -0.625,
                        2.5
                      ],
                      [
                        0.625,
                        3.125
                      ],
                      [
                        -1.25,
                        3.4375
                      ],
                      [
                        0.9375,
                        3.75
                      ],
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        2.8125,
                        0.9375
                      ],
                      [
                        0.3125,
                        4.0625
                      ]
                    ],
                    "right": "RawFull",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -3.125,
                      -1.0714285714285714,
                      -1.25,
                      -1.71875,
                      -1.875,
                      -3.125,
                      -1.71875,
                      -0.78125,
                      -0.15625
                    ],
                    "by_seed_pp": [
                      -0.753968253968254,
                      -2.5396825396825395
                    ],
                    "fixed_trial_seed": 187,
                    "harmed": 0,
                    "left": "RawFull",
                    "lost_trial_seed": 281,
                    "mean_pp": -1.6468253968253967,
                    "person_seed_pp": [
                      [
                        -2.1875,
                        -4.0625
                      ],
                      [
                        0.7142857142857143,
                        -2.857142857142857
                      ],
                      [
                        -2.1875,
                        -0.3125
                      ],
                      [
                        -0.625,
                        -2.8125
                      ],
                      [
                        -0.625,
                        -3.125
                      ],
                      [
                        -0.9375,
                        -5.3125
                      ],
                      [
                        -1.875,
                        -1.5625
                      ],
                      [
                        0.3125,
                        -1.875
                      ],
                      [
                        0.625,
                        -0.9375
                      ]
                    ],
                    "right": "Crop",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 0
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Crop": {
                    "selected": {
                      "gradient_l2": 12.120115492078993,
                      "train_acc": 0.8684373496873498,
                      "train_loss": 1.6656980722038837,
                      "val_acc": 0.8080387205387205,
                      "val_ce_original": 0.49371199558178586
                    },
                    "selected_epoch_median": 50.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.073095393180848,
                        "train_acc": 0.7431852002164503,
                        "train_loss": 2.3165635157072986,
                        "val_acc": 0.6372237253487252,
                        "val_ce_original": 0.6786315573586359
                      },
                      "11-20": {
                        "gradient_l2": 13.62208633687761,
                        "train_acc": 0.8196805104617604,
                        "train_loss": 1.955911363010053,
                        "val_acc": 0.7503156565656567,
                        "val_ce_original": 0.5513456902570194
                      },
                      "21-30": {
                        "gradient_l2": 13.275773088137308,
                        "train_acc": 0.8400597492784994,
                        "train_loss": 1.8255255923227027,
                        "val_acc": 0.7580254930254929,
                        "val_ce_original": 0.511219240559472
                      },
                      "81-90": {
                        "gradient_l2": 12.057896741231282,
                        "train_acc": 0.8872442430254931,
                        "train_loss": 1.5702126199779685,
                        "val_acc": 0.7673905723905724,
                        "val_ce_original": 0.5120704761809773
                      },
                      "91-100": {
                        "gradient_l2": 11.30112762980991,
                        "train_acc": 0.8927123166185665,
                        "train_loss": 1.5403715415685264,
                        "val_acc": 0.7683306277056277,
                        "val_ce_original": 0.5124567717313766
                      }
                    }
                  },
                  "Dense": {
                    "selected": {
                      "gradient_l2": 11.343635188208687,
                      "train_acc": 0.8701501623376623,
                      "train_loss": 1.6623460245353203,
                      "val_acc": 0.8042207792207793,
                      "val_ce_original": 0.4924111490448316
                    },
                    "selected_epoch_median": 63.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.632877349853516,
                        "train_acc": 0.7335835287397786,
                        "train_loss": 2.3434763981677866,
                        "val_acc": 0.6307650913900914,
                        "val_ce_original": 0.6803311089674633
                      },
                      "11-20": {
                        "gradient_l2": 13.78958151075575,
                        "train_acc": 0.8133122144059645,
                        "train_loss": 1.9851005815576623,
                        "val_acc": 0.7501647426647426,
                        "val_ce_original": 0.5571980869604481
                      },
                      "21-30": {
                        "gradient_l2": 13.48034807311164,
                        "train_acc": 0.8359222432659933,
                        "train_loss": 1.850744128977811,
                        "val_acc": 0.7578700697450698,
                        "val_ce_original": 0.5137635685503482
                      },
                      "81-90": {
                        "gradient_l2": 12.047448428471883,
                        "train_acc": 0.88283655002405,
                        "train_loss": 1.5721523556002863,
                        "val_acc": 0.7692619648869647,
                        "val_ce_original": 0.5111393042736583
                      },
                      "91-100": {
                        "gradient_l2": 11.259486060672335,
                        "train_acc": 0.8878702952140451,
                        "train_loss": 1.5471028515475769,
                        "val_acc": 0.7683832371332371,
                        "val_ce_original": 0.5124606216947237
                      }
                    }
                  },
                  "RawCrop": {
                    "selected": {
                      "gradient_l2": 17.024859031041462,
                      "train_acc": 0.8636025432900432,
                      "train_loss": 1.2637145959116793,
                      "val_acc": 0.791765873015873,
                      "val_ce_original": 0.5454350151121616
                    },
                    "selected_epoch_median": 50.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 18.695100773705377,
                        "train_acc": 0.741739342833093,
                        "train_loss": 2.0819474472160686,
                        "val_acc": 0.6476963083213083,
                        "val_ce_original": 0.6747993484139443
                      },
                      "11-20": {
                        "gradient_l2": 17.50142227013906,
                        "train_acc": 0.8230208333333332,
                        "train_loss": 1.6351658718453512,
                        "val_acc": 0.7373902717652717,
                        "val_ce_original": 0.5541005486415492
                      },
                      "21-30": {
                        "gradient_l2": 16.87204264005025,
                        "train_acc": 0.8480715638528138,
                        "train_loss": 1.4501657929023108,
                        "val_acc": 0.7448731361231362,
                        "val_ce_original": 0.5354350015521051
                      },
                      "81-90": {
                        "gradient_l2": 16.091646989186604,
                        "train_acc": 0.9019716510341511,
                        "train_loss": 1.0086323297851616,
                        "val_acc": 0.7522823472823473,
                        "val_ce_original": 0.5871587391942739
                      },
                      "91-100": {
                        "gradient_l2": 14.441190221574573,
                        "train_acc": 0.9077205838143337,
                        "train_loss": 0.9573706925522399,
                        "val_acc": 0.7540812890812891,
                        "val_ce_original": 0.5942660986549325
                      }
                    }
                  },
                  "RawFull": {
                    "selected": {
                      "gradient_l2": 13.788580285178291,
                      "train_acc": 0.8791411135161136,
                      "train_loss": 1.1863416515014789,
                      "val_acc": 0.8027086339586341,
                      "val_ce_original": 0.5603490521510442
                    },
                    "selected_epoch_median": 69.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 18.11140647464328,
                        "train_acc": 0.7431113967051466,
                        "train_loss": 2.091798346550376,
                        "val_acc": 0.646184163059163,
                        "val_ce_original": 0.6739057905144161
                      },
                      "11-20": {
                        "gradient_l2": 17.50831156571706,
                        "train_acc": 0.824561537999038,
                        "train_loss": 1.6392169314622878,
                        "val_acc": 0.7427735690235691,
                        "val_ce_original": 0.548096512671974
                      },
                      "21-30": {
                        "gradient_l2": 17.44766815768348,
                        "train_acc": 0.8486022426647426,
                        "train_loss": 1.4473593651034213,
                        "val_acc": 0.7496353415103415,
                        "val_ce_original": 0.5284641238550345
                      },
                      "81-90": {
                        "gradient_l2": 15.842287098036874,
                        "train_acc": 0.9047631824194325,
                        "train_loss": 0.9888255610620534,
                        "val_acc": 0.7628811928811928,
                        "val_ce_original": 0.5826778408139944
                      },
                      "91-100": {
                        "gradient_l2": 14.19350418249766,
                        "train_acc": 0.910298596079846,
                        "train_loss": 0.9349642058958609,
                        "val_acc": 0.7615656565656567,
                        "val_ce_original": 0.5878521139009131
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Crop": {
                  "accuracy_pp": 81.46329365079366,
                  "kappa": 0.629265873015873,
                  "macro_f1": 0.814017331971539,
                  "nll": 0.40704857791668425,
                  "parameters": 5506,
                  "recall": [
                    0.8207837301587302,
                    0.8084821428571429
                  ]
                },
                "Dense": {
                  "accuracy_pp": 81.3467261904762,
                  "kappa": 0.6269345238095237,
                  "macro_f1": 0.8126323493297893,
                  "nll": 0.40569832407362527,
                  "parameters": 5506,
                  "recall": [
                    0.8132440476190476,
                    0.8136904761904762
                  ]
                },
                "RawCrop": {
                  "accuracy_pp": 79.43948412698413,
                  "kappa": 0.5887896825396824,
                  "macro_f1": 0.7935694342271699,
                  "nll": 0.4578614393459007,
                  "parameters": 5506,
                  "recall": [
                    0.7901289682539683,
                    0.7986607142857144
                  ]
                },
                "RawFull": {
                  "accuracy_pp": 79.81646825396825,
                  "kappa": 0.5963293650793652,
                  "macro_f1": 0.7974822442147308,
                  "nll": 0.4547700038203929,
                  "parameters": 5506,
                  "recall": [
                    0.794593253968254,
                    0.8017361111111112
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": 0.21177799823633156,
          "fit_count": 144,
          "fit_seal_sha256": "0c7361f7606bc86fc2a35c9945bba7e502b435dd20bb8f4fd61fe41a342da449",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "e9d9ec819fd8ad0c20bd8e73897800c208e0b8cad68878563415a6233896c1c6",
            "artifact_manifest_sha256": "68169e3a2dc9bf868d4234eef2037486d0a5057d177465c72c833b225c079ba5",
            "contract_sha256": "61f00cee9f4f05d15d6508be9b428b9f4b27a4d1e1bb3b1009bda497c92361bb",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cocrop_lab10-tx",
            "transfer_bytes": 69585901,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-cocrop-v1",
          "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Dense",
              "outer": 7,
              "primary_acc_ties": 4,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 14,
              "seed": 2,
              "source_only_shadow_epoch": 22,
              "task_id": "fit-Dense-BNCI2014004-seed2-outer7"
            },
            {
              "arm": "Crop",
              "outer": 0,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 80,
              "seed": 3,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Crop-BNCI2014004-seed3-outer0"
            },
            {
              "arm": "RawFull",
              "outer": 4,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 58,
              "seed": 3,
              "source_only_shadow_epoch": 76,
              "task_id": "fit-RawFull-BNCI2014004-seed3-outer4"
            },
            {
              "arm": "Dense",
              "outer": 7,
              "primary_acc_ties": 17,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 83,
              "seed": 3,
              "source_only_shadow_epoch": 88,
              "task_id": "fit-Dense-BNCI2014004-seed3-outer7"
            },
            {
              "arm": "RawCrop",
              "outer": 8,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 72,
              "seed": 3,
              "source_only_shadow_epoch": 87,
              "task_id": "fit-RawCrop-BNCI2014004-seed3-outer8"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_cocrop_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cocrop-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cocrop-v1",
      "closing_run": {
        "analysis_receipt_sha256": "e9d9ec819fd8ad0c20bd8e73897800c208e0b8cad68878563415a6233896c1c6",
        "artifact_manifest_sha256": "68169e3a2dc9bf868d4234eef2037486d0a5057d177465c72c833b225c079ba5",
        "contract_sha256": "61f00cee9f4f05d15d6508be9b428b9f4b27a4d1e1bb3b1009bda497c92361bb",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_cocrop_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_cocrop_lab10-tx",
        "transfer_bytes": 69585901,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Same authorized two CO sets. Challenge fixed roles after R146 with ordinary augmentation, twin supervision and equal-work rotation at one common crop. Question closes by 2026-12-30T17:34+08 including prep and waits, within original delegation to 20:12+08. No escalation. External review paused."
    },
    {
      "campaign_id": "mvcnet-cotwin-v5-20261230",
      "closed_at": "2026-12-29T23:12:46.597326+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "1752b0ae34b3c1f2c76346714fc7c63f490ee7df2ca0e535c81f8c3111ca3ca9",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Aug": 75.25077160493828,
                    "Mixed": 75.61728395061728,
                    "Switch": 74.0162037037037,
                    "TwinAug": 74.65277777777777
                  },
                  "by_person_pp": {
                    "Aug": [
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
                    "Mixed": [
                      81.25,
                      58.50694444444444,
                      92.70833333333333,
                      71.18055555555556,
                      73.95833333333333,
                      66.31944444444444,
                      73.4375,
                      81.77083333333333,
                      81.42361111111111
                    ],
                    "Switch": [
                      81.42361111111111,
                      55.38194444444444,
                      90.10416666666667,
                      69.79166666666666,
                      70.48611111111111,
                      63.36805555555556,
                      70.65972222222221,
                      83.33333333333333,
                      81.59722222222221
                    ],
                    "TwinAug": [
                      78.99305555555556,
                      52.08333333333333,
                      90.625,
                      69.27083333333334,
                      70.65972222222221,
                      64.23611111111111,
                      79.6875,
                      82.63888888888889,
                      83.68055555555556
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
                  6.076388888888889,
                  -0.5208333333333333,
                  -1.2152777777777777,
                  4.513888888888889,
                  2.604166666666667,
                  -7.118055555555555,
                  -0.6944444444444444,
                  -1.909722222222222
                ],
                "by_seed_pp": [
                  0.15432098765432092,
                  0.5787037037037037
                ],
                "fixed_trial_seed": 426,
                "harmed": 1,
                "left": "Mixed",
                "lost_trial_seed": 407,
                "mean_pp": 0.3665123456790125,
                "person_seed_pp": [
                  [
                    1.7361111111111112,
                    1.3888888888888888
                  ],
                  [
                    4.513888888888889,
                    7.638888888888889
                  ],
                  [
                    0.3472222222222222,
                    -1.3888888888888888
                  ],
                  [
                    -1.0416666666666667,
                    -1.3888888888888888
                  ],
                  [
                    4.166666666666667,
                    4.861111111111111
                  ],
                  [
                    2.0833333333333335,
                    3.125
                  ],
                  [
                    -7.638888888888889,
                    -6.597222222222222
                  ],
                  [
                    -1.3888888888888888,
                    0.0
                  ],
                  [
                    -1.3888888888888888,
                    -2.4305555555555554
                  ]
                ],
                "right": "Aug",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Switch": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.1736111111111111,
                      3.125,
                      2.6041666666666665,
                      1.3888888888888888,
                      3.4722222222222223,
                      2.9513888888888893,
                      2.7777777777777777,
                      -1.5625,
                      -0.1736111111111111
                    ],
                    "by_seed_pp": [
                      2.0833333333333335,
                      1.1188271604938271
                    ],
                    "fixed_trial_seed": 349,
                    "harmed": 0,
                    "left": "Mixed",
                    "lost_trial_seed": 266,
                    "mean_pp": 1.6010802469135803,
                    "person_seed_pp": [
                      [
                        -0.6944444444444444,
                        0.3472222222222222
                      ],
                      [
                        2.4305555555555554,
                        3.8194444444444446
                      ],
                      [
                        2.7777777777777777,
                        2.4305555555555554
                      ],
                      [
                        1.3888888888888888,
                        1.3888888888888888
                      ],
                      [
                        2.7777777777777777,
                        4.166666666666667
                      ],
                      [
                        4.166666666666667,
                        1.7361111111111112
                      ],
                      [
                        7.638888888888889,
                        -2.0833333333333335
                      ],
                      [
                        -1.7361111111111112,
                        -1.3888888888888888
                      ],
                      [
                        0.0,
                        -0.3472222222222222
                      ]
                    ],
                    "right": "Switch",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.7361111111111112,
                      2.9513888888888893,
                      -3.125,
                      -2.6041666666666665,
                      1.0416666666666665,
                      -0.3472222222222223,
                      -9.895833333333334,
                      0.8680555555555556,
                      -1.7361111111111112
                    ],
                    "by_seed_pp": [
                      -1.9290123456790123,
                      -0.5401234567901235
                    ],
                    "fixed_trial_seed": 326,
                    "harmed": 1,
                    "left": "Switch",
                    "lost_trial_seed": 390,
                    "mean_pp": -1.2345679012345678,
                    "person_seed_pp": [
                      [
                        2.4305555555555554,
                        1.0416666666666667
                      ],
                      [
                        2.0833333333333335,
                        3.8194444444444446
                      ],
                      [
                        -2.4305555555555554,
                        -3.8194444444444446
                      ],
                      [
                        -2.4305555555555554,
                        -2.7777777777777777
                      ],
                      [
                        1.3888888888888888,
                        0.6944444444444444
                      ],
                      [
                        -2.0833333333333335,
                        1.3888888888888888
                      ],
                      [
                        -15.277777777777779,
                        -4.513888888888889
                      ],
                      [
                        0.3472222222222222,
                        1.3888888888888888
                      ],
                      [
                        -1.3888888888888888,
                        -2.0833333333333335
                      ]
                    ],
                    "right": "Aug",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "TwinAug": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.2569444444444446,
                      6.423611111111112,
                      2.083333333333333,
                      1.9097222222222223,
                      3.298611111111111,
                      2.0833333333333335,
                      -6.25,
                      -0.8680555555555556,
                      -2.2569444444444446
                    ],
                    "by_seed_pp": [
                      1.0416666666666665,
                      0.8873456790123458
                    ],
                    "fixed_trial_seed": 444,
                    "harmed": 1,
                    "left": "Mixed",
                    "lost_trial_seed": 394,
                    "mean_pp": 0.9645061728395063,
                    "person_seed_pp": [
                      [
                        0.3472222222222222,
                        4.166666666666667
                      ],
                      [
                        3.8194444444444446,
                        9.027777777777779
                      ],
                      [
                        5.208333333333333,
                        -1.0416666666666667
                      ],
                      [
                        6.25,
                        -2.4305555555555554
                      ],
                      [
                        3.125,
                        3.4722222222222223
                      ],
                      [
                        2.0833333333333335,
                        2.0833333333333335
                      ],
                      [
                        -7.291666666666667,
                        -5.208333333333333
                      ],
                      [
                        -0.3472222222222222,
                        -1.3888888888888888
                      ],
                      [
                        -3.8194444444444446,
                        -0.6944444444444444
                      ]
                    ],
                    "right": "TwinAug",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.6944444444444444,
                      -0.3472222222222222,
                      -2.6041666666666665,
                      -3.125,
                      1.2152777777777777,
                      0.5208333333333334,
                      -0.8680555555555556,
                      0.17361111111111105,
                      0.3472222222222221
                    ],
                    "by_seed_pp": [
                      -0.8873456790123456,
                      -0.30864197530864185
                    ],
                    "fixed_trial_seed": 236,
                    "harmed": 0,
                    "left": "TwinAug",
                    "lost_trial_seed": 267,
                    "mean_pp": -0.5979938271604938,
                    "person_seed_pp": [
                      [
                        1.3888888888888888,
                        -2.7777777777777777
                      ],
                      [
                        0.6944444444444444,
                        -1.3888888888888888
                      ],
                      [
                        -4.861111111111111,
                        -0.3472222222222222
                      ],
                      [
                        -7.291666666666667,
                        1.0416666666666667
                      ],
                      [
                        1.0416666666666667,
                        1.3888888888888888
                      ],
                      [
                        0.0,
                        1.0416666666666667
                      ],
                      [
                        -0.3472222222222222,
                        -1.3888888888888888
                      ],
                      [
                        -1.0416666666666667,
                        1.3888888888888888
                      ],
                      [
                        2.4305555555555554,
                        -1.7361111111111112
                      ]
                    ],
                    "right": "Aug",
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
                  "Aug": {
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
                  "Mixed": {
                    "selected": {
                      "gradient_l2": 32.298187467787,
                      "train_acc": 0.9514492753623186,
                      "train_loss": 1.8153877266579204,
                      "val_acc": 0.8668582375478926,
                      "val_ce_original": 0.5011418470078044
                    },
                    "selected_epoch_median": 85.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 17.718505377239648,
                        "train_acc": 0.5596859903381644,
                        "train_loss": 4.825376910964648,
                        "val_acc": 0.4003831417624521,
                        "val_ce_original": 1.3552788231107924
                      },
                      "11-20": {
                        "gradient_l2": 25.082039255566066,
                        "train_acc": 0.7763043478260869,
                        "train_loss": 3.710114843977822,
                        "val_acc": 0.6765325670498084,
                        "val_ce_original": 1.0623347077104779
                      },
                      "21-30": {
                        "gradient_l2": 28.84266375435723,
                        "train_acc": 0.8447826086956524,
                        "train_loss": 3.049418527881304,
                        "val_acc": 0.7653256704980843,
                        "val_ce_original": 0.7821302829517259
                      },
                      "81-90": {
                        "gradient_l2": 33.777677085664536,
                        "train_acc": 0.9518599033816424,
                        "train_loss": 1.7678864796128537,
                        "val_acc": 0.824329501915709,
                        "val_ce_original": 0.5118524923920631
                      },
                      "91-100": {
                        "gradient_l2": 32.138851176367865,
                        "train_acc": 0.9593236714975847,
                        "train_loss": 1.679743817779753,
                        "val_acc": 0.8263409961685825,
                        "val_ce_original": 0.49275291471017724
                      }
                    }
                  },
                  "Switch": {
                    "selected": {
                      "gradient_l2": 24.256171438429092,
                      "train_acc": 0.9285024154589373,
                      "train_loss": 2.2928956001996994,
                      "val_acc": 0.8630268199233716,
                      "val_ce_original": 0.5344523820612166
                    },
                    "selected_epoch_median": 95.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.35754928588867,
                        "train_acc": 0.5513285024154588,
                        "train_loss": 5.001046300265524,
                        "val_acc": 0.3988505747126437,
                        "val_ce_original": 1.3558923151757982
                      },
                      "11-20": {
                        "gradient_l2": 18.361950980292427,
                        "train_acc": 0.7528743961352657,
                        "train_loss": 4.0825161659055285,
                        "val_acc": 0.6668582375478928,
                        "val_ce_original": 1.0790554331408604
                      },
                      "21-30": {
                        "gradient_l2": 20.87062595685323,
                        "train_acc": 0.8197342995169081,
                        "train_loss": 3.524542195267147,
                        "val_acc": 0.7456896551724138,
                        "val_ce_original": 0.8296420415242514
                      },
                      "81-90": {
                        "gradient_l2": 25.253741815355088,
                        "train_acc": 0.9314492753623189,
                        "train_loss": 2.3085587289598255,
                        "val_acc": 0.8171455938697317,
                        "val_ce_original": 0.546565176298221
                      },
                      "91-100": {
                        "gradient_l2": 24.33882631725735,
                        "train_acc": 0.9407246376811594,
                        "train_loss": 2.2176228801409406,
                        "val_acc": 0.8229885057471265,
                        "val_ce_original": 0.5300844185054303
                      }
                    }
                  },
                  "TwinAug": {
                    "selected": {
                      "gradient_l2": 22.32433531019423,
                      "train_acc": 0.8900966183574879,
                      "train_loss": 2.5522507992055683,
                      "val_acc": 0.8572796934865899,
                      "val_ce_original": 0.5739941406581137
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.470950086911522,
                        "train_acc": 0.5084299516908213,
                        "train_loss": 5.126435508330663,
                        "val_acc": 0.36772030651341,
                        "val_ce_original": 1.3655756453673042
                      },
                      "11-20": {
                        "gradient_l2": 13.968589933713277,
                        "train_acc": 0.7063285024154589,
                        "train_loss": 4.292494142717786,
                        "val_acc": 0.642816091954023,
                        "val_ce_original": 1.1231164962053297
                      },
                      "21-30": {
                        "gradient_l2": 17.048819080988565,
                        "train_acc": 0.7723913043478262,
                        "train_loss": 3.7510846167802807,
                        "val_acc": 0.7363026819923372,
                        "val_ce_original": 0.8666324572430716
                      },
                      "81-90": {
                        "gradient_l2": 24.000507322947186,
                        "train_acc": 0.8897101449275362,
                        "train_loss": 2.5459311076336437,
                        "val_acc": 0.8129310344827586,
                        "val_ce_original": 0.5782520710594123
                      },
                      "91-100": {
                        "gradient_l2": 25.00825857586331,
                        "train_acc": 0.8998067632850242,
                        "train_loss": 2.448840992649396,
                        "val_acc": 0.8210727969348659,
                        "val_ce_original": 0.5582385491165849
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
                "Aug": {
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
                "Mixed": {
                  "accuracy_pp": 75.61728395061726,
                  "kappa": 0.6748971193415638,
                  "macro_f1": 0.7555703910389653,
                  "nll": 0.6590275355423763,
                  "parameters": 7748,
                  "recall": [
                    0.7569444444444444,
                    0.7839506172839507,
                    0.7268518518518519,
                    0.7569444444444443
                  ]
                },
                "Switch": {
                  "accuracy_pp": 74.01620370370371,
                  "kappa": 0.6535493827160495,
                  "macro_f1": 0.7389123252754964,
                  "nll": 0.6803192908620875,
                  "parameters": 7748,
                  "recall": [
                    0.7754629629629629,
                    0.7677469135802469,
                    0.7029320987654322,
                    0.714506172839506
                  ]
                },
                "TwinAug": {
                  "accuracy_pp": 74.65277777777777,
                  "kappa": 0.662037037037037,
                  "macro_f1": 0.7426200533154882,
                  "nll": 0.7031138880077716,
                  "parameters": 7748,
                  "recall": [
                    0.816358024691358,
                    0.7430555555555555,
                    0.7006172839506173,
                    0.7260802469135802
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Aug": 80.76388888888889,
                    "Mixed": 81.07638888888889,
                    "Switch": 82.10648148148148,
                    "TwinAug": 81.92129629629629
                  },
                  "by_person_pp": {
                    "Aug": [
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
                    "Mixed": [
                      75.3125,
                      72.5,
                      77.8125,
                      89.99999999999999,
                      97.81249999999999,
                      80.0,
                      91.25000000000001,
                      85.9375,
                      59.06249999999999
                    ],
                    "Switch": [
                      77.18750000000001,
                      72.08333333333333,
                      79.375,
                      89.6875,
                      96.875,
                      77.1875,
                      89.0625,
                      87.1875,
                      70.3125
                    ],
                    "TwinAug": [
                      75.0,
                      70.41666666666666,
                      81.5625,
                      88.75,
                      97.1875,
                      76.25,
                      88.75,
                      87.1875,
                      72.1875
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
                    "Aug": 79.82638888888889,
                    "Mixed": 78.02083333333333,
                    "Switch": 80.10416666666667,
                    "TwinAug": 81.25
                  },
                  "by_person_pp": {
                    "Aug": [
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
                    "Mixed": [
                      66.25,
                      66.875,
                      84.375,
                      81.25,
                      92.8125,
                      79.375,
                      86.875,
                      89.375,
                      55.00000000000001
                    ],
                    "Switch": [
                      67.5,
                      67.1875,
                      85.9375,
                      81.875,
                      93.4375,
                      78.75000000000001,
                      87.8125,
                      92.5,
                      65.9375
                    ],
                    "TwinAug": [
                      70.3125,
                      70.0,
                      81.875,
                      82.8125,
                      96.24999999999999,
                      79.6875,
                      87.5,
                      95.0,
                      67.8125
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
                  -3.4375,
                  1.7857142857142856,
                  2.8125,
                  0.9375,
                  -0.15625,
                  2.03125,
                  2.1875,
                  -3.59375,
                  -9.53125
                ],
                "by_seed_pp": [
                  -1.8402777777777777,
                  0.2926587301587301
                ],
                "fixed_trial_seed": 316,
                "harmed": 1,
                "left": "Mixed",
                "lost_trial_seed": 362,
                "mean_pp": -0.7738095238095238,
                "person_seed_pp": [
                  [
                    -4.0625,
                    -2.8125
                  ],
                  [
                    2.5,
                    1.0714285714285714
                  ],
                  [
                    0.9375,
                    4.6875
                  ],
                  [
                    0.0,
                    1.875
                  ],
                  [
                    -0.625,
                    0.3125
                  ],
                  [
                    0.9375,
                    3.125
                  ],
                  [
                    1.875,
                    2.5
                  ],
                  [
                    -3.4375,
                    -3.75
                  ],
                  [
                    -14.6875,
                    -4.375
                  ]
                ],
                "right": "Aug",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "Switch": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.5625,
                      0.0,
                      -1.5625,
                      -0.15625,
                      0.15625,
                      1.71875,
                      0.625,
                      -2.1875,
                      -11.09375
                    ],
                    "by_seed_pp": [
                      -2.0684523809523814,
                      -1.056547619047619
                    ],
                    "fixed_trial_seed": 200,
                    "harmed": 1,
                    "left": "Mixed",
                    "lost_trial_seed": 290,
                    "mean_pp": -1.5625,
                    "person_seed_pp": [
                      [
                        -1.25,
                        -1.875
                      ],
                      [
                        1.0714285714285714,
                        -1.0714285714285714
                      ],
                      [
                        -2.5,
                        -0.625
                      ],
                      [
                        -0.3125,
                        0.0
                      ],
                      [
                        -0.625,
                        0.9375
                      ],
                      [
                        0.3125,
                        3.125
                      ],
                      [
                        0.625,
                        0.625
                      ],
                      [
                        -1.875,
                        -2.5
                      ],
                      [
                        -14.0625,
                        -8.125
                      ]
                    ],
                    "right": "Switch",
                    "risk_pass": false,
                    "severe": 1,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.875,
                      1.7857142857142856,
                      4.375,
                      1.09375,
                      -0.3125,
                      0.3125,
                      1.5625,
                      -1.40625,
                      1.5625
                    ],
                    "by_seed_pp": [
                      0.2281746031746032,
                      1.349206349206349
                    ],
                    "fixed_trial_seed": 266,
                    "harmed": 0,
                    "left": "Switch",
                    "lost_trial_seed": 222,
                    "mean_pp": 0.7886904761904762,
                    "person_seed_pp": [
                      [
                        -2.8125,
                        -0.9375
                      ],
                      [
                        1.4285714285714286,
                        2.142857142857143
                      ],
                      [
                        3.4375,
                        5.3125
                      ],
                      [
                        0.3125,
                        1.875
                      ],
                      [
                        0.0,
                        -0.625
                      ],
                      [
                        0.625,
                        0.0
                      ],
                      [
                        1.25,
                        1.875
                      ],
                      [
                        -1.5625,
                        -1.25
                      ],
                      [
                        -0.625,
                        3.75
                      ]
                    ],
                    "right": "Aug",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  }
                },
                "TwinAug": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.875,
                      -0.8928571428571428,
                      -0.625,
                      -0.15625,
                      -1.40625,
                      1.71875,
                      0.9375,
                      -3.4375,
                      -12.96875
                    ],
                    "by_seed_pp": [
                      -2.986111111111111,
                      -1.1706349206349205
                    ],
                    "fixed_trial_seed": 280,
                    "harmed": 1,
                    "left": "Mixed",
                    "lost_trial_seed": 399,
                    "mean_pp": -2.078373015873016,
                    "person_seed_pp": [
                      [
                        -2.1875,
                        -1.5625
                      ],
                      [
                        -2.5,
                        0.7142857142857143
                      ],
                      [
                        -2.8125,
                        1.5625
                      ],
                      [
                        -1.25,
                        0.9375
                      ],
                      [
                        -0.9375,
                        -1.875
                      ],
                      [
                        1.875,
                        1.5625
                      ],
                      [
                        1.25,
                        0.625
                      ],
                      [
                        -3.125,
                        -3.75
                      ],
                      [
                        -17.1875,
                        -8.75
                      ]
                    ],
                    "right": "TwinAug",
                    "risk_pass": false,
                    "severe": 1,
                    "wins": 2
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.5625,
                      2.6785714285714284,
                      3.4375,
                      1.09375,
                      1.25,
                      0.3125,
                      1.25,
                      -0.15625,
                      3.4375
                    ],
                    "by_seed_pp": [
                      1.1458333333333333,
                      1.463293650793651
                    ],
                    "fixed_trial_seed": 227,
                    "harmed": 0,
                    "left": "TwinAug",
                    "lost_trial_seed": 154,
                    "mean_pp": 1.304563492063492,
                    "person_seed_pp": [
                      [
                        -1.875,
                        -1.25
                      ],
                      [
                        5.0,
                        0.35714285714285715
                      ],
                      [
                        3.75,
                        3.125
                      ],
                      [
                        1.25,
                        0.9375
                      ],
                      [
                        0.3125,
                        2.1875
                      ],
                      [
                        -0.9375,
                        1.5625
                      ],
                      [
                        0.625,
                        1.875
                      ],
                      [
                        -0.3125,
                        0.0
                      ],
                      [
                        2.5,
                        4.375
                      ]
                    ],
                    "right": "Aug",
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
                  "Aug": {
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
                  "Mixed": {
                    "selected": {
                      "gradient_l2": 11.348865058686998,
                      "train_acc": 0.8611697330447331,
                      "train_loss": 1.716689798787788,
                      "val_acc": 0.7990590428090427,
                      "val_ce_original": 0.49823398432797855
                    },
                    "selected_epoch_median": 53.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.676021430227491,
                        "train_acc": 0.7421360930735932,
                        "train_loss": 2.320932418880639,
                        "val_acc": 0.6121088864838864,
                        "val_ce_original": 0.6789761220415431
                      },
                      "11-20": {
                        "gradient_l2": 13.017738631036545,
                        "train_acc": 0.8181776845839346,
                        "train_loss": 1.9528656866594594,
                        "val_acc": 0.7368359187109186,
                        "val_ce_original": 0.5630980369117524
                      },
                      "21-30": {
                        "gradient_l2": 12.76285342640347,
                        "train_acc": 0.8411223845598846,
                        "train_loss": 1.828451818117389,
                        "val_acc": 0.749281204906205,
                        "val_ce_original": 0.5285053947319587
                      },
                      "81-90": {
                        "gradient_l2": 10.658941512637668,
                        "train_acc": 0.8880606661856661,
                        "train_loss": 1.5567506226124586,
                        "val_acc": 0.7562040043290043,
                        "val_ce_original": 0.5363057070308261
                      },
                      "91-100": {
                        "gradient_l2": 11.106396049923369,
                        "train_acc": 0.8922591991341992,
                        "train_loss": 1.5359069492971456,
                        "val_acc": 0.7577546296296297,
                        "val_ce_original": 0.5362087331298324
                      }
                    }
                  },
                  "Switch": {
                    "selected": {
                      "gradient_l2": 9.984393623140123,
                      "train_acc": 0.8619333213083213,
                      "train_loss": 1.8270933160075435,
                      "val_acc": 0.7922138047138048,
                      "val_ce_original": 0.5133445118036535
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.11090449227227,
                        "train_acc": 0.73889662999038,
                        "train_loss": 2.4352372026884996,
                        "val_acc": 0.6117721861471862,
                        "val_ce_original": 0.6796433698799874
                      },
                      "11-20": {
                        "gradient_l2": 11.589628783861796,
                        "train_acc": 0.8130948623136124,
                        "train_loss": 2.107631150947677,
                        "val_acc": 0.7309030784030784,
                        "val_ce_original": 0.56940045249131
                      },
                      "21-30": {
                        "gradient_l2": 11.441276741027831,
                        "train_acc": 0.8311576328763829,
                        "train_loss": 1.9935491889935955,
                        "val_acc": 0.7401779701779702,
                        "val_ce_original": 0.5319838924540414
                      },
                      "81-90": {
                        "gradient_l2": 9.550961067941452,
                        "train_acc": 0.8747040343915344,
                        "train_loss": 1.7677650639856302,
                        "val_acc": 0.749233706108706,
                        "val_ce_original": 0.5336855021615823
                      },
                      "91-100": {
                        "gradient_l2": 9.521937526596918,
                        "train_acc": 0.8757871873496874,
                        "train_loss": 1.7483020210818008,
                        "val_acc": 0.7499074074074074,
                        "val_ce_original": 0.5330011492388116
                      }
                    }
                  },
                  "TwinAug": {
                    "selected": {
                      "gradient_l2": 7.800155454211765,
                      "train_acc": 0.8347417628667629,
                      "train_loss": 1.9623977658925231,
                      "val_acc": 0.804479316979317,
                      "val_ce_original": 0.5089746121731069
                    },
                    "selected_epoch_median": 55.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.96129639148712,
                        "train_acc": 0.7231275553150553,
                        "train_loss": 2.493772820852421,
                        "val_acc": 0.5902576358826358,
                        "val_ce_original": 0.6829891448219616
                      },
                      "11-20": {
                        "gradient_l2": 9.054181332058375,
                        "train_acc": 0.7943892797017797,
                        "train_loss": 2.175267118877835,
                        "val_acc": 0.7311026936026936,
                        "val_ce_original": 0.5728712826967239
                      },
                      "21-30": {
                        "gradient_l2": 9.166467189788818,
                        "train_acc": 0.8104861111111111,
                        "train_loss": 2.075977999214773,
                        "val_acc": 0.7484650072150072,
                        "val_ce_original": 0.5322488508290716
                      },
                      "81-90": {
                        "gradient_l2": 7.83646502494812,
                        "train_acc": 0.8476215277777778,
                        "train_loss": 1.904124397867256,
                        "val_acc": 0.759798581048581,
                        "val_ce_original": 0.5218061349044244
                      },
                      "91-100": {
                        "gradient_l2": 7.768304684427051,
                        "train_acc": 0.8500799663299664,
                        "train_loss": 1.8909553396922572,
                        "val_acc": 0.7597730278980279,
                        "val_ce_original": 0.5214015342709091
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
                "Aug": {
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
                "Mixed": {
                  "accuracy_pp": 79.50396825396825,
                  "kappa": 0.5900793650793651,
                  "macro_f1": 0.7889949524570694,
                  "nll": 0.4192903807323485,
                  "parameters": 5506,
                  "recall": [
                    0.7951884920634922,
                    0.794890873015873
                  ]
                },
                "Switch": {
                  "accuracy_pp": 81.06646825396825,
                  "kappa": 0.6213293650793652,
                  "macro_f1": 0.8097482152398254,
                  "nll": 0.4078370438640765,
                  "parameters": 5506,
                  "recall": [
                    0.81875,
                    0.802579365079365
                  ]
                },
                "TwinAug": {
                  "accuracy_pp": 81.58234126984127,
                  "kappa": 0.6316468253968255,
                  "macro_f1": 0.8150545795602062,
                  "nll": 0.4124711937244547,
                  "parameters": 5506,
                  "recall": [
                    0.8256944444444445,
                    0.805952380952381
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.20364858906525568,
          "fit_count": 144,
          "fit_seal_sha256": "3459f852b32527c2597091d401d90b080f141ae4950fd37549afce96a6a7b252",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "5f1c56e35cfa7771d492365556098559fdb43fee4cf1352c3ec2a637e2978f9a",
            "artifact_manifest_sha256": "8e045e2bb68097d983e32e9563573eafa614b1beb363411e78271652175b59ed",
            "contract_sha256": "1752b0ae34b3c1f2c76346714fc7c63f490ee7df2ca0e535c81f8c3111ca3ca9",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cotwin_lab10-tx",
            "transfer_bytes": 72553041,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-cotwin-v1",
          "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Aug",
              "outer": 0,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Aug-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Mixed",
              "outer": 2,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 29,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Mixed-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "TwinAug",
              "outer": 3,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 51,
              "seed": 0,
              "source_only_shadow_epoch": 53,
              "task_id": "fit-TwinAug-BNCI2014004-seed0-outer3"
            },
            {
              "arm": "TwinAug",
              "outer": 4,
              "primary_acc_ties": 16,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 82,
              "seed": 0,
              "source_only_shadow_epoch": 93,
              "task_id": "fit-TwinAug-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Mixed",
              "outer": 5,
              "primary_acc_ties": 17,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 83,
              "seed": 0,
              "source_only_shadow_epoch": 56,
              "task_id": "fit-Mixed-BNCI2014004-seed0-outer5"
            },
            {
              "arm": "Switch",
              "outer": 6,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 96,
              "seed": 0,
              "source_only_shadow_epoch": 90,
              "task_id": "fit-Switch-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "Mixed",
              "outer": 6,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 80,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-Mixed-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "Switch",
              "outer": 3,
              "primary_acc_ties": 32,
              "primary_ce_tiebreaks": 15,
              "primary_epoch": 74,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-Switch-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Aug",
              "outer": 3,
              "primary_acc_ties": 24,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Aug-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Mixed",
              "outer": 6,
              "primary_acc_ties": 20,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 91,
              "seed": 1,
              "source_only_shadow_epoch": 66,
              "task_id": "fit-Mixed-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "Aug",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 25,
              "seed": 1,
              "source_only_shadow_epoch": 44,
              "task_id": "fit-Aug-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_cotwin_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cotwin-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-cotwin-v1",
      "closing_run": {
        "analysis_receipt_sha256": "5f1c56e35cfa7771d492365556098559fdb43fee4cf1352c3ec2a637e2978f9a",
        "artifact_manifest_sha256": "8e045e2bb68097d983e32e9563573eafa614b1beb363411e78271652175b59ed",
        "contract_sha256": "1752b0ae34b3c1f2c76346714fc7c63f490ee7df2ca0e535c81f8c3111ca3ca9",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_cotwin_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_cotwin_lab10-tx",
        "transfer_bytes": 72553041,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Same authorized two CO sets. After R147 challenge training-only within-label reflection against shift, repetition and segmentation under common full exposure. Question closes by 2026-12-30T19:02+08 including prep and waits, within original delegation to 20:12+08. No escalation. External review paused."
    },
    {
      "campaign_id": "mvcnet-coquad-v5-20261230",
      "closed_at": "2026-12-30T00:29:03.323122+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "1bc79283b63043bbd956871cd9b39b5aa99b94c9155987b3cbe1af7cdebfc956",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Echo": 73.2445987654321,
                    "Quad": 73.70756172839506,
                    "Seg": 74.51774691358024,
                    "Shift": 73.72685185185185
                  },
                  "by_person_pp": {
                    "Echo": [
                      80.55555555555556,
                      55.03472222222223,
                      91.66666666666666,
                      66.14583333333333,
                      66.84027777777779,
                      62.326388888888886,
                      71.52777777777777,
                      82.29166666666666,
                      82.8125
                    ],
                    "Quad": [
                      79.16666666666667,
                      55.90277777777778,
                      91.84027777777777,
                      65.45138888888889,
                      70.83333333333333,
                      64.93055555555556,
                      72.22222222222221,
                      82.11805555555556,
                      80.90277777777779
                    ],
                    "Seg": [
                      80.72916666666667,
                      59.548611111111114,
                      91.66666666666666,
                      67.01388888888889,
                      70.48611111111111,
                      65.45138888888889,
                      70.65972222222223,
                      82.63888888888889,
                      82.46527777777779
                    ],
                    "Shift": [
                      81.25,
                      52.43055555555556,
                      93.22916666666667,
                      63.020833333333336,
                      70.48611111111111,
                      64.23611111111111,
                      76.04166666666667,
                      80.90277777777779,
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
                  -2.0833333333333335,
                  3.4722222222222223,
                  -1.3888888888888888,
                  2.430555555555556,
                  0.3472222222222222,
                  0.6944444444444444,
                  -3.8194444444444446,
                  1.2152777777777777,
                  -1.0416666666666665
                ],
                "by_seed_pp": [
                  -0.5787037037037037,
                  0.5401234567901235
                ],
                "fixed_trial_seed": 270,
                "harmed": 0,
                "left": "Quad",
                "lost_trial_seed": 271,
                "mean_pp": -0.01929012345679013,
                "person_seed_pp": [
                  [
                    -3.4722222222222223,
                    -0.6944444444444444
                  ],
                  [
                    -0.6944444444444444,
                    7.638888888888889
                  ],
                  [
                    -0.3472222222222222,
                    -2.4305555555555554
                  ],
                  [
                    7.638888888888889,
                    -2.7777777777777777
                  ],
                  [
                    0.3472222222222222,
                    0.3472222222222222
                  ],
                  [
                    0.3472222222222222,
                    1.0416666666666667
                  ],
                  [
                    -6.597222222222222,
                    -1.0416666666666667
                  ],
                  [
                    0.6944444444444444,
                    1.7361111111111112
                  ],
                  [
                    -3.125,
                    1.0416666666666667
                  ]
                ],
                "right": "Shift",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "Echo": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.3888888888888888,
                      0.8680555555555558,
                      0.1736111111111111,
                      -0.6944444444444442,
                      3.993055555555556,
                      2.6041666666666665,
                      0.6944444444444444,
                      -0.1736111111111111,
                      -1.9097222222222223
                    ],
                    "by_seed_pp": [
                      0.6558641975308641,
                      0.2700617283950618
                    ],
                    "fixed_trial_seed": 276,
                    "harmed": 0,
                    "left": "Quad",
                    "lost_trial_seed": 252,
                    "mean_pp": 0.462962962962963,
                    "person_seed_pp": [
                      [
                        -1.3888888888888888,
                        -1.3888888888888888
                      ],
                      [
                        -2.4305555555555554,
                        4.166666666666667
                      ],
                      [
                        0.0,
                        0.3472222222222222
                      ],
                      [
                        3.4722222222222223,
                        -4.861111111111111
                      ],
                      [
                        3.8194444444444446,
                        4.166666666666667
                      ],
                      [
                        5.555555555555555,
                        -0.3472222222222222
                      ],
                      [
                        0.3472222222222222,
                        1.0416666666666667
                      ],
                      [
                        0.3472222222222222,
                        -0.6944444444444444
                      ],
                      [
                        -3.8194444444444446,
                        0.0
                      ]
                    ],
                    "right": "Echo",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.6944444444444445,
                      2.604166666666667,
                      -1.5625,
                      3.125,
                      -3.6458333333333335,
                      -1.909722222222222,
                      -4.513888888888889,
                      1.3888888888888888,
                      0.8680555555555556
                    ],
                    "by_seed_pp": [
                      -1.234567901234568,
                      0.2700617283950617
                    ],
                    "fixed_trial_seed": 286,
                    "harmed": 0,
                    "left": "Echo",
                    "lost_trial_seed": 311,
                    "mean_pp": -0.48225308641975306,
                    "person_seed_pp": [
                      [
                        -2.0833333333333335,
                        0.6944444444444444
                      ],
                      [
                        1.7361111111111112,
                        3.4722222222222223
                      ],
                      [
                        -0.3472222222222222,
                        -2.7777777777777777
                      ],
                      [
                        4.166666666666667,
                        2.0833333333333335
                      ],
                      [
                        -3.4722222222222223,
                        -3.8194444444444446
                      ],
                      [
                        -5.208333333333333,
                        1.3888888888888888
                      ],
                      [
                        -6.944444444444445,
                        -2.0833333333333335
                      ],
                      [
                        0.3472222222222222,
                        2.4305555555555554
                      ],
                      [
                        0.6944444444444444,
                        1.0416666666666667
                      ]
                    ],
                    "right": "Shift",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "Seg": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.5624999999999998,
                      -3.645833333333333,
                      0.1736111111111111,
                      -1.5625,
                      0.3472222222222223,
                      -0.5208333333333333,
                      1.5625,
                      -0.5208333333333333,
                      -1.5625
                    ],
                    "by_seed_pp": [
                      -0.23148148148148126,
                      -1.388888888888889
                    ],
                    "fixed_trial_seed": 219,
                    "harmed": 0,
                    "left": "Quad",
                    "lost_trial_seed": 261,
                    "mean_pp": -0.8101851851851851,
                    "person_seed_pp": [
                      [
                        -5.208333333333333,
                        2.0833333333333335
                      ],
                      [
                        -4.861111111111111,
                        -2.4305555555555554
                      ],
                      [
                        0.6944444444444444,
                        -0.3472222222222222
                      ],
                      [
                        4.513888888888889,
                        -7.638888888888889
                      ],
                      [
                        3.125,
                        -2.4305555555555554
                      ],
                      [
                        -0.3472222222222222,
                        -0.6944444444444444
                      ],
                      [
                        2.7777777777777777,
                        0.3472222222222222
                      ],
                      [
                        0.3472222222222222,
                        -1.3888888888888888
                      ],
                      [
                        -3.125,
                        0.0
                      ]
                    ],
                    "right": "Seg",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.5208333333333333,
                      7.118055555555555,
                      -1.5625,
                      3.9930555555555554,
                      0.0,
                      1.2152777777777777,
                      -5.381944444444445,
                      1.7361111111111112,
                      0.5208333333333334
                    ],
                    "by_seed_pp": [
                      -0.3472222222222221,
                      1.9290123456790123
                    ],
                    "fixed_trial_seed": 302,
                    "harmed": 1,
                    "left": "Seg",
                    "lost_trial_seed": 261,
                    "mean_pp": 0.7908950617283952,
                    "person_seed_pp": [
                      [
                        1.7361111111111112,
                        -2.7777777777777777
                      ],
                      [
                        4.166666666666667,
                        10.069444444444445
                      ],
                      [
                        -1.0416666666666667,
                        -2.0833333333333335
                      ],
                      [
                        3.125,
                        4.861111111111111
                      ],
                      [
                        -2.7777777777777777,
                        2.7777777777777777
                      ],
                      [
                        0.6944444444444444,
                        1.7361111111111112
                      ],
                      [
                        -9.375,
                        -1.3888888888888888
                      ],
                      [
                        0.3472222222222222,
                        3.125
                      ],
                      [
                        0.0,
                        1.0416666666666667
                      ]
                    ],
                    "right": "Shift",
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
                  "Echo": {
                    "selected": {
                      "gradient_l2": 24.084208700391983,
                      "train_acc": 0.8927536231884058,
                      "train_loss": 2.607841635743777,
                      "val_acc": 0.8266283524904214,
                      "val_ce_original": 0.615784727036953
                    },
                    "selected_epoch_median": 87.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.702077584796482,
                        "train_acc": 0.518816425120773,
                        "train_loss": 5.079407839973768,
                        "val_acc": 0.37164750957854403,
                        "val_ce_original": 1.3640754004319509
                      },
                      "11-20": {
                        "gradient_l2": 14.281256516774496,
                        "train_acc": 0.7211352657004831,
                        "train_loss": 4.224465127454864,
                        "val_acc": 0.6340038314176245,
                        "val_ce_original": 1.1143483254644608
                      },
                      "21-30": {
                        "gradient_l2": 17.449547709359063,
                        "train_acc": 0.7951932367149759,
                        "train_loss": 3.667509894238578,
                        "val_acc": 0.7246168582375478,
                        "val_ce_original": 0.8608768756190935
                      },
                      "81-90": {
                        "gradient_l2": 24.145996565288968,
                        "train_acc": 0.9032608695652173,
                        "train_loss": 2.500600806044208,
                        "val_acc": 0.7804597701149425,
                        "val_ce_original": 0.60289574323429
                      },
                      "91-100": {
                        "gradient_l2": 25.567934205796984,
                        "train_acc": 0.907536231884058,
                        "train_loss": 2.4261230010125368,
                        "val_acc": 0.7834291187739465,
                        "val_ce_original": 0.5912466802530818
                      }
                    }
                  },
                  "Quad": {
                    "selected": {
                      "gradient_l2": 24.44615692562527,
                      "train_acc": 0.9012077294685992,
                      "train_loss": 2.468438466389974,
                      "val_acc": 0.8247126436781609,
                      "val_ce_original": 0.5855833200944794
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.439804151323107,
                        "train_acc": 0.5171497584541063,
                        "train_loss": 5.0826369954480075,
                        "val_acc": 0.3724137931034483,
                        "val_ce_original": 1.3644768449995253
                      },
                      "11-20": {
                        "gradient_l2": 14.01255038049486,
                        "train_acc": 0.717391304347826,
                        "train_loss": 4.218747834033436,
                        "val_acc": 0.6317049808429119,
                        "val_ce_original": 1.1144780106014673
                      },
                      "21-30": {
                        "gradient_l2": 17.1679179403517,
                        "train_acc": 0.791111111111111,
                        "train_loss": 3.6537063621812402,
                        "val_acc": 0.7175287356321839,
                        "val_ce_original": 0.8605175549785297
                      },
                      "81-90": {
                        "gradient_l2": 23.876184633043078,
                        "train_acc": 0.8959661835748791,
                        "train_loss": 2.4974838160806234,
                        "val_acc": 0.7837164750957855,
                        "val_ce_original": 0.6058625020914606
                      },
                      "91-100": {
                        "gradient_l2": 25.71203671561347,
                        "train_acc": 0.9008212560386474,
                        "train_loss": 2.426452446977298,
                        "val_acc": 0.7876436781609196,
                        "val_ce_original": 0.592335709515545
                      }
                    }
                  },
                  "Seg": {
                    "selected": {
                      "gradient_l2": 24.480424722035725,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.523337801297506,
                      "val_acc": 0.8323754789272031,
                      "val_ce_original": 0.5865485527449184
                    },
                    "selected_epoch_median": 90.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.291774198744031,
                        "train_acc": 0.5177536231884058,
                        "train_loss": 5.085658742321862,
                        "val_acc": 0.36657088122605364,
                        "val_ce_original": 1.3637535095214843
                      },
                      "11-20": {
                        "gradient_l2": 14.087185520595975,
                        "train_acc": 0.7167149758454107,
                        "train_loss": 4.233325442671776,
                        "val_acc": 0.6298850574712643,
                        "val_ce_original": 1.1127302073770098
                      },
                      "21-30": {
                        "gradient_l2": 17.082460668351917,
                        "train_acc": 0.7869323671497584,
                        "train_loss": 3.676585981580947,
                        "val_acc": 0.7240421455938698,
                        "val_ce_original": 0.8601869357956781
                      },
                      "81-90": {
                        "gradient_l2": 23.93480839729309,
                        "train_acc": 0.8908695652173915,
                        "train_loss": 2.5329242353638013,
                        "val_acc": 0.7900383141762453,
                        "val_ce_original": 0.5977848922212918
                      },
                      "91-100": {
                        "gradient_l2": 25.304780377282032,
                        "train_acc": 0.8970772946859904,
                        "train_loss": 2.460738665858904,
                        "val_acc": 0.793103448275862,
                        "val_ce_original": 0.5849644320706529
                      }
                    }
                  },
                  "Shift": {
                    "selected": {
                      "gradient_l2": 23.24847231970893,
                      "train_acc": 0.8908212560386475,
                      "train_loss": 2.5329842699898615,
                      "val_acc": 0.8304597701149425,
                      "val_ce_original": 0.591975160770946
                    },
                    "selected_epoch_median": 89.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.289257677396138,
                        "train_acc": 0.5019806763285024,
                        "train_loss": 5.099915222989188,
                        "val_acc": 0.3636973180076628,
                        "val_ce_original": 1.3655940764480166
                      },
                      "11-20": {
                        "gradient_l2": 13.903036530812582,
                        "train_acc": 0.7018599033816425,
                        "train_loss": 4.250980822576417,
                        "val_acc": 0.6239463601532567,
                        "val_ce_original": 1.1251821060975393
                      },
                      "21-30": {
                        "gradient_l2": 16.928643729951645,
                        "train_acc": 0.7756521739130434,
                        "train_loss": 3.6938312404685547,
                        "val_acc": 0.7174329501915708,
                        "val_ce_original": 0.8752666801214217
                      },
                      "81-90": {
                        "gradient_l2": 24.07381033367581,
                        "train_acc": 0.8907004830917873,
                        "train_loss": 2.524012213614252,
                        "val_acc": 0.7819923371647509,
                        "val_ce_original": 0.6102061318026648
                      },
                      "91-100": {
                        "gradient_l2": 25.581909640630087,
                        "train_acc": 0.8968599033816425,
                        "train_loss": 2.4432573980755277,
                        "val_acc": 0.7900383141762453,
                        "val_ce_original": 0.5942572481930255
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": true,
              "summary": {
                "Echo": {
                  "accuracy_pp": 73.2445987654321,
                  "kappa": 0.643261316872428,
                  "macro_f1": 0.7300280003011578,
                  "nll": 0.7206687971718422,
                  "parameters": 7748,
                  "recall": [
                    0.7569444444444444,
                    0.7669753086419753,
                    0.6936728395061729,
                    0.7121913580246914
                  ]
                },
                "Quad": {
                  "accuracy_pp": 73.70756172839508,
                  "kappa": 0.6494341563786007,
                  "macro_f1": 0.734935388045389,
                  "nll": 0.7048897818250003,
                  "parameters": 7748,
                  "recall": [
                    0.7824074074074073,
                    0.7530864197530864,
                    0.6875,
                    0.7253086419753085
                  ]
                },
                "Seg": {
                  "accuracy_pp": 74.51774691358024,
                  "kappa": 0.6602366255144032,
                  "macro_f1": 0.7432352127792714,
                  "nll": 0.694219649378062,
                  "parameters": 7748,
                  "recall": [
                    0.7669753086419753,
                    0.7916666666666666,
                    0.7013888888888888,
                    0.7206790123456791
                  ]
                },
                "Shift": {
                  "accuracy_pp": 73.72685185185185,
                  "kappa": 0.6496913580246912,
                  "macro_f1": 0.7351733824842338,
                  "nll": 0.7018068111332583,
                  "parameters": 7748,
                  "recall": [
                    0.7677469135802469,
                    0.7561728395061729,
                    0.6944444444444443,
                    0.7307098765432098
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Echo": 80.72916666666667,
                    "Quad": 81.71296296296298,
                    "Seg": 81.62037037037037,
                    "Shift": 82.16435185185185
                  },
                  "by_person_pp": {
                    "Echo": [
                      76.25,
                      68.75,
                      77.1875,
                      88.75,
                      96.875,
                      78.4375,
                      88.125,
                      86.56250000000001,
                      65.625
                    ],
                    "Quad": [
                      73.125,
                      69.16666666666667,
                      79.6875,
                      89.375,
                      97.81249999999999,
                      79.375,
                      88.75,
                      87.1875,
                      70.9375
                    ],
                    "Seg": [
                      76.875,
                      69.58333333333333,
                      80.0,
                      89.375,
                      96.5625,
                      79.0625,
                      88.12500000000001,
                      86.25,
                      68.75
                    ],
                    "Shift": [
                      76.25,
                      70.41666666666666,
                      79.375,
                      89.375,
                      98.125,
                      76.875,
                      89.375,
                      86.87499999999999,
                      72.8125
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
                    "Echo": 78.99305555555556,
                    "Quad": 80.65972222222223,
                    "Seg": 81.14583333333333,
                    "Shift": 80.83333333333333
                  },
                  "by_person_pp": {
                    "Echo": [
                      69.68749999999999,
                      65.9375,
                      81.875,
                      80.62499999999999,
                      95.0,
                      78.4375,
                      89.375,
                      92.1875,
                      57.8125
                    ],
                    "Quad": [
                      70.625,
                      68.75,
                      85.9375,
                      82.8125,
                      95.0,
                      80.31250000000001,
                      89.0625,
                      92.1875,
                      61.25000000000001
                    ],
                    "Seg": [
                      72.81249999999999,
                      67.5,
                      85.0,
                      81.5625,
                      96.5625,
                      77.18750000000001,
                      89.68750000000001,
                      94.0625,
                      65.9375
                    ],
                    "Shift": [
                      71.25,
                      69.37500000000001,
                      81.875,
                      81.875,
                      96.875,
                      79.375,
                      89.0625,
                      92.8125,
                      65.0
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
                  -1.875,
                  -0.8928571428571429,
                  2.1875,
                  0.46875,
                  -1.09375,
                  1.71875,
                  -0.3125,
                  -0.15625,
                  -2.8125
                ],
                "by_seed_pp": [
                  -0.1140873015873016,
                  -0.5009920634920635
                ],
                "fixed_trial_seed": 162,
                "harmed": 0,
                "left": "Quad",
                "lost_trial_seed": 179,
                "mean_pp": -0.30753968253968256,
                "person_seed_pp": [
                  [
                    -0.9375,
                    -2.8125
                  ],
                  [
                    1.7857142857142858,
                    -3.5714285714285716
                  ],
                  [
                    2.5,
                    1.875
                  ],
                  [
                    1.875,
                    -0.9375
                  ],
                  [
                    -1.25,
                    -0.9375
                  ],
                  [
                    -0.3125,
                    3.75
                  ],
                  [
                    -0.625,
                    0.0
                  ],
                  [
                    -0.625,
                    0.3125
                  ],
                  [
                    -3.4375,
                    -2.1875
                  ]
                ],
                "right": "Shift",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "Echo": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.09375,
                      1.7857142857142858,
                      3.28125,
                      1.40625,
                      0.46875,
                      1.40625,
                      0.15625,
                      0.3125,
                      4.375
                    ],
                    "by_seed_pp": [
                      1.865079365079365,
                      0.8234126984126984
                    ],
                    "fixed_trial_seed": 228,
                    "harmed": 0,
                    "left": "Quad",
                    "lost_trial_seed": 152,
                    "mean_pp": 1.3442460317460316,
                    "person_seed_pp": [
                      [
                        1.25,
                        -3.4375
                      ],
                      [
                        1.7857142857142858,
                        1.7857142857142858
                      ],
                      [
                        4.6875,
                        1.875
                      ],
                      [
                        1.25,
                        1.5625
                      ],
                      [
                        -0.3125,
                        1.25
                      ],
                      [
                        -0.3125,
                        3.125
                      ],
                      [
                        -0.3125,
                        0.625
                      ],
                      [
                        0.9375,
                        -0.3125
                      ],
                      [
                        7.8125,
                        0.9375
                      ]
                    ],
                    "right": "Echo",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.78125,
                      -2.6785714285714284,
                      -1.09375,
                      -0.9375,
                      -1.5625,
                      0.3125,
                      -0.46875,
                      -0.46875,
                      -7.1875
                    ],
                    "by_seed_pp": [
                      -1.9791666666666667,
                      -1.3244047619047619
                    ],
                    "fixed_trial_seed": 135,
                    "harmed": 1,
                    "left": "Echo",
                    "lost_trial_seed": 228,
                    "mean_pp": -1.6517857142857144,
                    "person_seed_pp": [
                      [
                        -2.1875,
                        0.625
                      ],
                      [
                        0.0,
                        -5.357142857142857
                      ],
                      [
                        -2.1875,
                        0.0
                      ],
                      [
                        0.625,
                        -2.5
                      ],
                      [
                        -0.9375,
                        -2.1875
                      ],
                      [
                        0.0,
                        0.625
                      ],
                      [
                        -0.3125,
                        -0.625
                      ],
                      [
                        -1.5625,
                        0.625
                      ],
                      [
                        -11.25,
                        -3.125
                      ]
                    ],
                    "right": "Shift",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 1
                  }
                },
                "Seg": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.96875,
                      0.5357142857142857,
                      0.3125,
                      0.625,
                      -0.15625,
                      1.71875,
                      0.0,
                      -0.46875,
                      -1.25
                    ],
                    "by_seed_pp": [
                      -0.3621031746031746,
                      -0.004960317460317516
                    ],
                    "fixed_trial_seed": 143,
                    "harmed": 0,
                    "left": "Quad",
                    "lost_trial_seed": 154,
                    "mean_pp": -0.18353174603174605,
                    "person_seed_pp": [
                      [
                        -2.5,
                        -3.4375
                      ],
                      [
                        1.4285714285714286,
                        -0.35714285714285715
                      ],
                      [
                        0.9375,
                        -0.3125
                      ],
                      [
                        1.25,
                        0.0
                      ],
                      [
                        -0.625,
                        0.3125
                      ],
                      [
                        0.9375,
                        2.5
                      ],
                      [
                        -1.5625,
                        1.5625
                      ],
                      [
                        -0.3125,
                        -0.625
                      ],
                      [
                        -2.8125,
                        0.3125
                      ]
                    ],
                    "right": "Seg",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.09375,
                      -1.4285714285714286,
                      1.875,
                      -0.15625,
                      -0.9375,
                      0.0,
                      -0.3125,
                      0.3125,
                      -1.5625
                    ],
                    "by_seed_pp": [
                      0.24801587301587308,
                      -0.49603174603174605
                    ],
                    "fixed_trial_seed": 177,
                    "harmed": 0,
                    "left": "Seg",
                    "lost_trial_seed": 183,
                    "mean_pp": -0.12400793650793651,
                    "person_seed_pp": [
                      [
                        1.5625,
                        0.625
                      ],
                      [
                        0.35714285714285715,
                        -3.2142857142857144
                      ],
                      [
                        1.5625,
                        2.1875
                      ],
                      [
                        0.625,
                        -0.9375
                      ],
                      [
                        -0.625,
                        -1.25
                      ],
                      [
                        -1.25,
                        1.25
                      ],
                      [
                        0.9375,
                        -1.5625
                      ],
                      [
                        -0.3125,
                        0.9375
                      ],
                      [
                        -0.625,
                        -2.5
                      ]
                    ],
                    "right": "Shift",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Echo": {
                    "selected": {
                      "gradient_l2": 8.606297810872396,
                      "train_acc": 0.8333025192400192,
                      "train_loss": 1.9819420700823818,
                      "val_acc": 0.8052940115440115,
                      "val_ce_original": 0.5056795022553868
                    },
                    "selected_epoch_median": 59.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.664631507131787,
                        "train_acc": 0.7289538991101492,
                        "train_loss": 2.486903224388758,
                        "val_acc": 0.6177032227032228,
                        "val_ce_original": 0.6821659415960312
                      },
                      "11-20": {
                        "gradient_l2": 8.986370015144347,
                        "train_acc": 0.7937574404761905,
                        "train_loss": 2.1778293876294734,
                        "val_acc": 0.7427627465127465,
                        "val_ce_original": 0.5683323490122953
                      },
                      "21-30": {
                        "gradient_l2": 9.230420425203112,
                        "train_acc": 0.8105305284992785,
                        "train_loss": 2.0724531684539933,
                        "val_acc": 0.7558468614718614,
                        "val_ce_original": 0.527185135251946
                      },
                      "81-90": {
                        "gradient_l2": 8.354726852311028,
                        "train_acc": 0.8471203854016354,
                        "train_loss": 1.9137922755766799,
                        "val_acc": 0.7630236892736892,
                        "val_ce_original": 0.5168449355496301
                      },
                      "91-100": {
                        "gradient_l2": 7.675384134716459,
                        "train_acc": 0.8508058261183261,
                        "train_loss": 1.8928468015679607,
                        "val_acc": 0.7702167508417509,
                        "val_ce_original": 0.5167085032496188
                      }
                    }
                  },
                  "Quad": {
                    "selected": {
                      "gradient_l2": 9.188966221279568,
                      "train_acc": 0.8291486291486291,
                      "train_loss": 1.9954138899291007,
                      "val_acc": 0.8101851851851851,
                      "val_ce_original": 0.5138322305348184
                    },
                    "selected_epoch_median": 62.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.621493509080675,
                        "train_acc": 0.7251382124819625,
                        "train_loss": 2.4873508432617895,
                        "val_acc": 0.6168016474266473,
                        "val_ce_original": 0.6822924254669083
                      },
                      "11-20": {
                        "gradient_l2": 8.832886735598246,
                        "train_acc": 0.7921407527657528,
                        "train_loss": 2.176983531647258,
                        "val_acc": 0.7503367003367004,
                        "val_ce_original": 0.566802104976442
                      },
                      "21-30": {
                        "gradient_l2": 8.849438632859126,
                        "train_acc": 0.8076361081048581,
                        "train_loss": 2.07303969502449,
                        "val_acc": 0.7566768879268878,
                        "val_ce_original": 0.5241961498227384
                      },
                      "81-90": {
                        "gradient_l2": 7.9584203667110875,
                        "train_acc": 0.8422331950456949,
                        "train_loss": 1.9134190421965387,
                        "val_acc": 0.7632650913900914,
                        "val_ce_original": 0.5173060236705673
                      },
                      "91-100": {
                        "gradient_l2": 7.369946580462986,
                        "train_acc": 0.8457146614959115,
                        "train_loss": 1.8952077084558983,
                        "val_acc": 0.7664285714285713,
                        "val_ce_original": 0.5135306997431649
                      }
                    }
                  },
                  "Seg": {
                    "selected": {
                      "gradient_l2": 8.738274309370253,
                      "train_acc": 0.8219411375661376,
                      "train_loss": 2.003572463326984,
                      "val_acc": 0.8019209956709956,
                      "val_ce_original": 0.5065248525804944
                    },
                    "selected_epoch_median": 54.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.66360998948415,
                        "train_acc": 0.7248656204906205,
                        "train_loss": 2.4866345177977167,
                        "val_acc": 0.619672619047619,
                        "val_ce_original": 0.6819390532043246
                      },
                      "11-20": {
                        "gradient_l2": 8.891849409209359,
                        "train_acc": 0.7871000931938432,
                        "train_loss": 2.1831266682236286,
                        "val_acc": 0.7426313732563732,
                        "val_ce_original": 0.5695361907283466
                      },
                      "21-30": {
                        "gradient_l2": 8.841617525948417,
                        "train_acc": 0.8017549001924001,
                        "train_loss": 2.0896565681695938,
                        "val_acc": 0.7544763107263108,
                        "val_ce_original": 0.5287992289496792
                      },
                      "81-90": {
                        "gradient_l2": 7.798842834101783,
                        "train_acc": 0.8353911135161135,
                        "train_loss": 1.9473822001836918,
                        "val_acc": 0.761661556036556,
                        "val_ce_original": 0.5141496311459276
                      },
                      "91-100": {
                        "gradient_l2": 7.293436067634158,
                        "train_acc": 0.8384697420634921,
                        "train_loss": 1.9292711342264104,
                        "val_acc": 0.7657332251082251,
                        "val_ce_original": 0.5125191619826688
                      }
                    }
                  },
                  "Shift": {
                    "selected": {
                      "gradient_l2": 7.553513288497925,
                      "train_acc": 0.8307832792207792,
                      "train_loss": 1.9533788908410956,
                      "val_acc": 0.8061477873977875,
                      "val_ce_original": 0.5080847384201156
                    },
                    "selected_epoch_median": 58.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.546455465422735,
                        "train_acc": 0.7253713474025973,
                        "train_loss": 2.487540454555441,
                        "val_acc": 0.6166116522366523,
                        "val_ce_original": 0.6825770099957785
                      },
                      "11-20": {
                        "gradient_l2": 8.96316292285919,
                        "train_acc": 0.789230248917749,
                        "train_loss": 2.178764367059425,
                        "val_acc": 0.7412593193843194,
                        "val_ce_original": 0.5704669173392984
                      },
                      "21-30": {
                        "gradient_l2": 9.167533614900377,
                        "train_acc": 0.80857450998076,
                        "train_loss": 2.074121046419497,
                        "val_acc": 0.7547661135161134,
                        "val_ce_original": 0.5288924708134598
                      },
                      "81-90": {
                        "gradient_l2": 8.375119066238403,
                        "train_acc": 0.846281265031265,
                        "train_loss": 1.9112697768100988,
                        "val_acc": 0.7660257335257337,
                        "val_ce_original": 0.5163462390502294
                      },
                      "91-100": {
                        "gradient_l2": 7.674488229221769,
                        "train_acc": 0.8496629990379989,
                        "train_loss": 1.891063223205231,
                        "val_acc": 0.7698596079846081,
                        "val_ce_original": 0.5133971501555707
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Echo": {
                  "accuracy_pp": 79.83878968253968,
                  "kappa": 0.5967757936507936,
                  "macro_f1": 0.797443635992548,
                  "nll": 0.42391230930407464,
                  "parameters": 5506,
                  "recall": [
                    0.8117559523809523,
                    0.7850198412698413
                  ]
                },
                "Quad": {
                  "accuracy_pp": 81.18303571428572,
                  "kappa": 0.6236607142857143,
                  "macro_f1": 0.8106580999705956,
                  "nll": 0.43024627945283445,
                  "parameters": 5506,
                  "recall": [
                    0.819097222222222,
                    0.804563492063492
                  ]
                },
                "Seg": {
                  "accuracy_pp": 81.36656746031746,
                  "kappa": 0.6273313492063491,
                  "macro_f1": 0.8130066317050094,
                  "nll": 0.42218401518702864,
                  "parameters": 5506,
                  "recall": [
                    0.8314484126984126,
                    0.7958829365079366
                  ]
                },
                "Shift": {
                  "accuracy_pp": 81.49057539682539,
                  "kappa": 0.6298115079365079,
                  "macro_f1": 0.8141684228165093,
                  "nll": 0.4106255190144315,
                  "parameters": 5506,
                  "recall": [
                    0.8133432539682539,
                    0.8164682539682541
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "REVERSAL_KEEP_LOCAL_EVIDENCE",
          "equal_dataset_delta_pp": -0.16341490299823636,
          "fit_count": 144,
          "fit_seal_sha256": "10b45d8d6960f4950cdea61409c7e0aaa6d66b554ef3ec020dba673b7adaf7de",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "3e7452fa17170e781b5ec1242cb3b65323c5654c13eb173a39115e60e50094a9",
            "artifact_manifest_sha256": "c9a33442a45d362b2ed970e5dee4e370bb1929089b714c688b5f3319c6af907f",
            "contract_sha256": "1bc79283b63043bbd956871cd9b39b5aa99b94c9155987b3cbe1af7cdebfc956",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coquad_lab10-tx",
            "transfer_bytes": 72725588,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coquad-v1",
          "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Echo",
              "outer": 0,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 32,
              "seed": 2,
              "source_only_shadow_epoch": 47,
              "task_id": "fit-Echo-BNCI2014004-seed2-outer0"
            },
            {
              "arm": "Seg",
              "outer": 1,
              "primary_acc_ties": 20,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 92,
              "seed": 2,
              "source_only_shadow_epoch": 77,
              "task_id": "fit-Seg-BNCI2014004-seed2-outer1"
            },
            {
              "arm": "Seg",
              "outer": 4,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 100,
              "seed": 2,
              "source_only_shadow_epoch": 94,
              "task_id": "fit-Seg-BNCI2014004-seed2-outer4"
            },
            {
              "arm": "Quad",
              "outer": 8,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 21,
              "seed": 2,
              "source_only_shadow_epoch": 20,
              "task_id": "fit-Quad-BNCI2014004-seed2-outer8"
            },
            {
              "arm": "Seg",
              "outer": 1,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 44,
              "seed": 3,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Seg-BNCI2014004-seed3-outer1"
            },
            {
              "arm": "Quad",
              "outer": 5,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 99,
              "seed": 3,
              "source_only_shadow_epoch": 78,
              "task_id": "fit-Quad-BNCI2014004-seed3-outer5"
            },
            {
              "arm": "Echo",
              "outer": 6,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 95,
              "seed": 3,
              "source_only_shadow_epoch": 75,
              "task_id": "fit-Echo-BNCI2014004-seed3-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_coquad_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "REVERSAL_KEEP_LOCAL_EVIDENCE",
        "round_id": "mvcnet-md5-coquad-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-md5-coquad-v1",
      "closing_run": {
        "analysis_receipt_sha256": "3e7452fa17170e781b5ec1242cb3b65323c5654c13eb173a39115e60e50094a9",
        "artifact_manifest_sha256": "c9a33442a45d362b2ed970e5dee4e370bb1929089b714c688b5f3319c6af907f",
        "contract_sha256": "1bc79283b63043bbd956871cd9b39b5aa99b94c9155987b3cbe1af7cdebfc956",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-30_mvcnet_coquad_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-30_mvcnet_coquad_lab10-tx",
        "transfer_bytes": 72725588,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Existing CO two-set authorization after R148. Test the original direct readout plus views against SimNeXt with the same views and both with same-class recombination. Same four arms and two seeds scale. No escalation. Budget includes prep from 08:18+08 and all waits, end 19:18+08 within 20:12+08. External review paused."
    },
    {
      "campaign_id": "mvcnet-cocompare-v5-20261230",
      "closed_at": "2026-12-30T01:56:58.244250+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "b8ce5a8a10b7f019921d1182912e4dd7e84c7dcdff593610bccd63c67c020408",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Direct": 75.25077160493828,
                    "DirectSR": 71.41203703703702,
                    "SimSR": 66.28086419753086,
                    "SimView": 64.0432098765432
                  },
                  "by_person_pp": {
                    "Direct": [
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
                    "DirectSR": [
                      78.47222222222221,
                      58.68055555555556,
                      86.11111111111111,
                      66.66666666666666,
                      74.65277777777777,
                      59.375,
                      68.75,
                      73.78472222222221,
                      76.21527777777777
                    ],
                    "SimSR": [
                      71.70138888888889,
                      53.81944444444444,
                      82.11805555555556,
                      62.5,
                      73.95833333333333,
                      51.5625,
                      65.625,
                      68.92361111111111,
                      66.31944444444444
                    ],
                    "SimView": [
                      70.13888888888889,
                      42.708333333333336,
                      80.03472222222221,
                      57.11805555555556,
                      65.10416666666667,
                      44.09722222222222,
                      70.13888888888889,
                      74.82638888888889,
                      72.22222222222221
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
                  9.54861111111111,
                  9.722222222222221,
                  13.194444444444445,
                  15.277777777777779,
                  4.340277777777778,
                  19.618055555555557,
                  10.416666666666668,
                  7.638888888888889,
                  11.11111111111111
                ],
                "by_seed_pp": [
                  9.799382716049383,
                  12.61574074074074
                ],
                "fixed_trial_seed": 931,
                "harmed": 0,
                "left": "Direct",
                "lost_trial_seed": 350,
                "mean_pp": 11.207561728395063,
                "person_seed_pp": [
                  [
                    6.597222222222222,
                    12.5
                  ],
                  [
                    6.597222222222222,
                    12.847222222222221
                  ],
                  [
                    11.805555555555555,
                    14.583333333333334
                  ],
                  [
                    15.625,
                    14.930555555555555
                  ],
                  [
                    0.3472222222222222,
                    8.333333333333334
                  ],
                  [
                    22.22222222222222,
                    17.01388888888889
                  ],
                  [
                    5.555555555555555,
                    15.277777777777779
                  ],
                  [
                    9.027777777777779,
                    6.25
                  ],
                  [
                    10.416666666666666,
                    11.805555555555555
                  ]
                ],
                "right": "SimView",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "DirectSR": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.2152777777777777,
                      -6.25,
                      7.118055555555555,
                      5.729166666666666,
                      -5.208333333333334,
                      4.340277777777778,
                      11.805555555555555,
                      8.680555555555557,
                      7.118055555555555
                    ],
                    "by_seed_pp": [
                      3.8194444444444446,
                      3.8580246913580254
                    ],
                    "fixed_trial_seed": 682,
                    "harmed": 2,
                    "left": "Direct",
                    "lost_trial_seed": 483,
                    "mean_pp": 3.838734567901235,
                    "person_seed_pp": [
                      [
                        -1.0416666666666667,
                        3.4722222222222223
                      ],
                      [
                        -4.861111111111111,
                        -7.638888888888889
                      ],
                      [
                        6.25,
                        7.986111111111111
                      ],
                      [
                        5.208333333333333,
                        6.25
                      ],
                      [
                        -7.638888888888889,
                        -2.7777777777777777
                      ],
                      [
                        5.208333333333333,
                        3.4722222222222223
                      ],
                      [
                        15.972222222222221,
                        7.638888888888889
                      ],
                      [
                        9.027777777777779,
                        8.333333333333334
                      ],
                      [
                        6.25,
                        7.986111111111111
                      ]
                    ],
                    "right": "DirectSR",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      8.333333333333334,
                      15.972222222222221,
                      6.076388888888889,
                      9.54861111111111,
                      9.54861111111111,
                      15.277777777777779,
                      -1.3888888888888884,
                      -1.0416666666666667,
                      3.993055555555556
                    ],
                    "by_seed_pp": [
                      5.979938271604938,
                      8.757716049382717
                    ],
                    "fixed_trial_seed": 1003,
                    "harmed": 0,
                    "left": "DirectSR",
                    "lost_trial_seed": 621,
                    "mean_pp": 7.368827160493827,
                    "person_seed_pp": [
                      [
                        7.638888888888889,
                        9.027777777777779
                      ],
                      [
                        11.458333333333334,
                        20.48611111111111
                      ],
                      [
                        5.555555555555555,
                        6.597222222222222
                      ],
                      [
                        10.416666666666666,
                        8.680555555555555
                      ],
                      [
                        7.986111111111111,
                        11.11111111111111
                      ],
                      [
                        17.01388888888889,
                        13.541666666666666
                      ],
                      [
                        -10.416666666666666,
                        7.638888888888889
                      ],
                      [
                        0.0,
                        -2.0833333333333335
                      ],
                      [
                        4.166666666666667,
                        3.8194444444444446
                      ]
                    ],
                    "right": "SimView",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  }
                },
                "SimSR": {
                  "candidate_control": {
                    "by_person_pp": [
                      7.986111111111112,
                      -1.3888888888888888,
                      11.11111111111111,
                      9.895833333333332,
                      -4.513888888888889,
                      12.152777777777779,
                      14.930555555555555,
                      13.541666666666666,
                      17.01388888888889
                    ],
                    "by_seed_pp": [
                      8.719135802469136,
                      9.220679012345679
                    ],
                    "fixed_trial_seed": 949,
                    "harmed": 0,
                    "left": "Direct",
                    "lost_trial_seed": 484,
                    "mean_pp": 8.969907407407408,
                    "person_seed_pp": [
                      [
                        4.513888888888889,
                        11.458333333333334
                      ],
                      [
                        -0.3472222222222222,
                        -2.4305555555555554
                      ],
                      [
                        13.88888888888889,
                        8.333333333333334
                      ],
                      [
                        7.986111111111111,
                        11.805555555555555
                      ],
                      [
                        -6.597222222222222,
                        -2.4305555555555554
                      ],
                      [
                        13.541666666666666,
                        10.76388888888889
                      ],
                      [
                        22.22222222222222,
                        7.638888888888889
                      ],
                      [
                        6.597222222222222,
                        20.48611111111111
                      ],
                      [
                        16.666666666666668,
                        17.36111111111111
                      ]
                    ],
                    "right": "SimSR",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.5625,
                      11.11111111111111,
                      2.083333333333333,
                      5.381944444444445,
                      8.854166666666668,
                      7.465277777777778,
                      -4.513888888888889,
                      -5.902777777777778,
                      -5.902777777777778
                    ],
                    "by_seed_pp": [
                      1.080246913580247,
                      3.3950617283950617
                    ],
                    "fixed_trial_seed": 845,
                    "harmed": 2,
                    "left": "SimSR",
                    "lost_trial_seed": 729,
                    "mean_pp": 2.2376543209876543,
                    "person_seed_pp": [
                      [
                        2.0833333333333335,
                        1.0416666666666667
                      ],
                      [
                        6.944444444444445,
                        15.277777777777779
                      ],
                      [
                        -2.0833333333333335,
                        6.25
                      ],
                      [
                        7.638888888888889,
                        3.125
                      ],
                      [
                        6.944444444444445,
                        10.76388888888889
                      ],
                      [
                        8.680555555555555,
                        6.25
                      ],
                      [
                        -16.666666666666668,
                        7.638888888888889
                      ],
                      [
                        2.4305555555555554,
                        -14.23611111111111
                      ],
                      [
                        -6.25,
                        -5.555555555555555
                      ]
                    ],
                    "right": "SimView",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 6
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
                      "gradient_l2": 26.249648094177246,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.0301683561669455,
                      "val_acc": 0.864942528735632,
               
```
